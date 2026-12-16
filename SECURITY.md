# Security and support

For general help, [open an issue](https://github.com/toddcavanaugh/maximize/issues/new) with your Maximize and macOS versions and how to reproduce the problem. Issues are public. Remove any identifying details, window titles, and private documents.

For a suspected vulnerability, [report it privately](https://github.com/toddcavanaugh/maximize/security/advisories/new). Do not post exploit details, credentials, or personal information in issues.

Only install an official Maximize disk image signed by Todd Cavanaugh and notarized by Apple. Leave Gatekeeper enabled. If macOS cannot verify the app, do not bypass the warning.

For an additional integrity check, save both the disk image and its matching checksum in the same folder. In Terminal, from that folder run:

```sh
shasum -a 256 -c Maximize-1.0.dmg.sha256
```

The expected result is `Maximize-1.0.dmg: OK`. [How Maximize handles your data](PRIVACY.txt).
