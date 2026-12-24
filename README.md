# syslUI

A declarative retained user interface for sysl, for a machine with a heap.

```
dependencies {
  syslui { git = "github.com/sysl-lang/syslui", version = "0.3.3" }
}
```

**The presentation is not in here.** What the toolkit produces is a block of premultiplied ARGB32
pixels, and putting those on a screen is somebody else's job — [`syslui-sdl`](https://github.com/sysl-lang/syslui-sdl)
is that somebody for a window, on a desktop and on a phone. It is a separate package because a link
directive is never pruned: SDL3 has no business on the link line of a program that draws into a
panel, which is the same argument that makes SDL3 four packages in this org rather than one.

It began as a probe — card `0203` asks six questions about whether the architecture decided in
`0168` survives contact with the compiler — and all six are answered. What is here now is a styling
layer built on top of those answers: chainable modifiers, a view whose appearance is decided while it
is drawn, and animation. The API is still moving.

`imui` is the sibling for a panel on a microcontroller and is not replaced by this. It refuses a
retained tree on purpose, and the split between the two is by application size rather than by
device.

**Desktop first**, mobile once it works well there, embedded only maybe.

## What the probe has established

Two hundred and fifty-nine tests, `sysl test .` green — and all six of card `0203`'s questions answered.

- **A modifier chain works.** `text("hi").padding(8).background(red)` — the modifiers are trait
  defaults on `View` returning `&View`, with `&self` receivers so a wrapper stores the child's box
  rather than a copy. Object safety admits them because `Self` appears nowhere but the receiver.
- **The erasure survives a wrapper.** A leaf, a modifier chain and a fixed frame meet in one
  `Buf[&View]`. The Rust failure mode — a default returning a box needs `Self: Sized`, so it is
  unavailable on the trait object — does not occur.
- **`weak Fn() -> unit` is a working dependent list, and the drop is the unsubscribe.** A dependent
  whose last strong reference has gone is swept on the next notify, so no teardown path in the
  framework has to remember to unhook.
- **State that outlives a rebuild lives in the signal, and the view stays stateless.** A scroll
  offset in a `&Signal[int]` survives the entire tree being thrown away and built again — verified
  by building a *different* tree that shares only the signal. This was the question most likely to
  move the architecture, and it did not.
- **One layout pass works** — constraints down, sizes up, the parent places.
- **A rebuild costs about 22 ns and one allocation a node**, which is nothing, and **the drawing
  costs four orders of magnitude more**. Measured through `syslui-demo --bench`, a real frame at
  900×660 with a counting allocator, at three list lengths:

  | rows | boxed nodes | rebuild | + rasterize | upload | allocations a rebuild |
  |---:|---:|---:|---:|---:|---:|
  | 30 | 92 | 2.8 µs | 4.71 ms | 65 µs | 124 |
  | 300 | 632 | 14.6 µs | 4.65 ms | 66 µs | 664 |
  | 3000 | 6032 | 126.9 µs | 5.21 ms | 64 µs | 6064 |

  Three things worth reading off that table. **The rebuild is linear in the node count and free** —
  0.76% of a 60 Hz frame at three thousand rows. **The frame is nearly flat in the list length**,
  because a row outside the clip is measured and not painted; before culling, three hundred rows
  cost 7.74 ms against twenty rows' 4.98 ms, and now the two are the same to within noise. And
  **the upload is not the problem anybody expects it to be**: 2.3 MiB across to the GPU every frame
  is 0.4% of the budget.

  What is left is the rasterizer, and it is almost all text — the same window with no list at all
  draws in 0.51 ms. The demo holds a vsync-locked 120 fps.

  **So the per-frame arena the mobile survey argued for is refused, and by a wider margin than
  before**: allocation is now three parts in a thousand of a frame.

## What a program looks like

```
column(spacing = 10):
    text(s"count: ${count.read()}").padding(6)

    row([
        button("increment", () -> count.set(count.read() + 1)),
        button("decrement", () -> count.set(count.read() - 1))
    ], 10)

    scroll(column(rows.map(r -> text(r).padding(3)), 0), offset, 420)
```

The block fills the first parameter no written argument took, so naming `spacing` ahead of it still
leaves the block to `children`. A `for` cannot go inside one — a block is a list of expressions —
so a list whose length is known only while running is named with `sysl.seq`'s `map` and handed to
the container whole, rather than accumulated into a `Buf` beside the call.

## The architecture, in one paragraph

`View` is an ordinary object-safe trait and children are `[]&View`, so the tree is erased and kept
alive by ARC. There is **no reconciler**: diffing an erased tree would have to ask a node what type
it is, which object safety deliberately refuses, so a write to a `Signal[T]` notifies exactly what
read it instead. That is where SolidJS, Svelte 5, Angular and Swift Observation all landed. SwiftUI
encodes the whole tree in the static type of `body` and pays for it with associated types and an
opaque result type; that buys no box per node, which is worth having on a microcontroller and worth
very little here.

**State kept outside a `Signal`** asks for a rebuild with `invalidate()` (since 0.1.17). It moves the
same counter, `writes()`, that `Signal.set` moves, so the frame loop builds the tree on its next frame
and every `Derived` works itself out again. Several calls before a frame cost one rebuild.

## Styling, and why a hover needs a view of its own

A tree is built before anything knows where the pointer is — that is what a rebuild *is*, a function
of the application state alone — so a node cannot be handed the colour it will need. Immediate mode
does not have this problem: `imui` draws and tests the pointer in the same call, so a hover effect
there is an `if`.

So a node carries every appearance it might take and chooses while **painting**, which is the only
moment a view knows its rectangle and can ask the canvas about it. That is SwiftUI's `ButtonStyle`
exactly, arrived at from the other direction:

```
reactive((i, t) -> text(label)
    .foreground(WHITE)
    .padding(8)
    .background(if i.pressed() then sunk else lifted, 6)).on_tap(f)
```

`measure` uses the resting state and never another, or a style a pixel wider when hovered would
relayout the row under the cursor and shove its neighbours out from under the pointer.

