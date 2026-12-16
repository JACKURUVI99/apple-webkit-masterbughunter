# Apple WebKit Master Bug Hunter

> **A Claude Code skill for hunting maximum-payout Apple security vulnerabilities**

## Overview

This skill provides comprehensive guidance for finding high-value vulnerabilities in:
- **Safari / WebKit / JavaScriptCore** - Browser-based attacks
- **iOS / macOS Kernel (XNU)** - Privilege escalation
- **Apple Services** - iCloud, PCC, server-side bugs

## Target Payouts

| Attack Chain | Maximum Reward |
|--------------|----------------|
| Zero-click Network → Kernel | **$2,000,000** |
| Safari → Kernel | **$1,000,000** |
| Wireless Proximity → AP | **$1,000,000** |
| iCloud Unauthorized Access | **$1,000,000** |
| App Sandbox → Kernel | **$500,000** |
| Safari → Sandbox Escape | **$300,000** |

**With Lockdown Mode bypass: 2x multiplier (up to $5,000,000+)**

## Contents

The skill includes:

1. **Attack Surface Mapping** - High-value components to target
2. **500+ CVE Database** - Categorized by bug class and component
3. **Full Exploit Chain Analysis** - DarkSword, Operation Triangulation, FORCEDENTRY
4. **Kernel Exploitation Techniques** - XNU, IOKit, Mach IPC, mitigations
5. **Fuzzing Methodology** - Fuzzilli, Domato, patch diffing
6. **Official Bounty Categories** - From security.apple.com
7. **Professional Report Writing** - Templates and best practices

## Installation

Copy to your Claude skills directory:

```bash
cp -r apple-webkit-masterbughunter ~/.claude/skills/
```

## Usage

The skill activates when:
- Hunting Safari/WebKit vulnerabilities
- Analyzing iOS/macOS kernel bugs
- Building exploit chains
- Fuzzing browser engines
- Writing bounty reports

## Sources

- [Apple Security Bounty](https://security.apple.com/bounty/)
- [Apple Security Releases](https://support.apple.com/en-us/100100)
- [Google Project Zero](https://projectzero.google/)
- [WebKit Security Advisories](https://webkit.org/security/)
- 500+ CVE analyses from NVD, ZDI, and security research

## Disclaimer

This skill is for **authorized security research only**. Always follow:
- Apple's Security Research guidelines
- Responsible disclosure practices
- Local laws and regulations

## Author

Created by security researchers for the bug bounty community.

## License

MIT License
