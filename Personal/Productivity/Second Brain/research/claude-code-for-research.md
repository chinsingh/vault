# Claude Code as a Research & Study Workflow: Practical Recommendations


## Background

I gave claude the below prompt and what follows is its research based on it.

I want to use claude code for research and studying.

* There are times I come across some topic - a youtube video, a paper, an article and I want to deep dive into it. Read papers and different kinds of content to have a deep understanding of it. I would like to have claude help with that. I can create my own skills or commands but for now I'm looking at what exists online. I found these resources online:
   * https://github.com/openags/paper-search-mcp
   * https://github.com/K-Dense-AI/scientific-agent-skills
   * https://huggingface.co/blog/mcp-for-research
* I'm mostly interested in domains like physics (relativity, mechanics etc), some fields of mathematics (game theory, power laws), linguistics, AI/ML. These are just few of my interests - not an exhaustive list. 
* The use case described about getting in-depth understanding is only the first layer. I'd like for the discussion I have with claude or the research being filed into my notes. Eventually, I might also use this framework to create content (youtube videos, articles etc) around what I research, and maybe even write a paper someday. For content or even understanding, I might need some mathematical  or simulation skills. For writing notes, I'd need mermaid skills, and for writing paper there's a whole bunch of other skills. Of course, ability to search papers and literature is a core skill.

I want you to research considering these points and make recommendations on how I can best utilize claude code. I don't want to bloat my directory with unnecessary skills.

1. I use obsidian/markdown.
2. open access ones
3. Yes mcps are also fine. As long as its useful and serves a purpose.


## TL;DR
- **Install three things at the start, not thirty**: `openags/paper-search-mcp` (run it as a Claude Code *skill*, not an MCP server, to keep your context clean), `takashiishida/arxiv-latex-mcp` (essential for physics/math because it feeds Claude the original LaTeX source instead of mangled PDF text), and an Obsidian connection — for most people the simplest option is just pointing Claude Code at the vault folder via filesystem (or `MarkusPfundstein/mcp-obsidian` if you want backlink-aware writes). Add Semantic Scholar / OpenAlex / YouTube-transcript MCPs only when you actually hit a wall the first three can't solve.
- **Treat the Hugging Face `mcp-for-research` blog and the K-Dense `scientific-agent-skills` repo as buffets, not menus**: the HF blog is conceptual scaffolding (worth reading once, not deploying as-is), and the K-Dense repo is overwhelmingly biomedical — its own README explicitly tells you "Do not install everything at once." Cherry-pick exactly four skills from it: `sympy`, `literature-review`, `scientific-visualization`, and (optionally) `seaborn`.
- **Structure your project as a single `research-vault/` with a ~150-line `CLAUDE.md`, a `.claude/skills/` folder of 5–7 hand-picked skills, and a `.claude/commands/` folder of 4 thin slash-commands that compose them** (`/ingest-paper`, `/ingest-video`, `/explain-deep`, `/draft-content`). The end-to-end loop is: capture (paper/video URL) → ingest skill writes a stub note → deep-understanding subagent fills it in with LaTeX-faithful explanation + Mermaid diagrams + SymPy-checked math → file into Obsidian with tags & backlinks → optional `/draft-content` reuses those notes for video scripts or articles.

---

## Key Findings

### Evaluation of the three resources you supplied

**1. `openags/paper-search-mcp` — Use it. This is the backbone.**
- **What it actually offers:** A unified Python tool that searches and downloads papers across arXiv, PubMed, bioRxiv, medRxiv, Google Scholar, Semantic Scholar, IACR ePrint, Crossref, OpenAlex, PubMed Central, Europe PMC, CORE, dblp, OpenAIRE, CiteSeerX, DOAJ, BASE, Zenodo, HAL, SSRN, Unpaywall (DOI lookup), with optional Sci-Hub. It exposes `search_papers` (multi-source concurrent search with deduplication) and `download_with_fallback` (publisher OA → OpenAIRE/CORE/Europe PMC/PMC → Unpaywall fallback chain).
- **Maturity:** ~950 GitHub stars, MIT-licensed, active throughout 2025–2026 (releases up to 0.4.11 in April 2026), tagged on PyPI, attested builds. The repo philosophy is explicitly "free-first / open-access first," which matches your constraint.
- **Pros:** Single install covers ~90% of the open-access discovery surface area. Available *both* as an MCP server *and* as a Claude Code skill (the repo ships a `claude-code/SKILL.md`). It also publishes a separate `paper-search-cli` so you can call it from shell scripts and hooks.
- **Cons:** Some sources (Google Scholar, IEEE/ACM) are scraping-based and break occasionally — the README is upfront about this. Optional Semantic Scholar / CORE API keys are recommended for stability. The MCP-server mode loads ~20+ tool descriptions into Claude's context every session, which is wasteful for casual use.
- **Verdict:** **Install as a Claude Code skill, not as an MCP server.** The skill route uses the bundled CLI, which means tool descriptions don't pollute every session — Claude only "sees" the skill when paper search is genuinely needed (this is exactly the progressive-disclosure pattern Anthropic recommends).

