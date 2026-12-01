---
name: hugos-motion-design
description: Design and tune web and app motion for interaction feedback, layout changes, page transitions, and expressive moments. Choose duration, Bézier easing presets, and independent opacity timing.
license: MIT
metadata:
  version: "1.0.1"
---

# Hugo’s Motion Design Skill

## Start with what the change should communicate

**Preserve context first.** Try expanding, replacing, or rearranging content in place when users are working with the same object or continuing the same task. Preserve navigation when users enter a distinct task or need a shareable URL or a meaningful back history. A shared card, image, or other element can maintain visual continuity across pages.

| What the user needs | Motion choice |
| --- | --- |
| Immediate confirmation, such as checking a box or toggling a state | Update the visible state immediately. Switch directly or add a brief color or opacity transition. If the feedback includes movement, choose easing for that movement. |
| A clear ordinary transition, such as switching views or opening a panel | Use the product's usual curve. Otherwise, try A1 for balanced movement or A2 for fast travel with a soft finish. |
| A moment worth emphasizing, such as a first completion or milestone | Show the result clearly, then use one focused accent to express surprise or achievement. Try B1 for a small rebound or B2 for a deliberate slow start. Let users continue while the celebration plays. |

## Choose the timing and curve

Honor specific durations, curves, and scope, including existing product conventions. Honor reduced-motion preferences by shortening or skipping large movement while keeping state changes clear. Give immediate feedback on input, then pick the shortest animation that makes the change readable.

| Motion | Starting duration |
| --- | --- |
| Simple feedback such as a button press, toggle, small hover, or fade | About 100 ms. |
| Ordinary transitions such as a menu, panel, or dialog | 200–300 ms. Try a shorter exit if it lets the user resume their task sooner. |
| Large movement, shared media between views, or complex easing | Start at 330 ms. Try 400–500 ms when the path is long or the change is hard to follow. |

These durations measure the animation itself. When the underlying task takes time, acknowledge the action immediately and show progress when available. Compare durations with the curve, endpoints, and effects held constant.

| Preset | CSS timing function | When to try it |
| --- | --- | --- |
| A1_EasinOut | `cubic-bezier(0.5, 0, 0.5, 1)` | Balanced acceleration and deceleration for ordinary movement, opening, and closing. |
| A2_EasinOut | `cubic-bezier(0.5, 0, 0, 1)` | Quick travel after the initial motion, with a longer settle. Try it for a panel reveal or a shared media transition. |
| B1_EasOutBack | `cubic-bezier(0.07, 1.3, 0.88, 1)` | Quick launch with a small overshoot. Try it for position or scale where movement past the target is welcome. |
| B2_EasinOut | `cubic-bezier(1, 0, 0.5, 1)` | Slow start followed by a distinct mid-to-late acceleration and a soft finish. |

Keep the preset names and control points when exposing them in a tool. Pass the points in `x1, y1, x2, y2` order. For B1, use an animation path that allows eased progress above 1 and check that the property can move beyond its target.

## Coordinate and compare

- Give elements that must move together the same start time, end time, and eased progress. In a shared-media transition, the media movement and a ripple anchored to its edge should follow the same progress.
- Compare curves with the same duration, start and end values, and effect settings. Check that the animation reaches the intended endpoint and that motion stays coordinated in the affected direction. If the change applies to both entry and return, check both.
## Rubber-band bounce at list edges

Give scrollable lists a rubber-band effect at both ends. When the user scrolls past an edge, let the content follow slightly with increasing resistance. Bring it smoothly back to the edge when the gesture ends. Preserve ordinary scrolling and momentum within the list. Content that fits without scrolling needs no bounce.

Prefer the platform or browser's native bounce. Where it is unavailable, add the effect only at the edges of the list and preserve its existing scroll behavior. Skip custom bounce when reduced motion is enabled.

## Tune opacity independently

Opacity can have its own start, end, and easing within the same transition. Keep position, scale, and total duration fixed when comparing fade timing.

- **Entering.** When the element should be legible early, bring it from 0% to 100% opacity before it stops so the final movement plays at full opacity.
- **Leaving.** For a soft exit, try fading from 100% to 0% just before movement ends, with only a short invisible tail. When the user needs to see where the element goes, keep it visible until the destination is clear.
- For a 300 ms move, compare completing the opacity change at 240 ms and at 300 ms. Hold the rest of the transition constant.

## Animation preview panels

- When adding easing to an animation preview panel, offer the four presets. Default to the curve already in use. If it differs from all four presets, keep it as a selectable “Current curve.” Apply the selection on the next preview or replay, reuse it across coordinated elements, and keep the other preview settings intact.
- If the panel has a duration control, start from the current duration or the range for that interaction. Preserve existing product limits and let short feedback previews reach about 100 ms where applicable. Hold easing constant when comparing durations.

Timing references include [Val Head](https://valhead.com/2016/05/05/how-fast-should-your-ui-animations-be/), [Taras Skytskyi](https://uxdesign.cc/the-ultimate-guide-to-proper-use-of-animation-in-ux-10bd98614fa9), and NN/g on [animation duration](https://www.nngroup.com/articles/animation-duration/) and [system response times](https://www.nngroup.com/articles/response-times-3-important-limits/).
