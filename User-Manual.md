# User Manual

1. [Getting started](#getting-started)
2. [The two editors](#the-two-editors)
3. [Dark mode, focus mode and settings](#dark-mode-focus-mode-and-settings)
4. [Mermaid diagrams](#mermaid-diagrams)
5. [Math, footnotes and front matter](#math-footnotes-and-front-matter)
6. [Callouts](#callouts)
7. [Images](#images)
8. [Working with files and tabs](#working-with-files-and-tabs)
9. [Finding and navigating](#finding-and-navigating)
10. [Exporting](#exporting)
11. [Version history and recovery](#version-history-and-recovery)
12. [Privacy](#privacy)
13. [Troubleshooting](#troubleshooting)

See also: [Installation](Installation) and [Keyboard Shortcuts](Keyboard-Shortcuts).

## Getting started

Markloom runs in your browser at [boudou.github.io/Markloom](https://boudou.github.io/Markloom/app/) or as a desktop app (see [Installation](Installation)). It opens with a blank document. From here you can:

- **Open a folder** (`Ctrl+Shift+O`) to browse your Markdown files in the sidebar.
- **Open a single file** (`Ctrl+O`).
- **Create a new document** or **start from a template**.

If you had documents open last time, Markloom offers to reopen them.

The status bar shows which version you are running and links to this manual and the source code. The web version also links to the desktop download.

## The two editors

<picture><source media="(prefers-color-scheme: dark)" srcset="images/rich-text-dark.png"><img src="images/rich-text.png" alt="Rich text mode: a formatted document with a diagram and a checklist"></picture>

**Markdown (split view)** shows your Markdown source on the left and a live preview on the right. The two scroll together, so the preview follows where you are typing. Drag the divider to change the split.

**Rich text** lets you edit visually, like a word processor. Switch with `Ctrl+Shift+M`. Markloom only rewrites the parts you touch, so the rest of your file stays exactly as it was and version-control diffs stay small.

Code blocks are syntax-highlighted in the preview and in Rich text, and keep their colours as you type. In the preview, hover over one (or Tab to it) and click **Copy** to put its code on the clipboard.

Both editors share one toolbar for formatting (bold, italic, headings, lists, quotes, code, links, tables) and the same shortcuts.

**Brackets and quotes.** Typing `(`, `[` or `{` adds its closer, and typing the closer steps over it. With text selected, the bracket goes around it. Backspace in an empty pair deletes both. Turn this off with **Close brackets as you type** in Settings. **Curly quotes as you type** (off by default) turns `"` and `'` into curly quotes as you type, except in code, math and link addresses; Backspace straight after one makes it straight again.

**Tables.** With the caret in a table, the **Table** menu in the toolbar inserts a row above or below, a column left or right, deletes a row or column, and aligns a column left, center or right. The same commands are in the command palette while the caret is in a table. In the Markdown editor, `Tab` and `Shift+Tab` move between cells and line the columns up as you go, `Tab` in the last cell adds a row, and **Format table** tidies the whole table. In Rich text, `Tab` and `Shift+Tab` move between cells too.

**Emoji.** In the Markdown editor, type `:` and the start of a name, such as `:tada` or `:smile`, and pick an emoji from the list with the arrow keys and Enter or Tab. Escape closes the list and keeps what you typed. The list doesn't appear in code, math or front matter. Turn it off with **Emoji shortcodes** in Settings.

**Pasting from the web, Word or Google Docs.** In the Markdown editor, formatted content you paste becomes Markdown: headings, bold and italic, links, lists (nested ones too) and tables. Pictures in a Word or Excel selection are left out. To paste plain text, use `Ctrl+Shift+V`. Pasting into a code block always gives plain text.

**Page width.** The button next to *Markdown / Rich text* switches the page between **Readable** (about 72 characters per line, the default), **Wide** and **Full** (the whole pane). The command palette has the same three choices (*Page width: …*). It applies to Rich text and the preview, and Markloom remembers it.

**HTML in your document.** Raw HTML (an `<img>`, a `<br>`, links, `<kbd>`, `<details>`) shows formatted in Rich text, the same as in the preview. A tag that only opens or closes a section, such as `<div align="center">` … `</div>`, appears as a small marker, and the blocks between them are aligned as it says. Click an HTML block (or select it and press Enter) to edit its source; Escape returns to the formatted view. Scripts and event handlers are never run.

Rich text keeps link reference definitions (`[docs]: https://…`) and footnote definitions as they are, even though it doesn't show them.

## Dark mode, focus mode and settings

**Dark mode.** Markloom follows your system's light or dark setting. To choose yourself, open **Settings → Appearance** and pick **System**, **Light** or **Dark**, or run *Theme* from the command palette, which cycles through the three. Both editors, the preview, code, callouts, Mermaid diagrams and, in the desktop app, the window and its title bar follow the theme. Images show as you made them, and exports are always light, so a document looks the same wherever you send it.

**Focus mode** (`Ctrl+Shift+Enter`) hides everything but the page. The line you're writing stays centred and other paragraphs dim. Press the shortcut again to leave.

**Settings** (`Ctrl+,`) holds the appearance, editor preferences (such as smart typography and auto-save), how many versions to keep, and, in the desktop app, updates and window options. A setting you change in one tab or window, such as the theme, applies to the others straight away. After an update, *What's new* shows the release notes once.

## Mermaid diagrams

<picture><source media="(prefers-color-scheme: dark)" srcset="images/demo-dark.gif"><img src="images/demo.gif" alt="Typing a Mermaid flowchart: the preview draws it as the text goes in"></picture>

Add a diagram with a fenced `mermaid` block:

````markdown
```mermaid
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

The diagram renders as you type. If the syntax is wrong, the error names the line in your document ("Line 4: …") so you can fix it straight away. Diagrams are included in every export.

In dark mode, diagrams are drawn with a dark palette and redraw when you switch themes. If you colour a shape yourself (`style A fill:#a5d8ff`) and don't set a text colour, Markloom picks dark or white label text so it stays readable. Exports always use the light diagram.

## Math, footnotes and front matter

**Math.** Write `$E = mc^2$` inline or `$$…$$` on its own lines. Formulas are typeset with KaTeX in the preview and in rich text, where you click a formula to edit its TeX. They appear in PDF, HTML and image exports, and as pictures in Word. Prices such as `$5` stay text. Export warns about a formula with an error, with its line.

**Footnotes.** Write `[^1]` in the text and `[^1]: The note.` anywhere in the document. The preview numbers them and links to the notes at the end, Word gets real footnotes, and rich text shows them styled in place.

**Front matter.** A YAML block between `---` lines at the very top of a document shows as one collapsed block listing its keys. Click it to see the YAML. Rich text shows it read-only and saves it exactly as written; edit it in the Markdown editor. Exports leave it out.

## Callouts

Start a quote with `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` or `[!CAUTION]` on its own line to turn it into a coloured box with a title, the same way GitHub shows them:

```markdown
> [!TIP]
> Press Ctrl+Shift+P to find any command.
```

Callouts show as the same boxes in the preview, in rich text and in Word, PDF and HTML exports.

## Images

Drop an image into the editor or paste it from the clipboard. Markloom saves it to an `assets/` folder next to the document and inserts a relative Markdown link, so the image travels with the file.

If the document hasn't been saved yet, there is no folder to put the image in, so it is embedded in the document instead. Save the document first if you'd rather keep images as separate files.

## Working with files and tabs

- Each open document has its own **tab**. New documents are numbered (*Untitled*, *Untitled 2*, *Untitled 3*…) so you can tell them apart. Unsaved changes are marked on the tab, and Markloom asks before closing anything unsaved.
- **Save** with `Ctrl+S`, **Save as** with `Ctrl+Shift+S`.
- The **sidebar** shows the open folder as a tree. Toggle it with `Ctrl+\`.
- **New file** and **New folder**: use the buttons in the Files header, or right-click a folder (to create inside it) or a file (to create beside it). A name without an extension gets `.md`, and Markloom refuses a name that is already taken, so it never overwrites a file.
- **Rename**, **Delete** and **move**, in a folder opened with *Open folder*: right-click a file and choose **Rename…** (or select it and press `F2`); right-click a file or folder and choose **Delete…** (or press `Delete`), then confirm. Deleting is permanent: the file doesn't go to the recycle bin. To move a file, drag it onto a folder. Open tabs follow a renamed or moved file.
- **Changed on disk**: if another program changes a file you have open, Markloom reloads it when you have no unsaved changes. If you do, it asks: **Reload from disk** (dropping your edits), **Keep my version**, or **Compare** to see the two side by side. If the file changed on disk since you opened it, saving asks before replacing it.
- **Recent files** are listed in the command palette.
- **Templates**: *New from template* starts a document from a ready-made layout: meeting notes, project brief, README, API documentation, changelog, technical specification, user guide, daily journal or blog post.

## Finding and navigating

<picture><source media="(prefers-color-scheme: dark)" srcset="images/folder-search-dark.png"><img src="images/folder-search.png" alt="Searching a folder: results grouped by file and line in the sidebar"></picture>

- **Quick open** (`Ctrl+P`): with a folder open, type part of a file's name and press Enter to open it. Dot-folders and `node_modules` are skipped.
- **Search in folder** (`Ctrl+Shift+F`) opens the **Search** view in the sidebar. It searches every Markdown and Mermaid file in the open folder and lists matching lines under each file, with **Match case**, **Whole word** and **Regular expression** toggles. Open documents are searched with their current text, unsaved changes included. Click a result to open the file at that line.
- **Find** (`Ctrl+F`) and **Replace** (`Ctrl+H`) work in both editors and in `.mmd` diagram files. Your search term stays when you switch editors.
- **Outline** (`Ctrl+Shift+L`) lists the headings of the document; click one to jump to it.
- **Command palette** (`Ctrl+Shift+P`) lists every command and your recent files. Type to filter.
- **Word count** is shown in the status bar, with reading time once a document passes about a page (200 words). Select some text to see its own word and character count there instead.
- **Word goal**: click the word count to open *Document statistics*, enter a **Word goal for this document** and press *Set goal*. The status bar then shows your progress (for example *340 / 1,000 words*) and turns green when you reach it. Goals are remembered per document, and belong to the folder the document is in, so a folder with the same name elsewhere doesn't share them. For a new document, save it first so the goal stays with the file.

## Exporting

<picture><source media="(prefers-color-scheme: dark)" srcset="images/export-dark.png"><img src="images/export.png" alt="The Export dialog with Word, PDF, Web page, Markdown and Image"></picture>

Press `Ctrl+E` to open the export dialog. Formats:

| Format | Notes |
| --- | --- |
| Word (.docx) | Headings, lists, tables, code, diagrams and images are carried over |
| PDF | Desktop app saves a PDF directly; in the browser it opens the print dialog |
| HTML | A single standalone page with diagrams and images embedded |
| Markdown | Portable copy with images embedded |
| Image (PNG) | The document page by page, as a print preview. Save the current page, every page as a .zip, or **Save as one image** for all pages in one tall PNG (scaled down if it would pass 32,767 pixels) |

For PDF and Image, pick the page size (A4 or Letter) and orientation; Markloom remembers them. Exports are always light, even in dark mode, and leave out front matter.

Before exporting, Markloom checks for diagrams that won't render and images it can't find, and lists each problem with its line number so you can fix it before it ends up in the exported file.

### Copy as rich text

To paste a document formatted into an email, Google Docs, Confluence or Word, click **Copy as rich text** in the title bar (next to Export) or pick it from the command palette. If you have selected text, only the selection is copied; otherwise the whole document is. Headings, lists, tables, code and quotes keep their formatting, and diagrams are pasted as images. Apps that only take plain text get the Markdown.

## Version history and recovery

Open **Version history** with `Ctrl+Shift+H`. Click **Save version** to take a snapshot of the document as it is now; Markloom keeps the latest 50 snapshots per file. Select a snapshot to preview it, then restore it.

Restoring is safe: what was on screen is saved as a "Before restore" snapshot first, so you can always go back. Snapshots are stored in the app on this computer, not in the document's folder.

## Privacy

Documents stay on your machine. Markloom does not upload them. Rendered Markdown is sanitized and Mermaid runs in strict mode, so opening an untrusted document is safe.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Windows says Smart App Control blocked Markloom | The desktop app isn't code-signed yet. Use the [web version](https://boudou.github.io/Markloom/app/), or see [Installation](Installation) |
| Open or Save does nothing, or "Open folder" is missing | Your browser lacks the File System Access API (Firefox, Safari). Use Chrome, Edge or another Chromium-based browser, or the desktop app |
| `Ctrl+N` / `Ctrl+W` close or open browser tabs | In the browser use `Alt+N` / `Alt+W` |
| A diagram shows an error | Read the "Line N" message; the line number refers to your document |
| Image was embedded instead of saved to `assets/` | Save the document into a folder first, then drop the image again |
| Spell check not showing | It is the platform's native checker; enable it in your browser or OS settings |

Found a bug or want a feature? Open an issue: https://github.com/boudou/Markloom/issues
