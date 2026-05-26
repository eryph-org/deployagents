# eryph deploy agents — container images

Published container images for the **eryph deploy agents**. This repository hosts the
packages only; the source is maintained privately by dbosoft.

| Image | Purpose |
|---|---|
| `ghcr.io/eryph-org/deployagents-agent` | In-region worker: fetches a genepool volume, converts it to a fixed VHD, and uploads it to the destination storage. |
| `ghcr.io/eryph-org/deployagents-controlplane` | Reference control plane: job queue, agent enrollment, and on-demand agent launch. |

```
docker pull ghcr.io/eryph-org/deployagents-agent
docker pull ghcr.io/eryph-org/deployagents-controlplane
```

These images are orchestrated by eryph — the control plane starts the agent on demand — and
are not intended to be run standalone.

## Tags

- `latest` — latest stable release
- `x.y.z` — a specific version
- `x.y` — latest patch of a minor version