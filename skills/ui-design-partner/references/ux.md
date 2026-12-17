# Task flow and state

Work backward from the action the person wants to complete. Establish the previous step, expected next step, and actual result. If the interface reveals a functional failure, describe the evidence and fix the cause within scope or flag the remaining work. Success feedback must follow a real result.

| What you hear | Investigate | Decision and observable result |
| --- | --- | --- |
| “What am I supposed to do first?” | Are people finding, comparing, or doing something? | **Information architecture.** Organize the page around the task. Identify the first action and check whether the real labels help someone find it. |
| “Too many steps.” | Which step repeats work and which prevents a mistake? | **Progressive disclosure.** Move infrequent options later. Verify a shorter common path with material conditions and costs visible before commitment. |
| “It's blank, then everything jumps.” | Is data missing, or is the content's space unreserved? | A **skeleton screen** can reserve a known layout. Otherwise show a waiting state. Replace placeholders on arrival and handle slow or failed requests. |
| “There's nothing here. What now?” | First visit, no matches, insufficient access, or a failed request? | Distinguish **empty states**. Offer creation, filter reset, or a recovery path as appropriate. Preserve recoverable input. |
| “I hate clicking through pages.” | Are people exploring continuously or returning to a specific item? | **Infinite scroll** suits exploration. Pagination or explicit loading may help precise revisits. Check duplicates, the last page, retries, and return position. |
| “Nothing happens when I click.” | Did input register, did a request start, and was feedback visible? | Exercise success, waiting, failure, and retry. Keep feedback in sync and prevent duplicate submissions. |
| “I went back and everything was gone.” | Which filters, drafts, or positions should survive, and for how long? | **State restoration.** Test close, browser history, and refresh separately. Confirm scope before adding storage, especially for sensitive fields. |
| “I can see it on my phone but can't use it.” | Check target size, overlays, hover dependencies, and the on-screen keyboard. | Complete the main task by touch. Then use the keyboard to check focus visibility, order, exit, and return. Include text for success and failure. |

## Starting a new page

Try one task for one person, such as logging lunch from a phone on the trip home. Decide whether the first priority is fast entry or reviewing a budget. For fast entry, begin with amount, category, and save. Check how to correct a mistake and how to confirm and edit a saved entry. Leave reporting, accounts, and synchronization for requests that need them.
