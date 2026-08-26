---
name: ship
description: Run tests and Checkstyle, abort on any failure, then commit staged changes.
---

# Ship

Use this skill to verify the project and commit staged changes.

## Steps

1. Run the complete test suite:
   `./mvnw test`

2. If any test fails:
    - Stop immediately.
    - Do not run Checkstyle.
    - Do not commit anything.
    - Report the test failure.

3. If all tests pass, run Checkstyle:
   `./mvnw checkstyle:check`

4. If Checkstyle reports any errors:
    - Stop immediately.
    - Do not commit anything.
    - Report the Checkstyle violations.

5. If both tests and Checkstyle pass:
    - Inspect the currently staged changes.
    - Generate a concise commit message describing the staged changes.
    - Commit all currently staged changes using that message.

6. Do not stage additional files. Only commit files that were already staged before running the skill.