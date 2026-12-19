# Security Policy

## Supported Versions

Security fixes are provided for the latest published release.

| Version | Supported |
| ------- | --------- |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x: |

## Reporting a Vulnerability

Please **do not** open a public issue for security problems.

Use GitHub's private vulnerability reporting:

**https://github.com/islamSalem78/CloudTraceAI/security/advisories/new**

Include as much detail as possible:

- Affected version and platform (AppImage or DEB).
- A description of the issue and its potential impact.
- Reproduction steps or a minimal proof of concept.
- Relevant logs, screenshots, or sample files (never include real case data or personal information).

## What to Expect

- Acknowledgment of the report within 5 business days.
- An assessment and status update as the issue is investigated.
- Coordinated disclosure once a fix is available, with credit unless you prefer to remain anonymous.

## Scope

In scope: the CloudTrace AI desktop application, its analysis engine, the renderer/main IPC boundary, evidence storage, and chain-of-custody handling.

Out of scope: vulnerabilities in third-party tools or dependencies that are already publicly known, and issues that require physical access to an unlocked workstation.

## Security Design

CloudTrace AI runs entirely on the analyst's machine. There is no telemetry, no auto-updater, and no background service. Outbound connections are limited to the optional VirusTotal lookup, which requires a saved API key and explicit per-analysis consent.
