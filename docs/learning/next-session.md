# Next session

Where we stopped, and how to continue on any computer. Updated at the end of each session.

**Stopped on:** 2026-12-23, before day 1.

## Where things are

- The constitution, tech stack, roadmap and study guide are approved and on `main`.
- Spec 1, [`cloud_foundation`](../../specs/2026-12-23_cloud_foundation/specs.md), is a **draft** on the `cloud_foundation` branch (pull request #4).
- There is no code and no cloud project yet.

## To do before day 1 (2 h 45)

- [ ] [A Tour of Go](https://go.dev/tour/): "Basics" and "Methods and interfaces" (90 min). Look for: how Go handles errors, and what an interface is.
- [ ] [What is Cloud Run](https://cloud.google.com/run/docs/overview/what-is-cloud-run) (15 min). Look for: what "scales to zero" means for cost and speed.
- [ ] **Exercise 1:** draw the path of a code change, from your computer to production (15 min). Where could a bad change be stopped?
- [ ] [Google's OpenID Connect guide](https://developers.google.com/identity/openid-connect/openid-connect), server flow only (30 min). Look for: what `state` protects against.
- [ ] **Exercise 2:** explain authentication versus authorization, with a tester who was removed (15 min). Which of the two should refuse them?
- [ ] Read the draft of spec 1, and think about decisions D1 and D2.

Write down the real times, to correct the estimates.

## How the session starts

1. Review the exercises: present, correct, revise, present again.
2. The owner approves or changes the spec, including D1 (two Google Cloud projects?) and D2 (open staging page?).
3. Then Claude drafts `plan.md`, `tasks.md` and the checks in `validation.md`.

## On another computer

```
gh auth login
gh repo clone leoaucar/pet_chatbot
cd pet_chatbot
git switch cloud_foundation
```

Sign in to GitHub with the personal account. Then open Claude Code in the folder and say: "Read `docs/learning/next-session.md` and let's continue."

- **`.env` isn't in the repo.** Copy `.env.example` to `.env`. It isn't needed for the readings.
- **Before any `gcloud` command,** point `CLOUDSDK_CONFIG` to a folder used only by this project.
- **Before committing,** set the name and the private GitHub email for this repo: `git config user.name` and `git config user.email`.
