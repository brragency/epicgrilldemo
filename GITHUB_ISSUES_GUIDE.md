# GitHub Issues & Milestone Discipline Guide

> Feed this file to every AI dev agent at the start of a new chat. It defines the mandatory workflow for tracking work in GitHub Issues and keeping milestones up to date on this repository.

---

## 1. Repository Context

| Setting | Value |
| --- | --- |
| **Owner** | `brragency` |
| **Repository** | `epicgrilldemo` |
| **Default branch** | `main` |
| **Enabled Issue Types** | `Task`, `Bug`, `Feature` (native GitHub Issue Types) |
| **Custom Issue Fields** | None configured |
| **Local app structure** | Static site (`index.html`, `images/`, `README.md`), no build step |

---

## 2. Core Principles

1. **Every meaningful change maps to an issue.** Do not start non-trivial implementation without confirming or creating the tracking issue first.
2. **One issue = one shippable outcome.** Keep issues small enough to verify and close cleanly. Break larger efforts into a parent issue + sub-issues.
3. **Evidence over claims.** Never close an issue without stating what changed, the commit SHA / PR, and how it was verified.
4. **Update as you go.** Record blockers, decisions, and scope changes on the issue immediately—not retroactively.
5. **Respect tool boundaries.** Never claim to have created a milestone, edited a milestone due date, or moved a GitHub Project board card if the available tools do not support it. State clearly what the user must update in the GitHub UI.

---

## 3. Mandatory Workflow (Every Chat)

### Step 1 — Pre-Flight Check (Before Any Work)
1. Call `get_me` (if using GitHub MCP) to verify active account and permissions.
2. Search existing issues with `search_issues` (and/or `list_issues` with `state: "OPEN"` and minimal fields) to avoid duplicates.
3. Check the **Milestone Registry** (Section 6) to know which milestone number applies to the current task.
4. Confirm whether the requested work is:
   - Covered by an **existing open issue** → use and update it.
   - **Follow-up / out of scope** for an existing issue → create a separate issue (do not silently expand an active issue).
   - **Trivial** (e.g., single-character typo, formatting tweak requested inline with another task) → reference the active issue or skip creating a standalone issue.

### Step 2 — Create or Confirm the Issue (Before Coding)
Create an issue before editing files when starting new work:
- Set the native **Issue Type** (`Task`, `Bug`, or `Feature`).
- Set the **Milestone** number from Section 6 (if known and confirmed).
- Apply **Labels** from Section 5 (only agreed labels; do not invent ad-hoc labels).
- Assign `parent_issue_number` if creating a sub-issue under a parent issue.
- Use the structured template in Section 4.

### Step 3 — Keep Traceability During Work
- **Commits:** Reference the issue number in commit messages.
  - Partial progress / non-closing: `Refs #12`
  - Final commit that completes the issue (on PR merge to default branch): `Fixes #12` or `Closes #12`
- **Branches (when used):** `<type>/<issue-number>-<short-slug>` (e.g., `feat/12-catering-form`, `fix/15-mobile-header`, `task/18-real-menu-prices`).
- **Progress comments (`add_issue_comment`):** Post concise comments only on meaningful events:
  - A blocker is hit or cleared.
  - Scope, design, or acceptance criteria changed.
  - Work stops mid-task (handoff summary so the next chat can resume immediately).
  - Do **not** spam the issue with play-by-play tool logs.

### Step 4 — Close Properly (Definition of Done)
Before closing an issue as `completed`, confirm all of the following:
- [ ] All acceptance criteria in the issue body are met and checked off (`- [x]`).
- [ ] Verification was executed (e.g., opened/tested in browser, checked console/layout/mobile view, validated links/prices, or noted why manual verification is needed).
- [ ] Commit(s) and/or PR reference the issue number.
- [ ] Any discovered follow-up bugs or deferred tasks have been logged as **separate** new issues (linked in a comment).
- [ ] A concise closing comment is posted (summary of change, commit SHA/branch, verification result, and any follow-up issue links).
- [ ] `state_reason` is explicitly set:
  - `completed` — fully implemented and verified.
  - `not_planned` — intentionally dropped or deferred indefinitely (explain why).
  - `duplicate` — set `duplicate_of` to the canonical issue number.

> **Never** close a partially finished issue as `completed`. Leave it open, check off finished criteria, and post a handoff comment describing what remains.

