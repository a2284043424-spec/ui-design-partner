# Choosing components

Establish what people need to see together, whether they can leave the current task, and where they should return. Specify behavior explicitly because component libraries use different names.

## Organizing content in place

| What you hear | Pattern | Check |
| --- | --- | --- |
| “Should the earlier answer stay open?” | **Accordion** with single expansion for one at a time. Independent **collapse** panels or a multi-expand accordion for comparison. | Open two items. Observe the first. Can all items close? Test keyboard control and announced state. |
| “Show the beginning of the description.” | **Read more** reveals the rest of a single passage. | Continue reading in place. After collapsing, find the trigger again. Leave important fees visible. |
| “Open it like folders.” | Use a **tree** for real parent-child relationships. | Distinguish selection from expansion. Make sure focus has a destination when a branch closes. |
| “Switch between reviews and details.” | **Tabs** show one panel at a time. Put content together for simultaneous comparison. | The selected tab, visible panel, and keyboard behavior agree. Use links for distinct destinations. |
| “View the same data by month or year.” | A **segmented control** changes how one data set appears. | Preserve filters and identify the current unit. |
| “Flip through the images.” | **Carousel** for sequential browsing, grid for comparisons. | Provide previous and next buttons, indicate position, and allow pausing autoplay. |

## Overlays and navigation

| Situation | Choice | Check |
| --- | --- | --- |
| “I need the original text in view.” | **Popover** for short supplementary content, nonmodal side panel for repeated reference. | Open and dismiss by keyboard and touch. Keep the relevant text visible. |
| “They have to decide before continuing.” | A **modal dialog** blocks background interaction. A **confirmation dialog** identifies the affected object and consequences. | Focus enters and stays in the modal. Cancel has no side effect. Return focus to the trigger or a useful new location. |
| “Give filters a place on mobile.” | A **bottom sheet** suits short actions near the hand. A **drawer** suits longer lists or navigation. | Determine immediate or explicit application. Test close, cancel, reopen, and the on-screen keyboard. Apply modal rules if applicable. |
| “Group the extra actions.” | A **dropdown menu** holds commands. Use a selection control for a value to submit. | Check keyboard navigation, outside click, and escape. Keep frequent primary actions discoverable. |
| “Put the links behind three lines.” | **Hamburger menu** for less frequent destinations on small screens. | Give it an accessible name and open state. Identify the current page and keep primary tasks easy to discover. |
| “Where am I in the site?” | **Breadcrumbs** express the hierarchy. | Distinguish the current page and link parents. Use browser history for chronological return. |

## Progress and results

| Decision | Choice and check |
| --- | --- |
| Can the message disappear? | A **toast** works for brief results users can verify on the page. Keep actionable failures visible near the affected control. |
| How much is complete, or which step is current? | With a reliable total, use a **progress bar** or **progress ring** and its value. Use a **step indicator** for distinct phases. Mark completed, current, and upcoming stages. |
| A plan or a record of events? | A **timeline** arranges events in time. Separate estimates from actual events and indicate current status. |
