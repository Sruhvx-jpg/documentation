# Profile: Architecture & Design Docs

Domain: System design specs, RFC/ADR architecture docs, write/read path overviews, backpressure and capacity traces.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `PROF-ARCH` | [Architecture & Design Docs](#prof-arch-architecture--design-docs) | Top-down order, active component voice, numerical capacity traces |

---

## `PROF-ARCH`: Architecture & Design Docs

* **Order**: System boundary / goal -> Top-level components -> Control & data flow -> Failure modes & invariants.
* **Rules**:
  - Descriptive STE caps (<= 25 words/sentence, <= 6 sentences/paragraph).
  - Active voice that names the component for each action.
  - Include numerical capacity traces for queues, caches, or rate limits.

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
