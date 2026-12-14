# Jargon Governance, Concrete Grounding & Authoritative Proofs

Domain: Controlling Technical Nouns/Verbs, grounding runtime mechanics with concrete data, annotated code snippets, and numerical traces, and citing primary specifications verbatim.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `GRD-01` | [Earned Precision & First-Use Inline Definition](#grd-01-earned-precision--first-use-inline-definition) | Define specialized terms inline on first use |
| `GRD-02` | [Zero Synonym Drift](#grd-02-zero-synonym-drift) | Use one consistent term per concept across the document |
| `GRD-03` | [No Noun-to-Verb Abuse](#grd-03-no-noun-to-verb-abuse) | Never invent verbs from technical nouns |
| `GRD-04` | [Concrete Grounded Explanations](#grd-04-concrete-grounded-explanations-data-annotated-code--numerical-traces) | Concrete data + short inline-annotated snippet + numerical trace |
| `GRD-05` | [Authoritative Proofs & Primary Sources](#grd-05-authoritative-proofs--primary-sources) | Direct source name, verbatim quote, normative level, no meta-labels |

---

## `GRD-01`: Earned Precision & First-Use Inline Definition

Domain **Technical Nouns** (Issue 9 terminology) and **Technical Verbs** are permitted for systems, networking, storage, and software engineering under these controls:
* **Earned precision only**: Use a technical term only when plain English loses exact specification meaning (e.g., *idempotency key*, *ring buffer*, *backpressure*).
* **Define on first use**: Introduce specialized systems, networking, or protocol jargon with a short inline parenthetical: `BDP (bandwidth-delay product: max bytes in flight)`.

* **Before**: The ingest node writes to the WAL and triggers backpressure when the receiver queue saturates.
* **After**: The ingest node writes each record to the WAL (write-ahead log: an append-only crash recovery file). When the receiver buffer fills, the node applies backpressure (a slow-down signal to the sender).

---

## `GRD-02`: Zero Synonym Drift

* Pick one Technical Noun or Technical Verb per concept and use it identically throughout the document.

* **Before**: Parse the payload first. Validate the request body size. Hash the message blob before storage. *(three names for one object)*
* **After**: Parse the request body first. Check the size of the request body. Compute the SHA-256 hash of the request body before you store it.

---

## `GRD-03`: No Noun-to-Verb Abuse

* Do not invent unapproved verbs from technical nouns (avoid *architecting*, *provisioning*, *onboarding*, *actioning*).

* **Before**: Provision the cluster before onboarding new tenants.
* **After**: Create the cluster before you add new tenants.

---

## `GRD-04`: Concrete Grounded Explanations (Data, Annotated Code & Numerical Traces)

When a document explains a function, buffer, queue, state machine, or protocol mechanism, do not wave hands with abstract labels. Ground the explanation in three concrete parts and keep every prose sentence inside STE limits:

1. **Name concrete data and conditions first**: Name the exact unit of data (for example, `a 512-byte log line` or `a 16-byte frame header`), never vague words such as `an event`, `data`, or `trigger check`. State the plain-English purpose and trigger condition up front.
2. **Show a short inline-annotated code snippet**: Present only the core lines of the function. Add short inline plain-English comments that explain the exact state change or invariant on each critical line.
3. **Walk a concrete numerical trace**: Trace actual numbered items, queue counts, or byte offsets (for example, `Line #1 -> #2 -> #99 -> #100`) so boundary behavior and latency spikes become obvious immediately.

### Before (Abstract Hand-Waving)
> The flusher handles incoming events and uses a trigger check to periodically persist buffered data to storage when the threshold has been reached.

### After (Grounded STE + Inline-Annotated Snippet + Numerical Trace)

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

## `GRD-05`: Authoritative Proofs & Primary Sources

Use authoritative primary sources when a document states protocol rules, API contracts, or compliance claims:

1. **Cite the primary source**: Reference the exact document and section (for example, RFC 9112 §3.2, a POSIX manual page, or a vendor specification).
2. **Quote verbatim text only**: Check the raw specification before you quote a rule. Never paraphrase text inside quotation marks.
3. **Mark normative force**: State whether a cited clause is mandatory (`MUST`, `MUST NOT`), recommended (`SHOULD`), or optional (`MAY`).
4. **Keep proofs targeted**: Include only the proof that supports the technical claim. Do not attach unrelated specification text.
5. **Name the source directly**: Use the source name in headings and text (for example, `RFC 9112`). Do not write meta-labels such as "Authoritative Proof".

### Before (Meta-Label, Paraphrased Quote, Blurry Modality)
> ### Authoritative Proof
> RFC 9112 says that servers should probably reject requests without a `Host` header because "HTTP/1.1 requests must have one valid Host header."

### After (Direct Source Name, Verified Verbatim Quote, Exact Normative Level)
> ### RFC 9112 §3.2 — Host Header Validation
> The HTTP/1.1 parser rejects any request that omits a `Host` header, repeats `Host`, or carries an invalid `Host` value. This rule is mandatory (`MUST`):
>
> > "A server MUST respond with a 400 (Bad Request) status code to any HTTP/1.1 request message that lacks a Host header field and to any request message that contains more than one Host header field line or a Host header field with an invalid field value." — RFC 9112 §3.2
