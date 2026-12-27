# meraki-msp-toolkit

The Meraki toolkit shares Python logic in `meraki_common.py`. Check both the CLI and web entry points when changing shared behavior.

## Working in this repository

- Read `README.md` and check `git status` first. Preserve unrelated edits.
- Keep credentials and real customer data out of commits. Use offline test data by default.
- Update the README when usage changes. Report which checks ran and any limitations.

## Verification

Run `python3 -m unittest discover -s tests`. Use `tests/mock_meraki.py` to cover empty organizations and partial failures without contacting live organizations.
