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
with strict top-down structure, controlled domain jargon, and concrete
grounded examples.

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
5. **Ground runtime mechanics**: Name concrete data, include short
   inline-annotated code snippets, and walk concrete numerical traces when
   behavior depends on state, buffers, or boundaries.
6. **Attach authoritative proofs**: Cite the primary standard when a claim
   depends on a specification (for example, an RFC section).
7. **Run the Verification Gate**: Check word counts, voice, safety placement,
   concrete grounding, proofs, and list formatting before you finalize output.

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

### Concrete Before / After Rewrites (Base Rules)

#### Noun Clusters (>3 Nouns)
* **Before**: Check the HTTP request header timeout configuration value. *(6-noun cluster)*
* **After**: Check the timeout value for the HTTP request header. *(9 words; max 3 consecutive nouns)*

#### Verb Forms & Voice (Progressive `-ing`, Perfect Tense, Passive)
* **Before**: The worker has been processing jobs and errors are logged by the daemon. *(perfect progressive + passive)*
* **After**: The worker processes jobs. The daemon writes each error to the log. *(simple present; active voice)*

#### Procedural Steps (Condition First, <= 20 Words, 1 Action)
* **Before**: You should initialize the database and run migrations to make sure the schema is properly configured prior to starting the API server. *(22 words; 2 actions; condition at end; filler)*
* **After**:
  > Before you start the API server, do these steps:
  > 1. Create the database.
  > 2. Run the schema migrations.

#### Semicolons & Vertical Lists
* **Before**: The proxy buffers requests; it drops frames that exceed 64 KB, rejects malformed headers, and closes idle sockets after 30 seconds. *(semicolon; 3 inline clauses)*
* **After**:
  > The proxy buffers HTTP requests. It enforces three limits:
  > * It drops frames larger than 64 KB.
  > * It rejects malformed headers.
  > * It closes idle sockets after 30 seconds.

#### Safety Blocks (`WARNING`, `CAUTION`, `NOTE`)
* **Before**: Run `wipe-disk /dev/sdb` to format the drive. Note: this will permanently delete all partitions on the device. *(danger buried after command; wrong severity)*
* **After**:
  > **CAUTION:** Do not run this command on a drive with production data. `wipe-disk` erases all partitions permanently.
  >
  > 1. Run `wipe-disk /dev/sdb`.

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

### Concrete Before / After Examples (Jargon)

#### First-Use Inline Definition
* **Before**: The ingest node writes to the WAL and triggers backpressure when the receiver queue saturates.
* **After**: The ingest node writes each record to the WAL (write-ahead log: an append-only crash recovery file). When the receiver buffer fills, the node applies backpressure (a slow-down signal to the sender).

#### Zero Synonym Drift
* **Before**: Parse the payload first. Validate the request body size. Hash the message blob before storage. *(three names for one object)*
* **After**: Parse the request body first. Check the size of the request body. Compute the SHA-256 hash of the request body before you store it.

#### No Noun-to-Verb Abuse
* **Before**: Provision the cluster before onboarding new tenants.
* **After**: Create the cluster before you add new tenants.

---

## 4. Concrete Grounded Explanations (Data, Annotated Code & Numerical Traces)

When a document explains a function, buffer, queue, state machine, or protocol
mechanism, do not wave hands with abstract labels. Ground the explanation in
three concrete parts and keep every prose sentence inside STE limits:

1. **Name concrete data and conditions first**: Name the exact unit of data
   (for example, `a 512-byte log line` or `a 16-byte frame header`), never vague
   words such as `an event`, `data`, or `trigger check`. State the plain-English
   purpose and trigger condition up front.
2. **Show a short inline-annotated code snippet**: Present only the core lines
   of the function. Add short inline plain-English comments that explain the
   exact state change or invariant on each critical line.
3. **Walk a concrete numerical trace**: Trace actual numbered items, queue
   counts, or byte offsets (for example, `Line #1 -> #2 -> #99 -> #100`) so
   boundary behavior and latency spikes become obvious immediately.

### Concrete Before / After Example (Runtime Mechanics)

#### Before (Abstract Hand-Waving)
> The flusher handles incoming events and uses a trigger check to periodically persist buffered data to storage when the threshold has been reached.

#### After (Grounded STE + Inline-Annotated Snippet + Numerical Trace)

`BatchFlusher` accepts 512-byte log lines in RAM and writes them to disk in 100-line batches. It flushes the buffer to disk only when the buffer holds 100 lines.

```rust
/// Appends one 512-byte log line and flushes to disk every 100 lines.
pub fn push(&mut self, line: &[u8; 512]) -> io::Result<()> {
    self.buf.extend_from_slice(line);  // Copy 512 bytes into RAM (no disk I/O yet)
    self.count += 1;                   // Track buffered line count
    if self.count == 100 {             // Flush at exact limit: 100 lines (51,200 bytes)
        self.disk.write_all(&self.buf)?; // Write all 51,200 bytes in one syscall
        self.disk.sync_data()?;        // Wait for disk fsync (~5 ms latency spike)
        self.buf.clear();              // Reset RAM buffer to 0 bytes
        self.count = 0;                // Reset line counter to 0
    }
    Ok(())
}
```

