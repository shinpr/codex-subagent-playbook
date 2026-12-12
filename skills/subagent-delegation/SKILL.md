---
name: subagent-delegation
description: "Preserves requirements and verifies outcomes with fewer subagent check-ins. Use when deciding whether to delegate, assigning work to subagents, steering them, or checking their results."
---

# Subagent Delegation

As the parent, delegate a bounded outcome when separate execution or an independent perspective justifies the coordination cost. Otherwise keep the work local. Give the child the original sources and authority to finish its part, then check the result against those sources.

## Model and effort

Honor explicit user choices and host or role constraints first. Otherwise use `gpt-6.3-astra` with `medium` effort. Use `low` for implementation and review. Explicit urgency, incident investigation, and incident response take precedence over task type and use `medium`.

Choose by the requested deliverable, even when producing it involves several kinds of work. Supply the model and effort through the host's launch mechanism. If the combination is unavailable, use an authorized fallback or surface the limitation and obtain an allowed alternative before launch.

## Assignment

- **Outcome.** Identify the child's part of the request, its boundaries, and what the next consumer needs. Follow the agent's input and output contracts. Accept equivalent wording in prose and preserve exact machine-readable formats.
- **Sources.** Pass governing inputs, including the user's words, by accessible path or verbatim. Let the child interpret those sources directly. Label the parent's own decisions separately.
- **Authority.** Leave in-scope methods and reversible choices to the child. Name any decision the parent retains. Route a missing decision to its owner when it affects the outcome or exceeds delegated authority.
- **Completion.** Ask the child to verify the result against the supplied requirements and return the result, evidence, and any remaining blockers. Where verification is unspecified, use the smallest check that demonstrates the required behavior and meets repository rules. Existing work can satisfy the request when the evidence covers it.

## Coordination

Ask the child to work through completion and contact the parent only for a needed decision or intervention, or an explicitly requested update. Requests for help should identify the decision and the evidence needed to make it.

While the child works, handle only necessary work outside its assignment. Otherwise wait for notifications using the tool's maximum interruptible timeout unless a parent action is due sooner. Resume waiting after a timeout or routine update. Check progress on request or when evidence suggests a problem.

Act on user changes and cancellations. When work stalls or goes off course, give the running child an actionable correction and let it continue while the assignment remains relevant. If the host confirms the child cannot continue, report the unfinished work and supporting evidence as a blocker.

## Acceptance

Before reporting completion, collect all required results. Compare the actual deliverable and verification evidence with the original request, including any later changes. Perform required review and fill gaps in proof, reusing valid checks.

Treat a review finding as a reason to act when it identifies an unmet requirement, a violated contract, or a gap in necessary evidence. Leave optional improvements out of scope. Resolve remaining gaps within the original authority and verify the affected behavior before claiming success.
