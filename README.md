# Helms-AI / ferro-sys

Ferro `sys` domain package monorepo providing clean-room pure-Ferro build isolation (`sys.sandbox`, parity with `Helms-AI/casket` / `anomalyco/casket`) and daemonless OCI image building (`sys.oci`, parity with `Helms-AI/bpack` / `anomalyco/bpack`).

## Packages

| Sub-package | Namespace | Contract ID | Upstream Parity |
| :--- | :--- | :--- | :--- |
| `pkg/sandbox/` | `sys.sandbox` | `@ferro/sys-sandbox@1` | `anomalyco/casket` (`dev`) |
| `pkg/oci/` | `sys.oci` | `@ferro/sys-oci@1` | `anomalyco/bpack` (`main`) |

## GitFlow

- `main` — production releases (`vX.Y.Z`)
- `develop` — active integration branch (tracks upstream parity waves against `casket` and `bpack`)

## Verification

```sh
node .rules/sync.mjs --check
ferro check --json .
ferro test .
```
