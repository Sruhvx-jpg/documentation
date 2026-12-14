# ASD-STE100 Word Swaps & Base Rule Rewrites

Reference tables for replacing bloated wording with ASD-STE100 Issue 9 equivalents, plus concrete Before/After rewrites for core STE grammar rules.

---

## 1. Common Bloat-to-STE Swaps

Use the exact STE-approved equivalent that fits the context. If a direct swap reads awkwardly, rewrite the sentence around a concrete active verb.

### Action & State Verbs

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

### Connectors, Prepositions & Modifiers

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

## 2. Concrete Before / After Rewrites (Base Rules)

### Noun Clusters (>3 Nouns)
* **Before**: Check the HTTP request header timeout configuration value. *(6-noun cluster)*
* **After**: Check the timeout value for the HTTP request header. *(9 words; max 3 consecutive nouns)*

### Verb Forms & Voice (Progressive `-ing`, Perfect Tense, Passive)
* **Before**: The worker has been processing jobs and errors are logged by the daemon. *(perfect progressive + passive)*
* **After**: The worker processes jobs. The daemon writes each error to the log. *(simple present; active voice)*

### Procedural Steps (Condition First, <= 20 Words, 1 Action)
* **Before**: You should initialize the database and run migrations to make sure the schema is properly configured prior to starting the API server. *(22 words; 2 actions; condition at end; filler)*
* **After**:
  > Before you start the API server, do these steps:
  > 1. Create the database.
  > 2. Run the schema migrations.

### Semicolons & Vertical Lists
* **Before**: The proxy buffers requests; it drops frames that exceed 64 KB, rejects malformed headers, and closes idle sockets after 30 seconds. *(semicolon; 3 inline clauses)*
* **After**:
  > The proxy buffers HTTP requests. It enforces three limits:
  > * It drops frames larger than 64 KB.
  > * It rejects malformed headers.
  > * It closes idle sockets after 30 seconds.

### Safety Blocks (`WARNING`, `CAUTION`, `NOTE`)
* **Before**: Run `wipe-disk /dev/sdb` to format the drive. Note: this will permanently delete all partitions on the device. *(danger buried after command; wrong severity)*
* **After**:
  > **CAUTION:** Do not run this command on a drive with production data. `wipe-disk` erases all partitions permanently.
  >
  > 1. Run `wipe-disk /dev/sdb`.
