# 全部事件（`ApothEvents`）

## Startup 脚本事件
```js
ApothEvents.registerLootCategories(event => {
    // 1.21.1+ 支持 priority 优先级（越小越靠前）及 Curios EntitySlotGroup 槽位名
    event.register('scythe', ['mainhand'], stack => stack.id == 'minecraft:diamond_hoe', 500);
});

ApothEvents.registerSpawnerStats(event => {
    event.registerBoolean('blood_moon_only', false);
    event.registerInt('xp_multiplier', 1, 1, 10);
    // 【1.21.1+ 独有】浮点型自定义刷怪笼属性
    event.registerFloat('damage_scale', 1.0, 0.1, 5.0);
});

ApothEvents.lootCategoryOverride(event => {
    // 1.21.1+ 推荐使用 'apotheosis:melee_weapon'（兼容自动映射 'sword' 等旧名）
    event.setItem('minecraft:stick', 'apotheosis:melee_weapon');
    event.disableItem('minecraft:wooden_sword');
});

ApothEvents.enchantmentInfo(event => {
    event.modify('minecraft:sharpness', info => {
        info.maxLevel(12).maxLootLevel(8);
        // 【1.21.1+ 独有】info.levelCap(15).minPowerExpr('10 * x').maxPowerExpr('10 * x + 50');
        // 【26.1.2+ 独有】info.maxAnvilCombineLevel(11);（底层自动生成同步 NeoForge DataMap）
    });
    event.setHardCap('minecraft:unbreaking', 10);
});

// 支持按物品 ID 过滤订阅，保证极高性能
ApothEvents.getItemSockets('minecraft:diamond_sword', event => {
    event.addSockets(1);
});

// 【1.21.1+ 独有】桥接 StackAttributeModifiersEvent（支持原版与 Curios 槽位组）
ApothEvents.itemAttributeModifiers('minecraft:diamond_sword', event => {
    event.addModifier('apothic_attributes:crit_chance', 'mypack:bonus_crit', 0.15, 'add_value', 'mainhand');
});
```

## Server 脚本事件
```js
// 【1.21.1+ 独有】世界等级切换与解锁拦截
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

// 免手写 JSON 生成方块附魔台属性
ApothEvents.enchantingStats(event => {
    event.addBlock('minecraft:gold_block', s => {
        s.eterna(2.5, 30).quanta(5).arcana(10).clues(1);
    });
});

// 宝石镶嵌事件
ApothEvents.canSocketGem(event => { /* event.gemId、event.gemPurity 【1.21.1+ 独有】、event.cancel() */ });
ApothEvents.socketGem(event => { /* event.setOutput(...) */ });

// 重铸台、强化台与拆解台拦截
ApothEvents.canReforge(event => {
    if (ApothAffix.hasAffixes(event.input)) event.cancel();
});
ApothEvents.reforgeCost(event => {
    event.setLevelCost(Math.max(1, event.levelCost / 2));
});
ApothEvents.reforgePreview(event => { /* event.setOutput(...) */ });
ApothEvents.reforgeComplete(event => { /* 重铸完成后回调 */ });
ApothEvents.augmentItem(event => {
    if (event.isUpgrade()) {
        event.setSigilCost(1);
        event.setUpgradeStep(0.5);
        event.setMaxLevel(1.5); // 突破 1.0 上限（1.21.1+ 最高支持至 2.0）
    }
});
ApothEvents.salvageItem(event => {
    event.addOutput('minecraft:gold_nugget');
});

// 入侵者/Boss、精英怪、附魔台、附魔库、刷怪笼与战斗判定
ApothEvents.bossSpawn(event => { event.setAnnounce(false); });
ApothEvents.minibossSpawn(event => { /* event.cancel() */ });
ApothEvents.enchantingTableStats(event => { event.setClues(event.clues + 1); });
ApothEvents.libraryDeposit(event => { /* event.cancel() */ });
ApothEvents.libraryExtract(event => { /* event.cancel() */ });
ApothEvents.spawnerModify(event => { event.setConsumesOffHand(false); });
ApothEvents.spawnerSpawn(event => { /* 检查 event.stats 或 event.cancel() */ });
ApothEvents.criticalStrike(event => { event.setCritMultiplier(2.0); });
ApothEvents.dodge(event => { /* event.cancel() 使本次攻击无法被闪避 */ });

// 【1.20.1 独有】Apothic Attributes 1.21.1+ 上游已移除 AttributeChangedValueEvent
ApothEvents.attributeChanged('attributeslib:crit_chance', event => { /* ... */ });
```
