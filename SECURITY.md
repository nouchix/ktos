# Security policy

## Report a vulnerability

Write to **security@nouchix.com**. Please do not open a public issue.

Tell us:

- the product and version (for KTOS, the output of `ktos-mcp version`)
- what you found, and what an attacker could do with it
- the steps to reproduce it

Do not send license keys, signing keys, or customer or controlled data. If your report has to contain something sensitive, say so in a first message and we will agree on a safe way to send it.

| Step | When |
|---|---|
| We confirm that we received your report | Within 24 hours |
| We give you a first assessment | Within 5 business days |
| We aim to release a fix for critical and high severity issues | Within 30 days of confirming them |

We will agree on a publication date with you, and credit you if you want.

## What you may test

- Test only copies that you installed yourself, or accounts and systems that you own.
- Do not access other people's data, disrupt our services, or use social engineering.
- Stop and tell us if you reach data that is not yours.

## Supported versions

Security fixes go into the newest release. Upgrade to it to receive them.

## Check a release

Compare each download with `SHA256SUMS.txt`. When a release also has `SHA256SUMS.txt.sig`, run `ktos-mcp verify-release <folder>`: it checks the ML-DSA-87 signature against the root key built into the program, without network access.

## Other questions

Support: support@nouchix.com. Sales and licenses: sales@nouchix.com.
