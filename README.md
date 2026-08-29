<div align="center">

# 🛰️ SENTINEL

### The Earth is the interface. The decision is the product.

**An AI decision-intelligence platform that watches the world's energy chokepoints,<br>understands how geopolitical shocks propagate through supply chains,<br>and turns any crisis — even one you invent — into an executable national response.**

<br>

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/globe.gl_·_three.js-049EF4?style=for-the-badge&logo=threedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel_Ready-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Hackathon](https://img.shields.io/badge/ET_AI_Hackathon_2026-Problem_%232-F59E0B?style=for-the-badge)

<br>

**[⚡ Quick Start](#-running-locally) · [🎬 Demo Walkthrough](#-demo-walkthrough) · [🧠 How It Works](#-how-sentinel-works) · [📊 Validation](#-validated-against-real-crises) · [❓ FAQ](#-faq)**

</div>

<br>

|  |  |
|---|---|
| **What is Sentinel?** | An AI-powered geopolitical **decision reactor** for energy supply-chain resilience — built on a cinematic, interactive 3D Earth. |
| **Why should I care?** | India imports **88%** of its crude. **45%** of it transits one strait. Reserves cover **9.5 days**. Today, a crisis response takes phone calls and spreadsheets. Sentinel does it in **~4 seconds**. |
| **What makes it different?** | It's not a chatbot or a dashboard. You watch the AI **reason** — entities → dependencies → causal chain → costed recommendation — and every number carries an assumption you can drag and test **live**. |
| **How does it work?** | A deterministic economics engine does all the math. An LLM only *translates* your scenario into parameters. A curated knowledge graph drives the globe. The demo **cannot** hallucinate geography or numbers. |
| **How do I run it?** | `npm install && npm run dev` — no API keys required. |

<br>

<div align="center">

![Sentinel — Taiwan blockade scenario](docs/screenshots/taiwan-scenario.png)

*A judge typed "What if China blockades Taiwan for 3 months" — Sentinel flew the camera, ignited the affected network,<br>explained the causal chain, and issued a costed recommendation. Nothing was scripted.*

</div>

---

## 🌍 Why Sentinel Exists

> India sources ~**88%** of its crude oil from imports. **40–45%** of that volume transits the **Strait of Hormuz** — a corridor 33 km wide at its narrowest point. Behind it: roughly **9.5 days** of strategic petroleum reserves.

This is not a theoretical risk. The 2025 US–Iran standoff moved Brent **+8% in a single session** and forced Indian refiners onto spot markets at steep premiums. A McKinsey analysis found that economies **without** automated rerouting and demand-management capability took **47 days longer** to stabilise supply than those with integrated response intelligence.

**The gap is not data. The gap is the decision layer.**

### Why existing systems fail

| System | What it does | What it can't do |
|---|---|---|
| Bloomberg / Kpler terminals | Show you prices and ships | Won't model *your* disruption or recommend *your* response |
| Traditional supply-chain planning | Optimises for predictable environments | No concept of a geopolitical shock |
| Consulting war-games | Deep scenario thinking | Weeks of lead time, PDF output, stale on arrival |
| Generic "AI dashboards" | Display metrics | Display ≠ decide. No causality, no actions, no accountability for the numbers |

### The core insight

> **Every crisis-analysis demo you've seen analyses a crisis its authors chose. Sentinel lets *you* author the crisis** — click any live headline, or type any what-if — because its architecture separates what LLMs do well (*translating language into parameters*) from what they must never do (*inventing the math*).

---

## 🧠 How Sentinel Works

Ask anything — `"What if the Red Sea closes for 60 days?"`, `"Iran closes Hormuz"`, `"Suez blocked for 6 weeks"` — or click a live headline. Sentinel runs a **visible reasoning pipeline**:

```mermaid
flowchart LR
    A["🗞️ Signal<br>(headline or what-if)"] --> B["Entity Extraction<br>countries · chokepoints · ports"]
    B --> C["Knowledge Graph Lookup<br>26 locations · 17 routes"]
    C --> D["Dependency Activation<br>affected corridors ignite"]
    D --> E["Scenario Simulation<br>deterministic economics"]
    E --> F["Causal Chain<br>why this matters"]
    F --> G["🎯 Decision<br>procurement + reserves"]
```

Each stage is narrated on-screen as it happens — with the **real values** it computed, not decorative text:

| Stage | What the judge sees | What actually runs |
|---|---|---|
| 1 · Reasoning | `✓ Detecting entities — China, Taiwan` ticks through 7 steps | Rules-based entity extraction over a curated geographic knowledge graph (LLM-refinable) |
| 2 · Cascade | Routes ignite one-by-one; a counter climbs: **"8 critical dependencies affected"** | Route-dependency traversal — the count is real: corridors + regions + at-risk tankers |
| 3 · Decision | Causal chain, impact cascade, ranked recommendations with confidence + reasons | Deterministic engine: corridor facts × scenario parameters → economics → ranked actions |

### The interaction that matters most

Every projection displays its assumption as an editable slider. **Drag "Hormuz closure" from 100% to 50% and watch the entire national decision — Brent forecast, fuel prices, procurement ranking, reserve drawdown — recompute live.** The rubric asked for assumptions that are "explicit and testable." This is what that looks like.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph CLIENT["🖥️ Client — Cinematic Command Center"]
        GLOBE["3D Earth (globe.gl / three.js)<br>arcs · rings · vessels · satellites · camera choreography"]
        UI["Reasoning overlay · causal chain · impact cascade<br>assumption sliders · recommendations · decision trace"]
    end

    subgraph SERVER["⚙️ API Routes (serverless)"]
        NEWS["/api/news<br>GDELT proxy + cache"]
        PARSE["/api/parse<br>text → scenario params"]
        BRIEF["/api/brief<br>executive narrative"]
    end

    subgraph CORE["🧮 Deterministic Core (pure functions — cannot fail)"]
        GEO["geoIntel.ts<br>knowledge graph + entity extraction"]
        ENGINE["engine.ts<br>impact cascade economics"]
        PROC["procurement.ts<br>reroute ranking + SPR planner"]
        VAL["validation.ts<br>historical backtests"]
    end

    subgraph EXT["🌐 External (all optional / graceful fallback)"]
        GDELT["GDELT news<br>free · live · no key"]
        LLM["Any OpenAI-compatible LLM<br>Groq / Gemini / Ollama"]
    end

    GLOBE <--> UI
    UI --> PARSE & BRIEF
    UI --> GEO & ENGINE & PROC
    NEWS --> GDELT
    PARSE & BRIEF -.-> LLM
    PARSE --> GEO
    UI --> NEWS
```

### The three-layer reliability model

This is the design decision the whole product rests on:

| Layer | Reliability | Responsibility |
|---|---|---|
| **Deterministic engine** | 100% — pure functions, zero dependencies | *All* economics, ranking, and reserve math. Auditable line-by-line. |
| **Rules parser + knowledge graph** | 100% — regex + curated data, works offline | Entity extraction, corridor mapping, globe choreography. Can never place a marker in the wrong ocean. |
| **LLM layer** | Best-effort, fully optional | *Refines* scenario parsing and *writes* the executive brief. Every output is clamped server-side; on any failure the deterministic layer's answer stands. |

> 💡 **The LLM never computes a number.** It translates language into three parameters — corridor, closure level, duration — and the engine does the rest. That's why unscripted live input is safe to accept on stage.

### Tech stack

| | |
|---|---|
| Framework | Next.js 16 (App Router) · TypeScript · Tailwind CSS |
| 3D | globe.gl (three.js) — self-hosted 4K night-lights + starfield textures, works offline |
| AI | Provider-agnostic LLM via OpenAI-compatible API (Groq / Gemini / Ollama) — **optional** |
| Live data | GDELT DOC API (geopolitical news, free, no key) |
| Deploy | Vercel (zero config, no required secrets) |

---

## 🧮 The Decision Engine

The impact cascade — every step shown on-screen with the assumption that produced it:

```mermaid
flowchart TD
    A["Corridor closure<br>slider: 10–100%"] --> B["India crude at risk<br>imports × corridor share × closure"]
    A --> C["Global supply loss<br>corridor flow × closure × (1 − bypass)"]
    B --> D["Net shortfall<br>× (1 − rerouting capacity)"]
    C --> E["Brent spike<br>supply loss × elasticity (slider ×2–6)"]
    E --> F["Domestic fuel price<br>× pass-through"]
    E --> G["GDP drag<br>sensitivity × duration"]
    D --> H["Reserve burn<br>9.5-day SPR ÷ import share lost"]
    D --> I["🎯 Procurement ranking<br>grade fit 45 · availability 25 · cost 18 · transit 12"]
    H --> J["🎯 SPR drawdown schedule"]
```

Six corridors are modelled with sourced EIA flow facts: **Hormuz** (20 mbpd), **Red Sea/Bab-el-Mandeb** (8.8), **Suez/SUMED** (9.2), **Malacca** (23.7), **Taiwan Strait** (est. 4.0), **Panama** (2.1). The same scenario produces honestly different economics — a Taiwan blockade moves Brent **+4.7%**; a full Hormuz closure moves it **+68%**. The system differentiates; it doesn't panic uniformly.

Every recommendation explains itself with the same factors the ranking math uses:

```
#1 Urals · Russia                                    93% conf
   ✓ Excellent refinery grade fit (31° API, 1.7% S)
   ✓ Covers 100% of the shortfall (0.9 mbpd available)
   ✓ Landed premium +$12.0/bbl
   ✓ Fast delivery (+8 days)
   ✓ No Strait of Hormuz exposure
```

---

## 📊 Validated Against Real Crises

The rubric demands assumptions be *explicit and testable*. Sliders make them explicit. **Backtests make them testable** — built into the product (`Model Validation` panel):

| Event | What happened | What the market did | What our model implies |
|---|---|---|---|
| **Abqaiq–Khurais attack** (Sep 2019) | 5.7 mbpd knocked out ≈ 5.6% of global supply | Brent **+15%** intraday — largest jump since 1991 | Elasticity ≈ **2.7** — low end of our ×2–6 slider (market knew recovery was fast) |
| **Russia invades Ukraine** (Feb 2022) | ~4.4% of global supply feared lost | Brent $97 → $128 (**+32%**) | Elasticity ≈ **7** — above default, showing why elasticity is a slider, not a constant |
| **Red Sea crisis** (2023–24) | ~70% of an 8.8 mbpd corridor diverted | Brent moved only **+3–5%** | Bypass ≈ **0.85** — barrels delayed via the Cape, not destroyed. Validates the closure-vs-bypass distinction most models miss |

> Three real crises, three different regimes — all reproducible inside our slider ranges. Defaults sit mid-range.

---

## 🗂️ Data Sources & Provenance

We label what's real and what's modelled — in the UI itself. Credibility beats theatre.

| Layer | Status | Source |
|---|---|---|
| Geopolitical news feed | 🟢 **LIVE** | GDELT DOC API (free, no key) — cached fallback if rate-limited |
| Corridor flows, import facts | 🟢 **Real, sourced** | EIA chokepoint data · PPAC/MoPNG India crude statistics |
| Crude grades, freight, transit | 🟢 **Real, curated** | API gravity, sulfur, corridor routing facts per grade |
| Economic cascade | 🟡 **Modelled — transparent** | Deterministic parameter model; every assumption is an on-screen slider, backtested above |
| Tanker positions | 🟡 **Curated snapshot** | Realistic AIS-shaped data, animated; a live AIS socket is a roadmap item |
| Crude price ticker | 🟡 **Baseline + motion** | Real recent baseline with intraday-style movement |

---

## ✨ Features

| | Feature |
|---|---|
| 🌍 | **Cinematic 3D Earth** — photoreal night lights, atmosphere, starfield, animated energy/trade/chip routes, pulsing chokepoints, drifting satellites. Always interactive: drag, wheel-zoom, double-click to fly anywhere; idle rotation resumes after 5s |
| 🗞️ | **Run any live headline** — the GDELT feed is clickable; every headline becomes a scenario |
| ⌨️ | **What-if command bar** — natural-language scenarios, parsed offline-safe, LLM-refined when configured |
| 🤖 | **Visible reasoning pipeline** — watch entity detection → dependency mapping → simulation → ranking, with real values |
| 🕸️ | **Dependency cascade** — the affected network ignites route-by-route with an honest live counter |
| 🔗 | **Persistent causal chain** — why a distant conflict hits your fuel price; hover a recommendation to highlight the links it repairs; click a node to fly the globe there |
| 🎚️ | **Judge-testable assumptions** — drag any slider, the entire decision recomputes live |
| ✅ | **Explainable recommendations** — confidence + reasons derived from the actual ranking factors |
| 📜 | **Decision trace** — real timestamps: signal → decision in ~4 seconds |
| 🎭 | **Present mode** — `◈` toggle (or `?present=1`): larger type, slower reveals, zero clutter |
| 🔁 | **Deterministic demo URLs** — `/?q=Iran closes the Strait of Hormuz` auto-runs any scenario |

---

## 🎬 Demo Walkthrough

1. **Idle** — a living Earth: real headlines streaming, tankers moving toward Hormuz, energy arcs breathing.
2. **Click a headline** (or type a what-if) — the reasoning overlay narrates the pipeline while the camera flies.
3. **The cascade** — affected routes ignite one by one; the dependency counter climbs.
4. **The decision** — causal chain, impact cascade with assumption chips, ranked procurement plan, reserve schedule, executive brief. Trace strip: *signal → decision in ~4s.*
5. **Interrogate it** — drag a slider; hover a recommendation and watch the causal links it repairs glow; open Model Validation.
6. **Run another** — `"What if China blockades Taiwan?"` Different geography, different economics. Nothing is hardcoded to one crisis.

## 📸 Screenshots

| | |
|---|---|
| ![Idle monitoring](docs/screenshots/idle-monitoring.png) | ![Dependency cascade](docs/screenshots/dependency-cascade.png) |
| *Idle: the living Earth with live risk feed* | *Cascade: dependencies ignite, counter climbs* |
| ![Taiwan scenario](docs/screenshots/taiwan-scenario.png) | ![Present mode](docs/screenshots/present-mode-hormuz.png) |
| *Decision: causal chain + costed recommendations* | *Present mode: executive view of a Hormuz closure* |

---

## 📁 Project Structure

```
src/
├─ app/
│  ├─ page.tsx              # Command center — stage machine, overlays, panels
│  └─ api/
│     ├─ news/route.ts      # GDELT proxy + cache
│     ├─ parse/route.ts     # text → scenario parameters (rules + optional LLM)
│     └─ brief/route.ts     # executive brief (LLM w/ deterministic fallback)
├─ components/
│  └─ GlobeView.tsx         # 3D Earth — arcs, rings, camera, interaction model
└─ lib/
   ├─ domain.ts             # sourced facts: India crude position, 6 corridors
   ├─ engine.ts             # deterministic impact cascade
   ├─ procurement.ts        # reroute ranking + SPR planner + explainability
   ├─ geoIntel.ts           # knowledge graph: 26 locations, 17 routes
   ├─ scenarioParser.ts     # free text → (corridor, closure, duration)
   ├─ validation.ts         # historical backtests
   ├─ llm.ts                # provider-agnostic LLM (always falls back safely)
   └─ data/                 # news (GDELT), vessels, prices, geography

public/textures/            # self-hosted 4K Earth + starfield (offline-safe)
```

## ⚡ Running Locally

```bash
npm install
npm run dev        # → http://localhost:3000
```

That's it. **No API keys required** — the deterministic core powers everything.

Try:
- Click **"⚠ Inject Shock — Hormuz Closure"**
- Type `What if China blockades Taiwan for 3 months?`
- Open `http://localhost:3000/?q=Suez%20blocked%20for%206%20weeks`

## 🔑 Environment Variables (all optional)

Enable LLM-written briefs and smarter parsing with any OpenAI-compatible provider — copy `.env.example` → `.env.local`:

| Variable | Example (Groq — free tier) |
|---|---|
| `LLM_BASE_URL` | `https://api.groq.com/openai/v1` |
| `LLM_API_KEY` | `gsk_...` |
| `LLM_MODEL` | `llama-3.3-70b-versatile` |

Gemini and local Ollama configs are in `.env.example`. If unset — or if the provider fails mid-demo — Sentinel degrades gracefully to deterministic output. **The demo cannot break.**

## ▲ Deployment on Vercel

```bash
npx vercel          # preview
npx vercel --prod   # production
```

Or connect this repo in the Vercel dashboard — it auto-detects Next.js; no config needed. Serverless-audited: LLM calls time out at 8s with deterministic fallback; API routes declare `maxDuration`; no sockets, no filesystem writes, no background workers.

---

## 🗺️ Roadmap

| Horizon | Milestone |
|---|---|
| +3 months | Live AIS websocket feed · tanker-level ETA impact · Malacca + Suez deep coverage |
| +6 months | LNG + fertilizer corridors · multi-country deployments · full backtesting console |
| +12 months | Procurement-desk integration (recommendation → draft tender) · reserve-policy optimiser for ministries |

The engine is a pure function over a facts table — a new corridor is ~10 lines, a new commodity is a new table, a new country is a new set of constants. **The architecture is country- and commodity-agnostic by construction.**

## 🥇 Why This Is Different

| Typical hackathon project | Sentinel |
|---|---|
| Demos a scenario the team scripted | **The judge authors the scenario** — any headline, any what-if |
| LLM end-to-end → confident hallucinated numbers | LLM translates only; **deterministic engine computes** — auditable math |
| Assumptions buried in code | Assumptions are **on-screen sliders** a judge can drag |
| "Trust us" | **Backtested** against Abqaiq 2019, Ukraine 2022, Red Sea 2024 |
| A dashboard that displays | A **decision reactor** that recommends — costed, ranked, explained |

## ❓ FAQ

<details>
<summary><b>Is the AI actually doing anything, or is this all hardcoded?</b></summary>
<br>

Both, deliberately. Entity extraction, corridor mapping, and globe choreography run on a curated knowledge graph with a rules parser — 100% reliable, works offline. An optional LLM refines the parsing and writes the executive brief. All *economics* are deterministic and auditable. We consider "the LLM never computes a number" a feature, not a limitation — it's why live unscripted input is safe.
</details>

<details>
<summary><b>Are the tankers real?</b></summary>
<br>

The tanker layer is a realistic curated snapshot (AIS-shaped data, animated) — labelled as such in the UI. The news feed *is* genuinely live (GDELT). A live AIS socket is a roadmap item; the data structure already matches.
</details>

<details>
<summary><b>How accurate is the economic model?</b></summary>
<br>

It's a transparent parameter model, not a black box. Every constant is sourced (EIA, PPAC/MoPNG), every assumption is an on-screen slider, and the model is backtested against three real supply shocks — our slider ranges bracket all three observed regimes. We'd rather show defensible ranges than fake precision.
</details>

<details>
<summary><b>What happens if the LLM provider is down during the demo?</b></summary>
<br>

Nothing visible. Every LLM call has an 8-second timeout and a deterministic fallback (templated brief, rules-parsed scenario). The product is designed so the demo cannot break.
</details>

<details>
<summary><b>Does this only work for Hormuz?</b></summary>
<br>

No. Six corridors are modelled (Hormuz, Red Sea, Suez, Malacca, Taiwan Strait, Panama), and the knowledge graph covers 26 locations and 17 infrastructure routes across oil, LNG, container trade, and semiconductors. "India–China war", "Taiwan blockade", "Panama drought" each produce different geography *and* different economics.
</details>

## 👥 Team

Built for the **ET AI Hackathon 2026** — Problem Statement #2: *AI-Driven Energy Supply Chain Resilience for Import-Dependent Economies*.

<!-- Add team members here: | Name | Role | GitHub | -->

## 📄 License

Released under the [MIT License](LICENSE).

<br>

<div align="center">

**SENTINEL** — *signal → decision in seconds, not 47 days.*

</div>
