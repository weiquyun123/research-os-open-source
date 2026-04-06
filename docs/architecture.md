# Architecture

## Overview

`research-os` is the top-level orchestrator. It does not try to perform every research action itself. Instead, it keeps shared state stable and routes work to the right worker skill.

## Workers

- `research-framing`: turns a vague idea into researchable questions
- `research-discovery`: builds a verified evidence base
- `research-design`: converts a framed question into a validation-ready design
- `research-exec`: produces execution artifacts and result summaries
- `research-manuscript`: compiles discussion, evidence, design, and execution into draft assets
- `research-lit`: compatibility alias for discovery

## Core design principles

1. verification before support
2. execution honesty
3. continuous manuscript compilation
4. handoff-ready shared state
5. bounded, stage-appropriate outputs

## Shared continuity fields

The orchestrator expects continuity to remain visible across turns:
- current stage
- active research assets
- latest decision
- top open question
- discussion-to-manuscript
- next worker / next action

## Package philosophy

This open-source release ships the skill contracts, references, eval definitions, and sanitized examples. It does not ship private local workspaces or session outputs.
