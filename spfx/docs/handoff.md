<!--
File Name: handoff.md
Project: Acroset
Description: Handoff checklist, local setup, and ownership notes for the Acroset SPFx app.
Author: Kaelan Groves
Version: 1.0.0
Created Date: 2026-04-23
Modified Date: 2026-04-23
Copyright: 2025. HEPI.
License: Proprietary.
-->

# Handoff

## Local Development Requirements

- Node.js `18.17.1`
- npm
- Trusted SPFx localhost development certificate
- Access to the tenant and SharePoint site
- Permission to the required list and document libraries

## Local Startup

1. Open a terminal in `acroset-form/spfx`.
2. Run `npm install`.
3. Run `gulp trust-dev-cert`.
4. Run `gulp serve`.
5. Open:

```text
https://hepartsint.sharepoint.com/teams/MSUSEngineering/_layouts/15/workbench.aspx?debug=true&noredir=true&debugManifestsFile=https%3A%2F%2Flocalhost%3A4321%2Ftemp%2Fmanifests.js
```

## Handoff Checklist

- The new owner can load `https://localhost:4321/temp/manifests.js` while `gulp serve` is running.
- The new owner knows the required list and folder dependencies.
- The new owner knows the default list title is configurable from the property pane.
- The new owner knows ownership and support contacts.
- The new owner knows tenant-specific paths are defined in `runtimeConfig.ts` and `config/serve.json`.

## Ownership

- Technical owner: `Kaelan Groves / MSUS Engineering`
- Business owner: `Jill Renfroe / IT`
- SharePoint site owner: `Chris Berry / MSUS Engineering`
- List schema owner: `Global Engineering`
- Folder or library owner: `Jill Renfroe / IT`
- Support contacts:
  - `kaelan.groves@hepi.com`
  - `chris.berry@hepi.com`
  - `jill.renfroe@hepi.com`

## Production package

Current solution version: `1.0.0.1`. Run from `spfx/` using Node `18.17.1` and the repository's installed Gulp CLI. On a clean machine, install the locked dependencies with `npm ci` first.

```bash
node --version
./node_modules/.bin/gulp clean
BROWSERSLIST_IGNORE_OLD_DATA=true ./node_modules/.bin/gulp bundle --ship
./node_modules/.bin/gulp package-solution --ship
```

`BROWSERSLIST_IGNORE_OLD_DATA=true` suppresses the stale Browserslist dataset notice that otherwise makes this locked toolchain report a ship-build failure. It does not suppress lint or compiler errors or update browser data. The separate baseline-browser-mapping age notice remains visible.

Package: `sharepoint/solution/acroset-spfx.sppkg`. Production assets are included in the package (`includeClientSideAssets: true`). `npm run build` alone is a development bundle, not this production release sequence.

### Deployment and acceptance

1. Review [release notes](release-notes.md), including the CSV limitations, and retain the currently deployed package for rollback.
2. Confirm the target app catalog and deployment owner; their values are not recorded in this repository.
3. Upload the new `.sppkg` to that catalog, replace the existing solution, and complete the tenant's deployment process. Update the site app where required by its installation setup.
4. Load a published page without localhost debug parameters. Confirm the web part loads from deployed assets.
5. Test one-set and two-set entry, Imperial and Metric units, retainer warning/blocking cases, and measurement validation.
6. Submit a passing calculation and a failed calculation; verify messages, both CSV files, and their linked `Acroset Log` records. Inspect CSVs using the limitations documented in the release notes.
7. Verify a controlled save failure leaves a clear retry message. Confirm any engineering notification automation separately.

Building the package does not deploy it. Tenant acceptance has to be recorded after these checks are performed.
