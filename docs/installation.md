# Installation and runtime prerequisites

## Current synthetic recovery drill

The current backup/restore drill creates a synthetic SQLite database and attachment using Python standard-library facilities. It does not require or connect to a live Vaultwarden service, real vault data, or encryption keys.

From `examples/04-backup-restore/`:

```bash
python backup_restore.py
python -m unittest -v test_backup_restore.py
```

Use a disposable working directory. The script refuses to overwrite existing destinations; retain that safety behavior. The generated database is not the Vaultwarden application schema and does not establish application-consistent recovery.

## Optional live Vaultwarden service

This repository does not pin a Vaultwarden image or provide a validated service deployment. If adding a separate live integration, use the official [Vaultwarden project documentation](https://github.com/dani-garcia/vaultwarden), review current image provenance and deployment options, and isolate a synthetic account with throwaway credentials. Require TLS, strong unique admin controls, persistent-volume backup, and a tested restore before handling real vault data. Never upload vault databases, exports, tokens, or keys to a test environment.

**Status: synthetic SQLite/file recovery drill is runnable; live Vaultwarden integration and recovery remain unverified.**
