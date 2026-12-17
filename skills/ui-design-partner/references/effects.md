# Find an effect by what it does

Use the first column to recognize a description. Check the last column against what the person actually saw. One interaction can combine several entries, especially a trigger, an animation, and a sequence.

This offline index groups 68 common terms into 12 families. The vocabulary draws on pages 4–14 of Caiju Zhineng's [introductory guide to front-end interaction effects](https://www.xiaohongshu.com/discovery/item/6a66daf30000000001032f1f). The descriptions and distinguishing questions below were written for this skill. Page numbers point to the original guide.

## 1. Entrances and loading · pp. 4–5

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “It slowly comes into focus like a photo developing.” | Fade In | The element grows opaque in place. Check whether blur also changes. |
| “It floats up and gets clearer.” | Fade Up / Slide Up | The element moves upward. A fade up also changes opacity. |
| “The next card starts just behind the first one.” | Stagger | A group starts at offset times. Each item can use its own entrance. |
| “While I wait, I see gray shapes where the content will go.” | Skeleton Screen | Placeholders resemble the final layout. |
| “The words look like someone is typing them.” | Typewriter | Characters appear in sequence. Check whether data is actually streaming. |
| “The total runs up to a number and stops.” | Count Up | A value changes over time. Describe separately if individual digits roll like wheels. |

## 2. Scrolling · pp. 5–6

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “It waits until I get to that section.” | Scroll Reveal | Entering the viewport triggers an entrance. Does it finish if scrolling stops? |
| “The mountains move more slowly than the text.” | Parallax | Layers travel at different speeds while scrolling. |
| “The bar travels with the page until it sticks at the top.” | Sticky Header | It stops at a boundary. An always-fixed bar has no approach phase. |
| “I get near the end and more items appear.” | Infinite Scroll | The list appends another batch without a page change. |
| “One tap takes me all the way up.” | Back to Top | The destination is the top of the page. |
| “The thin line at the top tracks how far I've read.” | Scroll Progress | It retreats when the reader scrolls back. |
| “I click a heading in the contents and glide to it.” | Smooth Scroll / Anchor | The anchor defines the destination. Smooth scrolling describes the journey. |
| “I let go between two cards and one slides neatly into place.” | Scroll Snap | The viewport settles at an alignment point on either axis. |

## 3. Hover and pointer movement · pp. 6–7

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “The whole tile floats off the page.” | Hover Lift | All four corners rise evenly. Moving inside keeps the same angle. |
| “The photo gets closer inside a frame that stays put.” | Image Zoom / Scale | Look for image edges cropped by the stationary frame. |
| “A little line grows under the link.” | Underline Slide | The line changes length or position. |
| “The button reaches for the mouse before I touch it.” | Magnetic Button | The center of the button moves toward the pointer. |
| “The raised corner changes as I move across the card.” | Tilt | Sweeping from one side to the other changes the angle. |
| “A little explanation appears when I pause over the question mark.” | Tooltip | Brief text belongs to a trigger and usually has no controls inside. |
| “A small circle trails behind the mouse.” | Custom Cursor / Cursor Follower | A decoration tracks the pointer while controls stay still. |

## 4. Presses and state feedback · pp. 7–8

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “A circle spreads out from where I tap.” | Ripple | The wave starts at the contact point and fades away. |
| “It squashes a bit and springs back when I let go.” | Button Press | The press feedback ends on release or cancellation. |
| “The button spins until the save is done.” | Loading Button | The waiting state follows the request lifecycle. |
| “It stays lit until I choose something else.” | Active / Selected State | The selection survives release. CSS `:active` describes the temporary press. |
| “The heart pops and little dots fly out.” | Like Burst | The brief celebration and the persistent saved state can coexist. |

## 5. Overlays · p. 8

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “A window appears and I can't use the page behind it.” | Modal / Dialog | A modal blocks interaction behind it. Position alone cannot establish modality. |
| “A panel slides up from the bottom over the screen.” | Bottom Sheet | It emerges from the lower edge and usually covers the page. |
| “A whole column slides in from the right.” | Drawer | It comes from a side. Check whether it covers or pushes the content. |
| “A little ‘Copied’ message goes away on its own.” | Toast | Short feedback follows a result and usually needs no response. |
| “I click my avatar and a few choices appear beside it.” | Dropdown | A set of actions or options appears next to the trigger. |
| “Before it deletes anything, it asks me one last time.” | Confirm Dialog | A decision about a particular action is required. It can also be modal. |

