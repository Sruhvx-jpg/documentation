# Profile: Code Comments & Docstrings

Domain: Rust/Go/TS docstrings, inline "why" comments, preconditions, error semantics, and `unsafe` `# Safety` blocks.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `PROF-CODE` | [Code Comments & Docstrings](#prof-code-code-comments--docstrings) | Contract -> preconditions -> error/`Safety` semantics; comment "why", never "what" |

---

## `PROF-CODE`: Code Comments & Docstrings

* **Order**: Purpose / contract -> Preconditions & invariants -> Return/error semantics (and `Safety` block for `unsafe` code).
* **Rules**:
  - Comment **why** (invariants, concurrency guarantees, protocol edge cases), never **what**.
  - Keep sentences active, complete, and under 20–25 words.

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
