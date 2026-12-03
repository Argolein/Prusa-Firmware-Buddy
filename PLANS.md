# v9.1.0 Argo migration plan

## Objective

Create an untouched stock `v9.1.0` branch from Prusa's official tag and a
`v9.1.0-Argo-stable` branch containing the Argo changes from
`v8.0.1-Argo-stable`, rebased onto that stock release. Drop Argo features that
Prusa now ships itself.

## Open questions

- None.

## Approved plan

- Verify Prusa's official `v9.1.0` tag (`d63d016c5`); it is not a descendant of
  `v8.0.1` (merge base `3b2ef06e8`, 361 upstream commits). 9.1.0 is an
  INDX-only release.
- Create `v9.1.0` directly at the tag without modifying the stock tree.
- Replay the Argo commits with `git rebase --onto`, dropping the 8.0.1 repair
  commit and re-deriving its fixes against 9.1.0.
- INDX empty-head autoload: dropped (agent's call, 2026-12-03, left to it by
  Owner), because Prusa 9.1.0 ships the same feature (PD-27370).
- Build `coreone_indx` in Docker with `-Werror` (new image
  `prusa-buddy-build:gcc13-v9`, `linux/amd64`).

## Acceptance checks

- [x] `v9.1.0` is identical to `refs/tags/v9.1.0` (`d63d016c5`).
- [x] Argo commits replayed; `git range-diff` against `v8.0.1-Argo-stable`
      shows only the adaptations listed in `ARGO-DEVELOPMENT.md`.
- [x] `coreone_indx` builds green with `-Werror`; phase stepping and nhttp
      unit tests pass.
- [ ] Flashed and exercised on the printer.

## Implementation status

- [ ] Not started
- [ ] In progress
- [x] Done (pending on-printer validation)

## Decisions

- **INDX empty-head autoload dropped for Prusa's.** Prusa's version covers ours
  and adds the empty-slot skip, the pull-out stop and the tool-change failure
  warning. It asks for the filament type after the filament reaches the gears,
  not before the head moves.
- **Unfinished-selftest warning switch ported after the rebase** (Owner picked it,
  2026-12-03). `36cff3db6` sat only on `worktree-selftest-warning-dont-ask` and
  was never built; on 9.1.0 its item lives in Printer Functions.
- **Cleanup** (Owner picked it, 2026-12-03): the v8.0.1 worktree, the
  `gcc13-v8` image and its gate cache are gone; the `v8.0.1-Argo-stable` branch
  and the 8.0.1 firmware file stay as the way back.

## Handoff

- Date: 2026-12-03
- `v9.1.0` (stock, at `d63d016c5`) and `v9.1.0-Argo-stable` created and pushed.
  99 Argo commits replayed, the INDX empty-head autoload dropped for Prusa's,
  fresh repair commit `542e3e537`. Details: the 8.0.1 → 9.1.0 note in
  [`ARGO-DEVELOPMENT.md`](ARGO-DEVELOPMENT.md).
- Firmware file: `firmware/COREONE_INDX_v9.1.0-Argo-aac8e9bb7.bbf` (main checkout,
  not in git; screen version `9.1.0+17487`; includes the selftest-warning switch).
  The earlier `...-542e3e537.bbf` is the same without the switch. Way back:
  `firmware/COREONE_INDX_v8.0.1-Argo-8b6146c17.bbf`.
- After flashing, run the **Input Shaper Calibration** and the **Phase Stepping
  Calibration** again: Prusa 9.1.0 fixed the INDX accelerometer axes, so the
  earlier results were measured along the wrong directions.
- To check on the printer: autoload into a docked tool (now Prusa's flow: the
  type prompt comes after the filament reaches the gears), the Advanced Settings
  entry in the reorganised Settings menu, vents left open after a PLA print,
  the wiper clean before the tool offset wizard, the NEVER button on the
  unfinished-selftest prompt and Printer Functions → Selftest Warning.
- Phase stepping speed-sweep retry: planned, not run, in the design note's
  section "Retry on 9.1.0".
- Still open from the 8.0.1 migration: Z-align on the first home, the Z endstop
  wizard and PrusaLink tool colors.
- Printer PrusaLink: `http://192.168.178.102` (Safari holds the login).
- Open blockers:
  - none

## Notes

- Build with the Docker workflow in
  [`Firmware-Build-Instructions-Docker.md`](Firmware-Build-Instructions-Docker.md).
