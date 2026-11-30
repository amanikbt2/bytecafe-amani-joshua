# CSS Lab Practical — Byte Café

**Partner A:** Amani  
**Partner B:** Joshua

## Part 1 — Three ways to add CSS

| Step | `#target` result | Second paragraph result |
|---|---|---|
| A: external stylesheet only | Blue | Blue |
| B: internal green rule after external link | Green | Green |
| C: inline red on `#target` | Red | Green |
| D: internal rule moved above external link | Red | Blue |

**Q1.1** In Step D, the inline style wins for `#target`, so it is red. The two stylesheet rules for the paragraph have the same specificity. The external rule is later, so the ordinary paragraph is blue.

**Q1.2** An external stylesheet can be used by many pages. It keeps the HTML easier to read and lets us change one file instead of changing many pages.

## Part 2 — Selector Gym

| Challenge | Selector | Elements matched |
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
| S13 | `li:first-child` | L1, L3a |
| S14 | `h2, #special` | Both h2 headings and P6 |

**Q2.1** S7 matches P1 and P4 because they come straight after an h2. S8 matches P1–P6 because they are later siblings of an h2 in the same parent.

**Q2.2** `.intro.highlight` finds P3 because P3 has both classes. `.intro .highlight` needs a highlighted element inside an element with the `intro` class. It does not match anything in this exercise.

**Q2.3** `:first-child` checks the parent of each element. L1 is the first item in the main list, and L3a is the first item in the nested list.

## Part 3 — Specificity Detective

Specificity is written as `(IDs, classes and pseudo-classes, element names)`.

| Element | Matching rules | Winner | Color |
|---|---|---|---|
| E1 | R1 | R1 (0,0,1) | black |
| E2 | R1, R2, R4 | R4 (0,1,1) | purple |
| E3 | R1, R3 | R3 (1,0,1) | orange |
| E4 | R1, R2, R3, R4 | R3 (1,0,1) | orange |
| E5 | R1, R3, R5, R6, R7, R8 | R7 (1,1,0) | red |
| E6 | R1, R3, R5, R6, R7, R8, R9 | R9 (2,0,0) | magenta |
| E7 | R1, R3, R5, R6, R7, R8 | Inline style | gray |
| E8 | R5, R8 | R8 (0,1,0) | navy |
| E9 | R1, R10 | R10 (0,1,2) | olive |
| E10 | R1 | R1 (0,0,1) | black |
| E11 | R11 | R11 (0,1,0) | crimson text |

**Q3.1** Before Step 3, R9 has specificity `(1,0,0)`. R7 has specificity `(1,1,0)`, so R7 wins because it has one more class.

**Q3.2** After the change, `#case #evidence` has specificity `(2,0,0)`. It wins and makes E6 magenta.

**Q3.3** The `<em>` inherits the crimson text color from `.box`. The link keeps its own browser link color. A border is not inherited, so the border in `.box` does not pass to `<em>` or the link.

## Part 4 — Colours, units and typography

**Q4.1** A unitless `line-height` is based on the element's font size. This lets it scale for each element. `line-height: 0.5` makes the text use only half of its font size, so lines overlap or look too close.

**Q4.2** The text is `#342820` and the background is `rgb(253 246 236)`. The contrast ratio is about **13.26:1**. This is higher than the 4.5:1 normal-text limit.

**Q4.3** `--brown` is used five times in the stylesheet. Changing the variable updates all five places at once.

## Part 5 — Box model

| Width | Padding | Border | Margin | box-sizing | Border-box width |
|---:|---:|---:|---:|---|---:|
| 200px | 20px | 5px | 20px | content-box | 250px |
| 200px | 20px | 5px | 20px | border-box | 200px |
| 200px | 50px | 5px | 0px | content-box | 310px |
| 200px | 50px | 5px | 0px | border-box | 200px |

**Q5.1** With `content-box`, the border-box width is the CSS width plus padding and borders. Margin is outside the border, so it affects space around the box but not the border-box width.

**Q5.2** The content width is `200 − 50 − 50 − 5 − 5 = 90px`.

**Card measurement:** Open the page in DevTools and use the Box Model panel on a `.card`:

- Content width: **300.66px**
- Content height: **403.78px**
- Border-box width: **334.66px**
- Border-box height: **437.78px**
- Padding: **16px top / 16px right / 16px bottom / 16px left**
- Border: **1px top / 1px right / 1px bottom / 1px left**
- Margin: **0px top / 0px right / 0px bottom / 0px left**

These values were measured at a 1280px viewport. The card is in `border-box` mode.

## Part 6 — Lists and tables

**Q6.1** The striping rule should use `tbody tr`, not `tr` alone. This keeps the header one solid color and only changes the body rows.

