# Autopulse

Compare the exact Git tags before attributing a database migration to the new image. The v2.1.0 release body links the prior v1.7.0…v2.0.0 comparison. All nine PostgreSQL `up.sql` files have identical blob IDs in v2.0.0 and v2.1.0. The live database already had the unique pending/retry index on `scan_events.file_path` before #1000.

The Secret-mounted `/app/config.yaml` explicitly selects PostgreSQL. The Plex target sets `refresh` and `analyze`, but not `empty_trash`. Check the latter's default at the target tag: enabling it can remove unavailable items throughout a scanned library. The Deployment uses Recreate. Check the new pod image and the internal `/ui/config` authentication redirect after rollout, without submitting a scan.
