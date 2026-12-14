# ApotheosisJS Wiki

**ApotheosisJS** is a comprehensive KubeJS addon for the **Apothic** mod family (**Apotheosis**, **Apothic Enchanting**, **Apothic Spawners**, and **Apothic Attributes**).

- **26.1.2 NeoForge (KubeJS 8 / Java 25)** — Full modular soft-dependency support with NeoForge Transfer API, synced `EnchantmentInfo` DataMap (`maxAnvilCombineLevel`), Placebo 10 `dynreg`, and all 7 KubeJS 8 recipe schemas.
- **1.21.1 NeoForge (KubeJS 7)** — Full modular soft-dependency support: only `kubejs` and `placebo` are required; any subset of the 4 Apothic mods works safely.
- **1.20.1 Forge (KubeJS 6)** — Supports monolithic `apotheosis` + `attributeslib`.

> Features marked **`[26.1.2+ Only]`** are exclusive to 26.1.2 NeoForge+; features marked **`[1.21.1+ Only]`** apply to 1.21.1 NeoForge and 26.1.2 NeoForge; features marked **`[1.20.1 Only]`** apply only to 1.20.1 Forge.

[简体中文文档](Home-zh)

## Sections

- [[Runtime Helpers|Runtime-Helpers]] — `ApothAffix`, `ApothGem`, `ApothEnchant`, `ApothSpawner`, `ApothAttributes`
- [[Events|Events]] — All `ApothEvents` hooks across Startup & Server scripts
- [[Scripted Affixes|Scripted-Affixes]] — Create custom JS-driven affixes (`apotheosisjs:scripted`)
- [[Recipes|Recipes]] — All recipe schemas for 26.1.2 / 1.21.1 NeoForge & 1.20.1 Forge
