# Initial requirements

**Status:** approved by the owner on 2026-12-23.

What we want to build and why. It feeds `constitution.md`, `tech-stack.md` and `roadmap.md`, which are written in the next stage. Each spec later turns part of this page into detailed requirements.

## 1. Purpose

A mobile-first web app in which a tester looks after a virtual pet and talks to it about Rio's history, urbanism, and the work of CPAP at Instituto Pereira Passos (IPP).

It is a personal, unofficial prototype for a small team, and a learning project. When speed or scope conflicts with understanding, understanding wins.

**The owner wants to learn:** GCP and cloud DevOps, agent development, and RAG. The front end is secondary.

**Not a goal:** scaling, or replacing any official IPP channel.

## 2. Decisions so far

| Topic | Decision | Why | What we give up |
|---|---|---|---|
| Backend | Go only | One small service, and every step of the agent and RAG is visible | Python's ready-made AI tools |
| Front end | Plain HTML, CSS and JavaScript | No build step, less to maintain | Framework conveniences |
| Hosting | Cloud Run on GCP | Free allowance, no server to manage, close to Google login | Delay on the first request after idle time |
| Database | PostgreSQL on Neon | Free plan. Cloud SQL has no always-free tier | A second provider holds user data, and we must store its secret |
| AI model | Low-cost Gemini on Vertex AI | Google may use data from the free Gemini API to improve its products | A few dollars a month |
| Knowledge | 20 to 50 approved public documents, with citations | Answers can be checked | Time spent curating |
| Search | Keyword first, then hybrid | We can measure what embeddings add | Two steps |
| Agent | May request pet actions through tools | Teaches safe write access | More security tests |
| Chat history | 30 days, and users can delete it | Keeps less personal data | Long-term memory |
| Access | Tester list in our database | Tested by our own code, changed without a deployment | A little more to build |
| Deployment | Staging, then approval for production | Teaches how to promote a release | Two environments to set up |
| Artwork | SVG drawn in code, improved later | Free, light and easy to change | A simpler look at first |
| Identity | Public repo, unofficial app, no IPP or city logos | Works as a portfolio | No institutional weight |
| Cost | At most US$ 5 a month | Forces low-cost design | Message limits |

## 3. The two releases

Five days in total: the expanded MVP continues from the 2-day one. The owner may stop, or replan, after day 2. A day means 3 to 4 hours of the owner's time.

| | 2-day MVP | 5-day expanded MVP |
|---|---|---|
| Goal | A pet in the cloud, safe for real testers | A pet that answers from sources and can act |
| Users | Owner and 2 or 3 colleagues | The full tester list |
| Pet | Pereirinha, needs, care buttons, saved state | The same, plus actions requested in chat |
| Dialog | Scripted lines, no free text | AI chat with citations |
| Cloud | CI, staging, approved production | The same, plus Vertex AI, spend cap and cleanup job |
| Privacy | Notice, tester list, account deletion | The same, plus chat deletion and 30-day limit |
| Personal data | Email, Google ID, sessions, pet state | The same, plus chats |

### Proposed specs

| Day | Spec | Result |
|---|---|---|
| 1 | `cloud_foundation` | Repo, CI, two environments, a Go page online |
| 1 | `login_and_access` | Google login, tester list, sessions |
| 2 | `pet_core` | Character screen, needs, care, saving, scripted lines |
| 2 | `privacy_basics` | Notice, account deletion, security checks. **Testers enter only after this** |
| 3 | `knowledge_search` | First documents, keyword search, test questions |
| 4 | `pet_agent` | Chat, tools, limits, attack tests, chat deletion and the 30-day cleanup |
| 5 | `hybrid_search` | Embeddings, compared with keyword search |

### If time runs out

The plan is tight, mainly because cloud and login setup has many manual steps.

- **2-day MVP, cut in this order:** animations, the character screen, all but one need, the separate staging environment.
- **5-day MVP, cut in this order:** hybrid search, write tools (keeping the read-only ones), number of documents.
- **Never cut:** the tester list, account and chat deletion, secret handling, the tests for these, and spending limits.

## 4. Functional requirements

**[2]** is for the 2-day MVP and **[5]** for the expanded one.

### Access
- **F1 [2]** Users sign in with Google. We ask only for identity and email.
- **F2 [2]** Only verified emails on the tester list can enter. Others see a polite refusal, and we store nothing about them.
- **F3 [2]** The owner can add or remove a tester without a deployment. Removal ends that person's sessions.

### Pet
- **F4 [2]** The user picks a character. The MVP has only Pereirinha, and a new one can be added without changing the game rules.
- **F5 [2]** The pet has energy, mood and curiosity. They fall slowly, also while the app is closed.
- **F6 [2]** Feed, play and talk restore them. Neglect makes the pet sleepy or sad. It never dies.
- **F7 [2]** The pet's state is saved, and is the same on any device.
- **F8 [2]** Pereirinha speaks scripted lines that fit its state.

### Chat
- **F9 [5]** The user can write to Pereirinha in Portuguese and gets an answer in character.
- **F10 [5]** Factual answers about Rio, urbanism, IPP or CPAP use the approved documents and cite them.
- **F11 [5]** With no good source, Pereirinha says it doesn't know.
- **F12 [5]** It politely steers other subjects back to its themes, and gives no opinion on current politicians or parties.
- **F13 [5]** It is honest about Pereira Passos's reforms, including the demolitions and the people they displaced.
- **F14 [5]** The model can request pet actions from a short fixed list. The server applies the same rules as for the buttons.
- **F15 [5]** The user can resume recent conversations.

