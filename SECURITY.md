# Security

Please do not publish credentials, visitor data, replay recordings, session cookies or a live exploit in an issue or pull request.

Use the repository's **Security → Report a vulnerability** option when it is available. If private reporting is not enabled, open a minimal issue asking for a private reporting channel, without vulnerability details or sensitive attachments. There is no published response-time guarantee.

A useful private report describes the affected version, prerequisites, impact and reproduction using a disposable instance and synthetic data.

If credentials have been committed, revoke or rotate them with the provider first. Removing a file or adding it to `.gitignore` does not remove it from Git history, forks, caches or existing clones. Coordinate any history rewrite with the repository owner; never force-push a cleanup unilaterally.

Operators are responsible for their deployment's credentials, access, backups, collection settings and data retention. See [deployment](docs/deployment.md) and [repository data policy](docs/repository-data.md).

## Supported code

Security fixes target the current `main` branch. Older commits and upstream Umami releases are not maintained by this project. Include the release version or the exact commit in a report. Releases are tagged on GitHub; a tag marks a tested commit, not a separately maintained branch.

## Dependency review

CI checks production dependencies with `pnpm audit --prod --audit-level high`. Run `pnpm audit` as well when reviewing development-tool updates; a production-only pass does not cover the build and test toolchain.

As of 2026-12-25, the full audit reports 13 findings (2 high, 11 moderate), none in production dependencies, all in development tools whose parents still require affected major versions: `domutils` and `css-what` through `@svgr/cli → svgo → css-select` (icon generation from the repository's own SVGs), and `glob` and `minimatch` through `@opennextjs/cloudflare`. The findings remain visible in the full audit; do not suppress them or treat a clean production audit as a clean full audit. Recheck them when updating those tools.
