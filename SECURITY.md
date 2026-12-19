# Security policy

## Reporting a vulnerability

Please report security issues through the [AWS vulnerability reporting page](https://aws.amazon.com/security/vulnerability-reporting/). Do not open a public issue.

## Chromium and Electron patching

The Cloud Starter Kit desktop app (`cloud-starter-kit-app`) is an Electron application, so it ships a copy of Chromium. The Chromium version is set by the Electron version in `cloud-starter-kit-app/package.json` and `package-lock.json`.

### Routine updates

- Dependabot checks `cloud-starter-kit-app` weekly and opens a grouped pull request for `electron`, `@electron-forge/*` and `electron-builder`.
- The Electron version stays within the three most recent supported major versions. A bump to a newer stable release is merged and released within 2 weeks of its publication.

### Newly disclosed vulnerabilities

Maintainers act on Chromium vulnerabilities as follows, measured from the day a fixed Electron release is available:

| Severity | Patch and release within |
| --- | --- |
| Critical, High, or listed in the CISA Known Exploited Vulnerabilities catalog | 30 days (target 14 days) |
| Medium | 60 days |
| Low | 120 days |

A patch means a merged update of Electron in the lockfile and a new release of the packaged app. Users must install the new release to receive the fix.

### Verification

Before release, run `npm ci` and `npm audit --omit=dev` in `cloud-starter-kit-app`, and start the packaged app.