Concrete trace (`capacity = 100 lines`):

```text
Line #1   -> count = 1   (512 bytes in RAM)    -> returns in ~100 ns
Line #2   -> count = 2   (1,024 bytes in RAM)  -> returns in ~100 ns
...
Line #99  -> count = 99  (50,688 bytes in RAM) -> returns in ~100 ns
Line #100 -> count = 100 (51,200 bytes in RAM) -> writes 51,200 bytes + fsync (~5 ms), resets count and buf to 0
Line #101 -> count = 1   (512 bytes in RAM)    -> returns in ~100 ns
```

---

## 5. Authoritative Proofs

Use authoritative primary sources when a document states protocol rules, API
contracts, or compliance claims.

1. **Cite the primary source**: Reference the exact document and section (for
   example, RFC 9112 §3.2, a POSIX manual page, or a vendor specification).
2. **Quote verbatim text only**: Check the raw specification before you quote a
   rule. Never paraphrase text inside quotation marks.
3. **Mark normative force**: State whether a cited clause is mandatory (`MUST`,
   `MUST NOT`), recommended (`SHOULD`), or optional (`MAY`).
4. **Keep proofs targeted**: Include only the proof that supports the technical
   claim. Do not attach unrelated specification text.
5. **Name the source directly**: Use the source name in headings and text (for
   example, `RFC 9112`). Do not write meta-labels such as "Authoritative Proof".

### Concrete Before / After Example (Specification Citation)

#### Before (Meta-Label, Paraphrased Quote, Blurry Modality)
> ### Authoritative Proof
> RFC 9112 says that servers should probably reject requests without a `Host` header because "HTTP/1.1 requests must have one valid Host header."

#### After (Direct Source Name, Verified Verbatim Quote, Exact Normative Level)
> ### RFC 9112 §3.2 — Host Header Validation
> The HTTP/1.1 parser rejects any request that omits a `Host` header, repeats `Host`, or carries an invalid `Host` value. This rule is mandatory (`MUST`):
>
> > "A server MUST respond with a 400 (Bad Request) status code to any HTTP/1.1 request message that lacks a Host header field and to any request message that contains more than one Host header field line or a Host header field with an invalid field value." — RFC 9112 §3.2

---

## 6. Document-Type Profiles

Apply the STE base across every documentation target using these profile rules
and concrete templates.

### 6.1 Architecture & Design Docs
* **Order**: System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants.
* **Rules**: Descriptive STE caps (<= 25 words/sentence, <= 6 sentences/paragraph); active voice that names the component for each action; include numerical capacity traces for queues, caches, or rate limits.

#### Before (Bottom-Up, Passive, Vague)
> Storage shards are written to by the compaction thread after memtables have been flushed. Requests are initially received by an edge listener which forwards them into a queue that can become saturated under load.

#### After (Top-Down STE + Concrete Backpressure Trace)
> #### Write Path Overview
> 1. **Edge Listener** accepts client `PUT` requests over TCP and parses each request frame.
> 2. **Write Queue** holds up to 1,024 parsed write records in RAM.
> 3. **Storage Engine** drains records from the Write Queue into a memtable (an in-memory sorted write table).
>
> #### Backpressure Trace (Queue Capacity = 1,024 Records)
> When the Storage Engine stalls on a disk flush, the Write Queue fills:
> * Record #1 to #1,024 -> Edge Listener appends each record to the Write Queue and returns `202 Accepted`.
> * Record #1,025 -> Write Queue is full. Edge Listener rejects the request immediately with `503 Service Unavailable`.
>
> #### Failure Invariant
> The Edge Listener never drops an acknowledged record. It returns `202 Accepted` only after the Write Queue stores the record.

---

### 6.2 READMEs, Setup Guides & CLI Runbooks
* **Order**: What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting.
* **Rules**: Procedural STE caps (<= 20 words/step, imperative lead, 1 command/step); state preconditions *before* the command; place `CAUTION` before destructive commands (`rm`, schema drops, force pushes).

#### Before (Dense Paragraph, Multiple Commands, Buried Warning)
> To get started, you should clone the repo, configure your environment variables properly, and run the reset script to clear out old data before starting the server. Note: running `make db-reset` will wipe your local database tables.

#### After (Imperative STE + `CAUTION` Before Destructive Step)
> #### Prerequisites
> * Go 1.23 or newer
> * PostgreSQL 16 on `localhost:5432`
>
> #### Local Setup
> 1. Clone the repository:
>    ```bash
>    git clone https://example.com/org/ingest-api.git
>    ```
> 2. Copy the sample environment file to `.env`:
>    ```bash
>    cp .env.example .env
>    ```
> 3. Set `DATABASE_URL` in `.env` to your local PostgreSQL address.
>
> > **CAUTION:** Do not point `DATABASE_URL` at production. `make db-reset` drops all tables and erases all stored rows permanently.
>
> 4. Reset the local schema:
>    ```bash
>    make db-reset
>    ```
> 5. Start the API server:
>    ```bash
>    go run ./cmd/server
>    ```
> 6. Check the health endpoint:
>    ```bash
>    curl -f http://localhost:8080/healthz
>    ```

