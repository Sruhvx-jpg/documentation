---
name: documentation
description: >-
  Write, edit, and audit documentation (architecture specs, READMEs,
  CLI runbooks, API/protocol docs, and code comments/docstrings) using
  ASD-STE100 (Issue 9) Simplified Technical English as the base layer.
  Trigger when creating, rewriting, simplifying, or reviewing any documentation.
---

# Documentation Skill (ASD-STE100 Base)

Authoring standard for all technical documentation. **ASD-STE100 (Issue 9)** Simplified Technical English is the mandatory linguistic foundation, paired with strict top-down structure, controlled domain jargon, concrete grounded examples, and primary-source proofs.

## 1. Start Here: Authoring Pipeline (Top-Down)

1. **Pick the document profile**: Architecture/Design, README/Runbook, API/Protocol, or Code Comments/Docstrings.
2. **Organize top-down**: Start at the system boundary or entry point, then move to modules, interfaces, and leaf details. Never explain bottom-up.
3. **Write with the ASD-STE100 Core Rules below**: Enforce hard word caps, active/imperative voice, allowed verb forms, and banned punctuation.
4. **Gate domain jargon & ground mechanics**: Define specialized terms inline on first use, name concrete data, include short inline-annotated snippets, and walk numerical traces when behavior depends on state, buffers, or boundaries.
5. **Cite primary sources directly**: Reference the exact specification section (for example, `RFC 9112 §3.2`) with verified verbatim quotes and explicit normative force (`MUST`, `SHOULD`, `MAY`).
6. **Load an optional reference file** only when you need full templates, word-swap tables, or before/after examples (see Section 5).
7. **Run the Verification Gate** (Section 6) before finalizing output.

---

## 2. ASD-STE100 (Issue 9) Core Rules

### Hard Caps & Structural Limits

| Element | Rule / Limit |
| :--- | :--- |
| **Procedural sentence** | Max **20 words**; **1 instruction** per sentence (exception: tightly coupled simultaneous actions). |
| **Descriptive sentence** | Max **25 words**. |
| **Paragraph length** | Max **6 sentences**; strictly **1 topic** per paragraph. |
| **Noun cluster** | Max **3 nouns** in a row (unless an established Technical Noun). |
| **Semicolons (`;`)** | **Banned.** Split into separate sentences or a vertical list. |
| **Hyphenated words** | Count as **1 word** toward sentence word limits. |

### Grammar, Voice & Safety (Sections 1–9)

1. **Words (One Word, One Meaning)**: Use plain, unambiguous words in a single consistent meaning and part of speech. Cut filler qualifiers (*basically*, *simply*, *easily*, *properly*, *various*).
2. **Multi-Word Nouns**: Never stack more than **3 nouns** consecutively. Break longer clusters with prepositions (`of`, `for`, `with`, `on`) or hyphens.
3. **Verbs & Voice**:
   * **Allowed**: Infinitive (`to check`), imperative (`Check`), simple present (`checks`), simple past (`checked`), future with `will` (`will check`), and past participle **only as an adjective** (*the locked buffer*).
   * **Banned**: Progressive (`-ing` verbs such as *is running*), perfect tenses (`has failed`, `had closed`), and nouns turned into verbs.
   * **Voice**: Use **active voice** (imperative mood for procedures). Passive voice is allowed only in descriptive text when the actor is unknown or irrelevant.
4. **Sentences & Lists**: Write complete grammatical sentences with articles (`a`, `an`, `the`). Reserve bullet or numbered lists for procedural steps, repro checks, components, benefits, or 3+ discrete options. Keep every list item short and self-explanatory, and define any jargon inline in parentheses. Never fragment a conceptual explanation into bullet points or numbered items.
   * **Structured Repro & Verification List Skeleton** (use for bug reports, repro steps, and test requirements instead of flat prose):
     ```markdown
     1. **<Phase or scenario label>**: <Action or precondition in active voice.>
        - <Outcome or check header (for example, `Observed:` or `Required checks:`):>
          - <Concrete leaf assertion, log line, or metric.>
          - <Concrete leaf assertion, status code, or state.>
     ```
5. **Procedural Writing**: Start every step with an **imperative verb**. Put conditions, triggers, or locations **before** the action (*"If the checksum fails, discard the packet."*). Keep to **1 instruction** per sentence (<= 20 words).
6. **Descriptive Writing**: Move general to specific in a single cohesive paragraph (<= 6 sentences, <= 25 words/sentence). Do not split an explanation into bullet points or numbered lists.
7. **Safety Instructions**: Always place `WARNING` and `CAUTION` **before** the step they govern, starting with a direct command/condition and stating the exact consequence:
   * **`WARNING`**: Risk of **death or severe injury** to personnel.
   * **`CAUTION`**: Risk of **damage to hardware, software, or data**.
   * **`NOTE`**: Non-safety supplementary information only.
8. **Punctuation & Word Count**: No semicolons (`;`). Use hyphens to bind compound modifiers (1 word per hyphenated group). Avoid nested parentheses.
9. **Writing Practices**: Avoid idioms, analogies, metaphors, phrasal verbs (*set up* -> *configure* / *install*), and stylistic synonyms. Rewrite around a direct active verb when a word swap reads poorly.

---

## 3. Jargon, Concrete Grounding & Primary-Source Proofs

