# Tech stack

**Status:** approved. Approved by the owner on 2026-12-23.

What we use, why, the alternative and the cost of the choice.

**Confirmed** means checked in the official docs on 2026-12-23. **To test** means the named spec must confirm it before we build on it.

## Overview

```
Phone browser ──> Cloud Run: one Go service ──> Neon: PostgreSQL
 HTML, CSS, JS      │    │                       pet, sessions, chats, documents
                    │    └──> Vertex AI: Gemini (from day 4)
                    └──> Google login

GitHub Actions ──> staging ──> owner approves ──> production
```

## Application

### Go 1.27
- **Why:** one small program that starts fast, with a strong standard library. Every step of the agent stays visible.
- **Alternative:** Python, with many more AI libraries.
- **Trade-off:** we write the agent loop and RAG evaluation ourselves.

### Standard library for HTTP, HTML and logs
- **Why:** `net/http` and `html/template` cover this app, and templates escape text by default. `log/slog` writes structured logs.
- **Alternative:** Gin, Echo or Chi.
- **Trade-off:** a little more code for shared steps such as checking the session.

### Plain HTML, CSS and JavaScript, served by the Go program
- **Why:** no build step. A single origin means simpler cookies and no cross-site setup.
- **Alternative:** a separate static site, or React.
- **Trade-off:** a visual change needs a new deployment.

### `pgx` and hand-written SQL
- **Why:** the SQL is visible, which matters for learning search and access control.
- **Alternative:** an ORM such as GORM, or generated code with `sqlc`.
- **Trade-off:** more typing for simple queries.

### `goose` (database changes)
- **Why:** each change is a numbered SQL file, so every environment has the same tables.
- **Alternative:** running SQL by hand, or `golang-migrate`.
- **Trade-off:** going back to an older build only works if the new tables still suit it, so removals happen in a later release.

## Login

### Google OpenID Connect, handled by the server
- **Why:** Google proves who the person is, and we store no password. We ask only for `openid` and `email`.
- **Alternative:** Firebase Authentication, with less code but one more service.
- **Trade-off:** we must check the returned token and the login request ourselves. We use `golang.org/x/oauth2` and `go-oidc`, not our own cryptography.

### Sessions in the database
- **Why:** removing a tester takes effect at once. The cookie holds a random value, and the database only its hash.
- **Alternative:** a signed token (JWT), which needs no lookup but is hard to cancel.
- **Trade-off:** one small query on each request.

## Data

### Neon PostgreSQL
- **Why:** real PostgreSQL that sleeps when unused, for free. Cloud SQL has no always-free tier.
- **Alternative:** Cloud SQL, or Firestore.
- **Trade-off:** another provider holds user data, and we must store its password.
- **Confirmed limits:** per project, 1 GB of storage, 100 compute hours and 5 GB of outgoing traffic a month. Up to 6 hours of change history.
- **Two projects,** one for staging and one for production, so their data and passwords never mix.

### Search: full-text first, `pgvector` later
- **Why:** both live in the same database, and measuring one before the other shows what each adds.
- **Alternative:** a separate vector database, or Google's managed RAG.
- **Trade-off:** we split and rank the documents ourselves.
- **Confirmed:** `pgvector` is on every Neon plan.
- **To test in `knowledge_search`:** Portuguese word forms and accents.

## Google Cloud

### Cloud Run
- **Why:** it runs a container, scales to zero and has a free allowance.
- **Alternative:** a small virtual machine or Kubernetes, both with more to maintain.
- **Trade-off:** the first request after idle time is slower, and Neon has to wake too.
- **Confirmed free allowance a month:** 2 million requests, 180,000 vCPU-seconds and 360,000 GB-seconds.
- **Setup:** at most one or two instances, so a mistake or an attack can't raise the bill much.

### Region: São Paulo (`southamerica-east1`), next to Neon's `aws-sa-east-1`
- **Why:** close to the users, app and database near each other, and stored data stays in Brazil. **Confirmed:** Neon has this region.
- **Alternative:** `us-central1`, cheaper once past the free allowance.
- **Trade-off:** a higher price per unit. **To test in `cloud_foundation`:** how the free allowance applies here.

### Vertex AI Gemini, with the model name in the settings
- **First choice:** `gemini-3.5-flash-lite`, which the LGPD auditor already uses with tools.
- **Why Vertex AI:** it needs no key on Cloud Run, and avoids the free Gemini API, whose data may be used to improve Google's products.
- **Alternative:** Claude or another model. We keep the model behind a small interface, so it can be swapped.
- **Trade-off:** it costs money, so it needs limits and a spend cap.
- **To test in `pet_agent`:** the region that processes the chats, how long Google keeps them, the price and the quality in Portuguese.
- **Client:** Google's `genai` library for Go.

### Secret Manager
- **Why:** secrets stay out of the code, and access is granted to one identity at a time.
- **Confirmed:** 6 active versions are free. We need 4: the database address and the login secret, for each environment.
- **Alternative:** plain environment variables, visible to anyone who can view the service.
- **Trade-off:** old versions must be disabled when a secret changes.

### Artifact Registry
- Stores the container images. **Confirmed:** 0.5 GB is free, so old images are deleted automatically, keeping those needed to go back.

### Cloud Scheduler (day 4)
- Starts the daily deletion of messages older than 30 days. **To test in `pet_agent`:** the free allowance.

### Setup scripts first, Terraform later
- **Why:** running each `gcloud` command once shows what every piece does.
- **Alternative:** Terraform from day 1, which is repeatable and valued in DevOps, but one more thing to learn in a tight first day.
- **Trade-off:** changes made by hand can drift from the scripts. Terraform replaces them in `terraform_setup`, on days 6 and 7.

## Delivery and quality

### GitHub Actions with Workload Identity Federation
- **Why:** free for public repos. GitHub gets a short-lived Google login, so there is no key to steal.
- **Alternative:** Cloud Build, or a stored service account key.
- **Trade-off:** more setup. Google must accept only this repo, and only `main` for deployments.

### Checks on every pull request

| Tool | What it catches |
|---|---|
| `gofmt`, `go vet`, `staticcheck` | Format and common mistakes |
| `go test -race` | Wrong behavior and unsafe parallel code |
| `govulncheck` | Known vulnerabilities in code we actually call |
| `gitleaks` | Committed secrets |

Database tests run against a temporary PostgreSQL in Docker, on GitHub and on this computer.

## What this computer needs

| Tool | State on 2026-12-23 |
|---|---|
| Docker, Google Cloud CLI, GitHub CLI | Installed |
| Go | **Missing.** Installed in `cloud_foundation` |

## Settings and dependencies

- `go.mod` and `go.sum` list and lock the libraries. They do the job of Python's `requirements.txt`.
- `.env` holds this computer's settings and is never committed. `.env.example` shows the names.

## Not in the MVP

Kubernetes, Redis, a vector database, agent frameworks, front-end frameworks and a custom domain.

## Sources

- [Go releases](https://go.dev/dl/)
- [Google Cloud free tier](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [Neon plans](https://neon.com/docs/introduction/plans), [regions](https://neon.com/docs/introduction/regions) and [pgvector](https://neon.com/docs/extensions/pgvector)
- [Gemini API data policy](https://ai.google.dev/gemini-api/docs/logs-policy)
- [Vertex AI data governance](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance)
