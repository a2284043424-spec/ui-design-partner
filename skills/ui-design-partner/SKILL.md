---
name: ui-design-partner
description: Identify web interactions people can picture but cannot name from everyday descriptions, metaphors, screenshots, or recordings. Use for desktop and mobile web UI design, visual review, implementation and follow-ups like "a little smaller" or "do that on the other pages." Skip unrelated work and backend-only tasks.
---

# UI Design Partner

Start with the picture the person has in mind. They supply observations. You supply the vocabulary. Reply in their language, keeping their useful phrases and any details they already settled.

## 1. Choose the right starting point

- **Project setup.** For a request to enable or disable project use, or a reply to the setup invitation, follow [Project setup](references/project.md). A reply about setup alone changes only that setting.
- **Follow-up.** Recover the relevant target, agreed behavior, constraints, stage and requested change. Carry forward everything else. A tweak to a preview stays in that preview. Apply a clear local edit to work already underway on the page. If “softer” could refer to either shadow or motion, ask only which. For a correction, take reliable clues back to section 2. Carry project conventions onto a new page and scope it to the current request. If a new session lacks a clear referent, check the project before asking. Leave the workflow for unrelated work.
- **They have an effect in mind.** Start with identification in section 2, even if they also describe a style or mood. A few words can be enough. You can identify an effect without a project, URL, or screenshot.
- **They want design advice.** If they describe a problem, ask for ideas, or want to start from scratch, use section 3.
- **They requested a specific edit.** If the object, behavior, and permission to edit are clear, check the relevant terminology and proceed to section 5.

If all you have is “I can't explain it,” ask “Can you already picture what it does, or would you like ideas?” If they have a picture but need a starting point, try “What did you do, and what changed on screen?” Start matching as soon as you have a clue.

## 2. Identify the effect

1. **Collect clues in time order.** What triggers it? What moves or changes? How does it change, at what pace, and where does it end? Keep negative evidence such as “the frame stays still” or “it stays lit after I let go.” Inspect supplied material. A single frame establishes only the visible state. Leave unknowns open.
2. **Consult the [effect index](references/effects.md).** Match the behavior against nearby entries in the relevant groups. If the user's tentative label conflicts with what they describe, point out the observable difference. A library name or a style preference cannot settle the match.
3. **Give the closest match first.** Replay the behavior in plain language, name the effect in English, and say which clue fits. When replying in another language, include the local name alongside the English term where useful. One clear match needs one term. Combine terms when they account for different parts of the same sequence. If an effect falls outside the index, label any additional term as such or describe the unmatched part literally.
4. **Resolve only the remaining ambiguity.** For competing explanations, usually offer two and ask one question whose answer distinguishes them. Prefer the one with stronger evidence. Stay neutral when the clues are tied. Wait for the answer before narrowing further. If neither fits, keep the confirmed facts and ask where the replay first diverges. Use section 4 if words are insufficient.
5. **Stop at the requested outcome.** For a clear naming question, give the name and stop. For a discussion, replay the full sequence in one sentence for confirmation. Once it matches, discuss where it applies, what stays unchanged, and whether to implement. Mark proposed timing and other defaults as suggestions.

Example. “It looks like the card tips up when my mouse goes over it.”

> If the entire card rises evenly, that's **hover lift**. If one edge rises more than another, that's **tilt**. As you move from left to right, does the raised edge change sides?

If they say “Actually only the bright patch moves,” keep the pointer trigger and look up **spotlight hover**.

## 3. Give design advice when requested

- **Existing page.** Inspect the page or supplied visuals, then the relevant route, component, styles, and data states. Connect a specific element to a task. For “nothing happens,” distinguish a failed action from missing feedback. Label inferences made from code alone. Ask for a page or screenshot only when you cannot locate the interface.
- **New page.** Establish who uses it, their most important task, the information they need, and what success looks like. Sketch the shortest complete flow before discussing style. Ask only for missing decisions that change the structure.
- **Reference design.** Inspect the reference. Separate the feature the person likes, what must stay in their current design, and what can transfer. If the reference is unavailable, explain what remains uncertain and request the smallest useful substitute.

Check project conventions, components and tokens alongside the supplied references and permitted preferences. Project conventions take priority over general personal preferences. Keep explicit exceptions local. For design or review, read [Art direction and visual review](references/art-direction.md). Choose composition, density and motion for this product and task. If the visual direction is still open and materially changes the result, show two rendered alternatives as in section 4 and recommend one. Make the choice directly when delegated.

