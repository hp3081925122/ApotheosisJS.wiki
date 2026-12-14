# 配方 Schema

## 26.1.2 & 1.21.1 NeoForge（KubeJS 8 / KubeJS 7 — 按三大模块拆分为独立命名空间）

```js
ServerEvents.recipes(event => {
    // 1. Apothic Enchanting — 附魔台注魔
    event.recipes.apothic_enchanting.infusion('minecraft:diamond', 'minecraft:coal', {
        eterna: 15,
        quanta: 10,
        arcana: 15
    }).maxRequirements({ eterna: 50 });

    // 2. Apothic Enchanting — 保留 NBT 附魔注魔
    event.recipes.apothic_enchanting.keep_nbt_infusion('minecraft:golden_sword', 'minecraft:iron_sword', {
        eterna: 10
    });

    // 3. Apotheosis — 拆解台（支持简写与原生自定义 Ingredient）
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 4. Apotheosis — 重铸台（tables 可选，默认同时适用两张重铸台）
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10)
        .tables(['apotheosis:reforging_table', 'apotheosis:simple_reforging_table']);

    // 5. Apotheosis — 锻造台打孔
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);

    // 6. Apotheosis — 宝石切割台基础配方 【1.21.1+ 独有】
    event.recipes.apotheosis.basic_gem_cutting(
        'minecraft:emerald',
        'minecraft:diamond',
        ['2x minecraft:amethyst_shard'],
        ['minecraft:lapis_lazuli'],
        ['minecraft:gold_ingot']
    );

    // 7. Apothic Spawners — 刷怪笼改造（支持自定义 SpawnerStat）
    event.recipes.apothic_spawners.spawner_modifier('minecraft:emerald', [
        { type: 'apothic_spawners:min_delay', value: -10, min: 20 }
    ]).offhand('minecraft:redstone').consumesOffhand(true);
});
```

---

## 1.20.1 Forge（KubeJS 6 — 统一 `apotheosis` 命名空间）

```js
ServerEvents.recipes(event => {
    // 1. 附魔台注魔
    event.recipes.apotheosis.enchanting('minecraft:diamond', 'minecraft:coal')
        .eterna(15, 50).quanta(10).arcana(15);

    // 2. 保留 NBT 附魔注魔
    event.recipes.apotheosis.keep_nbt_enchanting('minecraft:golden_sword', 'minecraft:iron_sword')
        .eterna(10);

    // 3. 制箭台配方 【1.20.1 独有 — 1.21.1 已移除 Village 模块】
    event.recipes.apotheosis.fletching('4x minecraft:spectral_arrow', [
        'minecraft:glowstone_dust', 'minecraft:stick', 'minecraft:feather'
    ]);

    // 4. 拆解台
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 5. 重铸台
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10);

    // 6. 刷怪笼改造
    event.recipes.apotheosis.spawner_modifier('minecraft:emerald', [])
        .offhand('minecraft:redstone').consumesOffhand(true)
        .stat('min_delay', -10, 20, 32767);

    // 7. 锻造台打孔
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);
});
```
