# Design brief

Use a few sentences when moving from discussion to implementation. Skip the brief for a naming question. Separate agreed details from suggestions. Proceed directly when the user has already authorized the work.

## Recreating an effect

- **Words and terms.** Keep the phrase that identifies the effect. For a combination, map each term to its part of the sequence.
- **Replay.** Describe the trigger, object, change, pacing, and end state. Check what happens on release, exit, reverse scrolling, or a repeated trigger. Ask only about unresolved differences that matter.
- **Scope and checks.** Say where it applies, what stays unchanged, and how to reproduce it. Account for touch and reduced motion where relevant.

> You said the cards “come up one after another when I get there.” Entering the viewport triggers a **scroll reveal**. A **stagger** starts each card slightly later. Each card moves up while becoming visible in a **fade up**.
>
> We agreed on the homepage portfolio cards only, with no replay when scrolling back. I suggest using the existing fade duration. Check that off-screen cards wait until the row enters view, appear in sequence, settle in place, and still open their original detail pages.

## Choosing a design

- **Goal.** Who should find which task easier on this page?
- **Behavior.** What changes, when, and for how long? What remains visible?
- **Scope.** Which areas change? What stays intact? Mention the main trade-off.
- **Check.** Give a repeatable action and an observable result, including the protected behavior.

> Students need to compare duration and price. Keep both visible and let each class description open independently. This costs one extra tap to read a description. Registration stays unchanged.
>
> On a phone, open two classes in sequence. Both descriptions should remain visible. Close either one and check that the other stays open and registration still works.
