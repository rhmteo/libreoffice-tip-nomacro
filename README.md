# How to Use LibreOffice Without Macros

A collection of practical, macro-free techniques for doing in LibreOffice what people usually reach a Basic macro for. Everything here uses only the built-in UI — Find & Replace with regular expressions, toolbar buttons, and menu options.

## Topics

- [Find all text inside double quotes and italicize it (no macro)](#find-all-text-inside-double-quotes-and-italicize-it-no-macro)
- [Jump to a bookmark or cross-reference field by name (no macro)](#jump-to-a-bookmark-or-cross-reference-field-by-name-no-macro)

---

## Find all text inside double quotes and italicize it (no macro)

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

## Jump to a bookmark or cross-reference field by name (no macro)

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

## License

MIT — do whatever you like, no warranty.
