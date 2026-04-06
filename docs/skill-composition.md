# Skill Composition

## Composition model

The stack is designed as an orchestrator plus specialized workers.

### 1. `research-os`
Receives the user request, identifies the current stage, and decides what should happen next.

### 2. `research-framing`
Used when the user’s request is still too broad or underspecified.

### 3. `research-discovery`
Used when the next bottleneck is evidence acquisition or citation verification.

### 4. `research-design`
Used when the question is clear enough to become a research plan.

### 5. `research-exec`
Used when a minimum viable validation can be run honestly.

### 6. `research-manuscript`
Used when outputs should be compiled into paper-ready or section-ready text.

## Compatibility note

`research-lit` exists to preserve older trigger language and should be treated as a discovery alias in the current stack.

## Extension points

- add new worker skills for domain-specific execution
- expand eval coverage with stage-specific fixtures
- add more schemas or examples when public-safe
- tighten routing heuristics in `research-os`
