# CSS Lab Practical — Byte Café

**Partner A:** Amani  
**Partner B:** Joshua

This is an answer draft for the written questions. The cascade results and playground answers below are predictions from the supplied HTML/CSS. The browser-only card measurement still needs to be copied from DevTools on your computer. Fill in the personal reflections, actual contribution percentages, signatures, and published GitHub URL yourselves.

## Part 1 — Three ways to add CSS

| Step | #target prediction/result | Second paragraph prediction/result |
|---|---|---|
| A: external stylesheet only | Blue | Blue |
| B: internal green rule after external link | Green | Green |
| C: inline red on #target | Red | Green |
| D: internal rule moved above external link | Red (inline wins) | Blue (external rule is later) |

**Q1.1** In D, the external and internal paragraph selectors have equal specificity, so the later external rule wins. The inline declaration on `#target` has higher priority than either stylesheet declaration.

**Q1.2** External stylesheets can be reused across pages, and keeping styles outside HTML makes the content easier to maintain and keeps presentation consistent.

## Part 2 — Selector Gym

| Challenge | Selector | Matched elements |
|---|---|---|
| S1 | `p` | P1–P6 |
| S2 | `.intro` | P1, P3 |
| S3 | `.intro.highlight` | P3 |
| S4 | `#special` | P6 |
| S5 | `li.highlight` | L2 |
| S6 | `ul ul li` | L3a |
| S7 | `h2 + p` | P1, P4 |
| S8 | `h2 ~ p` | P1–P6 |
| S9 | `a[href^="https"]` | A1 |
| S10 | `a[href$=".pdf"]` | A3 |
| S11 | `input[type="email"]` | I2 |
| S12 | `input:disabled` | I3 |
| S13 | `li:first-child` | L1 and L3a |
| S14 | `h2, #special` | both h2 headings and P6 |

**Q2.1** S8 matches P1–P6. S7 matches P1 and P4, the two paragraphs immediately following an h2. The general sibling combinator matches every later paragraph with the same parent after an h2; the first h2 comes before P1–P3 and the second comes before P4–P6.

**Q2.2** `.intro.highlight` selects one element that has both classes (P3). `.intro .highlight` selects an element with class `highlight` inside a separate ancestor with class `intro`; there is no such nested element here, so it matches nothing.

**Q2.3** `:first-child` means an element is the first child of its own parent. L3a is the first li inside its nested ul, so it matches along with L1.

## Part 3 — Specificity Detective

Specificity is written as **(IDs, classes/pseudo-classes, element names)**. R9 in the exercise now uses `#case #evidence` for the requested change in Step 3.

| Element | Matching rules | Winner (specificity) | Predicted/expected color |
|---|---|---|---|
| E1 | R1 | R1 (0,0,1) | black |
| E2 | R1, R2, R4 | R4 (0,1,1) | purple |
| E3 | R1, R3 | R3 (1,0,1) | orange |
| E4 | R1, R2, R3, R4 | R3 (1,0,1) | orange |
| E5 | R1, R3, R5, R6, R7, R8 | R7 (1,1,0) | red |
| E6 | R1, R3, R5, R6, R7, R8, R9 | R9 (2,0,0) | magenta |
| E7 | R1, R3, R5, R6, R7, R8 | inline style | gray |
| E8 | R5, R8 | R8 (0,1,0; later equal-specificity rule) | navy |
| E9 | R1, R10 | R10 (0,1,2) | olive |
| E10 | R1 | R1 (0,0,1) | black |
| E11 | R11 | R11 (0,1,0) | crimson text (inherited by em) |

**Q3.1** Before the Step 3 edit, R9 (`#evidence`, 1,0,0) loses to R7 (`#case .clue`, 1,1,0), which has an additional class selector.

**Q3.2** `#case #evidence` has specificity (2,0,0), so it beats R7 and makes E6 magenta. Other selectors with at least two IDs that target E6 can also work.

