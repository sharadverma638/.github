# Contributing

Thanks for wanting to contribute. Bug reports, documentation fixes, ideas and code all help, and every bit is appreciated.

These are the general guidelines for the repositories under this account. If a repository has its own `CONTRIBUTING.md` or describes a different process in its README, **follow that one instead**. Use your judgment too: a small personal or learning repository doesn't need every step below.

## Quick links

- [Code of Conduct](https://github.com/sharadverma638/.github/blob/main/CODE_OF_CONDUCT.md): how we treat each other
- [Security policy](https://github.com/sharadverma638/.github/blob/main/SECURITY.md): how to report vulnerabilities privately
- [Getting help](https://github.com/sharadverma638/.github/blob/main/SUPPORT.md): where to ask questions

## Ways to contribute

- Report a bug or suggest an improvement
- Improve documentation, examples or error messages
- Review pull requests and help others in issues
- Fix a bug or add a feature
- Add tests, or make the build and CI more reliable

You don't need to write code to help.

## Before you start

1. Search first. Check open and closed issues and pull requests for duplicates.
2. Talk before big changes. For anything beyond a small fix (new features, API changes, large refactors), open an issue first so we can agree on the approach before you spend time on it.
3. Read the project docs. The README explains how to set up, build and test the project.
4. Keep each change focused. Small changes are easier to review and safer to merge.

## Workflow

1. Fork the repository, or create a branch if you have write access.
2. Create a branch from the default branch with a descriptive name, like `fix/short-description`, `feat/short-description`, `docs/short-description` or `chore/short-description`.
3. Make your change and match the existing style and naming.
4. Test it. Add or update tests, and run the test suite and any linters before you push.
5. Update the documentation and changelog if behavior, usage or configuration changes.
6. Commit using the format below.
7. Open a pull request, fill in the template, and link the related issue.
8. Respond to review by pushing follow-up commits to the same branch.

## Commit messages

Write clear commit messages. The [Conventional Commits](https://www.conventionalcommits.org/) style is recommended because it keeps history readable and makes changelogs easier to automate. If a repository uses another convention, follow that one.

```
type(scope): short summary in the imperative mood

Optional body explaining what changed and why, not how.
Wrap at about 72 characters.

Closes #123
```

Common types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
Mark breaking changes with `!` after the type (for example `feat!:`) or a `BREAKING CHANGE:` footer.

## Pull request standards

| Expectation | Why it matters |
|---|---|
| Focused scope, no unrelated edits | Easier to review and revert |
| Clear description of what and why | Reviewers need context, not just a diff |
| Tests for new behavior and bug fixes | Prevents regressions |
| CI is green | Reviewers shouldn't have to debug your build |
| Linked issue, where one exists | Keeps decisions traceable |
| No secrets or personal data | Git history is permanent |

Draft pull requests are fine for early feedback. Mark the PR ready for review when the checklist is done.

## Ready to merge

A change is ready when these are true (skip any that don't apply):

- [ ] It does what the issue or description says, and nothing unrelated
- [ ] Tests cover the new or changed behavior, and all checks pass
- [ ] Documentation and examples are updated
- [ ] Backward compatibility is kept, or the break is called out and justified
- [ ] Error handling, edge cases and security were considered
- [ ] New dependencies are necessary, maintained and license-compatible

## Review process

- "Maintainers" means whoever maintains the repository, whether that's one person or a team. They review as time allows, usually within a few days, but there's no guaranteed turnaround.
- Feedback is about the code, never the person. Please give and take it that way.
- A maintainer may ask for changes, suggest another approach, or decline a change that doesn't fit the project's direction. That isn't a judgment of your effort.
- Pull requests that sit inactive for a long time may be closed to keep the project organized. You're welcome to reopen them later.

## Quality

- Readability first. Clear and simple beats clever.
- Compatibility. Don't break public interfaces without discussion.
- Security. Validate input, avoid unsafe defaults, and never commit credentials.
- Reliability. Think about failure cases, not just the happy path.
- Dependencies. Add one only when it's worth it, and prefer well-maintained ones with compatible licenses.

## Using AI tools

AI tools are fine to use, but you're fully responsible for what you submit. Understand every line, check that it works, make sure it doesn't copy code you have no right to use, and don't submit bulk generated changes you haven't reviewed. If AI did a lot of the work, say so in the pull request.

## Licensing

By contributing, you confirm that you wrote the work (or have the right to submit it) and that it can be distributed under the license of the repository you're contributing to. If a repository asks for a sign-off (DCO), add it with `git commit -s`.

## No guarantees

Contributions are voluntary and unpaid. Submitting one doesn't guarantee that it will be reviewed, merged or credited, and maintainers may accept, edit or decline any contribution at their discretion.

## Security issues

Please don't report vulnerabilities in public issues or pull requests. Follow the [security policy](https://github.com/sharadverma638/.github/blob/main/SECURITY.md).

## Thank you

Maintainers volunteer their time, and so do contributors. A little patience and courtesy keeps this a good place to build things.
