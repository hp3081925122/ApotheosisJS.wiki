# Events (`ApothEvents`)

## Startup Scripts
```js
ApothEvents.registerLootCategories(event => {
    // On 1.21.1 / 26.1.2: supports priority (lower runs first) and Curios EntitySlotGroup names
    event.register('scythe', ['mainhand'], stack => stack.id == 'minecraft:diamond_hoe', 500);
});

ApothEvents.registerSpawnerStats(event => {
    event.registerBoolean('blood_moon_only', false);
    event.registerInt('xp_multiplier', 1, 1, 10);
    // [1.21.1+ Only] Float custom spawner stats
    event.registerFloat('damage_scale', 1.0, 0.1, 5.0);
});

ApothEvents.lootCategoryOverride(event => {
    // On 1.21.1+ use 'apotheosis:melee_weapon' (1.20.1 aliases like 'sword' also auto-map)
    event.setItem('minecraft:stick', 'apotheosis:melee_weapon');
    event.disableItem('minecraft:wooden_sword');
});

ApothEvents.enchantmentInfo(event => {
    event.modify('minecraft:sharpness', info => {
        info.maxLevel(12).maxLootLevel(8);
        // [1.21.1+ Only] info.levelCap(15).minPowerExpr('10 * x').maxPowerExpr('10 * x + 50');
        // [26.1.2+ Only] info.maxAnvilCombineLevel(11); (backed by synced NeoForge DataMap)
    });
    event.setHardCap('minecraft:unbreaking', 10);
});

// Item-ID filtered for high performance
ApothEvents.getItemSockets('minecraft:diamond_sword', event => {
    event.addSockets(1);
});

// [1.21.1+ Only] Bridges StackAttributeModifiersEvent (supports vanilla & Curios slot groups)
ApothEvents.itemAttributeModifiers('minecraft:diamond_sword', event => {
    event.addModifier('apothic_attributes:crit_chance', 'mypack:bonus_crit', 0.15, 'add_value', 'mainhand');
});
```

## Server Scripts
```js
// [1.21.1+ Only] World Tier switch & unlock interception
ApothEvents.worldTierChange(event => {
    if (event.toTier == 'pinnacle' && !event.player.stages.has('endgame')) {
        event.cancel();
    }
});

ApothEvents.worldTierUnlock(event => {
    if (event.tier == 'frontier' && event.player.stages.has('unlocked_frontier')) {
        event.setUnlocked(true);
    }
});

// Enchanting block stats (no manual JSON needed)
ApothEvents.enchantingStats(event => {
    event.addBlock('minecraft:gold_block', s => {
        s.eterna(2.5, 30).quanta(5).arcana(10).clues(1);
    });
});

// Gem Socketing
ApothEvents.canSocketGem(event => { /* event.gemId, event.gemPurity [1.21.1+], event.cancel() */ });
ApothEvents.socketGem(event => { /* event.setOutput(...) */ });

// Reforging, Augmenting & Salvaging
ApothEvents.canReforge(event => {
    if (ApothAffix.hasAffixes(event.input)) event.cancel();
});
ApothEvents.reforgeCost(event => {
    event.setLevelCost(Math.max(1, event.levelCost / 2));
});
ApothEvents.reforgePreview(event => { /* event.setOutput(...) */ });
ApothEvents.reforgeComplete(event => { /* post-reforge hook */ });
ApothEvents.augmentItem(event => {
    if (event.isUpgrade()) {
        event.setSigilCost(1);
        event.setUpgradeStep(0.5);
        event.setMaxLevel(1.5); // break vanilla 1.0 cap (up to 2.0 on 1.21.1+)
    }
});
ApothEvents.salvageItem(event => {
    event.addOutput('minecraft:gold_nugget');
});

// Invader/Boss, Elite/Miniboss, Enchanting Table, Library, Spawner & Combat
ApothEvents.bossSpawn(event => { event.setAnnounce(false); });
ApothEvents.minibossSpawn(event => { /* event.cancel() */ });
ApothEvents.enchantingTableStats(event => { event.setClues(event.clues + 1); });
ApothEvents.libraryDeposit(event => { /* event.cancel() */ });
ApothEvents.libraryExtract(event => { /* event.cancel() */ });
ApothEvents.spawnerModify(event => { event.setConsumesOffHand(false); });
ApothEvents.spawnerSpawn(event => { /* inspect event.stats or event.cancel() */ });
ApothEvents.criticalStrike(event => { event.setCritMultiplier(2.0); });
ApothEvents.dodge(event => { /* event.cancel() to make attack undodgeable */ });

// [1.20.1 Only] Removed upstream in Apothic Attributes 1.21.1+
ApothEvents.attributeChanged('attributeslib:crit_chance', event => { /* ... */ });
```