The modifiers are `padding`, `background(color, radius)`, `border(color, width, radius)`,
`foreground(color)`, `frame` and `on_tap(f, id)`, whose optional `id` [lets the keyboard reach the
view](#buttons-and-the-rest-from-the-keyboard). A border is drawn **inside** the rectangle layout already
settled on, so adding one moves nothing. Text colour is canvas state rather than a parameter on
`text`, which is what lets a styled view set the ink around whatever it wraps.

## The controls

`switch`, `checkbox`, `radio`, `slider`, `progress`, `meter` and `divider`, in `widgets.sysl`. Every one of
them is the same four things: a size it asks for, some filled rounded rectangles, a question put to
the canvas about the pointer, and a phase easing toward the answer. There is nothing else, because
`Canvas` offers nothing else — which is what lets a switch drawn as two rounded rectangles be a
switch on a phone as well as on a desktop.

**A control owns no state.** A `&Signal[bool]` is passed in, read while painting and written when
tapped, so a rebuild between those two moments changes nothing. That is `scroll.sysl`'s finding
applied everywhere, and it is what makes a control safe to throw away sixty times a second.

Three of them are worth singling out:

- **A checkbox is a `Reactive` wrapping a `Row` wrapping a state-dependent leaf**, so pointing at
  the *label* lights the *box*. No widget had to be told about another; it is the styling layer
  composing somewhere other than a button.
- **A radio group is a `column` of options over one `int`, and there is no `RadioGroup` view.** The
  mutual exclusion it exists for lives entirely in the signal its options share, so there is no state
  in which two are on and nothing anywhere has to clear the previous one — which is also why an
  option is callable on its own and can sit in a different half of a form from its siblings.
- **A slider is the one thing that reads the pointer's position**, because a hit region carries no
  coordinate and a control whose value *is* a coordinate cannot be served by one. So `Canvas` gained
  `pointer()`, the drag happens during `paint`, and the write is guarded on the value actually
  changing — an unguarded one would mark every frame dirty for as long as a pointer rested on a
  slider nobody was moving.

**A slider is generic over its value**, so one function serves an `int` and a `real`, and the value
is always a whole number of `step`s from `lo`:

```
slider(r, 0.0, 1.0, 260)                            // a real, continuous
slider(n, 0, 100, 260)                              // an int, a step of one
slider(n, 0, 100, 260, step = 2)                    // an int, in twos
slider(cutoff, 20.0, 2000.0, 260, step = 10.0)      // Hz, in tens
slider(threshold, 0.0, 1.0, 260, step = 0.01)       // a fraction
slider(hold, 0.1, 5.0, 260, step = 0.1, id = 3)     // seconds, and the arrow keys once tapped
```

A step that does not divide the range leaves `hi` unreachable — the far end is the last step that
fits, as an HTML range input's is — and a `real` slider given a step of `0.0` follows the pointer
with no grid at all. **The step is `step: T = T.zero()`**, and zero means the finest grid `T`
holds: continuous at `real`, one at `int`. **The keyboard is opt-in**: given an `id`, a tapped slider moves a step
per arrow and to either end with Home and End, and its knob is lit while it has the keys. A slider
with no `id` draws exactly as it did before it was generic.

**A meter is a reading on a scale with the stretch of it that counts as right marked** — a tuner's
cents, a balance control's centre-zero, a level against the mark it should reach:

```
meter(cents, -50.0, 50.0, 380, band = 5.0)                                // in tune within five cents
meter(level, 0.0, 1.0, 380, band = 0.1, target = 0.75, role = .Accent)   // a level and its mark
```

Nothing in `Canvas` draws at an angle, so the needle cannot turn: the scale is a strip with ticks at
the tenths and major ones at both ends and the target, the band within `band` of `target` is shaded
in the theme's `success`, and the needle is a bar standing across it. It **eases toward the reading**
as a progress bar's fill does, so a jittery measurement reads as a needle settling; it takes the
`success` colour while the *reading* is inside the band, edges included, and the role's colour
outside it. A reading past either end pins to that end, and one that is not a number draws no needle.

### Told of a change by the user

`switch`, `checkbox`, `radio`, `radio_group`, `slider`, `tabs`, `section`, `text_field` and `text_area`
each take an `on_change`, called with the new value after the user changed it:

```
checkbox(grid, "Grid", on_change = on -> save("grid", on))
slider(volume, 0, 100, 260, on_change = v -> player.volume(v))
```

**It is never called for a value the program wrote**, which is what tells it from watching the signal: a
handler that writes the signal does not call itself. The signal holds the new value by the time it is
called, and it is not called where the value stays what it was, as when the chosen option is tapped again.
A slider calls it for each value a drag passes through; while the pointer is held the value is where the
pointer is, so a handler that writes another is asked again each frame. It defaults to doing nothing.

## Theming

A `Theme` is a palette and a handful of metrics: six role colours, a text colour for labels on filled
controls, ink, inert, ground, panel, edge, alt, a corner radius, a padding, three lifts, a soft mix
— and a table's look, a grid and a scale of text sizes (below). Every
control reads all of its appearance off it and computes none of it, which is the whole test of
whether a theme is finished.

**It lives on the canvas, for the same reason the pointer and the phases do: the tree has nowhere to
keep it.** A node is built before anything knows what it will be drawn into, so a colour cannot be
handed to it at construction. And it is a *stack* rather than a field, so a subtree can be restyled
— the discipline `ink`/`unink` and `clip`/`unclip` already keep.

```
switch(on)                                  // the theme's primary
switch(on, .Success)                         // a role: green here, green in every theme
button("Delete", drop, .Error)
panel.restyle(t -> light())                  // this subtree, and everything under it
button("Brand", f).tinted(0xE2007A)          // a colour the palette has no name for
```

`Themed` holds a **function** `Theme -> Theme` rather than a theme, which is what makes restyles
nest: a wrapper storing a whole theme could only replace one, and could not have known what the
theme above it did anyway. `measure` pushes as well as `paint`, and that is load-bearing — `pad` and
`radius` are in the theme, so a restyled button is a different *size*.

**A caller names a role and never a colour, because a caller cannot see the theme.** A hex literal
at a call site is a colour that will still be there when the light theme is not. Six roles is what
every design system converges on and they are not interchangeable: `Error` and `Warning` differ in
whether the action can be undone.

### Button variants

Four shapes × six roles = twenty-four appearances out of ten numbers, and every one of them moves
when the theme does.

| variant | what it is |
|---|---|
| `Filled` | the colour is the ground, label in `on_fill`. The loud one; one to a screen |
| `Outline` | an outline and a label in the colour, and **no ground at all** |
| `Dashed` | an outline that is dashed — says "not yet" where a solid one says "no" |
| `Soft` | a muted ground mixed from `ground` toward the colour. The one that scales |

**`Outline` fills nothing, ever, and that is a constraint rather than a taste.** `Canvas` has no
alpha, so a "transparent" ground would have to be painted in whatever is behind it — and a view does
not know what is behind it. Its hover is carried by the outline and the label brightening and the
outline thickening, which needs no such knowledge and is why it is the one variant that can sit on
an unknown surface.

`Canvas.stroke` gained a `dash` for the dashed one: **one number, not a pattern**, meaning that many
pixels on and that many off. A general dash array would be a slice a backend has to keep alive past
the call, and what a dashed border is *for* is saying "provisional" at a glance.

### Text sizes

Text has a size per subtree, in two layers. **Underneath, `.font_size(pt)`** draws and measures
everything inside it at `pt`; **on top, `.text_style(style)`** names one of the theme's four sizes,
each a multiple of the size the canvas was made with — so `app(..., size = 18.0)` scales the
headings with the body text, and a `.restyle` moves every heading under it.

```
text("E2").font_size(64.0)                   // one-off: a tuner's note name
text("Settings").text_style(.Title)          // a role: however big a title is here
panel.restyle(t -> t with { text = t.text with { display = 3.0 } })
```

| style | multiple of the base | at 15 |
|---|---|---|
| `Display` | 2.5 | 37.5 |
| `Title` | 1.5 | 22.5 |
| `Body` | 1.0 | 15 |
| `Caption` | 0.8 | 12 |

**Both passes see the size**, which is the half a colour never needed: a row holding a big label is
laid out by the big label's metrics and painted by them, so nothing is clipped. Sizes nest — the
innermost wins, and a sibling after the subtree is back at what was in force before it — and an
overlay is painted at the size in force where it was raised. On the canvas it is a stack like the
theme's (`push_font_size`/`pop_font_size`, `font_size()`, `base_font_size()`), every member
defaulted, so a backend that ignores it draws everything at one size and still compiles.
`PlutoCanvas` reads the face's metrics once per size and remembers each run's width per size.

A size is a `real`, so it is written `64.0` — an integer literal is not one.

### Bold and italic

```
text("Unsaved").bold()
text("see the manual").italic()
paragraph(warning).bold().italic()           // both, in either order
```

A subtree again, in both passes, and carried by an overlay as the size is. On the canvas it is one
more stack — `push_font_style(font_style(bold = true))`, `pop_font_style()`, `font_style()` — read by
`text`, `text_size`, `text_at` and `text_x` alike, and defaulted, so a backend without it draws
everything regular.

**The program supplies the faces**: `pluto_canvas(vg, face, size, bold = …, italic = …,
bold_italic = …)`, each an optional PlutoVG font. `syslui-sdl` finds them beside the font it opens.

- **A style with no face is made from the nearest one there is**: its outlines are thickened by a
  twenty-fourth of the size, or leaned by twelve degrees. It is not what a type designer would have
  drawn, and it is what a browser does, because a word marked bold that looks like every other word
  says nothing.
- **A style never changes a line's height or its baseline**, which are the regular face's throughout.
- **A made style has exactly the advances of the face it was made from**, so a monospaced run stays on
  its grid. A bold face has its own: the same ones in a family like Menlo or DejaVu Sans Mono, and
  wider in most proportional ones. A caller that needs a grid of an arbitrary pair of files measures
  both.
- **A character the bold face lacks is taken from the regular one and thickened to match**, by itself;
  the rest of the run keeps the bold face. One that the regular face lacks too comes from a fallback.

### Characters the font lacks: CJK, symbols, emoji

`pluto_canvas(…, fallbacks = faces)` takes an ordered list of faces to look in for what the text's own
face lacks. `syslui-sdl` passes the machine's; a program with its own canvas makes them from bytes:

```
fallback_font(() -> Some(bytes))        // face 0; a second argument picks one from a collection
```

- **A fallback is read at the first character that is missing**, and once. A program that never shows
  one pays nothing for the list.
- **A word comes from one face where any one has all of it**, and only otherwise from the first few.
- **The line keeps the main face's height and baseline**, and bold and italic are made for a fallback as
  they are for the main face.
- **An accent, a joiner or a variation selector stays with its letter**, which is drawn whole by one face.
- **A letter and an accent typed as two characters are drawn as the accented letter**, `e` and U+0301 as
  `é`, wherever the text's own face or a fallback has it, with or without fallbacks given. A Mac's file names come
  apart like that, Hangul and kana included. They are measured as they are drawn, a click lands on either
  side of the two and not between them, and the string is not changed. **A mark that makes no character the
  face has is not placed over its letter**: it is drawn after it, in the room the font gives a mark. That
  is `x` with an accent, and most Hebrew points.
- **Emoji are pictures, in colour**, from a face that keeps PNGs: `sbix` (Apple) or `CBDT` (Noto). Flags,
  skin tones, keycaps and joined people are one picture where the face has one. A face with only `COLR`
  layers is passed over.
- **A character no face has is the main face's missing-character box**, as is everything it lacks on a
  canvas given no fallbacks. Text the main face has is drawn exactly as without them.

`c.text_in(r, t)` draws as `text` does, but keeps a run from a fallback to the width of `r`: centred, and
smaller where it is too wide. That is how a grid of cells places a wide character in its two.

The four Powerline separators, U+E0B0 to U+E0B3, are drawn as shapes on a canvas with fallbacks whose face
lacks them, and `text_in` fills `r` with one. Other private-use characters mean what each font decided, so
they are looked for in a face the program chose and not in one made with `private_use = false`, which is how
`syslui-sdl` makes those it finds.

## Positioning: the grid

`Row` and `Column` answer *what comes after what*. A grid answers *where*.

A row gives each child the width that child measured to, so a form laid out as rows has its fields
starting wherever their labels' text happened to end — which looks like an accident, because it is
one. A grid divides the width into equal columns and a child says how many it takes, so two children
in different lines line up because they were given the same fractions rather than because their
contents were the same length.

```
grid():
    text("volume").padding(4).cell(4)
    slider(volume, 0, 100, 260).cell(16)
    text(s"${volume.read()}%").padding(4).cell(4)

    text("progress").padding(4).cell(4)
    progress(done, 380, .Success).cell(16)
    text("").cell(4)
```

**Two counts, chosen to be complementary rather than coarse and fine.** Both give halves, thirds and
sixths; each gives one thing the other cannot.

| | halves | thirds | quarters | fifths | sixths | eighths | tenths |
|---|---|---|---|---|---|---|---|
| **24** | 12 | 8 | 6 | — | 4 | 3 | — |
| **30** | 15 | 10 | — | 6 | 5 | — | 3 |

`COLUMNS_24` is the default — quarters and eighths are what an ordinary layout is made of.
`COLUMNS_30` is for a layout with fifths in it, which 24 simply cannot express.

**60 and 120 are the obvious alternatives and are deliberately absent.** Each exists only to hold
both families at once, and the price is a count whose spans stop meaning anything at a glance: a span
of 40 in 120 reads as a number, where 6 in 30 reads as a fifth. Two small grids you can do arithmetic
on in your head beat one large one you cannot.

**The count lives in the `Theme`**, for the same reason the colours do: what makes a grid worth
having is that things in different parts of an interface line up, and they can only do that if
nobody chose separately. A section wanting fifths writes
`.restyle(t -> t with { columns = COLUMNS_30 })`.

`.cell(span, offset)` skips `offset` columns first, a line wraps when it runs out, and an unmarked
child takes the whole width. **`.cell` must be the last link in a chain** — a wrapper outside it
would answer the grid's question for itself, the same rule that makes `.frame()` stop a `Spacer`
being flexible.

The edges are computed as `col * (w + gutter) / cols` rather than from a column width, so the
rounding falls between columns instead of accumulating at the right-hand end, and the last edge lands
exactly on the width.

## The table

A scrollable, sortable-width, striped, tappable table — and **it adds no drawing at all**. It is a
`Column` of `Row`s inside a `Scroll` under a header that does not scroll, and every one of those
already existed. If a table had needed a new `Canvas` operation it would have meant the surface was
wrong, rather than that tables are special.

```
table([col("#", true), flex_col("name"), col("status"), col("value", true)],
      rows, offset, 340, Some(i -> select(i)))
```

**What it adds is the one thing containers cannot do for themselves: columns that line up.** A `Row`
gives each child the width that child measured to, so two rows of the same shape produce two
different sets of column edges the moment one cell's text is longer. So the widths are decided once,
by the table, from the header and every cell, and handed down as fixed frames. Three kinds:
`col` fits its widest cell, `fixed_col` takes exactly what it is given, `flex_col` shares out what is
left over.

**Cells are strings, not views, and that is a deliberate limit.** A cell that could be any `&View`
would mean measuring a tree per cell to decide a column width, twice a frame, for every row including
the ones nobody can see. Strings go through the canvas's measurement cache, so a column's width costs
one shaping pass per distinct string for the life of the canvas.

That limit buys the thing culling could not: **a table builds only the rows that can be seen.**
Culling stops an invisible row being *painted*, but the row still has to exist to be culled — and a
table's body is built during paint, so 300 rows meant 12,605 boxes made and thrown away every frame.
Every row being the same height turns "which rows are visible" into arithmetic, and the rows above
and below become two framed spacers so the list keeps its full height for the scrollbar to be a
fraction of.

| | allocations a frame | frame |
|---|---:|---:|
| all rows built | 12,605 | 1.69 ms |
| only the window | **933** | **1.21 ms** |
| …at 3000 rows | **933** | **1.33 ms** |

### Controlling how it looks

A table has more surface than everything else here put together, so its appearance is a
**`TableStyle` block inside the `Theme`** rather than ten more fields on `Theme` — header ground and
ink, the ordinary row, the stripe, the hovered row, the rule, whether rows are striped, ruled or
highlighted, and the cell inset that decides the row height.

```
table(cols, rows, offset, 340)
    .restyle(t -> t with { table = t.table with { striped = false, lined = true } })
```

**Striping is the theme's, not the call's.** A flag on `table(...)` would be one table's appearance
decided at one call site, which is the thing a theme exists to prevent — and striping and rules are
alternatives rather than companions, since both say "this row ends here".

Until this block existed the header's text was `mix(ink, panel, 35)` computed inside `table.sysl` — a
colour a theme could not name and therefore could not change, which is exactly what a theme is for.

**Every row paints its own ground**, because `Canvas` has no alpha: a row that wanted to be "the
surface underneath" would have to know what that was. Naming it makes the stripe, the hover and the
ordinary row one piece of arithmetic rather than three special cases.

**The hovered row is a `Reactive`**, so it eases in — the same `Interaction` that drives a button
drives a table row, and nothing new was needed for it.

## Overlays — the one thing that does not compose downward

Everything else here composes downward: a view is given a rectangle and must not draw outside it, a
container clips its children, and culling skips what the clip cannot reach. That is exactly wrong for
a dropdown, which is anchored to something small and has to spill out over what comes after it.

**The answer is a second pass, not a second tree.** A view that wants to be above everything doesn't
paint itself — it hands the canvas a view and a rectangle, and the frame paints those after the tree.
By then every clip has been unwound, so an overlay is unclipped without asking; and because the hit
list is last-wins, it is on top for input without asking either. Neither needed a special case.

```
button("Options", () -> open.set(!open.read()))
    .popover(open, menu)              // anchored below the trigger, escapes any clip

body.modal(confirming, confirm_panel, Some(cancel))   // centred, everything under it untappable
```

Use **`render(tree, c, rect)`** rather than `measure` and `paint` by hand — an application that
painted the tree itself would silently never draw a dialog, which is the same class of failure as
forgetting to subscribe a signal, designed out the same way.

**An overlay blocks taps, hover, presses, drags and the wheel for everything under its rectangle or
its catcher, and an overlay with no catcher covers only its own rectangle.** The tree reads its input
before anything is raised, so blocking starts one frame after an overlay opens, ends on the frame a
popover, modal or menu closes, and a drag it opened over stays ended until the button is released.

`raise_above` is the only member on `Canvas` with **no default body**. Elsewhere the rule is that not
implementing something costs the feature and never the frame — a backend ignoring `visible` is merely
slower. A backend ignoring this would draw a frame with the dialog *missing*, which is a wrong
picture rather than a plainer one.

**What is missing, for a stated reason:** a modal has no dimmed backdrop. Dimming needs alpha and
`Canvas` has none — a solid rectangle would hide the interface rather than subdue it. What a modal
must do regardless is stop what's behind being clicked, and a full-size region that swallows taps
does that on its own.

## Menu bar

`menu_bar(menus, open)` — a row of titles, each opening a dropdown of actions. Which menu is open is
the application's, like which tab is chosen, so it survives a rebuild.

```
val open = signal(NO_MENU)

menu_bar([
    menu("File", [
        item("New", new_file, "Ctrl+N"),
        item("Save", save, "Ctrl+S", enabled = dirty.read()),
        separator(),
        item("Quit", quit)
    ]),
    menu("Edit", [item("Undo", undo, "Ctrl+Z")])
], open)
```

Clicking a title opens its menu and clicking it again closes it; while one is open, moving onto another
title switches to it. Choosing an enabled item closes the menu and runs the action. A disabled item is
dimmed and does nothing, leaving the menu open. A click outside or Escape closes it.

**A shortcut is only a label**: the keys are the application's. The dropdown is as wide as its widest
row and never narrower than its title, and slides left to stay inside the bar, which stands in for the
window because a canvas does not know its surface's size. Nothing keeps a tall menu inside the window's
height.

A snapshot reports each title as `menu.<title>` with role `menu`, and each row as
`menu.<title>.<label>` with role `menu_item`, marked `disabled` where it is. While a menu is open the bar
is raised above the catcher, so its titles stay clickable and are not reported as covered.

**Absent on purpose:** submenus, check marks, keyboard navigation of the bar, and native macOS menus.

## Context menu

`view.context_menu(at, items)` — the same rows as a dropdown, opened by a right-click on `view` at the
pointer. Where it is open is the application's: `at` is a `Signal[Option[(int, int)]]`, `None` while
closed, so the menu survives a rebuild and the application can open or close it itself.

```
val at = signal(None)

schematic.context_menu(at, [
    item("Probe here", probe),
    item("Delete", delete, "⌫", enabled = selected.read()),
    separator(),
    item("Rotate", rotate)
])
```

A right-click inside the view opens the menu there, or moves it there while it is open; a right-click
outside closes it, and so do choosing an enabled row, a left click anywhere else, and Escape. The menu
opens down and to the right of the point and flips to the other side where it would leave the view.
A snapshot reports its rows as `menu.context.<label>`, or `menu.<title>.<label>` given `title`.

**Underneath it is `Canvas.tapped_by(r, button)`**, `tapped` for any button: true for exactly the frame
a press of `Secondary` or `Middle` lands in `r`, transformed and not covered, with `tap_point_by(button)`
for where. `tapped(r)` is `tapped_by(r, Primary)`.

## Tabs

`tabs(labels, chosen, i -> panel(i))` — **and there is no `Tabs` view.** A tab bar is a `Row` of
`Reactive` headers, each a `Column` of a label over a restyled two-pixel `divider`, above a rule and
the chosen panel. All of that already existed; if tabs had needed a new `View` or a new `Canvas`
operation it would have meant something below was missing.

The panel is a **function of the index**, so only the chosen one is built — a list of views would
build every panel on every rebuild, including the ones nobody is looking at, to show one.

**Whether a header is chosen is captured at build time, not read while painting**, because the panel
below it is also built once. A header reading the signal live would move its indicator on the frame a
tab was tapped while the panel waited for the rebuild — one frame of the bar highlighting the wrong
thing.

## Docked tool windows

`dock(left, right, bottom)` is the arrangement — a centre with a tool window on each of three edges,
one shown per edge — and `docked(d, center, id -> view)` is its view. Tools are registered under a
stable id; the application's commands then `show`, `hide`, `toggle`, `move`, `cycle` (left, right,
bottom, round) and `maximize` / `restore` them by id.

