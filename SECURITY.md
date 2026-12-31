# Security Policy

## Reporting a Vulnerability

If you discover a security issue in any **Glint** repository, reference runtime integration, or release artifact checksum, please **do not** open a public issue.

Instead, report it privately via **GitHub Security Advisories** on the affected repository so the Glint team can investigate and respond promptly.

## Verifying Official Release Artifacts

All official Glint model packs published on GitHub Releases include a companion `.sha256` checksum file and an internal `manifest.json` listing per-model SHA-256 digests. Always verify checksums before extracting or compiling models on-device.
