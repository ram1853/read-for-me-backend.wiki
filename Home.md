Welcome to the read-for-me-backend wiki!
# ReadForMe — Project Wiki

> This wiki covers the internal design, infrastructure decisions, and component details.
> For setup and project structure, see the [README](https://github.com/ram1853/read-for-me#readme).

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Authentication Flow](#authentication-flow)
3. [API Reference](#api-reference)
4. [Processing Pipeline (Step Functions)](#processing-pipeline-step-functions)
5. [Infrastructure Deep Dive](#infrastructure-deep-dive)
6. [DynamoDB Schema](#dynamodb-schema)
7. [Frontend Internals](#frontend-internals)
8. [CI/CD Pipeline](#cicd-pipeline)
9. [S3 Bucket Layout](#s3-bucket-layout)
10. [IAM Roles & Permissions](#iam-roles--permissions)

---

## Architecture Overview

<img width="3543" height="772" alt="architecture_v4" src="https://github.com/user-attachments/assets/2c5d1fea-3dd0-47cc-bbaf-71ff66e66c82" />

The application is fully serverless. There are no long-running servers — every compute unit is a Lambda function invoked on demand. The processing pipeline is decoupled from the upload API: the browser uploads directly to S3, and the pipeline is triggered asynchronously via EventBridge.

**Key design decisions:**

- **Direct S3 upload via pre-signed URL** — the file never passes through the API Gateway or a Lambda, keeping latency low and avoiding Lambda payload size limits.
- **EventBridge as the trigger** — decouples the upload from the pipeline. The browser gets an immediate response; processing happens in the background.
- **Step Functions for orchestration** — each processing step is a discrete Lambda. State is passed between steps as JSON, not stored in a shared database between steps.
- **DynamoDB for job status** — the frontend polls a lightweight API rather than opening a WebSocket, keeping the architecture simple.

---

## Authentication Flow

<img width="3543" height="1500" alt="auth_sequence" src="https://github.com/user-attachments/assets/d70e1897-81eb-46da-af21-266da8ce6f87" />

Authentication uses **Cognito OAuth2 Authorization Code flow** (no PKCE — the client secret is not used; the app client is public).

### Token lifecycle

| Token | Storage | Validity | Notes |
|---|---|---|---|
| ID Token | `sessionStorage` | Default (1 hour) | Used as the `Authorization` header on API calls |
| Access Token | `sessionStorage` | Default (1 hour) | Not actively used by the app |
| Refresh Token | `sessionStorage` | Default (30 days) | Used to silently obtain a new ID token when expired |

### Auth module behaviour (`authentication.js`)

`Auth.ensureAuth()` is called on every page load and handles three cases in order:

1. **`?code=` in the URL** — Cognito redirect after login. Exchanges the code for tokens via `POST /oauth2/token`, strips the query param from the URL, and proceeds.
2. **Valid ID token in `sessionStorage`** — user is already authenticated, proceed immediately.
3. **Expired ID token** — attempts a silent refresh using the refresh token. If the refresh fails, clears session storage and redirects to the Cognito hosted login page.

`Auth.getValidIdToken()` is called before every API request to ensure the token passed in the `Authorization` header is always fresh.

### Cognito configuration

- **User Pool**: email as the required, auto-verified attribute.
- **App Client**: Authorization Code grant, scopes `email openid phone`.
- **Hosted UI**: Cognito Managed Login (default branding).
- **Callback / Logout URLs**: set to the Amplify `dev` branch URL, generated at deploy time by Terraform.
- **ID token validity**: 1 hour (short-lived by design; refresh token handles re-issuance silently).

---

## API Reference

Base URL: `https://<api-id>.execute-api.ap-south-1.amazonaws.com/dev`

All endpoints require a valid Cognito ID token in the `Authorization` header.

### `POST /upload-url`

Returns a pre-signed S3 PUT URL for direct browser upload.

**Request body**

```json
{
  "userName": "user@example.com",
  "fileName": "document.jpg",
  "audioLanguage": "en"
}
```

**Response**

```json
{
  "url": "https://read-for-me.s3.amazonaws.com/...",
  "content_type": "image/jpeg",
  "job_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

The `job_id` is a UUID generated at this point and embedded in the S3 object metadata (`x-amz-meta-job_id`). The file is stored at `{userName}/files/{fileName}`.

---

### `POST /download-url`

Polls job status and returns a pre-signed GET URL once audio generation is complete.

**Request body**

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Response (in progress)**

```json
{
  "status": "TEXT_EXTRACTED",
  "download_url": ""
}
```

**Response (complete)**

```json
{
  "status": "AUDIO_GENERATION_DONE",
  "download_url": "https://read-for-me.s3.amazonaws.com/...?X-Amz-Expires=3600&..."
}
```

The pre-signed download URL expires in **3600 seconds** (1 hour).

---

## Processing Pipeline (Step Functions)

State machine name: `read-for-me-job-processing-state-machine`

```
text-extractor → language-detector → text-translator → audio-generator
```

Each state is a `Task` type invoking a Lambda synchronously. The output of each Lambda becomes the input of the next.

### State I/O contract

| Step | Key inputs | Key outputs added |
|---|---|---|
| `text-extractor` | S3 event (`bucket`, `key`) | `text`, `job_id`, `audio_language`, `file_name` |
| `language-detector` | `text`, `job_id`, `audio_language`, `file_name` | `dominant_language` |
| `text-translator` | `dominant_language`, `audio_language`, `text`, `job_id` | `text` (translated or original) |
| `audio-generator` | `text`, `job_id`, `file_name` | — (terminal state) |

### Translation skip logic

`text-translator` compares `dominant_language` (detected) with `audio_language` (user-selected). If they match, it returns the original text immediately without calling Amazon Translate.

### Trigger

EventBridge rule `file-upload-event` listens for `Object Created` events on the `read-for-me` S3 bucket, **excluding** any key matching `*mp3*`. This prevents the pipeline from re-triggering when the audio output is written back to the same bucket.

---

## Infrastructure Deep Dive

All infrastructure is managed by Terraform and deployed to **ap-south-1 (Mumbai)**.

### Terraform state

Remote state is stored in S3 bucket `read-for-me-tfstate`. This bucket must be created manually before the first `terraform init`.

### Resource summary

| Resource | Name / ID | Notes |
|---|---|---|
| S3 (files) | `read-for-me` | Stores uploaded documents and generated MP3s. EventBridge notifications enabled. |
| S3 (frontend) | `read-for-me-frontend` | Stores the zipped frontend deployment artifact. |
| API Gateway | `url-generator-api` | Regional REST API, `dev` stage. |
| Cognito User Pool | `read-for-me-user-pool` | Email sign-up/sign-in. |
| Amplify App | `read-for-me-frontend` | Hosts the static frontend on the `dev` branch. |
| DynamoDB | `ReadForMe` | On-demand billing, TTL enabled (24-hour item expiry). |
| Step Functions | `read-for-me-job-processing-state-machine` | Standard workflow. |
| EventBridge Rule | `file-upload-event` | Triggers state machine on non-MP3 S3 object creation. |

### Terraform file responsibilities

| File | What it provisions |
|---|---|
| `main.tf` | AWS provider (ap-south-1), S3 remote state backend |
| `common.tf` | IAM trust policy documents (Lambda, Step Functions, EventBridge, Amplify), shared input variables |
| `api-gateway.tf` | REST API, `/upload-url` and `/download-url` resources, Cognito authorizer, CORS OPTIONS methods, `dev` stage |
| `cognito.tf` | User Pool, App Client, Managed Login branding, custom domain |
| `amplify.tf` | Amplify app, `dev` branch, IAM role for S3 artifact access |
| `dynamodb.tf` | `ReadForMe` table with TTL |
| `event-bridge.tf` | CloudWatch Events rule, IAM role to invoke Step Functions |
| `step-function-state-machine.tf` | State machine definition, IAM role to invoke the four Lambdas |
| `lambda-*.tf` | One file per Lambda: function resource, IAM role, service-specific policies |

---

## DynamoDB Schema

Table name: `ReadForMe`  
Partition key: `jobId` (String)  
Billing: PAY_PER_REQUEST  
TTL attribute: `TimeToExist` (Unix timestamp, items expire after 24 hours)

### Item attributes

| Attribute | Type | Set by | Description |
|---|---|---|---|
| `jobId` | String | `text-extractor` | UUID generated at upload time |
| `userId` | String | `text-extractor` | intended for multi-user isolation |
| `status` | String | Each Lambda | Current pipeline stage (see below) |
| `inputS3Key` | String | `text-extractor` | S3 key of the uploaded document |
| `outputS3Key` | String | `audio-generator` | S3 key of the generated MP3 |
| `createdAt` | String | `text-extractor` | Unix timestamp (float as string) |
| `updatedAt` | String | Each subsequent Lambda | Unix timestamp (float as string) |
| `TimeToExist` | Number | `text-extractor` | `createdAt + 86400` — drives TTL deletion |

### Status values

```
TEXT_EXTRACTED → DOMINANT_LANGUAGE_DETECTED → TEXT_TRANSLATION_DONE → AUDIO_GENERATION_DONE
```

Note: `TEXT_TRANSLATION_DONE` is only written when translation actually occurs. If source and target languages match, the status jumps directly from `DOMINANT_LANGUAGE_DETECTED` to `AUDIO_GENERATION_DONE`.

---

## Frontend Internals

The frontend is a single HTML file (`index.html`) with no build step or framework. Runtime configuration is injected via `config.js`, which is generated by the CI/CD pipeline from Terraform outputs.

### `config.js` shape

```js
const CONFIG = {
  COGNITO_DOMAIN:       "https://userpool-domain.auth.ap-south-1.amazoncognito.com",
  CLIENT_ID:            "<cognito-app-client-id>",
  REDIRECT_URI:         "https://dev.<amplify-default-domain>",
  API_STAGE_INVOKE_URL: "https://<api-id>.execute-api.ap-south-1.amazonaws.com/dev"
};
```

This file is **not committed to the repository** — it is generated at deploy time and bundled into the deployment zip.

### Upload flow (browser-side)

1. User selects a file and a target audio language.
2. `POST /upload-url` is called with the filename and language; a `job_id` is returned.
3. The file is PUT directly to the pre-signed S3 URL with the correct `Content-Type`.
4. The frontend begins polling `POST /download-url` with the `job_id` every few seconds.
5. When `status === "AUDIO_GENERATION_DONE"`, the `download_url` is used to render an `<audio>` element for in-browser playback.

---

## CI/CD Pipeline

Workflow file: `.github/workflows/build_deploy.yaml`  
Trigger: push to `main` (README changes excluded via `paths-ignore`)

### Jobs

**`infra`** (runs first)
- Runs `terraform init` and `terraform apply -auto-approve` via `.github/scripts/terraform.sh`.
- Captures five Terraform outputs: `cognito_client_id`, `cognito_domain`, `amplify_app_id`, `amplify_app_url`, `api_stage_invoke_url`.
- Passes outputs to the `deploy` job.

**`deploy`** (runs after `infra`)
- Generates `config.js` inline from the captured Terraform outputs.
- Zips `index.html`, `authentication.js`, and `config.js` into `deploy.zip`.
- Uploads `deploy.zip` to `s3://read-for-me-frontend/deploy.zip`.
- Calls `aws amplify start-deployment` pointing at the S3 zip to publish the frontend.

### Required secrets

| Secret | Used by |
|---|---|
| `AWS_ACCESS_KEY_ID` | Both jobs |
| `AWS_SECRET_ACCESS_KEY` | Both jobs |

---

## S3 Bucket Layout

### `read-for-me` (documents + audio)

```
read-for-me/
└── {userName}/
    └── files/
        ├── document.jpg          # uploaded document
        └── document.mp3          # generated audio (same path, extension replaced)
```

Object metadata on the uploaded document (set via pre-signed URL params):
- `x-amz-meta-job_id` — the UUID for this job
- `x-amz-meta-audio_language` — the target language code (e.g. `en`, `hi`, `fr`)
- `x-amz-meta-user_name` — authenticated user name

### `read-for-me-frontend` (deployment artifact)

```
read-for-me-frontend/
└── deploy.zip    # latest frontend build (index.html + authentication.js + config.js)
```

---

## IAM Roles & Permissions

| Role | Principal | Key permissions |
|---|---|---|
| Per-Lambda execution roles | `lambda.amazonaws.com` | Scoped to the specific AWS service each Lambda calls (e.g. `textract:DetectDocumentText`, `comprehend:DetectDominantLanguage`, `translate:TranslateText`, `polly:SynthesizeSpeech`, `s3:GetObject/PutObject`, `dynamodb:PutItem/UpdateItem/GetItem`) |
| `step_function_execution_role` | `states.amazonaws.com` | `lambda:InvokeFunction` on the four pipeline Lambdas |
| `eventbridge-target-execution-role` | `events.amazonaws.com` | `states:StartExecution` on the state machine |
| `amplify-role` | `amplify.amazonaws.com` | `s3:GetObject`, `s3:ListBucket` on `read-for-me-frontend` |