```
val tools = dock(signal(260), signal(244), signal(192))

tools.register("project", DockEdge.Left, shown = true).unwrap()
tools.register("structure", DockEdge.Right).unwrap()

docked(tools, editor, id -> if id == "project" then tree else outline)
```

- **It is built from `split_row` and `split_column`**, so dragging a rule, the resize cursor, the
  double-click reset and the snapshot's `divider` entries are the splitter's. The application routes
  no pointer event by hand.
- **The sizes are the application's** `Signal[int]`s, shown no smaller than the minimums
  (`side_min`, `bottom_min`, and `center_width` × `center_height` for the centre). A window too small
  for an edge closes it without writing to its signal, so it comes back at its size.
- **Only the tools that can be seen are built**, and every change to the dock asks for a rebuild.
- **A maximize is transient**: showing a tool or hiding the maximized one ends it, and it is not
  part of the arrangement.
- **`d.arrangement()` is a typed `DockArrangement`** (sizes, and each tool's edge and whether it is
  shown); `to_text()` writes a versioned text (`dock 1`, a `sizes` line, a `tool` line each) and
  `DockArrangement.parse(text)` reads one back, refusing anything malformed with the line and what was
  wrong (`DockTextError`). `d.apply(a)` takes it on, passing over ids no longer registered.

## Code editor

`document(text)` is the text being edited — rows, a caret and selection, undo — and
`code_editor(doc, id, width, rows, highlighter, on_clipboard)` is its view: a line-number gutter, the
rows that fit, a scrollbar, and the keys and pointer of an editor.

