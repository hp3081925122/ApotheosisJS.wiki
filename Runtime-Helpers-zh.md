# 运行时工具类

在 KubeJS 脚本中可直接访问的 5 个全局工具类（1.21.1+ NeoForge 下按已安装的对应 Apothic 子模组动态绑定）：

## `ApothAffix` *(需要 `apotheosis`)*
- **稀有度与词条**：
  - `getRarity(stack)` / `setRarity(stack, rarityId)` / `getAllRarities()`
  - `getRarityMaterial(rarityId)` / `getMaterialRarity(stack)`
  - `hasAffixes(stack)` / `getAffixes(stack)` / `getAffixLevel(stack, affixId)`
  - `applyAffix(stack, affixId, level)` / `removeAffix(stack, affixId)` / `clearAffixes(stack, clearRarity?)`
  - `getAllAffixes()` / `getAffixesByType(type)`
  - `getName(stack)` / `setName(stack, component)` / `copyToProjectile(weaponStack, projectile)`
- **分类、词条装与 Boss**：
  - `getCategory(stack)` / `getCategoryName(stack)` / `getAllCategories()`
  - `createLootItem(stack, rarityId, random?)` / `createLootItemWithCategory(stack, categoryId, rarityId, random?)` / `createRandomLootItem(player, rarityId?)`
  - `spawnBoss(serverLevel, pos, bossId?, luck?, worldTier?)` *(第 5 参数 `worldTier` 为 **`【1.21.1+ 独有】`**)* / `getAllBosses()` / `getAllMinibosses()`
- **世界等级（World Tier）`【1.21.1+ 独有】`**：
  - `getWorldTier(player)` — 返回 `"haven"` / `"frontier"` / `"ascent"` / `"summit"` / `"pinnacle"`
  - `setWorldTier(player, tierName)` — 切换玩家世界等级并同步客户端
  - `isWorldTierUnlocked(player, tierName)` / `unlockWorldTier(player, tierName)` / `getAllWorldTiers()`
- **恶意印记与至高印记（Malice / Supremacy）`【1.21.1+ 独有】`**：
  - `canApplyMalice(stack)` / `isExtremelyMalicious(stack)` / `applyMalice(player, stack)` / `applySupremacy(stack)`
- **药水护符** *(1.21.1 起归属 `apotheosis`，同时在 `ApothEnchant` 上保留兼容委托)*：
  - `createPotionCharm(potionId, enabled?)` / `createCustomPotionCharm(effectId, durationTicks, amplifier, enabled?)` / `isCharmEnabled(stack)` / `setCharmEnabled(stack, enabled)`

## `ApothGem` *(需要 `apotheosis`)*
- `createGem(gemId, purityOrRarity)` — 1.21.1+ 传入纯度（`cracked` / `chipped` / `flawed` / `normal` / `flawless` / `perfect`；兼容自动映射 1.20.1 稀有度名）
- `createRandomGem(player)` **`【1.21.1+ 独有】`** / `createRandomGem(serverLevel, luck?, worldTier?)`
- `getGemId(gemStack)` / `getGemPurity(gemStack)` **`【1.21.1+ 独有】`** / `getAllPurities()` **`【1.21.1+ 独有】`** / `getGemRarity(gemStack)` *(1.21.1+ 下兼容返回纯度名)* / `isValidGem(gemStack)` / `getAllGems()`
- `getSockets(stack)` / `setSockets(stack, count)` / `addSockets(stack, delta)` / `hasEmptySockets(stack)` / `getFirstEmptySocket(stack)`
- `getSocketedGems(stack)` / `canSocket(stack, gemStack)` / `socketGem(stack, gemStack)` / `removeGem(stack, slotIndex)` / `clearGems(stack)`

## `ApothEnchant` *(1.21.1+ 需要 `apothic_enchanting`)*
- `gatherTableStats(level, pos)` — 1.21.1+ 返回 `{ eterna, quanta, arcana, clues, treasure, stable, blacklist }`（1.20.1 含 `rectification`）
- `getBlockStats(level, pos)` / `getEnchantmentInfo(level?, enchId)` *(26.1.2+ 额外返回 `maxAnvilCombineLevel` **`【26.1.2+ 独有】`**)* / `rerollPlayerSeed(player)`
- `getLibraryPoints(level, pos, enchId)` / `getLibraryMaxLevel(level, pos, enchId)` / `getLibraryAllPoints(level, pos)` / `setLibraryPoints(level, pos, enchId, points, maxLevel)` / `depositBook(level, pos, bookStack)`
- `blacklistCharmEffect(effectId)` / `extendCharmEffect(effectId)` **`【1.20.1 独有】`** *(1.21.1 请直接使用数据标签 `apotheosis:potion_charm_blacklist` 与 `apotheosis:extended_charm_duration`)*

## `ApothSpawner` *(1.21.1+ 需要 `apothic_spawners`)*
- `isApothSpawner(level, pos)` / `getAllStatIds()`
- `getStats(level, pos)` / `getStat(level, pos, statId)` / `setStat(level, pos, statId, value)` / `setStats(level, pos, map)`
  - 1.21.1+ 完整支持全部 **16 项内置属性**（新增 `initial_health`、`burning`、`echoing` **`【1.21.1+ 独有】`**；`baby` 自动别名映射至 `youthful`）及全部自定义注册属性
- `getItemStats(stack, level?)` / `setItemStats(stack, map, level?)` / `createSpawnerItem(entityId, statsMap?, level?)`
- **不稳定刷怪笼 `【1.21.1+ 独有】`**：`isUnstable(level, pos)` / `beginInstability(level, pos)`

## `ApothAttributes` *(1.21.1+ 需要 `apothic_attributes`)*
- `getDamageAfterArmor(target, source, amount, armor, toughness)` / `getArmorDamageReduction(damage, armor, toughness)`
- `getDamageAfterProtection(target, source, amount, protPoints)` / `getProtDamageReduction(protPoints)`
- `getBypassResistance(damage, armor, toughness)` **`【1.21.1+ 独有】`** / `getAValue(damage)` **`【1.21.1+ 独有】`**
- `getAllAttributeIds()` / `getValue(entity, attrId)` / `getBaseValue(entity, attrId)` / `setBaseValue(entity, attrId, value)`
- **技能冷却系统（自动联动 CDR 冷却缩减）`【1.21.1+ 独有】`**：
  - `isOnCooldown(entity, cooldownId, baseTicks)`
  - `startCooldown(entity, cooldownId)`
  - `getRemainingCooldown(entity, cooldownId, baseTicks)`
  - `applyCDR(entity, baseTicks)`
  - `clearCooldown(entity, cooldownId)`
