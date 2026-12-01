# Things to do outside app development
- [ ] Decide: Apple Developer Program ($99/yr) for Developer ID signing + notarization
- [x] Decide: make the repo public, or publish releases from a separate public repo —
  public, on launch day 2026-10-20
- [x] First GitHub release with the macOS + Windows + Linux apps — **v3.0.0 (beta)**,
  published 2026-10-19 (process in PROGRESS.md → "Release process")
- [ ] Launch day: README screenshots, make the repo public, set the About description +
  website, then check `releases/latest/download/latest.json` loads logged-out and verifies
- [ ] Test a real packaged update (3.0.0 → the next release) on each OS
- [ ] Build website
- [ ] Publish to brew (cask values: PROGRESS.md → 3.0.0 entry)
- [ ] Publish to winget (installer values: PROGRESS.md → 3.0.0 entry)
- [x] Test on Windows
- [ ] Test on Linux on a real desktop (headless Lima tests done in V3 P7; checklist in
  V3Plan.md → P7 "Deferred: real Linux desktop checklist")
- [ ] Test on NAS
- [ ] Upgrade nicegui 3.17.1 → 4.x (Duet scan 2026-12-01): its own PR — read the 4.0 migration notes, then a full UI pass (grid, photo page, settings, wizard, composer)