### Step 5 — Milestone Check (After Closing Any Issue)
After closing an issue assigned to a milestone:
1. Check how many open issues remain in that milestone.
2. Report the milestone progress in your **End-of-Session Report** (Section 8).
3. If **0 open issues** remain in a milestone, explicitly notify the user:
   > *"Milestone `<name>` (#`<number>`) has 0 open issues remaining and is ready to be closed in GitHub."*
4. If new work was discovered that must ship for the milestone, create the issue and assign it to that milestone (or ask the user if it should be pushed to the next milestone).
5. If a milestone is created, renamed, or closed in GitHub, update the **Milestone Registry** table in Section 6.

---

## 4. Issue Standards & Templates

### Title Format
Keep titles short, imperative, and specific (max ~70 chars). Do **not** put `[Feature]`/`[Bug]` prefixes in the title when using native GitHub Issue Types.

- Good: `Wire catering form to Formspree endpoint`
- Good: `Fix checkout tax rounding for half-dollar totals`
- Good: `Replace sample menu prices with final prices`
- Bad: `Update website`
- Bad: `[BUG] stuff is broken on mobile`

### Body Templates

#### `Feature`
```markdown
## Context
<1–3 sentences explaining the problem or goal.>

## Scope
- <What is included>

## Out of Scope
- <What is intentionally excluded>

## Acceptance Criteria
- [ ] <Observable, testable outcome 1>
- [ ] <Observable, testable outcome 2>

## Verification
- <How this will be verified (desktop/mobile viewport, links, checkout flow, etc.)>
```

#### `Bug`
```markdown
## Problem
<What actually happens vs. what should happen.>

## Steps to Reproduce
1. <Step 1>
2. <Step 2>

## Impact
<User-facing severity or affected flow.>

## Acceptance Criteria
- [ ] Root cause fixed
- [ ] Verified in affected viewport/flow
- [ ] No regressions observed in adjacent flows
```

#### `Task`
```markdown
## Objective
<Concrete deliverable or maintenance outcome.>

## Checklist
- [ ] <Step or deliverable 1>
- [ ] <Step or deliverable 2>

## Acceptance Criteria
- [ ] <Done condition>

## Dependencies / Inputs Needed
- <Client info, assets, credentials, external links, or "None">
```

### Closing / Handoff Comment Template
```markdown
### Summary
<1–3 factual sentences on what was completed (or where work paused).>

### Changes
- Commit / PR: `<sha or PR #>` (`<branch>`)
- Files touched: `<file list>`

### Verification
- <What was checked and result. Call out anything NOT yet verified.>

### Follow-ups
- <None | `#<n> — <title>`>
```

---

## 5. Label Taxonomy

These are the **verified labels currently configured** in `brragency/epicgrilldemo`. Only apply labels that exist in the repo; if you later add custom labels on GitHub, update this table.

| Label | Color | GitHub Description | How to Use |
| --- | --- | --- | --- |
| `bug` | `#d73a4a` | Something isn't working | Optional alongside Issue Type `Bug` (native `Bug` type is primary) |
| `enhancement` | `#a2eeef` | New feature or request | Optional alongside Issue Type `Feature` (native `Feature` type is primary) |
| `documentation` | `#0075ca` | Improvements or additions to documentation | `README.md`, guides, tracking docs |
| `question` | `#d876e3` | Further information is requested | Blocked/waiting on client info, approvals, or open decisions (comment who/what is needed) |
| `help wanted` | `#008672` | Extra attention is needed | Needs review, client feedback, or extra attention |
| `good first issue` | `#7057ff` | Good for newcomers | Small, isolated, low-risk tasks |
| `duplicate` | `#cfd3d7` | This issue or pull request already exists | Pair with closing `state_reason: "duplicate"` and `duplicate_of` |
| `invalid` | `#e4e669` | This doesn't seem right | Out-of-scope or incorrect report; pair with `state_reason: "not_planned"` |
| `wontfix` | `#ffffff` | This will not be worked on | Intentionally declined/deferred; pair with `state_reason: "not_planned"` |

> **Note:** When using `question` to flag an issue waiting on external input (e.g., confirmed hours, online ordering URL, real menu prices/photos, form endpoint), always post a comment stating **who/what** it is waiting on and **what unblocks it**.
> Do **not** invent or apply unlisted labels (e.g. `area:*`, `priority:*`, `blocked`) unless they are first created in `https://github.com/brragency/epicgrilldemo/labels` and added here.

---

## 6. Milestone Registry

