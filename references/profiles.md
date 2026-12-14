# Document-Type Profiles & Templates

Concrete Before/After examples for all four documentation profiles. Apply alongside the core ASD-STE100 rules in `../SKILL.md`.

## Index

| Profile | Order |
| --- | --- |
| [1. Architecture & Design Docs](#1-architecture--design-docs) | System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants |
| [2. READMEs, Setup Guides & CLI Runbooks](#2-readmes-setup-guides--cli-runbooks) | What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting |
| [3. API & Protocol Docs](#3-api--protocol-docs) | Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states |
| [4. Code Comments & Docstrings](#4-code-comments--docstrings) | Purpose / contract -> Preconditions & invariants -> Return/error semantics (`# Safety` for `unsafe`) |

---

## 1. Architecture & Design Docs

* **Order**: System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants.
* **Rules**: Descriptive STE caps (<= 25 words/sentence, <= 6 sentences/paragraph); active voice that names the component for each action; include numerical capacity traces for queues, caches, or rate limits.

### Before (Bottom-Up, Passive, Vague)
> Storage shards are written to by the compaction thread after memtables have been flushed. Requests are initially received by an edge listener which forwards them into a queue that can become saturated under load.

### After (Top-Down STE + Concrete Backpressure Trace)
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

## 2. READMEs, Setup Guides & CLI Runbooks

* **Order**: What it does -> Prerequisites -> Quickstart steps -> Configuration -> Troubleshooting.
* **Rules**: Procedural STE caps (<= 20 words/step, imperative lead, 1 command/step); state preconditions *before* the command; place `CAUTION` before destructive commands (`rm`, schema drops, force pushes).

### Before (Dense Paragraph, Multiple Commands, Buried Warning)
> To get started, you should clone the repo, configure your environment variables properly, and run the reset script to clear out old data before starting the server. Note: running `make db-reset` will wipe your local database tables.

### After (Imperative STE + `CAUTION` Before Destructive Step)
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

## 3. API & Protocol Docs

* **Order**: Endpoint / frame overview -> Auth & headers -> Request/wire schema -> Response & error states.
* **Rules**: Exact field types and normative requirements; avoid ambiguous modals (*may*/*might* when behavior is mandatory); list error codes vertically; add a wire-level byte or frame trace for edge cases.

### Before (Ambiguous Modals, Inline Errors, Unverified Spec Reference)
> `POST /v1/objects` may accept a `Content-Length` or chunked body. If you send both, the server might reject it or ignore `Content-Length` per HTTP specs. Errors include 400 for bad headers, 413 if it is too large, and 500 for internal issues.

### After (Exact Headers, Verified RFC 9112 §6.3 Rule, Vertical Errors & Wire Trace)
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

## 4. Code Comments & Docstrings

* **Order**: Purpose / contract -> Preconditions & invariants -> Return/error semantics (and `Safety` block for `unsafe` code).
* **Rules**: Comment **why** (invariants, concurrency guarantees, protocol edge cases), never **what**. Keep sentences active, complete, and under 20–25 words.

### Before ("What" Comments, Vague `unsafe` Note)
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

### After (Contract, Preconditions, `Safety` Block, Inline "Why" Comments)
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
