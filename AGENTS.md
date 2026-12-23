# Instructions for coding agents

Pereirinha: a virtual pet that talks about Rio's history, urbanism and CPAP/IPP. A personal, unofficial learning project.

## Read first

1. `specs/constitution.md`: the rules. They win over everything else.
2. `specs/requirements.md`: what we are building.
3. `specs/tech-stack.md` and `specs/roadmap.md`: the tools and the order.
4. The folder of the spec you're working on.
5. `docs/learning/next-session.md`: where we stopped. Update it at the end of each session.

## Spec-driven development

Each spec is a folder, `specs/YYYY-MM-DD_spec_name/` (date created, never renamed):

- `specs.md`: what and why, with numbered requirements.
- `plan.md`: how. Design, choices, risks and further reading.
- `tasks.md`: ordered tasks, each with its requirements, a "done when", its `REVIEW:` points and any part the owner writes.
- `validation.md`: a check for each requirement, how to run it, and the real result.

**Stop for the owner's approval** after `specs.md`, after the plan, tasks and checks, after each task, and after the results. The status line at the top of `specs.md` is `draft`, `approved`, `implementing` or `done`. Only the owner approves.

## Learning mode

- Follow `docs/learning/study-guide.md`. Run the daily routine: recall, predict, explain back, prepare the next day.
- **End every project day with the study list for the next one:** at most the items in the calendar, with links, times and what to look for. Adapt it to what was hard that day, and mark P1. Save it in `dayN.md`.
- Review every exercise in the steps of the study guide: present, correct, revise, present again, record. Say what is right first, give hints and not the answer, and never write the revised version for the owner. An exercise counts as done only after this.
- At the start of a day, ask which items were done, and log the real times. **Don't plan or build a spec until its P1 items are done** (constitution, rule 6). If one is missing, do it together first. Record the check in the spec's `validation.md`.
- In each `specs.md`, name the learning goals. In each `plan.md`, update the readings and exercises, with priority, time and what to look for. Check that links work.
- Before closing a spec, ask its "Can you explain it?" question. Help with gaps, and don't treat it as an exam.
- Explain each important choice: why, the alternative and the trade-off.
- Leave the owner the parts marked in `tasks.md`, with failing tests ready. Give hints first, and the solution only when asked.
- Mark code the owner must understand with `// REVIEW: <one-line reason>` and add it as a question to `docs/learning/review-questions.md`.
- At the end of each project day, write `docs/learning/dayN.md`: what was learned, surprises, and what to be able to explain in an interview.
- The front end needs less discussion. Cloud, agent and RAG choices always involve the owner.

## Safety

- **Google Cloud:** the default `gcloud` folder on the owner's computer belongs to work. Set `CLOUDSDK_CONFIG` to this project's folder before every `gcloud` command or Google library call.
- Ask before anything that creates cost, changes permissions or touches production.
- Never print, log or commit secrets, tester emails or chat text.
- Use invented people in tests, with `example.com` emails.
- Report failed checks as failed, with the output.

## Language

The app and Pereirinha speak Brazilian Portuguese. Code, docs and commits are in English.
