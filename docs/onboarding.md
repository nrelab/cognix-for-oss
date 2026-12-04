# Onboarding

Onboarding a repository to `cognix-for-oss` requires a GitHub App and a Vercel project. Agent-backed behavior is delivered entirely through the Vercel webhook control plane; consuming repositories do not need reusable GitHub Actions workflow adapters.

## 1. Set up the GitHub App

Create the App (organization-owned or user-owned), grant it these permissions, and install it on every repository that should receive the bot:

**Repository permissions**

- **Contents** — Read & Write (checkout code, push branches)
- **Issues** — Read & Write (apply labels, post comments, manage assignees)
- **Pull requests** — Read & Write (open PRs, post reviews)

**Organization permissions (optional)**

- **Members** — Read-only. Required only when `respond-to-pr-comment` should allow fork PR requests from members whose webhook `author_association` is not already `OWNER`, `MEMBER`, or `COLLABORATOR`. Set `COGNIX_TRUSTED_GITHUB_ORG` to the GitHub organization slug to enable this membership probe.

**Webhook events**

- `issues`, `issue_comment`, `pull_request`, `pull_request_review`, `pull_request_review_comment`

Note the **App ID** and a generated **private key**. The Vercel webhook uses them to mint installation tokens for repository operations.

## 2. Provision the Vercel webhook control plane

```sh
# From the root of this repo (or your fork)
vercel link
vercel deploy
```

`vercel.json` declares the `api/webhook.py` and `api/cron.py` functions plus the 1-minute cron schedule. Set the project's secrets through the Vercel dashboard:

| Secret / variable | Description |
|---|---|
| `COGNIX_GITHUB_WEBHOOK_SECRET` | Shared HMAC secret configured on the GitHub App's webhook delivery. |
| `COGNIX_GITHUB_APP_ID` | Numeric App ID. |
| `COGNIX_GITHUB_APP_PRIVATE_KEY` | PEM-encoded App private key. |
| `COGNIX_API_KEY` | Cognix API key used to dispatch Cognix cloud agents. |
| `COGNIX_API_BASE_URL` | Defaults to `https://app.cognix.dev/api/v1`. Override for staging. |
| `COGNIX_ENVIRONMENT_ID` | Default Cognix cloud environment UID. |
| `COGNIX_REVIEW_TRIAGE_ENVIRONMENT_ID` | Optional override used by review/triage runs. Falls back to `COGNIX_ENVIRONMENT_ID` when empty. |
| `COGNIX_COMPUTER_USE_ENABLED` | Optional. Set to `true` or `1` to allow computer use for dispatched Cognix runs. Defaults off. |
| `CRON_SECRET` | Required random secret used to authenticate Vercel cron requests. Local development can opt out with `COGNIX_ALLOW_UNAUTHENTICATED_CRON=true`. |
| `GITHUB_API_BASE_URL` | Optional. Defaults to `https://api.github.com`. Override for GitHub Enterprise. |
| `COGNIX_TRUSTED_GITHUB_ORG` | Optional. GitHub organization slug used to verify trusted fork-PR comment triggers when webhook author association is insufficient. |

Provision a Vercel KV resource on the project. Vercel injects `KV_REST_API_URL` / `KV_REST_API_TOKEN` automatically; the cron handler reads them at runtime through `upstash-redis`.

Finally, point the GitHub App's webhook URL at `https://<vercel-project>.vercel.app/api/webhook`. The webhook handler returns `202` for every delivery so the App's "Recent deliveries" UI stays green even when the cron tick is busy.

Fork PR caveat: when a trusted fork PR comment cannot be applied directly to the contributor's head branch, Cognix pushes a branch to the base repository and then attempts to open a follow-up PR against the contributor's fork branch. That fallback requires the GitHub App token to have enough access to create a PR in the fork repository; otherwise Cognix will report the pushed branch and explain that fork access is needed.

## 3. Configure shared Cognix workflow settings (optional)

Repositories can commit `.github/cognix/config.yml` to make workflow-level defaults visible and reviewable in source control. Cognix resolves that file from the consuming repository first and falls back to the bundled [`../.github/cognix/config.yml`](../.github/cognix/config.yml) when absent. Discovery stops at the first existing file — the two locations are not merged. The settings live under `self_improvement` and `triage`:

```yaml
version: 1
self_improvement:
  reviewers:
    - octocat
    - repo-maintainer
  base_branch: auto
triage:
  prior_triage_labels:
    - triaged
  bot_author_allowlist:
    - trusted-intake[bot]
```

`triage.bot_author_allowlist` lets a repository opt specific automation
accounts back into `issues.opened` triage. Other bot-authored issues are
skipped by default.

## 4. Bootstrap triage configuration (optional)

Run the [`bootstrap-issue-config`](../.agents/skills/bootstrap-issue-config/SKILL.md) skill against your repository to seed `.github/issue-triage/config.json` and `.github/STAKEHOLDERS` with sensible defaults derived from your existing labels and CODEOWNERS.
