<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,55:3730a3,100:7c3aed&height=230&section=header&text=Ajay%20Pranav&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=I%20build%20systems%20that%20think%20%E2%80%94%20languages%20%C2%B7%20LLM%20engines%20%C2%B7%20tools%20for%20coding%20agents&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="Ajay Pranav" />

<a href="https://portfolio-two-snowy-94.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=Shipped+Hindsight+0.5%3A+a+language+you+can+debug+backwards;Writing+an+LLM+inference+engine+from+scratch;Building+memory+for+coding+agents;Open+to+remote+internships+%C2%B7+CSE+%40+VIT+Vellore" alt="What I'm doing" />
</a>

<p>
  <a href="https://portfolio-two-snowy-94.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7c3aed?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ajay-pranav/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ajaypranav25@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=Ajaypranav25&style=for-the-badge&color=3730a3&label=PROFILE+VIEWS" alt="Profile views" />
</p>

</div>

## Right now &nbsp;<sub><sup>· December 2026</sup></sub>

- **Shipped [Hindsight 0.5](https://github.com/Ajaypranav25/Hindsight)**, a small programming language whose VM records every step so you can debug *backwards*. It ships as a desktop app for Windows, macOS and Linux, an npm package ([`hindsight-lang`](https://www.npmjs.com/package/hindsight-lang)), a VS Code extension and an MCP server that AI agents can drive.
- **Built [maggi-cl](https://github.com/Ajaypranav25/maggi-cl)**, memory and context economy for coding agents: it turns Claude Code transcripts into a searchable local index and cuts long command output by ~97% before it reaches the model.
- **Building [LIEFS](https://github.com/Ajaypranav25/LIEFS)**, an LLM inference engine in raw PyTorch (KV cache → continuous batching → paged attention → INT8) that benchmarks your hardware.
- **Contributing to open source**: 6 merged PRs to [AiDEX](https://github.com/Astraive/AiDEX), a Rust + Tauri desktop app.
- **Looking for a remote internship** in backend, AI/LLM systems or developer tools, part-time now or full-time for summer 2027. [Email me](mailto:ajaypranav25@gmail.com).

```ts
const ajay = {
  studying:   "B.Tech CSE @ VIT Vellore (2025 – 2029)",
  focus:      ["LLM systems", "developer tools", "languages & debuggers", "AI-native apps"],
  languages:  ["Python", "TypeScript", "SQL", "C++", "Rust"],
  principle:  "Ship it tested, released and documented, not just demoed.",
  askMeAbout: ["time-travel debugging", "inference internals", "MCP & agent tooling"],
};
```

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### [Hindsight](https://github.com/Ajaypranav25/Hindsight) &nbsp;<a href="https://ajaypranav25.github.io/Hindsight/"><img src="https://img.shields.io/badge/download-22c55e?style=flat-square&logo=github&logoColor=white" alt="download" /></a> <a href="https://www.npmjs.com/package/hindsight-lang"><img src="https://img.shields.io/npm/v/hindsight-lang?style=flat-square&label=npm" alt="npm" /></a>
**A tiny language with a time machine built in**

A bytecode VM that records its own execution. Step in, over and out *in both directions*, ask where any value came from, fork the past with a what-if, or let the bug finder name the faulty function. Rebuilding any step takes under 1 ms. ~3,900 tests, released by CI to npm, GitHub Releases and the VS Code Marketplace.

<code>TypeScript</code> <code>Compiler</code> <code>Bytecode VM</code> <code>Electron</code> <code>MCP</code>

</td>
<td width="50%" valign="top">

### [maggi-cl](https://github.com/Ajaypranav25/maggi-cl)
**Memory and context economy for coding agents**

Mines Claude Code transcripts into a local index, so a new session can ask what fixed this error last time. `maggi-cl run` turns 178k tokens of command output into 6k, and `outline` maps a 2,000-line file in ~200 tokens. Ships as a Claude Code plugin and as release binaries for every OS.

<code>TypeScript</code> <code>Bun</code> <code>SQLite</code> <code>Claude Code plugin</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [LIEFS](https://github.com/Ajaypranav25/LIEFS)
**An LLM inference engine and hardware benchmark, built from scratch**

Load any Hugging Face model and compare five inference engines side by side. Each run profiles your CPU/GPU, measures achieved memory bandwidth, and gives the machine a performance-tier score.

<code>PyTorch</code> <code>Paged Attention</code> <code>INT8</code> <code>FastAPI</code> <code>React</code>

</td>
<td width="50%" valign="top">

### [WALL-E & EVE's Signal](https://github.com/Ajaypranav25/WALL-E-and-EVE-s-Signal) &nbsp;<a href="https://wall-e-and-eve-s-signal.vercel.app"><img src="https://img.shields.io/badge/live-22c55e?style=flat-square&logo=vercel&logoColor=white" alt="live" /></a>
**An autonomous agent that reasons under uncertainty**

Keeps a Bayesian belief over a hidden target, plans against a limited battery, and can hand strategy to Claude. Every mission replays in a React visualizer with a belief heatmap. 98 tests, ~97% coverage.

<code>Python</code> <code>FastAPI</code> <code>Bayesian inference</code> <code>Claude</code> <code>React</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Driftwatch](https://github.com/Ajaypranav25/Website-Change-Detector)
**Website change detection that ignores the noise**

Renders pages in headless Chromium, masks timestamps, ads and tokens, and confirms every change with a second render. Alerts go to email, Telegram or Discord. A URL watched by 200 users is fetched only once.

<code>Next.js 15</code> <code>BullMQ</code> <code>Redis</code> <code>Playwright</code> <code>PostgreSQL</code>

</td>
<td width="50%" valign="top">

### [Origins](https://github.com/Ajaypranav25/BIGBANG) &nbsp;<a href="https://bigbang-hazel.vercel.app"><img src="https://img.shields.io/badge/live-22c55e?style=flat-square&logo=vercel&logoColor=white" alt="live" /></a>
**13.8 billion years as one scrollable 3D timeline**

From the Big Bang to 2026 in 19 chapters: procedural GLSL shaders, Blender-built creatures and a WebGL liquid-glass interface, scroll-driven with a full 360° camera.

<code>React Three Fiber</code> <code>GLSL</code> <code>Blender</code> <code>Vite</code>

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [thaniththuvam](https://github.com/Ajaypranav25/thaniththuvam) · [live](https://thaniththuvam.vercel.app) | Scores how unique a project idea is against existing GitHub projects and plans how to stand out | Next.js 16 · Gemini · GitHub API |
| [Index](https://github.com/Ajaypranav25/ai-file-classifier) | Private semantic search over your screenshots and downloads; nothing leaves your machine | CLIP · LanceDB · OCR · FastAPI |
| [OrdinaryMatter](https://github.com/Ajaypranav25/Ordinarymatter) | Monitor and steer AI coding sessions from your phone | Node.js · WebSockets · Expo · Cloudflare |
| [ProgressIQ](https://github.com/Ajaypranav25/progressiq) | Diabetic retinopathy grading with Grad-CAM evidence heatmaps | PyTorch · ResNet-50 · FastAPI |
| [SKIP.EXE](https://github.com/Ajaypranav25/skip-exe) · [live](https://skip-exe.vercel.app/) | Attendance planner for VIT's VTOP portal: plan skips and see projected attendance update live | JavaScript · Supabase |
| [Digital Twin Warehouse](https://github.com/Ajaypranav25/DIGITAL-TWIN-WAREHOUSE-MANAGEMENT) · [live](https://digital-twin-warehouse-management.vercel.app) | Live warehouse twin on a 15-table 3NF PostgreSQL schema, with trigger-based anomaly alerts and time-travel snapshots | PostgreSQL · PL/pgSQL |
| [VIT Cab Share](https://github.com/Ajaypranav25/vitcabshare) · [live](https://vitcabshare.vercel.app) | Ride sharing for VIT students, with OAuth restricted to campus emails and double-booking prevention | Flask · SQLAlchemy · OAuth 2.0 |
| [TaskMarket](https://github.com/Ajaypranav25/TaskMarket) | Task marketplace where an LLM grades the submitted work | Django · DRF · Claude API |
| [AlgoTrader](https://github.com/Ajaypranav25/algotrader) | Intraday trading system with Gemini signals, a risk engine with a kill switch, and a live WebSocket dashboard | FastAPI · React · WebSockets |

</details>

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,cpp,rust,pytorch,fastapi,django,flask,nodejs,bun&perline=11" alt="Languages and backend" />
<br/><br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,electron,threejs,tailwind,postgres,redis,prisma,supabase,sqlite,docker,githubactions,vercel,git,linux&perline=16" alt="Frontend, data and infrastructure" />

</div>

## Activity

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=Ajaypranav25&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=7c3aed&text_color=c9d1d9&ring_color=7c3aed" alt="GitHub stats" height="170" />
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Ajaypranav25&layout=compact&langs_count=8&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9" alt="Top languages" height="170" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ajaypranav25/Ajaypranav25/output/snake-green-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ajaypranav25/Ajaypranav25/output/snake-green-light.svg" />
  <img src="https://raw.githubusercontent.com/Ajaypranav25/Ajaypranav25/output/snake-green-dark.svg" alt="Contribution snake" width="100%" />
</picture>

</div>

<div align="center">

**Hiring a remote intern, or building something interesting? I'd love to hear about it.** &nbsp;[Say hello →](mailto:ajaypranav25@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,45:3730a3,100:0f172a&height=110&section=footer" width="100%" alt="" />

</div>
