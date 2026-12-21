# Security policy

Verlise takes security reports seriously. Authentication, token handling, download integrity, and updater signing bugs can put player accounts at risk.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

## Supported versions

Security fixes land on `main` of the affected repository. Use the latest published release of the launcher or client when one exists.

## Report a vulnerability privately

Do not open a public issue for a vulnerability. Do not paste access tokens, refresh tokens, device codes, authorization codes, or account credentials into any report.

Use GitHub private vulnerability reporting on the affected repository:

1. Open the repository on GitHub.
2. Open the **Security** tab.
3. Choose **Report a vulnerability**.

Use that path on the repository that owns the bug:

- [verlise/launcher](https://github.com/verlise/launcher/security/advisories/new)
- [verlise/client](https://github.com/verlise/client/security/advisories/new)
- [verlise/profiles](https://github.com/verlise/profiles/security/advisories/new)
- [verlise/website](https://github.com/verlise/website/security/advisories/new)
- [verlise/brand](https://github.com/verlise/brand/security/advisories/new)
- [verlise/.github](https://github.com/verlise/.github/security/advisories/new)

If private reporting is not available on a repository, open a public issue on [verlise/.github](https://github.com/verlise/.github/issues) that asks for a private contact path. Do not include vulnerability details, tokens, or reproduction steps that expose a live account in that issue.

## What to include

- The repository and version or commit
- The impact you observed
- Steps to reproduce, with secrets removed
- Whether a Microsoft account, Minecraft session, or local file was involved

## What not to report as a public issue

- Microsoft, Xbox, or Minecraft token handling
- Ownership-check bypasses
- Hash-check bypasses
- Updater signature failures
- Any bug that can leak credentials or launch the game without ownership

## Disclosure

Maintainers will acknowledge a private report, investigate it, and publish a fix or advisory when it is ready. Please give us time to ship a fix before discussing the issue in public.
