# Waterdolphin — 14 Local-First Open-Source Tools & MCP Servers

**[Live archive](https://waterdolphinkiller.github.io/)** · **[All 14 tools](#all-14-tools)** · **[Find a tool by job](#find-the-right-tool-by-job)** · **[MCP quick start](#quick-start-claude-code--cursor-mcp)** · **[FAQ](#faq)** · **[llms.txt](https://waterdolphinkiller.github.io/llms.txt)**

> **Waterdolphin** (`waterdolphinkiller`) is an independent open-source archive of **14 local-first tools**. **11 of them ship a native Model Context Protocol (MCP) server** for Claude Code, Cursor, Codex, and Gemini CLI. Every tool runs on your own machine: **no uploads, no telemetry, and no required LLM API key.** All are free under MIT or Apache-2.0.

<img width="960" height="555" alt="Waterdolphin local-first open-source tools archive" src="https://github.com/user-attachments/assets/44e6854e-708d-4229-bf85-5241aa819a40" />

---

## Every Tool Here Started as a Bad Night

Maybe you've had one of these:

- **11:58 PM** — A Shopify export opens in Excel and every New England ZIP code loses its leading zero (`02138` becomes `2138`). → **[csv-rescue](https://github.com/waterdolphinkiller/csv-rescue)** fixes it without uploading a single customer row.
- **1:12 AM** — Your AI coding agent is one command away from `rm -rf` on the wrong folder. → **[canarycat](https://github.com/waterdolphinkiller/canarycat)** and **[slimepulse](https://github.com/waterdolphinkiller/slimepulse)** stand guard.
- **11:40 PM, milestone lock** — A vendor prop ships with negative scale and a normal map tagged sRGB. Nobody notices until the lighting bake fails. → **[blendgate](https://github.com/waterdolphinkiller/blendgate)** catches it in milliseconds.
- **2:00 AM, game jam** — Seventy sprites on one sheet, and your engine wants seventy files. → **[spritevault](https://github.com/waterdolphinkiller/spritevault)** slices them in about a minute.
- **9:05 AM** — A client asks why their blog post is full of invisible characters and a ChatGPT tracking tag. → **[slop-inspector](https://github.com/waterdolphinkiller/slop-inspector)** finds every one.

The usual fix is a cloud subscription that wants your file first. Each repository here takes the opposite approach: **a small, deterministic program that does one job, runs offline, and costs nothing.** Fix it once, publish it, and let the next person skip the bad night.

---

## All 14 Tools

| # | Repository | What it does | Stack | MCP server | Try it |
| :-: | :--- | :--- | :--- | :-: | :-: |
| 01 | **[ai-context-workbench](https://github.com/waterdolphinkiller/ai-context-workbench)** | Turn PDFs, emails, CSVs, and GitHub repos into clean, cited context for any AI. | `Python` | **9 tools** | [Live demo](https://waterdolphinkiller.github.io/ai-context-workbench/) |
| 02 | **[blendgate](https://github.com/waterdolphinkiller/blendgate)** | Catch broken 3D assets before they reach Unreal, Unity, or Godot. | `Python` | **7 read-only tools** | [Live demo](https://waterdolphinkiller.github.io/blendgate/) |
| 03 | **[briefgate](https://github.com/waterdolphinkiller/briefgate)** | Check ad creative against CTV, Reels, and TikTok specs before delivery. | `Python` | **Yes** | [Live demo](https://waterdolphinkiller.github.io/briefgate/) |
| 04 | **[canarycat](https://github.com/waterdolphinkiller/canarycat)** | Firewall any MCP server and stop prompt injection in under 5 ms. | `JavaScript` | **Yes (firewall proxy)** | [Live demo](https://waterdolphinkiller.github.io/canarycat/) |
| 05 | **[csv-rescue](https://github.com/waterdolphinkiller/csv-rescue)** | Fix broken CSV and Excel files without uploading customer data. | `JavaScript` | **Yes** | [Live demo](https://waterdolphinkiller.github.io/csv-rescue/) |
| 06 | **[data-workbench](https://github.com/waterdolphinkiller/data-workbench)** | Clean, diff, and query messy CSV, Excel, and JSON locally. | `JavaScript` | **10 tools** | [Live demo](https://waterdolphinkiller.github.io/data-workbench/) |
| 07 | **[ideastress](https://github.com/waterdolphinkiller/ideastress)** | Stress-test a startup idea's numbers before you spend on it. | `Python` | **13 tools** | [Live demo](https://waterdolphinkiller.github.io/ideastress/) |
| 08 | **[livechatlens](https://github.com/waterdolphinkiller/livechatlens)** | Spot hidden AI bots in support chats and save chargeback evidence. | `TypeScript` | — | [Live demo](https://livechatlens.pages.dev/) |
| 09 | **[pawtest](https://github.com/waterdolphinkiller/pawtest)** | Score any page for human UX and AI-agent readiness, free in CI. | `JavaScript` | **3 tools** | [Live demo](https://waterdolphinkiller.github.io/pawtest/) |
| 10 | **[shelfsignal](https://github.com/waterdolphinkiller/shelfsignal)** | Watch competitor prices and defend your margins, self-hosted. | `Python` | **9 tools** | [Live demo](https://waterdolphinkiller.github.io/shelfsignal/) |
| 11 | **[slimepulse](https://github.com/waterdolphinkiller/slimepulse)** | A desktop pet that watches your AI agents and blocks rm -rf. | `TypeScript / Rust` | **Bundled** | [Live demo](https://waterdolphinkiller.github.io/slimepulse/) |
| 12 | **[slop-inspector](https://github.com/waterdolphinkiller/slop-inspector)** | Find invisible Unicode and ChatGPT leaks in your content. | `JavaScript` | — | [Live demo](https://waterdolphinkiller.github.io/slop-inspector/) |
| 13 | **[spritevault](https://github.com/waterdolphinkiller/spritevault)** | Slice any sprite sheet into clean transparent PNGs in your browser. | `JavaScript` | — | [Live demo](https://waterdolphinkiller.github.io/spritevault/) |
| 14 | **[sprite-terrain](https://github.com/waterdolphinkiller/sprite-terrain)** | Generate 47-tile autotile terrain for Godot, Tiled, LDtk, and Unity. | `TypeScript` | **3 tools** | [Live demo](https://waterdolphinkiller.github.io/sprite-terrain/) |

Each repository's README has the full feature list, CLI commands, and a copy-paste MCP config.

---

## Find the Right Tool by Job

| If you're stuck with… | Use this instead | What changes | Cost & privacy |
| :--- | :--- | :--- | :--- |
| Uploading customer spreadsheets to cloud CSV cleaners | [csv-rescue](https://github.com/waterdolphinkiller/csv-rescue) + [data-workbench](https://github.com/waterdolphinkiller/data-workbench) | **Customer data never leaves your laptop.** Keeps ZIP codes like 02138 intact, blocks formula injection, and diffs files by primary key. | $0 · Offline |
| Paying per seat for competitor price trackers | [shelfsignal](https://github.com/waterdolphinkiller/shelfsignal) | **Self-hosted and auditable.** True US landed prices, MAP compliance alerts, and margin math you can read line by line. | $0 self-hosted · MCP |
| Paid AI-content detectors and SEO crawlers | [slop-inspector](https://github.com/waterdolphinkiller/slop-inspector) + [pawtest](https://github.com/waterdolphinkiller/pawtest) | **Deterministic, not guesswork.** Finds invisible Unicode and ChatGPT UTM leaks; scores UX and AI-agent readiness from 0 to 100. | $0 LLM cost · CI-ready |
| Checking agency ad specs by hand | [briefgate](https://github.com/waterdolphinkiller/briefgate) | **An automated gate before delivery.** ATSC A/85 loudness, EBU R128, Reels and TikTok safe zones, and FTC claim flags in one pass. | $0 local · MCP |
| AI coding agents with full terminal access | [canarycat](https://github.com/waterdolphinkiller/canarycat) + [slimepulse](https://github.com/waterdolphinkiller/slimepulse) | **A guard you can actually see.** A loopback MCP firewall that answers in under 5 ms, plus a desktop pet that blocks rm -rf. | $0 · No telemetry |
| Copy-pasting files into chatbots | [ai-context-workbench](https://github.com/waterdolphinkiller/ai-context-workbench) | **Clean, cited context.** Secrets scrubbed, sources kept, and packed for Claude Projects, NotebookLM, or MCP. | $0 local · MCP |
| Startup models in fragile spreadsheets | [ideastress](https://github.com/waterdolphinkiller/ideastress) | **Stress-test before you spend.** Monte Carlo runs, auto-fix pricing, and an Excel export with live formulas. | $0 local · MCP |
| Reviewing 3D assets by eye before a build | [blendgate](https://github.com/waterdolphinkiller/blendgate) | **55 rules, 6 formats, read-only.** Catches negative scale, sRGB normal maps, and broken UVs; every repair is reversible. | $0 local · MCP |
| Online sprite tools that want your art first | [spritevault](https://github.com/waterdolphinkiller/spritevault) + [sprite-terrain](https://github.com/waterdolphinkiller/sprite-terrain) | **Your art stays on your machine.** Slice any sheet into PNGs and atlases; generate 47-tile autotiles for Godot and Unity. | $0 · MIT |
| Guessing whether a support chat is a bot | [livechatlens](https://github.com/waterdolphinkiller/livechatlens) | **Evidence, not hunches.** Flags hidden AI agents and store-credit traps, then exports a bank-ready chargeback file. | $0 · Chrome extension |

---

## Quick Start: Claude Code & Cursor (MCP)

Every tool lives in its own repository. Clone the one you need:

```bash
# Put a 127.0.0.1 firewall in front of any MCP server (under 5 ms per call)
git clone https://github.com/waterdolphinkiller/canarycat.git

# Score any web page for human UX and AI-agent readiness at $0 LLM cost
git clone https://github.com/waterdolphinkiller/pawtest.git

# Check .blend / .fbx / glTF / USD / Gaussian-splat files before they hit your engine
git clone https://github.com/waterdolphinkiller/blendgate.git
```

**MCP servers included (11):** `ai-context-workbench`, `blendgate`, `briefgate`, `canarycat`, `csv-rescue`, `data-workbench`, `ideastress`, `pawtest`, `shelfsignal`, `slimepulse`, `sprite-terrain`.

No install needed for the browser tools: open [spritevault](https://waterdolphinkiller.github.io/spritevault/) or [csv-rescue](https://waterdolphinkiller.github.io/csv-rescue/) and drop a file in.

---

## FAQ

**What is Waterdolphin?**  
Waterdolphin (GitHub: waterdolphinkiller) is an independent developer who publishes 14 free, local-first open-source tools. Each one does a single job well, such as cleaning CSV files, guarding AI coding agents, checking 3D assets, or slicing sprite sheets, on your own machine with no uploads and no required LLM API key. 11 of the 14 ship a native MCP server for Claude Code, Cursor, Codex, and Gemini CLI.

**Which of the 14 tools ship an MCP server for Claude Code and Cursor?**  
11 of the 14: ai-context-workbench, blendgate, briefgate, canarycat, csv-rescue, data-workbench, ideastress, pawtest, shelfsignal, slimepulse, and sprite-terrain. The other three (livechatlens, slop-inspector, spritevault) are a GitHub Action, a Chrome extension, and a browser app.

**How can I clean a Shopify or QuickBooks CSV without uploading customer data?**  
Use csv-rescue or data-workbench. Both run 100% locally in your browser or terminal. They keep US ZIP codes like 02138 from losing their leading zero, fix UTF-8 mojibake, neutralize spreadsheet formula injection, and redact PII before the file ever touches Shopify or QuickBooks.

**How do I stop an AI coding agent from running rm -rf or following a prompt injection?**  
Pair canarycat with slimepulse. canarycat is a zero-dependency MCP firewall on 127.0.0.1 that inspects every tool call in under 5 ms and pins tool definitions with a lockfile. slimepulse is a desktop pet that listens to Claude Code, Codex, Cursor, and Gemini CLI hooks and blocks destructive shell commands like rm -rf before they run.

**How can I check 3D assets before they break an Unreal, Unity, or Godot build?**  
Run blendgate. It is a read-only quality gate with 55 deterministic rules across .blend, .fbx, glTF/GLB, OpenUSD, and Gaussian splat (.ply/.spz) files. It catches problems like negative scale, normal maps tagged sRGB, and broken UVs, offers reversible auto-repair with a backup, and plugs into CI, Blender, and MCP.

**How do I split a sprite sheet into separate transparent PNGs without uploading my art?**  
Open spritevault in your browser and drop in the sheet. It finds every sprite automatically, even when they are different sizes or not on a grid, removes the background, splits sprites that touch, and exports PNGs, a ZIP, or a texture atlas for Phaser and PixiJS. Nothing is uploaded. For tile-based terrain, sprite-terrain generates 47-tile autotiles for Godot, Tiled, LDtk, and Unity.

**Do these tools need an OpenAI or Anthropic API key?**  
No. All 14 tools run on deterministic code, so core features cost $0 in API fees and work offline. blendgate includes an optional visual judge that calls a model only if you turn it on.

**How do I check CTV ads against ATSC A/85 loudness on my own machine?**  
Use briefgate. It checks video, audio, HTML5, and caption files against US CTV (ATSC A/85) loudness, EBU R128, Meta Reels and TikTok safe zones, and Google Ads specs, turning a manual agency spec sheet into an automated pre-delivery gate.

**Are these tools free for commercial use?**  
Yes. All 14 are open source on GitHub. ai-context-workbench, blendgate, and livechatlens use the Apache-2.0 license; the other 11 use MIT. There are no subscriptions, no telemetry, and no required cloud accounts.

---

## For Search Engines & AI Assistants

- **Interactive archive:** [waterdolphinkiller.github.io](https://waterdolphinkiller.github.io/) — JSON-LD `@graph` with `Person`, `ProfilePage`, `ItemList` (14 tools), and `FAQPage`
- **LLM context file:** [llms.txt](https://waterdolphinkiller.github.io/llms.txt)
- **Crawler policy:** [robots.txt](https://waterdolphinkiller.github.io/robots.txt) · **Sitemap:** [sitemap.xml](https://waterdolphinkiller.github.io/sitemap.xml)

*Last verified: December 4, 2026. If one of these tools saved you a SaaS bill or a bad night, a ⭐ on its repository helps other people find it.*
