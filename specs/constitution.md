# Constitution

**Status:** approved. Approved by the owner on 2026-12-23.

The rules every spec, plan and line of code must follow. If a spec conflicts with this file, the spec changes, not the rule. Changing a rule takes its own pull request and the owner's approval.

## Purpose

A virtual pet that talks about Rio's history, urbanism and the work of CPAP/IPP. It exists so its owner can learn cloud DevOps on GCP, agents and RAG. **When speed or scope conflicts with understanding, understanding wins.**

## Process

1. **No code without an approved spec.** If the code shows that the plan is wrong, stop, update the documents, get approval, then continue.
2. **The owner decides.** Important choices are presented with the reason, the alternative and the trade-off. Only the owner marks a spec as `approved` or `done`.

## Learning

3. **Every spec teaches something named.** It states its learning goals, and it closes only after the owner has explained the main ideas in their own words. If something is unclear, we go over it again before moving on.
4. **The owner builds key parts.** Each spec leaves at least one small part of the real code to the owner, with tests ready. Claude gives hints first, and the solution only when asked.
5. **Practice comes before more reading.** Each spec has at least one exercise: predict, build, break, decide or explain. Breaking things on purpose happens only in staging or on the owner's computer.
    - Every exercise is reviewed: the owner presents it, Claude corrects it, and the owner presents a revised version.
    - It is done only after that last step. If the first version needs no correction, it is done at once.
6. **Study comes before each spec.** Every reading and exercise has a priority (P1 to P3), an estimated time and something to look for.
    - A spec's P1 readings and exercises must be done before it is planned or built. Its requirements may be drafted earlier.
    - Claude checks this with the owner at the start of the spec, and the result is recorded in its `validation.md`.
    - If something is missing, we do it together first. Only the owner can waive an item, and the reason is recorded.
    - Each project day ends with the study list for the next one.
7. **Learning leaves a record.** `REVIEW:` points become questions, each project day gets a note, and real study times correct the estimates.

The plan, with readings, exercises and times, is in the [study guide](../docs/learning/study-guide.md). It can change without changing this file.

## Privacy

8. **Collect only what a feature needs.** Every stored personal field has a purpose and a deletion rule in its spec.
9. **People can leave.** Users can delete their data from the app. No real tester enters before the notice and account deletion work.
10. **Personal data stays in the database,** apart from the chat text sent to the AI model. It never appears in logs, error messages, test data or the repo. Staging has no real testers' data.

## Security

11. **Identity comes from the session.** It never comes from a request field, a URL or the model.
12. **Text from users, documents and the model is untrusted.** It is never run as code or shown as raw HTML.
13. **Limits on the agent live in code and permissions, not in prompts.** The model may only request actions from a fixed list, and the server decides.
14. **Each identity gets the least access it needs.** No secrets in the repo, and no long-lived Google keys anywhere.

## Honesty

15. **Facts about Rio, IPP and CPAP cite an approved public document.** Without one, Pereirinha says it doesn't know.
16. **The app is unofficial and says so.** It uses no IPP or city logos and never speaks for them.
17. **Misses are reported.** Failed checks and weak results are recorded as they are.

## Design

18. **Simple, readable code.** One service, few dependencies, and no framework that hides the agent or RAG.
19. **The rules don't depend on platforms.** Pet and agent logic don't import database, Google or HTTP code, so they can be tested alone.
20. **The pet works without AI.** If the model fails or the budget ends, only chat pauses.
21. **Cost has a hard limit.** At most US$ 5 a month, enforced in our code and by a spend cap.

## Quality

22. **Testing.**
    - Every requirement has a check in `validation.md`.
    - Unit tests need no network and no credentials.
    - A bug fix starts with a test that fails.
    - Tests for access, data separation, deletion, agent limits and citations are never skipped or weakened to make a build pass.
23. **Continuous integration.** Nothing reaches `main` without a pull request and passing checks. One branch per spec.
24. **Delivery.** Production gets the exact build tested in staging, after the owner approves it, and can go back to the previous one.
25. **Documentation.** Docs change in the same pull request as the code, and the README's commands work as written.
