# Handoff — 2026-12-03

Orientation for the next session. Open threads are a record, not a task list.

## State

- **Live:** <https://eeholmes.github.io/gridlook-eh26/>. Pages deploys from
  GitHub Actions on every push to `main`.
- **gridlook pinned at** `a2f6ed5` (`eeholmes/gridlook` `main`, 2026-11-25).
- **Catalog:** 76 stores from the 17 Zarr datasets on the hackathon summary
  page. It opens on the OceanSODA-ETHZ v2 fgco2 pyramid with Eli's chosen view.
  How the URLs were found, what the probe showed, and why the catalog is built
  this way are in [`docs/design/catalog.md`](../docs/design/catalog.md).
- **Branches:** only `main` and `docs/handoff-audit-skill-issue` (this
  handoff update).

## Shipped

- PR #1: catalog, deploy workflow, default-dataset script, README with gridlook
  credit and citation.
- PR #2: default view moved to OceanSODA v2 fgco2.
- PR #3: agent docs and `scripts/probe-catalog.test.ts`.
- PR #6: the data audit (issue #4): report, audit scripts, raw output.
- PR #7: the report states its plausibility-only scope up front.
- PR #8: viewer links for every dataset and variable in the report.
- PR #9: the base64 `_FillValue` finding removed from the report (a gridlook
  bug, not a data defect); fixes renumbered 1–7.
- PR #10: corrections from an independent re-check of the report.
- PR #11: CAREHeat category out of fix 4; Morlenn browser check; no
  references to earlier drafts.

## Data audit, issue #4

- The report is [`docs/audit-2026-11.md`](../docs/audit-2026-11.md), written
  for the EarthCODE team and data publishers: fixes grouped by kind, then
  per-dataset findings with evidence and severity. Raw output is in
  `audit/2026-11/`. What the audit taught about auditing is in
  [`docs/design/data-audit.md`](../docs/design/data-audit.md).
- **The lessons now feed a new skill.** On 2026-12-03 they went into
  [ocean-icechunks-skills#38](https://github.com/ocean-icechunks/ocean-icechunks-skills/issues/38):
  a standalone audit skill, called by `virtual-icechunk` and
  `archive-to-cloud`, combining this audit with the CEFI source-file audit
  (`noaa-nwfsc/cefi-icechunks`). Eli decided that the general source-file audit
  and the CEFI scan method move out of `archive-to-cloud` into it, and that
  append alignment (skills #3) gets a guard rather than a workaround. The work
  happens in that repo, not here. If `data-audit.md` gains lessons, add them to
  #38 too.
- **Viewer links** (PR #8): every
  dataset and variable named in the report links to the live viewer with that
  store and variable open, as reference-style links collected at the end of
  the file. They were generated from `catalog.json` by a one-off script (not
  kept), which checked each variable against `audit/2026-11/values.json`. If a
  store URL in the catalog changes, edit the matching `[v-…]:` line. The
  "Summary of fixes" table gained a "Problem" column after `#`, at Eli's request,
  so the EarthCODE team can scan it. Link targets have not been clicked in a
  browser.
- **The report is for data producers only.** Anything that is gridlook's
  problem goes to an `eeholmes/gridlook` issue, not the report. The test for a
  finding: is the store wrong by the Zarr spec or CF, or does it defeat clients
  other than gridlook? Check what the writer (usually xarray) does by default
  before calling something a defect; that is how the base64 `_FillValue`
  finding came out (PR #9, reasoning on gridlook #43 and in
  `docs/design/data-audit.md` item 2).
- **gridlook issues filed** (2026-11-30, in `eeholmes/gridlook`):
  - #43 base64 `_FillValue` not decoded. Two comments on it (2026-12-01):
    the research (Zarr v3 `fill_value` vs CF `_FillValue`, xarray always
    writes 8-byte float64 base64) and the evidence moved out of the report;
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
- **Re-checked 2026-12-01** (PR #10) without gridlook: raw metadata for all 76
  stores, zarr-python 3.4.2 reads, live STAC and CORS. The corrections are in
  the PR body and summarised in the report's "How the checks were made"; the
  biggest was WAPOSAL (sentinel declared as a non-standard `fill_value`
  attribute; `T_20Hz` overflow-like values; `Dist2coast_20Hz` capped at
  10000 m). The 4DMED biophysical STAC href was fixed by EarthCODE between the
  two runs. The re-check scripts were one-off and not kept. Not re-read: BICEP
  POC extremes (about 1.8 GB per map) and the FSLE land mask.
- **Fix 4 (flag `fill_value`), PR #11.** CAREHeat category is not an example:
  `fill_value` 0 but `_FillValue` NaN, and both gridlook (`getFillValue` at
  `a2f6ed5` takes `_FillValue` when `fill_value` is 0) and CF readers use NaN.
  Eli reopened both stores: category 0 is drawn. Why it looked blank in the
  first browser pass is unknown. The real examples are the Morlenn flags and
  OceanSODA `mask_sfc` (`fill_value` 0, no `_FillValue`); Eli confirmed in the
  browser that every Morlenn 0 is blank. Morlenn `n_neighbors` is all 0 in the
  first 120 steps, and its flags use 0 for land too.
- **No history in the report.** The EarthCODE team has not seen any draft, so
  the report states findings as they stand: no "earlier versions", no
  corrections list, nothing about things fixed during the audit. Keep it that
  way until the team has a version.

## Other open threads

- **MITHO** needs a data-side fix (bare `NaN` in `zarr.json`; the fix is to
  drop the `missing_value` attributes). Nobody has told the providers.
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
- `gh` here always gets `--repo eeholmes/gridlook-eh26`. Whether it is logged
  in varies by hub; check `gh auth status` first.
