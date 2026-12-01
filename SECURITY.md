# Security Policy

Security matters to these projects. Thanks for reporting problems responsibly.

## Reporting a vulnerability

**Please don't report security issues in public issues, pull requests, discussions or on social media.**

Use one of these private options:

1. GitHub private vulnerability reporting (preferred). Open the affected repository, go to the Security tab and choose "Report a vulnerability". If that option isn't available on the repository, use email instead.
2. Email: `sharadverma638+report@gmail.com`. Use a clear subject, such as `Security: <repository> - <short summary>`.

If you're not sure whether something is a vulnerability, report it privately anyway. A report that turns out to be harmless is better than a missed vulnerability.

## What to include

A good report helps get the problem fixed faster:

- The affected repository, version, commit or component
- A clear description of the issue and its impact (what an attacker could do)
- Steps to reproduce, or a minimal proof of concept
- Any relevant configuration, logs or environment details
- A suggested fix or mitigation, if you have one
- How you'd like to be credited, if at all

## What to expect

| Stage | What to expect |
|---|---|
| Acknowledgement | Best effort, with no guaranteed timeframe |
| Assessment | Maintainers may review the report and assess the severity |
| Updates | Updates may be shared as the issue progresses |
| Fix or mitigation | Depends on severity, complexity and available time; not guaranteed |

These repositories are maintained in spare time, by one person or a small group, so responses are best effort and not a guarantee.

## Coordinated disclosure

Please give the maintainers a reasonable chance to fix the issue before you share details publicly. The goal is to resolve and disclose within 90 days of the report, sooner for simple fixes, and to coordinate timing with you. That's a goal, not a commitment: some fixes take longer, and the maintainers may decide not to fix an issue or publish an advisory for a given report. Where a fix is released, an advisory may be published, with credit if you'd like.

## Good-faith research

Security research done in good faith is appreciated. Please:

- Only test against your own accounts, data and systems
- Avoid privacy violations, data destruction and service disruption
- Stop and report as soon as you confirm an issue, and don't go further than needed to demonstrate it
- Don't exploit a vulnerability beyond a minimal proof of concept
- Don't use social engineering, phishing or physical attacks against anyone

This policy is not an authorization to access any system, and it does not grant legal permission or protection. You are responsible for complying with all applicable laws and for how you carry out your research.

## Supported versions

Security fixes are generally intended for the latest release, or the default branch when a repository has no releases, but they're not guaranteed. Older versions may not get fixes, so please upgrade where you can. A repository may list its own supported versions in its own `SECURITY.md`, which takes precedence over this one.

## Scope

In scope:

- Source code, configuration and build or release artifacts in this account's repositories
- GitHub Actions workflows and other CI configuration that could expose secrets or allow code injection
- Exposed credentials, tokens or keys committed to a repository

Out of scope:

- Vulnerabilities in third-party dependencies or services. Please report these to the upstream maintainers (a heads-up is welcome if they affect us)
- Volumetric denial-of-service and automated scanner output with no demonstrated impact
- Issues that need an already-compromised device or physical access
- Missing best-practice headers or settings with no practical security impact

## If you find an exposed secret

Report it privately using the options above. **Please don't use the credential, and don't publish it.** The maintainers may revoke or rotate it and clean up the history where needed.

## Recognition

Reporters may be credited in advisories and release notes, at the maintainers' discretion. There is no bug bounty program, and no monetary rewards or other compensation are offered.

## Disclaimer

This policy describes intentions and good-faith practices. It is not a contract, warranty or service commitment, and it creates no legal obligation or duty of care for the maintainers. Software is provided under each repository's license, as is, without warranty of any kind.