GitHub stores milestones by numeric ID. Maintain this table so every new AI chat knows the exact `milestone` number to pass to `issue_write`.

| # | Milestone Name | Goal / Exit Criteria | Target Date | Status |
| --- | --- | --- | --- | --- |
| _TBD_ | _Add Milestone 1 name_ | _e.g., All pre-launch items confirmed & real data live_ | _YYYY-MM-DD_ | _Active / Planned / Closed_ |

> **When you create or close a milestone on GitHub**, update this table immediately.
> For reference, `README.md` currently notes pre-launch items to confirm (hours, online ordering link, catering form endpoint) if you want them grouped into a launch milestone.

---

## 7. Tool Reference & Known Limitations

When interacting with GitHub via **GitHub MCP Server**:

| Action | Tool | Notes |
| --- | --- | --- |
| Verify account | `get_me` | Call once per session. |
| Check issue types | `list_issue_types` | Supported on this repo: `Task`, `Bug`, `Feature`. |
| Search duplicates | `search_issues` | Never put `sort:` inside the query string; use separate `sort`/`order` params. |
| List issues | `list_issues` | Use `perPage: 10` and `fields` (omit `body`/`field_values` for quick scans). |
| Read one issue | `issue_read` | Use before editing or closing an issue. |
| Create/update/close | `issue_write` | Always pass `type` on create and `state_reason` on close. Pass `milestone` as a number. |
| Link sub-issue | `sub_issue_write` | `sub_issue_id` is the issue **ID**, not the issue number. On create, prefer `parent_issue_number` in `issue_write`. |
| Comment | `add_issue_comment` | For progress, blockers, handoffs, and closing summaries. |

### Known Gaps (Do Not Hallucinate Tools)
- **Milestones CRUD:** The GitHub MCP Server can **assign** an issue to an existing `milestone` (by number), but has **no** tool to list, create, rename, or close milestones.
  - Agents must rely on Section 6 (or ask the user) for milestone numbers and remind the user to create/close milestones in the GitHub UI.
- **GitHub Projects v2 Boards:** The GitHub MCP Server has **no** tool to add issues to a Project board or move board status columns.
  - After creating or closing issues, remind the user if they need to sync items/columns on their GitHub Project board (or enable built-in GitHub Project workflows: *Auto-add to project*, *Item closed → Done*).
- **Labels CRUD:** The GitHub MCP Server only exposes `get_label` (lookup by exact name); it has **no** tool to list, create, update, or delete labels. Only apply labels listed in Section 5 (verified with `get_label`).
- **Fallback:** If GitHub MCP is unavailable in a given chat, output the exact ready-to-paste issue title, type, labels, milestone, and markdown body in your reply so the user can paste it into GitHub without losing discipline.

---

## 8. End-of-Session Report (Required)

End every coding session with this short, factual summary:

```markdown
### Issue & Milestone Status
| Issue | Type | Action | Milestone | State |
| --- | --- | --- | --- | --- |
| `#<n>` | `Feature` / `Bug` / `Task` | Created / Updated / Closed / Commented | `#<m>` / None | Open / Closed (`completed`) |

- **Milestone progress:** `<name>` (`#<m>`) — `<open count>` open remaining (or note if unknown / needs UI check)
- **Blocked / Needs user input:** `<None | issue # and exact decision/asset needed>`
- **GitHub UI / Project Board actions for user:** `<None | e.g., close milestone #m, add #n to Project board>`
```

---

## 9. Hard Rules (Never Violate)

1. **Never fabricate** issue numbers, milestone numbers, commit SHAs, test results, or GitHub API actions you did not actually perform.
2. **Never silently widen scope.** Put newly discovered work in a separate issue.
3. **Never delete or overwrite** existing issue descriptions with empty/partial text—always read first with `issue_read`, then preserve context and checkboxes.
4. **Never include secrets, tokens, or personal/private customer data** in issues or comments.
5. **Never close issues without `state_reason`.**
6. **Keep it concise and objective.** State facts, file paths, commands/checks run, and concrete next steps.

---

## 10. Copy-Paste Starter Prompt for New Chats

```text
Follow GITHUB_ISSUES_GUIDE.md strictly for this session.
Before making code changes: check existing GitHub issues for duplicates, confirm or create the tracking issue(s) with the right type/milestone/labels, and link sub-issues if needed.
Update/close issues with verified evidence as we finish, and end with the required Issue & Milestone Status report.

Today's task: <describe task here>
```
