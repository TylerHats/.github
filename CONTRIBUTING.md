# Contributing

Thank you for taking the time to look into contributing!

All `@TylerHats` repositories and issue trackers are **welcoming, LGBTQ+ friendly, and judgment-free spaces**—whether you're reporting your first bug, asking a configuration question, testing a build on different hardware, or opening a pull request.

*(Note: If a specific repository contains its own `CONTRIBUTING.md`, follow that file for repo-specific build dependencies, architecture notes, and test commands.)*

---

## Testing & Verification (No Code Required)

Because these projects are built and maintained solo alongside full-time IT work, **real-world testing is just as valuable as code changes**. I can only test against my own lab, hardware, and environments, so verification on setups I don't have access to helps a ton:

- Different Windows, Linux, macOS, and Android builds or hardware
- Active Directory / Entra ID domains and diverse network topologies
- Reverse proxies (Caddy, Traefik, Nginx, Cloudflare, Authentik/OIDC setups, etc.)
- Docker vs bare-metal systemd installations

Look for the pinned **Testing & Verification** issue in each repository or browse all open testing requests across the account here:
- [Open `needs-testing` issues across `@TylerHats`](https://github.com/search?q=user%3ATylerHats+label%3Aneeds-testing+is%3Aissue+is%3Aopen&type=issues)

When reporting test results, please include your environment/OS details, the release or commit tested, and what worked or failed.

---

## Reporting Bugs & Suggesting Improvements

Before opening a new issue, please check existing open issues to avoid duplicates. When filing a bug report, include:

- **Repository version / tag / commit** (and whether you deployed via Docker, bare-metal installer, or signed binary)
- **Environment details** (OS/version, reverse proxy if applicable, browser/client version)
- **Clear steps to reproduce** along with expected vs. actual behavior
- **Relevant logs** (please **redact secrets, tokens, passwords, and private domains/emails** before posting)

Feature requests and documentation corrections are also always welcome.

---

## Submitting Pull Requests

1. Fork the repository and create a branch from the default branch (usually `main`).
2. Keep changes focused and scoped to the bug or feature you are addressing.
3. Run the repository's existing test suite, linters, and build checks before opening the PR.
4. Update `README.md` or relevant docs/tests if behavior, configuration flags, or endpoints change.
5. Open a clear pull request describing **what changed**, **why**, and **how you tested it**.

---

## Reporting Security Issues

**Please do not open a public GitHub issue for suspected security vulnerabilities.**

If you discover a security bug:
1. Check whether the repository has a `SECURITY.md` with reporting details.
2. Otherwise, use GitHub's private vulnerability reporting on the repository's **Security** tab (**Report a vulnerability**), or contact `@TylerHats` privately via https://hatsthings.com.

---

## Licensing

Unless a repository specifies otherwise, contributions submitted to `@TylerHats` repositories are licensed under the target repository's `LICENSE` (and any additional license exception or contributor agreement documented in that repository).

---

## Code of Conduct

Participation in all `@TylerHats` projects is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).
