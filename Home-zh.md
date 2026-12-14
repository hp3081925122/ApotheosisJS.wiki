# ApotheosisJS 中文文档

**ApotheosisJS** 是面向 **神话全家桶（Apotheosis、Apothic Enchanting、Apothic Spawners、Apothic Attributes）** 的全功能 KubeJS 附属模组。

- **26.1.2 NeoForge（KubeJS 8 / Java 25）** — 全模块化软依赖设计，完整适配 NeoForge Transfer API、`EnchantmentInfo` 同步 DataMap（新增 `maxAnvilCombineLevel`）、Placebo 10 `dynreg` 与全部 7 套 KubeJS 8 配方 Schema。
- **1.21.1 NeoForge（KubeJS 7）** — 全模块化软依赖设计：仅强制依赖 `kubejs` 与 `placebo`，4 个 Apothic 子模组按需组合安装即可安全运行。
- **1.20.1 Forge（KubeJS 6）** — 完整支持单体版 `apotheosis` 与 `attributeslib`。

> 本文档中标注 **`【26.1.2+ 独有】`** 的功能为 26.1.2 NeoForge 及以上高版本专属；标注 **`【1.21.1+ 独有】`** 的功能适用于 1.21.1 与 26.1.2 NeoForge；标注 **`【1.20.1 独有】`** 的功能仅适用于 1.20.1 Forge。

[English Documentation](Home)

## 目录

- [[运行时工具类|Runtime-Helpers-zh]] — `ApothAffix`、`ApothGem`、`ApothEnchant`、`ApothSpawner`、`ApothAttributes`
- [[全部事件|Events-zh]] — 覆盖 Startup 与 Server 脚本的全部 `ApothEvents` 事件
- [[自定义脚本词条|Scripted-Affixes-zh]] — 无需手写 JSON，直接在脚本中定义 `apotheosisjs:scripted` 词条
- [[配方 Schema|Recipes-zh]] — 26.1.2 / 1.21.1 NeoForge 与 1.20.1 Forge 全套配方 Schema 用法
