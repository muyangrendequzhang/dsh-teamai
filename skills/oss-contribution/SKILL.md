---
name: oss-contribution
description: "Contribute to a mature open-source repo end to end: decide whether a finding is worth an issue, search for duplicates with the project's own claim workflow in mind, write an issue the triage bot will not bounce, and land a PR that survives review. Use when the user wants to report a bug upstream, find something worth fixing, or take an existing issue to a merged PR."
whenToUse: "The user wants to contribute to an open-source project — find a bug, file an issue, claim work, or get a PR merged. Also use when a filed issue or PR is stuck (bot labelled it not-a-bug, no maintainer reply, competing claimant, review asked for changes)."
metadata:
  version: "1.0.0"
---

# Contributing to a Mature Open-Source Repository

Distilled from real work on AgentScope (agentscope-ai/agentscope), where the
ratio of attempts to merged changes was roughly 5:1. Most failures were not
"could not find a bug" — they were "found the wrong kind of thing" or "got the
framing wrong". This skill encodes what actually worked.

## Before anything: is the finding worth reporting?

Spend the effort on classification first. One type converts; the others mostly
do not.

| Kind | Example | Conversion |
|---|---|---|
| **Input → wrong output**, pure function | `repair('{"a": tru}')` returns `{'a': 'tru, '}` | **highest** |
| **Two implementations disagree** | 6 extras raise a friendly `ImportError`, 9 raise a bare `ModuleNotFoundError` | **high** |
| **Invariant violated** | guard only checks "anything missing?", never "anything changed?" | **high** |
| **Resource dangling** | a task finished with an exception nobody retrieved | **medium** |
| **Feature request dressed as a bug** | "please add a friendlier message" | **low** — will be closed or sent to Discussions |
| **Design disagreement** | "the cascade should be optional" | **low** unless framed as a question |

The winning shape, every time:

- reproducible **without network, API key, or model**
- a **file:line** you can point at
- an **existing convention that this site violates** (this is the strongest
  possible framing — it is not "please add X", it is "you already do X in six
  places")

If the finding is a feature request, stop. Open a Discussion instead, or do not
file.

## Search for duplicates before writing anything

A duplicate costs you the whole cycle. Search with `in:title`, and search PRs
separately — many contributors skip the issue and open a PR directly.

```powershell
function Find-Dup($kw) {
  $q = [uri]::EscapeDataString("repo:<owner>/<repo> $kw")
  $r = Invoke-RestMethod "https://api.github.com/search/issues?q=$q&per_page=10"
  "=== $kw  total=$($r.total_count) ==="
  $r.items | Select-Object number,state,title | Format-Table -AutoSize -Wrap
}
Find-Dup 'ImportError in:title'
Find-Dup 'is:pr is:open <your keyword>'
```

Rules that matter:

- **`in:title`** — full-text search is unusable on a busy repo.
- **`is:pr`** — half the work is done in PRs with no linked issue.
- **`label:"triage/confirmed"`** — the label name usually contains a slash, so
  it must be quoted or the query silently matches nothing.
- Check the project's **own claim workflow** (`.github/workflows/issue-claim.yml`
  or CONTRIBUTING) — it tells you whether `/assign` is honoured, when, and how
  long a claim lasts.

## Writing the issue

Use the repository's own template if one exists (`.github/ISSUE_TEMPLATE/`).
Fill every required field; a bot will bounce an incomplete one.

The skeleton that has worked repeatedly:

```markdown
### Background / Description

<X> already does <the right thing> at <file:line>:

    <the correct code or message, quoted>

But <Y> does not. <One sentence on why that is a defect, not a feature.>

### Error Messages

<If nothing is raised, say so explicitly and paste the actual output.>
No exception is raised — the wrong value is returned as if it were correct.

### Steps to Reproduce

1. <Minimal, copy-pasteable. No network, no key, no model.>
2. <Show actual output>
3. <Show a control case that behaves correctly, proving the contrast>

### Expected

<The correct output, ideally copied from the place that already does it right.>

### Environment

- Version: <exact commit>
- Python/Node: <version>
- OS: <platform>
```