```
val doc = document(source)
val editor = code_editor(doc, 7, rows = 30, on_clipboard = o -> o match
    Outcome.Copy(t) -> clipboard_set(t)
    Outcome.Cut(t) -> clipboard_set(t)
    Outcome.Paste -> doc.insert(clipboard_get())
    _ -> ())
```

(`clipboard_set`/`clipboard_get` stand for the application's own. Outside a key, `editor.paste(text)`
inserts and scrolls to the caret.)

- **A `Pos` is a row and a BYTE column**, always on a character boundary — the unit of sysl strings
  and of the text field, so a column slices `doc.line(row)` directly. A binding whose host counts
  characters converts at its edge. `display_column` and `column_for` convert to and from screen
  cells, a tab being four.
- **Line endings are kept**: a row never holds `\r` or `\n`, and `doc.text()` joins the rows with the
  ending of the text's first line break, so a CRLF file saves as CRLF.
- **Undo walks back 200 edits**; a run of typing is not merged, each edit is a step, and redo is lost
  on a new edit. `mark_saved()` records the save point, and `dirty()` is false again when undo or redo
  comes back to it.
- **The keys**: arrows (Alt or Ctrl for words, Shift to extend), Home/End, PageUp/PageDown by the rows
  shown, ⌘ with an arrow to a line's or the text's ends, Backspace/Delete (Alt or Ctrl for a word, ⌘ with
  Backspace for the line up to the caret), Tab as two spaces, Enter keeping the line's indentation, and
  the shortcut key with `A C X V Z` (Shift+Z redoes; off a Mac Ctrl+Y does too). The clipboard is the
  application's: `press` answers `Outcome.Copy`/`Cut`/`Paste` and `on_clipboard` is told.
- **The pointer**: a tap places the caret, a double takes the word and a triple the row, Shift extends, a
  drag selects by what the press took, the wheel scrolls.
  `reveal_line`, `select_range`, `scroll_by` and `find_next` drive it from a menu or a search box.
- **Highlighting is a `LineHighlighter`**: one row at a time from the state the row above left, the
  state an `int` the highlighter hands out (equal states, equal ints). It is incremental and lazy: an
  edit re-highlights its own rows, and the rows below only while the state leaving a row changes — so
  typing inside a line costs one row, and opening a block comment runs no further than the last row
  shown. This package ships `plain_highlighter()`, which colours nothing; a grammar lives elsewhere.
- **A `Span` is a colour and a style** (since 0.3.0): `Span(from, to, color)` is regular and
  `Span(from, to, color, font_style(bold = true))` is not, the style adding to the one the editor is
  drawn in. Every style of a monospaced family, and every one the canvas makes itself, stays on the
  grid. A bold face given with wider letters is measured: the run takes the room its letters take, and
  the caret, the selection and a click go by where they are.
- **The grid is the face's true advance** (since 0.3.0), which is seldom a whole number of points:
  Menlo's at 13 is 7.83. A column is placed at its number times that, so the caret, the selection and a
  click are on their letter at column 200 as at column 2, and no run is cut to its cells. Give the
  editor a monospaced face; in any other the letters drift from the caret. A character that comes from
  a fallback face, a Han one or an emoji, takes the room it has there, and what follows it on the row
  starts after it.

A view with a grid of its own has the same three members of `Canvas` to do it with, **all with default
bodies, so no backend has to implement them**: `text_advance(s)` is how far a run advances, unrounded,
where `text_size` answers whole points; `text_run(x, y, t)` draws from an `x` between two points, cut by
nothing but the clips in force; and `fill_between(x0, x1, y, h, color)` fills with each side on the
nearest device pixel. The defaults round to the nearest point.

## Spacing

```
text("title").pad(bottom = 12)
panel.pad(left = 8, right = 8)
text("hi").padded()                 // however much room the theme gives things
```

`padding(n)` insets every side; `pad(top =, right =, bottom =, left =)` insets the ones you name.
**Named arguments are what makes that readable**, which is why it's four defaulted parameters rather
than an `Insets` struct — `.pad(bottom = 12)` says what it does where `.inset(Insets(0, 0, 12, 0))`
makes a reader count commas. `padded()` takes its inset from the theme, the same argument as `panel`
against `background`.

**There is no `margin`, and there doesn't need to be one.** The difference between a padding and a
margin is only *which side of the background it falls on*, and the chain decides that:

```
text("hi").padding(8).background(red)    // padding — the ground covers the inset
text("hi").background(red).padding(8)    // margin  — the ground stops at the text
```

A second name for the same wrapper would be two ways to write one thing.

## Taking what is left: `.flex(n)`

```
column(spacing = 8):
    meter(cents, -50.0, 50.0, 300)
    scroll(detections, offset).flex()       // everything under the meter
    text("ok").background(green).flex(2)    // …or two shares of it, beside a one-share sibling
```

A `column` measures its children, adds up what they asked for, and hands **what is left over** to the
children that asked for a share of it — `n` shares each, in proportion. A `row` does the same on
width. `spacer()` is the same request from a view with nothing to draw, so a `Spacer` and a `.flex()`
view share alike.

- **The view is measured as it always is and then painted in the bigger rectangle**, and what it does
  with the room is its own affair, exactly as under `.frame()`: a `background` fills it, a `text` is
  drawn as in any taller rectangle, a `scroll` makes it the window.
- **Nothing spare, nothing extra.** When the inflexible children already fill the column, a flexible
  child gets its natural size and no more; the leftover never goes negative.
- **The last link in the chain**, as `.cell` is: in `text("a").flex().padding(4)` the column asks the
  padding, which has no opinion. Outside a `column` or a `row` it means nothing.
- **It nests in one pass**: a `.flex()` column inside a column gets its share, and hands its own
  leftover to its own flexible children.

**A `scroll` with no height** — `scroll(child, offset)` — is the one that fills. Under `.flex()` its
window is exactly its share. Anywhere else it is as tall as its content, up to the room it is offered,
so a short list leaves no hole under it. A flexible child is asked its size with nothing to grow into,
so a filling scroll above a footer leaves the footer its room, and two filling scrolls split the space
by weight. `scroll(child, offset, height)` keeps its height whatever the layout, as before.

## A view built from its room: `sized` (since 0.3.3)

```
sized((w, h) -> if w < 200 then icons() else row([icons(), names()])).flex()
```

**The body is called while the frame is painted**, with the width and the height layout gave it in points,
and what it answers is painted there. It takes all it is offered, so beside others it wants `.flex()` or a
`.frame(w, h)`; with no room it is not called at all.

**Its views are ordinary ones.** Nothing in the toolkit keeps a view between frames, so focus, Tab order,
taps, drags, scrolling, overlays and a snapshot work in it as they do outside. What that asks is what any
tree asks, and more often: the body runs every frame, so signals are made outside it and none is written in
it.

**In a `scroll` the height has no end, and in a popover neither side has.** There it is as large as what the
body answers: the body is called with a number near a million to be measured, then with the room that came
of it. A body that works its height out from `h` has no height there, so it goes by `w`. Use one such view in one place only: it
remembers how large it was there.

## Selecting text

**In a `selectable` run the toolkit selects and the application copies**; a field and an area do both
themselves. A run has no focus, so no key is its own. `sdl3` has `clipboard_text` / `set_clipboard_text`,
and a program binding ⌘C reads the selection signal and hands the substring over.

```
selectable(line, sel)                    // drag to select, highlight painted behind the run
selected_text(line, sel.read())          // what to put on the clipboard
```

Two `Canvas` members do the work, **both with default bodies so no backend implements them**:
`text_at(s, x)` gives the byte offset nearest a pixel and `text_x(s, at)` the reverse. The default
walks characters and measures prefixes — which is why an offset is **never inside a multi-byte
character**. A hit test that divided a width by a byte count would split an `é`; there's a test on
exactly that.

**The selection is stateless in the view.** A `Selectable` holds no anchor: both ends are recomputed
every frame from where the press *began* and where the pointer is now. The canvas already knew the
first, because capturing the pointer for the slider meant recording it — so there is no first frame
of a drag to notice and no half-set state to leave behind. `press_origin()` is what made that
possible.

## Typing into it

**A click carries a position and a key carries nothing**, which is the whole difference between the
pointer and the keyboard. A tap can be matched against the frame's hit regions after the fact; a key
has to be routed by something that outlived the previous frame, and that something is *focus*.

```
text_field(name, id = 1, hint = "your name")     // one line
text_area(notes, id = 2, width = 320, rows = 5)  // several, no wrapping
```

**Focus is an id the caller picks, not the rectangle everything else is keyed by.** A form that
scrolls while somebody is typing moves the field they are typing in, so geometry loses the focus at
exactly the moment it matters most. An id is what `tabs` and `radio` already ask for, and it is the
only name that survives a relayout — it must be unique in a window and never `NOBODY`.

**A press anywhere blurs and whatever the press was inside takes focus back while it paints.** That
is one line in each of two places rather than a rule anybody has to remember: no view knows that
another view was clicked, and a click on a button, on a list or on empty ground all put the keyboard
away by doing nothing at all.

**The press is remembered rather than observed, and a touch screen is what forced that.** Focus was
taken by a field noticing `pressed(r)` while it painted, which works with a mouse only because a
mouse press lasts several frames — a tap is a press and a release arriving *between* two frames, and
the paint in the middle sees nothing at all. So the down transition records where it landed and
`tapped(r)` reports it for exactly the frame that follows. On a phone that was the difference between
a field that could be typed into and one that could not, and no test in this package could have found
it: every one of them held the button down.

The work splits three ways, and only the last of the three is in `field.sysl`:

- **What a key does is a pure function.** `apply(text, sel, press, multiline)` is in `edit.sysl` and
  can neither draw nor measure nor ask the window anything. The hard half of a text field is not the
  caret bar, it is what backspace does to a selection dragged right-to-left across a multi-byte
  character — and a rule shaped like this is one a test can put a hundred cases through without a
  canvas, a font or a frame. Twenty of the package's tests are exactly that.
