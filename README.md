# KTOS

KTOS is an MCP server that runs on your own machines. It gives AI agents tools that keep signed evidence of what they did, look up DISA STIG rules, map them to NIST and CMMC, and scan for secrets and vulnerabilities.

This repository holds the releases. The source code is not public.

**[Download the latest release](https://github.com/nouchix/ktos/releases/latest)** · [Plans and prices](https://souhimbou.ai/pricing) · [sales@nouchix.com](mailto:sales@nouchix.com)

## Install

Linux, macOS and FreeBSD:

```
curl -fsSL https://github.com/nouchix/ktos/releases/latest/download/install.sh | bash
```

Windows (PowerShell):

```
irm https://github.com/nouchix/ktos/releases/latest/download/install.ps1 | iex
```

The script installs `ktos-mcp` only if its SHA-256 matches the release's `SHA256SUMS.txt`. If you prefer not to run a script, download the archive for your system, `ktos-<version>-<system>`. It also holds the manual, the examples and the list of tools. The release has .deb, .rpm, snap, Homebrew, Helm, Python and npm packages too. The Helm chart needs our container image, which is not public yet: write to support@nouchix.com for access.

macOS and Windows may warn that the program is not signed by a known developer. The programs do not carry an Apple or Microsoft signature today.

## See it work

```
ktos-mcp version
ktos-mcp --demo
```

The demo registers an agent, records two signed actions, replays them and detects a deliberate mismatch. It needs no network connection and no license key.

Then connect your MCP client (Claude Desktop, Claude Code, Cursor and others). `README.md` in the archive shows how.

## What you get

- **Signed evidence.** Each recorded action is signed with ML-DSA-87 and linked to the record before it. You can replay and check the whole record offline.
- **STIG library.** You can look up rules from DISA's October 2026 release: 388 STIGs and SRGs, 19,757 rules. Most of them are not automated checks.
- **It stays with you.** The software does not send us your files, scan results, evidence or prompts. License keys are checked offline.

Not every tool is finished. `TOOLS.md` in each release marks every tool as real, partial or in progress. Read it before you buy.

## Plans

| Plan | Price | For |
|---|---|---|
| Community | $0 | Signing, verifying and recording agent actions, STIG rule lookup, finding AI services. No license key |
| Pro | $19 per month | One practitioner: secret and vulnerability scans, file integrity monitoring, evidence export and replay |
| Platform | $499 per month | A team with many agents: agent passports, approvals, machine identity inventory, compliance scans, incident records |
| Enterprise | $2,999 per month | Regulated programs: attestation and eMASS exports, risk reports. Many of these tools are still in progress |
| Sovereign | Ask us | Isolated networks |

To buy a plan or ask for a quote, write to [sales@nouchix.com](mailto:sales@nouchix.com). We send you a signed license key. The same program runs every plan, and each plan includes the ones above it in the table.

## Before you use it

- **U.S. customers only.** KTOS contains encryption and is subject to U.S. export rules. Ask us in writing before you use it outside the United States.
- **License.** KTOS is commercial software, not open source. By installing it you accept the [KTOS Software License Agreement](LICENSE).
- **No controlled information.** Never send us classified information, CUI or export-controlled data, not even in a support request.
- **What it is not.** Results are not a certification, an authorization or an assessor's decision. KTOS does not have a FIPS 140-3 validation certificate.

## Help

- Support: [support@nouchix.com](mailto:support@nouchix.com)
- Vulnerabilities: [security@nouchix.com](mailto:security@nouchix.com), see [SECURITY.md](SECURITY.md)

Copyright 2024-2026 SOUHIMBOU DOH KONE LLC, exclusively licensed to SecRed Knowledge Inc., doing business as NouchiX. Patent pending: U.S. Patent Application No. 19/934,209.
