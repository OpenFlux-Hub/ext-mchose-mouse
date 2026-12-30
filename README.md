# OpenFlux MCHOSE Mouse Extension

OpenFlux SDK v1 flagship 8-component device extension for MCHOSE A5 V3 Ultra+ wireless mouse and MagDock companion.

## Extension Metadata (OpenFlux SDK v1)

- **Repository**: `OpenFlux-Hub/ext-mchose-mouse`
- **Extension ID**: `mchose-mouse`
- **Type**: `device`
- **Version**: `1.0.0`
- **SDK API Version**: `1`
- **Entry**: `./src/index.js`
- **Permissions**: `webhid`, `storage`, `notify`
- **Provides**: `cap:profile.slot@1`, `cap:battery.status@1`

## Self-Contained Architecture

This repository is a standalone Git repository with zero parent-directory (`../../`) imports.
Shared host dependencies (`react`, `lucide-react`, and `@openflux/ui-kit`) are externalized by
`build-afext.mjs` and resolved at runtime via `globalThis.__ASTRAFLUX_HOST_SHARED__`.

## Build & Verify (Local)

From an OpenFlux-HUB workspace:

```bash
node source/tools/build-afext.mjs ../ext-repos/ext-mchose-mouse
```

This compiles `src/index.js` into a single-file ESM `entry.mjs`, runs all 6 `verify-ext.mjs`
compliance gates, and packs a signed or unsigned `.afext` archive.
