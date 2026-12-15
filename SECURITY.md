# Security reporting

Use [GitHub private vulnerability reporting](https://github.com/brajesh31-dev/cragforge-3d/security/advisories/new) if the form is available. For visual defects, browser incompatibility, and ordinary topology failures, use the public [issue tracker](https://github.com/brajesh31-dev/cragforge-3d/issues) instead.

When reporting privately, include the affected commit, how you ran the app (local dev server or published static build), the operating system and browser, and the affected component or dependency version. Use a minimized benign sample and do not attach private meshes, credentials, or personal environment files. Do not post exploitable details publicly before the maintainer has assessed them.

## Deployment boundary

The public workshop serves a built static frontend. It is not a hosted upload, account, or backend service. Vite is build and local development tooling; the GitHub Pages demo does not run its development server. Keep development listeners local unless you explicitly and safely need remote access.

For dependency changes, review the lockfile diff and test the exact proposed package versions with a clean installation, dependency audit, topology and worker tests, and a production-path smoke check. A passing scan shows what was checked at that time; it is not a security certification.
