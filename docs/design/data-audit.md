# What the November 2026 data audit taught about auditing published stores

Written 2026-11-30, at the end of the audit in issue #4. The issue asked for notes
on what could become a data and metadata audit mode in `ocean-icechunks-skills`.
The existing `virtual-icechunk/references/audit.md` reviews build workflows, not
published data. These notes are input for that mode, not the mode itself.
The findings are in [`../audit-2026-11.md`](../audit-2026-11.md).

## What found real problems, in order of yield

1. **Read the values, not just the metadata.** Sentinels that nothing declares
   (item 4) only show up in the data. Reading a map and asking what a client
   would make of it is also how the base64 `_FillValue` below was found.
2. **Compare the declared fill with the bits on land, and with every place a
   fill can be declared, but check the writer's convention and the spec before
   calling a mismatch a data defect.** There are three places: the Zarr array
   `fill_value`, the CF `_FillValue` attribute, and `missing_value`. In the
   xarray-written v3 stores, `fill_value` (0 or NaN) differed from the land
   sentinel, and the float `_FillValue` was base64 text (xarray's
   `FillValueCoder`, always 8 bytes of little-endian float64). The first draft
   of the report called this the largest data problem. It is not one: in Zarr
   v3 `fill_value` only says what unwritten chunks contain and is meant to
   differ from the CF missing-data marker (pydata/xarray#9552), and base64 is
   what xarray writes. The stores read correctly in xarray; gridlook, which
   does not decode the base64, was the problem
   ([eeholmes/gridlook#43](https://github.com/eeholmes/gridlook/issues/43)).
   The reclassification, with sources, is on that issue.
   Also look for fill-like attributes under other names: WAPOSAL declares its
   sentinel as an attribute called `fill_value`, which `audit-values.test.ts`
   did not read, so the first report called it undeclared.
3. **Re-check the report with a second reader before it goes out.** A pass
   with zarr-python and raw metadata, on 2026-12-01, corrected several claims the
   gridlook-based scripts had produced or the write-up had stretched (WAPOSAL
   sentinels attributed to the wrong variables, float64 chunk sizes quoted as
   float32, a download figure that belonged to the wrong slice). Summary
   statistics are easy to misattribute when written up by hand.
4. **Find sentinels statistically.** A value covering at least 1% of a map and
   sitting at one end of the distribution, or above 1e15, catches undeclared
   sentinels (WAPOSAL, FSLE's land zeros, `1` in error fields). It also flags real
   values (0 ice fraction, −1.8 °C freezing water, constant uncertainty fields),
   so every candidate needs a human judgement. Record the top values with their
   bits, so that near misses (9.96921e36 against 9.969209968386869e36) are
   visible.
5. **Use the visualisation client's own selection.** Reading "the first map" the
   way the viewer does (last two dimensions, others at index 0) is what exposed
   the depth-last stores and the empty first time steps. An audit that picks
   dimensions by name would have read the right map and missed the problem.
6. **Count bytes per map, not bytes per chunk.** Chunks that span many time
   steps look reasonable alone (50 MB) but make every map read cost 10–200 times
   the map. Wrapping `fetch` to count requests and bytes per stage gave this
   directly.
7. **A browser pass is still needed, for few stores.** One store per dataset,
   each with a written prediction, took the owner one sitting. It confirmed the
   predictions for 18 of 20 stores and found two things Node could not: MITHO's
   error is "Failed to fetch" in a browser (CORS on a probe above the bucket),
   and one store did not load at all.

## What matters for visualisation in particular

- **The colour range.** Viewers start from min to max of the first map. One
  unmasked sentinel, or a handful of extreme pixels (BICEP POC), makes the map
  look like two colours. Report the min/max a viewer would show next to the 1st
  and 99th percentiles.
- **Dimension order and coordinate direction.** Horizontal dimensions must be
  last, latitude before longitude. Descending latitude was harmless in gridlook
  but is worth recording.
- **Flag variables with a `fill_value` that is a flag.** A viewer that honours
  the Zarr `fill_value` blanks a real category. Check `_FillValue` first: when
  it names another value (CAREHeat category: `fill_value` 0, `_FillValue` NaN)
  readers use it, and nothing is hidden. A blank category seen in a browser is
  not evidence on its own; confirm the masking from the metadata and the
  viewer's code.
- **The first map.** If it is entirely NaN, the viewer opens on nothing.

## Practical notes

- **Probe with the client's own reader, from Node, and check CORS separately.**
  `curl` on metadata files gives false failures. Node ignores CORS, so a store
  can pass in Node and fail in a browser.
- **Expect transient network failures**: 4 of about 700 variable reads failed
  with "fetch failed" and passed on retry. Retry before reporting.
- **Latency drifts during a long run.** It roughly doubled over half an hour
  here. Take medians of repeated runs, and compare times only between stores
  run close together; request counts and bytes compare everywhere.
- **Budget.** Full coverage (three maps of the main variable, one of every other
  variable) decoded about 78 GB for 76 stores and took 90 minutes. A JavaScript
  `Map` holds at most 2^24 keys, so counting distinct values in the largest maps
  needs a cap.
- **Keep the raw output in the repository**, so the audit can be re-run and
  compared after a fix.
