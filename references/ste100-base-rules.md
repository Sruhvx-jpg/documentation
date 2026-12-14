# ASD-STE100 (Issue 9) Base Rules

Domain: Mandatory Simplified Technical English (STE) Issue 9 hard caps, grammar/voice rules (Sections 1–9), safety instruction blocks, and concrete before/after rewrites.

## Hard Caps & Structural Limits

| Element | Rule / Limit |
| :--- | :--- |
| **Procedural sentence** | Max **20 words**; **1 instruction** per sentence (exception: tightly coupled simultaneous actions). |
| **Descriptive sentence** | Max **25 words**. |
| **Paragraph length** | Max **6 sentences**; strictly **1 topic** per paragraph. |
| **Noun cluster** | Max **3 nouns** in a row (unless an established Technical Noun). |
| **Semicolons (`;`)** | **Banned.** Split into separate sentences or a vertical list. |
| **Hyphenated words** | Count as **1 word** toward sentence word limits. |

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `STE-01` | [Words (One Word, One Meaning)](#ste-01-words-one-word-one-meaning) | Single consistent meaning/POS; zero filler qualifiers |
| `STE-02` | [Multi-Word Nouns](#ste-02-multi-word-nouns) | Max 3 consecutive nouns; split with prepositions or hyphens |
| `STE-03` | [Verbs & Voice](#ste-03-verbs--voice) | Allowed/banned verb forms; active voice default |
| `STE-04` | [Sentences & Vertical Lists](#ste-04-sentences--vertical-lists) | Complete grammatical sentences; 3+ items as vertical list |
| `STE-05` | [Procedural Writing](#ste-05-procedural-writing) | Imperative lead, condition first, 1 action, <= 20 words |
| `STE-06` | [Descriptive Writing](#ste-06-descriptive-writing) | General-to-specific, <= 25 words/sentence, <= 6 sentences/paragraph |
| `STE-07` | [Safety Instructions](#ste-07-safety-instructions-warning-caution-note) | Place `WARNING`/`CAUTION` before risky steps with consequences |
| `STE-08` | [Punctuation & Word Count](#ste-08-punctuation--word-count) | No semicolons (`;`), hyphenated groups = 1 word, no nested parens |
| `STE-09` | [Writing Practices](#ste-09-writing-practices) | Avoid idioms, phrasal verbs, and stylistic synonyms |

---

## `STE-01`: Words (One Word, One Meaning)

* Use plain, unambiguous words in a single consistent meaning and part of speech.
* Cut filler and vague qualifiers (*basically*, *simply*, *easily*, *properly*, *various*).

---

## `STE-02`: Multi-Word Nouns

* Never stack more than **3 nouns** consecutively (unless an established Technical Noun).
* Break up longer clusters with prepositions (`of`, `for`, `with`, `on`) or hyphens to lock modifier grouping.

* **Before**: Check the HTTP request header timeout configuration value. *(6-noun cluster)*
* **After**: Check the timeout value for the HTTP request header. *(9 words; max 3 consecutive nouns)*

---

## `STE-03`: Verbs & Voice

* **Allowed verb forms**: Infinitive (`to check`), imperative (`Check`), simple present (`checks`), simple past (`checked`), future with `will` (`will check`), and past participle **only as an adjective** (e.g., *the locked buffer*).
* **Banned verb forms**: Progressive/continuous (`-ing` verbs such as *is running*), perfect tenses (`has failed`, `had closed`), and nouns turned into verbs.
* **Voice**: Use **active voice** (imperative mood for procedures). Passive voice is allowed only in descriptive text when the actor is unknown or irrelevant.

* **Before**: The worker has been processing jobs and errors are logged by the daemon. *(perfect progressive + passive)*
* **After**: The worker processes jobs. The daemon writes each error to the log. *(simple present; active voice)*

---

## `STE-04`: Sentences & Vertical Lists

* Write complete grammatical sentences. Keep articles (`a`, `an`, `the`) and connecting words (no telegraphic style).
* Convert sentences with 3+ items, branches, or options into **vertical lists**.

* **Before**: The proxy buffers requests; it drops frames that exceed 64 KB, rejects malformed headers, and closes idle sockets after 30 seconds. *(semicolon; 3 inline clauses)*
* **After**:
  > The proxy buffers HTTP requests. It enforces three limits:
  > * It drops frames larger than 64 KB.
  > * It rejects malformed headers.
  > * It closes idle sockets after 30 seconds.

---

## `STE-05`: Procedural Writing

* Begin every step with an **imperative verb**.
* Put conditions, triggers, or locations **before** the action (*"If the checksum fails, discard the packet."*).
* Keep to **1 instruction** per sentence (<= 20 words).

* **Before**: You should initialize the database and run migrations to make sure the schema is properly configured prior to starting the API server. *(22 words; 2 actions; condition at end; filler)*
* **After**:
  > Before you start the API server, do these steps:
  > 1. Create the database.
  > 2. Run the schema migrations.

---

## `STE-06`: Descriptive Writing

* Introduce concepts from general to specific.
* Stay within **25 words** per sentence and **6 sentences** per paragraph.

---

## `STE-07`: Safety Instructions (`WARNING`, `CAUTION`, `NOTE`)

* Always place `WARNING` and `CAUTION` blocks **before** the step they govern.
* **`WARNING`**: Risk of **death or severe injury** to personnel.
* **`CAUTION`**: Risk of **damage to hardware, software, or data**.
* **`NOTE`**: Non-safety supplementary information only.
* Start `WARNING` / `CAUTION` with a direct command or condition, and state the exact consequence.

* **Before**: Run `wipe-disk /dev/sdb` to format the drive. Note: this will permanently delete all partitions on the device. *(danger buried after command; wrong severity)*
* **After**:
  > **CAUTION:** Do not run this command on a drive with production data. `wipe-disk` erases all partitions permanently.
  >
  > 1. Run `wipe-disk /dev/sdb`.

---

## `STE-08`: Punctuation & Word Count

* **No semicolons (`;`)**.
* Use hyphens to bind compound modifiers; count each hyphenated group as **1 word**.
* Avoid nested parentheses; split explanations into separate sentences.

---

## `STE-09`: Writing Practices

* Avoid idioms, phrasal verbs (*set up* -> *configure* / *install* where clearer), and stylistic synonyms.
* If a word-for-word swap reads poorly, rewrite the sentence around a direct active verb.
