# RSI Platform V1

This directory contains the RSI Platform architecture design and the V1 Starter Kit.

## Files

- `RSI-Platform-Design.md`: complete architecture design, workflow, data model, APIs, governance gates, deployment plan and MVP roadmap.
- `rsi-platform-v1-starter-kit.tar.xz.base64`: Base64-encoded TAR.XZ archive of the runnable starter project.

## Restore the Starter Kit

Decode the archive, then extract it:

```bash
base64 -d rsi-platform-v1-starter-kit.tar.xz.base64 > rsi-platform-v1-starter-kit.tar.xz
tar -xJf rsi-platform-v1-starter-kit.tar.xz
```

The starter kit is an MVP scaffold, not a production-ready RSI system. Its execution and evaluation adapters are mocks; review the design document's limitations and security requirements before deployment.
