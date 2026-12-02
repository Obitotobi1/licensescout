# LicenseScout

A GenLayer Intelligent Contract (GenVM v0.4) that names the software license on a public web page.

Register the URL of a license text (for example a repo's `LICENSE` file). Anyone can then ask validators to read the page and classify it as MIT, Apache-2.0, GPL-3.0 and so on. Validators must agree on the license id.

## Why it is safe to build on
- **The model cannot invent a license.** The quote it gives must appear on the page, and the page must contain that license's signature wording. If either check fails, the answer is `UNKNOWN`.
- **What a license allows is not decided by the model.** Commercial use, copyleft and patent grant come from a fixed table inside the contract.
- **Untrusted page text is fenced** inside the prompt so it cannot add instructions.
- **Only public https URLs** are accepted (no localhost, private IPs, credentials or IPv6).
- Limits: 10 entries per wallet, last 10 results kept, only the first 8,000 characters of a page are read.

## Methods
Write: `register(label, url)`, `classify(entry_id)`

Read: `get_entry`, `get_license`, `allows_commercial_use`, `is_copyleft`, `get_entries_by_owner`, `get_recent`

Other contracts can call `allows_commercial_use` or `is_copyleft` as a gate, for example a registry that only lists dependencies with permissive licenses.

## Supported licenses
MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, MPL-2.0, LGPL-3.0, GPL-2.0, GPL-3.0, AGPL-3.0, Unlicense, CC0-1.0, PROPRIETARY, UNKNOWN.

## Tests
`python -m pytest tests -q` runs 13 local tests with a stand-in for the `genlayer` module. They check the contract's own rules, not the validators.

## Deploy
Open GenLayer Studio, paste `licensescout.py`, deploy with no arguments, then call `register` and `classify`.
