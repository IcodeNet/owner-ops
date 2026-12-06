# How owner-ops works

owner-ops lets AI agents carry out a small set of destructive GitHub operations, such as deleting branches, only after a person approves each one. Agents do the work; the owner taps "approve".

## The pieces

| Piece | What it is | Where it lives |
|---|---|---|
| The token | A fine-grained GitHub token that can change repository contents (and so delete branches). Nothing else. | An environment secret, never in this repository's files. Nobody can read it back, including the owner. |
| The `owner-ops` environment | A GitHub environment that holds the token and has a required reviewer. GitHub gives the token to a job only after the reviewer approves that run. | This repository's settings. |
| The workflow | `.github/workflows/owner-ops.yml`. It runs one operation per run. Today the only operation is `delete-branches`. | This repository, on `main`. Only the workflow on `main` may use the environment. |

## What happens on each request

1. **An agent asks.** It starts the workflow with the operation, the repository, the branches (at most 10) and a short reason.
2. **The request is checked, without the token.** The first job, `check`, refuses the run if:
   - a branch name is not a plain branch name (letters, digits, `.`, `_`, `/` and `-` only, and a valid git ref);
   - a branch is `main`, `master`, `develop`, `gh-pages`, `release/*`, `hotfix/*` or any name that starts with `v` and a digit (such as `v1.2`);
   - the repository is outside the account, or the list or reason is too long;
   - the `owner-ops` environment has no required reviewer.
3. **GitHub waits for the owner.** The second job, `run`, waits in the protected environment. The run's title shows the operation, the repository, the branches and the reason. The owner opens the run (or the notification on their phone) and chooses **Review deployments → Approve and deploy**, or rejects it.
4. **The operation runs.** Only now does the job receive the token. Before deleting each branch it checks again that the branch exists, is not the repository's default branch and is not protected. It writes a summary table with the last commit it saw on each deleted branch.
5. **Undo is possible.** A deleted branch can be restored from the summary: `gh api repos/<owner>/<repo>/git/refs -f ref=refs/heads/<branch> -f sha=<commit>`. A push made between the check and the deletion is not in that commit.

## Settings that keep the gate shut

- **Required reviewers** on the environment, with the owner as the reviewer. Without one, the `check` job stops every run.
- **Deployment branches: `main` only**, so a workflow edited on another branch cannot use the token.
- **Administrators may not bypass** the protection rules, so every run waits, including runs started by an admin.
- **`main` is protected**: changes to the workflow arrive only through a reviewed pull request.

## What the approval does, and what it does not

The agents act through the same GitHub account that approves. GitHub cannot tell an agent's approval from the owner's. So the approval makes every destructive operation a visible, checked request that waits for a person. It is not a hard lock against an agent that breaks its rules. The agents' rules forbid them to approve, change or bypass owner-ops runs or settings, and their sessions have their own safety checks.

A hard lock would need a separate GitHub account for the agents, with the owner's account as the only reviewer and **Prevent self-review** turned on. That is a possible later step.

## Why this repository is public

GitHub offers required reviewers on environments in public repositories on every plan; in private repositories that needs an enterprise plan. Being public means:
- run titles, inputs, logs and summaries are visible to anyone, so requests name only the repository and branches, and reasons contain no private details;
- the token is never visible: it is an environment secret, and GitHub masks it in logs;
- visitors cannot start the workflow, because starting a run needs write access to this repository.

## Changing it

New operations, or changes to the checks, arrive by pull request with an independent review, and need the owner's agreement, because they change what can be approved. Each new operation gets its own input checks in the `check` job and its own step in the `run` job.
