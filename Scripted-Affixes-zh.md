# 自定义脚本词条（`apotheosisjs:scripted`）

直接在 `server_scripts` 中创建 JS 驱动词条，无需手写数据包 JSON，自动随 Placebo 同步至客户端：

```js
ApothEvents.scriptedAffixes(event => {
    event.create('mypack:vampiric_strike', a => {
        a.affixType('ability')
            .category('sword')
            .minRarity('rare')
            .maxRarity('mythic')
            .prefix('嗜血')
            .suffix('汲取')
            .description('命中时回复生命（强度 {percent}）')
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

支持全部 11 种运行时回调：`descriptionFn`、`onPostAttack`、`onPostHurt`、`onHurt`、`onBlockBreak`、`onArrowFired`、`onArrowImpact`、`onShieldBlock`、`onItemUse`、`damageBonus`、`damageProtection`、`durabilityBonus`，并支持 `telepathy(true)` 与内置冷却 `ctx.isOnCooldown(ticks)` / `ctx.startCooldown()`。
