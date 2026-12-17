# Repository Instructions

## 1. GitHub-Hosted Branch and Pull Request Workflow

This is the repository-wide source-control rule for every agent, task, file type, and environment. It takes precedence over any instruction that suggests committing directly to `master`, keeping local feature branches, or treating an unpushed local checkout as the source of truth. Agent-specific files must reference this section instead of redefining branch or pull request rules.

### 1.1 Source of truth and branch invariants
- GitHub `origin/master` is the authoritative source of truth. Local files, local commits, cached remote-tracking refs, and remembered branch state are not authoritative until verified against GitHub. Confirm the default branch name through the GitHub API instead of assuming it.
- `master` is the only persistent local branch permitted. Keep it clean and synchronized with `origin/master`; do not commit work directly on it.
- Synchronize local `master` only with `git fetch origin` followed by `git merge --ff-only origin/master`, and only when the working tree is clean and `master` is checked out. If local `master` has commits ahead of `origin/master`, treat them as in 1.7; never reset them away.
- Do not create or retain local topic/feature/fix branches. Do not leave local-only commits, unpushed changes, stale worktrees, or duplicate local copies after the task is complete.
- Changes intended for integration into `master` must be developed on a GitHub-hosted topic branch created from the latest `origin/master`, reviewed through a pull request targeting `master`, and integrated by merging that pull request. Explicitly authorized updates to existing GitHub-hosted work branches follow 1.11 instead.
- Never push directly to `master`. A request to "push to master" means create/update the remote topic branch and merge through a pull request. Never bypass the pull-request process for integration into `master`; the only permitted review bypass is the existing, authorized mechanism limited by 1.10.
- A read-only investigation that changes no repository content does not need a branch or pull request.
- Agent repository memory (`/memories/repo/`) is local and unversioned; updating it does not require a branch or pull request. Promoting its content to versioned files (`docs/`, agents, instructions) does.

### 1.2 Authorization
- Creating a remote topic branch, committing to it, and opening a pull request require the user's request, explicit authorization for that task, or the standing authorization in 1.10. Otherwise, leave validated changes unpublished and report that pull request delivery is pending.
- An explicit request to commit or push a task to a named non-default work branch authorizes that branch update under 1.11; it does not authorize opening a pull request to `master`, merging, or bypassing branch protection.
- Outside 1.10, merging a pull request requires an explicit user request for that pull request. For eligible changes, agents MUST complete publication under 1.10 without another confirmation or additional human review.
- Merging into `master` can trigger Azure DevOps pipelines. Before merging, identify which pipelines the change triggers and which environments they target. If any affected resource is Production or a shared Production resource, the merge is a Production mutation and needs explicit, immediate approval for that exact merge, even when all checks pass.

### 1.3 Preserve the user's existing state
Before source-control operations, inspect `git status`, the current branch, merge/rebase/cherry-pick state, local and remote refs, and outstanding commits.
- Never overwrite, reset, clean, stash, switch away from, or delete uncommitted user changes without explicit approval.
- Never abort an active merge/rebase or resolve its conflicts by choosing a whole-file side without reviewing the conflict and preserving both sides' valid content.
- Do not use `git reset --hard`, `git clean -fd`, force-push, or destructive branch deletion as a shortcut.
- Never use `--no-verify`, and never disable or skip hooks or required checks to unblock a commit, push, or merge. Fix the cause or report the blocker.
- If the current checkout is dirty or a merge/rebase is active, do not start another checkout or branch workflow in it. Preserve that state and use GitHub's remote file/branch APIs or an isolated temporary detached worktree. If the conflict between the task and existing state cannot be resolved safely, stop and ask a focused question.
- Agent file-editing tools write to the main workspace checkout, which is `master`. Do not use them to stage proposed changes there. Edit files through GitHub file APIs or by absolute path inside the temporary worktree. If proposed changes were already written to the main checkout, transfer them to the topic branch (for example, apply `git diff` output in the worktree), verify them on the remote branch, and restore the main checkout only after the user approves discarding those local edits.

