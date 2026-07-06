# Component Library

Every component in the design system, with its job, when to use it, when not to, and the exact markup. All CSS already lives in `assets/template.html`; you only write the HTML inside `.wrap`.

The rule above all rules: **structure must encode something true about the content.** A numbered flow says "this is a sequence." Cards say "these are parallel peers." A thesis panel says "this is the one idea that matters most." Using a component where its claim is false makes the document lie.

## Masthead (required, once)

The opening. Eyebrow is a short context tag ("A field guide for your first build"). The h1 carries exactly one `<em>` word, the emotional center of the headline. The standfirst tells the reader what they walk away with, in second person.

```html
<header class="mast">
  <p class="eyebrow">A field guide for your first build</p>
  <h1>Three tools that turn an <em>idea</em> into a finished project.</h1>
  <p class="standfirst">What each tool is for, why it exists, and how they fit together.</p>
</header>
```

## Thesis panel (required, exactly one)

The single most important idea in the whole document, stated in one or two sentences, with the key phrase in `<b>`. If you cannot fill this, you have not understood the content yet; figure it out before writing anything else. Never use two thesis panels: two "most important ideas" means neither is.

```html
<div class="thesis">
  <p class="label">The whole idea in one line</p>
  <p>You do the thinking. The tools <b>catch the thinking on paper</b> so a fresh session picks up where you left off.</p>
</div>
```

## Section (the basic unit)

Kicker (mono tag, 2-4 words), h2 headline, optional lead-in sentence in softer ink, then body prose. One idea per section. Six to eight sections is a full document; past ten, the content wants two documents.

```html
<section>
  <p class="kicker">Start here</p>
  <h2>The problem all three tools solve</h2>
  <p class="lead-in">When you build across many sessions, <strong>memory leaks out.</strong></p>
  <p>Body prose...</p>
</section>
```

## Analogy pull

An italic aside with an amber spine, grounding an abstract idea in something physical. Use for genuinely clarifying comparisons, at most one per section. Skip it when the idea is already concrete; an analogy for something simple reads as padding.

```html
<div class="analogy">Think of a good workshop. The plans are pinned to one wall. The logbook sits by the door.</div>
```

## Cards (2-4 parallel peers)

For a small cast of things that sit side by side: tools, roles, options, modes. Each card gets a color spine (`a` rust, `b` teal, `c` olive) and keeps that color everywhere it appears in the document, so color becomes identity. Chip holds the short handle (a command, a code), name holds the full name, role holds a 1-3 word job title. The `.job` line answers "when do you touch this."

Not for sequences (use flow), not for name-description pairs (use rows), not for 5+ items (too heavy; use rows).

```html
<div class="cards">
  <div class="card a">
    <div class="card-head">
      <span class="card-chip">/forge</span>
      <span class="card-name">Project Forge</span>
      <span class="card-role">The planner</span>
    </div>
    <p>What it does, in two or three plain sentences.</p>
    <p class="job"><b>When you use it:</b> once, at the very beginning.</p>
  </div>
  <div class="card b">...</div>
  <div class="card c">...</div>
</div>
```

## Numbered flow (true sequences only)

Auto-numbered steps for content where order genuinely matters: a process, a timeline, a lifecycle. The numbering is a claim ("do these in order"), so never use it for unordered lists. The optional `.who` tag names the actor per step.

```html
<div class="flow">
  <div class="step">
    <div class="num"></div>
    <div>
      <h3>Forge the plan</h3>
      <p>What happens in this step, addressed to the reader.</p>
      <span class="who">You + the planner</span>
    </div>
  </div>
  <!-- more .step blocks; numbers render automatically -->
</div>
```

## Rows (name + description pairs)

A quiet two-column list for files, terms, commands, settings: anything shaped like "name: what it is." Scales to many items without visual weight. Names render in mono.

```html
<div class="rows">
  <div class="row"><span class="row-name">PLAN.md</span><span class="row-desc">The blueprint. Changes rarely.</span></div>
  <div class="row"><span class="row-name">STATE.md</span><span class="row-desc">The living memory.</span></div>
</div>
```

## Snippet (verbatim material)

Dark panel for anything shown character-for-character: code, commands, file contents, message formats. Use `<span class="c">` for comment lines and `<span class="k">` for keys or labels. Line breaks are `<br>`. Escape `<` and `>` as `&lt;` `&gt;`.

```html
<div class="snippet">
<span class="c"># Report: module 3</span><br>
<span class="k">Status:</span> passed<br>
<span class="k">Test command:</span> pytest tests/test_load.py
</div>
```

## Callout (max one per section)

A soft amber box for the one warning, gotcha, or insight that must not be skimmed past. Its power comes from rarity; two callouts per section and the reader stops trusting the highlight.

```html
<div class="callout">
  <p class="tag">Why this matters</p>
  <p>The one thing the reader must not miss, in two sentences.</p>
</div>
```

## Footer (required, once)

A short mono mark and one warm closing line. Never a summary; the document already said everything.

```html
<footer>
  <p class="mark">Now go build</p>
  <p>Read the wall. Read the log. Start where you left off.</p>
</footer>
```

## Choosing components: content shape → component

| Content shape | Component |
|---|---|
| The one central idea | Thesis panel (exactly one) |
| 2-4 parallel peers with identities | Cards with color spines |
| A true sequence or process | Numbered flow |
| Name + description pairs, any count | Rows |
| Verbatim code, commands, formats | Snippet |
| One must-not-miss warning or insight | Callout |
| Abstract idea needing grounding | Analogy pull |
| Everything else | Plain prose in a section |

If content fits no component, prose is correct. A document of mostly prose with two or three well-chosen components beats a document where every section wears a costume.
