---
name: design-principles
description: "Teaches agents how you want decisions made. Use when defining or revising rules for recurring project trade-offs."
---

# Design principles

Capture the owner's judgment in a rule that changes a real choice. A single decision is evidence, not automatically a precedent.

1. Look for relevant principles, past decisions, instructions and examples in the conversation or available materials. Look for actual choices between two defensible alternatives. Distinguish what the owner explicitly chose from what happens to be common practice.
2. Draft the smallest set of rules that resolves those choices. For each, say **when this applies, what to prefer over what, why, and when to make an exception**. Give a concrete proposal the rule would reject. Drop a rule that never changes a decision.
3. Try a new case and a counterexample. If two principles disagree, show the consequences and ask the owner which takes priority. Ask about unresolved preferences, not facts you can check. Don't turn a one-off exception into a general rewrite.
4. Show the proposed wording and what it would change. Get explicit approval before adding, revising or retiring a standing rule. Without approval, leave the draft in the reply. Update the existing source in place. If there is none, suggest PRINCIPLES.md in a file-based workspace or provide a short standalone list. Don't duplicate instructions or silently override a stricter requirement.

Example: “For routine form edits, prefer preserving work over minimizing clicks. Confirm before discarding unsaved changes, but let a clean form close immediately.” This rejects unconditional close without adding prompts to every exit.

Give specialists the applicable rule and its limits, not the job of redefining it. If a repeatable check can enforce part of the rule, point to that check or suggest one.