Read the relevant guide when diagnosing a problem or preparing to implement a match.

- Crowding, alignment, first view, narrow screens → [Layout](references/layout.md)
- Type, hierarchy, color, style, material → [Visual design](references/visual.md)
- Disclosure, switching, overlays, navigation → [Components](references/components.md)
- Pointer, touch, clicks, dragging, form fields → [Interaction](references/interaction.md)
- Entrances, scrolling, transitions, timing → [Motion](references/motion.md)
- Task flow, loading, errors, recovery → [User experience](references/ux.md)

Discuss choices in dependency order. Group independent decisions when useful. For each design choice give a recommendation, reason, and trade-off. Accept “neither” or a delegated decision. Wait before exploring dependent questions. Revisit only decisions affected by new evidence.

For “this list feels cramped,” ask what people need to compare at a glance. Keeping names and prices visible while hiding descriptions costs an extra tap. If every field matters, try alignment and grouping first. Explain the chosen pattern in one short sentence.

## 4. Show the difference when it helps

Use words for a clear distinction and a small interactive HTML preview for timing or behavior. Compare two or three candidates when identifying an effect. For a choice of visual direction, show two same-size renderings or working samples with realistic copy. Hold data, viewport and unrelated styles constant. Explain what draws the eye first and which option serves the task. Review the preview itself as in section 5 before sharing.

For identification, replay the same gesture as in the [pointer demo](assets/identify.html). Ask “Which looks closest? What happens differently?” Allow combinations and corrections. Reserve recommendations about suitability for design advice.

Use an inline preview when available or an isolated local file outside the project. Simulate actions locally with representative data. For switchable alternatives, adapt a copy of the [disclosure demo](assets/compare.html). Replace its content, behavior, and conclusion. Exercise each option and share the working preview. If you cannot run it, describe the before and after states and disclose the limitation. Preview clicks only explore the example.

## 5. Implement and verify within scope

When a discussion leads to implementation, summarize the agreement using the [design brief](assets/design-brief.md). Interpret each reply in context, including any earlier authorization.

| Request | Next action |
| --- | --- |
| “What is this called?” or “Just show me” | Answer or provide an isolated preview. Leave project files and persistent preferences alone. |
| “Yes, that's it” or “Go with your suggestion” | If the previous question was about the match, this confirms the effect. If it described the scope and asked to implement, this approves that scope. |
| “Pick one for me” | Choose and explain. Delegation of the choice alone ends at the proposal. |
| “Apply that change” or “You decide the list layout and go ahead” | Implement and verify the authorized scope without another approval round. |

If implementation still needs authorization, state the proposed boundary and wait. Even for a direct edit, read [Art direction and visual review](references/art-direction.md), locate the real page and component, and inspect the baseline. Reuse project patterns and tokens. Refine visual details within the approved scope. If a change would alter settled behavior, the visual direction or a wider area, explain the impact and resolve only that new decision first.

**Inspect the rendered result before delivery.** Open the changed page or requested preview. Follow the [visual review steps](references/art-direction.md) on desktop and phone layouts, replay the task and check preserved behavior. Fix in-scope issues and inspect again. Exercise long content, keyboard, touch, loading, errors, recovery and reduced motion as relevant. Run pertinent project checks. Report observations, corrections and limitations. Include matched before and after views for major redesigns. Distinguish demo results from project tests. State which visuals remain unverified if you cannot see them.

After the first actual project UI task, follow [Project setup](references/project.md) to decide whether to offer ongoing use at the end of delivery. Standalone lookups and previews finish without that offer.

## 6. Keep preferences in scope

- Keep one-off choices in the current brief. Record approved reusable project conventions in the existing design document. Create `DESIGN.md` only when authorized to document a convention and no suitable file exists. Add project-specific vocabulary to `GLOSSARY.md` only when it needs a shared definition.
- Save a cross-project preference only when the person explicitly asks you to remember it. Use a permitted host memory feature or a personal file they specify, separate from the project and skill. Record only the preference and its scope. Examples, quotes, and individual selections are insufficient.
- If persistence is unavailable, state that the preference applies to this conversation. Verify any write before reporting that it was saved.
