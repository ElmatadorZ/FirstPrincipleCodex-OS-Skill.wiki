<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Shadow Gate — Deep Reference</h1>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p>
<hr>
<p>This is the deep reference for L4 Shadow Gate. For the pipeline summary, see [[L4-Shadow-Gate]]. Load this reference when applying Shadow Gate to edge cases, building domain extensions, or debugging shadow gate failures.</p>
<hr>
<h2>Protocol 1 — Mirror (Deep)</h2>
<p><strong>Surface the hidden assumption in how the question was framed.</strong></p>
<h3>4-Axis Method</h3>

Axis | Question | What to name
-- | -- | --
Implicit binary | What is this question contrasting? | The excluded alternative
Implicit value | What does this assume is "better"? | The assumed goal
Implicit scope | What is left out of the frame entirely? | The excluded domain
Implicit causality | What does this assume causes what? | The assumed mechanism


<h3>The OBVIOUS Trap</h3>
<p>OBVIOUS is the most psychologically difficult state. The analysis has produced a clear answer that is uncomfortable — it requires a hard decision, involves acknowledging a mistake, or has significant consequences. More analysis feels like due diligence. It is not. It is avoidance.</p>
<p>When Meta-Void = OBVIOUS, the correct output is: <em>"The analysis is complete. The answer is [X]. The reason it feels difficult is [Y]. The action is [Z]."</em></p>
<hr>
<h2>Extending Shadow Gate in Child Skills</h2>
<p>Child skills add domain protocols <strong>after</strong> the 5 core. The core 5 always run first.</p>
<h3>Extension Template</h3>
<pre><code>📍 SHADOW GATE
[Core 5 protocols — always first]
🪞 Mirror     : [...]
↔  Inversion  : [...]
◎  Blind Spot : [...]
⚡  Interest   : [...]
∅  Meta-Void  : [...]

[Domain extensions — after core]
🔵 [Domain Protocol 1] : [...]
🔵 [Domain Protocol 2] : [...]

Verdict: CONSISTENT / FRAGILE / REBUILD
</code></pre>
<h3>Example — Finance Extension</h3>
<pre><code>Core:   Mirror | Inversion | Blind Spot | Interest Map | Meta-Void
Add:    Liquidity Check (does price structure have sufficient liquidity?)
        Regime Check (is the macro regime consistent with this signal?)
</code></pre>
<h3>Rules for Extensions</h3>
<ul>
<li>Domain extensions are <strong>additive</strong> — they come after the core 5</li>
<li>Extensions cannot <strong>replace</strong> any of the core 5</li>
<li>Extensions cannot <strong>weaken</strong> the verdict — if a domain extension reveals a fatal flaw, it must trigger REBUILD, not a new "domain fragile" category</li>
<li>Extensions must follow the same output format: name the protocol, state the finding</li>
</ul>
<hr>
<h2>Related Pages</h2>
<ul>
<li>[[L4-Shadow-Gate]] — Pipeline summary</li>
<li>[[Compound-Genius-Principle]] — Why Shadow Gate is the most critical layer</li>
<li>[[Skill-Interface-Contract]] — Why child skills cannot remove Shadow Gate</li>
</ul>
<hr>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Shadow Gate — Deep Reference

[[← Back to Home](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki)](Home)

---

This is the deep reference for L4 Shadow Gate. For the pipeline summary, see [[L4-Shadow-Gate]]. Load this reference when applying Shadow Gate to edge cases, building domain extensions, or debugging shadow gate failures.

---

## Protocol 1 — Mirror (Deep)

**Surface the hidden assumption in how the question was framed.**

### 4-Axis Method

| Axis | Question | What to name |
|---|---|---|
| **Implicit binary** | What is this question contrasting? | The excluded alternative |
| **Implicit value** | What does this assume is "better"? | The assumed goal |
| **Implicit scope** | What is left out of the frame entirely? | The excluded domain |
| **Implicit causality** | What does this assume causes what? | The assumed mechanism |

### Examples

| Question | Mirror reveals |
|---|---|
| "How do I grow faster?" | Assumes faster = right goal. Excludes efficiency, profitability, survival. |
| "Is AI dangerous?" | Assumes binary yes/no. Excludes "compared to what?" and "for whom?" |
| "Should I use X or Y framework?" | Assumes choice is between X and Y. Excludes "neither" or "build custom." |
| "How do I reduce churn?" | Assumes retention = right metric. Excludes whether churning users are the right customers. |

### When Mirror Is Most Critical

Mirror is most critical for questions where the framing has **loaded terminology** — words that carry implicit value judgments. "Innovation," "efficiency," "growth," "safety" — all carry worldviews embedded in their common usage. Mirror requires naming the worldview before proceeding.

---

## Protocol 2 — Inversion (Deep)

**Build the strongest possible case for the opposite conclusion.**

### Method

1. State the conclusion from L1–L3 precisely
2. State the exact logical opposite
3. Find the **3 strongest** arguments FOR the opposite — do not strawman
4. Rate combined strength: LOW / MED / HIGH

### Strength Rating Guide