- **Who the keys belong to is the canvas's**, in `key.sysl`, beside `Hits` and `Grab` for their
  reason: there is one right answer to "who has the keyboard" and a second implementation of it is a
  second place for it to be subtly different. A few defaulted `Canvas` members reach it, so a backend
  with no keyboard draws a field as an ordinary run of text that cannot be typed into.
- **The text is the application's.** A `&Signal[string]`, like every other piece of state that
  outlives a rebuild.

**A key belongs to exactly one frame, and `render` is what ends it.** A frame loop polls its events
before it ticks its clock, so clearing the keys in `tick` throws away the keys of the frame about to
be painted; leaving it to the application means the one that forgets repeats every keystroke forever.
`render` is what every program already calls once a frame, so there is nothing to forget.

**A frame loop need not run when nothing changes.** After a frame, `due()` answers how many seconds from
then the picture will next change with nothing new having happened: `Some(0.0)` while an animation is on
its way, the time left before a tooltip appears, or `None` for a picture that stands. A loop that slept
says so in its next `tick(dt, rested)`, where `dt` is the frame's own step and `rested` the sleep: the sleep
counts for a tooltip's wait and moves no animation. `sysl-lang/syslui-sdl` is a loop that does this.

**A caret is a `Selection` whose ends are equal**, so there is one notion of position rather than
two: moving without shift collapses it, moving with shift leaves the anchor, and typing replaces
whatever lies between. That is also what lets the selection painting and `selected_text` be the same
code a `selectable` run uses.

**A field and an area are one view.** They differ in how many rows they measure to and in what four
keys mean — `Enter`, `Home`, `End` and the vertical arrows — and everything else is shared. **Both
scroll to keep the caret in view, and no further than that takes**, so the text stays still under a
pointer placing the caret in it. Nothing wraps: a long paragraph in an area is one line that scrolls
sideways, because wrapping means measuring candidate breaks over the whole run on every frame.

### What a field does with the pointer and the keys (since 0.3.0)

- **The pointer**: a press places the caret, a double takes the word and a triple the line, or all of a
  field; a drag goes on by what the press took, and a press with Shift extends.
- **The clipboard and undo**: the shortcut key with `A C X V Z`, Shift+Z to redo. Off a Mac Ctrl+Y,
  Ctrl+Insert, Shift+Insert and Shift+Delete too. A paste into a field of one line turns its line breaks
  into spaces. Typing is undone a word at a time, and 200 edits are kept.
- **Moving and deleting**: arrows, with Alt or Ctrl by words and with ⌘ to the ends of the line or the
  text; Backspace and Delete, with Alt or Ctrl a word; ⌘ with Backspace the line up to the caret. Up and
  Down in an area aim for where the caret was drawn, over lines too short for it.

**A field given the keyboard by the program has its text selected**, so that typing replaces it, which is
what `c.take_focus(id)` or a Tab of the application's own means everywhere. **Behaviour change:** the caret
used to be at the start and typing went in before the text. A program that wants it elsewhere says so after:
`c.take_focus(id)` and then `c.edit(Selection(n, n))`. An area has the caret it was left with, and so has a
press, which places it.

**What a word is** is one rule for a move, a delete and a double-click, in fields, areas and the code
editor: a Mac's own. Letters, digits and `_` together, with a full stop or an apostrophe between two letters
or two digits, and a comma between two digits: `foo.bar`, `don't` and `1,000` are each one, `foo-bar` is
two. A character is what a reader counts as one, so no arrow stops between a letter and its accent or inside
a joined emoji, and Backspace takes either whole. A move goes past whatever is between words, and a double-click on a mark takes the mark.

**The canvas keeps what a field remembers**, its scroll, its caret and its edits, by the field's id
(`writing.sysl`), so a field scrolled out of sight finds them again. The text is still the application's: a
signal written from outside is a text with nothing to undo, until it is again the one the edits led to.

**The caret follows a text the program sets** in a field that has the keyboard: one at the end is at the end
of the new text, one inside keeps its place or goes to the end of a text too short for it. All of the text
selected is all of the new one, and a selection of less is dropped. An area without the keyboard finds its
caret by the same rule when it is given it back. A program that wants the caret elsewhere sets the text and
says so before the next frame: `c.edit(Selection(n, n))`.

**A frame loop owes a field two things.** `c.board.share_clipboard(read, write)`, once, or what a field
copies stays in the window; and `c.draw_on(vg)` when a resized window has a new surface, rather than a new
canvas, which would lose the focus and the undo. `syslui-sdl` does both.

### Submit and cancel (since 0.1.16)

```
text_field(cell, id = 1, on_enter = () -> commit(), on_escape = () -> revert())
text_area(notes, id = 2, on_escape = () -> close())
```

**Enter calls `on_enter` and Escape `on_escape`, after the frame's typing has been written**, so a
handler reading the signal sees the digit typed in the same frame as the Enter. Neither key changes
the text and the field keeps the keyboard: staying focused after a submit, or putting the old text
back after a cancel, is the application's line to write. A handler that moves the keyboard to another
field does not hand it the frame's keys, so an Enter that goes on to an area is not a newline there. In an area Enter stays a newline, so it has
only `on_escape`. Both default to doing nothing, which is what the keys did before. A frame that was a
press in the field ignores its keys, Enter among them, as it always ignored the letters.

### Told of an edit

```
text_field(amount, id = 1, on_change = s -> amount.set(digits_of(s)))
text_area(notes, id = 2, on_change = s -> autosave(s))
```

**`on_change` is called with the new text after the user changed it**: typing, a paste, a cut, a delete, an
undo or a redo. It is never called for a text the program set, so a handler may write the signal, empty it
or take the field away. What it writes is what that frame draws, so a letter it refuses is never seen, and
the caret follows by the rule above for a text the program sets.

The keys of one frame are one change, told once with the text they led to, and before the frame's
`on_enter` or `on_escape`. Keys that leave the text as it was, a caret moved or a letter typed over itself,
are no change. A handler that moves the keyboard on, as from digit to digit of a code, does not hand the
next field the key that did it.

**Text composed with an input method is told when it is committed**, as one change however many characters
it is; what is still being composed is not in the text, and nothing is called for it.

### Buttons and the rest from the keyboard

**An `id` lets the keyboard reach a `button`, `button_with`, `checkbox`, `switch`, `radio` or `radio_group`**,
as it does a slider. Without one a control takes no keys and is drawn exactly as before. The ids are the
window's, shared with its fields, so each must be different.

```
text_field(name, id = 1)
checkbox(news, "Send me news", id = 2)
radio_group(["Monthly", "Yearly"], plan, id = 3)
button("Save", save, id = 4)
```

Space and Enter press the one that has the keyboard, once for each time the key goes down, and it looks
pressed while the key is held. A ring says which it is, in `t.ring()`, the theme's
primary as light as an outlined button's label: on the edge of a filled or a soft button and of a view given
`on_tap`, and just outside anything else. In a `radio_group`
the arrows choose, wrapping round, and the whole group is one place to the keyboard; a `radio` on its own
does not know its siblings, so each has its own `id` and the arrows do nothing. `on_change` is called for a
key as for a tap.

**`.on_tap(f, id)` does the same for any view**, such as a cell of a table or of a board:

```
spacer().background(if alive then lit else dim).frame(20, 20).on_tap(() -> flip(x, y), id = 1 + x + y * across)
```

Its ring is drawn inside its own rectangle, over what it shows, so cells that touch cover none of it and the
edge of the window cuts none of it off. A modifier written after `on_tap` draws over the ring, so a `border`
goes before it. To look pressed while a key is held, the view asks `i.pressed()` in a `reactive`, as for the
pointer. With no id it is reached by the pointer alone and is drawn as it always was.

**`.on_tap_at(f, id)` says where as well**: `f` is given `Some((x, y))`, where the press went down in points from
the view's own corner, whatever scrolls or scales it, or `None` from the keyboard, which presses no place.

**`c.focus_next()` and `c.focus_previous()` move the keyboard** through the views with an id, in the order
the last frame drew them: fields, editors and sliders too, wrapping round, passing over a disabled button,
and scrolling the new one into sight. **Tab does nothing by itself**, because an editor types it and a
terminal sends it, so a program that wants it says so, from a view at the root of its window:

```
paint(&self, c: *Canvas, r: Rect)
    var tabbed = false

    for p in c.keys()
        if p.key == Key.Tab
            tabbed = true
            if p.shift then c.focus_previous() else c.focus_next()

    if tabbed then c.keys_spent()

    self.child.paint(c, r)
```

`keys_spent` keeps the Tab from the view it moved to, where a code editor would type it.

- **A list draws only what shows**, so when the next view may be one it has scrolled away the move is made
  at the start of the next `render`, which asks the whole tree first. `c.focus()` answers the old one until
  then, and `due()` asks for that frame.
- **A dialog keeps the keyboard inside it**: what the pointer cannot reach under an overlay is passed over,
  and a button left focused under one is not pressed. Closing it gives the keyboard back to nobody in
  particular; `c.take_focus(id)` is the program's to call.
- **A click on a control with an id gives it the keyboard.** Every press already takes it from whoever had
  it, so the choice is between the control and nobody, and nobody would send the next Tab back to the top of
  the window. A control with no id leaves nobody with it, as it always has.
- **A focused view that goes leaves its place behind**, and the next move goes to its neighbour. Of two views
  given one id only the first is pressed.
- **A key is for whoever had the keyboard when the frame began**, so an Enter that submits a field and moves
  on to a button does not press the button.

**What a frame loop owes**: `c.key_up(k)` when a key comes up, Space being `Key.Typed(" ")`. It is how a
repeat is told from a second press and when the pressed look ends. In a loop that never says it, every
repeat of a held key is a press and the look lasts one frame.

### The keys and the four modifiers (since 0.1.16)

`Key` has `Insert`, `PageUp`, `PageDown` and `F(n)` for the function row beside the editing keys; a
field does nothing with any of them. **`Press` carries `shift`, `ctrl`, `alt` and `cmd`**, each the key
it names — `cmd` is Command on a Mac and the Windows key elsewhere, as in `Modifiers` — so ⌘→, ⌥→ and
⌃→ are three different presses. `press(Key.Right, shift = true, cmd = true)` builds one.

