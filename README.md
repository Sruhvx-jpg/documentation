# Documentation (ASD-STE100 Base)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Antigravity%20%7C%20Claude%20%7C%20Codex-blueviolet.svg)](#skill-index)

Domain-indexed agent skill for writing, editing, and auditing technical documentation using **ASD-STE100 (Issue 9)** Simplified Technical English as the base layer.

## Skill Index

```text
documentation/
├── SKILL.md                                   # Skill router + master rule index
└── references/
    ├── ste100-base-rules.md                   # STE-01..09     Hard caps, grammar, voice, safety blocks, rewrites
    ├── ste100-word-swaps.md                   # SWAP-01..02    Bloat-to-STE verb & connector swap tables
    ├── jargon-and-grounding.md                # GRD-01..05     Jargon rules, concrete traces, primary-source proofs
    ├── profile-architecture.md                # PROF-ARCH      Architecture & design doc profile + example
    ├── profile-readme-runbook.md              # PROF-RUN       README, setup guide & CLI runbook profile + example
    ├── profile-api-protocol.md                # PROF-API       API & protocol doc profile + wire trace example
    ├── profile-code-comments.md               # PROF-CODE      Code comments, docstrings & unsafe Safety profile
    └── verification-gate.md                   # Checklist      Pre-output verification gate
```

## Contributing

Contributions are welcome — no formal rules. If you want to add or improve something, just submit a PR. If you spot a problem with an existing rule or skill, open an issue.

## License

[MIT License](LICENSE) © 2026 Sruhvx-jpg
