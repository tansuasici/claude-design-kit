# Motion

How to decide whether something moves, and how it moves if it does.

## 1. Should it animate at all?

| How often the user sees it | Decision |
|---|---|
| 100+ times a day (keyboard shortcuts, command palette) | **No animation.** |
| Tens of times a day (hover, list navigation) | Near-imperceptible, or nothing |
| Occasionally (modals, drawers, toasts) | Standard animation |
| Rarely or once (onboarding, success, celebration) | Delight is allowed here |

Keyboard-initiated actions don't animate. Producing zero lines of motion code is often the right outcome.

## 2. Name the purpose
**Feedback** · **spatial consistency** (where it came from or went) · **state indication** · **preventing a jarring change** · **explanation** (marketing and onboarding) · **delight** (rare tier only).
If you can't name one, don't build it. Data the user is reading or acting on doesn't move for style.

## 3. Cheapest tool that works
CSS transition → CSS `@starting-style` (entry) → CSS animation (predetermined, stays smooth under load) → WAAPI → Motion/Framer (springs, layout, exit, gestures).
If the task needs a *component* (toast, drawer, menu), use an accessible primitive. Don't hand-roll one.

## 4. Properties
- Animate **`transform` and `opacity` only**. `clip-path` is also acceptable. `height` is tolerated for accordions only.
- **Never use `scale(0)`.** Start from `scale(0.95–0.97)` plus `opacity: 0`.
- Popovers, menus and tooltips scale from the **trigger** (`transform-origin`). Modals stay centered.
- Never use `transition: all`. Name the properties (`transition-colors`, `transition-[transform,opacity]`).
- Animated blur stays small (under ~20px). Use `will-change` only after you've seen an actual problem.
- In Motion/Framer, prefer the full `transform` string over `x`/`y`/`scale` shorthands for motion that runs while the page is busy.
- Budget: 16.7ms a frame at 60Hz, **8ms at 120Hz** (most phones). Design against the smaller number.

| Tier | Properties | Cost |
|---|---|---|
| Composite only | `transform`, `opacity` | Cheapest |
| Paint + composite | `box-shadow`, `border-radius`, `color`, `background` | A redraw every frame |
| Layout + paint + composite | `width`, `height`, `padding`, `margin`, `top`, `left` | Re-measures, and moves the things around it |

- Drop a tier when you can: size → `scale()`, position → `translate()`, an animated `box-shadow` → `filter: drop-shadow()` (composited in Chrome; measure elsewhere).
- Never animate through React state: a `setState` per frame (in `requestAnimationFrame`, `pointermove`, `scroll` or drag handlers) re-renders every frame. Write `transform` on the element or use a motion value.

## 5. Easing and duration

**Easing**

| Situation | Curve |
|---|---|
| Entering or exiting | ease-out: `cubic-bezier(0.23, 1, 0.32, 1)` |
| Moving or morphing on screen | ease-in-out: `cubic-bezier(0.77, 0, 0.175, 1)` |
| Drawer / sheet | `cubic-bezier(0.32, 0.72, 0, 1)` |
| Hover color change | `ease` |
| Constant motion (progress, marquee) | `linear` |

