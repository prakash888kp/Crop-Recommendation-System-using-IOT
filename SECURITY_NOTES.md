Hardcoded credentials were redacted during security audit. Rotate ALL previously committed API keys/tokens/certs immediately and load secrets from environment or a private secret store. Do not recommit live secrets.

## Rasa API security

The pinned Rasa 2.8.27 release is affected by CVE-2024-49375. Do not run it with `--enable-api` or expose it to a network until it is upgraded to a patched release and its model is retrained. The documented fixed Rasa release is 3.6.21, but its protobuf constraint conflicts with the separately patched protobuf versions available for CVE-2026-0994. Do not force incompatible pins; keep the Rasa API disabled until a compatible dependency set is available.
