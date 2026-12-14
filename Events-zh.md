# 全部事件（`ApothEvents`）

## 启动期脚本（`startup_scripts`）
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

// 支持按物品 ID 过滤，避免高频 Tooltip 掉帧
ApothEvents.getItemSockets('minecraft:diamond_sword', event => {
    event.addSockets(1);
});
```

## 服务端脚本（`server_scripts`）
```js
// 免手写数据包 JSON 注册方块附魔台属性
ApothEvents.enchantingStats(event => {
    event.addBlock('minecraft:gold_block', s => {
        s.eterna(2.5, 30).quanta(5).arcana(10).clues(1);
    });
});

// 重铸、强化与拆解拦截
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
        event.setMaxLevel(1.5); // 突破原版 1.0 上限
    }
});
ApothEvents.salvageItem(event => {
    event.addOutput('minecraft:gold_nugget');
});

// Boss、附魔台、附魔库、刷怪笼与战斗拦截
ApothEvents.bossSpawn(event => { event.setAnnounce(false); });
ApothEvents.minibossSpawn(event => { /* event.cancel() */ });
ApothEvents.enchantingTableStats(event => { event.setClues(event.clues + 1); });
ApothEvents.libraryDeposit(event => { /* event.cancel() */ });
ApothEvents.libraryExtract(event => { /* event.cancel() */ });
ApothEvents.spawnerModify(event => { event.setConsumesOffHand(false); });
ApothEvents.spawnerSpawn(event => { /* 读取 event.stats 或 event.cancel() */ });
ApothEvents.criticalStrike(event => { event.setCritMultiplier(2.0); });
ApothEvents.dodge(event => { /* event.cancel() 使攻击不可闪避 */ });
ApothEvents.attributeChanged('attributeslib:crit_chance', event => { /* ... */ });
```
