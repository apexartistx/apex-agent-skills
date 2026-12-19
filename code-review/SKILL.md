---
name: code-review
description: Review code or diffs for bugs, regressions, safety and missing tests.
---

# Code Review

In ApexCode, git_changes gives tracked file statistics against HEAD when work/ is a Git repository. Read the relevant files with read_file or read_range. A change summary alone cannot establish which lines changed. Ask for the patch if the requested comparison needs it and it is unavailable.

Establish the requested comparison and inspect the changed logic plus relevant callers. Trace data across trust boundaries, error handling and cancellation. Check lifetime, concurrency and persistence assumptions. Distinguish behavior introduced by a change from pre-existing behavior.

Lead with consequential, reproducible findings ordered by severity. Give the file and location, trigger, impact, and a minimal test or fix. Avoid unsupported findings or cosmetic churn. If no concrete defect is found, state scope, checks completed and remaining uncertainty. Keep review read-only unless changes were requested.
