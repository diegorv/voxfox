# Security Policy

## Supported versions

Only the latest version on the `main` branch gets security fixes.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
[Report a vulnerability](https://github.com/diegorv/voxfox/security/advisories/new).

Do not open a public issue for security problems.

Include what you can of:

- the affected version (from `chrome://extensions`) and browser
- steps to reproduce, or a proof of concept
- the impact you expect

I'll acknowledge the report as soon as I can and keep you updated in the advisory thread.

## Scope

VoxFox is a fork of [k7d/voxfox](https://github.com/k7d/voxfox). If the problem also exists upstream, please report it there too.

Dependencies used only for building and testing (for example `puppeteer-core`, or the Node builds of `onnxruntime-node` and `sharp`) are not shipped in the extension. Vulnerabilities in them are fixed as part of routine dependency updates, not as security issues in VoxFox.
