# atoll-updates

Update channel manifests consumed by `php bin/atoll core:update:remote`.

## Channels

- `channels/stable.json`
- `channels/beta.json` (optional)

Manifests should include:
- version
- artifact_url
- artifact_sha256
- signature_payload
- signature
