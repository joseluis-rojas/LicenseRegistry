# LicenseRegistry

Public distribution endpoint for signed, pseudonymous license authorization snapshots. No source code, private keys, customer names, email addresses, payment information, device identifiers, clinical data or full licenses are permitted here.

Each product publishes its own signed snapshot under `registry/v1/<ProductId>.json` on main. Clients must pin their own product and verification key, validate the signature, revision, issuance and expiry, and require explicit authorization of their license token. Absence is not authorization. A stale snapshot cannot extend offline access. Public random-derived tokens are pseudonymous, not a guarantee of anonymity; snapshots and their Git history are public.

No unsigned placeholder manifest is published. No GitHub Actions, GitHub Pages or signing credentials are configured here. The owner must renew signed snapshots before expiration using the separate private LicenseManager. Products with an explicitly signed offline policy do not query this repository.

Current state: empty distribution namespace, not active for any real license.
