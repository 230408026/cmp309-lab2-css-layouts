# Lab 2 — Two CSS Layouts (Taylan)

**Student:** Taylan Emre Timur (230408026@st.biruni.edu.tr)

## Files

```
lab2/
├── index.html    One document containing six .tile boxes (A–F)
├── styleA.css    Version A: vertical column layout
├── styleB.css    Version B: horizontal row + bottom-right corner box
└── README.md
```

`index.html` links `styleA.css` by default. Replace the `<link>` href with `styleB.css` to see the
other appearance; the HTML stays the same.

## Version A details

- `body` and `html` have zero margin and `100%` height.
- `.stage` is a column Flexbox container with `min-height: 100vh` and `justify-content:
  space-between`, so the six fixed-size boxes are equally spaced down the window and their gaps
  change when the window is resized.
- Each tile is `100px × 100px` with `box-sizing: border-box`, a `1px solid #687291` top border,
  40px Tahoma text and alternating backgrounds: odd tiles `#dfe1e7`, even tiles `#eeeff2`.
- `.last` (F) uses `#687291`, a `4px solid black` border and centers its letter vertically with
  Flexbox; `flex: 0 0 auto` prevents the boxes from overlapping or resizing.

## Version B details

- `.stage` is a non-wrapping Flexbox row (`flex-wrap: nowrap`) with `gap: 10px`, keeping A–E on a
  single line even in a narrow window.
- Tiles are `100px × 150px`, use `#eeeff2` and a `10px dotted #d0d0ff` left border; `padding:
  10px` leaves space between each letter and the edge.
- Hovering turns the cursor into a hand, the background yellow and the letter goldenrod.
- `.last` uses `position: fixed; right: 0; bottom: 0` so F stays at the bottom-right corner while
  the window is resized.

## Challenges

1. **Fixed box sizes inside Flexbox.** I set `flex: 0 0 auto` and `box-sizing: border-box` so the
   borders and padding would not enlarge or shrink the 100×100 / 100×150 tiles.
2. **One markup for two layouts.** Using `.stage` + `.tile` classes let each stylesheet decide
   between column and row, with only `.last` changing positioning.
3. **Keeping the row unwrapped.** `flex-wrap: nowrap` and a `gap` instead of margins made the
   horizontal Version B predictable across window widths.
