---
description: "Core repository invariants, naming taxonomy, build/test commands, and isolation guarantees for Helms-AI/ferro-sys"
mode: always
priority: 10
---

# Repo Scope: `Helms-AI/ferro-sys`

- **Owns:** Pure-Ferro system domain packages under `pkg/`: `sys.sandbox` (`@ferro/sys-sandbox@1`, build isolation parity with `Helms-AI/casket` / `anomalyco/casket`) and `sys.oci` (`@ferro/sys-oci@1`, daemonless OCI image builder parity with `Helms-AI/bpack` / `anomalyco/bpack`).
- **Pure-Ferro `pkg/` & 0 `.blood` files:** Keep every file inside `pkg/` strictly `.ferro` (zero `.blood`, `.md`, `.json`, `.py`, `.sh`, `.js`, `.ts`). Place docs at root/`docs/`.
- **Blood parity & taxonomy:** Match Blood's `Workspace { members: ["pkg/**"] }` and `Package { name, src, version, caps, deps }` manifests; use dotted namespaces `sys.sandbox` and `sys.oci`.
- **Security & isolation invariants:** Enforce fail-closed sandboxing, path traversal protection, digest-pinned OCI layers, and minimal explicit capabilities (`.Clock`, `.Env`, `.Fs`, `.Stdio`).
- **Stop boundary:** Modify only `Helms-AI/ferro-sys` — never edit `ferro`, `blood`, `casket`, or `bpack`.
- **Verification commands:** `node .rules/sync.mjs --check`, `ferro check --json .`, and `ferro test .`.
