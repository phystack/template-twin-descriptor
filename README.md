# template-twin-descriptor

Starter template for PhyStack twin descriptors — the typed, versioned
contracts peripherals derive their shape from. Scaffolded by the PhyStack
CLI (`phy descriptor init`) or usable directly.

## What a descriptor defines

`src/schema.ts` exports one interface with four facets:

- **actions** — commands other apps can invoke on the twin (request-response)
- **events** — notifications the twin broadcasts to subscribers
- **desiredProperties** — configuration, editable on the twin's Console page.
  Mark a property with `@secret` to make it a secret setting: the platform stores
  it encrypted, delivers it only to the device that owns the peripheral, and you
  manage its value with `phy peripheral secret`
- **reportedProperties** — current state, reported by the owning app

At build time the TypeScript schema compiles to JSON Schema
(`build/<version>/schema.json` + `meta-schema.json`), which the platform
uses for Console forms, typed messaging, and descriptor validation.

## Getting started

```bash
# Scaffold (via the PhyStack CLI)
phy descriptor init my-descriptor

# Or work directly from this template
bun install
bun run build
```

## Flow

```bash
# 1. Edit src/schema.ts — define actions, events, desired and reported properties
# 2. Build: compiles the schema to build/<version>/
bun run build

# 3. Publish to your tenant (creates the descriptor on first publish,
#    adds a version afterwards)
phy descriptor publish

# 4. Iterate: bump "version" in package.json, rebuild, publish again
```

## Rules worth knowing

- The descriptor id becomes `<tenant-slug>/<name>` — publish from the right tenant
  (`phy config use-context …`, `phy tenant set …`).
- **Versions are immutable** and must increase monotonically (semver). You can
  never republish an existing version — bump and publish again.
- **Visibility is fixed at create time** (`own`, `child-tenants` or `public`,
  from the `visibility` field below or `phy descriptor publish --visibility`).
  There is no update route — choose deliberately.
- `validation` sets the platform's descriptor-conformance policy for twins
  pinned to this descriptor (`advisory` logs mismatches without rejecting).

## package.json fields the registry reads

| Field | Meaning |
|-------|---------|
| `name` | Descriptor name (kebab-case); id becomes `<tenant-slug>/<name>` |
| `version` | The version `phy descriptor publish` publishes |
| `visibility` | Tenant visibility at create time (`own` default) |
| `validation` | Conformance policy (`advisory` default) |