Two properties answer what a platform *means* by them:

- **`p.by_word`** is ctrl or alt — a word motion on every platform at once, because a Mac moves by
  word with ⌥ and everything else with Ctrl. The editor asks this, so its arrows are what they were.
- **`p.command`** is ⌘ on a Mac and Ctrl elsewhere, decided by the build target: the key an
  application's shortcuts should ask for, so `⌘C`/`Ctrl+C` is one line. `Modifiers` has it too.

**Behaviour change:** until 0.1.16 the SDL driver folded Alt into `ctrl` and dropped Command. A
program that read `p.ctrl` to mean "by word" should read `p.by_word`; one that meant a shortcut should
read `p.command`. A `Press(k, shift, ctrl)` written out positionally needs the two new fields, or
`press(k, shift = …, ctrl = …)`.

### Chords, Meta and the window's focus (since 0.2.12)

**`Key.Typed` is text and chords both**: a person writing `c` and one pressing Ctrl+C each arrive as
`Typed("c")`, told apart by the modifiers. **`p.is_text`** is true of the first alone, so a view that
inserts text asks it and leaves every chord it does not know:

```
for p in c.keys()
    p.key match
        Key.Typed(t) -> if p.is_text then insert(t) else chord(p)
        _ -> named(p)
```

**Behaviour change:** a text field, an area and `apply` used to insert the letter of any chord that
reached them, a `c` for a Ctrl+C no `on_event` had taken; now a chord is a shortcut of the field's or
leaves the text as it was. The code editor did that for its shortcut key and does it now for all three
modifiers.

**On a Mac a field, an area and the code editor answer the system's own Ctrl keys** (since 0.3.0): A and E to the
line's ends, F B N P for the arrows (Shift extends), D and H to delete forward and back, K to kill to
the line's end and, there, the line break, Y to yank it back, T to transpose. Kills in a row are one
piece of text, and the window holds one, `c.killed()`, so a line killed in a field is yanked into an
editor. The clipboard is not touched. They are read where a key becomes an edit, so a view with its own
use for Ctrl, a terminal, has the chord as it was pressed, and so has an application's `on_event`.
Elsewhere Ctrl is the shortcut key and none of them is read.

**Behaviour change:** on a Mac `editor.press` answers `Handled` for those letters where it answered
`Ignored`, and `apply` edits by them.

Two `Canvas` members are for a view that is typed at but is not a text field, a terminal first:

- **`c.meta_keys(id)`** asks that Alt, Option on a Mac, be a Meta key while the view `id` has the
  keyboard: Alt+b arrives as `Typed("b")` with `alt` set and composes nothing. It is asked each frame
  the view paints focused and ends when it stops asking, so it can follow a setting; without it Option
  composes accents, as every field needs.
- **`c.window_focused()`** is whether the window itself has the keyboard. It moves separately from
  `focus`, which is kept while the person is in another program, so a hollow cursor is
  `!(c.window_focused() && c.focus() == id)`. A view that must act on the change remembers what it saw
  last frame.

**What a frame loop owes them**: `board.active` set before each frame, and Alt chords delivered while
`board.metas()` is true. Both have defaults, so a canvas written before them compiles unchanged, as a
window that always has the keyboard and never makes a Meta key.

## Pictures

```
val logo = load_image("logo.png").unwrap()       // PNG, JPEG, BMP, TGA, GIF, PSD, HDR, PIC, PNM
val face = image_from_data(bytes).unwrap()       // or from memory, which is what a phone has

image(logo)                                      // at its own size
image_sized(face, 64, 64, Fit.Cover, 32)         // cropped square, rounded to a circle
```

**A picture is the fourth thing a `Canvas` can draw, and the only exception to the rule that keeps
that surface small** — everything else is a filled rectangle, a glyph run or a clip, because the
toolkit has to run where there is no rasterizer. Putting a block of pixels down is the other thing
every backend can already do, a plain SDL3 one included; what is still refused is a *shape* a backend
would have to trace.

**Three fits, because there are three answers**: `Stretch` changes the shape, `Contain` keeps it and
leaves a gap, `Cover` keeps it and crops. The two that keep it differ by a single comparison, which
is why both directions of it have a test. Only `Cover` clips, because it is the only one that puts
pixels outside the rectangle it was given.

**The pixels are a `plutovg.Surface`, which is a container rather than a backend** — a width, a
height, a stride and premultiplied ARGB32 — and decoding is plutovg's too, since stb_image is
vendored inside it. So an image costs nothing linked that the package did not already carry, and a
backend that is not plutovg reads the bytes and uploads them, exactly as `st7796` does with a band.

**Corners are a parameter and not a feature**: a texture is cut to the shape it fills, so a rounded
picture is a rounded rectangle path. The radius is divided by the scale before it is asked for, or a
picture squeezed into a rectangle of another shape would come out with elliptical corners.

### Pixels a program made itself, shown one to one (since 0.3.3)

```
val page = image_from_argb32(bytes, width, height, stride).unwrap()   // premultiplied ARGB32, copied
page.replace_argb32(bytes, stride)                                    // the same size again, in place

val room: &Signal[Size] = signal(Size(0, 0))
val (x, y) = native_offset(page, room.read(), left.read(), top.read())

native_image(page, x, y, Some(room)).flex()                           // one image pixel, one device pixel
```

**`image_from_argb32` copies the pixels once**, so the caller's bytes are free as soon as it returns. The
layout is Cairo's `CAIRO_FORMAT_ARGB32` — a 32-bit number a pixel with alpha at the top, which in memory
on a little-endian machine is blue, green, red, alpha — so an image surface's data, width, height and
stride go in as they are, after `cairo_surface_flush`. Padding after a row is skipped. It answers `None`
for a size that is not positive or is over 32767, a stride shorter than a row, too few bytes, or two
gigabytes of pixels. `replace_argb32` answers `false` for the same reasons and then changes nothing; it
asks for no frame, so call `invalidate()` after it when none is due.

**`native_image` is never scaled and never blended.** It lies on whole device pixels wherever layout puts
it and at any density, and so does the edge it is cut at. Its natural size is its pixel count over
`Canvas.pixel_scale()`, and offered less it takes less, showing that much. `x` and `y` are the image pixel
at the top left of the room, **in device pixels**, and are taken as given: a negative one leaves a gap
before the image, one too far along a gap after it, and one beyond it shows nothing. `native_offset` keeps
them in range, and `room` tells it how many device pixels there are; it is written when the view is
painted, so give each view one of its own.

**Inside a `scroll` the window is cut by the scroll's own clip**, which is in points: at a density of one
and a half its edge may fall halfway across a pixel, as it does for everything else in the list. To move a
page by device pixels, give it the room and change `y` instead.

## Drawings: charts and figures

`drawing(paths, width, height)` is a view to draw lines and shapes on. The paths are the ones `icon`
takes, built with `path()`, and their coordinates are in a box `width` by `height` with y growing
downward. A line chart with two axes:

```
chart(days: []const string, sales: []const real, most: real) -> &View
    val left = 40.0
    val right = 310.0
    val top = 10.0
    val bottom = 160.0
    var axes = path()
    var grid = path()
    var line = path()
    var notes: Buf[Note] = buf()

    axes.move_to(left, top)
    axes.line_to(left, bottom)
    axes.line_to(right, bottom)
    axes.stroke(1.0)
    grid.stroke(0.25)
    line.stroke(2.0, .Tone(.Accent))

    for i in 0..<5
        val y = bottom - (bottom - top) * real(i) / 4.0

        if i > 0
            grid.move_to(left, y)
            grid.line_to(right, y)

        notes.push(note(s"${int(most * real(i) / 4.0)}", left - 6, y, .Trailing, .Centre))

    for i in 0..<sales.len
        val x = left + (right - left) * (real(i) + 0.5) / real(sales.len)
        val y = bottom - (bottom - top) * sales[i] / most

        if i == 0 then line.move_to(x, y) else line.line_to(x, y)

        notes.push(note(days[i], x, bottom + 4, .Centre, .Leading))

    drawing([grid, axes, line], 320, 180, fill_width = true, notes = notes.view(), label = "Sales")
end chart
```

**A unit is a point, unless told otherwise.** `scale` is how many points one unit takes, so a figure
on a 640 by 480 grid is shown at half its size with `scale = 0.5`. With `fill_width = true` the drawing
is as wide as the room it is given and as tall as keeps the box's proportions, and `scale` is not
used; given a rectangle too short for that, it is smaller, whole and centred. Both axes always have
one scale, so a circle stays round.

**A `note` is text held at a point of the box.** `across` and `down` say which part of the text is on
the point: a label under a tick is `.Centre, .Leading`, one left of a tick is `.Trailing, .Centre`.
Notes are drawn over the paths. They are part of the drawing because a filling one knows where a tick
is only while it is painted, so nothing beside it could put the label there.

**Strokes and text keep their size when the box is scaled**: a chart in a wider window has more room
rather than thicker lines. `.font_size` and `.foreground` on the drawing reach its notes, and paths
and notes in `Paint.Ink`, the default, take the colour of the text around them.

**Everything is cut at the edge of the box**, a line along the very edge losing its outer half, so
leave a margin around what must be whole. A snapshot reports a `drawing` with its label, and each
note inside it as text.

## Culling

A container asks `c.visible(child_rect)` before it paints a child and skips it if the answer is no.
The measure still happens — a column needs each child's height to place the one after it — and the
drawing, which is nearly all of the cost, does not.

This is what makes a long list affordable: a scrolling list of three hundred rows shows about ten,
and the other two hundred and ninety used to be painted, clipped away by the backend, and thrown
out after all the work of producing them. That was 2.8 ms a frame at 900×660, seventeen per cent of
a 60 Hz budget, spent entirely on discarded pixels.

**A culled child registers no hit region either**, which is a correctness claim rather than a
performance one: a row scrolled out of sight must not answer a click where it would have been.

`visible` defaults to `true`, so a backend that tracks no clip is correct and merely slower — the
right way round, since a backend that answered `false` by mistake would draw nothing at all.

