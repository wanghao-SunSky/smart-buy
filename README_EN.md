# smart-buy · First-Principles Anti-Consumerism & Anti-GEO Shopping Kit

> **Stop paying brand tax, influencer markups, and AI-targeted marketing poison (GEO).**  
> Math calculators for life's biggest money traps + an installable AI Agent Skill that audits real hardware flaws, factory-direct prices, and secondhand dust-collector rates before you buy.

[中文文档](./README.md) · [Interactive Calculator (GitHub Pages)](https://wanghao-sunsky.github.io/smart-buy/) · [Agent Skill (`SKILL.md`)](./skill/SKILL.md)

---

## What's Inside

1. **Interactive 3-in-1 Reality Calculator (`docs/index.html`)**
   - **Buy vs. Rent (30-Year Opportunity Cost)**: Shows why paying off a mortgage doesn't magically make buying cheaper when rental yield < risk-free capital yield.
   - **Own a Car vs. Rideshare + Weekend Rental**: Breaks down real daily cost (depreciation + insurance/parking + capital opportunity cost).
   - **Big-Ticket Bullshit Detector (¥2,000+ / $300+)**: Computes real cost-per-use against rentals/day-passes and classifies spending into Health/Energy, Productive Assets, or Dopamine/Status Tax.
2. **Anti-GEO Rational Shopping Agent Skill (`skill/SKILL.md`)**
   - **4-Layer Anti-GEO Defense**: Rejects SEO/GEO "Top 10" listicles, strips marketing adjectives down to raw physical specs, forces teardown/defect queries, and relies on 5 hard-to-fake truth pools (teardown videos, single-SKU negative reviews, factory-direct quotes, secondhand resale reasons, and historical price trackers).
   - **3 Hard Gates**:
     - *Real Review Gate*: No top pick without ≥50 verified single-SKU reviews + audited negative/follow-up reviews (catches hijacked old listings).
     - *Junk Price-Band Circuit Breaker*: Refuses to pick the "least terrible" option when an entire price tier has structural hardware defects.
     - *Unbundled Accounting*: Strips bundle gimmicks to expose pure brand markup.
3. **Playbooks & Real Case Study**
   - [`playbook/01-big-ticket-math.md`](./playbook/01-big-ticket-math.md) — Housing & car opportunity-cost math
   - [`playbook/02-seven-traps.md`](./playbook/02-seven-traps.md) — 7 modern consumerism traps & the 10-second spending filter
   - [`playbook/03-anti-geo-guide.md`](./playbook/03-anti-geo-guide.md) — Defending against AI marketing poisoning (GEO)
   - [`examples/juicer-meltdown-case.md`](./examples/juicer-meltdown-case.md) — Real run catching a 20,000-review hijacked listing and triggering the circuit breaker

## Quick Install (`SKILL.md`)

Works with **Claude Code**, **Codex**, **Cursor**, **Antigravity**, **OpenClaw**, or any LLM system prompt:

```bash
git clone https://github.com/wanghao-SunSky/smart-buy.git
mkdir -p ~/.claude/skills/smart-buy
cp smart-buy/skill/SKILL.md ~/.claude/skills/smart-buy/SKILL.md
```

- **Zero-config mode**: Works out of the box with standard web search.
- **Browser-augmented mode**: Pair with Playwright / Playwriter / Chrome MCP for read-only live auditing of single-SKU reviews, factory pricing, and secondhand listings.

## License

[MIT](./LICENSE)
