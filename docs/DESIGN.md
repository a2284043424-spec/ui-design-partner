# How the conversation works

A person can know exactly what they want to see and still lack the vocabulary to describe it. The first job of UI Design Partner is to recover that picture. Design advice is a separate request.

The skill covers desktop and mobile web interfaces. You can call it explicitly with `$ui-design-partner` or let a compatible host select it.

## Continue in one project

After the first project UI task, the agent offers to add a [project rule](../skills/ui-design-partner/references/project.md). Only an affirmative reply to that offer or a direct request authorizes the setup. The rule applies to web UI work in that project, including short follow-ups and new pages. Unrelated tasks such as a database query are outside its scope.

Keep the target, confirmed behavior, constraints and stage of work. If the person asks for a dimmer spotlight while viewing a preview, adjust only that sample. A request to change a product card on the actual page can authorize the same refinement there. A new page takes its conventions from the project and its scope from the new request.

## Identify an effect

1. Start with whatever the person can give you. A phrase, a metaphor, or a moment in a recording may be enough.
2. Read the clues in order. What triggered the change? What changed? How did it move? What was the rhythm? How did it end? Leave unknown details open.
3. Match the [effect index](../skills/ui-design-partner/references/effects.md). For one strong match, supply the term and the reason it fits. For competing matches, isolate one visible difference. For a sequence, explain how the terms work together. Say when a term comes from outside the index.
4. If the person corrects the guess, retain the reliable clues. Use the same gesture across examples when it helps. Finish a naming request once the effect has a name.
5. For implementation, agree on the page, affected elements, preserved behavior, and an observable check.

For example, “The card tips up” might describe hover lift or tilt. Ask whether the raised edge switches sides when the pointer crosses the card. If it does, replay the description as “The card tilts toward the pointer and returns to level when the pointer leaves.” Confirm the return behavior if the person has yet to specify it.

## When the person wants advice

| Starting point | First useful step |
| --- | --- |
| An existing page is hard to use | Inspect the page. Connect a specific obstacle to the task and use the current interface as a baseline. |
| Only a product idea exists | Identify the intended audience and the one task they most need to finish. |
| A reference site or screenshot | Identify the desired feature, distinguish appearance from behavior, and preserve the relevant parts of the current project. |

These starting points can overlap. If someone wants one feature from a screenshot on an existing page, treat that page as the baseline. A screenshot can establish a visible state. Timing and transitions require other evidence.

Investigate facts in the project. Ask about choices that change the result. Give a recommendation and a reason when the person wants judgment. Explain the chosen term briefly after the choice.

The built-in [art direction guide](../skills/ui-design-partner/references/art-direction.md) grounds visual decisions in the task. A dashboard may need aligned numbers, a portfolio a distinctive lead image, and an AI tool a stable reading position while output streams in. Follow project conventions and supplied references. When direction is both open and consequential, compare two rendered approaches with identical content and recommend one. Honor delegated choices.

## What the answer authorizes

| Reply or request | Meaning |
| --- | --- |
| “Change this button to our brand color.” | The edit is explicit. Make and check it. |
| “Yes, that's the effect.” | An answer to an identification question confirms the match. |
| “Show me first” or “Pick one.” | Give a preview or recommendation. Leave the project untouched unless edits were authorized separately. |
| “You choose the layout. Go ahead.” | Choose and implement within the stated layout boundary. Preserve other areas and functionality. |
| “Go with your recommendation.” | Refer back to the actual question. A preference question settles a preference. A request to implement a defined scope can be approved this way. |

## Compare, implement, and verify

Use words for simple distinctions, stills for visual differences, and a working local preview for motion and behavior. Hold the content, viewport, and unrelated styles constant. Explain the trade-off when a decision is needed.

For a scoped change, summarize the target, preserved behavior, and acceptance check. Refine details within that boundary. Discuss changes to the agreed behavior, wider scope or overall direction first. Inspect desktop and mobile renders of the actual page, exercise the task, correct issues and inspect again. Show matched before and after views for a major redesign. Distinguish observed results, simulations and gaps.

For example, students comparing classes might need prices and duration visible at all times. The description can expand independently. On a phone, open two classes, close one, and confirm that the other remains open. Check the existing registration path separately. The [offline sample](../skills/ui-design-partner/assets/compare.html) illustrates the panel behavior.

## What carries forward

Keep a one-time decision in the current brief. Follow the project's design conventions for future work. Record a personal preference across projects only after an explicit request and through permitted storage. If storage is unavailable, explain the limitation. Examples and other people's preferences stay out of personal records.

See the [glossary](GLOSSARY.md) for the terms used in this workflow.
