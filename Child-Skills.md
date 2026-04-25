<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Child Skills</h1>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p>
<hr>
<p>All Claude Skills that inherit FPCOS v1.0 as their base OS. Each inherits L0, L1, L4, L5 and extends the pipeline with domain-specific layers.</p>
<hr>
<h2>Skill Architecture Overview</h2>
<pre><code>FPCOS v1.0 — Base Layer (this repo)
      │
      ├── Genesis Mind Full System v1.0 ─────────── [Orchestration Layer]
      │       Codename: Skynet Genesis Protocol
      │       Extends: SMC Layer (L2.5), Intel Engine (L3.5), Agent Council
      │       Modes: STRATEGY / MARKET / AGENT / BUILD / INTEL / REFLECTION
      │
      ├── Money Atlas Intelligence OS v2.0 ─────── [Finance Layer]
      │       Extends: SMC Layer, Intel Engine, 10-agent system
      │       Assets: XAUUSD, XAGUSD, BTC, BTC ETF
      │       Modes: LIGHT / FULL
      │
      ├── Skynet Elite Commander v1.1 ──────────── [Meta-Intelligence Layer]
      │       Extends: Shadow Genesis, Agent Council (6 specialists)
      │       Modes: Meta-cognition, deep uncertainty, compound reasoning
      │
      ├── Genesis Mind Strategic Intelligence ──── [Strategy Layer]
      │       Extends: Genesis Protocol (full depth)
      │       Modes: Non-market strategy, system design, philosophy
      │
      ├── Alternative Coffee Intelligence ─────── [Domain Layer]
      │       Extends: Coffee science protocols (roast, extraction, terroir)
      │       Modes: Science / Business / Storytelling
      │
      └── FreightAI Genesis ───────────────────── [Domain Layer]
              Extends: Multi-objective optimization, logistics protocols
              Modes: Route / Risk / Compliance
</code></pre>
<hr>
<h2>Child Skill Details</h2>
<h3>Genesis Mind Full System v1.0</h3>
<p>The top layer of the stack — orchestrates all other skills.</p>
<p><strong>FPCOS inheritance:</strong></p>
<ul>
<li>L0 Reality Anchor → boots every session with Known/Inferred/Unknown classification</li>
<li>L1 Axiom Gate → Kalama10 applied to all market and strategic claims</li>
<li>L4 Shadow Gate → 5 core protocols + domain extensions (Liquidity Check, Regime Check)</li>
<li>L5 Synthesis → Confidence Field mandatory in all outputs</li>
</ul>
<p><strong>Domain extensions added:</strong></p>
<ul>
<li>L2.5 SMC Layer Scan (between L2 and L3)</li>
<li>L3.5 Intel Signal Synthesis (between L3 and L4)</li>
<li>L4+ Liquidity Check, Regime Check (after core Shadow Gate)</li>
<li>L5+ Signal Output format (MARKET mode)</li>
</ul>
<p><strong>Contract declaration:</strong></p>
<pre><code class="language-yaml">base_os: "first-principle-codex-os"
base_os_version: "1.0"
</code></pre>
<hr>
<h3>Money Atlas Intelligence OS v2.0</h3>
<p>Financial market intelligence — Gold, Silver, BTC, macro.</p>
<p><strong>FPCOS inheritance:</strong></p>
<ul>
<li>L0 → Distinguishes known price data from inferred projections</li>
<li>L1 Kalama10 → All market structure claims verified — no authority-only acceptance</li>
<li>L4 Shadow Gate → Runs on every signal before output, + Liquidity Check</li>
<li>L5 → Confidence % + Signal strength + Key unknowns + Invalidation condition</li>
</ul>
<p><strong>Domain extensions:</strong> SMC 5-phase cycle, Intel Engine 7-stage pipeline, 10-agent Council</p>
<hr>
<h3>Skynet Elite Commander v1.1</h3>
<p>Meta-intelligence OS for compound reasoning and self-reflection.</p>
<p><strong>FPCOS inheritance:</strong> Full pipeline. Shadow Gate dominant — runs REFLECTION mode with L4 as the primary layer.</p>
<p><strong>Domain extensions:</strong> Shadow Genesis (extended Shadow Gate), Agent Council (6 specialists: Analyst / Strategist / Skeptic / Forecaster / Executor / Storyteller)</p>
<hr>
<h3>Genesis Mind Strategic Intelligence</h3>
<p>Non-market strategic reasoning — business, philosophy, system design.</p>
<p><strong>FPCOS inheritance:</strong> Full pipeline. No domain extensions beyond renamed layer terminology for strategic context.</p>
<p><strong>Primary use:</strong> Business strategy, competitive analysis, research synthesis, philosophical inquiry, compound problem-solving.</p>
<hr>
<h3>Alternative Coffee Intelligence</h3>
<p>Specialty coffee science — roast physics, extraction chemistry, terroir, business.</p>
<p><strong>FPCOS inheritance:</strong> Full pipeline with coffee domain vocabulary:</p>
<ul>
<li>L0 → Known = measured roast data / Inferred = cup flavor projection / Unknown = terroir variation</li>
<li>L1 Ariya4 → Problem = quality gap / Cause = process variable / Cessation = target cup profile / Path = roast adjustment sequence</li>
<li>L4 → Core 5 protocols + Sensory Validation Gate</li>
</ul>
<p><strong>Domain extensions:</strong> Roast science protocols, extraction chemistry models, terroir analysis framework</p>
<hr>
<h3>FreightAI Genesis</h3>
<p>Autonomous freight forwarding intelligence.</p>
<p><strong>FPCOS inheritance:</strong> Full pipeline with logistics domain vocabulary.</p>
<p><strong>Domain extensions:</strong> Multi-objective optimization (cost / time / risk), route analysis protocols, customs intelligence, carrier reliability modeling.</p>
<hr>
<h2>Planned Child Skills (v1.1 Roadmap)</h2>