**Never use ease-in on UI.** It delays the exact moment the user is watching.
(`cubic-bezier(0.22, 1, 0.36, 1)` is practically the same strong ease-out. Use whichever one the project already has. Don't add both.)

**Duration**

| Element | Duration |
|---|---|
| Press feedback, hover, toggles | 100–160ms |
| Tooltips, small popovers | 125–200ms |
| Dropdowns, selects | 150–250ms |
| Modals, drawers | 200–300ms |
| Stagger between items | 30–60ms, total under ~300ms (see §8) |
| Marketing and explanatory | longer if needed |

**Product UI stays under 300ms.** 300–500ms is allowed only for page entrances on landing pages and first-load moments, never on repeated interactions.
Rise distance on enter: 6–12px. Press scale: 0.97–0.98. Exits can be faster than enters.

**Springs** are for drag with momentum, interruptible gestures, and things that should feel alive: `{ type: "spring", duration: 0.5, bounce: 0.2 }`. Keep bounce at 0.1–0.3. Avoid bounce on ordinary UI.

## 6. Interruption and exit
- Anything that can fire twice in a second (toasts, toggles) uses **transitions, not keyframes**. Transitions retarget; keyframes restart.
- Exit the way it entered.
- Use asymmetric timing where the user is deciding: the deliberate phase is slow (hold-to-confirm, `linear` because it shows time passing), the system response is snappy (`ease-out` snap-back on early release).
- Interrupt test: close it while it opens and open it while it closes; toggle it five times in a second (it ends in the last state); press Escape halfway (it closes, focus returns to the trigger); click the page behind while it closes (the click goes through).

| What you see | Cause | Fix |
|---|---|---|
| Jumps to fully open, then closes | `@keyframes` restart from frame one | A transition between two states, `@starting-style` or a `data-mounted` attribute for the entry |
| Restarts from zero on every click | A changing `key`, or `initial` applied again | Keep it mounted and change its state |
| Clicks do nothing until it's done | An `isAnimating` guard | Delete the guard |
| New content waits for the old to leave | `AnimatePresence mode="wait"` | `mode="popLayout"` or `"sync"` |
| Page stays blocked after closing | The overlay catches clicks while fading | `pointer-events: none` as soon as it starts closing |
| Vanishes or sticks after quick toggles | A stale timeout or `animationend` | Cancel it on every change; check current state before unmounting |

- Tooltips: delay the first one; once one is open, adjacent ones open instantly with no animation.

## 7. Accessibility and pointer gating
These ship **with** the animation, never as a follow-up.
```css
@media (prefers-reduced-motion: reduce) {
  .thing { transition: opacity 150ms ease; transform: none; }
}
@media (hover: hover) and (pointer: fine) {
  .card:hover { background: var(--surface-raised); }
}
```
Reduced motion means fewer and gentler animations, not zero: keep opacity and color, drop movement.
Autoplaying motion longer than 5s next to other content needs a pause, stop or hide control.

## 8. Several elements at once
- **Cast roles first.** One **lead** (moves first, travels most), **support** (shorter, smaller motion), **decoration** (fades in place, or nothing), **static** (everything else). If two things want to be the lead, that's a hierarchy problem motion can't fix.
- **One entrance per container.** If the panel slides in, its content is already there. Never animate a parent's entrance and stagger its children.
- **Together by default.** Parts of one object start together in one timing family. Order without meaning is just delay.
- **Stagger only when order means something**, never on menus, list rows or anything keyboard-driven. Vary it by importance, not a uniform metronome; stagger the first handful and let the rest arrive with the last.
- **Leaving frees the space at once**, so siblings close the gap while it fades (`AnimatePresence mode="popLayout"`, or `position: absolute` at its current spot). A view swap is a crossfade, not wait-then-enter.
- **Direction follows the action.** Forward enters from the right, back from the left. Exits are simultaneous, shorter, and leave the way they came; no reverse stagger.
- Nothing waits on choreography: every element is clickable as soon as it's visible.

## 9. Gestures
- **Track phase** (pointer down): the element follows the pointer 1:1, no easing, no spring. Write `transform` on the dragged element (not a CSS variable on a parent), and use `setPointerCapture` so the drag survives leaving the element. Past a boundary, rubber-band (a fraction of the distance) instead of stopping dead.
- **Release phase**: a spring seeded with the release velocity, or a CSS transition for a CSS-only component. Never a keyframe on anything a gesture can touch.
- **Dismiss on distance or velocity**: past ~40–50% of travel, or a fast flick. Distance-only thresholds ignore flicks. A failed gesture snaps back fast.
- **Bounce only after a drag** (force was applied); the same element closed by a button gets none.
- **Linked values** (overlay opacity, the page scaling behind) derive from drag progress, not separate animations, so they stay in step when the user reverses.
- Durations stay within §5; use an accessible primitive for drawers and sheets before hand-rolling one (§3).

## Never ship
| Never | Instead |
|---|---|
| `transition: all` | Named properties |
| `scale(0)` entrance | `scale(0.95)` plus opacity |
| `ease-in` on UI | Strong ease-out |
| Animation on a keyboard or 100+/day action | None |
| UI duration over 300ms with no reason | 150–250ms |
| `transform-origin: center` on an anchored popover | The trigger origin |
| Keyframes on toasts or toggles | Transitions |
| Animating width/height/top/left/margin | Transform and opacity |
| Ungated `:hover` motion | `@media (hover: hover) and (pointer: fine)` |
| Missing reduced-motion handling | A gentler variant |
| `animate-pulse` / `animate-ping` on non-live things | Static |
| Everything entering at once | One entrance per container; a varied stagger only where order means something (§8) |
| Uniform stagger, or a parent entrance plus staggered children | Roles and one entrance (§8) |
| `isAnimating` guards, `mode="wait"` on a view swap | Interruptible transitions, `popLayout` (§6) |
