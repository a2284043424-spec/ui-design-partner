# Motion and timing

Start with what the person should notice. Specify trigger, object, visible change, pace, and final state. Account for repetition, interruption, and reduced motion. Prefer project timing tokens to asking a beginner for milliseconds.

| What you hear | Identify the intended result | Check |
| --- | --- | --- |
| “Bring it in gently.” | **Fade in** appears in place. **Fade up** also rises. **Slide in** can move without changing opacity. | Content remains available if scripts fail. Primary actions work during the entrance. |
| “Bring them in one by one.” | **Stagger** offsets several elements. **Typewriter** reveals characters in one passage. | Cap total waiting on long lists. Repeated use can reach the destination immediately. Assistive technology can read the full text. |
| “Show the number changing.” | **Count up** highlights a changing quantity. Task progress must use real data. | Check the final value, units, separators, mid-animation updates, and the reduced-motion result. |
| “Show it when I get there.” | **Scroll reveal** starts on entry. **Parallax** moves layers relative to each other during scrolling. | Scroll both ways to check replay. Anchor jumps, keyboard focus, and reduced motion must leave content readable. |
| “Glide from the contents to a heading.” | **Smooth anchor scrolling** goes to a destination. **Back to top** returns to the start. | Sticky bars leave headings visible. Focus lands somewhere useful. Jump directly for reduced motion. |
| “Settle into place when I let go.” | **Scroll snap** aligns a nearby item. | Read the full height of oversized content. Leave the area using keyboard and touch. |
| “How far have I read?” | **Scroll progress** reflects reading position. | Check short pages, late images, resizing, and the end position. |
| “Stop the flash when I change pages.” | Inspect layout reservation and route loading first. A **page transition** can explain the relationship between views. | After forward, back, or rapid navigation, only the destination remains. Check focus and scroll position. |
| “The card follows my mouse.” | A **spotlight** moves light. **Tilt** changes angle. **Card flip** shows a second face. | Restore a stable state on exit. Provide tap and keyboard access to information on the back. |
| “The button pulls toward me.” | A **magnetic button** draws the decoration toward the pointer. A **custom cursor** changes the pointer cue. | Keep hit areas stable and preserve text cursors. Make the effect optional for touch and reduced motion. |
| “Keep that row moving.” | **Marquee** works for secondary material. Give essential information a stationary reading path. | Allow pausing and stable keyboard targets. Keep decorative duplicate items out of the accessibility tree. |

**Pacing.** Try ease-out for arrival, ease-in for departure, and ease-in-out for two-way movement. Linear timing suits steady motion. A spring can convey a physical release. Evaluate the total delay created by offsets and repeats.

**Comparison.** Keep the trigger and destination constant while changing path or timing. Provide replay. Check rapid reversals, narrow screens, and `prefers-reduced-motion: reduce`. Preserve completion, error, and selection feedback when removing nonessential motion.