## 6. Expanding and collapsing · p. 9

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “When I open the next question, the previous answer folds away.” | Accordion | This describes single expansion. Some accordions allow several panels open, so specify the rule. |
| “I can keep two answers open and close either one.” | Collapse | In this example each panel has its own independent state. |
| “It shows three lines until I ask for the rest.” | Read More / Show More | A shortened passage expands to reveal the remaining content. |
| “I open folders inside folders.” | Tree | Child items can have their own descendants. |

## 7. Navigation and switching · pp. 9–10

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “Picking another heading swaps the panel underneath.” | Tabs | Each tab corresponds to a content panel. |
| “I swipe through pictures like a photo album.” | Carousel / Slider | It moves between items in a collection. Scroll snap may handle alignment. |
| “The three little lines open the navigation.” | Hamburger Menu | This names the trigger. The panel it opens might be a drawer. |
| “The left column shrinks until I see just the icons.” | Sidebar Collapse | The existing navigation changes width or visibility. |
| “I can see the same chart by day, week, or month.” | Segmented Control | A group of choices changes one view. Pill shapes alone are inconclusive. |
| “That row above the title lets me go up a level.” | Breadcrumb | The links show the current location in a hierarchy. |

## 8. Dragging and swiping · pp. 10–11

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “The neighbors make room when I drag a row up.” | Drag to Reorder | Dropping changes the relative order. |
| “I move a card from To Do to Done.” | Kanban Drag | Moving between containers may also change workflow status. |
| “I drag a knob along a track to change the volume.” | Slider / Range | The output is a value. A carousel also uses the word slider. |
| “I push the message sideways to reveal buttons.” | Swipe Actions | Check whether the gesture reveals a command or executes it. |
| “I'm at the top already. I pull down, release, and get new items.” | Pull to Refresh | The top boundary and release initiate a reload. |

## 9. Forms · pp. 11–12

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “As I type, the hint shrinks to the edge of the box.” | Floating Label | The field name moves and remains visible. |
| “The outline lights up where I'm typing.” | Focus Highlight | The emphasis follows input focus. |
| “It tells me what's wrong before I submit.” | Inline Validation | The message appears near the field. Check whether typing or leaving it triggers validation. |
| “I tap the eye to check what I typed.” | Password Toggle | The same value switches between masked and visible. |
| “After two letters it guesses what I'm looking for.” | Autocomplete | Suggestions change with the input and can fill the field. |
| “I tap plus or minus to change it by one.” | Stepper | This adjusts a value. A step indicator shows a process. |

## 10. Data and progress · p. 12

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “The bar fills as the upload finishes.” | Progress Bar | Its length reflects completion of a task. |
| “The last two steps have ticks and this one is lit up.” | Steps / Stepper Bar | The display marks the current stage of a process. |
| “A ring fills up around the percentage.” | Ring Progress | Arc length encodes completion. A looping spinner may indicate only waiting. |
| “Each event sits on a line in date order.” | Timeline | Each point represents an event in time. |
| “The logos keep passing like a conveyor belt.” | Marquee | Continuous motion across the screen, unlike a carousel that pauses on each item. |

## 11. Visual effects · p. 13

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “It's like looking through frosted glass.” | Glassmorphism | The scene behind the panel blurs while the text on it stays sharp. |
| “Pools of color flow slowly behind the title.” | Animated Gradient | Color distribution shifts over time. |
| “Lots of little dots drift around and sometimes connect.” | Particles | Individual moving points are visible. |
| “The letters change color across the headline.” | Gradient Text | Color varies inside the letter shapes. |
| “The pointer lights up a patch of the card like a flashlight.” | Spotlight Hover | The light follows the pointer. The card can stay still. |
| “It turns over like a playing card with writing on the back.” | Card Flip | A second face becomes visible. A tilt only changes the angle. |
| “The footer looks like water rolling by.” | Wave Background | A continuous wave contour moves. |

## 12. Page transitions and themes · p. 14

| What someone might say | Term | Distinguishing clue |
| --- | --- | --- |
| “One page fades out as the next comes in.” | Page Transition | The exit and entrance span two pages. |
| “I tap the moon and the whole page changes for nighttime.” | Dark Mode | Backgrounds and text switch their light and dark relationship. |
| “Picking a swatch changes all the buttons and links.” | Theme Accent Switch | Emphasis colors change while the overall lightness can stay the same. |
