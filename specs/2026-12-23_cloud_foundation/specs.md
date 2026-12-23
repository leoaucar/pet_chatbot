# Spec 1: `cloud_foundation`

**Status:** draft, waiting for the owner's approval.

## What and why

A simple page in Portuguese, online in staging and production, delivered by GitHub. It has no pet and no login yet.

We build the delivery path first because everything else travels through it. Problems with accounts, permissions or cost are easier to solve while the app is almost empty.

## Learning goals

After this spec, the owner can explain:

1. How a code change reaches production, and where a bad one is stopped.
2. How GitHub enters Google Cloud without a stored key.
3. What each identity may do, and why it can't do more.
4. What "scales to zero" means for cost and speed.

**Before planning:** the P1 items of this spec in the [study guide](../../docs/learning/study-guide.md) (2 h), with the exercise presented, corrected and presented again.

**The owner writes:** the permissions of the deployment identity.

## Requirements

### The page
- **R1** Each environment has a public HTTPS address that shows a short page in Portuguese, with the "unofficial" notice.
- **R2** Staging is clearly labelled as a test environment.
- **R3** A health address says whether the app and its database are working. It reveals no internal detail, such as an error message or address.
- **R4** The page has basic browser protections: it can't be placed inside another site, and it loads scripts only from its own address.

### Checks
- **R5** Every pull request runs the format, lint, test, vulnerability and leaked-secret checks.
- **R6** `main` accepts changes only through a pull request with passing checks, for the owner too.
- **R7** Checks on pull requests can't reach Google Cloud or any secret, because anyone can open one in a public repo.

### Delivery
- **R8** A merge into `main` reaches staging without manual steps.
- **R9** Production waits for the owner's approval, then receives the same build that is in staging.
- **R10** If the new version isn't healthy, the delivery fails visibly and the version before it keeps serving users.
- **R11** The owner can return production to the previous version in under 5 minutes, by following written steps.

### Security
- **R12** There are no long-lived Google keys on GitHub, in the repo or in the app.
- **R13** Google accepts deployments only from this repo's `main` branch.
- **R14** The app and the deployment use different identities, each with only the permissions it needs. Staging's identities can't touch production.
- **R15** Each environment has its own database and its own secrets, kept out of the repo and the logs.
- **R16** No command in this project uses or changes the work `gcloud` setup.

### Cost
- **R17** A budget sends alerts to the owner, and the number of running copies of the app is limited.
- **R18** With no visitors, the app stops running and has no compute cost.

### Repeating it
- **R19** The setup is written as commented scripts that are safe to run again. Manual steps are listed.
- **R20** The app runs on the owner's computer with the commands in the README.

## Not in this spec

Login, users, the pet, the AI model and its spend cap, Terraform, and a custom domain.

## Needs the owner

- Google Cloud billing on the personal account, and approval before anything that can cost money.
- A Neon account.
- Installing Go. Claude can run the installer if asked.

## Decisions for the owner

| # | Question | Recommendation | Alternative and trade-off |
|---|---|---|---|
| D1 | One Google Cloud project, or one per environment? | **Two projects.** A mistake in staging can't reach production, and the same script sets up both | One project is quicker to set up, but the separation depends on getting every permission right |
| D2 | Should the staging page be open to anyone? | **Yes.** It has only invented data, and will get the same login and tester list as production | Closing it to Google identities is safer, but makes it harder to open on a phone |

## Risks

- **Time.** Day 1 also includes `login_and_access`. If this spec takes the whole day, login moves to day 2. We cut in the roadmap's order and never cut security.
- **São Paulo costs.** We must confirm how the free allowance applies to that region before creating the service.
- **Slow first visit.** Both the app and the database may need to wake up. We measure it here.
