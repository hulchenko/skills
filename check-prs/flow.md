# Flow

## Tabs

Order: Easy, Medium, Hard. Sort inside a tab by `priority` (1 direct, 2 priority team, 3 other), then oldest first.
Use `AskUserQuestion` multi-select. Up to 4 PRs per question and 4 questions per call. Page through more rounds if needed.
Option label: one-line ASD-STE100 summary and full PR URL. Option description: type reason, state.
When a tab ends, run `scripts/cache.py set "<cache_key>" closed_date=<today> my_action=<action>` for each PR I handled. Run it with `dismissed=true` for PRs I dismissed.

**Easy**: I pick PRs to approve. PRs with `approve_blocked` show but cannot be picked.
**Medium**: A) passed all checks: I pick PRs to approve. B) "Needs manual review": show the failed checks. I pick PRs to review.
**Hard**: I pick PRs to review. Print each picked URL. Open it with `open <url>` only when `approvals_enabled` is true.

## Review (Medium-B and Hard picks)

Every reviewed PR gets the same two reviewers, for apps and for libraries: `/code-review` (Standards and Spec axes) and `frontends:frontend-reviewer`. Agents find candidates. A verify pass checks them. A filter keeps the strong ones. The author must address every comment that is posted.

### Inputs and safety
- Read the full PR description and the linked Jira ticket first. Read the ticket with the `product:jira-search` skill in the main session. Give the description and the ticket text to every reviewer. If the skill also fails, write "Jira not reachable" in the report and use the description as the spec. A reviewer must not report a change as "unrelated" or "unexplained" if the description explains it. For each finding, say what the description says about it: explained and OK, explained but risky, or not explained. Quote the description line.
- Reviewers are read-only. They return text. They never run `gh pr review`, `gh pr comment`, or any `gh` call that writes. Tell each reviewer this in the prompt.
- Reviewers use the PR diff and `gh api repos/<org>/<repo>/contents/<path>?ref=<head_sha>`. They never check out the branch.
- Do not set a model on any subagent.
- Stale branch: when `branch_behind` is true, show "branch N commits behind main" on the PR row. Never make it a finding. Check version numbers against main before you use them in a finding.
- Subagents cannot start subagents. Start the reviewers yourself, in parallel, in one message:
  1. `frontends:frontend-reviewer`. Pass the rules file `<path to frontend-validation-rules.md>`. Tell it to read the rules, not guess them. For `kind: library`, tell it the repo is a v1 library (Less, a scoped package namespace, React 17). A rule that names only v2 is "not applicable", not a finding. If the rules file is missing, say so in the report.
  2. `/code-review` Standards axis. Read `<path to the code-review SKILL.md>` and give the agent its Standards brief and its 12-smell baseline in full. The fixed point is the base branch. The diff is `gh pr diff`. The agent reads every standards file it finds at the base branch (CONTRIBUTING.md, README.md, AGENTS.md, docs/, lint and test config) and lists which it found and which it did not read.
  3. `/code-review` Spec axis. Give it the PR description and the Jira text as the spec. Use that skill's Spec brief. If there is no spec, write "no spec available".
- Big PRs: split by file. Run up to 4 agents in parallel per reviewer. Each has a 10-minute limit. On failure, write "not reviewed". List every file not read.
- Every finding needs: quoted code, link `https://github.com/<org>/<repo>/blob/<head_sha>/<path>#L<line>`, tier, a rule or standard reference (or "judgement call"), and a failure case (state, then wrong result). A reviewer must not invent findings. A reviewer must not guess about code it did not read.
- Mark these as `checked` or `not checked` in the local report: correctness and edge cases; tests and risk coverage; security, accessibility, i18n.

### Tiers
- **Critical**: a defect that can cause wrong behavior, money loss, data loss, a security or legal problem, or an accessibility failure, with a failure case. Also anything a reviewer rated Critical, must fix, or error with a failure case.
- **Violation**: a breach of a documented rule (rule ID or standards file, with the rule text quoted), or a spec requirement that is missing or wrong.
- **Smell**: a judgement call. A baseline smell, a warning, or a suggestion.

### Merge
- Two findings are one finding when they name the same issue on the same file within 3 lines. Keep one. List the skills that found it. Two or more skills: mark it `confirmed`.
- When the tools rate one finding differently, the highest tier wins. Keep the lower ratings in the local report.
- Apply the Verify and Filter sections below after the merge.
- A finding for a line that is not in the diff: anchor it to the nearest changed line in the same file. If the file has no changed line, anchor it to the most relevant changed file. Say in the comment which line or file it is about.
- Sort: Critical, then Violation, then Smell. Inside a tier, by file path and line.

### Verify
- After the merge, check every candidate before the filter. Start verify agents yourself, in parallel, in one message. Do not set a model. Each agent is read-only, runs `gh` as `env -u GITHUB_TOKEN gh`, and returns text only.
- For each candidate the agent does these checks:
  1. Open the file at the head SHA. Check that the quoted code and the line exist.
  2. Check the failure case by reading the related code: callers, types, tests, and other files in the repo.
  3. Read the links in the description (backend PRs, other repos) with `gh`, when the failure case depends on them.
