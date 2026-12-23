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

Study time is extra to the project days. The [study guide](../docs/learning/study-guide.md) has a ten-day calendar.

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
- **Done when:** a merge reaches staging by itself, production waits for approval, and going back to the previous version has been tried.
- **The owner writes:** the permissions of the deployment identity.
- **Needs the owner:** a Google Cloud project with billing, a budget alert, a Neon account, and Go installed.

### 2. Login and access
Google login, the tester list and sessions.
- **Done when:** a listed person enters, others are refused with nothing stored, and removing a tester ends the session.
- **The owner writes:** the tester check.

### 3. Pet core
Pereirinha, its needs, the care buttons, saving and scripted lines.
- **Done when:** the pet changes while the app is closed, and shows the same state on two devices.
- **The owner writes:** how needs fall over time.

### 4. Privacy basics
The notice, account deletion and the security review.
- **Done when:** deleting an account leaves none of its data in our tables, and no user can reach another's. **Only then do colleagues enter.**

## Milestone B

### 5. Knowledge search
The first approved documents, keyword search and a fixed set of test questions.
- **Done when:** the search has a measured score, including questions with no answer.
- **The owner writes:** the search query and five test questions.

### 6. Pet agent
Chat with citations, tools, limits, attack tests, chat deletion and the 30-day cleanup.
- **Done when:** facts are cited, attacks can't break the rules, and the limits stop the spending.
- **The owner writes:** the loop's stop rule and one tool.
- **Needs the owner:** a spend cap on Vertex AI.

### 7. Hybrid search
Search by meaning, combined with keywords.
- **Done when:** both versions are scored on the same questions, and the better one is kept, even if it is the simpler one.
- **The owner writes:** how the two rankings are combined.

## Milestone C

### 8. Terraform setup
The cloud setup described as code, first in staging.
- **Done when:** Terraform manages both environments and its plan shows no unexpected change.
- **The owner writes:** the description of one resource.

### 9. Answer quality
More approved documents, up to the 20 to 50 planned, a larger set of test questions, and fixes for the most common failures.
- **Done when:** scores before and after are recorded, and a drop in quality is noticed before a release.
- **The owner writes:** new test questions, and the fix for one failure.

### 10. Final release
Testers' feedback, better artwork, accessibility, a last security review and the learning summary.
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
