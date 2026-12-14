# Documentation Verification Gate

Run this gate before finalizing any created, rewritten, or audited documentation.

## Checklist

- [ ] **Top-Down Hierarchy**: Entry/overview -> modules -> leaf details preserved?
- [ ] **Procedural Caps**: Procedural sentences <= 20 words with 1 imperative action and condition first? (`STE-05`)
- [ ] **Descriptive Caps**: Descriptive sentences <= 25 words and paragraphs <= 6 sentences? (`STE-06`)
- [ ] **Banned Forms & Punctuation**: Zero semicolons (`;`), zero `-ing` progressive verbs, zero perfect tenses? (`STE-03`, `STE-08`)
- [ ] **Active Voice**: Active voice used (passive only in descriptions where actor is unknown/irrelevant)? (`STE-03`)
- [ ] **Noun Clusters**: Noun clusters <= 3 words (or broken cleanly with hyphens/prepositions)? (`STE-02`)
- [ ] **Jargon Governance**: Specialized jargon defined inline on first use and 100% consistent with zero synonym drift? (`GRD-01`, `GRD-02`, `GRD-03`)
- [ ] **Concrete Grounding**: Runtime mechanics grounded with concrete data, short inline-annotated code, and numerical traces where helpful? (`GRD-04`)
- [ ] **Primary Source Proofs**: Primary sources (for example, RFC sections) cited directly with verbatim quotes and normative levels when needed? (`GRD-05`)
- [ ] **Safety Blocks**: `WARNING` / `CAUTION` blocks placed *before* risky steps with consequences stated? (`STE-07`)
