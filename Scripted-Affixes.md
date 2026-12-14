# Scripted Affixes (`apotheosisjs:scripted`)

Create custom JS-driven affixes directly in `server_scripts` without writing JSON datapacks manually:

```js
ApothEvents.scriptedAffixes(event => {
    event.create('mypack:vampiric_strike', a => {
        a.affixType('ability')
            .category('sword')
            .minRarity('rare')
            .maxRarity('mythic')
            .prefix('Vampiric')
            .suffix('of Draining')
            .description('Restores health on hit ({percent})')
            .onPostAttack(ctx => {
                if (ctx.user && !ctx.isOnCooldown(40)) {
                    ctx.user.heal(2.0 * ctx.level);
                    ctx.startCooldown();
                }
            })
            .damageBonus(ctx => 3.0 * ctx.level);
    });
});
```

Supported hooks: `descriptionFn`, `onPostAttack`, `onPostHurt`, `onHurt`, `onBlockBreak`, `onArrowFired`, `onArrowImpact`, `onShieldBlock`, `onItemUse`, `damageBonus`, `damageProtection`, `durabilityBonus`, plus `telepathy(true)`.

You can also bind JS handlers to external datapack JSON affixes using `"type": "apotheosisjs:scripted"` and `event.bindHandler('namespace:id', h => { ... })`.
