# Runtime Helpers

Global bindings available in KubeJS scripts (on 1.21.1+ NeoForge, each helper is only bound when its corresponding Apothic mod is installed):

## `ApothAffix` *(requires `apotheosis`)*
- **Rarities & Affixes**:
  - `getRarity(stack)` / `setRarity(stack, rarityId)` / `getAllRarities()`
  - `getRarityMaterial(rarityId)` / `getMaterialRarity(stack)`
  - `hasAffixes(stack)` / `getAffixes(stack)` / `getAffixLevel(stack, affixId)`
  - `applyAffix(stack, affixId, level)` / `removeAffix(stack, affixId)` / `clearAffixes(stack, clearRarity?)`
  - `getAllAffixes()` / `getAffixesByType(type)`
  - `getName(stack)` / `setName(stack, component)` / `copyToProjectile(weaponStack, projectile)`
- **Categories, Loot & Bosses**:
  - `getCategory(stack)` / `getCategoryName(stack)` / `getAllCategories()`
  - `createLootItem(stack, rarityId, random?)` / `createLootItemWithCategory(stack, categoryId, rarityId, random?)` / `createRandomLootItem(player, rarityId?)`
  - `spawnBoss(serverLevel, pos, bossId?, luck?, worldTier?)` *(5th `worldTier` arg is **`[1.21.1+ Only]`**)* / `getAllBosses()` / `getAllMinibosses()`
- **World Tiers `[1.21.1+ Only]`**:
  - `getWorldTier(player)` — returns `"haven"`, `"frontier"`, `"ascent"`, `"summit"`, or `"pinnacle"`
  - `setWorldTier(player, tierName)` — sets the player's World Tier and syncs to client
  - `isWorldTierUnlocked(player, tierName)` / `unlockWorldTier(player, tierName)` / `getAllWorldTiers()`
- **Sigil of Malice & Supremacy `[1.21.1+ Only]`**:
  - `canApplyMalice(stack)` / `isExtremelyMalicious(stack)` / `applyMalice(player, stack)` / `applySupremacy(stack)`
- **Potion Charms `[1.21.1+]`** *(moved to `apotheosis` in 1.21.1; also delegated on `ApothEnchant` for backward compatibility)*:
  - `createPotionCharm(potionId, enabled?)` / `createCustomPotionCharm(effectId, durationTicks, amplifier, enabled?)` / `isCharmEnabled(stack)` / `setCharmEnabled(stack, enabled)`

## `ApothGem` *(requires `apotheosis`)*
- `createGem(gemId, purityOrRarity)` — on 1.21.1 takes a Purity (`cracked`, `chipped`, `flawed`, `normal`, `flawless`, `perfect`; legacy 1.20.1 rarity names auto-map to purity)
- `createRandomGem(player)` **`[1.21.1+ Only]`** / `createRandomGem(serverLevel, luck?, worldTier?)`
- `getGemId(gemStack)` / `getGemPurity(gemStack)` **`[1.21.1+ Only]`** / `getAllPurities()` **`[1.21.1+ Only]`** / `getGemRarity(gemStack)` *(on 1.21.1 returns purity for compatibility)* / `isValidGem(gemStack)` / `getAllGems()`
- `getSockets(stack)` / `setSockets(stack, count)` / `addSockets(stack, delta)` / `hasEmptySockets(stack)` / `getFirstEmptySocket(stack)`
- `getSocketedGems(stack)` / `canSocket(stack, gemStack)` / `socketGem(stack, gemStack)` / `removeGem(stack, slotIndex)` / `clearGems(stack)`

## `ApothEnchant` *(requires `apothic_enchanting` on 1.21.1+)*
- `gatherTableStats(level, pos)` — returns `{ eterna, quanta, arcana, clues, treasure, stable, blacklist }` on 1.21.1+ (`rectification` on 1.20.1)
- `getBlockStats(level, pos)` / `getEnchantmentInfo(level?, enchId)` *(includes `maxAnvilCombineLevel` **`[26.1.2+ Only]`**)* / `rerollPlayerSeed(player)`
- `getLibraryPoints(level, pos, enchId)` / `getLibraryMaxLevel(level, pos, enchId)` / `getLibraryAllPoints(level, pos)` / `setLibraryPoints(level, pos, enchId, points, maxLevel)` / `depositBook(level, pos, bookStack)`
- `blacklistCharmEffect(effectId)` / `extendCharmEffect(effectId)` **`[1.20.1 Only]`** *(in 1.21.1 use vanilla tags `apotheosis:potion_charm_blacklist` and `apotheosis:extended_charm_duration`)*

## `ApothSpawner` *(requires `apothic_spawners` on 1.21.1+)*
- `isApothSpawner(level, pos)` / `getAllStatIds()`
- `getStats(level, pos)` / `getStat(level, pos, statId)` / `setStat(level, pos, statId, value)` / `setStats(level, pos, map)`
  - Supports all **16 built-in stats** on 1.21.1+ (adds `initial_health`, `burning`, `echoing` **`[1.21.1+ Only]`**; `baby` automatically aliases `youthful`) plus custom registered stats
- `getItemStats(stack, level?)` / `setItemStats(stack, map, level?)` / `createSpawnerItem(entityId, statsMap?, level?)`
- **Unstable Spawner `[1.21.1+ Only]`**: `isUnstable(level, pos)` / `beginInstability(level, pos)`

## `ApothAttributes` *(requires `apothic_attributes` on 1.21.1+)*
- `getDamageAfterArmor(target, source, amount, armor, toughness)` / `getArmorDamageReduction(damage, armor, toughness)`
- `getDamageAfterProtection(target, source, amount, protPoints)` / `getProtDamageReduction(protPoints)`
- `getBypassResistance(damage, armor, toughness)` **`[1.21.1+ Only]`** / `getAValue(damage)` **`[1.21.1+ Only]`**
- `getAllAttributeIds()` / `getValue(entity, attrId)` / `getBaseValue(entity, attrId)` / `setBaseValue(entity, attrId, value)`
- **Ability Cooldowns (CDR-Aware) `[1.21.1+ Only]`**:
  - `isOnCooldown(entity, cooldownId, baseTicks)`
  - `startCooldown(entity, cooldownId)`
  - `getRemainingCooldown(entity, cooldownId, baseTicks)`
  - `applyCDR(entity, baseTicks)`
  - `clearCooldown(entity, cooldownId)`