Two sections do the real work:

1. **"already does X at file:line"** — reframes the report from a request into
   an inconsistency.
2. **the control case** — proves the defect is specific, not a misunderstanding.

Never write "this is a bug" without a reproduction. Never argue with the triage
bot; it is a classifier, not a person. If it misfires, reply once with the
version, the reproduction, and the expected behaviour, and say plainly that the
defect is the inconsistency, not the absence of a feature.

## Claiming, and the race

Claim mechanics vary, but the failure mode is universal: **someone claims one
minute after you file.**

- On a bot-gated repo, `/assign` is often rejected while the issue is still
  `triage/verifying`. Sending a natural-language "I would like to take this, I
  have a fix" can succeed where `/assign` fails, because the gate routes prose
  through a classifier.
- **The PR is the stronger claim.** If a competing PR already exists, the
  maintainers defer to it regardless of who claimed first. Open the PR early.
- A claim that sits idle is released (commonly 14 days). A comment renews it.

## Getting the PR merged

### Match the maintainer's existing style exactly

Before writing a line, find the most recent merged change in the same area and
copy its shape: exception type, message wording, quoting, where the guard sits.
The first PR is usually rewritten because it invented a style the repo does not
use. Specific traps observed:

- catching `ImportError` where the repo catches `ModuleNotFoundError` (too
  broad — it hides "installed but broken")
- putting a guard in `__init__` where the repo deliberately keeps construction
  side-effect free and fails on first use instead
- unquoted `pkg[extra]` in a suggested command (shells expand the brackets)

### Scope small, and say what you left out

Four files beat nine. If the issue names nine sites, take the four that share a
shape, and state in the PR body which five you deliberately left and why. This
preempts "did you miss these?" and reserves the second batch for you.

### Verify before pushing, and paste the numbers

```powershell
<test runner> <targeted tests>     # report exact counts
<linter> <changed files>
<formatter> --check <changed files>   # pin the version the repo pins
```

Then state the results in the PR body. If some tests fail, check whether they
fail on a clean checkout of upstream first, and say so:

> Two failures in `x_test.py` are pre-existing on a clean `<sha>` (the `rg`
> binary is not installed here), confirmed by running the same suite upstream.

That sentence has saved more reviews than any amount of clean output.

### What the PR body needs

```markdown
Fixes #<issue>

<One paragraph: what was wrong, what this changes, why it matches the repo's
existing convention.>

<Table of sites, if more than one.>

## No behaviour change

<When the dependency is present, nothing changes. State this explicitly.>

## Verification

- <test counts, exact>
- <linter / formatter results>
- <anything pre-existing you had to rule out>

Environment: <version>, <commit>, <platform>.
```

## When the maintainer rewrites your PR

This will happen, and it is not a rejection. A maintainer who pushes a commit
onto your branch has accepted the issue and is correcting the implementation.
Read the diff for what they changed — it is the most accurate style guide the
project will ever give you — then:

- do not push competing changes onto that branch
- reply once, acknowledging the specific improvement, and ask whether the
  remaining scope should be a separate PR
- the original commit stays in history; the code is theirs, the issue framing
  was yours

## Recovering a stuck contribution

| Symptom | Move |
|---|---|
| Bot labelled it `not-a-bug` | Reply once with version + reproduction + expected, no argument. Then let it sit. |
| No maintainer reply for a week | One short, factual ping. Do not re-ask. |
| Someone else claimed | Check for their PR. If none exists and yours does, say so plainly in one comment. |
| Your PR was rewritten and merged | Take the style lesson, open a fresh issue for the remainder. |
| Issue closed as "completed" but only partly fixed | Open a **new** issue naming the remainder and referencing the merged PR. Do not reopen or complain. |

## The honest ratio

Most attempts do not convert, and that is normal at this level of maturity:
a repo with hundreds of contributors has already swept the shallow defects.
Budget for it. The two things that consistently work are **an inconsistency
between two implementations** and **a pure function that returns a wrong value
for a malformed input** — both need no domain knowledge, only a comparison and
a reproducible input.
