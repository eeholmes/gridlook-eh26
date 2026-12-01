# Handoff — 2026-12-01

Orientation for the next session. Open threads are a record, not a task list.

## State

- **Live:** <https://eeholmes.github.io/gridlook-eh26/>. Pages deploys from
  GitHub Actions on every push to `main`.
- **gridlook pinned at** `a2f6ed5` (`eeholmes/gridlook` `main`, 2026-11-25).
- **Catalog:** 76 stores from the 17 Zarr datasets on the hackathon summary
  page. It opens on the OceanSODA-ETHZ v2 fgco2 pyramid with Eli's chosen view.
  How the URLs were found, what the probe showed, and why the catalog is built
  this way are in [`docs/design/catalog.md`](../docs/design/catalog.md).
- **Branches:** `docs/audit-viewer-links` (viewer links in the audit report,
  PR pending).

## Shipped

- PR #1: catalog, deploy workflow, default-dataset script, README with gridlook
  credit and citation.
- PR #2: default view moved to OceanSODA v2 fgco2.
- PR #3: agent docs and `scripts/probe-catalog.test.ts`.
- PR #6: the data audit (issue #4): report, audit scripts, raw output.
- PR #7: the report states its plausibility-only scope up front.

## Data audit, issue #4

- The report is [`docs/audit-2026-11.md`](../docs/audit-2026-11.md), written
  for the EarthCODE team and data publishers: fixes grouped by kind, then
  per-dataset findings with evidence and severity. Raw output is in
  `audit/2026-11/`; the notes for an audit mode in `ocean-icechunks-skills` are
  [`docs/design/data-audit.md`](../docs/design/data-audit.md).
- **Viewer links** (branch `docs/audit-viewer-links`, 2026-12-01): every
  dataset and variable named in the report links to the live viewer with that
  store and variable open, as reference-style links collected at the end of
  the file. They were generated from `catalog.json` by a one-off script (not
  kept), which checked each variable against `audit/2026-11/values.json`. If a
  store URL in the catalog changes, edit the matching `[v-…]:` line. The
  "Summary of fixes" table gained a "Problem" column after `#`, at Eli's request,
  so the EarthCODE team can scan it. Link targets were not clicked in a
  browser before the PR.
- **gridlook issues filed** (2026-11-30, in `eeholmes/gridlook`):
  - #43 base64 `_FillValue` not decoded. On 2026-12-01 this was taken out of
    the report altogether (it had been fix 1, High): base64 is xarray's normal
    v3 output and Zarr v3 `fill_value` is meant to differ from `_FillValue`,
    so it is not a data defect. The report is for data producers only; the
    removed evidence and the research are comments on #43. Fixes renumbered
    1–7;
  - #44 Zarr v3 `fill_value` used as a mask, hiding real zeros. xarray does not
    mask with it for v3, so the report treats the data side as low-severity
    advice, not an error;
  - #45 the Icechunk fallback hides the MITHO JSON error ("Failed to fetch" in
    the browser, because the walk reaches CloudFerro's host root, whose 404 has
    no CORS header);
  - #46 three failed v2 requests before each v3 store opens.
- **Unexplained:** 4DMED biophysical "did not load" in the browser, while Node
  reads it (66 chunks, 47 MB). Not investigated; it would need the browser
  console.
- **Correction to the issue:** BICEP POC's land is masked. It looks wrong
  because a few extreme pixels stretch the min–max colour range.
- **Re-checked 2026-12-01** without gridlook (raw metadata, zarr-python, live
  STAC); corrections are listed in the report's "How the checks were made".
  The 4DMED biophysical STAC href was fixed by EarthCODE in the meantime. The
  re-check scripts were one-off and not kept. Not re-read: BICEP POC extremes
  and the FSLE land mask.

## Other open threads

- **MITHO** needs a data-side fix (bare `NaN` in `zarr.json`). Nobody has told
  the providers.
- **WAPOSAL** may be more clutter than use; Eli has not decided whether to keep
  all 31, one, or none.
- **Actions on Node 20.** The deploy log warns that `checkout@v4`,
  `setup-node@v4`, `upload-pages-artifact@v3` and `deploy-pages@v4` target Node
  20, which GitHub is retiring. Harmless for now.
- **gridlook-side idea:** taking the default dataset from the first catalog
  entry would retire `set_default_dataset.py`.

## Working notes

- Node 24 on this hub: `~/.local/opt/node-v24.20.0-linux-x64/bin`. The audit
  scripts run from a worktree of `~/gridlook` at `GRIDLOOK_REF` with its
  `node_modules` symlinked in (see the probe's header). Prettier is that
  checkout's `node_modules/.bin/prettier`.
- The value audit reads about 78 GB uncompressed (about 25 GB downloaded) and
  took 90 minutes. Use `ONLY=` to re-run a subset.
- `gh` here always gets `--repo eeholmes/gridlook-eh26`. On 2026-12-01 it was
  not logged in on this hub (`gh auth login` needed).
