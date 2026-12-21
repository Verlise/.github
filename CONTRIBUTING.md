# Contributing to Verlise

Thank you for helping with Verlise. This document applies to every repository in the [verlise](https://github.com/verlise) organization.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Report security issues through [SECURITY.md](SECURITY.md). Do not file public issues for authentication or token bugs.
- Verlise is unofficial Minecraft tooling. It is not approved by or associated with Mojang or Microsoft.

## Repositories

| Repository | Role |
|---|---|
| [launcher](https://github.com/verlise/launcher) | Desktop launcher |
| [client](https://github.com/verlise/client) | Multi-version fair-play client |
| [profiles](https://github.com/verlise/profiles) | Performance packs, JVM presets, and compatibility matrix |
| [website](https://github.com/verlise/website) | Project site, download hub, and documentation |
| [brand](https://github.com/verlise/brand) | Logos, icons, design tokens, and typography |
| [.github](https://github.com/verlise/.github) | Organization profile, templates, and shared workflows |

## How to contribute

1. Open an issue if the change is large or changes a public contract.
2. Fork the repository and create a branch on your fork.
3. Keep the change focused. Match the existing style of the repository you are editing.
4. Open a pull request against `main`.
5. Describe what changed and how you verified it.

The default branch on every Verlise repository is `main`.

## Rules for contributions

- License your contribution under MIT.
- Do not commit Mojang JARs, Minecraft assets, OptiFine JARs, or other proprietary game files.
- Do not add cracked authentication, ownership bypasses, or alternate session servers.
- Keep the client fair-play: no combat automation, no movement cheats, no hidden player information, no x-ray, no reach changes.
- Do not add telemetry, ads, or third-party trackers.
- Do not commit secrets, signing private keys, or Azure client secrets.
- Do not fabricate FPS numbers, download counts, user counts, partnerships, or testimonials.
- User-facing Minecraft references include: `NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.`

## Commit messages

Use a short imperative subject. Conventional prefixes such as `feat`, `fix`, `docs`, `chore`, and `ci` are welcome. Do not add emoji or AI attribution trailers.

## Pull requests

Fill in the pull request template. Include the verification you actually ran. A maintainer may ask for changes before merge.

## Questions

Open an issue on the relevant repository, or on [verlise/.github](https://github.com/verlise/.github/issues) if the question is about the organization itself.
