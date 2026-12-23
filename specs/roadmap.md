# Roadmap

**Status:** approved. Approved by the owner on 2026-12-23.

The order of the specs. Each `specs.md` holds the real requirements and wins over this page. A day means 3 to 4 hours of the owner's time.

## Three milestones

| | A: 2-day MVP | B: 5-day expanded MVP | C: 10-day final MVP |
|---|---|---|---|
| Result | A pet in the cloud, safe for real testers | The same pet, answering from sources and able to act | The same features, more reliable and better understood |
| Specs | 1 to 4 | 1 to 7 | 1 to 10 |
| Users | Owner and 2 or 3 colleagues | The full tester list | The full tester list |
| Learning | Cloud, CI/CD, login, privacy | RAG, agents, AI security | Terraform, evaluation, and time to digest |
| AI cost | None | Up to US$ 5 a month | Up to US$ 5 a month |

**Each milestone continues from the one before.** After A and after B, the owner decides whether to stop, continue or replan. Days 6 to 10 add few new features on purpose, to leave room for study. The days don't need to be in a row.

## Specs

Study time is extra to the project days. The [study guide](../docs/learning/study-guide.md) has a calendar of what to do before each day, and what to look for in each item. If an item changes, both pages change.

| # | Day | Spec | Status |
|---|---|---|---|
| 1 | 1 | `cloud_foundation` | next |
| 2 | 1 | `login_and_access` | not started |
| 3 | 2 | `pet_core` | not started |
| 4 | 2 | `privacy_basics` | not started |
| | | **A is ready. Stop, continue or replan** | |
| 5 | 3 | `knowledge_search` | not started |
| 6 | 4 | `pet_agent` | not started |
| 7 | 5 | `hybrid_search` | not started |
| | | **B is ready. Stop, continue or replan** | |
| 8 | 6–7 | `terraform_setup` | not started |
| 9 | 8–9 | `answer_quality` | not started |
| 10 | 10 | `final_release` | not started |
| | | **C is ready** | |

A spec's folder gets its date when it is created: `specs/YYYY-MM-DD_spec_name/`.

## Milestone A

### 1. Cloud foundation
A Go page online in staging and production, delivered by GitHub.
- **Before this spec (2 h):**
  - [A Tour of Go](https://go.dev/tour/): "Basics" and "Methods and interfaces" (90 min)
  - [What is Cloud Run](https://cloud.google.com/run/docs/overview/what-is-cloud-run) (15 min)
  - **Explain:** draw the path of a code change, from your computer to production (15 min)
- **Done when:** a merge reaches staging by itself, production waits for approval, and going back to the previous version has been tried.
- **The owner writes:** the permissions of the deployment identity.
- **Needs the owner:** a Google Cloud project with billing, a budget alert, a Neon account, and Go installed.

### 2. Login and access
Google login, the tester list and sessions.
- **Before this spec (45 min):**
  - [Google's OpenID Connect guide](https://developers.google.com/identity/openid-connect/openid-connect), server flow (30 min)
  - **Explain:** authentication versus authorization, with a tester who was removed (15 min)
- **Done when:** a listed person enters, others are refused with nothing stored, and removing a tester ends the session.
- **The owner writes:** the tester check.

### 3. Pet core
Pereirinha, its needs, the care buttons, saving and scripted lines.
- **Before this spec (30 min):**
  - [Add a test](https://go.dev/doc/tutorial/add-a-test) (15 min)
  - **Decide:** how can a pet get hungry while no program is running? (15 min)
- **Done when:** the pet changes while the app is closed, and shows the same state on two devices.
- **The owner writes:** how needs fall over time.

### 4. Privacy basics
The notice, account deletion and the security review.
- **Before this spec (50 min):**
  - [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm), articles 6, 7, 18 and 33 (30 min)
  - **Explain:** list each personal field we store, why, and when it is deleted (20 min)
- **Done when:** deleting an account leaves none of its data in our tables, and no user can reach another's. **Only then do colleagues enter.**

## Milestone B

### 5. Knowledge search
The first approved documents, keyword search and a fixed set of test questions.
- **Before this spec (1 h 05):**
  - [PostgreSQL text search: introduction](https://www.postgresql.org/docs/current/textsearch-intro.html) (20 min)
  - [Controlling text search](https://www.postgresql.org/docs/current/textsearch-controls.html) (25 min)
  - **Predict:** write three questions that keyword search will answer badly (20 min)
- **Done when:** the search has a measured score, including questions with no answer.
- **The owner writes:** the search query and five test questions.

### 6. Pet agent
Chat with citations, tools, limits, attack tests, chat deletion and the 30-day cleanup.
- **Before this spec (1 h 20):**
  - [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (30 min)
  - [Prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) (15 min)
  - [Excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) (15 min)
  - **Explain:** act out the agent loop on paper for "brinca comigo?" (20 min)
- **Done when:** facts are cited, attacks can't break the rules, and the limits stop the spending.
- **The owner writes:** the loop's stop rule and one tool.
- **Needs the owner:** a spend cap on Vertex AI.

### 7. Hybrid search
Search by meaning, combined with keywords.
- **Before this spec (40 min):**
  - [pgvector's README](https://github.com/pgvector/pgvector): querying, indexing and hybrid search (25 min)
  - **Predict:** which of the questions that failed in spec 5 will embeddings fix? (15 min)
- **Done when:** both versions are scored on the same questions, and the better one is kept, even if it is the simpler one.
- **The owner writes:** how the two rankings are combined.

## Milestone C

### 8. Terraform setup
The cloud setup described as code, first in staging.
- **Before this spec (25 min):**
  - [What is Terraform](https://developer.hashicorp.com/terraform/intro) (10 min)
  - **Predict:** what will `terraform plan` show for the setup we made by hand? (15 min)
- **Done when:** Terraform manages both environments and its plan shows no unexpected change.
- **The owner writes:** the description of one resource.

### 9. Answer quality
More approved documents, up to the 20 to 50 planned, a larger set of test questions, and fixes for the most common failures.
- **Before this spec (30 min):**
  - **Decide:** read ten weak test answers and group them by cause (30 min)
- **Done when:** scores before and after are recorded, and a drop in quality is noticed before a release.
- **The owner writes:** new test questions, and the fix for one failure.

### 10. Final release
Testers' feedback, better artwork, accessibility, a last security review and the learning summary.
- **Before this spec (20 min):**
  - **Explain:** rehearse a five-minute demo, including one thing that doesn't work well (20 min)
- **Done when:** every requirement has a result, going back to the previous version works, and the owner has given the demo.

## If time runs out

- **A, cut in this order:** animations, the character screen, all but one need, the separate staging environment.
- **B, cut in this order:** hybrid search, write tools, number of documents.
- **C, cut in this order:** artwork, number of documents, Terraform in production.
- **Never cut:** the tester list, deletion, secret handling, their tests, and spending limits.

## Later

Each gets its own spec.

- More characters.
- Live figures from DataRio, as an agent tool.
- Knowledge as food: quizzes, experience and levels.
