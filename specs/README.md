# Thirtyfour for Blood — Specifications

Every subsystem boundary has one owning contract below. Keep requirement and decision identifiers stable when amending specs.

| Boundary | Contract | Key Identifiers |
| --- | --- | --- |
| Workspace package DAG, capability ceilings, transport services, wire fidelity, and Blood 0.0.22 conventions | [Architecture](architecture.md) | `ARCH-1`..`ARCH-9` |
| Durable architectural decisions (Rust-to-Blood port mappings) | [Decisions](decisions.md) | `D-1`..`D-12` |
| AI-friendly browser automation, test runner, failure artifacts, and interaction boundaries | [AI-Friendly Browser Automation](ai-friendly-browser-automation.md) | `AI-AUTO-*`, `AI-SEL-*`, `AI-RUN-*`, `AI-ART-*`, `AI-INT-*` |