### Privacy controls
- **F16 [2]** Before first use, a short notice in Portuguese explains what is stored, why, where, for how long, and who receives it. It is updated before chat opens.
- **F17 [2]** The user can delete the account and all its data from the app.
- **F18 [5]** The user can delete the chats alone. Messages older than 30 days are deleted automatically.

## 5. Security and privacy

- **S1** The user's identity always comes from the session, never from the browser's data or the model.
- **S2** One user can never read or change another's data. Every data route has a test for this.
- **S3** Text from users, documents and the model is untrusted. It is never run as code or shown as raw HTML.
- **S4** Limits on the agent live in Go code, not in the prompt.
- **S5** Logs never contain messages, emails, tokens or secrets.
- **S6** No secret or tester email enters the repo. GitHub signs in to GCP without a stored key.
- **S7** Staging has its own database and secrets, and holds no real testers' data.
- **S8** Each service identity has only the permissions it needs.
- **S9** The chat warns users not to share personal or sensitive data.

**To resolve in `privacy_basics`:** in which countries Google and Neon process the data, and what the LGPD requires for that. Neon has a São Paulo region, and its free plan keeps up to 6 hours of change history, so deleted data can survive that long. Both were checked in Neon's docs on 2026-12-23.

## 6. Quality

- **Q1** Every requirement in a spec has a check in its `validation.md`.
- **Q2** Unit tests need no network or credentials. A scripted model replaces Gemini.
- **Q3** Nothing reaches `main` without a pull request and passing checks: format, lint, tests, known vulnerabilities and leaked secrets.
- **Q4** Production gets the same build that passed in staging, and can go back to the previous one.
- **Q5** RAG is measured with a fixed set of questions, including some with no answer in the documents.
- **Q6** Attack tests cover attempts to change the rules, reach another user's data or trigger forbidden actions.
- **Q7** The app works on a 360 px wide phone, with a keyboard, and with reduced motion.

## 7. Cost

Planning estimate: about 5,000 tokens in and 400 out per message, or US$ 0.0025 at the `gemini-3.5-flash-lite` prices recorded in the LGPD auditor. US$ 5 would then pay for about 2,000 messages. We measure the real figure in `pet_agent`.

- **C1** 20 messages a day per user, and 1,500 a month for everyone (about US$ 3.75).
- **C2** Limits on steps and tokens for each answer.
- **C3** A spend cap on Vertex AI, and budget alerts for the whole project.
- **C4** When a limit is reached, chat pauses with a friendly message and the pet still works.

## 8. How we work

Based on the LGPD auditor.

- Each spec has a folder, `specs/YYYY-MM-DD_spec_name/`, with `specs.md`, `plan.md`, `tasks.md` and `validation.md`.
- **Four approvals per spec:** requirements, plan, each task, final result. No code without an approved spec.
- Claude writes most of the code. The owner writes small key parts, with tests ready to check them.
- Every important choice explains why, the alternative and the trade-off.
- `REVIEW:` marks code the owner must understand, and each one becomes a question in `docs/learning/review-questions.md`.
- `docs/learning/dayN.md` records what was learned and what to be able to explain in an interview.
- Each `plan.md` ends with further reading.
- The app is in Brazilian Portuguese. Code, docs and commits are in English.

**Suggested parts for the owner to write**

| Spec | Part | Teaches |
|---|---|---|
| `cloud_foundation` | The permissions of the deployment identity | Least privilege |
| `login_and_access` | The tester check | Authentication versus authorization |
| `pet_core` | How needs fall over time | Pure functions and Go tests |
| `knowledge_search` | The search query and five test questions | Ranking and evaluation |
| `pet_agent` | The loop's stop rule and one tool | How agents work and fail |
| `hybrid_search` | Combining the two rankings | Hybrid search |

## 9. Accounts

- GitHub: the personal account, `leoaucar`.
- GCP: a new project on the personal account, with its own `gcloud` configuration folder. The computer's default folder belongs to work and must not be used.

## 10. Not in the MVP

Other finished characters, internal IPP documents, live figures from DataRio or its dashboards, real data about citizens, quizzes and levels, push notifications, voice, offline use, an admin screen, and a custom domain.

## 11. Knowledge sources

CPAP is the *Coordenadoria de Pesquisa, Avaliação e Políticas Públicas*. Confirmed by the owner on 2026-12-23.

| Priority | Source | Where |
|---|---|---|
| 1 | Territórios Sociais | DataRio and IPP's website |
| 1 | Monitora Rio | DataRio, to confirm |
| 1 | Observatório da População Idosa | DataRio, to confirm |
| 1 | Painel da Geografia Econômica | DataRio, to confirm |
| 2 | SIURB, important for IPP but less so for CPAP | [siurb.rio](https://siurb.rio/) |
| 2 | Pereira Passos and Rio's urban history | To be chosen |

**Dashboards are not documents.** RAG searches text, so it can use a dashboard's description, method and reports, but not its charts. Pereirinha explains what a dashboard shows and links to it. It doesn't quote live figures.

Claude suggests the documents, and the owner approves each one. This happens in `knowledge_search`.

## 12. Open questions

| # | Question | Default if not changed |
|---|---|---|
| O1 | Are the message limits right? | 20 a day per user, 1,500 a month in total |
| O2 | What are the other characters? | The owner describes them after the MVP |

## 13. First readings

- **Go:** [A Tour of Go](https://go.dev/tour/)
- **Cloud Run:** [What is Cloud Run](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
- **Login:** [Google's OpenID Connect guide](https://developers.google.com/identity/openid-connect/openid-connect)
- **Agents:** [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- **AI security:** [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/)
- **Search:** [PostgreSQL full-text search](https://www.postgresql.org/docs/current/textsearch.html), then [pgvector](https://github.com/pgvector/pgvector)
- **Privacy:** [LGPD, Law 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
