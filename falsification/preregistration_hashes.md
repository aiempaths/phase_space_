# Pre-registration hash commitments

Each falsification battery in this folder ran under a pre-registration document — fixed parameters and decision rules, locked before the battery's code was written. The documents contain the system's methodology and stay in the private development repo; their SHA-256 hashes are committed here so any later disclosure can be verified against exactly what existed at run time.

Honesty note: the commitments below were added to this public repo after their batteries ran. From here forward, the hash of every new battery's pre-registration is committed here before its first run. The topology battery predates this practice; its pre-registration is embedded in its published report's parameters section.

| Battery | SHA-256 of the private pre-registration |
|---|---|
| Feature-map null (locked 2026-07-15) | `e379f46c185f388fe05f2dc5499d8c53aa4e320202e6ec02751d469e09aa70f6` |
| Random-entry attribution (locked 2026-07-16) | `8f41c2ee91783ab6b5766972c73d1b15dbada4e2ef63f92b72d2541080f429d6` |

Verify a disclosed document with `Get-FileHash <file> -Algorithm SHA256` (PowerShell) or `sha256sum <file>`.
