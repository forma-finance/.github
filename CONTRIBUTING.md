# Contributing

Forma is a proprietary product of Kogut Studios. External contributions are not accepted at this time.

## For the team

- **Work starts from an issue.** Its body has five sections, in this order: Why, Scope, Acceptance criteria, Dependencies, Links. It carries one `type:` label and one `priority:` label. `needs: owner` marks what only the founder can do.
- **One issue, one branch, one pull request.** Each repository's README says how its branches are named.
- **Commits follow [Conventional Commits](https://www.conventionalcommits.org/).** Merges are squashed, so the pull request title becomes the commit on `main`: write it as the commit you want in the history.
- **A pull request links its issue** with `Closes #N` only when it meets every acceptance criterion; otherwise `Part of #N`. Fill in the template's Definition of Done item for item.
- **Nothing merges without its checks having run** on the last commit. The pull request says where they ran.
- **`main` is always releasable.** A release is a tag on a commit that is already on `main`.
- **Compliance logic lives in the rule engine.** No screen and no page restates a rate, an amount or a deadline.
- **Secrets never go into git**, issues, pull requests or logs. Tests and fixtures use made-up data, never a real person's records.
- **English** in every file, issue, pull request and commit. User-facing text is written in Ukrainian, Polish and English together.

The full rules are in each repository's own documentation.