## Animation

`Interaction` carries two `real`s rather than two flags, so a style is told how far *in* a hover is
and the arithmetic that picked a colour picks every colour on the way to it. Animation therefore
costs a style nothing and is not something it opts into.

The phase itself lives on the **canvas**, keyed by the rectangle — the same trick the hit list plays,
and it works for the same reason. `phases.sysl` is the store: a linear step toward a target at a rate
per second, interruptible by construction, sweeping whatever nothing asked about during a frame.

Linear rather than eased is a decision rather than a shortcut. An ease-in-out is a curve over a
*duration*, and a phase interrupted half way — which is exactly what a pointer crossing a button
twice produces — has no such duration any more. Moving at a rate is interruptible: wherever the value
has got to is a legitimate place to head back from.

**What it costs:** a view that *moves* loses its phase, because its key changed. For a button in a
static chrome that is never; for a row in a list being scrolled it is every frame, so a hover effect
on a scrolling row snaps rather than eases. That is the honest boundary of keying by geometry, and
the fix — were it ever worth one — is an identity the application supplies, which is the retained
element card `0168` spent its length refusing.

A backend with no clock answers the target outright, so a tree drawn through one is drawn settled.
That is what makes animation something a backend opts into rather than something every backend owes.

## Scrolling: the bar, a finger, and the wheel

A `scroll` moves three ways, and all three write the one `&Signal[int]` the application passed in:

- **Its bar**, dragged by the thumb, which is grabbed by its middle and follows the pointer anywhere.
- **A finger dragged anywhere in the window.** A press becomes a scroll once it has travelled more
  than **eight points** down from where it landed, and from then on the content follows the pointer
  by exactly its travel, slop included, stopping at both ends. **Under the slop it is still a tap**,
  so a finger that wobbled on a button presses it.
- **The wheel and a trackpad**, over the window. A glide made of fractions of a point adds up rather
  than rounding away.

**Who wins is decided by asking order.** A list asks after painting its content and its bar, so a
control that claimed the pointer when the press landed — a slider, a text field, a selectable run, the
bar's thumb — keeps it however far the finger travels, and a list inside a list asks before the one
around it and takes both the drag and the wheel. The cost is one frame: the content lands under the
finger on the frame after it moved. A list whose content fits takes neither, so both reach a list
around it. The list scrolls vertically only, so a sideways drag never starts one and is left for
whatever inside wants it.

**`.on_wheel(f)` hears the wheel over any view**, after whatever is inside it: `f(dx, dy)` answers `true` for a turn
it used and `false` to leave it to what is around. A list inside leaves a turn only when it is at its end
already, and the glide that brought it there does not count, however long it goes on: the wheel must have
rested 0.3 seconds. The wheel says how far it turned and not whether a finger is still down, so a pause is all
there is to tell a new flick by. With `once = true`, a turn `f` used is the last anything hears until such a
rest, so that one flick turns one page:

```
scroll(page, offset).on_wheel((dx, dy) -> dy != 0 && turn_page(if dy < 0 then 1 else -1), once = true)
```

**A tap now lands at the release, not at the press**, because only then is it known that the press
was not the start of a drag — a finger scrolling a list of buttons must not press the one it happened
to land on. And a press that wanders off what it went down on and lets go elsewhere taps nothing.

Two members on `Canvas` carry it, both with defaults so every other backend still compiles:

```
drag(*self, r: Rect, slot: int, slop_x: int, slop_y: int) -> (int, int) = (0, 0)
wheel(*self, r: Rect) -> (int, int) = (0, 0)
```

`drag` claims the pointer for `r` once the press has passed the slop and nothing else holds it, and
answers how far the pointer has moved since `r` last asked. `wheel` answers the whole points the wheel
turned while the pointer was over `r` **and takes them**, which is how the innermost list is the only
one to move. Both answer in the same sense — positive `y` moves the content down — so a view reads a
finger and a wheel alike. A backend without them has lists that scroll only by their bar.

**What a frame loop owes**: `release(x, y)` for a button coming up, in place of `point(x, y, false)`
and of calling the hit list itself; `spin(dx, dy)` for each wheel event, in points and in that sense,
with the platform's natural-scrolling setting already applied, before the frame's `tick`, whose `rested` is
what a pause of the wheel is measured by; and `render`, which forgets a turn nobody was under the pointer to
take. The recorder has the same two, which is how the tests drive it.

**There is no fling.** A finger lifted mid-drag stops the content where it is; momentum would need a
velocity remembered per list between frames, and the canvas has nowhere keyed to keep one yet.

## Which button, and the modifiers

A control hears only the primary button: `pressed`, `grab`, `drag` and a tap are all its, so a
right-click on a button does nothing and a right-drag across a list does not scroll it. A view that
wants more asks by name, which is what a 3D viewport does to orbit on one button and pan on another:

```
held(*self, b: PointerButton) -> bool = false
modifiers(*self) -> Modifiers = no_modifiers()
grab_by(*self, r: Rect, slot: int, b: PointerButton) -> bool
drag_by(*self, r: Rect, slot: int, b: PointerButton, slop_x: int, slop_y: int) -> (int, int)
press_origin_by(*self, b: PointerButton) -> (int, int)
```

`PointerButton` is `Primary`, `Secondary` or `Middle`; `Modifiers` is `shift`, `ctrl`, `alt` and `cmd`.
All five have defaults, so a backend that implements none of them still compiles and reports nothing
held.

```
paint(&self, c: *Canvas, r: Rect)
    val (ox, oy) = c.drag_by(r, 0, PointerButton.Primary, 0, 0)
    val (px, py) = c.drag_by(r, 0, PointerButton.Middle, 0, 0)

    if c.modifiers().shift then pan(ox, oy) else orbit(ox, oy)
    pan(px, py)
```

- **Each button is a drag of its own**, with its own origin and its own claim, so two can be held at
  once and letting go of one leaves the other where it was.
- **A drag keeps going outside `r`.** `grab_by` and `drag_by` key on where the press began, exactly as
  `grab` and `drag` do, until that button comes up; `pointer()` may by then be anywhere.
- **`modifiers` is live**, not what was held at the press: a key changing mid-drag shows at once.
- **A wheel has no kind.** `wheel` serves a mouse and a trackpad alike, since SDL does not say which.

**What a frame loop owes** (`Pointing`, implemented by `PlutoCanvas` and the recorder): `press(x, y, b)`
and `let_go(x, y, b)` for a button, where `Primary` means `point(x, y, true)` and `release(x, y)`; and
`chord.keys`, set each frame. The recorder takes the same calls, which is how the tests drive it.

### A double-click (since 0.1.16)

```
if c.tapped(r)
    select(cell)
    if c.tap_count() == 2 then edit(cell)
```

**`tap_count()` is which press of a run the tap was** — 1, 2 for a double, 3 for a triple — on the
frame `tapped` reports it, and 0 on a frame no press came before. A double is a single first, so the
first press of the pair has already been heard as a 1. **The platform counts**, since how close in
time and place two presses must be is the person's setting: a frame loop calls `counted(n)` after
`press` (SDL's `clicks`, which it also synthesises for a finger), and a press nobody counted is a
single. A count below one, or one with no primary press in its frame, is ignored.

### The pointer's shape (since 0.1.16)

```
c.cursor(border, Cursor.EwResize)
```

**A view asks for a shape over a rectangle while it paints, and the last request holding the pointer
wins** — paint order, as for a tap. A request outside the clip, or under an overlay raised above the
layer being painted, is not heard; wherever nothing asked the pointer is `Arrow`, so a view that stops
asking gives the arrow back on its next frame. `Cursor` is `Arrow`, `Text`, `Pointer`, `EwResize`,
`NsResize`, `Move`, `Crosshair`, `NotAllowed` and `Wait`. The frame loop reads `shape()` from the canvas
after `render`, which settles each frame's answer; a drag that should keep its shape once the pointer
leaves its handle asks over the rectangle it drags across.

## Named controls, and a snapshot of what is on screen

A window system knows coordinates; only the tree knows that the thing at those coordinates is the
palette's Box button. So a test or an agent can ask for what is on screen and say what to click by
name:

```
val tree = column([
    button("Box", add_box).named("palette.box"),
    checkbox(grid, "Grid"),
    scroll(rows, offset, 80)
])

render(tree, c, window)

val on_screen = snapshot(tree, c, window)
print(on_screen.dump())

val (x, y) = on_screen.click_point("palette.box")?
```

```
@1 button "Box" name=palette.box [0,0 400x32]
@2 checkbox "Grid" [0,32 400x18] checked
@3 scroll [0,50 400x80] value="40"
  @4 button "row1" [0,42 400x32] shown [0,50 400x24]
  @5 button "row2" [0,74 400x32]
  @6 button "row3" [0,106 400x32] shown [0,106 400x24]
```

Each line is a reference, a role, its label, its name, its rectangle in points, the part that shows if
that is less, its value, and its state: `checked`, `selected`, `focused`, `covered`, and a slider's or
meter's `range=lo..hi`. Children are indented under what contains them, and overlays follow the tree in
the order they stack. The same tree in the same state gives the same text, byte for byte.

- **Every standard control is there without a name**, by role and label: `button`, `tappable`, `switch`,
  `checkbox`, `radio`, `slider`, `progress`, `meter`, `textfield`, `textarea`, `selectable` (whose value is
  what is selected), `tab`, `menu`, `menu_item`, `table`, `row`, `scroll`, `image`, `text`, `overlay`. A name around one control lands on that control, a name around
  several is a `group`, and a name on a view with no role is a `view`.
- **What cannot be seen is absent**: scrolled out, clipped away or off the window. A tappable that draws
  nothing, such as what catches a click outside a menu, is not an entry either, but what it blocks is
  marked `covered`.
- **`find(key)` and `click_point(key)` take a name or a reference.** A reference such as `@3` holds for
  that snapshot only; a name holds across rebuilds. The point is the centre of the visible part, and a
  click there reaches that control through the ordinary hit list. A lookup answers an error with a
  `kind` and a `message`: `Unknown`; `Duplicate`, naming both controls, since guessing would click the
  wrong one; or `Covered`, when something raised above would take the click.
- **`.named` changes no pixel**, moves nothing, and forwards `weight` and `place`, so `.flex().named("x")`
  still flexes.

**A snapshot is a second paint pass through a canvas that draws nothing**, because paint is the only walk
that knows where anything landed. That pass acts on nothing: it sees no key, no tap and no press, so a
slider does not move and a field does not type. Take it right after `render`.

**It costs a normal frame no allocation.** A control asks `c.survey()`, which answers `None` from the
trait's own body, and everything else is behind that answer. Measured against the previous release with
a counting `malloc` interposer over a tree of every kind of control: 218 allocations a frame on both,
exactly equal over 1,000 and 2,000 frames. Over 300,000 frames the time stayed within run-to-run noise
(1.23 to 1.26 s against 1.25 to 1.33 s). A backend owes nothing for any of this.

The one control that can be disabled is a menu item (`item(..., enabled = false)`), and its entry says
`disabled`.

### The same snapshot as JSON, for a remote controller

A program driven from outside, over HTTP or anything else, hands the controller `to_json()`: one pure
function, no sockets. Carrying it is the backend's business (`syslui-sdl`'s), not this package's.