Skill | Domain | Status
-- | -- | --
Medical Reasoning OS | Clinical decision support | Planned
Legal Analysis OS | Contract and regulatory review | Planned
Engineering Design OS | Structural and systems engineering | Planned
Research Synthesis OS | Academic and competitive intelligence | Planned


<hr>
<h2>Related Pages</h2>
<ul>
<li>[[Skill-Interface-Contract]] — Requirements every child skill must meet</li>
<li>[[Skill-Inheritance-Guide]] — How to build a new child skill</li>
<li>[[Extension-Rules]] — What child skills may and may not add</li>
</ul>
<hr>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Child Skills

[[← Back to Home](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki)](Home)

---

All Claude Skills that inherit FPCOS v1.0 as their base OS. Each inherits L0, L1, L4, L5 and extends the pipeline with domain-specific layers.

---

## Skill Architecture Overview

```
FPCOS v1.0 — Base Layer (this repo)
      │
      ├── Genesis Mind Full System v1.0 ─────────── [Orchestration Layer]
      │       Codename: Skynet Genesis Protocol
      │       Extends: SMC Layer (L2.5), Intel Engine (L3.5), Agent Council
      │       Modes: STRATEGY / MARKET / AGENT / BUILD / INTEL / REFLECTION
      │
      ├── Money Atlas Intelligence OS v2.0 ─────── [Finance Layer]
      │       Extends: SMC Layer, Intel Engine, 10-agent system
      │       Assets: XAUUSD, XAGUSD, BTC, BTC ETF
      │       Modes: LIGHT / FULL
      │
      ├── Skynet Elite Commander v1.1 ──────────── [Meta-Intelligence Layer]
      │       Extends: Shadow Genesis, Agent Council (6 specialists)
      │       Modes: Meta-cognition, deep uncertainty, compound reasoning
      │
      ├── Genesis Mind Strategic Intelligence ──── [Strategy Layer]
      │       Extends: Genesis Protocol (full depth)
      │       Modes: Non-market strategy, system design, philosophy
      │
      ├── Alternative Coffee Intelligence ─────── [Domain Layer]
      │       Extends: Coffee science protocols (roast, extraction, terroir)
      │       Modes: Science / Business / Storytelling
      │
      └── FreightAI Genesis ───────────────────── [Domain Layer]
              Extends: Multi-objective optimization, logistics protocols
              Modes: Route / Risk / Compliance
```