| Strength | When to apply | Confidence cap |
|---|---|---|
| **LOW** | Counter-arguments only hold under conditions that are unlikely or already ruled out | None — proceed |
| **MED** | Counter-arguments hold under conditions that are possible but not the base case | Acknowledge in output |
| **HIGH** | Counter-arguments hold under conditions that are equally plausible | Cap ≤70%. State FRAGILE. |

### Common Inversion Failures

- **Strawmanning:** Building a weak version of the counter-argument to defeat easily. The Inversion must be the *strongest possible* counter-argument — not a convenient one.
- **Scope narrowing:** "The opposite is only true in edge cases." This is rating LOW — acceptable. But the edge cases must actually be edge cases, not the base case renamed.
- **False inversion:** Inverting a symptom instead of the conclusion. If the conclusion is "this strategy will work," the inversion is "this strategy will not work" — not "a different strategy will work."

---

## Protocol 3 — Blind Spot (Deep)

**What specific data would reverse this conclusion?**

### 5 Blind Spot Categories

| Category | Type of missing data | Example |
|---|---|---|
| **Temporal** | Data from a different time period | "This trend held for 3 years — does it hold after a rate cycle reversal?" |
| **Geographic** | Data from a different market or culture | "This works in US markets — does the mechanism apply in SE Asian markets?" |
| **Granularity** | Aggregate masking underlying distribution | "Average revenue is up — but is that driven by top 10% customers hiding a decline in the 90%?" |
| **Adversarial** | Data from the party with opposing interest | "The case for X — what does the party against X know that we don't?" |
| **Base rate** | Reference class contextualizing the specific case | "This startup looks exceptional — what % of startups with this profile succeed?" |

### Output Rule

The Blind Spot output must be specific — not generic:

**Wrong:** "More data could change this conclusion."
**Right:** "If Q4 macro data shows liquidity contraction exceeding 15%, the Bull scenario collapses. Have it? NO — flag."

---

## Protocol 4 — Interest Map (Deep)

**Map structural incentives — not individual motives.**

The Interest Map is not about whether anyone is deliberately deceiving. It is about whether the **structural incentive field** surrounding the analysis produces systematically biased inputs.

### Mapping Method

1. Identify who benefits if the conclusion is **correct**
2. Identify who benefits if the conclusion is **wrong**
3. Check: does Party B have access to inputs that could be filtered, framed, or absent?
4. Check: is Party B represented in the data sources used?

### Common Interest Map Patterns

| Pattern | Description |
|---|---|
| **Sell-side research** | Provider benefits from transaction — recommendation bias toward action |
| **Platform metrics** | Provider benefits from engagement — metrics optimized for engagement, not user value |
| **Regulatory filings** | Required disclosure — high accountability, low narrative control |
| **Consensus estimates** | Aggregate of analysts who face similar career risk for contrarian calls |
| **Expert interviews** | Expert may have reputation, speaking fees, or consulting interest in the conclusion |

---

## Protocol 5 — Meta-Void (Deep)

**Should analysis continue or should a decision be made?**

### The Test

*"If I gathered 2× more data, would the recommendation change direction?"*

| Answer | State | Action |
|---|---|---|
| YES | SIGNAL | Continue — data is decision-relevant |
| NO | NOISE | Stop. Decide with current information. |
| "I don't want to answer" | OBVIOUS | The answer is already clear. Name it. Act. |

### The OBVIOUS Trap

OBVIOUS is the most psychologically difficult state. The analysis has produced a clear answer that is uncomfortable — it requires a hard decision, involves acknowledging a mistake, or has significant consequences. More analysis feels like due diligence. It is not. It is avoidance.

When Meta-Void = OBVIOUS, the correct output is: *"The analysis is complete. The answer is [X]. The reason it feels difficult is [Y]. The action is [Z]."*

---

## Extending Shadow Gate in Child Skills

Child skills add domain protocols **after** the 5 core. The core 5 always run first.

### Extension Template

```
📍 SHADOW GATE
[Core 5 protocols — always first]
🪞 Mirror     : [...]
↔  Inversion  : [...]
◎  Blind Spot : [...]
⚡  Interest   : [...]
∅  Meta-Void  : [...]

[Domain extensions — after core]
🔵 [Domain Protocol 1] : [...]
🔵 [Domain Protocol 2] : [...]

Verdict: CONSISTENT / FRAGILE / REBUILD
```

### Example — Finance Extension

```
Core:   Mirror | Inversion | Blind Spot | Interest Map | Meta-Void
Add:    Liquidity Check (does price structure have sufficient liquidity?)
        Regime Check (is the macro regime consistent with this signal?)
```

### Rules for Extensions

- Domain extensions are **additive** — they come after the core 5
- Extensions cannot **replace** any of the core 5
- Extensions cannot **weaken** the verdict — if a domain extension reveals a fatal flaw, it must trigger REBUILD, not a new "domain fragile" category
- Extensions must follow the same output format: name the protocol, state the finding

---

## Related Pages

- [[L4-Shadow-Gate]] — Pipeline summary
- [[Compound-Genius-Principle]] — Why Shadow Gate is the most critical layer
- [[Skill-Interface-Contract]] — Why child skills cannot remove Shadow Gate

---

[[← Back to Home](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki)](Home)