---
name: documentation
description: >-
  Write, edit, and audit documentation (architecture specs, READMEs,
  CLI runbooks, API/protocol docs, and code comments/docstrings) using
  ASD-STE100 (Issue 9) Simplified Technical English as the base layer.
  Trigger when creating, rewriting, simplifying, or reviewing any documentation.
---

# Documentation Skill (ASD-STE100 Base)

Authoring standard for all technical documentation. **ASD-STE100 (Issue 9)**
Simplified Technical English is the mandatory linguistic foundation, paired
with strict top-down structure and controlled domain jargon.

---

## 1. Authoring Pipeline (Top-Down)

1. **Identify the document profile**: Architecture/Design, README/Runbook,
   API/Protocol, or Code Comments/Docstrings.
2. **Organize top-down**: Start at the system boundary or entry point, then
   move to modules, interfaces, and leaf details. Never explain bottom-up.
3. **Apply ASD-STE100 Issue 9 rules**: Enforce sentence limits, active/imperative
   voice, restricted verb forms, and banned punctuation.
4. **Gate domain jargon**: Permit authorized Technical Nouns and Technical Verbs,
   but define specialized terms inline on first use and keep terms consistent.
5. **Attach authoritative proofs**: Cite the primary standard when a claim
   depends on a specification (for example, an RFC section).
6. **Run the Verification Gate**: Check word counts, voice, safety placement,
   proofs, and list formatting before you finalize output.

---

## 2. ASD-STE100 (Issue 9) Base Rules

### Hard Caps & Structural Limits

| Element | Rule / Limit |
| :--- | :--- |
| **Procedural sentence** | Max **20 words**; **1 instruction** per sentence (exception: tightly coupled simultaneous actions). |
| **Descriptive sentence** | Max **25 words**. |
| **Paragraph length** | Max **6 sentences**; strictly **1 topic** per paragraph. |
| **Noun cluster** | Max **3 nouns** in a row (unless an established Technical Noun). |
| **Semicolons (`;`)** | **Banned.** Split into separate sentences or a vertical list. |
| **Hyphenated words** | Count as **1 word** toward sentence word limits. |

### Core Grammar & Style Rules (Sections 1–9)

1. **Words (One Word, One Meaning)**:
   * Use plain, unambiguous words in a single consistent meaning and part of speech.
   * Cut filler and vague qualifiers (*basically*, *simply*, *easily*, *properly*, *various*).
2. **Multi-word Nouns**:
   * Never stack more than **3 nouns** consecutively.
   * Break up longer clusters with prepositions (`of`, `for`, `with`, `on`) or hyphens to lock modifier grouping.
3. **Verbs & Voice**:
   * **Allowed verb forms**: Infinitive (`to check`), imperative (`Check`), simple present (`checks`), simple past (`checked`), future with `will` (`will check`), and past participle **only as an adjective** (e.g., *the locked buffer*).
   * **Banned verb forms**: Progressive/continuous (`-ing` verbs such as *is running*), perfect tenses (`has failed`, `had closed`), and nouns turned into verbs.
   * **Voice**: Use **active voice** (imperative mood for procedures). Passive voice is allowed only in descriptive text when the actor is unknown or irrelevant.
4. **Sentences**:
   * Write complete grammatical sentences. Keep articles (`a`, `an`, `the`) and connecting words (no telegraphic style).
   * Convert sentences with 3+ items, branches, or options into **vertical lists**.
5. **Procedural Writing**:
   * Begin every step with an **imperative verb**.
   * Put conditions, triggers, or locations **before** the action (*"If the checksum fails, discard the packet."*).
   * Keep to **1 instruction** per sentence (<= 20 words).
6. **Descriptive Writing**:
   * Introduce concepts from general to specific.
   * Stay within **25 words** per sentence and **6 sentences** per paragraph.
7. **Safety Instructions**:
   * Always place `WARNING` and `CAUTION` blocks **before** the step they govern.
   * **`WARNING`**: Risk of **death or severe injury** to personnel.
   * **`CAUTION`**: Risk of **damage to hardware, software, or data**.
   * **`NOTE`**: Non-safety supplementary information only.
   * Start `WARNING` / `CAUTION` with a direct command or condition, and state the exact consequence.
8. **Punctuation & Word Count**:
   * **No semicolons (`;`)**.
   * Use hyphens to bind compound modifiers; count each hyphenated group as **1 word**.
   * Avoid nested parentheses; split explanations into separate sentences.
9. **Writing Practices**:
   * Avoid idioms, phrasal verbs (*set up* -> *configure* / *install* where clearer), and stylistic synonyms.
   * If a word-for-word swap reads poorly, rewrite the sentence around a direct active verb.

### Common Bloat-to-STE Swaps

Use the exact STE-approved equivalent that fits the context. If a direct swap reads awkwardly, rewrite the sentence around a concrete active verb.

#### Action & State Verbs