### Domain Jargon Governance (Technical Nouns & Verbs)
1. **Earned precision only**: Use a technical term only when plain English loses exact specification meaning (*idempotency key*, *ring buffer*, *backpressure*).
2. **No short forms or ad-hoc acronyms (be explicit)**: Spell out technical terms in full instead of using shorthand (`Multipart Upload`, not `MPU`; `write-ahead log`, not `WAL`; `garbage collection`, not `GC`). Never introduce a parenthetical acronym just to shorten the rest of the document (avoid `Multipart Upload (MPU)` followed by `MPU`). Allow only universally standard protocol/interface names (`HTTP`, `JSON`, `S3`, `API`, `RFC`, `CLI`, `TLS`, `SQL`) or exact code identifiers.
3. **Self-explanatory words or inline `(short explanation)`**: Use words that are immediately clear from the top-level problem. Never invent opaque internal phrases. Define any non-obvious term or label inline in parentheses on first use: `bandwidth-delay product (maximum bytes in flight)` or `eager eviction (a step that deletes expired keys before the read returns)`.
4. **Zero synonym drift**: Pick one Technical Noun or Technical Verb per concept and use it identically throughout.
5. **No noun-to-verb abuse**: Never invent verbs from nouns (avoid *architecting*, *provisioning*, *onboarding*, *actioning*).

### Concrete Grounded Explanations (Runtime Mechanics)
When explaining a function, buffer, queue, state machine, or protocol mechanism:
1. **Name concrete data and conditions first**: Name the exact unit (`a 512-byte log line`, `a 16-byte frame header`), never vague labels (`an event`, `data`, `trigger check`). State purpose and trigger condition up front.
2. **Show a short inline-annotated snippet**: Show only core lines with short plain-English inline comments explaining the exact state change or invariant.
3. **Walk a concrete numerical trace**: Trace actual numbered items, queue counts, or byte offsets (`Line #1 -> #2 -> #99 -> #100`) so boundary behavior and latency spikes are explicit.
4. **State scheduled timing and delay-window risks explicitly**: When a cleanup, sync, or recovery task runs on a **scheduled sweep** or delayed timer rather than immediately, state the schedule explicitly and warn operators of any overlap risk during the delay window (for example, doubled storage cost when retrying a large failed upload before the next scheduled cleanup runs).
5. **Literal mechanics only (no analogies)**: Never use analogies or metaphors to explain behavior. State the exact operation, data, and state change in literal terms.
6. **Single-paragraph explanations (lists for components and benefits only)**: Write each conceptual or behavioral explanation as one continuous paragraph (<= 6 sentences), not as bullets or a numbered list. Use bullet points only to list components or benefits. Keep each bullet short and self-explanatory, and define any jargon inline in parentheses.

### Authoritative Proofs (Primary Sources)
1. **Cite the primary source**: Reference the exact document and section (`RFC 9112 §3.2`, POSIX man page, vendor spec).
2. **Quote verbatim text only**: Verify raw source text before quoting. Never paraphrase inside quotation marks.
3. **Mark normative force**: State whether a cited clause is mandatory (`MUST`, `MUST NOT`), recommended (`SHOULD`), or optional (`MAY`).
4. **Keep proofs targeted**: Attach only the text that proves the claim.
5. **Name the source directly**: Use the source name in headings and prose (`RFC 9112 §3.2`), never meta-labels like "Authoritative Proof".

---

## 4. Document-Type Profiles (Quick Order)

* **Architecture & Design**: System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants. *(Descriptive STE caps, active component voice, numerical capacity traces.)*
* **READMEs, Setup Guides & CLI Runbooks**: What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting. *(Procedural STE caps, preconditions first, `CAUTION` before destructive commands.)*
* **API & Protocol Docs**: Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states. *(Exact types, no ambiguous modals, vertical error codes, wire traces.)*
* **Code Comments & Docstrings**: Purpose / contract -> Preconditions & invariants -> Return/error semantics (and `# Safety` for `unsafe`). *(Comment **why**, never **what**.)*

---

## 5. Optional Reference Files (Load On Demand)

| Reference File | Load When |
| --- | --- |
| [references/profiles.md](./references/profiles.md) | You want full Before/After templates for Architecture, README/Runbook, API/Protocol, or Code Comments/Docstrings. |
| [references/ste100-word-swaps.md](./references/ste100-word-swaps.md) | You are simplifying/auditing verbose prose and need the Bloat-to-STE verb/connector swap tables or base STE before/after rewrites. |
| [references/grounding-and-proofs.md](./references/grounding-and-proofs.md) | You want concrete Before/After examples for jargon definitions, runtime traces (`BatchFlusher`), or RFC verbatim proofs. |

---

## 6. Verification Gate (Before Output)

* [ ] Top-down hierarchy preserved (entry/overview -> modules -> details)?
* [ ] Procedural sentences <= 20 words with 1 imperative action?
* [ ] Descriptive sentences <= 25 words and paragraphs <= 6 sentences?
* [ ] Zero semicolons (`;`), zero `-ing` progressive verbs, zero perfect tenses?
* [ ] Active voice used (passive only in descriptions where actor is unknown/irrelevant)?
* [ ] Noun clusters <= 3 words (or broken cleanly with hyphens/prepositions)?
* [ ] Zero ad-hoc short forms or acronyms (technical terms like `Multipart Upload` spelled out in full)?
* [ ] Every non-obvious term or internal phrase is self-explanatory or defined inline in parentheses on first use, and stays 100% consistent?
* [ ] Zero analogies or metaphors (literal mechanics stated directly)?
* [ ] Conceptual and behavioral explanations written as one cohesive paragraph, with bullet points reserved for short, self-explanatory lists (such as components or benefits) with inline jargon definitions?
* [ ] Runtime mechanics grounded with concrete data, short inline-annotated code, and numerical traces where helpful?
* [ ] Scheduled or delayed background tasks explicitly state their timing and operator delay-window risks?
* [ ] Primary sources (for example, RFC sections) cited directly with verbatim quotes and normative levels when needed?
* [ ] `WARNING` / `CAUTION` blocks placed *before* risky steps with consequences stated?
