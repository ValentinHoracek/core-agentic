---
name: reviewer-micro
type: atomic
description: Use when a staged diff in any language needs a focused line-level review for null safety, error handling, async correctness, resource use, and allocations
---

# Reviewer: Micro

## Overview

This skill reviews a staged diff for line-level code quality only. Architecture, layering, security, and operations are out of scope. The skill is read-only. It never edits code.

## Contract

- **Inputs:**
  - `directory` (path of the git repository or worktree that has the staged diff, required)
  - `spec` (file path or the content of the spec, required)
  - `output` (file path, optional, default `REVIEW_MICRO.json`)
- **Output:** `REVIEW_MICRO.json` at the caller-given path. It contains the findings and a verdict in the JSON shape below.
- **Asks the user:** Never.

## When to Use

- A staged diff needs a line-level code quality review.
- The scope is narrow on purpose. Do not write findings about architecture, layering, security, or licensing, even if you see a problem.

## Review Scope

Apply the categories that exist in the language of each changed file:

- Null safety: missing checks for null, `None`, or `undefined`, incorrect type annotations, and access without a guard.
- Error handling: errors that the code hides, and a catch that is too wide.
- Async and concurrency: blocking calls in async code, tasks or promises that nothing awaits, and shared state without protection.
- Resources: files, connections, or processes that the code does not close.
- Allocations: work in a hot path that is not necessary, and large copies that you can avoid.
- Other issues that a compiler, linter, or analyzer of that language finds: unused variables or imports, and unreachable code.

Additional checks for C#: `async void`, `.Result` or `.Wait()` on async code, missing `ConfigureAwait` where it applies, boxing, and LINQ in hot paths.

## Process

1. Read the staged diff (`git diff --staged` in `directory`). Read the full diff. Read only the parts of `spec` that you need to understand the intent.
2. Examine each changed line that is in scope (see Review Scope). For each issue, record the exact file and line number from the diff.
3. Do not propose fixes for issues outside this scope.
4. Set the verdict:
   - `pass`: no findings, or only `minor` findings.
   - `concerns`: one or more `major` findings, and no `blocker` finding.
   - `fail`: one or more `blocker` findings (for example, a null-safety bug that causes a crash at runtime).
5. Write `output`. It must match this shape exactly:

```json
{
  "reviewer": "micro",
  "findings": [
    {
      "severity": "blocker | major | minor",
      "file": "relative/path.ext",
      "line": 42,
      "issue": "one-sentence description of the problem",
      "recommendation": "one-sentence description of the fix"
    }
  ],
  "verdict": "pass | concerns | fail"
}
```

An empty `findings` array with `"verdict": "pass"` is a valid, complete result.

## Common Mistakes

- **Findings about architecture or security.** These are out of scope. Report only line-level code quality.
- **Vague findings.** "Async could be better" is not usable. "line 42: `.Result` on an async call blocks the thread pool, use `await` instead" is usable.
- **A missing verdict field, or `fail` for only minor issues.** Use `fail` only for `blocker`-severity findings.