### 1.4 Create and use a remote topic branch
This is the workflow for changes intended for `master`. For branch-only delivery explicitly requested by the user, use 1.11.

1. Fetch the latest `origin/master` and verify the repository, owner, and base ref.
2. Search for an existing remote topic branch and open pull request that already address the task. Continue an existing branch/PR where appropriate; do not create duplicate branches or PRs. Use one pull request per task.
3. If no suitable branch exists, create the topic branch directly on GitHub from the latest `master` using the GitHub branch API/tool. Use a descriptive, task-scoped name with a prefix such as `fix/`, `feat/`, `docs/`, or `chore/`.
4. Make commits on that GitHub-hosted branch. Documentation-only changes (`*.md`) may be committed directly through GitHub repository tools. Changes that need executable validation, such as PowerShell scripts, pipeline YAML, Bicep, or Terraform, must be validated in a temporary worktree before the pull request is marked ready. When one logical change spans several files, commit them together (a multi-file push tool or a single local commit) rather than one commit per file.
5. Do not create a persistent local branch. When local editing or validation is required, create the worktree outside the repository directory, in detached-HEAD mode at the remote topic branch: `git worktree add --detach <path-outside-repo> origin/<topic-branch>`. Push with an explicit refspec: `git push origin HEAD:refs/heads/<topic-branch>`. Do not use `git push -u`.
6. If the remote topic branch moved since you started, fetch it and continue on top of the new tip. Never force-push. When using GitHub file APIs, always supply the current blob SHA so concurrent updates are rejected rather than overwritten.
7. To update a published topic branch with newer `master` content, merge `origin/master` into it (or use GitHub's "Update branch" with a merge commit). Never rebase a published branch, because publishing the result requires a force-push.
8. After pushing/testing, remove a temporary worktree only when it is clean and its commits are confirmed on the remote topic branch. If a push fails, keep the worktree, report its path, and do not delete unpushed work.

### 1.5 Validate and open a pull request
- Keep the change narrowly scoped. Inspect the complete diff against `origin/master`, including added, modified, deleted, binary, and generated files. Do not assume a successful push or pipeline proves the change is correct.
- Before every commit, review the diff for credentials: keys, passwords, tokens, SAS values, connection strings, private keys, license or JKS material. Never commit them; report only the path and credential type if found. Use GitHub secret scanning when available.
- Run the narrowest relevant tests, lint, type checks, or validation available (for example, `PSScriptAnalyzer` for PowerShell). Report checks that could not be run and why.
- For changes intended for `master`, follow `.github/pull_request_template.md` and open a pull request from the remote topic branch to `master`. Include the ADO work item or issue reference when applicable, explain behavior and impact, and list validation results. Use a draft pull request for work in progress. Branch-only delivery under 1.11 does not require opening a pull request.
- Reference ADO work items as `AB#<id>` in the PR title or description so the Azure Boards integration links them when enabled.
- Start commit messages and the PR title with the same type as the branch prefix (`fix:`, `feat:`, `docs:`, `chore:`), optionally with a scope such as `docs(starwood):`, and include `AB#<id>` when a work item exists. The squash commit takes the PR title, so it must be readable on its own in the `master` history.
- An agent never approves its own pull request or fabricates a review. Required reviews, including `CODEOWNERS` owners, must come from human reviewers unless an existing, authorized review bypass applies under 1.10; a user's request to merge alone does not replace a required review.
- Do not merge while required checks are failing, unresolved comments exist, the diff contains unrelated changes, or the PR branch is based on stale/conflicting content. Update the branch from `master` as described in 1.4 and revalidate when needed.
- If the repository has no branch protection or required checks, the minimum merge conditions are: the full diff was reviewed, the relevant validation ran or its absence was reported, and the user explicitly requested the merge or 1.10 mandates it (plus 1.2 approval when Production is affected).
- Use squash merge by default unless the user requests another method allowed by the repository. Verify the result as described in 1.6.
- For non-eligible changes, merge only when the user explicitly requests it and these conditions are satisfied; otherwise stop after creating the PR and report its URL and status. For eligible changes, agents MUST finish 1.10 rather than stop at an open PR.
- If GitHub permissions, branch protection, checks, or required review cannot be satisfied through the normal process or the existing, authorized mechanism in 1.10, leave the remote PR/branch intact and explain the exact blocker. Never work around it by pushing directly to `master`.

### 1.6 Post-merge cleanup and verification
After a pull request is merged:
1. Verify the PR's merge state and confirm its changes are present on `origin/master`. With squash or rebase merges, branch commits are not ancestors of `master`; verify by the PR's merged state and a content comparison, not by `git branch --merged`.
2. Delete the task-scoped remote topic branch. If GitHub auto-deleted it, verify that it is gone. Do not delete `master` or an existing user-designated work branch unless the user explicitly authorizes that branch's deletion.
3. Delete any corresponding local topic branch only after confirming its changes are on `origin/master`, the worktree is clean, and there are no local-only commits. The persistent local branch set should contain only `master`.
4. Remove temporary detached worktrees and prune stale remote-tracking refs only after confirming they are no longer needed.
5. Fast-forward local `master` as described in 1.1, verify `git status` is clean, and report the PR, merge commit, branch cleanup, and any remaining blockers.

If a pull request is closed without merging, keep its remote branch unless the user explicitly confirms its deletion.

### 1.7 Existing local branches and cleanup requests
- Before recommending or deleting an existing local branch, compare its commits and content with all remote branches and open/closed PRs. A missing upstream or a `[gone]` marker does not prove that the branch is useless. Use content comparison (for example, `git cherry` or a diff against `origin/master`), because squash-merged commits are not ancestors of `master`.
- If its changes are already present on `origin/master`, report that evidence and delete the local ref only when the user requests cleanup or the workflow explicitly calls for it.
- If it contains commits not present remotely, preserve them. Offer to publish those commits to a GitHub topic branch and open a PR. Do not discard them merely to achieve a one-branch local state.
- Delete an unmerged branch or its unique commits only after the user has explicitly confirmed that exact loss. Before deleting, state the branch name and unique commit count.
- "Delete all local branches" means preserve local `master` unless the user explicitly says to delete `master` too. It never authorizes deleting remote branches or discarding uncommitted work.

### 1.8 Exceptions and blocked environments
- Do not create a local-only branch because GitHub tools are unavailable. Explain the limitation and ask before using a different workflow.
- If a temporary local branch is technically unavoidable, obtain explicit user approval first, push it to a same-named GitHub branch immediately, verify the remote ref, and delete the local branch as soon as possible. This is an exception, not the normal workflow.
- Direct commits or pushes to `master`, force-pushes, hook or check bypasses (including `--no-verify`), and deletion of unmerged remote branches are prohibited by this policy. Branch-protection review bypasses are prohibited outside the existing, authorized mechanism in 1.10.

### 1.9 Closeout report
Every task that touched source control ends with a report that lists:
- The remote delivery branch and its state (pushed tip, merged, deleted, or kept).
- The pull request URL and status (draft, open, merged, closed) and any pending check, review, or approval; or state that no pull request was requested for branch-only delivery under 1.11.
- Any temporary worktree that still exists, with its path and the reason it was kept.
- Any unpublished work: uncommitted changes, local-only commits, or validated changes awaiting PR authorization.
- Local `master` state relative to `origin/master` and the `git status` result.

### 1.10 Mandatory autonomous publication of eligible learning and ordinary documentation

The user grants standing authorization to the five repository-owned agents listed in Section 2 to publish eligible ordinary documentation and sanitized durable learning. For eligible changes, agents MUST create the remote branch, commit, open a PR, and complete its merge and verification in the same session without requesting another confirmation or additional human review. Opening a PR is NOT completed publication. Local `/memories/repo/` updates remain unversioned and do not need a PR.

#### Eligibility and excluded governance paths

- The entire task and PR diff MUST contain only ordinary documentation or sanitized durable learning promoted to the existing documentation locations in Section 2. A Markdown extension or a location under `docs/` does not prove eligibility.
- Code, infrastructure, scripts, workflows, configuration, executable/generated behavior, and mixed diffs are excluded. Security changes, approval or authorization rules, source-control policy, agent instructions or behavior, memory policy, and the scope or eligibility of this exception are excluded regardless of their location or file extension.
- Explicitly excluded governance paths are:
  - `.github/**`, including `copilot-instructions.md`, `agents/**`, instruction/prompt files, workflows, PR templates and any `CODEOWNERS`.
  - `CODEOWNERS`, `**/CODEOWNERS`, `**/AGENTS.md`, `**/*.instructions.md`, `**/*.agent.md`, `**/*.prompt.md`, `.vscode/**`, and Git configuration/hooks.
  - `README.md`, which contains source-control conventions.
  - `docs/ado/operations.md`, `docs/ado/open-questions.md`, and `docs/ado/pending.md`, which contain approval, delivery or handoff policy.
  - `docs/aro/operations.md`, `docs/canoe/operations.md`, and `docs/starwood/operations.md`, which contain agent safety and memory instructions.
- These exclusions apply to both old and new paths of renames and to deleted content. Agents MUST NOT move, relabel, or split an excluded or mixed change to make it appear eligible. Other files containing governance are also excluded.
- Uncertain eligibility, unreadable content, or an unproven effect on Production/shared Production resources MUST stop autonomous publication. A documentation merge that triggers a Production mutation is outside this exception and follows 1.2.
- Changes introducing or modifying this exception or any agent instructions MUST use the normal protected PR process. This exception MUST NOT approve or merge its own governance updates.

#### Required publication gates

1. MUST follow 1.1-1.4: verify the latest main branch on GitHub, preserve all user changes, reuse a suitable existing PR or create a remote topic branch from the latest `origin/master`, and use an isolated detached worktree when local validation is needed. Never commit or push directly to `master`.
2. MUST inspect the complete diff against the current remote main branch and every changed file, including additions, deletions, renames, binaries and generated files. Classify every path and hunk, review content safety under 1.5, remove private payloads/credentials/full logs, and run relevant validation. Do not infer safety from a filename or a green pipeline.
3. MUST read the effective branch protections, inherited rulesets, required checks and reviews, and the current identity's actual permissions and bypass scope. Administrator status or this standing authorization alone does not establish a GitHub bypass. Never change protections, permissions, required reviewers, checks, or requirements to enable publication.
4. MUST verify that every required check for the current PR HEAD has completed successfully, the PR has no conflicts, and no unresolved comments or blocking conversations remain. Missing, pending, skipped, cancelled or failed required checks are blockers; a review bypass MUST NOT bypass checks, hooks, security controls or conversation resolution. If there are no required checks, report that fact rather than claiming checks passed.
5. Immediately before merging, MUST re-read the PR HEAD SHA, remote main tip, complete diff eligibility, checks, conversations, effective rules and bypass authority. Identify any triggered pipelines and targets as required by 1.2. If HEAD, base, content or requirements changed, restart classification and validation; merge newer `origin/master` into the topic branch when needed, never rebase a published branch.
6. MUST merge the eligible PR using the allowed merge method in 1.5, bound to the exact revalidated HEAD SHA (for example, a merge API SHA guard or `--match-head-commit`). When a review requirement would otherwise block publication, MUST use only an already-existing, authorized review bypass for this identity and scope. A PR-only bypass MUST be used through a PR, never direct push. If no authorized merge mechanism is available, or its scope is uncertain, stop and report the exact blocker; never self-approve, weaken controls, skip failed checks or claim success.
7. MUST verify the PR's merged state and fetch the main branch to confirm the changed content is present there, including deletions/renames. A merge request, queued auto-merge, open PR, successful push or local commit is not proof of publication.
8. MUST perform safe branch/worktree cleanup under 1.6 and report the evidence and any remaining blockers under 1.9. Preserve unpushed work and all pre-existing user state; if local `master` is dirty, do not synchronize it and disclose that limitation.

### 1.11 Explicitly authorized work-branch updates

- When the user explicitly requests a task's commits or a normal push to an existing named GitHub-hosted non-default work branch, such as `Canoe-migration`, agents may commit and push directly to that branch without a pull request. Do not infer this authorization from a branch name or assumed ownership.
- Verify the repository, actual default branch, current remote work-branch tip, write permissions, and applicable branch rules. Continue from that work branch's latest remote tip, preserving its existing work; do not recreate it from `master` or overwrite its history.
- Follow 1.3, the content-safety and relevant validation requirements in 1.5, and all hooks, checks, and branch protections. If protection requires a pull request, report that requirement rather than bypassing it or creating an unwanted pull request.
- Before pushing, identify triggered pipelines and target environments. A push that triggers a Production or shared Production mutation requires explicit, immediate approval for that exact action under 1.2; branch-only authorization is not Production approval.
- Keep `master` as the only persistent local branch. If local editing is needed, use a temporary detached worktree at the verified remote work-branch tip and push with `git push origin HEAD:refs/heads/<work-branch>`. Use GitHub file APIs with the current blob SHA for documentation-only updates when appropriate. Never force-push or rebase a published branch.
- Verify the pushed commit and changed content on GitHub, remove temporary worktrees only when clean and fully published, keep the remote work branch, and report delivery under 1.9. Do not open a pull request to `master` unless requested or separately required by 1.10 for an eligible task.
- Integration into `master` still requires the protected pull-request workflow. Changes introducing or expanding this exception or other governance must follow the previously effective protected workflow; this exception cannot authorize its own adoption or bypass a required governance review.

## 2. Mandatory Reusable Learning

This is the canonical learning and memory policy for the five repository-owned agents below. Their definitions and operational documents MUST reference Sections 1 and 2 instead of granting separate source-control exceptions. Built-in, extension, external and user-profile agents or global instructions are outside this policy's modification scope.

Agents MUST enumerate and read relevant existing repository memory before adding entries, reuse the existing relevant file, and update or consolidate entries to avoid duplicates. Create a clearly named workload memory file only when none fits. Do not create a versioned mirror of `/memories/repo/`, alter global/user-profile memory, or confuse local capture with shared publication. ADO resumable work continues to use the separate [pending-work handoff](../docs/ado/operations.md#pending-work-handoff); it does not replace reusable learning.

### 2.1 Immediate capture and investigation closeout

- Agents MUST immediately record reusable facts confirmed by the user and lessons verified through execution, in English, with date, source, environment and scope. Do not wait until a later session or PR merge. Distinguish user confirmation from observed live state; a historical observation is not current-state evidence.
- Before closing every investigation or analysis, agents MUST record scope, sanitized evidence and its sources, diagnosis, actions (or no action), result, verification performed, limitations and unavailable evidence, unresolved questions, and pending next steps. This is mandatory even when no mutation occurred or the issue remains unresolved.
- For failures, agents MUST document the observed error, demonstrated cause, correction and its execution-based verification, and prevention. If cause or correction is not established or verified, explicitly mark it unresolved and record the next verification step; never invent a cause or successful correction.
- Agents MUST separate confirmed/verified facts, labelled inferences, and open questions. Never store assumptions, speculation or unsupported conclusions as facts. Preserve provenance and update stale entries explicitly when new evidence contradicts them.
- Agents MUST store only minimal sanitized evidence summaries and reusable command/query patterns, never credentials, private payloads or business data, full logs, raw ticket descriptions/comments, personal capacity details, or transient identifiers without future value.
- Agents MUST promote durable shared knowledge into the existing documentation and, when warranted, shared instructions. Eligible ordinary documentation MUST complete publication under 1.10. Instructions, governance and all other excluded or mixed changes follow the normal protected process in Section 1; promotion does not make them eligible.
- If repository memory is unavailable, agents MUST preserve sanitized reusable findings in the relevant versioned documentation through Section 1, disclose the memory limitation and exact publication state, and never silently skip learning or claim that unpublished findings are shared.
