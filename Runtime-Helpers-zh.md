# 运行时工具类

以下 5 个全局工具类可在 KubeJS 脚本中直接调用：

## `ApothAffix`（词条、稀有度、分类与 Boss）
- `getRarity(stack)` / `setRarity(stack, rarityId)` / `getAllRarities()`
- `getRarityMaterial(rarityId)` / `getMaterialRarity(stack)`
- `hasAffixes(stack)` / `getAffixes(stack)` / `getAffixLevel(stack, affixId)`
- `applyAffix(stack, affixId, level)` / `removeAffix(stack, affixId)` / `clearAffixes(stack, clearRarity?)`
- `getAllAffixes()` / `getAffixesByType(type)`
- `getName(stack)` / `setName(stack, component)` / `copyToProjectile(weaponStack, projectile)`
- `getCategory(stack)` / `getCategoryName(stack)` / `getAllCategories()`
- `createLootItem(stack, rarityId, random?)` / `createLootItemWithCategory(stack, categoryId, rarityId, random?)` / `createRandomLootItem(player, rarityId?)`
- `spawnBoss(serverLevel, pos, bossId?, luck?)` / `getAllBosses()` / `getAllMinibosses()`

## `ApothGem`（宝石与孔位）
- `createGem(gemId, rarityId)` / `createRandomGem(serverLevel, luck?)`
- `getGemId(gemStack)` / `getGemRarity(gemStack)` / `isValidGem(gemStack)` / `getAllGems()`
- `getSockets(stack)` / `setSockets(stack, count)` / `addSockets(stack, delta)` / `hasEmptySockets(stack)` / `getFirstEmptySocket(stack)`
- `getSocketedGems(stack)` / `canSocket(stack, gemStack)` / `socketGem(stack, gemStack)` / `removeGem(stack, slotIndex)` / `clearGems(stack)`

## `ApothEnchant`（附魔台、附魔库与药水护符）
- `gatherTableStats(level, pos, itemEnch?)` / `getBlockStats(level, pos)` / `getEnchantmentInfo(enchId)` / `rerollPlayerSeed(player)`
- `getLibraryPoints(level, pos, enchId)` / `getLibraryMaxLevel(level, pos, enchId)` / `getLibraryAllPoints(level, pos)` / `setLibraryPoints(level, pos, enchId, points, maxLevel)` / `depositBook(level, pos, bookStack)`
- `createPotionCharm(potionId, enabled?)` / `createCustomPotionCharm(effectId, durationTicks, amplifier, enabled?)` / `isCharmEnabled(stack)` / `setCharmEnabled(stack, enabled)` / `blacklistCharmEffect(effectId)` / `extendCharmEffect(effectId)`

## `ApothSpawner`（刷怪笼 13 项内置属性 + 自定义属性）
- `isApothSpawner(level, pos)` / `getAllStatIds()`
- `getStats(level, pos)` / `getStat(level, pos, statId)` / `setStat(level, pos, statId, value)` / `setStats(level, pos, map)`
- `getItemStats(stack)` / `setItemStats(stack, map)` / `createSpawnerItem(entityId, statsMap?)`

## `ApothAttributes`（属性与减伤公式）
- `getDamageAfterArmor(target, source, amount, armor, toughness)` / `getArmorDamageReduction(damage, armor, toughness)`
- `getDamageAfterProtection(target, source, amount, protPoints)` / `getProtDamageReduction(protPoints)`
- `getAllAttributeIds()` / `getValue(entity, attrId)` / `getBaseValue(entity, attrId)` / `setBaseValue(entity, attrId, value)`
