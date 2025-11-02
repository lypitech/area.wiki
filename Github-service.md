
← [[Home]]

# 🐙 GitHub Service

This page describes how to use the **GitHub Service** in the application.  
It explains **where to find the required information** for proper setup and **how to create _trigger_ elements** linked to this service.

---

## ⚙️ Overview

The **GitHub Service** allows connecting a GitHub repository to the platform in order to trigger automations (Areas) when certain events occur, such as:

- a **push** to a branch  
- a **Pull Request** being created or updated  
- an **Issue** being opened, closed, or modified  

The backend automatically creates and manages **GitHub webhooks** that send these events to the platform.

---

## 🧩 GitHub Trigger Structure

### Example

```json
{
  "service_name": "github",
  "name": "github_pull_request",
  "description": "Trigger on a pull_request event",
  "trigger_type": "webhook",
  "input": {
    "owner": "Timeotr",
    "repo": "testarea",
    "event": "pull_request"
  }
}
```

### Input Fields

| Field | Type | Required | Description |
|--------|------|-----------|-------------|
| `owner` | `string` | ✅ | The repository owner (GitHub user or organization). |
| `repo` | `string` | ✅ | The GitHub repository name. |
| `event` | `string` | ❌ *(default: "push")* | The type of GitHub event to listen for. Allowed values: `"push"`, `"pull_request"`, `"issues"`. |

💡 If `event` is not provided or invalid, it will automatically default to `"push"`.

---

### 🧠 Supported Events

| Event | Description |
|--------|-------------|
| `push` | Triggered when a push occurs on the repository. |
| `pull_request` | Triggered when a Pull Request is created, updated, or closed. |
| `issues` | Triggered when an Issue is created, edited, or closed. |

---

## 🔐 Authentication

The GitHub Service uses an **access token** to communicate with the GitHub API.  
Two authentication methods are supported:

### 1. 🔑 Personal Access Token (PAT)

Defined via environment variables:

```
GITHUB_PAT
GITHUB_PERSONAL_ACCESS_TOKEN
GITHUB_TOKEN
GH_TOKEN
```

### 2. 🔓 OAuth GitHub Token

Stored in the database for the connected user.

⚠️ **Warning:**  
If no token is available, webhook creation will fail with a **`401 Unauthorized`** error.

---

## 🔄 Webhook Creation

When a **GitHub trigger** is created, the backend performs the following steps:

1. 🔑 Retrieves the **user’s GitHub token**.  
2. 📡 Sends a request to the GitHub API:

   ```
   POST https://api.github.com/repos/{owner}/{repo}/hooks
   ```
3. 🧭 Creates a webhook pointing to the platform callback URL:

   ```
   {BASE_URL}/hooks/github/{trigger_uuid}?token={webhook_secret}
   ```
4. 💾 Stores metadata in the database:
   - `hookId`
   - `owner`
   - `repo`
   - `webhookSecret`
   - `event`

---

## ❌ Webhook Deletion

When a GitHub trigger is deleted, the backend removes the associated webhook:

```
DELETE https://api.github.com/repos/{owner}/{repo}/hooks/{hookId}
```

If the repository or webhook no longer exists, the error is ignored silently to avoid breaking workflows.

---

## 📦 Example Webhook Payload

Below is a representative example of what the platform receives for each supported event.  
Your backend **forwards the original GitHub payload** and appends **trigger metadata** useful for routing.

### `push` event

```json
{
  "trigger_uuid": "162d7e22-e944-4139-8ac0-d48286d6a598",
  "event": "push",
  "delivery": "b3a7f4b0-1f1a-11ef-8d1c-0242ac120003",
  "signature": "sha256=9f5c1a...f0",
  "receivedAt": "2025-11-02T12:30:45.123Z",
  "metadata": {
    "owner": "Timeotr",
    "repo": "testarea",
    "hookId": 123456789,
    "webhookSecret": "****"
  },
  "github": {
    "ref": "refs/heads/main",
    "before": "b4f8ab7...",
    "after": "c0ffee1...",
    "repository": {
      "id": 999999999,
      "name": "testarea",
      "full_name": "Timeotr/testarea",
      "private": false
    },
    "pusher": { "name": "alice", "email": "alice@example.com" },
    "sender": { "login": "alice", "id": 7777777 },
    "commits": [
      {
        "id": "c0ffee1...",
        "message": "Fix: handle empty event with default",
        "timestamp": "2025-11-02T12:30:43Z",
        "author": { "name": "Alice", "email": "alice@example.com" },
        "url": "https://github.com/Timeotr/testarea/commit/c0ffee1..."
      }
    ]
  }
}
```

### `pull_request` event (action: `opened`)

```json
{
  "trigger_uuid": "162d7e22-e944-4139-8ac0-d48286d6a598",
  "event": "pull_request",
  "delivery": "c91a2c60-1f1a-11ef-9a2f-0242ac120003",
  "signature": "sha256=ab1234...de",
  "receivedAt": "2025-11-02T12:45:12.987Z",
  "metadata": {
    "owner": "Timeotr",
    "repo": "testarea",
    "hookId": 123456789,
    "webhookSecret": "****"
  },
  "github": {
    "action": "opened",
    "number": 42,
    "pull_request": {
      "id": 100200300,
      "title": "feat: add GitHub webhook docs",
      "state": "open",
      "html_url": "https://github.com/Timeotr/testarea/pull/42",
      "user": { "login": "alice" },
      "base": { "ref": "main" },
      "head": { "ref": "feature/webhooks" }
    },
    "repository": {
      "id": 999999999,
      "name": "testarea",
      "full_name": "Timeotr/testarea"
    },
    "sender": { "login": "alice", "id": 7777777 }
  }
}
```

