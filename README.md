# FastAsyncWorldEdit — Folia Fork

Personal fork of [IntellectualSites/FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit) targeting **Folia 26.1 / 26.2** on top of upstream `feature/folia-v3`.

This branch (`test/all-fixes`) combines all Folia PRs for testing. Individual upstream PRs are maintained on their own clean topic branches.

## PR Progress

| PR | Scope | Status |
| --- | --- | --- |
| [#3680](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3680) | Folia scheduler and timer thread safety | Merged |
| [#3686](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/3686) | Entity thread safety on Folia | Merged |
| `fix/folia-adapter-block-ops` | Adapter region-thread block operations (26.1 / 26.2) | Ready |
| `fix/folia-regen` | `//regen` on Folia | WIP |

## Building

```bash
./gradlew :worldedit-bukkit:shadowJar
```

The built plugin jar is output to:

```
worldedit-bukkit/build/libs/FastAsyncWorldEdit-Paper-3.0.0-SNAPSHOT.jar
```

## Upstream

All credit for FastAsyncWorldEdit goes to [IntellectualSites](https://github.com/IntellectualSites/FastAsyncWorldEdit). This fork exists to test and upstream Folia compatibility into `feature/folia-v3` ([#2682](https://github.com/IntellectualSites/FastAsyncWorldEdit/pull/2682)).
