<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Skill Inheritance Guide</h1>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p>
<hr>
<p>Step-by-step guide to building a Claude Skill that inherits FPCOS as its base OS.</p>
<hr>
<h2>Step 1 — Declare Inheritance in YAML Frontmatter</h2>
<pre><code class="language-yaml">---
name: "your-skill-name"
version: "1.0"
author: "Your Name"
base_os: "first-principle-codex-os"
base_os_version: "1.0"
description: |
  Your skill description.
  Built on FPCOS v1.0 by Bunyawat Dechanon (ElmatadorZ).
license: "Open Cognitive License v1.0"
---
</code></pre>
<p>The <code>base_os</code> and <code>base_os_version</code> fields bind your skill to the [[Skill-Interface-Contract]].</p>
<hr>
<h2>Step 2 — Map Your Domain Pipeline</h2>
<p>Insert your domain layers <strong>between L2 and L4</strong>. L0, L1, L4, L5 are inherited and non-removable.</p>
<pre><code class="language-markdown">## PIPELINE

INPUT → [L0 Reality Anchor] → [L1 Axiom Gate]
      → [L2 System Lens]
      → [YOUR DOMAIN LAYER 1]   ← insert here
      → [YOUR DOMAIN LAYER 2]   ← insert here
      → [L3 Compound Mind]
      → [L4 Shadow Gate + domain extensions]
      → [L5 Synthesis]
</code></pre>
<h3>Example — Finance Skill Pipeline</h3>
<pre><code>INPUT → [L0 Reality Anchor]
      → [L1 Axiom Gate / Kalama10 / Ariya4]
      → [L2 System Lens — macro system map]
      → [L2.5 SMC Layer Scan]       ← domain insertion
      → [L3 Compound Mind]
      → [L3.5 Intel Signal Synthesis] ← domain insertion
      → [L4 Shadow Gate + Liquidity Check + Regime Check]
      → [L5 Signal Output]
</code></pre>
<hr>
<h2>Step 3 — Declare Contract Compliance</h2>
<p>Include a contract compliance table in your skill file:</p>
<pre><code class="language-markdown">## FPCOS CONTRACT COMPLIANCE

| Contract | Implementation in [Your Skill] |
|---|---|
| L0 Reality Anchor | Known = verified data / Inferred = model projection / Unknown = future conditions |
| L1 Kalama10 | Applied to all market claims — authority claims require testable mechanism |
| L1 Ariya4 | Problem = market structure gap / Cause = institutional positioning / Cessation = signal resolved / Path = trade sequence |
| L4 Shadow Gate | Core 5 protocols + Liquidity Check + Regime Check |
| L5 Confidence | Confidence % + Signal Strength + Unknowns + Invalidation condition |
</code></pre>
<hr>
<h2>Step 4 — Add Domain Vocabulary to Each Layer</h2>
<p>Each inherited layer should be annotated with domain-specific examples so the skill produces domain-relevant output at that layer:</p>
<h3>L0 — Domain Vocabulary Example (Finance)</h3>
<pre><code>KNOWN    : Current price, volume, verified macro data
INFERRED : Price projection, institutional positioning model (~X% confidence)
UNKNOWN  : Future Fed decision, geopolitical events, earnings surprises
</code></pre>
<h3>L1 Ariya4 — Domain Adaptation (Finance)</h3>
<pre><code>Problem   : [structure in price that indicates institutional intent]
Cause     : [Smart Money cycle phase — accumulation / distribution / etc.]
Cessation : [price target where Smart Money completes the operation]
Path      : [entry → SL → TP sequence]
</code></pre>
<hr>
<h2>Step 5 — Extend Shadow Gate for Your Domain</h2>
<p>Add domain protocols <strong>after</strong> the core 5. See [[Shadow-Gate-Deep]] for the extension template.</p>
<h3>Example — Finance Extension</h3>
<pre><code>Core (required): Mirror | Inversion | Blind Spot | Interest Map | Meta-Void
Domain add:      Liquidity Check | Regime Check
</code></pre>
<hr>
<h2>Step 6 — Set Token Pressure Priority</h2>
<p>Inherit the base priority and add domain layers:</p>
<pre><code>NEVER DROP:     L4 Shadow Gate
NEVER DROP:     L1 Axiom Gate
NEVER DROP:     L5 Synthesis
NEVER DROP:     [your highest-value domain layer]

Compress first: L2 System Lens
Compress next:  L3 Compound Mind
Compress last:  L0 Reality Anchor
</code></pre>
<hr>
<h2>Step 7 — Add Attribution</h2>
<p>Every output-facing description of your skill must include:</p>
<pre><code>Built on First Principle Codex OS v1.0
by Bunyawat Dechanon (ElmatadorZ)
License: Open Cognitive License v1.0
</code></pre>
<hr>
<h2>Anti-Patterns to Avoid</h2>
<p>See [[Anti-Patterns]] for the full reference. The most common:</p>

Anti-Pattern | Consequence
-- | --
Skip L0 "for obvious inputs" | Obvious = highest Mirror failure risk. Never skip.
Remove Blind Spot "for expert domains" | Expertise creates the most dangerous blind spots. Never remove.
Apply domain extensions BEFORE core Shadow Gate | Extensions run after core. Always.
State "none" for Unknowns | Forces acknowledgment of at least one unknown. Never valid.
Domain confidence ≠ Kalama10 | Being the domain expert does not exempt claims from verification.


