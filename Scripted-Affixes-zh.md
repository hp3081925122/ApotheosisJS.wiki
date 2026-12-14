# 自定义脚本词条（`apotheosisjs:scripted`）

无需手写数据包 JSON，直接在 `server_scripts` 中注册完整的自定义 JS 驱动词条：

```js
ApothEvents.scriptedAffixes(event => {
    event.create('mypack:vampiric_strike', a => {
        a.affixType('ability')
            .category('apotheosis:melee_weapon') // 1.21.1+ 亦自动兼容 'sword'
            .weight(25, 0)                       // 【1.21.1+ 独有】TieredWeights 默认权重
            .minRarity('rare')
            .maxRarity('mythic')
            .prefix('嗜血的')
            .suffix('汲取之')
            .description('攻击命中时恢复生命（{percent}）')
            .onPostAttack(ctx => {
                // 1.21.1+ 下 isOnCooldown / startCooldown 自动联动 AbilityCooldowns 与 CDR
                if (ctx.user && !ctx.isOnCooldown(40)) {
                    ctx.user.heal(2.0 * ctx.level);
                    ctx.startCooldown();
                }
            })
            .damageBonus(ctx => 3.0 * ctx.level);
    });
});
```

## 版本差异说明
- **`【1.21.1+ 独有】`**：
  - 支持 `.weight(weight, quality?)`、`.tierWeight(tier, weight, quality)` 与 `.exclusive(affixId)` / `.exclusiveSet(list)` 配置 1.21.1+ `AffixDefinition`（按世界等级分配权重与互斥词条集）。
  - 投射物回调升级为全投射物通用的 `onProjectileFired` / `onProjectileImpact`（继续兼容 `onArrowFired` / `onArrowImpact` 别名）。
  - `ctx.isOnCooldown(ticks)` / `ctx.startCooldown()` 在安装 `apothic_attributes` 时自动受 `apothic_attributes:cooldown_reduction` 缩放。
- **全部可用回调**：`descriptionFn`、`onPostAttack`、`onPostHurt`、`onHurt`、`onBlockBreak`、`onProjectileFired`（`onArrowFired`）、`onProjectileImpact`（`onArrowImpact`）、`onShieldBlock`、`onItemUse`、`damageBonus`、`damageProtection`、`durabilityBonus`，以及 `telepathy(true)`。

同样支持通过外部数据包 JSON（`"type": "apotheosisjs:scripted"`）定义词条元数据，并在脚本中使用 `event.bindHandler('namespace:id', h => { ... })` 绑定回调。