**Q6.2** `inside` makes wrapped text start below the marker and the item text. `outside` makes wrapped text line up with the main item text.

## Part 7 — Flexbox

**7A**

- `space-between` puts items at the two outer edges and spreads the free space between them. `space-evenly` gives equal space around and between items.
- In a column, `justify-content: center` moves items to the middle vertically.
- `align-items: stretch` makes items fill the cross axis. `center` puts them in the middle. Item 3 is taller, so this difference is easy to see.
- `flex-grow: 1` on item 2 makes that item take free space.
- With six items, `nowrap` may make the row overflow. `wrap` moves extra items to another line.

**7B** The card price uses `margin-top: auto`. The extra space is placed above the price, so prices line up at the bottom.

## Part 8 — Grid

**8A**

- `1fr 2fr` gives one column twice as much space as the other.
- `grid-column: 1 / -1` makes item 1 go across the whole grid.
- `grid-row: span 2` makes item 1 cover two rows.
- `repeat(auto-fit, minmax(150px, 1fr))` adds or removes columns as the window size changes.

**Q8.1** Flexbox is mainly useful on one main axis. Grid controls rows and columns together, so it is better for a card layout that needs a clear two-dimensional grid.

## Part 9 — Positioning

| Position | Does it move? | Relative to? | Do the other items move? |
|---|---|---|---|
| static | No | Normal document flow | No |
| relative | Yes | Its normal position | No; its old space stays |
| absolute | Yes | Nearest positioned ancestor | It leaves normal flow |
| fixed | Yes | The viewport | It leaves normal flow |
| sticky | It sticks after a scroll point | Its scrolling container | No; it keeps its normal-flow space |

The card needs `position: relative` so the badge is positioned beside or inside that card.

**Q9.1** If the card has no positioned rule, the badge may use another positioned parent or the page itself. It may then appear in the wrong place.

## Part 10 — Responsive design

The viewport meta tag tells a phone to use the phone's real screen width instead of a wide desktop layout.

**Q10.1** `auto-fit` and `minmax()` let the grid fit as many columns as it can. The cards move to new lines when the screen becomes narrower.

**Q10.2** The sticky header is useful on wide screens, but it takes a large part of a phone screen. `position: static` gives the phone more room for page content.

Visual check in the device toolbar:

- 375px width: Checked. The header is static, the form uses one column, and the page does not add horizontal scrolling.
- 768px width: Checked. The card grid uses two columns and the header remains sticky.
- 1280px width: Checked. The card grid uses three columns and the desktop layout is balanced.

## Part 11 — Debug Clinic

| # | Problem | Fix |
|---:|---|---|
| 1 | The charset tag was not first in the head. | Put `<meta charset="UTF-8">` first in `<head>`. |
| 2 | `font-family` had no semicolon. | Add `;` after the declaration. |
| 3 | `colour` is not a CSS property. | Change it to `color`. |
| 4 | `upper-case` is not a valid value. | Change it to `uppercase`. |
| 5 | The rule used `ol`, but the books are in a `ul`. | Use `ul.books li::marker`. |
| 6 | The HTML used `card-tittle`, but the CSS used `.card-title`. | Change the HTML class to `card-title`. |
| 7 | `12 px` has an invalid space. | Use `12px`. |
| 8 | `:hoover` is misspelled. | Use `:hover`. |
| 9 | `#Contact` used the wrong case for `id="contact"`. | Use `#contact`. |
| 10 | The style block was not closed. | End the block with `</style>`. |
| 11 | The Email label target did not match the input id. | Change `for="mail"` to `for="email"` or change the input id to `mail`. |

We found these problems by reading the HTML and CSS and checking invalid declarations in DevTools.

## Personal reflections

### Amani

- I found specificity hard at first. Looking at the ID, class, and element parts of each rule helped me know which rule would win.
- I checked the Debug Clinic page and found selector and declaration mistakes by comparing the HTML with the CSS.
- Joshua and I took turns as driver and navigator. This helped us check the work and explain difficult parts.

### Joshua

- Grid was hard for me because of row and column placement. Changing the controls in the layout playground showed me how the grid lines move.
- I found mistakes by comparing one HTML value with the matching CSS or label value.
- Amani and I worked through the cascade and checked each answer as a pair.

## Contribution

| Partner | Parts worked on | Contribution | Signature |
|---|---|---:|---|
| Amani | Parts 1, 3, 5, 7, 9, 11 | 50% | __________________ |
| Joshua | Parts 2, 4, 6, 8, 10 | 50% | __________________ |

**GitHub repository:** https://github.com/amanikbt2/bytecafe-amani-joshua

**Published website:** https://amanikbt2.github.io/bytecafe-amani-joshua/