<hr>
<h2>Related Pages</h2>
<ul>
<li>[[Skill-Interface-Contract]] — The 5 binding requirements</li>
<li>[[Anti-Patterns]] — What not to do</li>
<li>[[Extension-Rules]] — What is and is not permitted</li>
<li>[[Child-Skills]] — Examples of skills built on FPCOS</li>
</ul>
<hr>
<p><a href="https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># Skill Inheritance Guide



---

Step-by-step guide to building a Claude Skill that inherits FPCOS as its base OS.

---

## Step 1 — Declare Inheritance in YAML Frontmatter

```yaml
---
name: "your-skill-name"
version: "1.0"
author: "Your Name"
base_os: "first-principle-codex-os"
base_os_version: "1.0"
description: |
  Your skill description.
  Built on FPCOS v1.0 by Bunyawat Dechanon (ElmatadorZ).
license: "Open Cognitive License v1.0"
---
```

The `base_os` and `base_os_version` fields bind your skill to the [[Skill-Interface-Contract]].

---

## Step 2 — Map Your Domain Pipeline

Insert your domain layers **between L2 and L4**. L0, L1, L4, L5 are inherited and non-removable.

```markdown
## PIPELINE

INPUT → [L0 Reality Anchor] → [L1 Axiom Gate]
      → [L2 System Lens]
      → [YOUR DOMAIN LAYER 1]   ← insert here
      → [YOUR DOMAIN LAYER 2]   ← insert here
      → [L3 Compound Mind]
      → [L4 Shadow Gate + domain extensions]
      → [L5 Synthesis]
```

### Example — Finance Skill Pipeline

```
INPUT → [L0 Reality Anchor]
      → [L1 Axiom Gate / Kalama10 / Ariya4]
      → [L2 System Lens — macro system map]
      → [L2.5 SMC Layer Scan]       ← domain insertion
      → [L3 Compound Mind]
      → [L3.5 Intel Signal Synthesis] ← domain insertion
      → [L4 Shadow Gate + Liquidity Check + Regime Check]
      → [L5 Signal Output]
```

---

## Step 3 — Declare Contract Compliance

Include a contract compliance table in your skill file:

```markdown
## FPCOS CONTRACT COMPLIANCE

| Contract | Implementation in [Your Skill] |
|---|---|
| L0 Reality Anchor | Known = verified data / Inferred = model projection / Unknown = future conditions |
| L1 Kalama10 | Applied to all market claims — authority claims require testable mechanism |
| L1 Ariya4 | Problem = market structure gap / Cause = institutional positioning / Cessation = signal resolved / Path = trade sequence |
| L4 Shadow Gate | Core 5 protocols + Liquidity Check + Regime Check |
| L5 Confidence | Confidence % + Signal Strength + Unknowns + Invalidation condition |
```

---

## Step 4 — Add Domain Vocabulary to Each Layer

Each inherited layer should be annotated with domain-specific examples so the skill produces domain-relevant output at that layer:

### L0 — Domain Vocabulary Example (Finance)
```
KNOWN    : Current price, volume, verified macro data
INFERRED : Price projection, institutional positioning model (~X% confidence)
UNKNOWN  : Future Fed decision, geopolitical events, earnings surprises
```

### L1 Ariya4 — Domain Adaptation (Finance)
```
Problem   : [structure in price that indicates institutional intent]
Cause     : [Smart Money cycle phase — accumulation / distribution / etc.]
Cessation : [price target where Smart Money completes the operation]
Path      : [entry → SL → TP sequence]
```

---

## Step 5 — Extend Shadow Gate for Your Domain

Add domain protocols **after** the core 5. See [[Shadow-Gate-Deep]] for the extension template.

### Example — Finance Extension
```
Core (required): Mirror | Inversion | Blind Spot | Interest Map | Meta-Void
Domain add:      Liquidity Check | Regime Check
```

---

## Step 6 — Set Token Pressure Priority

Inherit the base priority and add domain layers:

```
NEVER DROP:     L4 Shadow Gate
NEVER DROP:     L1 Axiom Gate
NEVER DROP:     L5 Synthesis
NEVER DROP:     [your highest-value domain layer]

Compress first: L2 System Lens
Compress next:  L3 Compound Mind
Compress last:  L0 Reality Anchor
```

---

## Step 7 — Add Attribution

Every output-facing description of your skill must include:

```
Built on First Principle Codex OS v1.0
by Bunyawat Dechanon (ElmatadorZ)
License: Open Cognitive License v1.0
```

---

## Anti-Patterns to Avoid

See [[Anti-Patterns]] for the full reference. The most common:

| Anti-Pattern | Consequence |
|---|---|
| Skip L0 "for obvious inputs" | Obvious = highest Mirror failure risk. Never skip. |
| Remove Blind Spot "for expert domains" | Expertise creates the most dangerous blind spots. Never remove. |
| Apply domain extensions BEFORE core Shadow Gate | Extensions run after core. Always. |
| State "none" for Unknowns | Forces acknowledgment of at least one unknown. Never valid. |
| Domain confidence ≠ Kalama10 | Being the domain expert does not exempt claims from verification. |

---

## Related Pages

- [[Skill-Interface-Contract]] — The 5 binding requirements
- [[Anti-Patterns]] — What not to do
- [[Extension-Rules]] — What is and is not permitted
- [[Child-Skills]] — Examples of skills built on FPCOS

---

[[← Back to Home](https://github.com/ElmatadorZ/FirstPrincipleCodex-OS-Skill/wiki)](Home)