**Q3.3** The `<em>` inherits crimson from `.box`. The link has its own browser link color, which overrides inherited color. The border is set on `.box`; borders do not inherit.

## Part 4 — Colours, units and typography

**Q4.1** A unitless `line-height` is multiplied by each element’s font size, so it scales naturally with nested text. `line-height: 0.5` gives half the font size as line spacing, which makes lines overlap or look cramped.

**Q4.2** For the current text color `#342820` on `rgb(253 246 236)`, the calculated contrast ratio is about **13.26:1**, which passes the 4.5:1 requirement for normal text. Confirm the value shown in DevTools after loading the page.

**Q4.3** Changing `--brown` updates every declaration that uses `var(--brown)` (currently five references in the stylesheet), so a palette change can be made in one place.

## Part 5 — Box model

| Width | Padding | Border | Margin | box-sizing | Predicted rendered border-box width |
|---:|---:|---:|---:|---|---:|
| 200 | 20 | 5 | 20 | content-box | 250px |
| 200 | 20 | 5 | 20 | border-box | 200px |
| 200 | 50 | 5 | 0 | content-box | 310px |
| 200 | 50 | 5 | 0 | border-box | 200px |

**Q5.1** With `content-box`, rendered width = CSS width + left/right padding + left/right borders. Margin is outside the border edge, so it affects spacing but not the rendered border-box width.

**Q5.2** Content width = 200 − 50 − 50 − 5 − 5 = **90px**.

**Card measurement:** record the content width × height, padding, border, and margin from DevTools on the running page. These dimensions depend on the viewport and browser, so they cannot be truthfully filled in without that measurement.

## Part 6 — Lists and tables

**Q6.1** Stripe only `tbody tr` so the header stays a solid contrasting color and only data rows alternate.

**Q6.2** With `inside`, wrapped lines start under the marker and text. With `outside`, wrapped lines align with the text rather than under the marker.

## Part 7 — Flexbox

**7A observations:**

- `space-between` puts the first and last items at opposite edges; `space-evenly` gives equal space around and between them.
- With `flex-direction: column`, the main axis is vertical, so `justify-content: center` centers items vertically.
- `align-items: stretch` stretches items across the cross axis when their size is automatic; `center` centers them across that axis. Item 3 is taller, which makes the difference visible.
- Giving item 2 `flex-grow: 1` makes it consume free space, leaving little or none for `justify-content` to distribute.
- With six items and a narrow stage, `nowrap` can overflow; `wrap` moves items onto additional lines.

**7B:** The card price `margin-top: auto` consumes extra vertical space above each price, aligning prices at the bottom when the cards have different text lengths.

## Part 8 — Grid

**8A observations:**

- `1fr 2fr` divides available track space in a 1:2 ratio.
- `grid-column: 1 / -1` makes item 1 span from the first to the last grid line.
- `grid-row: span 2` makes item 1 occupy two row tracks.
- `repeat(auto-fit, minmax(150px, 1fr))` fits as many columns as can meet the 150px minimum and changes the column count as the window changes.

**Q8.1** Flexbox can make a card row, but it lays items out along one main axis. Grid controls rows and columns together, so the cards line up in a two-dimensional layout.

## Part 9 — Positioning

| Position | Does the box move? Relative to what? | Do “Before”/“After” move? |
|---|---|---|
| static | No; normal document flow. `top` and `left` do not apply. | No |
| relative | Yes, from its normal position. | No; its original space remains reserved. |
| absolute | Yes, from the nearest positioned ancestor (the dashed stage). It leaves normal flow. | They stay in normal flow; the box no longer reserves its original space. |
| fixed | Yes, relative to the viewport. It leaves normal flow. | They stay in normal flow. |
| sticky | Sticks relative to its scrolling container after reaching the offset; it keeps its normal-flow space. | No |

The card needs `position: relative` so the absolutely positioned badge uses the card as its containing block.

