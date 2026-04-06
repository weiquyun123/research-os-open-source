# QA Summary

This summary intentionally reports ship-level quality signals without exposing local machine paths or raw workspace artifacts.

## Benchmark snapshot

### research-os
- with skill pass rate: 100%
- baseline pass rate: 96%
- with skill validity: 10/10 completed, 0 infra issues
- observation: expanded end-to-end evaluation stayed fully green

### research-design
- with skill pass rate: 100%
- baseline pass rate: 69%
- ship verdict from local QA: PASS / ship
- observation: design-stage contracts materially improved completeness and stability

### research-discovery
- with skill pass rate: 100%
- baseline pass rate: 75%
- with skill validity: 5/5 completed, 0 infra issues
- observation: suspicious-title handling passed; unverified seeds were kept separate from verified evidence

### research-exec
- with skill pass rate: 100%
- baseline pass rate: 84%
- with skill validity: 5/5 completed, 0 infra issues
- observation: execution bundles and failure-log discipline strengthened output quality

### research-manuscript
- with skill pass rate: 96%
- baseline pass rate: 75%
- with skill validity: 5/5 completed, 0 infra issues
- observation: manuscript asset compilation is strong, with remaining limitations mostly on baseline-side instability

## High-level conclusions

### Verified / Observed
- The open-source skill stack has strong with-skill benchmark performance across orchestrator and worker layers.
- The top-level orchestrator benchmark reached full completion on the expanded evaluation set.
- Literature verification behavior improved enough to cleanly separate verified evidence from unverified candidates.
- Design, execution, and manuscript layers all show meaningful improvement over baseline behavior.

### Inference
- The skill stack is suitable for public release as a research-workflow framework.
- The most differentiated value is not a single prompt, but the coordinated contract between routing, evidence verification, execution honesty, and manuscript compilation.

### Recommendation
- Publish this package as a framework-style repository.
- Keep raw private workspaces out of the repo.
- If needed later, add a second public repo or subdirectory for sanitized benchmark fixtures only.

### Unknown / Needs confirmation
- Future benchmark results may shift if the underlying model/runtime changes.
- Full local PDF caching and passage-level retrieval are still not productized as hard release contracts.