### `issues` event (action: `edited`)

```json
{
  "trigger_uuid": "162d7e22-e944-4139-8ac0-d48286d6a598",
  "event": "issues",
  "delivery": "db7a9e40-1f1a-11ef-9c3c-0242ac120003",
  "signature": "sha256=55aa77...11",
  "receivedAt": "2025-11-02T13:02:01.010Z",
  "metadata": {
    "owner": "Timeotr",
    "repo": "testarea",
    "hookId": 123456789,
    "webhookSecret": "****"
  },
  "github": {
    "action": "edited",
    "issue": {
      "id": 2020202020,
      "number": 108,
      "title": "Bug: Missing debounce on search",
      "state": "open",
      "html_url": "https://github.com/Timeotr/testarea/issues/108",
      "user": { "login": "bob" }
    },
    "changes": {
      "title": { "from": "Bug: Debounce" }
    },
    "repository": {
      "id": 999999999,
      "name": "testarea",
      "full_name": "Timeotr/testarea"
    },
    "sender": { "login": "bob", "id": 8888888 }
  }
}
```

> Notes  
> • `delivery` corresponds to the `X-GitHub-Delivery` header.  
> • `signature` contains the HMAC signature from `X-Hub-Signature-256`.  
> • `metadata.webhookSecret` is always masked in logs.  

---

## 🧰 Debug Mode

The **debug mode** enables detailed logs for requests, responses, and API errors.

Activated when:
- `NODE_ENV` ≠ `"production"`,  
- or `GITHUB_DEBUG=true`.

🔒 Tokens and secrets are automatically masked in logs to prevent sensitive data exposure.

---

## 📘 Summary

| Key Element | Description |
|--------------|-------------|
| **Service key** | `github:webhook` |
| **Supported triggers** | `push`, `pull_request`, `issues` |
| **Authentication** | Personal Access Token or OAuth |
| **Required inputs** | `owner`, `repo`, `event` |
| **Webhook method** | `POST /repos/{owner}/{repo}/hooks` |
| **Webhook deletion** | `DELETE /repos/{owner}/{repo}/hooks/{hookId}` |
| **Output payload** | Complete GitHub payload + trigger metadata |
| **Debug variable** | `GITHUB_DEBUG=true` |

---

## 🧪 Example Frontend Integration

Below is a minimal **TypeScript** example using `fetch` to create a GitHub trigger from the frontend.  
It sends the expected payload to your backend and demonstrates robust typing and error handling.

```ts
// types.ts
export type GithubEventType = "push" | "pull_request" | "issues";

export interface GithubTriggerInput {
  owner: string;
  repo: string;
  event?: GithubEventType; // defaults to "push" on backend if omitted/invalid
}

export interface CreateTriggerBody {
  trigger: {
    service_name: "github";
    name: string; // e.g. "github_pull_request"
    description?: string;
    trigger_type: "webhook";
    input: GithubTriggerInput;
    oauth_token?: string; // optional: if using a specific token instead of stored OAuth
  };
  user_uuid: string;
  // Optional response config specific to your app:
  // response?: { description?: string; [k: string]: unknown };
}

export interface ApiError {
  status: number;
  message: string;
  details?: unknown;
}
```

```ts
// api.ts
export async function createGithubTrigger(
  baseUrl: string,
  authToken: string,
  body: CreateTriggerBody
) {
  const res = await fetch(`${baseUrl}/api/triggers`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      // Pass your session/JWT if your backend expects it
      Authorization: `Bearer ${authToken}`,
    },
    body: JSON.stringify(body),
  });

  if (!res.ok) {
    let details: unknown;
    try {
      details = await res.json();
    } catch {
      // noop
    }
    const error: ApiError = {
      status: res.status,
      message: `Failed to create GitHub trigger (HTTP ${res.status})`,
      details,
    };
    throw error;
  }

  // Example success payload could include the created trigger and webhook metadata
  return res.json();
}
```

```ts
// usage-example.ts
import { createGithubTrigger } from "./api";

async function run() {
  const baseUrl = process.env.NEXT_PUBLIC_API_BASE_URL ?? "https://your-backend.example.com";
  const authToken = "USER_SESSION_JWT_OR_TOKEN";
  const user_uuid = "00000000-0000-0000-0000-000000000000";

  const payload = {
    trigger: {
      service_name: "github",
      name: "github_pull_request",
      description: "Trigger on PR events for testarea",
      trigger_type: "webhook",
      input: {
        owner: "Timeotr",
        repo: "testarea",
        event: "pull_request", // omit or set to "push" / "issues" as needed
      },
      // oauth_token: "OPTIONAL_GITHUB_TOKEN_IF_NOT USING STORED OAUTH",
    },
    user_uuid,
    // response: { description: "My Area linked to this trigger" },
  } as const;

  try {
    const created = await createGithubTrigger(baseUrl, authToken, payload);
    console.log("✅ Trigger created:", created);
  } catch (e) {
    console.error("❌ Error creating trigger:", e);
  }
}

run().catch(console.error);
```

### Common pitfalls

- Ensure you send **`trigger_type: "webhook"`** (not `trigger_types`).
- `event` is validated server-side; unknown values are coerced to `"push"`.
- If using an **OAuth flow**, make sure the user has granted access to the repository scope required for webhooks (typically `repo` and `admin:repo_hook` for private repos).
- For **PATs**, set one of the supported env vars on the backend, or include `oauth_token` in the request (if your backend allows it).

---

*End of document.*
