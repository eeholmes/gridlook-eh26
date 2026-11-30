# Handoff — 2026-11-30

Orientation for the next session. Open threads are a record, not a task list.

## State

- **Live:** <https://eeholmes.github.io/gridlook-eh26/>. Pages deploys from
  GitHub Actions on every push to `main`. The last deploy (PR #2) succeeded.
- **gridlook pinned at** `a2f6ed5` (`eeholmes/gridlook` `main`, 2026-11-25).
- **Catalog:** 76 stores from the 17 Zarr datasets on the hackathon summary
  page. It opens on the OceanSODA-ETHZ v2 fgco2 pyramid with Eli's chosen view.
  How the URLs were found, what the probe showed, and why the catalog is built
  this way are in [`docs/design/catalog.md`](../docs/design/catalog.md).
- **Branches:** `feat/data-audit` (the audit, no PR yet). PR #5 was closed as
  superseded and its branch deleted.

## Shipped

- PR #1: catalog, deploy workflow, default-dataset script, README with gridlook
  credit and citation.
- PR #2: default view moved to OceanSODA v2 fgco2.
- PR #3: agent docs and `scripts/probe-catalog.test.ts`.

## In progress: data audit, issue #4 (branch `feat/data-audit`)

The plan, audience (EarthCODE publishers) and order are in the issue, agreed
with Eli on 2026-11-26.

- **Done:** steps 1–4 and 6, and the report.
  - The report is [`docs/audit-2026-11.md`](../docs/audit-2026-11.md): fixes
    grouped by kind, then per-dataset findings with evidence and severity.
  - The notes for an audit mode in `ocean-icechunks-skills` are
    [`docs/design/data-audit.md`](../docs/design/data-audit.md).
  - Eli's browser pass is recorded in the checklist (2026-11-30). It confirmed
    18 of 20 predictions; the other two are MITHO and 4DMED biophysical below.
  - Raw output is in `audit/2026-11/`.
- **Not done:** file the gridlook issues in `eeholmes/gridlook` (Eli's go-ahead
  needed; another repo), and open the PR. `gh` was logged out on this hub on
  2026-11-30.
- **gridlook-side issues to file** (not in the EarthCODE report):
  - base64 `_FillValue` is not decoded;
  - Zarr `fill_value` 0 masks real zeros in flag and category variables;
  - on a store that fails to parse, the Icechunk fallback walks up to the host
    root. CloudFerro's host-root 404 has no CORS header, so the browser shows
    "Failed to fetch" (MITHO), where Node shows "Not a valid icechunk
    repository". Both hide the bare-`NaN` JSON error;
  - every v3 store costs 3 failed v2 requests before it opens.
- **Unexplained:** 4DMED biophysical "did not load" in the browser, while Node
  reads it (66 chunks, 47 MB). Not investigated; it would need the browser
  console.
- **Correction to the issue:** BICEP POC's land is masked. It looks wrong
  because a few extreme pixels stretch the min–max colour range.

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
- `gh` here always gets `--repo eeholmes/gridlook-eh26`.