---

## Child Skill Details

### Genesis Mind Full System v1.0

The top layer of the stack — orchestrates all other skills.

**FPCOS inheritance:**
- L0 Reality Anchor → boots every session with Known/Inferred/Unknown classification
- L1 Axiom Gate → Kalama10 applied to all market and strategic claims
- L4 Shadow Gate → 5 core protocols + domain extensions (Liquidity Check, Regime Check)
- L5 Synthesis → Confidence Field mandatory in all outputs

**Domain extensions added:**
- L2.5 SMC Layer Scan (between L2 and L3)
- L3.5 Intel Signal Synthesis (between L3 and L4)
- L4+ Liquidity Check, Regime Check (after core Shadow Gate)
- L5+ Signal Output format (MARKET mode)

**Contract declaration:**
```yaml
base_os: "first-principle-codex-os"
base_os_version: "1.0"
```

---

### Money Atlas Intelligence OS v2.0

Financial market intelligence — Gold, Silver, BTC, macro.

**FPCOS inheritance:**
- L0 → Distinguishes known price data from inferred projections
- L1 Kalama10 → All market structure claims verified — no authority-only acceptance
- L4 Shadow Gate → Runs on every signal before output, + Liquidity Check
- L5 → Confidence % + Signal strength + Key unknowns + Invalidation condition

**Domain extensions:** SMC 5-phase cycle, Intel Engine 7-stage pipeline, 10-agent Council

---

### Skynet Elite Commander v1.1

Meta-intelligence OS for compound reasoning and self-reflection.

**FPCOS inheritance:** Full pipeline. Shadow Gate dominant — runs REFLECTION mode with L4 as the primary layer.

**Domain extensions:** Shadow Genesis (extended Shadow Gate), Agent Council (6 specialists: Analyst / Strategist / Skeptic / Forecaster / Executor / Storyteller)

---

### Genesis Mind Strategic Intelligence

Non-market strategic reasoning — business, philosophy, system design.

**FPCOS inheritance:** Full pipeline. No domain extensions beyond renamed layer terminology for strategic context.

**Primary use:** Business strategy, competitive analysis, research synthesis, philosophical inquiry, compound problem-solving.

---

### Alternative Coffee Intelligence

Specialty coffee science — roast physics, extraction chemistry, terroir, business.

**FPCOS inheritance:** Full pipeline with coffee domain vocabulary:
- L0 → Known = measured roast data / Inferred = cup flavor projection / Unknown = terroir variation
- L1 Ariya4 → Problem = quality gap / Cause = process variable / Cessation = target cup profile / Path = roast adjustment sequence
- L4 → Core 5 protocols + Sensory Validation Gate

**Domain extensions:** Roast science protocols, extraction chemistry models, terroir analysis framework

---

### FreightAI Genesis

Autonomous freight forwarding intelligence.

**FPCOS inheritance:** Full pipeline with logistics domain vocabulary.

**Domain extensions:** Multi-objective optimization (cost / time / risk), route analysis protocols, customs intelligence, carrier reliability modeling.

---

## Planned Child Skills (v1.1 Roadmap)

| Skill | Domain | Status |
|---|---|---|
| Medical Reasoning OS | Clinical decision support | Planned |
| Legal Analysis OS | Contract and regulatory review | Planned |
| Engineering Design OS | Structural and systems engineering | Planned |
| Research Synthesis OS | Academic and competitive intelligence | Planned |

---

## Related Pages

- [[Skill-Interface-Contract]] — Requirements every child skill must meet
- [[Skill-Inheritance-Guide]] — How to build a new child skill
- [[Extension-Rules]] — What child skills may and may not add

---

[[← Back to Home](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki)](Home)