# Roadmap

**Status:** draft, waiting for the owner's approval.

The order of the specs. Each `specs.md` holds the real requirements and wins over this page. A day means 3 to 4 hours of the owner's time.

## Two options

| | Option A: 2-day MVP | Option B: 5-day expanded MVP |
|---|---|---|
| Result | A pet in the cloud, safe for real testers | The same pet, answering from sources and able to act |
| Specs | 1 to 4 | 1 to 7 |
| Users | Owner and 2 or 3 colleagues | The full tester list |
| Learning | Cloud, CI/CD, login, privacy | The same, plus RAG, agents and AI security |
| AI cost | None | Up to US$ 5 a month |

**B continues from A, so no choice is needed now.** After spec 4, the owner decides whether to stop, continue or replan.

## Specs

Study time is extra to the project days. P1 comes before the spec, and P2 during it. The [study guide](../docs/learning/study-guide.md) has the details.

| # | Day | Spec | Study: P1 | Study: P2 | Status |
|---|---|---|---|---|---|
| 1 | 1 | `cloud_foundation` | 2 h | 1 h 15 | next |
| 2 | 1 | `login_and_access` | 45 min | 1 h | not started |
| 3 | 2 | `pet_core` | 30 min | 35 min | not started |
| 4 | 2 | `privacy_basics` | 50 min | 20 min | not started |
| | | **Decision: stop, continue or replan** | | | |
| 5 | 3 | `knowledge_search` | 1 h 05 | 45 min | not started |
| 6 | 4 | `pet_agent` | 1 h 20 | 1 h 05 | not started |
| 7 | 5 | `hybrid_search` | 40 min | 25 min | not started |

A spec's folder gets its date when it is created: `specs/YYYY-MM-DD_spec_name/`.

## Option A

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

## Option B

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

## If time runs out

- **Option A, cut in this order:** animations, the character screen, all but one need, the separate staging environment.
- **Option B, cut in this order:** hybrid search, write tools, number of documents.
- **Never cut:** the tester list, deletion, secret handling, their tests, and spending limits.

## Later

Each gets its own spec.

- Terraform for the cloud setup.
- Better artwork for Pereirinha.
- More characters.
- Live figures from DataRio, as an agent tool.
- Knowledge as food: quizzes, experience and levels.
