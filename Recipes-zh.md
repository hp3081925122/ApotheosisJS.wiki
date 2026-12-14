# 配方 Schema（`event.recipes.apotheosis.*`）

```js
ServerEvents.recipes(event => {
    // 1. 附魔台灌注
    event.recipes.apotheosis.enchanting('minecraft:diamond', 'minecraft:coal')
        .eterna(15, 50)
        .quanta(10)
        .arcana(15);

    // 2. 保留 NBT 附魔灌注
    event.recipes.apotheosis.keep_nbt_enchanting('minecraft:golden_sword', 'minecraft:iron_sword')
        .eterna(10);

    // 3. 制箭台配方
    event.recipes.apotheosis.fletching('4x minecraft:spectral_arrow', [
        'minecraft:glowstone_dust',
        'minecraft:stick',
        'minecraft:feather'
    ]);

    // 4. 拆解台配方（兼容产物简写与 apotheosis:affix_item 等自定义 Ingredient）
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 5. 重铸台配方
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10);

    // 6. 刷怪笼改造配方（同样支持自定义 SpawnerStat）
    event.recipes.apotheosis.spawner_modifier('minecraft:emerald', [])
        .offhand('minecraft:redstone')
        .consumesOffhand(true)
        .stat('min_delay', -10, 20, 32767);

    // 7. 锻造台开孔配方
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);
});
```
