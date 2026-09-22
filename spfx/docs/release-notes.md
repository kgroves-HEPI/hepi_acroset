# Release notes — 1.0.0.1

Prepared: 2026-09-22. Application source: `1a7a205` (latest application change: `c1a1209`). Comparison: April handoff commit `baac458` to `1a7a205`, restricted to `spfx/`. No release tags exist, so this is a documentation baseline, not a verified previously deployed version. Simulation is outside this release summary and SPFx build.

## Changes

- Added a measurement-set selector: two sets remain the default; one-set mode requires only Set 1 and uses its fit. Two-set mode evaluates Set 1, Set 2, and their combined averages.
- Undersized retainers can proceed after the displayed warning/error and reusability check. Oversized retainers in the red tier still block submission. Measured retainer thickness is still required.
- Submission messages distinguish calculation success from save success. Failed calculations can be saved for review without a shim recommendation; failed saves tell the operator to keep the page open and retry.
- CSV cells beginning with `=`, `+`, or `@` (including after whitespace) receive an apostrophe prefix. Negative values remain numeric; this is targeted sanitization, not comprehensive spreadsheet formula protection.
- Grouped form, calculation, lookup, validation, and export code under `src/features/acrosetForm`; shared SharePoint initialization lives under `src/platform/sharepoint`. Added explanatory comments and centralized runtime configuration.
- Updated the browser mapping development dependency and refreshed handoff/ownership documentation.

## Release metadata

The solution version advances from `1.0.0.0` to `1.0.0.1` for this package. Solution and feature IDs remain unchanged. The feature version remains `1.0.0.0` because no feature provisioning changes were made. The npm project version remains `0.0.1`; it is separate from the SharePoint solution version.

## Known limitations in the stable source

- Results CSV values for `chosen_shim_unit` and `chosen_shim_torque_ftlb` are written in the opposite order from their headers. Consumers must account for this pending a source fix.
- The CSV header `preload_ftlb` receives the lookup preload displacement in the active measurement unit, despite its name.
- Measurement exports retain Set 2 rows in one-set mode. Switching to one set clears Set 2 measurements, leaving blank values in those rows; Set 2 and Combined result fits are marked `Not entered`.
- Calculation failure text says engineering has been notified, but this repository only uploads files and writes a list item. Any actual notification depends on external SharePoint automation, which has been verified.
- File uploads and the list write are sequential, not transactional. A later failure can leave uploaded files without a corresponding list record.

Application source was preserved during this release preparation. Tenant submission and deployment require the manual checks in [handoff](handoff.md).

## Local build verification

- Node `18.17.1`; existing installed dependencies, with no dependency updates.
- `gulp clean`: passed.
- Production bundle: lint, TypeScript, and webpack passed. Initial invocation reported a stderr failure from stale Browserslist data; `BROWSERSLIST_IGNORE_OLD_DATA=true gulp bundle --ship` completed successfully. Baseline browser mapping still emits an age notice.
- `gulp package-solution --ship`: passed.
- Package archive integrity, embedded JavaScript, and solution version `1.0.0.1`: verified.
- Package: `sharepoint/solution/acroset-spfx.sppkg`.
- SHA-256: `b6fed307b99fd1e90e68c927c0b61a89b39bd12e20925960e4c15f91d589b972`.
- No tenant deployment or browser/SharePoint acceptance tests were performed.