- Each candidate gets one result:
  - `confirmed`: the code fact and the effect are both confirmed.
  - `code fact only`: the code fact is confirmed. The effect depends on code the agent cannot see (for example a backend rule). Keep the finding. The comment states the code fact, then asks the author to confirm the effect.
  - `refuted` or `cannot check`: drop the finding. Do not show it. Do not put it in the report.
- Never write `(unverified)` in a comment. Write a request to the author to confirm instead.

### Filter
Count skills, not agents. `frontends:frontend-reviewer` is one skill. `/code-review` is one skill, even though it runs a Standards agent and a Spec agent. A finding counts for every skill that found it, at any tier. After a merge, the highest tier is the tier of the finding.
- **Critical**: keep every verified finding, from any skill.
- **Violation**: keep it when 2 or more skills found it. Also keep it when 1 skill found it, the finding quotes the documented rule text, and the verify pass confirmed it.
- **Smell**: keep it only when 2 or more skills found it. Keep at most 5. Rank by the failure case first, then by the number of skills, then by file path. Drop the rest.
- Dropped findings are not shown, not mentioned, not counted, and not in the report. If nothing is left, the PR has zero findings.

### Show and choose
- Show one PR at a time. Print the counts per tier and the full list of kept findings. Rules that did not apply, files not read, and `not checked` items go in the report only.
- For each finding, show the exact comment the skill would post, as a draft: file, line, and full body text.
- A comment starts with its tier in bold, then a colon: `**critical**:`, `**violation**:`, or `**smell**:`. The words are lowercase. It is at most 3 sentences in ASD-STE100 Simplified Technical English: the problem, a one-line failure example, one fix. 
- Unslop: after you draft the comments and before you show them, run the `unslop` skill on every comment body and on the report text you write (summaries, reasons, and the list in `reports/YYYY-MM-DD.md`). Keep these parts exactly as they are: quoted code, links, rule IDs, tier labels (the bold word and colon at the start of a comment; unslop rule 14 does not apply to them), file paths, line numbers, and the fixed Jira approval line. Keep the comments in ASD-STE100. If an unslop rule and ASD-STE100 conflict, keep the ASD-STE100 wording. Show me the text after unslop. Post exactly that text.
- One finding is one inline comment on its own line. Never group findings in one comment. The author handles each thread alone.
- Code-owner warning: when `i_am_code_owner` is false, say "your approval does not satisfy code owners". If I was asked directly and own no changed path, offer Comment only.
- I choose for each PR: Comment (post all drafts as shown), Edit (I change a draft or drop a finding, then show the list again), Approve, or Skip.
- Approve is offered only when no finding is left after the filter. Do not mention dropped findings. If any finding is left, offer Comment only. Never use Request Changes.
- Post a comment only as the text I saw last. Never change the text after I choose.
- CI red or pending, and the review has no finding:
  - If the branch is behind (`branch_behind` is true) or the failing checks are only test checks: Approve is allowed. Use the approval body (see Posting). Say in the row why CI is red.
  - Otherwise: Approve is blocked. Post nothing. Offer Skip only.
  - Do not draft a CI question.
- A Comment has an empty review body. The findings are the inline comments only.
- Line check: before you post, open each file at the head SHA. Check that the line holds the code you quote and that the line is inside the diff. Reviewer line numbers can be off.
- Write the kept findings (all tiers, skills per finding, `confirmed` marks, verify result), the not-applicable rules, and the not-checked items to `reports/YYYY-MM-DD.md`.

## Posting

Use only `scripts/post.py <repo> <number> <head_sha> <approve|comment> --body-file F [--comments-file F] --user-confirmed`.
- `<head_sha>` is the SHA saved at triage. The script reads the head again and stops if it changed. Then review again.
- It never posts twice on the same PR, SHA, and action. A new SHA can be reviewed again.
- It records every post in `cache.json` (PR, SHA, action, time).
- Approve body, for easy, medium-A, and PRs I approve after a review: empty when the PR has a Jira key. When the PR has no Jira key (`jira` is empty), the body is exactly `Looks good, thanks! Please add the Jira ticket to the description.`
- This is the only review body text. A Comment body is empty. For an empty body, pass an empty file to `--body-file`.
- Week 1 (`approvals_enabled: false`): one PR at a time, only what I choose. No `--batch`.
- `approvals_enabled: true`: one batch confirmation for Easy and Medium-A approvals (`--batch`).
- A comments file is a JSON list of `{"path", "line", "body"}`.

## Report

Run `unslop` on the report text first (same exceptions as in Review). Write the prioritized list to `reports/YYYY-MM-DD.md` (local only). Add `failures` from triage at the end. The script deletes reports and cache entries older than 30 days.