**Q9.1** Without `position: relative`, the badge uses the nearest other positioned ancestor (or the initial containing block/page if none exists), so it appears away from the card.

## Part 10 — Responsive design

The viewport meta tag tells mobile browsers to use the device’s actual CSS viewport width rather than a wide desktop-like layout scaled down.

**Q10.1** `auto-fit` and `minmax()` let the grid fit as many cards as available space allows and reflow columns automatically.

**Q10.2** The sticky header takes up a large share of a phone’s short screen and can cover content while scrolling; making it static gives more usable screen space.

The requested 375px, 768px, and 1280px visual checks still need to be done in the browser/device toolbar.

## Part 11 — Debug Clinic

| # | Location | Problem | Fix | How to find it |
|---:|---|---|---|---|
| 1 | head, charset near line 4 | Charset metadata was after the title (best-practice issue). | Move `<meta charset>` to the start of `<head>`. | Compare head order with the instruction. |
| 2 | line 21 | Missing semicolon after `font-family`. | Add `;`. | Browser styles show the following declaration as invalid/ignored. |
| 3 | line 26 | `colour` is not a CSS property. | Use `color`. | Check the declaration warning in DevTools. |
| 4 | line 30 | `upper-case` is not a valid value. | Use `uppercase`. | Check the property value in DevTools. |
| 5 | line 33 | Selector used `ol`, while the books are in a `ul`. | Use `ul.books li::marker`. | Compare selector to the HTML element. |
| 6 | line 82 | HTML class was `card-tittle`, while CSS uses `.card-title`. | Change HTML class to `card-title`. | Compare class spelling. |
| 7 | line 46 | Invalid space in `12 px`. | Use `12px`. | Check the invalid value in DevTools. |
| 8 | line 60 | Pseudo-class was `:hoover`. | Use `:hover`. | Check pseudo-class spelling against CSS reference. |
| 9 | line 64 | Selector `#Contact` did not match lowercase `id="contact"`. | Use `#contact`. | Compare case; IDs are case-sensitive. |
| 10 | line 68 | The style element ended with another `<style>` tag. | Close it with `</style>`. | HTML structure showed the style block never ended. |
| 11 | line 91 | Email label `for="mail"` did not match input `id="email"`. | Change to `for="email"`. | Compare label target and input id. |

## Pair work, personal reflections and publication

**Reflection and contribution entries below are editable drafts. Replace anything that does not match your actual experience.**

### Amani — individual reflection draft

- **R1.** Specificity and the cascade were hardest for me at first. Comparing the matching selectors and checking the winning declaration in DevTools helped me understand why a rule applied.
- **R2.** I found the missing semicolon in the `font-family` declaration. I checked the invalid declarations in DevTools and saw that the browser ignored the next property because the previous declaration was not closed.
- **R3.** Joshua helped me check selectors against the HTML. Taking turns as driver and navigator made it easier to catch small mistakes and talk through the CSS.

### Joshua — individual reflection draft

- **R1.** CSS Grid was hardest for me because the column and row placement rules were new. Changing the playground controls helped me see how tracks and grid lines affect the layout.
- **R2.** I found that the Email label did not focus the email field. I compared the label's `for` value with the input's `id` and changed them to match.
- **R3.** Amani helped me reason through the cascade and explain why a more specific selector wins. The driver and navigator roles gave us a way to review each other's work as we went.

### Contribution statement draft

| Partner | Parts driven (as assigned) | Estimated contribution draft | Signature |
|---|---|---:|---|
| Amani | 1, 3, 5, 7, 9, 11 | 50% (edit to actual) | __________________ |
| Joshua | 2, 4, 6, 8, 10 | 50% (edit to actual) | __________________ |

**Live website URL:** ________________________________________________  
Publish the project on GitHub Pages and paste the actual URL here. Do not submit this worksheet until the URL and the browser-only measurements/checks above are filled in.
