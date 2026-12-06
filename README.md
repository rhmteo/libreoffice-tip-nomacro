# How to Use LibreOffice Without Macros

A collection of practical, macro-free techniques for doing in LibreOffice what people usually reach a Basic macro for. Everything here uses only the built-in UI — Find & Replace with regular expressions, toolbar buttons, and menu options.

## Topics

- [Find all text inside double quotes and italicize it](#find-all-text-inside-double-quotes-and-italicize-it)
- [Jump to a bookmark or cross-reference field by name](#jump-to-a-bookmark-or-cross-reference-field-by-name)
- [Insert a freehand drawing into your document](#insert-a-freehand-drawing-into-your-document)
- [Zoom into a slide while presenting in full screen](#zoom-into-a-slide-while-presenting-in-full-screen)

---

## Find all text inside double quotes and italicize it

**Goal:** select every piece of text wrapped in `"..."` in your document and apply *italics* to all of them at once — without writing a single line of Basic.

### The trick

LibreOffice's Find & Replace supports regular expressions, and the **Find All** button selects *every* match in the document simultaneously. Once everything is selected, any formatting you apply on the toolbar (like the *I* italic button) is applied to all selections at once.

### Steps

1. Press **Ctrl + H** to open Find & Replace.
2. In the **Find** field enter:

   ```
   "([^"]*)"
   ```

3. Tick **✔ Regular expressions**.
4. Click **Find All** — every quoted string in the document is now selected at the same time.
5. Close the dialog and click **I** (Italic) on the toolbar.

All quoted text is instantly italicized, quotes included. No macro, no VBA, no Basic editor — just regex + one toolbar click.

### Why it works

| Part | Meaning |
|------|---------|
| `"` | a literal opening double quote |
| `([^"]*)` | capture group: any run of characters that are **not** a double quote |
| `"` | a literal closing double quote |

Because **Find All** creates multiple independent selections (one per match), the toolbar's Italic button applies formatting to *all* of them in a single action — which is exactly what a "loop through all matches and format them" macro would do, minus the code.

### Variations

- **Bold instead of italic:** click **B** on the toolbar after Find All.
- **Format only the quoted text (keep quotes normal):** keep the regex as-is for selection; or use `Find: "([^"]*)"` with *Other options* → expand, then apply formatting to each — simplest is still to format quotes too.
- **Single quotes instead of double quotes:** use `'([^']*)'`.
- **Replace quoted text with something else entirely:** put a replacement in the **Replace** field (e.g. `“$1”` to convert straight quotes to curly ones) and click **Replace All**.

---

## Jump to a bookmark or cross-reference field by name

**Goal:** move the cursor straight to a specific bookmark or cross-reference field in a long document when you know its name — without scrolling, and without a macro.

### The problem

There is **no way to find a bookmark reference with Find & Replace (Ctrl + H)**. Ctrl + H only searches *visible text* in the document; it cannot see the internal names of bookmarks or cross-reference fields. So typing the field's name into the Find box simply returns “not found” — even though the field is right there in the document.

### The trick

The **Navigator** is the one place that lists every field by its real name and jumps to it on a double-click.

### Steps

1. Press **F5** (or **View → Navigator**) to open the Navigator.
2. At the top of the Navigator, click the **dropdown** — it controls which type of document object is shown.
3. Choose **Field**. The list now shows every field / cross-reference in the document by name.
4. Find your field in the list and **double-click** it — the cursor jumps straight to that reference in the document.

### Why Ctrl + H can't do it

| Tool | What it searches | Finds a field/bookmark by name? |
|------|------------------|---------------------------------|
| Find & Replace (**Ctrl + H**) | Visible text only | ❌ No — names aren't visible text |
| Navigator → **Field** | Internal objects, listed by real name | ✅ Yes — double-click to jump |

A cross-reference field *displays* its resolved value (the referenced number or text), but the bookmark/field **name itself is never part of the visible text**, so Find & Replace has nothing to match against. The Navigator reads the underlying object list instead, which is why it can find and jump to any named field.

### Variations

- **Plain bookmarks:** use the same dropdown and pick the bookmark entry type rather than **Field** — same double-click-to-jump behaviour.
- **Other object types:** that dropdown also lists headings, tables, images, footnotes, etc., so the Navigator is the general “jump to any named object” tool in Writer.
- **Long documents:** scroll the field list (ordered as it appears in the document) until you spot the name — there's no separate search box for fields, which is exactly why Ctrl + H feels like it *should* work but can't.

---

## Insert a freehand drawing into your document

**Goal:** hand-draw something (a sketch, an arrow, a signature) and place it in a Writer document — without a macro.

### The problem

Writer has **no way to draw directly onto the text**. There is no pencil/brush tool that lets you scribble right on the page where your cursor is. The only built-in route is **Insert → Image**, which just *imports* a finished image file — it doesn't let you create the drawing inside Writer at all, and it's clunkier than it needs to be.

### The trick

Do the drawing in any paint app, then **copy → paste** the result straight into Writer. The clipboard carries the drawing as an image, so Writer gets a normal image object — no file saving, no Insert → Image dialog.

### Steps

1. Open your favourite paint app (Paint, Paint.NET, GIMP, Krita, Snipaste, etc.) and draw what you need with its pencil/brush tool.
2. Select the whole drawing (**Ctrl + A**) and copy it (**Ctrl + C**).
3. In Writer, click where you want the drawing to go and press **Ctrl + V**.

The sketch lands in the document as an image — resize it by dragging its corners like any other picture.

### Limitation

Once pasted, the drawing is a flat image: **you cannot draw over or edit it inside Writer**. If you need to add more strokes, go back to the paint app, redraw, copy and paste again. The one place you *can* draw over existing page content (including text) is a PDF — export the document as PDF and use a PDF viewer's annotation/drawing tools there.

### Variations

- **Annotate an existing page with its text:** **File → Export As → Export as PDF**, then open the PDF in a viewer with drawing/annotation tools (LibreOffice Draw, Xournal++, Okular) and draw over the whole page — text included.
- **Transparent background:** if your paint app supports it, keep the canvas transparent so only your strokes appear over the document instead of a white box.
- **Signature:** draw it once in the paint app with a transparent background, then paste-and-reuse it anywhere you need that signature.

---

## Zoom into a slide while presenting in full screen

**Goal:** magnify part of a slide while the presentation is running in full screen — something Impress cannot do with any of its own shortcuts.

### The problem

Impress has **no zoom shortcut during the full-screen slideshow**. The normal zoom keys and gestures (**Ctrl + scroll**, the zoom controls in the status bar) only work in editing view, and once the show starts there is no built-in way to zoom into an area of the slide.

### The trick

Let the **operating system's magnifier** do it instead. The OS magnifier works on top of whatever is on screen, so it zooms the full-screen slideshow just fine — and it has live keyboard shortcuts.

### Steps

1. Start your Impress slideshow as usual (**F5**).
2. Zoom in with the OS magnifier:

   - **Windows:** press **Win + +** to zoom in, **Win + −** to zoom out
   - **macOS:** enable *Zoom* under **System Settings → Accessibility → Zoom**, then use the option/set shortcuts you configured (e.g. **⌥⌘=** / **⌥⌘−**)
   - **Linux (GNOME):** enable *Zoom* under **Accessibility**, shortcuts depend on your desktop config

3. Zoom out again with the magnifier's "out" shortcut when you're done; end the show with **Esc** as normal.

(Exact keys depend on each OS's magnifier configuration — check the accessibility/magnifier settings if the defaults above don't fire.)

### Why it works

The magnifier is an OS-level feature, so it magnifies **any** window — including an exclusive full-screen slideshow that LibreOffice itself can't zoom. Impress never needs to know about it.

### Limitations

- **Fixed zoom levels:** the magnifier steps through its configured zoom factors (e.g. 150 %, 200 % …) — you cannot pick an arbitrary level or micro-zoom between steps.
- **Needs the OS zoom feature:** the magnifier must be enabled/installed on the machine you're presenting from; it won't follow you to an unknown computer.

---

## License

MIT — do whatever you like, no warranty.
