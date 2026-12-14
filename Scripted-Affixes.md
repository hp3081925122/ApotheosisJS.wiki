# Scripted Affixes (`apotheosisjs:scripted`)

Create custom JS-driven affixes directly in `server_scripts` without writing JSON datapacks manually:

```js
ApothEvents.scriptedAffixes(event => {
    event.create('mypack:vampiric_strike', a => {
        a.affixType('ability')
            .category('apotheosis:melee_weapon') // 'sword' also auto-maps on 1.21.1
            .weight(25, 0)                       // [1.21.1+ Only] TieredWeights default
            .minRarity('rare')
            .maxRarity('mythic')
            .prefix('Vampiric')
            .suffix('of Draining')
            .description('Restores health on hit ({percent})')
            .onPostAttack(ctx => {
                // On 1.21.1, isOnCooldown/startCooldown automatically integrates with AbilityCooldowns (CDR)
                if (ctx.user && !ctx.isOnCooldown(40)) {
                    ctx.user.heal(2.0 * ctx.level);
                    ctx.startCooldown();
                }
            })
            .damageBonus(ctx => 3.0 * ctx.level);
    });
});
```

## Version Notes
- **1.21.1+ Only**:
  - `.weight(weight, quality?)`, `.tierWeight(tier, weight, quality)`, and `.exclusive(affixId)` / `.exclusiveSet(list)` configure 1.21.1 `AffixDefinition` (`TieredWeights` per World Tier and mutually exclusive affixes).
  - Projectile hooks accept all projectiles via `onProjectileFired` / `onProjectileImpact` (`onArrowFired` / `onArrowImpact` remain supported aliases).
  - `ctx.isOnCooldown(ticks)` / `ctx.startCooldown()` automatically scale with `apothic_attributes:cooldown_reduction` when `apothic_attributes` is loaded.
- **All Supported Hooks**: `descriptionFn`, `onPostAttack`, `onPostHurt`, `onHurt`, `onBlockBreak`, `onProjectileFired` (`onArrowFired`), `onProjectileImpact` (`onArrowImpact`), `onShieldBlock`, `onItemUse`, `damageBonus`, `damageProtection`, `durabilityBonus`, plus `telepathy(true)`.

You can also bind JS handlers to external datapack JSON affixes using `"type": "apotheosisjs:scripted"` and `event.bindHandler('namespace:id', h => { ... })`.
