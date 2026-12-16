# Jargon, Concrete Grounding & Primary-Source Proof Examples

Concrete Before/After examples for controlled technical jargon, runtime traces with inline-annotated code, and verified specification quotes.

---

## 1. Domain Jargon Governance

### No Short Forms (Be Explicit)
* **Before**: The scheduled MPU GC reaps orphaned MPU sessions older than 24 hours.
* **After**: The scheduled Multipart Upload garbage collection sweep aborts abandoned Multipart Upload sessions older than 24 hours.

### First-Use Inline Definition
* **Before**: The ingest node writes to the WAL and triggers backpressure when the receiver queue saturates.
* **After**: The ingest node writes each record to the write-ahead log (an append-only crash recovery file). When the receiver buffer fills, the node applies backpressure (a slow-down signal to the sender).

### Zero Synonym Drift
* **Before**: Parse the payload first. Validate the request body size. Hash the message blob before storage. *(three names for one object)*
* **After**: Parse the request body first. Check the size of the request body. Compute the SHA-256 hash of the request body before you store it.

### No Noun-to-Verb Abuse
* **Before**: Provision the cluster before onboarding new tenants.
* **After**: Create the cluster before you add new tenants.

### Self-Explanatory Words or Inline `(Short Explanation)`
* **Before**: The cache runs a synchronous lease-sweep barrier on every lookup.
* **After (plain words)**: On every lookup, the cache pauses the read to delete expired keys first.
* **After (with inline explanation)**: On every lookup, the cache runs an eager eviction pass (a step that deletes expired keys before the read returns).

### Literal Mechanics Only (No Analogies)
* **Before**: A semaphore works like a nightclub bouncer who lets in only 10 guests and makes everyone else wait outside.
* **After**: A semaphore holds an integer counter set to 10. Each worker decrements the counter before it enters and increments the counter when it exits. When the counter reaches 0, additional workers wait until a slot opens.

### Single-Paragraph Explanations vs. Component/Benefit Bullets
* **Before (explanation split into a numbered list)**:
  1. The worker pulls a job from the queue.
  2. It acquires a lock on the target row.
  3. It writes the new status to disk.
  4. It releases the lock when the write finishes.
* **After (one cohesive paragraph)**: The worker pulls a job from the queue, locks the target row, and writes the new status to disk. After the disk write finishes, the worker releases the lock so the next worker can update the same row.
* **Allowed bullet list (short, self-explanatory components or benefits with inline jargon definitions)**:
  * **Connection pool**: Reuses open database sockets across queries.
  * **Write-ahead log (an append-only crash recovery file)**: Protects committed writes after a power loss.

---

## 2. Concrete Grounded Runtime Mechanics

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

## 3. Primary-Source Specification Citation

### Before (Meta-Label, Paraphrased Quote, Blurry Modality)
> ### Authoritative Proof
> RFC 9112 says that servers should probably reject requests without a `Host` header because "HTTP/1.1 requests must have one valid Host header."

### After (Direct Source Name, Verified Verbatim Quote, Exact Normative Level)
> ### RFC 9112 §3.2 — Host Header Validation
> The HTTP/1.1 parser rejects any request that omits a `Host` header, repeats `Host`, or carries an invalid `Host` value. This rule is mandatory (`MUST`):
>
> > "A server MUST respond with a 400 (Bad Request) status code to any HTTP/1.1 request message that lacks a Host header field and to any request message that contains more than one Host header field line or a Host header field with an invalid field value." — RFC 9112 §3.2
