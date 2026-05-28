# Setup: Azure API Management (APIM) as a Codex / GPT-5.3-codex Gateway

This guide documents the final, working configuration for fronting an Azure AI Foundry
deployment of **gpt-5.3-codex** with an existing Azure API Management instance, so that
multiple laptops can call the model using an **APIM subscription key** instead of an
Azure OpenAI API key.

## Why this setup

The Azure AI Foundry resource has **local (API key) auth disabled** by subscription
policy, so clients cannot use an Azure OpenAI key directly. Instead:

- Clients authenticate to **APIM** with an APIM **subscription key**.
- APIM authenticates to **Foundry** using its **system-assigned managed identity**
  (an Entra ID bearer token) — no API keys are stored or distributed anywhere.

```
Laptops ──[APIM subscription key]──> APIM ──[Managed Identity → Bearer token]──> Foundry /openai/v1/responses ──> gpt-5.3-codex
```

Benefits: no Azure OpenAI keys on laptops, per-laptop revocable keys, optional rate
limiting / logging at the gateway, and one endpoint that can fan out to multiple models.

## Environment specifics used in this guide

Replace these with your own values where appropriate.

| Item | Value |
|---|---|
| Subscription ID | `<your-subscription-id>` |
| Resource group | `<your-resource-group` |
| Foundry resource | `<your-foundry-resource-group` |
| APIM instance | `<your-apim-instance` |
| APIM managed identity principal ID | `<your-apim-identity-principal-id>` |
| Foundry endpoint (backend) | `https://<your-endpoint>/openai/v1` |
| APIM public endpoint | `https://<your-apim-endpoint/codex` |
| Codex deployment name | `gpt-5.3-codex` (note: periods, not dashes) |

> **Important:** codex models on Azure only support the **Responses API**
> (`/responses`), not Chat Completions. The setup below uses the **v1 path**
> (`/openai/v1`), which means **no `api-version` query parameter** is needed and the
> deployment name is passed in the request body as `model`.

---

## Step 1 — Enable the APIM managed identity

Azure Portal → `<your-apim-instance>` → **Security → Managed identities** → **System assigned**
→ Status **On** → Save. Copy the **Object (principal) ID**.

(Example — principal `bf8d0400-5eae-47bd-80d9-....`.)

## Step 2 — Grant the APIM identity access to Foundry

Give the APIM managed identity the **Cognitive Services OpenAI User** role on the
Foundry resource:

```powershell
az role assignment create `
  --assignee <example>-bf8d0400-5eae-47bd-80d9-.... `
  --role "Cognitive Services OpenAI User" `
  --scope /subscriptions/<your-subscription-id>/resourceGroups/<your-resource-group>/providers/Microsoft.CognitiveServices/accounts/<your-ai-foundry-resource>
```

## Step 3 — Create the API in APIM (manual HTTP API)

The portal "Language Model API" wizard requires an Azure OpenAI key, which we don't
have, so create the API manually.

Portal → `<your-apim-instance>` → **APIs → + Add API → HTTP** (manually define an HTTP API):

- **Display name:** `Azure OpenAI - Codex`
- **Name:** `azure-openai-codex`
- **Web service URL:** `https://<your-endpoint>.openai.azure.com/openai/v1`
- **API URL suffix:** `codex`
- Create.

## Step 4 — Add the Responses operation

On the new API → **+ Add operation**:

- **Display name:** `Create Response`
- **Name:** `create-response`
- **Method / URL:** `POST` `/responses`
- Save.

## Step 5 — Set the inbound policy (managed identity auth)

Select the API → **All operations** → **Inbound processing** → `</>` (code editor) →
replace the entire policy with:

```xml
<policies>
    <inbound>
        <base />
        <set-backend-service base-url="https://<your-endpoint>.openai.azure.com/openai/v1" />
        <authentication-managed-identity resource="https://cognitiveservices.azure.com" output-token-variable-name="msi-token" />
        <set-header name="Authorization" exists-action="override">
            <value>@("Bearer " + (string)context.Variables["msi-token"])</value>
        </set-header>
        <set-header name="api-key" exists-action="delete" />
    </inbound>
    <backend>
        <base />
    </backend>
    <outbound>
        <base />
    </outbound>
    <on-error>
        <base />
    </on-error>
</policies>
```

What it does:

- `set-backend-service` — routes to Foundry's `/openai/v1`.
- `authentication-managed-identity` — APIM gets an Entra ID token using its own identity.
- `set-header Authorization` — attaches that token as a Bearer token outbound.
- `set-header api-key delete` — strips any client-supplied `api-key` header.

