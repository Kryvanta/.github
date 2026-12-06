# Security Policy

## Supported Versions

Only the latest release tag and `main` branch of each Kryvanta repository receive fixes and updates:

| Repository | Supported |
| --- | --- |
| `iDesk` | Latest release |
| `Olyvexis` | Latest release |
| `Mirrovex` | Latest release |
| `Trilith` | Latest release |

## Reporting a Vulnerability

If you find a security issue, report it through GitHub **Private Vulnerability Reporting** (`Security > Advisories > Report a vulnerability`) in the affected repository. If private reporting is unavailable, open an issue without posting exploit payloads, tokens, or private user data so we can follow up safely.

Please include:
- Affected repository and version
- Device / OS environment
- Clear steps to reproduce and potential impact

## Scope Notes

- Kryvanta projects do not bundle secrets or API credentials.
- Features that stream displays over a local Wi-Fi network (such as HTTP fallback mode in `Olyvexis`) are intended for trusted local networks only.
- Experimental tools relying on system interfaces (`Shizuku`, sideloading, Developer Mode, virtualization) should only be run on devices you own or administer.
