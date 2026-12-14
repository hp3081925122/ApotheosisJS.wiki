# Events (`ApothEvents`)

## Startup Scripts
```js
ApothEvents.registerLootCategories(event => {
    event.register('scythe', ['mainhand'], stack => stack.id == 'minecraft:diamond_hoe');
});

ApothEvents.registerSpawnerStats(event => {
    event.registerBoolean('blood_moon_only', false);
    event.registerInt('xp_multiplier', 1, 1, 10);
});

ApothEvents.lootCategoryOverride(event => {
    event.setItem('minecraft:stick', 'sword');
    event.disableItem('minecraft:wooden_sword');
});

ApothEvents.enchantmentInfo(event => {
    event.modify('minecraft:sharpness', info => {
        info.maxLevel(12).maxLootLevel(8);
    });
});

ApothEvents.getItemSockets('minecraft:diamond_sword', event => {
    event.addSockets(1);
});
```

## Server Scripts
```js
// Enchanting block stats (no manual JSON needed)
ApothEvents.enchantingStats(event => {
    event.addBlock('minecraft:gold_block', s => {
        s.eterna(2.5, 30).quanta(5).arcana(10).clues(1);
    });
});

// Reforging, Augmenting & Salvaging
ApothEvents.canReforge(event => {
    if (ApothAffix.hasAffixes(event.input)) event.cancel();
});
ApothEvents.reforgeCost(event => {
    event.setLevelCost(Math.max(1, event.levelCost / 2));
});
ApothEvents.augmentItem(event => {
    if (event.isUpgrade()) {
        event.setSigilCost(1);
        event.setUpgradeStep(0.5);
        event.setMaxLevel(1.5); // break vanilla 1.0 cap
    }
});
ApothEvents.salvageItem(event => {
    event.addOutput('minecraft:gold_nugget');
});

// Boss, Enchanting Table, Library, Spawner & Combat
ApothEvents.bossSpawn(event => { event.setAnnounce(false); });
ApothEvents.minibossSpawn(event => { /* event.cancel() */ });
ApothEvents.enchantingTableStats(event => { event.setClues(event.clues + 1); });
ApothEvents.libraryDeposit(event => { /* event.cancel() */ });
ApothEvents.libraryExtract(event => { /* event.cancel() */ });
ApothEvents.spawnerModify(event => { event.setConsumesOffHand(false); });
ApothEvents.spawnerSpawn(event => { /* inspect event.stats or event.cancel() */ });
ApothEvents.criticalStrike(event => { event.setCritMultiplier(2.0); });
ApothEvents.dodge(event => { /* event.cancel() to make attack undodgeable */ });
ApothEvents.attributeChanged('attributeslib:crit_chance', event => { /* ... */ });
```