The inbound APIM **subscription key** (`Ocp-Apim-Subscription-Key`) is validated by the
APIM gateway automatically before this policy runs.

## Step 6 — Create a Product

Portal → APIM → **Products → + Add**:

- **Display name:** `Codex Access`
- **Id:** `codex-access`
- **Published:** checked
- **Requires subscription:** checked
- **Requires approval:** unchecked
- **APIs:** add `Azure OpenAI - Codex`
- Create.

## Step 7 — Create a Subscription (the laptop key)

Portal → APIM → **Subscriptions → + Add subscription**:

- **Name:** `laptop-<name>` (or one per laptop for independent revocation)
- **Scope:** Product → `Codex Access`
- Save.

After creation: **...** → **Show/hide keys** → copy the **Primary key**. This is the key
laptops use as `Ocp-Apim-Subscription-Key`.

---

## Step 8 — Verify with a direct call

```powershell
$apimKey = "<your APIM subscription key>"
$deploymentName = "gpt-5.3-codex"

$body = @{
    model = $deploymentName
    input = "Write a Python function that reverses a string. Just the code, no explanation."
} | ConvertTo-Json

curl.exe -X POST "https://<your-apim-endpoint>.azure-api.net/codex/responses" `
    -H "Ocp-Apim-Subscription-Key: $apimKey" `
    -H "Content-Type: application/json" `
    -d $body
```

A successful response is a JSON object containing an `output` array and a `usage` block.

### Finding the exact deployment name

```powershell
az cognitiveservices account deployment list `
  --name ai-foundry-demo-resouce-east-us-2 `
  --resource-group rg-ai-foundry-demos `
  --query "[].{Name:name, Model:properties.model.name, Version:properties.model.version}" `
  -o table
```

Use the **Name** column exactly (periods vs dashes matter).

---

## Step 9 — Set the APIM key as an environment variable

Codex reads the key from an environment variable by **name** (not the literal value).

Set it once at the user level:

```powershell
[System.Environment]::SetEnvironmentVariable("APIM_SUBSCRIPTION_KEY", "<your APIM key>", "User")
```

Verify the persisted value (reads from the registry, ignores current session):

```powershell
[System.Environment]::GetEnvironmentVariable("APIM_SUBSCRIPTION_KEY", "User")
```

> **Gotcha:** A shell only inherits user environment variables that existed **when it
> was launched**. After setting the variable, fully **close and reopen** your terminal
> (and VS Code / Windows Terminal — exit the whole app, not just the tab) so new
> sessions pick it up.
>
> To load it into the *current* session without restarting:
>
> ```powershell
> $env:APIM_SUBSCRIPTION_KEY = [System.Environment]::GetEnvironmentVariable("APIM_SUBSCRIPTION_KEY", "User")
> ```
>
> Optional: add that same line to your PowerShell `$PROFILE` so every new session
> auto-loads it.

---

## Step 10 — Configure Codex CLI

Codex config lives at `C:\Users\<your-username>\.codex\config.toml`. Use this content:

```toml
model = "gpt-5.3-codex"
model_provider = "apim"
model_reasoning_effort = "medium"
sandbox_mode = "workspace-write"
approval_policy = "never"

[sandbox_workspace_write]
network_access = true

[features]
request_permissions_tool = false

[model_providers.apim]
name = "APIM Codex Proxy"
base_url = "https://<your-apim-endpoint>.azure-api.net/codex"
wire_api = "responses"
env_key = "APIM_SUBSCRIPTION_KEY"
env_http_headers = { "Ocp-Apim-Subscription-Key" = "APIM_SUBSCRIPTION_KEY" }

[projects.'C:\Users\<your-user-name>']
trust_level = "trusted"

[windows]
sandbox = "unelevated"
```

Key points:

- `wire_api = "responses"` — **required** for codex models.
- `base_url` ends in `/codex` (the APIM URL suffix); APIM appends `/responses`.
- `env_key` and `env_http_headers` both point to the **name** `APIM_SUBSCRIPTION_KEY`,
  not the key value. `env_http_headers` provides the real APIM auth header; `env_key`
  is kept so Codex doesn't complain it's missing a key (the APIM policy overrides the
  resulting `Authorization` header anyway).
- The autonomy settings (`sandbox_mode`, `approval_policy`, `network_access`,
  `request_permissions_tool = false`) are explained below.

---

## Step 11 — Run Codex autonomously, scoped to a branch

Codex's sandbox limits writes to the **current working directory tree**; it has no
concept of git branches. Scope to a branch by checking it out first (or use a git
worktree for hard isolation).

### Normal flow

```powershell
cd C:\Users\<your-username\source\<some-repo>
git checkout feat/<some-new-branch>
git status   # confirm a clean working tree