| Avoid | Use Instead |
| :--- | :--- |
| utilize / leverage | **use** |
| commence / initiate / initialize | **start** |
| terminate / halt | **stop** |
| accomplish / implement | **do** / **complete** |
| perform (e.g., *perform a check*) | **do** / **carry out** (or direct verb: **check**) |
| ensure / establish | **make sure** |
| verify | **check** / **examine** / **make sure** |
| obtain / acquire | **get** / **find** |
| provide | **give** / **supply** / **install** |
| require | **need** / **make necessary** |
| modify | **change** *(note: `modification` is an approved noun)* |
| determine | **find** / **calculate** / **select** |
| facilitate | **help** / **make ... easier** |
| indicate | **show** / **read** |
| eliminate | **remove** / **stop** / **prevent** |
| exceed | **not more than** / **go above** |
| locate | **find** / **show** |
| monitor | **pay attention to** / **watch** |
| transmit | **send** / **broadcast** |

#### Connectors, Prepositions & Modifiers

| Avoid | Use Instead |
| :--- | :--- |
| in order to | **to** |
| prior to / subsequent to | **before** / **after** |
| is able to / has the ability to | **can** |
| sufficient | **enough** |
| regarding / concerning (loose) | **about** *(or cut and write directly)* |
| in the event that | **if** |
| due to the fact that | **because** |
| a large number of | **many** |
| at this point in time | **now** |

---

## 3. Domain Jargon Governance (Technical Nouns & Verbs)

Domain **Technical Nouns** (Issue 9 terminology) and **Technical Verbs** are
permitted for systems, networking, storage, and software engineering, subject to
four strict controls:

1. **Earned precision only**: Use a technical term only when plain English loses
   exact specification meaning (e.g., *idempotency key*, *ring buffer*, *backpressure*).
2. **Define on first use**: Introduce specialized systems, networking, or protocol
   jargon with a short inline parenthetical: `BDP (bandwidth-delay product: max bytes in flight)`.
3. **Zero synonym drift**: Pick one Technical Noun or Technical Verb per concept
   and use it identically throughout the document.
4. **No noun-to-verb abuse**: Do not invent unapproved verbs from technical nouns
   (avoid *architecting*, *provisioning*, *onboarding*, *actioning*).

---

## 4. Authoritative Proofs

Use authoritative primary sources when a document states protocol rules, API
contracts, or compliance claims.

1. **Cite the primary source**: Reference the exact document and section (for
   example, RFC 9110 §14.2, a POSIX manual page, or a vendor specification).
2. **Quote verbatim text only**: Check the raw specification before you quote a
   rule. Never paraphrase text inside quotation marks.
3. **Mark normative force**: State whether a cited clause is mandatory (`MUST`,
   `MUST NOT`), recommended (`SHOULD`), or optional (`MAY`).
4. **Keep proofs targeted**: Include only the proof that supports the technical
   claim. Do not attach unrelated specification text.
5. **Name the source directly**: Use the source name in headings and text (for
   example, `RFC 9110`). Do not write meta-labels such as "Authoritative Proof".

---

## 5. Document-Type Profiles

Apply the STE base across every documentation target using these profile rules:

### Architecture & Design Docs
* **Order**: System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants.
* **Rules**: Descriptive STE caps (<= 25 words/sentence, <= 6 sentences/paragraph); active voice showing which component owns each action.

### READMEs, Setup Guides & CLI Runbooks
* **Order**: What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting.
* **Rules**: Procedural STE caps (<= 20 words/step, imperative lead, 1 command/step); state preconditions *before* the command; place `CAUTION` before destructive commands (`rm`, schema drops, force pushes).

### API & Protocol Docs
* **Order**: Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states.
* **Rules**: Exact field types and normative requirements; avoid ambiguous modals (*may*/*might* when behavior is mandatory); list error codes vertically.

### Code Comments & Docstrings
* **Order**: Purpose / contract -> Preconditions & invariants -> Return/error semantics (and `Safety` block for `unsafe` code).
* **Rules**: Comment **why** (invariants, concurrency guarantees, protocol edge cases), never **what**. Keep sentences active, complete, and under 20–25 words.

---

## 6. Verification Gate (Before Output)

* [ ] Top-down hierarchy preserved (entry/overview -> modules -> details)?
* [ ] Procedural sentences <= 20 words with 1 imperative action?
* [ ] Descriptive sentences <= 25 words and paragraphs <= 6 sentences?
* [ ] Zero semicolons (`;`), zero `-ing` progressive verbs, zero perfect tenses?
* [ ] Active voice used (passive only in descriptions where actor is unknown/irrelevant)?
* [ ] Noun clusters <= 3 words (or broken cleanly with hyphens/prepositions)?
* [ ] Specialized jargon defined inline on first use and 100% consistent?
* [ ] Primary sources (for example, RFC sections) cited with verbatim quotes and normative levels when needed?
* [ ] `WARNING` / `CAUTION` blocks placed *before* risky steps with consequences stated?
