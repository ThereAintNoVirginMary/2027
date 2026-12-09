# Agent instructions

Follow the repository's rules: @.cursor/rules/commits.mdc @.cursor/rules/deploy.mdc @.cursor/rules/file-structure.mdc @.cursor/rules/typescript.mdc

## Merging

You work as the bot account, through pull requests.

- Merge your own pull request yourself, with a squash merge, when every check is green.
- A pull request that touches a file in `.github/CODEOWNERS` waits for the camp lead's review. Do not merge around it, and never try to get past a required review or a check. Say in the pull request that it waits for review, and why the change is needed.
- Keep sensitive changes in their own small pull request, so the rest can merge without waiting.
- Before you merge, say in the pull request what you checked.

## Data

The app holds campers' personal data. Never copy it out of Firebase, into logs, issues, or pull requests. Test with made-up people.
