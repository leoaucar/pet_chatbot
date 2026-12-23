# Constitution

**Status:** draft, waiting for the owner's approval.

The rules every spec, plan and line of code must follow. If a spec conflicts with this file, the spec changes, not the rule. Changing a rule takes its own pull request and the owner's approval.

## Purpose

A virtual pet that talks about Rio's history, urbanism and the work of CPAP/IPP. It exists so its owner can learn cloud DevOps on GCP, agents and RAG. **When speed or scope conflicts with understanding, understanding wins.**

## Process

1. **No code without an approved spec.** If the code shows that the plan is wrong, stop, update the documents, get approval, then continue.
2. **The owner decides.** Important choices are presented with the reason, the alternative and the trade-off. Only the owner marks a spec as `approved` or `done`.

## Privacy

3. **Collect only what a feature needs.** Every stored personal field has a purpose and a deletion rule in its spec.
4. **People can leave.** Users can delete their data from the app. No real tester enters before the notice and account deletion work.
5. **Personal data stays in the database,** apart from the chat text sent to the AI model. It never appears in logs, error messages, test data or the repo. Staging has no real testers' data.

## Security

6. **Identity comes from the session.** It never comes from a request field, a URL or the model.
7. **Text from users, documents and the model is untrusted.** It is never run as code or shown as raw HTML.
8. **Limits on the agent live in code and permissions, not in prompts.** The model may only request actions from a fixed list, and the server decides.
9. **Each identity gets the least access it needs.** No secrets in the repo, and no long-lived Google keys anywhere.

## Honesty

10. **Facts about Rio, IPP and CPAP cite an approved public document.** Without one, Pereirinha says it doesn't know.
11. **The app is unofficial and says so.** It uses no IPP or city logos and never speaks for them.
12. **Misses are reported.** Failed checks and weak results are recorded as they are.

## Design

13. **Simple, readable code.** One service, few dependencies, and no framework that hides the agent or RAG.
14. **The rules don't depend on platforms.** Pet and agent logic don't import database, Google or HTTP code, so they can be tested alone.
15. **The pet works without AI.** If the model fails or the budget ends, only chat pauses.
16. **Cost has a hard limit.** At most US$ 5 a month, enforced in our code and by a spend cap.

## Quality

17. **Testing.**
    - Every requirement has a check in `validation.md`.
    - Unit tests need no network and no credentials.
    - A bug fix starts with a test that fails.
    - Tests for access, data separation, deletion, agent limits and citations are never skipped or weakened to make a build pass.
18. **Continuous integration.** Nothing reaches `main` without a pull request and passing checks. One branch per spec.
19. **Delivery.** Production gets the exact build tested in staging, after the owner approves it, and can go back to the previous one.
20. **Documentation.** Docs change in the same pull request as the code, and the README's commands work as written.
