---
name: python-development
description: Implement, debug or test Python programs and project dependencies.
---

# Python Development

In ApexCode use inspect_runtime to check common package availability without running user code. Confirm imports with an approved script when needed. The execution environment is isolated from the user's normal Python package paths. Never assume a package installed in another project is available.

Read the relevant package metadata and existing tests before choosing a library. Check the interpreter and import availability in the same environment used for execution. Keep dependencies local. Avoid silently substituting packages or changing global settings.

For a failure, capture the smallest reproducible input, identify the first relevant traceback frame and add a regression check. Use pathlib and explicit file encodings. Keep library imports free of side effects. For ApexCode Python tools, put scripts in work/ and use paths relative to work/ inside them. Request execution with run_python. Use run_tests for test modules and distinguish failed, skipped and unrun checks.
