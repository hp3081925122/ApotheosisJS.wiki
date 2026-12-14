# Runtime Helpers

Global bindings available in KubeJS scripts:

## `ApothAffix`
- `getRarity(stack)` / `setRarity(stack, rarityId)` / `getAllRarities()`
- `getRarityMaterial(rarityId)` / `getMaterialRarity(stack)`
- `hasAffixes(stack)` / `getAffixes(stack)` / `getAffixLevel(stack, affixId)`
- `applyAffix(stack, affixId, level)` / `removeAffix(stack, affixId)` / `clearAffixes(stack, clearRarity?)`
- `getAllAffixes()` / `getAffixesByType(type)`
- `getName(stack)` / `setName(stack, component)` / `copyToProjectile(weaponStack, projectile)`
- `getCategory(stack)` / `getCategoryName(stack)` / `getAllCategories()`
- `createLootItem(stack, rarityId, random?)` / `createLootItemWithCategory(stack, categoryId, rarityId, random?)` / `createRandomLootItem(player, rarityId?)`
- `spawnBoss(serverLevel, pos, bossId?, luck?)` / `getAllBosses()` / `getAllMinibosses()`

## `ApothGem`
- `createGem(gemId, rarityId)` / `createRandomGem(serverLevel, luck?)`
- `getGemId(gemStack)` / `getGemRarity(gemStack)` / `isValidGem(gemStack)` / `getAllGems()`
- `getSockets(stack)` / `setSockets(stack, count)` / `addSockets(stack, delta)` / `hasEmptySockets(stack)` / `getFirstEmptySocket(stack)`
- `getSocketedGems(stack)` / `canSocket(stack, gemStack)` / `socketGem(stack, gemStack)` / `removeGem(stack, slotIndex)` / `clearGems(stack)`

## `ApothEnchant`
- `gatherTableStats(level, pos, itemEnch?)` / `getBlockStats(level, pos)` / `getEnchantmentInfo(enchId)` / `rerollPlayerSeed(player)`
- `getLibraryPoints(level, pos, enchId)` / `getLibraryMaxLevel(level, pos, enchId)` / `getLibraryAllPoints(level, pos)` / `setLibraryPoints(level, pos, enchId, points, maxLevel)` / `depositBook(level, pos, bookStack)`
- `createPotionCharm(potionId, enabled?)` / `createCustomPotionCharm(effectId, durationTicks, amplifier, enabled?)` / `isCharmEnabled(stack)` / `setCharmEnabled(stack, enabled)` / `blacklistCharmEffect(effectId)` / `extendCharmEffect(effectId)`

## `ApothSpawner`
- `isApothSpawner(level, pos)` / `getAllStatIds()`
- `getStats(level, pos)` / `getStat(level, pos, statId)` / `setStat(level, pos, statId, value)` / `setStats(level, pos, map)`
- `getItemStats(stack)` / `setItemStats(stack, map)` / `createSpawnerItem(entityId, statsMap?)`

## `ApothAttributes`
- `getDamageAfterArmor(target, source, amount, armor, toughness)` / `getArmorDamageReduction(damage, armor, toughness)`
- `getDamageAfterProtection(target, source, amount, protPoints)` / `getProtDamageReduction(protPoints)`
- `getAllAttributeIds()` / `getValue(entity, attrId)` / `getBaseValue(entity, attrId)` / `setBaseValue(entity, attrId, value)`
