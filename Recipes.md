# Recipes (`event.recipes.apotheosis.*`)

```js
ServerEvents.recipes(event => {
    // 1. Enchanting Table Infusion
    event.recipes.apotheosis.enchanting('minecraft:diamond', 'minecraft:coal')
        .eterna(15, 50)
        .quanta(10)
        .arcana(15);

    // 2. Keep-NBT Enchanting Infusion
    event.recipes.apotheosis.keep_nbt_enchanting('minecraft:golden_sword', 'minecraft:iron_sword')
        .eterna(10);

    // 3. Fletching Table
    event.recipes.apotheosis.fletching('4x minecraft:spectral_arrow', [
        'minecraft:glowstone_dust',
        'minecraft:stick',
        'minecraft:feather'
    ]);

    // 4. Salvaging Table (supports shorthand & custom Forge ingredients)
    event.recipes.apotheosis.salvaging([
        '2x minecraft:iron_ingot',
        { stack: 'minecraft:gold_nugget', min_count: 1, max_count: 3 }
    ], 'minecraft:iron_boots');

    // 5. Reforging Table
    event.recipes.apotheosis.reforging('apotheosis:rare', 2, 1, 10);

    // 6. Spawner Modifier (supports custom SpawnerStats too)
    event.recipes.apotheosis.spawner_modifier('minecraft:emerald', [])
        .offhand('minecraft:redstone')
        .consumesOffhand(true)
        .stat('min_delay', -10, 20, 32767);

    // 7. Smithing Add Sockets
    event.recipes.apotheosis.add_sockets('minecraft:amethyst_shard', 4);
});
```