```
val on_screen = snapshot(tree, c, window)
reply(on_screen.to_json())

val (x, y) = on_screen.click_point(asked_for)?
```

```
{"window":[0,0,400,800],"entries":[
{"ref":"back","id":1,"role":"button","label":"back","name":"back","value":"","rect":[0,0,400,800],"shown":[0,0,400,800],"click":null,"parent":null,"depth":0,"enabled":true,"focused":false,"covered":true,"marks":["covered"],"range":null},
{"ref":"@2","id":2,"role":"overlay","label":"","name":"","value":"","rect":[184,384,32,32],"shown":[184,384,32,32],"click":[200,400],"parent":null,"depth":0,"enabled":true,"focused":false,"covered":false,"marks":[],"range":null},
{"ref":"ok","id":3,"role":"button","label":"ok","name":"ok","value":"","rect":[184,384,32,32],"shown":[184,384,32,32],"click":[200,400],"parent":2,"depth":1,"enabled":true,"focused":false,"covered":false,"marks":[],"range":null}
]}
```

That is a modal over a button. Every entry has the same members in the same order, one entry to a line:

- **`ref` is what `find` and `click_point` take back**: the entry's name where no other entry has that
  name, otherwise its reference `@id`. Use `.named` for anything a controller must find again after
  the tree changes shape.
- **`rect` and `shown` are `[x, y, w, h]` in the window's points**, the same coordinates the backend
  delivers a press in; `window` is the rectangle the tree was painted into.
- **`click` is the point `click_point(ref)` answers**, the centre of what shows, or `null` when something
  raised above it would take the press. `covered` says the same thing, so what a modal or an open
  menu hides is the list of entries with `"covered":true`; the overlay and what it holds follow the tree.
- **`parent` is the enclosing entry's `id`** (or `null`), with `depth` beside it.
- **`enabled`, `focused` and `covered` are on every entry; `marks` holds every state word** (`checked`,
  `selected`, `focused`, `disabled`, `covered`); `range` is a slider's or meter's `"lo..hi"`, else `null`.
- **Strings are escaped as JSON requires**: a quote, a backslash and every control character (`\n`, `\t`,
  `\u0001` and so on); other characters pass through as UTF-8. The text is byte-for-byte the same for
  the same tree in the same state.

## The backend

`PlutoCanvas` draws a frame into a **PlutoVG** surface, and PlutoVG is here because of corners: SDL3
has no shape or path API at all, the triangle fan that would draw a rounded rectangle is not
antialiased, and a rounded *border* is an annulus, which is not convex and cannot be drawn that way
regardless. PlutoVG vendors FreeType's `ftgrays` rasterizer, carries its own C99, and needs nothing
installed — which is why the same backend serves a desktop and a phone, where cairo does not.

**It draws; it does not present.** What comes out is a surface of premultiplied ARGB32 pixels, and
getting those onto a screen is the application's: a streaming texture on the desktop and the same on
Android, since SDL3 is the presenter on both. That split is what keeps one backend serving two
platforms, and it is why this package asks for no window system of its own.

**A glyph is rasterized once and painted from then on.** PlutoVG fills a run as one path, which costs
the square of the run's length, so the canvas keeps how much of each pixel each glyph covers — by
face, size, style, scale and position within the pixel, to a 1024th — and paints a run from those
with PlutoVG's own blending. Up to 16 MB is kept, the sizes longest unused going first. PlutoVG still
draws what cannot be kept exactly: glyphs over about 190 pixels, a canvas that is turned, one whose
owner gave it a clip, an opacity or an operator of its own, and a run cut through part of a pixel.
Colour emoji are PlutoVG's too.

`bench/` times it with no window: a terminal's screen, an editor and a page of labels.

```
cd bench
sysl build . -O2 --lib ..
/usr/bin/time -l ./bench terminal 100 2 /System/Library/Fonts/Menlo.ttc
```

The arithmetic that can be *wrong* — the half-width inset a centred stroke needs to land inside the
rectangle layout settled on, the smaller radius that inset corner takes, the channel conversion, and
a line height read from a `descent` whose sign is a matter of convention — is lifted out of the
delegation and tested as ordinary functions, so none of it needs a font to be checked.

## Nothing in it is computed module storage, and that is a portability constraint

A program built by `sysl build-c` — every Android app, every Pico program, anything whose link
belongs to CMake or Gradle — has **no sysl `main`**, so nothing runs module initializers. Reaching
computed module storage from an `@export`ed function is refused for exactly that reason:

```
'sdl_main' is exported and reaches 'sh.sysl.ui.clock', which is module storage an initializer fills
before the program's own statements run.
```

The write counter was a boxed `&Epoch` with a `bump` method until an Android build said so; it is a
bare `var int` now, which is laid straight into the object file. **The package's own tests cannot
catch a regression here** — `sysl test` links a sysl program and runs the initializers — so what
catches it is a `sysl build-c` of something that uses the toolkit, which is what
`sysl-lang/syslui-android` is.

## Layout

- `sh/sysl/ui/view.sysl` — the `View` trait, the leaves, and the modifiers
- `sh/sysl/ui/theme.sysl` — `Theme`, `Role`, `Variant`, and the `Themed`/`Panel` views
- `sh/sysl/ui/style.sysl` — `Interaction`, `Reactive`, and `button`'s four variants built on them
- `sh/sysl/ui/widgets.sysl` — `switch`, `checkbox`, `radio`, `slider`, `progress`, `meter` and `divider`
- `sh/sysl/ui/color.sysl` — `mix`, `lighten` and `darken`
- `sh/sysl/ui/phases.sysl` — where an animation lives, in a framework with nowhere to put it
- `sh/sysl/ui/signal.sysl` — `Signal[T]` and its weak dependent list
- `sh/sysl/ui/layout.sysl` — `Column` and `Row`, and the leftover a `Spacer` takes
- `sh/sysl/ui/grid.sysl` — positioning by fractions of the width
- `sh/sysl/ui/table.sysl` — a scrollable table, built entirely out of the files above it
- `sh/sysl/ui/sized.sysl` — a view built while it is painted, from the room it is given
- `sh/sysl/ui/tabs.sysl` — a tab bar, built entirely out of the files above it
- `sh/sysl/ui/overlay.sysl` — `render`, popovers and modals: the second paint pass
- `sh/sysl/ui/menu.sysl` — a menu bar and its dropdowns, built on the second paint pass
- `sh/sysl/ui/atom.sysl` — application state a module declares, and values derived from it
- `sh/sysl/ui/select.sysl` — selecting a run of text with the pointer
- `sh/sysl/ui/image.sysl` — `Image`, the three fits, an image shown one to one, and the one drawing operation that is not a rectangle
- `sh/sysl/ui/icon.sysl` — `path()`, how it is painted, and `icon`, one glyph made of them
- `sh/sysl/ui/drawing.sysl` — `drawing` and `note`: paths and text in a box of any shape
- `sh/sysl/ui/key.sysl` — `Key`, `Press`, and the focus the canvas keeps
- `sh/sysl/ui/stops.sysl` — where the focus can go next, and the keys that press a control
- `sh/sysl/ui/edit.sysl` — what a key does to a string and a caret, as a pure function
- `sh/sysl/ui/writing.sysl` — what a field remembers between frames: its scroll, its caret, its undo
- `sh/sysl/ui/field.sysl` — `text_field` and `text_area`: the geometry left over
- `sh/sysl/ui/scroll.sysl` — where long-lived state lives, and the scrollbar
- `sh/sysl/ui/canvas.sysl` — the `Canvas` trait a frame is drawn through and measured against; a
  recorder that draws nothing and remembers everything, so the tree can be asserted with no window;
  and `Blind`, the smallest thing that satisfies the trait, which is there to say what a backend
  actually has to write
- `sh/sysl/ui/pluto.sysl` — the real backend: a frame drawn into a PlutoVG surface
- `sh/sysl/ui/input.sysl` — where a tap goes: the regions the paint pass collected
- `sh/sysl/ui/clips.sysl` — the clip stack both backends cull against, in view coordinates
- `sh/sysl/ui/tests.sysl` — the findings, kept as tests rather than as prose

### Native-pixel images

`Canvas.draw_native_image(x, y, image)` renders each source pixel as one device
pixel, including on high-density displays. The anchor follows the current canvas
transform and snaps to an integer device pixel; the bitmap stays upright and
unscaled, with existing clipping preserved. `Canvas.pixel_scale()` reports device
pixels per horizontal layout unit so a view can reserve the appropriate space.
This is useful for emulators and raster inspection; ordinary `draw_image` keeps
its existing layout-scaled behavior. `Canvas.draw_native_part(rect, x, y, image)`
draws the part of an image that begins at its pixel `(x, y)`, cut to `rect` at whole
device pixels, and `Canvas.native_size(rect)` is how many of its pixels fit there;
`native_image` is the view of the two.
