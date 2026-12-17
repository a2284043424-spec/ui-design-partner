# Interaction and state feedback

Trace the state before input, during contact, after release, and when any request finishes. Ask about the part observation cannot resolve.

## Presses and pointing

| What you hear | Distinguish | Test |
| --- | --- | --- |
| “Light it up when I press.” | Temporary **press feedback**, such as a **button press** or **ripple**. | Release or cancellation restores the appearance. Cancellation does not activate the control. The animation must not delay the action. |
| “I need to know which one I picked.” | **Selected state** describes the current value. People may call both pressing and selection “active.” | A visible marker survives release. Check single or multiple selection and give cues beyond color. |
| “Did Save register?” | Separate contact feedback, a **loading button**, and result feedback. First inspect whether a request was sent and how it completed. | Make waiting visible, prevent repeat submissions, and announce success only after confirmation. Keep input and offer retry on failure. |
| “Celebrate when I favorite it.” | A **like burst** is brief. The favorite marker reflects the actual saved state. | Rapid clicks, cancellation, and failure leave count and marker consistent with the real result. |
| “Only hovering tells me I can click.” | **Hover lift**, **image zoom**, and **underline slide** can reinforce affordance. | Restore on exit, keep the hit area stable, provide visible keyboard focus, and make the action discoverable on touch. |
| “Explain this icon when I pause over it.” | A **tooltip** adds context. Use an interactive panel if it needs actions. | Support pointer, keyboard, and dismissal. Give the control its own name and expose essential instructions on touch. |

## Dragging, swiping, and adjusting

| What you hear | Distinguish | Test |
| --- | --- | --- |
| “Drag this to the top.” | **Reordering** changes position. A **Kanban drag** between columns may also change business state. Confirm that scope. | Test valid drops, cancellation, failed saves, and refresh. Provide a menu or buttons for moving without dragging. |
| “Swipe to get the actions.” | **Swipe actions** reveal commands or execute them. Establish which. | Vertical scrolling cannot trigger a command. Provide another entry point. Cancellation returns to rest. |
| “Pull down to refresh.” | Check built-in browser refresh and nested scrolling before adding **pull to refresh**. | Trigger only at the top. Cancel without a request. Keep existing results on failure and allow retry. |
| “Drag to adjust.” | A **range slider** gives continuous feedback, a **stepper** changes by increments, and direct entry handles precision. | Check units, limits, keyboard steps, and out-of-range input. |

## Forms

| Problem | Choice and test |
| --- | --- |
| The label disappears during input. | Use a persistent or **floating label**. Check typing, autofill, and focus loss. |
| The active field is hard to locate. | Use a **focus highlight**. Move through all fields by keyboard and check visibility alongside errors. |
| Errors appear too late. | **Inline validation** should wait for enough information, tolerate intermediate input, and clear stale errors after correction. |
| People need to check what they typed. | A **password toggle** names the next action, preserves the value, and keeps focus predictable. Test with dummy input. |
| People want to pick a match while typing. | **Autocomplete** may permit free text or require an existing choice. Test arrows, acceptance, dismissal, empty results, and late responses to old queries. |