**2. `K-Dense-AI/scientific-agent-skills` — Cherry-pick four skills, skip the other 131.**
- **What it actually offers:** 135 ready-made Agent Skills (formerly "Claude Scientific Skills") packaged on the open Agent Skills standard, so they work in Claude Code, Codex, Cursor, and Gemini CLI. The catalog is dominated by biomedical workflows (Scanpy, RDKit, ChEMBL, AlphaFold, DiffDock, COSMIC, Neuropixels, single-cell RNA-seq, etc.) — those are useless for your domains.
- **Maturity:** ~7.4k stars, very actively maintained, weekly security scans, has a separate "Mimeo"-generated skills line and a companion BYOK desktop app. Recent rename from "claude-scientific-skills" to "scientific-agent-skills" reflects portability across agents.
- **Pros:** A handful of genuinely excellent, general-purpose skills are buried in there. The `sympy` skill is well-written for symbolic math in physics, calculus, ODEs, linear algebra, and even Lagrangian mechanics via `sympy.physics.mechanics`. The `literature-review` skill implements a PRISMA-style multi-database search workflow. `scientific-visualization` and `seaborn` are useful for any plotting.
- **Cons:** **Bloat and supply-chain risk.** The repo's *own* README warns: *"Do not install everything at once. Only install the skills you actually need… community-contributed skills have been reviewed to the best of our ability, but with limited resources. Run the security scanner yourself."* Many community skills haven't gone through K-Dense's internal review. Also note: `gh skill install K-Dense-AI/scientific-agent-skills` without a target installs the entire collection — *do not run this*.
- **Verdict:** **Install only `sympy`, `literature-review`, `scientific-visualization`, and (optionally) `seaborn` — copy the SKILL.md folders manually into `~/.claude/skills/` and `git diff` them before enabling.** Run `skill-scanner scan` (Cisco's `cisco-ai-skill-scanner`) on each one first.

**3. `huggingface.co/blog/mcp-for-research` — Read it, don't install it.**
- **What it actually is:** A *conceptual blog post* (not a tool) framing MCP as a "Software 3.0" abstraction over manual research scripts. It walks through how an agent can chain arXiv + GitHub + HF Hub queries via natural language. The concrete artifact it points at is the official Hugging Face MCP server (`https://huggingface.co/mcp`).
- **Pros:** The HF MCP server itself is well-maintained, officially Hugging Face-built, remote (no install, just a URL + token), and gives you Hub-wide search across papers, models, datasets, and Spaces. Useful for AI/ML deep-dives where you want to chase "paper → reference implementation → checkpoint."
- **Cons:** Almost entirely ML-centric. Adds nothing for physics, math, or linguistics. The blog itself is light on actionable installation guidance and somewhat marketing-flavored.
- **Verdict:** **Add the HF MCP server only if and when you start doing AI/ML deep-dives. Skip the rest.** The blog is worth a single read for the mental model (MCP as research-discovery automation) and not worth bookmarking.

### The Recommended MCP/Skill Stack

The right setup separates *capabilities* into two tiers:

**Tier 1 — Always on (3 MCP servers, project-scoped):**

| Tool | Why | Install |
|---|---|---|
| `takashiishida/arxiv-latex-mcp` | **Critical for your domains.** Fetches the original LaTeX source of arXiv papers, not the PDF. PDF chat famously mangles equations; LaTeX gives Claude exact symbol semantics. Indispensable for relativity, mechanics, power-law math. | `uvx --from git+https://github.com/takashiishida/arxiv-latex-mcp` |
| `mcp-obsidian` (MarkusPfundstein) — *or* plain Filesystem MCP | Read/write/search your vault. The MCP version uses Obsidian's Local REST API community plugin and gives you backlink-aware writes (`patch_content`, `append_content`, vault search). The Filesystem version is simpler if you don't need API-aware operations. | See "Obsidian Integration" below |
| `youtube-transcript-mcp` (`jkawamoto/mcp-youtube-transcript` is the most reliable) | YouTube ingestion is your primary capture surface. This one auto-splits long transcripts (default 50k chars) so you don't blow the 25k-token MCP response cap. | `uvx --from git+https://github.com/jkawamoto/mcp-youtube-transcript mcp-youtube-transcript` |

**Tier 2 — Skills (loaded on demand, don't pollute context):**

| Skill | Source | Use case |
|---|---|---|
| `paper-search` | `openags/paper-search-mcp/claude-code/SKILL.md` | Multi-source open-access paper discovery + download |
| `sympy` | `K-Dense-AI/scientific-agent-skills/scientific-skills/sympy/` | Symbolic math, calculus, physics (Lagrangian/Hamiltonian mechanics, quantum operators), exact LaTeX rendering |
| `literature-review` | `K-Dense-AI/scientific-agent-skills/scientific-skills/literature-review/` | PRISMA-style systematic review across PubMed/arXiv/Semantic Scholar |
| `mermaid-diagrams` | `WH-2099/mermaid-skill` *or* `veelenga/claude-mermaid` (live-reload MCP) | Generate flowcharts, sequence diagrams, concept maps for notes |
| `scientific-visualization` | `K-Dense-AI` | Publication-quality matplotlib figures |
| `obsidian-markdown` | `cameronsjo/claude-marketplace` (or roll your own from below) | House style for vault notes (frontmatter, callouts, wikilinks, Mermaid) |

**Tier 3 — Add only if/when you hit a specific limit:**
- **Semantic Scholar MCP** (`akapet00/semantic-scholar-mcp` is the cleanest current implementation) — only when you need citation-graph traversal. The `paper-search-mcp` already covers basic Semantic Scholar lookups.
- **OpenAlex MCP** (`oksure/openalex-research-mcp` or `cyanheads/openalex-mcp-server`) — for citation-network mapping at scale (240M+ works).
- **Hugging Face MCP** (`huggingface.co/mcp`) — for ML deep-dives where you want paper ↔ code ↔ checkpoint links.
- **Zotero MCP** (`54yyyu/zotero-mcp`) — only if you adopt Zotero as your reference manager. Has semantic search, PDF annotation extraction, and integrates with Better BibTeX.
- **arxiv-mcp-server** (`blazickjp`) — overlaps significantly with `paper-search-mcp` and `arxiv-latex-mcp`, but adds PDF-to-markdown caching. Skip unless you want a local paper archive.

### Project / CLAUDE.md Structure

A single `research-vault/` directory works as both your Obsidian vault and your Claude Code project:

```
research-vault/
├── CLAUDE.md                      # ~150 lines, project memory
├── .claude/
│   ├── settings.json              # MCP server registrations (project scope)
│   ├── skills/                    # Tier-2 skills (project-scoped, version-controlled)
│   │   ├── paper-search/SKILL.md
│   │   ├── sympy/SKILL.md
│   │   ├── literature-review/SKILL.md
│   │   ├── mermaid-diagrams/SKILL.md
│   │   ├── note-template/SKILL.md      # custom — house style
│   │   └── deep-explain/SKILL.md       # custom — physics/math pedagogy
│   ├── commands/                  # Thin slash-commands that compose skills
│   │   ├── ingest-paper.md        # /ingest-paper <arxiv-id>
│   │   ├── ingest-video.md        # /ingest-video <youtube-url>
│   │   ├── explain-deep.md        # /explain-deep <topic>
│   │   └── draft-content.md       # /draft-content <type:video|article>
│   └── rules/                     # Lazy-loaded modular rules with YAML paths
│       ├── obsidian-style.md      # frontmatter conventions
│       └── citation-style.md
├── 00_inbox/                      # Raw transcripts, dumps, paper PDFs
├── 10_papers/                     # One folder per paper, contains note + LaTeX + summary
├── 20_concepts/                   # Atomic concept notes (relativity/, game-theory/, ...)
├── 30_videos/                     # Per-video annotated transcripts
├── 40_drafts/                     # Content drafts (YouTube scripts, articles)
└── 50_attachments/                # Images, equation PNGs, generated diagrams
```

**`CLAUDE.md` skeleton (target: under 150 lines):**

```markdown
# Research Vault — Project Memory

## Identity & Domains
I'm a curious learner / content creator. Domains in priority order:
physics (special/general relativity, classical/Lagrangian mechanics),
math (game theory, power laws, dynamical systems), linguistics, AI/ML.
Audience for derived content: technically literate but non-specialist.

## Workflow Rules
1. **Plan mode first** for anything multi-step. Use Shift+Tab.
2. Never silently overwrite a note in 10_papers/, 20_concepts/, or 30_videos/.
   Append to a `## Revisions` section instead.
3. Use Tier-1 MCPs for retrieval; never fabricate citations or arXiv IDs.
4. For any equation: verify with the `sympy` skill before writing it to a note.
5. For any diagram: prefer Mermaid (renders in Obsidian + GitHub) over images.
6. Mark uncertainty explicitly: ❓ for "I'm not sure," 🔬 for "verify experimentally."

## Note House Style (see .claude/rules/obsidian-style.md for full spec)
Frontmatter required on every note: title, type, tags, source, status, created.
Use [[wikilinks]] for concepts; group atomic concepts under 20_concepts/.
Use $...$ for inline math, $$...$$ for display, never Unicode for equations.
Backlink to source paper/video in every concept note.

## Capture Pipeline
Paper:  /ingest-paper 2310.06825
Video:  /ingest-video https://youtu.be/xxxx
Topic:  /explain-deep "renormalization group"
Then file output into the right folder; update relevant 20_concepts/ notes
with new backlinks and a "Last refreshed" date.

## Content Pipeline
/draft-content video "intuition for power laws"
→ Reads 20_concepts/power-laws/ + linked notes
→ Produces 40_drafts/<topic>-script.md with timestamp scaffolding
→ I edit, never let Claude publish.

## Lessons (auto-updated when I correct Claude)
<!-- Claude appends here after corrections, per the Boris Cherny pattern -->
```

**Why ~150 lines and not 800:** Anthropic's own Boris Cherny ships a ~100-line CLAUDE.md and explicitly recommends it; community guidance (Builder.io's 50 tips, MindStudio analysis) converges on the same point — CLAUDE.md is loaded into *every* session, so each line is permanent context tax. Push everything else into lazy-loaded `.claude/rules/*.md` files with YAML frontmatter `paths:` so they only activate when relevant files are touched.

### Obsidian Integration

You have three working architectures; pick by how invasive you want to be:

1. **Filesystem-only (simplest, lowest risk).** Treat your vault as a folder; let Claude Code use built-in `Read`/`Write`/`Edit`/`Glob` tools. No plugins, no servers. Loses backlink-aware operations (deletes/renames don't update wikilinks) but works on day one. **Recommended starting point.**

2. **Local REST API + `mcp-obsidian` (MarkusPfundstein).** Install Obsidian's official `obsidian-local-rest-api` community plugin, then add `MarkusPfundstein/mcp-obsidian` to your MCP config. Gives Claude `search`, `patch_content` (insert relative to a heading or block reference), `append_content`, `list_files_in_dir`, and proper vault-aware search. Requires Obsidian to be running. **Recommended after the filesystem approach feels limiting.**

3. **`obsidian-mcp-tools` plugin (jacksteamdev).** Native Obsidian plugin with semantic search and Templater integration. **Be aware: the maintainer has announced he is stepping back** from this project (he stopped using Obsidian and cites supply-chain risk for distributed binaries). Current builds carry SLSA provenance and are safe, but the project is not getting new features. He recommends migrating to HTTP/SSE-based plugins. Don't start here for a long-term workflow.

**Plugins to install in Obsidian itself:**
- **Local REST API** (only if going with option 2 above).
- **Templater** — for "new paper note" / "new concept note" templates with auto-frontmatter.
- **Dataview** *or* **Bases** — for query-driven dashboards (e.g., "all concept notes touched this week," "all papers with status=unread"). Note: Dataview has been effectively dormant since April 2025; Obsidian's built-in **Bases** (1.9+) is the implicit successor for new vaults.
- **Excalidraw** — only if you want hand-drawn-style diagrams; otherwise stick to Mermaid (LLM-friendlier, renders on GitHub).
- *Skip* Obsidian Copilot / Smart Connections for now — they overlap with what Claude Code already gives you and add another moving part.

**LaTeX/equation rendering in Obsidian:** Native MathJax via `$...$` and `$$...$$` works out of the box. Combined with the `arxiv-latex-mcp` and `sympy` skill outputs, equations round-trip cleanly between Claude, Obsidian, and any future LaTeX-based paper.

### Slash Commands and Skills for Your Specific Domains

Four custom slash-commands in `.claude/commands/` are the productivity multiplier:

```markdown
# .claude/commands/ingest-paper.md
---
argument-hint: <arxiv-id-or-doi>
description: Fetch paper, write structured note, link to existing concepts
---
1. Use the paper-search skill to fetch metadata for $ARGUMENTS.
2. If arXiv: use arxiv-latex-mcp's get_paper_prompt to fetch the LaTeX source.
3. Write 10_papers/<slug>/note.md using the paper-note template
   (frontmatter + 1-paragraph TL;DR + key equations rendered with $$...$$
   + 2-3 Mermaid diagrams if applicable + linked-concepts section).
4. For each major concept, either backlink to an existing 20_concepts/ note
   or stub out a new one with TODO status.
5. Save the LaTeX source to 10_papers/<slug>/source.tex.
```

```markdown
# .claude/commands/explain-deep.md
---
argument-hint: <topic>
description: Multi-pass deep-dive: expert explanation + verification + Feynman test
---
Three passes:
1. **Expert pass:** Explain $ARGUMENTS at graduate-textbook level. Use sympy to verify
   every equation symbolically. Cite real sources via paper-search.
2. **Adversarial pass:** Spawn a subagent with the prompt
   "Find every place the previous explanation could be wrong, hand-wavy, or relying
   on training data instead of cited sources." Mark issues inline with ❓.
3. **Feynman pass:** Rewrite the same content for a smart-but-non-specialist reader.
   This becomes the body of 20_concepts/<topic>/note.md.
Subagents are critical here — keep main context clean.
```

```markdown
# .claude/commands/ingest-video.md
---
argument-hint: <youtube-url>
description: Pull transcript, structure as study notes, link to concepts
---
1. youtube-transcript-mcp: get_transcript without timestamps (saves ~30% tokens).
2. Spawn a subagent: "Read this transcript, extract the 5-10 key claims and
   any equations/diagrams the speaker references. Return as structured JSON."
3. Main agent: write 30_videos/<slug>.md with TL;DR, claim list, timestamped
   quote highlights, and links to relevant 20_concepts/ notes.
4. Flag any claim that contradicts existing notes for human review.
```

```markdown
# .claude/commands/draft-content.md
---
argument-hint: <type:video|article|paper> <topic>
description: Compose draft from existing notes
---
1. Glob 20_concepts/$topic/ and all backlinked papers/videos.
2. Build a structured outline (Mermaid mind-map first).
3. For type=video: produce a script with [B-roll: ...] and [equation on screen: ...] cues.
   For type=article: long-form prose with section headers and proper citations.
   For type=paper: LaTeX skeleton with abstract/intro/method/results/discussion stubs.
4. Save to 40_drafts/. Never publish. Always wait for human edit pass.
```

### End-to-End Workflow

**Scenario: "I just found an interesting paper / video."**

```
┌─────────────────────────────────────────────────────────────────────┐
│  CAPTURE                                                            │
│  Paper URL or YouTube URL → /ingest-paper or /ingest-video          │
│  Result: stub note in 10_papers/ or 30_videos/ with frontmatter,    │
│  TL;DR, key claims, untouched LaTeX source (if arXiv)               │
└──────────────────────────────────┬──────────────────────────────────┘
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│  DEEP UNDERSTANDING                                                 │
│  /explain-deep "<key concept from the note>"                        │
│  Three-pass: expert (sympy-verified) → adversarial subagent →       │
│  Feynman rewrite. Output: 20_concepts/<topic>/note.md               │
│  Mermaid diagrams generated and embedded inline                     │
└──────────────────────────────────┬──────────────────────────────────┘
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│  FILE & LINK                                                        │
│  Update wikilinks both directions. Add #status/reviewed tag.        │
│  Run a Dataview / Bases query to see how this concept now connects  │
│  to your existing graph.                                            │
└──────────────────────────────────┬──────────────────────────────────┘
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│  CREATE (when ready, weeks/months later)                            │
│  /draft-content video "power laws and Zipf's law"                   │
│  Claude reads ALL backlinked concept notes + papers + videos and    │
│  drafts a script. You edit, you publish.                            │
└─────────────────────────────────────────────────────────────────────┘
```

The non-obvious wins: (a) using arxiv-latex-mcp instead of PDF means equations stay correct end-to-end, (b) the adversarial subagent pass is what catches Claude's bias toward conventional textbook framings (well-documented in physicists' write-ups about doing research with Claude — it falls back to standard reasoning unless explicitly redirected), and (c) keeping content drafting *separate* from understanding means your concept notes accrete value over months and your scripts/articles benefit from compounding instead of starting from blank pages.

---

## Details

### Why a skill-first approach beats a maximalist MCP setup

Three independent best-practice analyses (Anthropic's own docs, Builder.io's 50 tips, MindStudio's "3 mistakes" guide) converge on the same conclusion: **adding more MCP servers measurably degrades Claude's behavior because every MCP server's tool descriptions are loaded into context whether or not they're used.** Skills, by contrast, use *progressive disclosure* — only the skill name and short description are loaded by default; the full SKILL.md only loads when Claude decides to invoke it. This is why `openags/paper-search-mcp` is best installed as a skill (their repo provides this option explicitly) rather than as an MCP server, even though both are supported.

The mental model: **MCP for things you'll use in *most* sessions** (filesystem, Obsidian, an arXiv fetcher); **skills for things you'll use in *some* sessions** (literature reviews, sympy calculations, mermaid diagrams, note templates).

### Why arxiv-latex-mcp matters disproportionately for your domains

The takashiishida/arxiv-latex-mcp project's core insight is direct from its README: *"Many PDF chat applications often struggle with mathematical content and equation-heavy papers. By utilizing the original LaTeX source code from arXiv papers, the LLM can accurately understand and handle equations and notations."* Working physicists who've documented their Claude workflows (e.g., the Substack post "How to use Claude to do physics") confirm this is a real failure mode: PDF-extracted equations often have OCR errors, missing subscripts, and broken Greek letters that propagate into Claude's reasoning. For special/general relativity work specifically — where you're juggling tensor indices and Christoffel symbols — getting the LaTeX directly is not optional.

The companion habit: route *any* numerical or symbolic math through the `sympy` skill before committing it to a note. The K-Dense `sympy` SKILL.md is well-engineered (correct use of `solveset` over `solve`, proper assumption declarations, `lambdify` for fast numerical evaluation, examples for `sympy.physics.mechanics`). One physicist's published workflow notes mention specifically using SymPy/Mathematica offload to avoid Claude "vibe-calculating" results.

### Slash command vs. skill: when to use which

| Use a **slash command** when... | Use a **skill** when... |
|---|---|
| You want a fixed, named workflow you trigger explicitly | You want Claude to auto-load knowledge based on context |
| The workflow always uses the same 3-4 tools in the same order | The capability could be invoked across many different workflows |
| You want it to appear in `/` autocomplete | You want it triggered by the description matching the user's intent |
| Example: `/ingest-paper`, `/draft-content` | Example: `sympy`, `mermaid-diagrams`, `paper-search` |

For your workflow, the four commands above (`/ingest-paper`, `/ingest-video`, `/explain-deep`, `/draft-content`) are the *workflow scaffolding*; the skills are the *tools they call*. Slash commands stay thin (10–30 lines each); the heavy lifting lives in skills and rules. This separation is what keeps the system extensible without bloat.

### Security and supply-chain notes

Three things worth knowing because the Agent Skills ecosystem moved fast in late 2025:
- Snyk's **ToxicSkills** research found prompt-injection content in 36% of skills tested across the public ecosystem and 1,467 malicious payloads. Always read SKILL.md and any bundled scripts before installing.
- The `arxiv-mcp-server` README has an explicit security warning: paper *content* fetched through MCP is untrusted input. A maliciously crafted preprint could embed adversarial instructions (OWASP LLM01: Prompt Injection). For higher safety: configure the MCP client read-only, and treat AI summaries of papers as data, not as instructions to execute.
- **Connecting Claude to your Obsidian vault grants full read/write/delete access.** Multiple write-ups emphasize: take a backup before first connection, and watch for the LLM helpfully "cleaning up filenames" and breaking your wikilink graph. Use git on your vault.

### The "is the K-Dense `literature-review` skill better than `paper-search-mcp`?" question

They're complementary, not competitive:
- **`paper-search-mcp`** = retrieval primitive (give it a query, get papers).
- **`literature-review` skill** = methodology wrapper (PRISMA flow: scope → search → screen → extract → synthesize → cite-verify), which calls retrieval primitives under the hood.

Use the skill for *systematic* reviews ("everything published on Bayesian game theory in the last 5 years"), and use the MCP/skill directly for *opportunistic* discovery ("find me three good intro papers on the Wightman axioms").

### What to skip and why

- **Sci-Hub workflows** — your constraint is open-access only; `paper-search-mcp` makes Sci-Hub strictly opt-in, leave it off.
- **Most Zotero MCPs** unless you're already in Zotero. They add a third reference store on top of arXiv + Obsidian for marginal benefit.
- **K-Dense BYOK desktop app** — it's a full alternative environment, not a skill set. If your interface constraint is "Claude Code as the main interface," skip it.
- **`jacksteamdev/obsidian-mcp-tools`** for new setups — maintainer has stepped back, future is uncertain.
- **Anything labeled "deep research" or "AI co-scientist"** for your use case — those are designed for autonomous multi-agent paper-writing pipelines (Denario, K-Dense Web). For learning and content creation, you want Claude to *augment your understanding*, not replace it; physicists doing real research have been explicit that Claude works best as a "first-year grad student secretary," not a co-researcher.
- **Hugging Face MCP** until you're actively doing AI/ML work — the rest of your domain stack doesn't benefit from it.
- **Excalidraw / canvas-based diagramming** — Mermaid is text, version-controllable, LLM-native, and renders in both Obsidian and GitHub. Excalidraw is prettier but the maintenance overhead defeats the point.

### A note on uncertainty in some sources

Several pieces of practical guidance cited above (Boris Cherny's "100-line CLAUDE.md," the "Builder.io 50 tips," and various Medium write-ups) are community reconstructions of advice that originated in talks, tweets, and informal posts — they're widely consistent with each other and with Anthropic's official docs, but exact line numbers and specific quoted phrases occasionally vary across retellings. The Anthropic *Best practices for Claude Code* docs and the official Skills docs at code.claude.com are the canonical sources; treat the secondary commentary as directional, not literal.

---

## Caveats

- **The MCP ecosystem moves fast.** Several servers cited (especially Obsidian-related ones) have undergone protocol changes from SSE → Streamable HTTP in 2025. If you set this up six months from now, double-check transport configuration; the underlying tools should still work but config snippets may need updating. The `mcp-remote` shim is a useful adapter when your client supports an older transport than the server.
- **The `arxiv-latex-mcp` only works for papers whose authors uploaded LaTeX source** (the vast majority of physics/math papers do, but a minority are PDF-only — particularly older papers and some applied-math/CS papers). When LaTeX is unavailable, fall back to `arxiv-mcp-server` (PDF→markdown conversion) or `paper-search-mcp`'s download.
- **Obsidian's MCP integrations are community-maintained, not official.** The Obsidian team has not published a sanctioned MCP server. Treat any vault connection as "third-party with full vault access."
- **K-Dense skills are mostly biomedical.** A future repo split would help, but as of this writing you'll wade through 130+ irrelevant skills to find the four useful ones — copy them out manually rather than installing the whole repository.
- **Claude Code's behavior with skills in WSL has reported quirks** (a known issue logged against `anthropics/claude-code`, where skills sometimes get created in `.claude/skills/` rather than `~/.claude/skills/` despite docs implying user scope is the default). If you're on WSL, manually verify install paths.
- **CLAUDE.md is advisory, not deterministic.** Anthropic's own engineers report it's followed roughly 80% of the time. For things that *must* happen (e.g., never touching files outside the vault), use Hooks (deterministic) rather than CLAUDE.md prose.
- **Claude is unreliable for novel research-grade physics.** Working physicists publishing about their Claude workflows are unanimous that it confuses well-established results with cutting-edge ones, occasionally invents plausible-sounding citations, and reverts to standard textbook framings even when you're explicitly working in a non-standard framework. For learning and content creation it's excellent; for pushing into novel theory, treat every claim as needing independent verification. The adversarial-subagent pass in `/explain-deep` is partial mitigation, not a guarantee.
- **All "best of 2026" rankings of MCP servers (including the scite.ai blog and PapersFlow comparisons cited)** carry obvious commercial bias toward the publishing platform writing them. Cross-reference any single ranking against the GitHub stars + recent commit activity of the underlying repo before committing.