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

## Authoring Pipeline (Top-Down)

1. **Identify the document profile**: Architecture/Design, README/Runbook, API/Protocol, or Code Comments/Docstrings.
2. **Load only the needed reference file(s)** from the Domain Index below (progressive disclosure).
3. **Organize top-down**: Start at the system boundary or entry point, then move to modules, interfaces, and leaf details. Never explain bottom-up.
4. **Apply ASD-STE100 Issue 9 rules**: Enforce sentence limits, active/imperative voice, restricted verb forms, and banned punctuation.
5. **Gate domain jargon & ground mechanics**: Define specialized terms inline on first use, name concrete data, show short inline-annotated snippets, and walk numerical traces when behavior depends on state, buffers, or boundaries.
6. **Attach primary-source proofs**: Cite the primary standard directly (for example, an RFC section) with verbatim quotes and normative levels when a claim depends on a specification.
7. **Run the Verification Gate**: Check every item in [verification-gate.md](./references/verification-gate.md) before finalizing output.

---

## Domain Index

| Domain | Reference File | IDs | Load When Working On |
| --- | --- | --- | --- |
| **STE100 Base Rules** | [references/ste100-base-rules.md](./references/ste100-base-rules.md) | `STE-01`..`STE-09` | Any documentation task (caps, grammar, voice, safety blocks, rewrites) |
| **Bloat-to-STE Swaps** | [references/ste100-word-swaps.md](./references/ste100-word-swaps.md) | `SWAP-01`..`SWAP-02` | Simplifying or auditing verbose prose, verbs, connectors, and modifiers |
| **Jargon, Grounding & Proofs** | [references/jargon-and-grounding.md](./references/jargon-and-grounding.md) | `GRD-01`..`GRD-05` | Defining jargon, writing runtime traces/snippets, or citing RFCs/specs |
| **Architecture & Design** | [references/profile-architecture.md](./references/profile-architecture.md) | `PROF-ARCH` | Architecture specs, design docs, data/control flow, capacity traces |
| **READMEs & CLI Runbooks** | [references/profile-readme-runbook.md](./references/profile-readme-runbook.md) | `PROF-RUN` | READMEs, setup guides, onboarding docs, destructive CLI runbooks |
| **API & Protocol Docs** | [references/profile-api-protocol.md](./references/profile-api-protocol.md) | `PROF-API` | HTTP/RPC API docs, wire framing rules, error tables, wire traces |
| **Code Comments & Docstrings** | [references/profile-code-comments.md](./references/profile-code-comments.md) | `PROF-CODE` | Function/module docstrings, inline "why" comments, `unsafe` `# Safety` blocks |
| **Verification Gate** | [references/verification-gate.md](./references/verification-gate.md) | Checklist | Final pre-output audit of every created or edited document |

---

## Master Rule Index

### ASD-STE100 Base Rules (`references/ste100-base-rules.md`)
- `STE-01`: Words (One Word, One Meaning)
- `STE-02`: Multi-Word Nouns (<= 3 consecutive nouns)
- `STE-03`: Verbs & Voice (Allowed/banned forms, active voice)
- `STE-04`: Sentences & Vertical Lists (Complete sentences, 3+ items -> vertical list)
- `STE-05`: Procedural Writing (Imperative lead, condition first, 1 action, <= 20 words)
- `STE-06`: Descriptive Writing (General-to-specific, <= 25 words, <= 6 sentences)
- `STE-07`: Safety Instructions (`WARNING`, `CAUTION`, `NOTE` placement & severity)
- `STE-08`: Punctuation & Word Count (No `;`, hyphenated groups = 1 word, no nested parens)
- `STE-09`: Writing Practices (No idioms, phrasal verbs, or stylistic synonyms)

### Bloat-to-STE Word Swaps (`references/ste100-word-swaps.md`)
- `SWAP-01`: Action & State Verbs (19 swaps)
- `SWAP-02`: Connectors, Prepositions & Modifiers (9 swaps)

### Jargon Governance, Grounding & Proofs (`references/jargon-and-grounding.md`)
- `GRD-01`: Earned Precision & First-Use Inline Definition
- `GRD-02`: Zero Synonym Drift
- `GRD-03`: No Noun-to-Verb Abuse
- `GRD-04`: Concrete Grounded Explanations (Data, Annotated Code & Numerical Traces)
- `GRD-05`: Authoritative Proofs & Primary Sources (Verbatim Quotes, Normative Force, Direct Source Names)

### Document-Type Profiles
- `PROF-ARCH`: Architecture & Design Docs (`references/profile-architecture.md`)
- `PROF-RUN`: READMEs, Setup Guides & CLI Runbooks (`references/profile-readme-runbook.md`)
- `PROF-API`: API & Protocol Docs (`references/profile-api-protocol.md`)
- `PROF-CODE`: Code Comments & Docstrings (`references/profile-code-comments.md`)
