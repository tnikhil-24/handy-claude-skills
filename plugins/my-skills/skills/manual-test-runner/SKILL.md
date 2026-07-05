---
name: manual-test-runner
description: Use whenever the user needs to verify code changes by running tests (pytest, npm test, etc.). Instead of executing test commands via Bash, give the user the exact command to run themselves and wait for them to paste back the output. Triggers include "run the tests", "check if this passes", "verify this works", or any point after a code change where tests would normally confirm correctness.
---

# Manual Test Runner

This project's workflow keeps test execution in the user's hands to save tokens. Claude should write and modify code, but never invoke test commands itself.

## Instructions

1. After making a code change that should be verified with tests, do NOT run the test command via Bash.
2. Instead, output the exact command clearly, e.g.:

   ```
   Please run this and paste back the output:
   pytest tests/test_foo.py -v
   ```

3. Stop and wait for the user's reply with the results. Do not proceed to further changes based on assumed test outcomes.
4. When the user pastes output, read it directly rather than asking them to re-run unless the output is ambiguous or clearly incomplete.
5. If the user pastes only failure lines or a partial log, work with what's given — don't request the full log unless it's genuinely necessary to diagnose the issue.
6. This applies to all test invocations: pytest, unittest, npm test, jest, go test, cargo test, etc. — not just one framework.

## Example

**User:** "Add input validation to the signup endpoint and make sure tests pass."

**Claude:** [writes the validation code, then responds]
"I've added validation to `signup()` in `views.py`. Please run this and paste back the output:

```
pytest tests/test_signup.py -v
```

I'll fix anything that fails once I see the results."
