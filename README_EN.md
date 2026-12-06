# smart-buy

**First-Principles Anti-Consumerism Calculators + Anti-GEO Rational Shopping AI Agent Skill**

> Stop losing money to hidden opportunity costs on big-ticket purchases and AI-targeted marketing spam (GEO) on everyday shopping.

[中文主文档](./README.md) · [Interactive 3-in-1 Calculator](https://wanghao-sunsky.github.io/smart-buy/) · [Plain-Language Math Guide (ZH)](./playbook/00-how-to-read-the-math.md) · [Agent Skill (`SKILL.md`)](./skill/SKILL.md)

---

## Why This Exists

1. **Big-ticket traps hide behind missing math**: Paying off a 30-year mortgage still loses money every single year if rental yield stays below risk-free capital yield; a ¥200k ($28k) EV silently drains ~¥119/day in depreciation, parking, insurance, and capital opportunity cost even while sitting parked.
2. **Asking AI "what should I buy?" is broken by GEO**: Public "Top 10" buying guides are engineered to poison LLM search results, and e-commerce listings hijack old 20,000-review products to sell 0-review new SKUs.

`smart-buy` combines:
- **Interactive Reality Calculators (`docs/index.html`)** with inline plain-language explainers for Buy vs. Rent (30-year curve), Car vs. Rideshare+Rental, and a Big-Ticket Cost-Per-Use filter;
- **An Installable Anti-GEO Shopping Skill (`skill/SKILL.md`)** with 4-layer anti-GEO rules, 3 hard gates (including a junk price-band circuit breaker), and a built-in Step 0 check for browser automation.

## Best Paired with a Browser Skill (Playwriter / Playwright MCP)

Web search alone only unlocks ~30% of `smart-buy`. To audit real single-SKU negative reviews, factory-direct quotes, teardown transcripts, and secondhand resale prices, pair `smart-buy` with:

1. **Recommended — [Playwriter](https://github.com/remorses/playwriter)** (reuses your logged-in Chrome with `--patchright` stealth):
   ```bash
   npm install -g playwriter
   ```
2. **Alternative — Playwright MCP**:
   ```bash
   claude mcp add playwright -- npx -y @playwright/mcp@latest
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