codex "Implement <specific task>. Add tests. Update relevant docs."
```

> Pass an actual **task description** as the prompt, not just a branch name — Codex
> treats the prompt string as the task to perform.

### Hard branch isolation with a worktree (optional)

```powershell
cd C:\Users\<your-username\source\<some-repo>
git worktree add ../<some-worktree-folder> feat/<some-new-branch>
cd ../<some-worktree-folder>
codex "Implement <specific task>. Add tests. Update relevant docs."
```

---

## Autonomy / approval behavior — reference

Codex has two independent dimensions plus an escalation tool:

| Setting | Controls | Value used here |
|---|---|---|
| `approval_policy` | Whether Codex pauses to ask before sandboxed actions | `never` |
| `sandbox_mode` | What Codex is allowed to do on the filesystem | `workspace-write` |
| `sandbox_workspace_write.network_access` | Internet access inside the sandbox | `true` |
| `features.request_permissions_tool` | Model's ability to pop elevation prompts | `false` |

To get **fully autonomous** runs with **web access** but writes **limited to the repo**,
all four must be set as above. Setting only `approval_policy = "never"` is not enough —
the model can still prompt via its `request_permissions` tool, which is why
`request_permissions_tool = false` is included.

### Sandbox modes

- `read-only` — read files, no writes.
- `workspace-write` — write within the repo + temp dirs (used here).
- `danger-full-access` — write anywhere on disk.

### Command-line equivalents (if not using config)

```powershell
# Autonomous, repo-scoped writes, with network access:
codex --sandbox workspace-write --ask-for-approval never -c sandbox_workspace_write.network_access=true "your task"
```

### Nuclear option (no sandbox, no approvals)

Only in a disposable VM / worktree you're willing to lose — this lets Codex do anything
your user account can do, anywhere on the machine:

```powershell
codex --dangerously-bypass-approvals-and-sandbox "your task"
```

> Note: `--full-auto` was deprecated (v0.128) and removed from interactive runs in
> current versions. Use the explicit flags above instead.

---

## Calling the endpoint from other tools (e.g. Bruno)

Any HTTP client works — it's a plain POST.

- **Method / URL:** `POST https://<your-apim>.azure-api.net/codex/responses`
- **Headers:**
  - `Ocp-Apim-Subscription-Key: <your APIM key>`
  - `Content-Type: application/json`
- **Body (JSON):**

```json
{
  "model": "gpt-5.3-codex",
  "input": "Write a Python function that reverses a string. Just the code, no explanation."
}
```

In Bruno, store the key as a (secret) environment variable and reference it as
`{{apimKey}}` in the header so it isn't committed with the collection.

---

## Distributing to additional laptops

Each laptop only needs:

1. The APIM **subscription key** set as the `APIM_SUBSCRIPTION_KEY` environment variable.
2. The `~/.codex/config.toml` from Step 10.

No Azure login, no Entra configuration, and no Foundry access are required on the laptop.
For independent revocation, create a separate APIM subscription per laptop.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `401 invalid subscription key` | Wrong APIM key | Re-copy from the subscription |
| `401` / `PermissionDenied` from backend | APIM identity lacks role or not propagated | Re-run Step 2; wait ~5 min |
| `DeploymentNotFound` | Wrong deployment name | List deployments; match exactly (periods vs dashes) |
| `OperationNotSupported: chatCompletion ...` | Called `/chat/completions` | Use `/responses` for codex models |
| `Missing environment variable: <the key value>` | Key pasted into `env_key` instead of the var name | Set `env_key = "APIM_SUBSCRIPTION_KEY"` |
| `Missing environment variable: APIM_SUBSCRIPTION_KEY` | Var not set / stale shell | Set it at user level; restart terminal/VS Code |
| `unexpected argument '--full-auto'` | Flag removed | Use `--sandbox workspace-write --ask-for-approval never` |
| Still prompted for approvals | `request_permissions` tool active | Add `[features] request_permissions_tool = false` |

---

## Security reminder

Rotate the APIM subscription key if it has ever been pasted into chat, logs, or shared
channels: APIM → **Subscriptions** → your subscription → **...** → **Regenerate primary
key**, then update each laptop's `APIM_SUBSCRIPTION_KEY` variable.
