# Orchestrator Workflow Example

## User request

Help me turn a vague research idea about ESG bond pricing in emerging markets into a research-ready workflow.

## Expected `research-os` behavior

- detect that the request starts in framing/discovery territory
- preserve the current stage and next action
- route to literature discovery first if evidence is thin
- route to design after a minimal verified evidence base exists
- keep discussion-to-manuscript continuity instead of waiting until the end

## Example continuity fields

- current stage: discovery
- active research assets: initial topic framing, evidence bundle v1
- latest decision: verify literature before fixing causal claims
- top open question: whether cross-country causal evidence is strong enough
- discussion-to-manuscript: motivation and gap framing can already seed introduction notes
- next worker / next action: research-discovery -> build verified evidence bundle
