# Security Policy

This is the default security policy for repositories in the `annie-mei` GitHub organization, including [`annie-mei`](https://github.com/annie-mei/annie-mei), [`auth`](https://github.com/annie-mei/auth), [`docs`](https://github.com/annie-mei/docs), and [`.github`](https://github.com/annie-mei/.github), unless a repository defines its own `SECURITY.md`.

## Supported Versions

Security fixes are provided on a best-effort basis for current releases and active development branches:

| Version / Branch | Supported |
| --- | --- |
| Latest release (where versioned releases are published) | Yes |
| Current `main` branch | Yes |
| Older releases and outdated commits | No |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

Instead, report vulnerabilities privately using **GitHub Private Vulnerability Reporting** on the affected repository:

1. Open the affected repository on GitHub (for example, [`annie-mei/annie-mei`](https://github.com/annie-mei/annie-mei), [`annie-mei/auth`](https://github.com/annie-mei/auth), [`annie-mei/docs`](https://github.com/annie-mei/docs), or [`annie-mei/.github`](https://github.com/annie-mei/.github)).
2. Go to **Security → Advisories → Report a vulnerability** (or open `/security/advisories/new` on that repository).
3. Submit a private report with enough detail for maintainers to reproduce and assess the issue.

When submitting a report, please include:

- The affected repository, branch or release version, and component or endpoint.
- Clear reproduction steps or a minimal proof of concept.
- Potential impact and any suggested mitigation, if known.

Please avoid including real secrets, tokens, or personal user data beyond what is strictly necessary to demonstrate the issue.

## Response Expectations

Annie Mei is maintained on a best-effort basis. Maintainers aim to review and acknowledge private vulnerability reports as time permits, follow up with clarifying questions if needed, and share updates in the private advisory thread during investigation and remediation.

Because maintenance is best-effort, there is no guaranteed response window, fix timeline, or bug bounty program.

## Coordinated Disclosure

Please coordinate disclosure privately through the GitHub security advisory thread and avoid publicly disclosing vulnerability details before maintainers have had a reasonable opportunity to investigate and address the issue.

Once a fix or mitigation is ready, maintainers may publish a GitHub Security Advisory to inform users and can credit the reporter or keep the report anonymous according to the reporter's preference.
