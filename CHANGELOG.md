# Changelog

All notable changes to this repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions correspond to git tags on this repository — consumers (e.g.
`pythermalcomfort`) should pin their fixture URLs to a tag rather than
tracking `main`, so that a change here can't silently break another
repository's CI. See [README.md](README.md) for the JSON schema these
files follow.

## [Unreleased]

### Added
- `ts_stolwijk`: the 15 exposures that Joshi et al. (2025) used to validate their
  Python version of the Stolwijk 25-node model (pythermalcomfort#389). Each case
  holds the conditions of every phase, the trunk core and mean skin temperature
  that their code returns every minute, the temperatures measured on people, and
  the root mean square error they publish for the case. A case is a time series,
  so its inputs and outputs are lists, and it carries the extra keys `name`,
  `case`, `scored_by_joshi_2025`, `measurements` and `rmse_reference`. Built from
  https://github.com/Joshi-Ankit/stolwijk2024-model at commit `ea86dd0`.

## [1.1.1] - 2026-12-16

### Changed
- `ts_ankle_draft`: both cases now use `vr` = 0.1 m/s (0.328 fps) instead of
  0.2 m/s (0.656 fps), and `ppd_ad` is 14.8 and 19.1 instead of 18.5 and 23.5.
  ASHRAE 55-2023 applies the ankle draft limit only up to 0.1 m/s, because above
  that it uses the elevated air speed method (Section 5.3.5.3, exception, and
  Normative Appendix D1). 0.2 m/s was the 2020 threshold (pythermalcomfort#588).
  Implementations that still allow 0.2 m/s pass the new cases, and
  implementations limited to 0.1 m/s fail the old ones.

## [1.1.0] - 2026-10-31

### Changed
- `ts_adaptive_ashrae`, `ts_adaptive_en`: the acceptability outputs are now `null`
  (NaN) where `tmp_cmf` is `null`, i.e. where the running mean temperature is
  outside the model's applicability limits. They used to be `false`, which read as
  "not acceptable" rather than "not applicable" (pythermalcomfort#484). Four cases
  change. Implementations that still return `false` outside the limits fail them.

## [1.0.1] - 2026-10-23

### Fixed
- `ts_two_nodes_gagge`, `ts_use_fans_heatwaves`: recomputed the rows where skin
  wettedness reaches its maximum `w_max`. The reference implementation set the
  regulatory sweating fraction to `w_max / 0.94` at the cap instead of
  `(w_max - 0.06) / 0.94`, which overestimated evaporative heat loss and made
  SET discontinuous (pythermalcomfort#489). In `ts_two_nodes_gagge`, four rows
  (40-45 °C) change in `t_core`, `t_skin`, `e_skin`, `m_rsw`, `pmv_set`
  and `disc`, and one of them also in `e_rsw`. `disc` is now 4.7 in all four. In
  `ts_use_fans_heatwaves`, `e_skin` at 41 °C changes from 65.2 to 61.3.
  Implementations that still use `w_max / 0.94` (including the ASHRAE 55
  reference code) fail these rows until they adopt the corrected formula.

## [1.0.0] - 2026-08-18

This is the first tagged release. The repository existed and was actively
used for ~300 untagged commits before this point; those changes are not
individually itemized here — see `git log` for full pre-1.0.0 history.
Entries below cover fixes made around the time of this initial tag.

### Fixed
- `ts_phs`: corrected the `tr`/`tdb` boundary-test row, which set
  `tr=61, tdb=20` to test the PHS 7933-2004 validity limit. The actual
  limit is on `tr - tdb` (must be < 60), not raw `tr`, so the original
  values (difference of 41) didn't exceed the limit and the row's
  expected `null` outputs were wrong. Changed to `tr=85, tdb=20`
  (difference of 65) so the row genuinely exercises the boundary.
- `ts_phs`: renamed `sweat_rate_gram` to `sweat_loss_g` and
  `water_loss_watt`/`water_loss` to `sweat_rate_watt` for consistency
  with `pythermalcomfort`'s output naming.
- `ts_vertical_tmp_grad_ppd`: updated tolerance.
- `ts_two_nodes_gagge`: renamed from `ts_two_nodes`; updated `w`,
  `e_skin`, and `m_rsw` tolerances; limited `disc` value to 6.
- `ts_adaptive_ashrae`: excluded from the R IP-units test.
- `ts_heat_index`: removed IP-unit test cases and stray formatting
  issues.
- `ts_ankle_draft`: output lowercased.

### Added
- `ts_wind_chill_temperature`: new shared validation table
  (PR #10).
