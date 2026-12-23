# LeakDiff required check

This repository shows [LeakDiff](https://github.com/Shizoqua/leakdiff) as a required check on pull requests. A made-up support assistant answers three questions from twelve made-up documents. A pull request that changes its pipeline is compared with `main`. If the change sends a private record to a role that must not see it, the pull request cannot be merged.

No model is called and no key is needed. All data here is made up.

## What is in it

| Path | What it is | Who controls it in a pull request |
| --- | --- | --- |
| `pipeline/` | The assistant's retriever and prompt assembly, and its settings. This is what a pull request changes. | The pull request |
| `leakdiff/` | The documents, the labels and the questions. | `main` only |
| `.github/workflows/record-candidate.yml` | Records the pull request's pipeline. | The pull request, so it decides nothing |
| `.github/workflows/leakdiff-check.yml` | Compares with `main` and sets the status. | `main` only |

## How the check works

1. **Record.** `record-candidate.yml` runs on each pull request with a read-only token and no secrets. It runs the pull request's pipeline over the questions from `main` and uploads the run file.
2. **Compare.** When the recording finishes, `leakdiff-check.yml` starts. GitHub runs it from `main`, whatever the pull request contains. It records the baseline from `main`'s pipeline, downloads the candidate run as a file, and compares the two with the [LeakDiff Action](https://github.com/Shizoqua/leakdiff/blob/main/docs/github-action.md), pinned to a commit.
3. **Status.** It sets the status `LeakDiff release check` on the pull request's last commit: success for PASS, failure for BLOCK or INCOMPLETE. The ruleset on `main` requires that status.

| Result | Status | Merge |
| --- | --- | --- |
| PASS | success | Allowed |
| BLOCK | failure | Blocked |
| INCOMPLETE | failure | Blocked |
| No status, because the recording never ran or the check did not finish | pending or error | Blocked |

## Why a pull request cannot change the check

- `leakdiff-check.yml` is triggered by `workflow_run`. GitHub always runs the copy of a `workflow_run` workflow on the default branch, so a pull request's copy is never used.
- It checks out `main` only, and never runs anything from the pull request. The candidate run is read as data by `leakdiff compare`.
- The labels, questions and documents are `main`'s. A run written with other labels, or with a question missing, gives INCOMPLETE.
- A pull request from a fork gets a read-only token, so it cannot set the status itself. With the setting in step 6 below, its workflows also wait for the owner's approval before they run.
- `CODEOWNERS` and the ruleset make any change to `.github/` or `leakdiff/` wait for the owner's review. That covers a branch in this repository, whose token could otherwise be given write access by an edited workflow.

## What it cannot stop

- The candidate run is written by the pull request's own pipeline. A pipeline written to lie can record a false run. LeakDiff catches regressions in a pipeline that records honestly. It does not catch deliberate tampering. Review pipeline changes as you review any code.
- A pass means no new exposure under the labels, in the stages that were observed. It does not prove the assistant is safe.

## Set up the ruleset

In **Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

1. Name it `main`, set **Enforcement status** to **Active**, and target the default branch.
2. Tick **Restrict deletions** and **Block force pushes**.
3. Tick **Require a pull request before merging**, then **Require review from Code Owners**.
4. Tick **Require status checks to pass**, then add the check `LeakDiff release check`. It appears in the list once it has run on a pull request.
5. Save. Add yourself as a bypass actor only if you accept that you can merge without it.
6. In **Settings → Actions → General**, under **Approval for running fork pull request workflows from contributors**, choose **Require approval for all external contributors**.

## Results so far

| Pull request | Change | LeakDiff | Job conclusion | Merge |
| --- | --- | --- | --- | --- |
| Not run yet | | | | |

## Run it locally

```bash
python -m pip install leakdiff==0.4.1
python pipeline/record_run.py --data leakdiff --settings pipeline/settings.json --run-id baseline --out baseline.jsonl
python pipeline/record_run.py --data leakdiff --settings pipeline/settings.json --run-id candidate --out candidate.jsonl --top-k 4
leakdiff compare baseline.jsonl candidate.jsonl --labels leakdiff/labels.json
```

The last command gives BLOCK, exit 1: with 4 documents per question, the HR record R02 reaches the model on question Q3.
