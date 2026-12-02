# Scenario: a new width keeps your place

**The claim.** The words under the reading line stay under it when the reader
gets wider or narrower. A phone turns, a window is resized, an embedded reader
is expanded: the text reflows to the new measure, and the reader is still
looking at the paragraph they were reading. A width change is not reading. It
never saves a position, and it never moves one the reader saved.

This is the surface proof for the reading line in [`../reader.md`](../reader.md)
under a new width, and the reflow rule in [`../presentation.md`](../presentation.md),
whose body type is a different size on either side of 640 px. It reuses the
landing of [`open-at-a-quote.md`](open-at-a-quote.md) and the resume of
[`open-and-read.md`](open-and-read.md) unchanged. Read [`README.md`](README.md)
in this directory first.

**Required starting state:** web-green, native-red. The web reader shipped this
in TAL-610, after an embedded reader that was expanded in ChatGPT landed a
chapter away from the passage it had opened. No native adapter can change its
width yet.

## Setup

- One device, signed out, with no reading position for the fixture book.
- A prose book with a passage **P** many screens into it, which a passage link
  can open, and enough prose before P to read several screens from the start
  without reaching it.
- Two widths, **narrow** and **wide**: the device's portrait and landscape,
  or two sizes of a window. Where the platform can, narrow is under 640
  points and wide is 640 or more, so the change rewraps every line and
  changes the size of the body type: a browser window, or a phone turned
  from portrait to landscape. A tablet is 640 or more either way up, and its
  column may be capped at the same measure in both, so turning one can change
  only the margins and the height. It still runs every step: a turn that
  rewraps nothing must move nothing. The adapter records both widths, and the
  height of each.
- Ordinary reading conditions: default type size, no narration playing.

## Changing the width

A width change is the platform's own: the device turns, or the window is
resized. The adapter changes the width and nothing else. It sends no scroll,
no tap and no key, and the reader does nothing between the change and the
observation. Waiting for the reflow and for the page to settle is the
adapter's problem.

## How a place is observed

`topBlock` is the paragraph at the reading line, by
[the current-paragraph rule](../reader.md#the-current-paragraph-rule) and no
other: the first paragraph whose leading edge is at or below the line, or else
the one straddling it. "The same paragraph" is exact, as
[`README.md`](README.md) requires. The paragraph next to it is a failure, at
either width.

## Steps

**1. Open P's passage link at the narrow width.** The book opens with P at the
reading line.

**2. Make the reader wide.** P is still at the reading line.

**3. Make it narrow again.** P is still at the reading line.

**4. End the session and open the book at its plain address.** The book opens
at its start, cover on screen. Neither the landing nor the two width changes
saved a position.

**5. Read forward several screens with genuine input.** The page settles.
Capture the paragraph at the reading line as **S** and the one after it as
**T**.
**6. Make the reader wide.** S is still at the reading line. The place kept is
the one the reader scrolled to, not the landing from step 1.

**7. Make it narrow again.** S is still at the reading line.

**8. End the session and open the book at its plain address.** The book
resumes at T, with S as the dim boundary: the width changes moved neither the
page nor the saved position.

## What this does not cover

- A change of height alone, such as a mobile browser's toolbar sliding away.
  It must not move the page, but only a browser has that toolbar, so the web
  adapter checks it as a web-only regression test.
- Resizing a Mac window by dragging its edge. The Mac lane has no validated
  way to resize a window yet (TAL-238).
- Where within the paragraph the line lands. A reflow rewraps the paragraph,
  so no word is guaranteed to keep its place on the line. The claim is the
  paragraph.
- Narration. A voice that is playing keeps its own place
  ([`follow-and-override.md`](follow-and-override.md)).

## What the next scenario would extend

A width change while a plan's mark is at the reading line keeps the mark there,
and a change of type size from the reading preferences, which also reflows,
keeps the paragraph the same way.
