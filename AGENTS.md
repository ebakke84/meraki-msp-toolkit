# meraki-msp-toolkit

The Meraki toolkit shares Python logic in `meraki_common.py`. Check both the CLI and web entry points when changing shared behavior.

## Working in this repository

- Check `git status` first and read relevant sections of `README.md`. Preserve unrelated edits.
- Keep credentials and real customer data out of commits. Use offline test data by default.
- Update the README when usage changes. Report which checks ran and any limitations.

## Context and safety

- Inspect only task-relevant files and documentation; avoid full repository scans unless necessary.
- Make minimal, targeted changes. Run relevant tests and expand coverage when needed.
- Avoid unnecessary command output and keep responses concise.
- Never deploy or modify live systems or network devices without explicit approval.
- Keep lifecycle checks read-only. Require explicit approval and confirmation before scheduling upgrades or changing Dashboard settings.

## Verification

Run `python3 -m unittest discover -s tests`. Use `tests/mock_meraki.py` to cover empty organizations and partial failures without contacting live organizations.
