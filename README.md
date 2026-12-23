# Nexus_Releases — release distribution + metadata

Owner directive 2026-12-22 §5 metadata model.

## Branches
- `main` — production release metadata: `releases/<tag>.json` records +
  `latest.json` per-platform approved manifest (updated only on recorded
  owner approval — never on publish).
- `development` — dev channel metadata: `releases/<tag>.json` records +
  `latest.json` dev Latest manifest (independent; updated on each dev
  publish). Dev tags never become the repo-wide GitHub Latest.

## Tag conventions
- Production: `<Platform>_v.<M.m.p>` (e.g. `Windows_v.2.0.1`)
- Development: `<Platform>_dev.<M.m.p>-build<N>`
- Non-app: `coordinator-v<ver>`

## Record schema `nexus-release-record/v1`
`releases/<tag>.json` carries the full §5 field set: release id+tag+url,
platform, architectures, version+build, source repo+SHA+ref, artifacts
(name/size/sha256/download_url), signing, notarization, provenance,
notes, testing status+evidence, approval status, publication status.

Records are append-only — `release_record.py push --update` may amend
status fields but release id, tag and source sha are immutable. A changed
binary is a NEW versioned candidate; published versioned artifacts are
never overwritten.

Writer: `application/verification/board/release_publish.py --apply`
(+ `release_record.py` for backfill/audit) in NexusNotesApp/Nexus_Notes.
Audit: `release_record.py verify` re-checks every record against the
live release assets — digest drift = overwritten artifact = violation.
