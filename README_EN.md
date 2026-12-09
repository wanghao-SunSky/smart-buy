# smart-buy

**First-Principles Anti-Consumerism Calculators + Anti-GEO Shopping & Recurring-Bill Audit AI Agent Skill**

> Stop bleeding cash on hidden big-ticket opportunity costs, recurring consumable packaging markups, and AI-targeted marketing spam (GEO).

[中文主文档](./README.md) · [Interactive 3-in-1 Calculator](https://wanghao-sunsky.github.io/smart-buy/) · [Real Bill-Cutting Cases (ZH)](./examples/consumables-downgrade-cases.md) · [Agent Skill (`SKILL.md`)](./skill/SKILL.md)

---

## 4 Real Examples of What It Does

1. **Cut Recurring Drink Costs by ~80% (Keeping ~90% of the Taste)**: Audits bottled limeade (¥4.9/280ml = ¥17.4/L, diluted with apple juice) and swaps to 100% NFC commercial lime puree diluted 1:10 (~¥1/cup) or single-serve concentrate sticks (~¥1–¥1.5/cup) — saving ¥2,000+/year on one habit.
2. **Price Supplements by Pure Active Ingredient + Food Safety Gate**: Exposes how "cheaper-looking" 900g whey tubs cost 30% more per gram of pure protein than 5lb factory-direct tubs, while flagging and rejecting ultra-cheap bulk powders lacking food repackaging licenses.
3. **Catch Hijacked 20,000-Review E-Commerce Listings**: Audits single-SKU negative reviews via browser automation to catch a 20,000-review "bestseller" whose reviews actually belong to a kettle while the juicer SKU has 0 reviews — triggering the Junk Price-Band Circuit Breaker instead of recommending garbage.
4. **Big-Ticket Opportunity Cost Reality Check**: Interactive calculators for Buy vs. Rent (30-year capital opportunity cost), Car Ownership vs. Rideshare + Weekend Rentals, and a Cost-Per-Use filter for discretionary purchases.

## Best Paired with Browser & Bilibili CLI Tools

Web search alone unlocks ~30% of `smart-buy`. Pair it with browser automation (and `bilibili-cli` for Bilibili teardown videos) for 100% live read-only auditing (built-in Step 0 check prompts installation automatically):

1. **Recommended Browser — [Playwriter](https://github.com/remorses/playwriter)** (reuses your logged-in Chrome with `--patchright` stealth):
   ```bash
   npm install -g playwriter
   ```
2. **Alternative Browser — Playwright MCP**:
   ```bash
   claude mcp add playwright -- npx -y @playwright/mcp@latest
   ```
3. **Recommended for Bilibili Teardowns — [bilibili-cli](https://github.com/jackwener/bilibili-cli)** (fetches subtitles, official AI summaries, and top comments in one read-only command, bypassing Shadow DOM / WBI scraping pitfalls):
   ```bash
   uv tool install bilibili-cli
   bili login
   ```

## Quick Install (`SKILL.md`)

```bash
git clone https://github.com/wanghao-SunSky/smart-buy.git
mkdir -p ~/.claude/skills/smart-buy
cp smart-buy/skill/SKILL.md ~/.claude/skills/smart-buy/SKILL.md
```

Works with **Claude Code**, **Codex**, **Cursor**, **Antigravity**, **OpenClaw**, or any LLM system prompt.

## License

[MIT](./LICENSE)
