# Recipes

## 26.1.2 & 1.21.1 NeoForge (KubeJS 8 / KubeJS 7 — 3 Modular Namespaces)

```js
ServerEvents.recipes(event => {
    // 1. Apothic Enchanting — Infusion
    event.recipes.apothic_enchanting.infusion('minecraft:diamond', 'minecraft:coal', {
        eterna: 15,
        quanta: 10,
        arcana: 15
    }).maxRequirements({ eterna: 50 });

    // 2. Apothic Enchanting — Keep-NBT Infusion
    event.recipes.apothic_enchanting.keep_nbt_infusion('minecraft:golden_sword', 'minecraft:iron_sword', {
        eterna: 10
    });

    // 3. Apotheosis — Salvaging Table (supports shorthand & custom NeoForge ingredients)
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 4. Apotheosis — Reforging Table (tables optional, defaults to both reforging tables)
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10)
        .tables(['apotheosis:reforging_table', 'apotheosis:simple_reforging_table']);

    // 5. Apotheosis — Smithing Add Sockets
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);

    // 6. Apotheosis — Basic Gem Cutting [1.21.1+ Only]
    event.recipes.apotheosis.basic_gem_cutting(
        'minecraft:emerald',
        'minecraft:diamond',
        ['2x minecraft:amethyst_shard'],
        ['minecraft:lapis_lazuli'],
        ['minecraft:gold_ingot']
    );

    // 7. Apothic Spawners — Spawner Modifier (supports custom SpawnerStats too)
    event.recipes.apothic_spawners.spawner_modifier('minecraft:emerald', [
        { type: 'apothic_spawners:min_delay', value: -10, min: 20 }
    ]).offhand('minecraft:redstone').consumesOffhand(true);
});
```

---

## 1.20.1 Forge (KubeJS 6 — Single `apotheosis` Namespace)

```js
ServerEvents.recipes(event => {
    // 1. Enchanting Table Infusion
    event.recipes.apotheosis.enchanting('minecraft:diamond', 'minecraft:coal')
        .eterna(15, 50).quanta(10).arcana(15);

    // 2. Keep-NBT Enchanting Infusion
    event.recipes.apotheosis.keep_nbt_enchanting('minecraft:golden_sword', 'minecraft:iron_sword')
        .eterna(10);

    // 3. Fletching Table [1.20.1 Only — Village module removed in 1.21.1]
    event.recipes.apotheosis.fletching('4x minecraft:spectral_arrow', [
        'minecraft:glowstone_dust', 'minecraft:stick', 'minecraft:feather'
    ]);

    // 4. Salvaging Table
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 5. Reforging Table
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10);

    // 6. Spawner Modifier
    event.recipes.apotheosis.spawner_modifier('minecraft:emerald', [])
        .offhand('minecraft:redstone').consumesOffhand(true)
        .stat('min_delay', -10, 20, 32767);

    // 7. Smithing Add Sockets
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);
});
```