---

### 6.3 API & Protocol Docs
* **Order**: Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states.
* **Rules**: Exact field types and normative requirements; avoid ambiguous modals (*may*/*might* when behavior is mandatory); list error codes vertically; add a wire-level byte or frame trace for edge cases.

#### Before (Ambiguous Modals, Inline Errors, Unverified Spec Reference)
> `POST /v1/objects` may accept a `Content-Length` or chunked body. If you send both, the server might reject it or ignore `Content-Length` per HTTP specs. Errors include 400 for bad headers, 413 if it is too large, and 500 for internal issues.

#### After (Exact Headers, Verified RFC 9112 §6.3 Rule, Vertical Errors & Wire Trace)
> #### `POST /v1/objects` — Upload Object
> This endpoint stores one binary object in the active bucket.
>
> ##### Required Headers
> * `Host`: Target authority (mandatory under RFC 9112 §3.2).
> * `Content-Length`: Exact body size in bytes (`0` to `104857600`, 100 MiB max).
>
> ##### Framing Rule (RFC 9112 §6.3)
> This server rejects any request that carries both `Transfer-Encoding` and `Content-Length`. This check blocks HTTP request smuggling (a framing mismatch attack between proxies and origin servers).
>
> > "If a message is received with both a Transfer-Encoding and a Content-Length header field, the Transfer-Encoding overrides the Content-Length." — RFC 9112 §6.3
>
> ##### Error Responses
> * `400 Bad Request`: The request omits `Host`, sends an invalid `Content-Length`, or sends both `Transfer-Encoding` and `Content-Length`.
> * `413 Content Too Large`: `Content-Length` is more than `104857600` bytes.
> * `500 Internal Server Error`: The storage node failed to write the object or compute its checksum.
>
> ##### Wire Trace (Rejected Dual-Framing Request)
> ```text
> Client -> Server:
>   POST /v1/objects HTTP/1.1\r\n
>   Host: storage.internal\r\n
>   Content-Length: 12\r\n
>   Transfer-Encoding: chunked\r\n\r\n
> Parser check: both Content-Length and Transfer-Encoding exist -> reject before body read
> Server -> Client:
>   HTTP/1.1 400 Bad Request\r\n
>   Connection: close\r\n\r\n
> ```

---

### 6.4 Code Comments & Docstrings
* **Order**: Purpose / contract -> Preconditions & invariants -> Return/error semantics (and `Safety` block for `unsafe` code).
* **Rules**: Comment **why** (invariants, concurrency guarantees, protocol edge cases), never **what**. Keep sentences active, complete, and under 20–25 words.

#### Before ("What" Comments, Vague `unsafe` Note)
```rust
// Gets a slice from the ring buffer
// Uses unsafe for speed
pub unsafe fn read_contiguous(&self, len: usize) -> &[u8] {
    // Create slice from raw pointer
    let ptr = self.buf.as_ptr().add(self.head);
    // Return the slice
    std::slice::from_raw_parts(ptr, len)
}
```

#### After (Contract, Preconditions, `Safety` Block, Inline "Why" Comments)
```rust
/// Returns a contiguous slice of `len` unread bytes from the ring buffer.
///
/// # Preconditions
/// * `self.head + len <= self.cap` (the read does not wrap past buffer end).
/// * At least `len` initialized bytes start at `self.head`.
///
/// # Safety
/// The caller must guarantee both preconditions above and hold a shared
/// borrow of `self` with no concurrent mutable writer. Violation causes
/// an out-of-bounds memory read or a data race.
pub unsafe fn read_contiguous(&self, len: usize) -> &[u8] {
    // Offset into the contiguous tail region before the wrap boundary.
    let ptr = self.buf.as_ptr().add(self.head);
    // Safe when preconditions hold: ptr..ptr+len stays inside one allocation.
    std::slice::from_raw_parts(ptr, len)
}
```

---

## 7. Verification Gate (Before Output)

* [ ] Top-down hierarchy preserved (entry/overview -> modules -> details)?
* [ ] Procedural sentences <= 20 words with 1 imperative action?
* [ ] Descriptive sentences <= 25 words and paragraphs <= 6 sentences?
* [ ] Zero semicolons (`;`), zero `-ing` progressive verbs, zero perfect tenses?
* [ ] Active voice used (passive only in descriptions where actor is unknown/irrelevant)?
* [ ] Noun clusters <= 3 words (or broken cleanly with hyphens/prepositions)?
* [ ] Specialized jargon defined inline on first use and 100% consistent?
* [ ] Runtime mechanics grounded with concrete data, short inline-annotated code, and numerical traces where helpful?
* [ ] Primary sources (for example, RFC sections) cited with verbatim quotes and normative levels when needed?
* [ ] `WARNING` / `CAUTION` blocks placed *before* risky steps with consequences stated?
