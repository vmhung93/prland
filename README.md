# prland

Review, approve, merge and clean up a GitHub pull request from the terminal,
with an AI review by [Claude Code](https://claude.com/claude-code) or the
Antigravity CLI (`agy`).

```
prland service 123
```

1. **Review:** fetches the PR diff, leaves out lock, generated and unit test files, and
   asks the AI reviewer for a short colored report: verdict and risk level, highlight
   changes, risks tagged High / Medium / Low (each with the `path:line`, the
   code that causes it and a fix), and what to check before merging.
2. **Merge readiness:** CI checks, merge conflicts, branch protection.
3. **Decide:** approve and merge, just approve, or leave it for a reviewer.
4. **Clean up:** offers to delete the merged branch (remote and local).

```mermaid
flowchart TD
    Start(["prland [options] repo pr# / url"])

    subgraph S1["1. Resolve & Fetch"]
        Resolve["Parse repos.conf or PR URL"]
        Fetch["gh pr view: metadata & description"]
        Open{"PR OPEN?"}
        ExitClosed(["Exit"])
        Resolve --> Fetch --> Open
        Open -->|No| ExitClosed
    end

    subgraph S2["2. Sandboxed AI Review"]
        Skip{"--skip-review?"}
        Cache{"Cached report exists?"}
        Reuse["Reuse saved report"]
        Diff["gh pr diff & filter lock/generated/test files"]
        Sandbox["Empty temp dir: claude (no tools) or agy (plan mode, read-only pr.diff)"]
        Validate["Validate ## Verdict, save & render report"]
        Skip -->|No| Cache
        Cache -->|Reuse| Reuse
        Cache -->|Run review| Diff --> Sandbox --> Validate
    end

    subgraph S3["3. Readiness, Approve & Merge"]
        Refresh["Refresh PR state (headRefOid, mergeable) — abort if new commits pushed"]
        Checks["Show CI checks, merge conflicts & branch protection"]
        Decide{"Action?"}
        ExitLeave(["Leave PR as is"])
        ApproveOnly["Verify SHA & gh pr review --approve"]
        Confirm{"Confirm approve & merge?"}
        ApproveMerge["Verify SHA, approve (if not own PR) & gh pr merge --match-head-commit"]
        MergeOK{"Merged?"}
        AutoMerge["Offer gh pr merge --auto"]
        Refresh --> Checks --> Decide
        Decide -->|Leave| ExitLeave
        Decide -->|Just approve| ApproveOnly
        Decide -->|Approve & merge| Confirm
        Confirm -->|No| ExitLeave
        Confirm -->|Yes| ApproveMerge --> MergeOK
        MergeOK -->|No| AutoMerge
    end

    subgraph S4["4. Guarded Branch Cleanup"]
        Guards{"Fork, protected, or base of open PRs?"}
        KeepBranch(["Keep branch"])
        DelRemote["Confirm & delete remote branch (gh api DELETE)"]
        DelLocal["Confirm & delete local branch (git branch -D, if not checked out)"]
        Guards -->|Yes| KeepBranch
        Guards -->|No| DelRemote --> DelLocal
    end

    Start --> Resolve
    Open -->|Yes| Skip
    Skip -->|Yes| Refresh
    Reuse --> Refresh
    Validate --> Refresh
    MergeOK -->|Yes| Guards
```

## Requirements

- `bash`, `git`, `awk`
- [`gh`](https://cli.github.com/), logged in: `gh auth login`
- The AI reviewer, logged in: [`claude`](https://claude.com/claude-code)
  (Claude Code CLI, default) or `agy` (Antigravity CLI)

## Setup

```bash
git clone <this repo> ~/prland
cd ~/prland
chmod +x prland.sh
cp repos.conf.example repos.conf    # then edit it
ln -s ~/prland/prland.sh ~/bin/prland  # or any folder on your PATH
```

Optional tab completion (add to `~/.bashrc`):

```bash
eval "$(prland completion)"
```

## Configuration

`repos.conf` maps a short name to a local clone:

```ini
# name=path[|merge_method]     merge_method: merge (default) | squash | rebase
service=~/code/service
order-service=~/code/order-service|squash
admin=$HOME/admin-repo

# AI reviewer for all repos: claude (default) | agy, with an optional :model
agent=agy:gemini-4-hydrogen-high
```

- Paths may start with `~`, `$HOME` or `${HOME}`.
- `agent` is a setting, not a repo name. The reviewer is picked from
  `--agent`, then `PR_REVIEW_AGENT`, then `agent=`, then `claude`. `antigravity`
  is accepted as another name for `agy`. Run `agy models` to list its model IDs.
- SSH and HTTPS `origin` remotes both work. The remote is only used to find
  `owner/repo`; every GitHub action goes through `gh`.

The config is read from the first of these that exists:

1. `$PR_REVIEW_CONFIG`
2. `repos.conf` next to `prland.sh` (symlinks are followed)
3. `~/.config/prland/repos.conf`

## Usage

```bash
prland [options] <repo_name> <pr_number|pr_url>
prland [options] <pr_url>         # no config needed; skips local branch cleanup
prland --agent agy service 123    # use Antigravity for this run
prland --agent claude:opus service 123
prland list                       # show configured repos
prland --help
```

`--agent NAME[:MODEL]` picks the AI reviewer for one run.

`--include-tests` includes unit test files in the AI review (excluded by default to save tokens).

`--skip-review` skips the AI review and goes straight to approve, then
merge (merge only for your own PR). It still shows merge readiness and asks
once before approving and merging, and still offers branch cleanup. No AI CLI is
needed in this mode.

Reports are saved as `reports/<owner>_<repo>/<pr>-<sha>-<agent>[-<model>][-tests].md`
next to the script. If you run prland again on the same commit with the same
agent, model, and `--include-tests` setting, it offers to reuse the saved report
instead of running the review again.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `PR_REVIEW_CONFIG` | see above | Config file path |
| `PR_REVIEW_REPORT_DIR` | `reports/` next to the script | Where reports are saved |
| `PR_REVIEW_MERGE_METHOD` | `merge` | Default merge method |
| `PR_REVIEW_AGENT` | `agent=` in config, else `claude` | AI reviewer: `claude` \| `agy`, optional `:model` |
| `PR_REVIEW_CLAUDE_MODEL` | `PR_REVIEW_MODEL`, else Claude Code default | Model passed to `claude --model` |
| `PR_REVIEW_AGY_MODEL` | Antigravity default | Model passed to `agy --model` |
| `PR_REVIEW_MAX_DIFF_BYTES` | `400000` | Ask before reviewing larger diffs |
| `PR_REVIEW_PROTECTED` | `main master develop dev staging production release/* hotfix/* epic/*` | Branches never deleted |
| `PR_REVIEW_EXCLUDE` | lock files, `*.min.js`, `dist/`, `build/`, … | Regex of paths left out of the review |
| `PR_REVIEW_EXCLUDE_TESTS` | `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*_test.*`, `*Test.*`, … | Regex of unit test paths left out of the review by default |

## Safety

- The AI reviewer runs in an empty temp folder and only sees the diff. It
  cannot touch your repo or GitHub; the script itself does every approve,
  merge and delete.
  - `claude` gets the diff on stdin with all tools disabled.
  - `agy -p` ignores stdin, so the diff goes in `pr.diff` in that folder. It
    runs in plan mode, and its only permission is reading that one file
    (headless `agy` denies everything else). prland never passes
    `--dangerously-skip-permissions`.
- Output without a `## Verdict` section (for example an `agy` error, which
  can still exit 0) is shown as an error and not saved.
- The PR title, description and diff are marked as untrusted in the prompt.
- Merging and branch deletion always ask first, and prland verifies that the PR
  head commit has not changed before approving or merging (`--match-head-commit`).
  Branches that are protected on GitHub, match `PR_REVIEW_PROTECTED`, are on a
  fork, or are the base of other open PRs are never deleted.
- You cannot approve your own PR, so prland only offers to merge it.
