# User Manual

1. [Getting started](#getting-started)
2. [The two editors](#the-two-editors)
3. [Mermaid diagrams](#mermaid-diagrams)
4. [Callouts](#callouts)
5. [Images](#images)
6. [Working with files and tabs](#working-with-files-and-tabs)
7. [Finding and navigating](#finding-and-navigating)
8. [Exporting](#exporting)
9. [Version history and recovery](#version-history-and-recovery)
10. [Privacy](#privacy)
11. [Troubleshooting](#troubleshooting)

See also: [Installation](Installation) and [Keyboard Shortcuts](Keyboard-Shortcuts).

## Getting started

Markloom opens with a blank document. From here you can:

- **Open a folder** (`Ctrl+Shift+O`) to browse your Markdown files in the sidebar.
- **Open a single file** (`Ctrl+O`).
- **Create a new document** or **start from a template**.

If you had documents open last time, Markloom offers to reopen them.

## The two editors

**Markdown (split view)** shows your Markdown source on the left and a live preview on the right. The two scroll together, so the preview follows where you are typing. Drag the divider to change the split.

**Rich text** lets you edit visually, like a word processor. Switch with `Ctrl+Shift+M`. Markloom only rewrites the parts you touch, so the rest of your file stays exactly as it was and version-control diffs stay small.

Code blocks in the preview are syntax-highlighted. Hover over one (or Tab to it) and click **Copy** to put its code on the clipboard.

Both editors share one toolbar for formatting (bold, italic, headings, lists, quotes, code, links, tables) and the same shortcuts.

## Mermaid diagrams

Add a diagram with a fenced `mermaid` block:

````markdown
```mermaid
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

The diagram renders as you type. If the syntax is wrong, the error names the line in your document ("Line 4: …") so you can fix it straight away. Diagrams are included in every export.

## Callouts

Start a quote with `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` or `[!CAUTION]` on its own line to turn it into a coloured box with a title, the same way GitHub shows them:

```markdown
> [!TIP]
> Press Ctrl+Shift+P to find any command.
```

Callouts show in the preview and in Word, PDF and HTML exports. The rich-text editor shows them as ordinary quotes, and keeps the marker.

## Images

Drop an image into the editor or paste it from the clipboard. Markloom saves it to an `assets/` folder next to the document and inserts a relative Markdown link, so the image travels with the file.

If the document hasn't been saved yet, there is no folder to put the image in, so it is embedded in the document instead. Save the document first if you'd rather keep images as separate files.

## Working with files and tabs

- Each open document has its own **tab**. Unsaved changes are marked on the tab, and Markloom asks before closing anything unsaved.
- **Save** with `Ctrl+S`, **Save as** with `Ctrl+Shift+S`.
- The **sidebar** shows the open folder as a tree. Toggle it with `Ctrl+\`.
- **Recent files** are listed in the command palette.
- **Templates**: *New from template* starts a document from a ready-made layout: meeting notes, project brief, README, API documentation, changelog, technical specification, user guide, daily journal or blog post.

## Finding and navigating

- **Find** (`Ctrl+F`) and **Replace** (`Ctrl+H`) work in both editors. Your search term stays when you switch editors.
- **Outline** (`Ctrl+Shift+L`) lists the headings of the document; click one to jump to it.
- **Command palette** (`Ctrl+Shift+P`) lists every command and your recent files. Type to filter.
- **Word count** is shown in the status bar, with reading time once a document passes about a page (200 words). Select some text to see its own word and character count there instead.
- **Word goal**: click the word count to open *Document statistics*, enter a **Word goal for this document** and press *Set goal*. The status bar then shows your progress (for example *340 / 1,000 words*) and turns green when you reach it. Goals are remembered per document; for a new document, save it first so the goal stays with the file.

## Exporting

Press `Ctrl+E` to open the export dialog. Formats:

| Format | Notes |
| --- | --- |
| Word (.docx) | Headings, lists, tables, code, diagrams and images are carried over |
| PDF | Desktop app saves a PDF directly; in the browser it opens the print dialog |
| HTML | A single standalone page with diagrams and images embedded |
| Markdown | Portable copy with images embedded |

Before exporting, Markloom checks for diagrams that won't render and images it can't find, and lists each problem with its line number so you can fix it before it ends up in the exported file.

## Version history and recovery

Open **Version history** with `Ctrl+Shift+H`. Click **Save version** to take a snapshot of the document as it is now; Markloom keeps the latest 50 snapshots per file. Select a snapshot to preview it, then restore it.

Restoring is safe: what was on screen is saved as a "Before restore" snapshot first, so you can always go back. Snapshots are stored in the app on this computer, not in the document's folder.

## Privacy

Documents stay on your machine. Markloom does not upload them. Rendered Markdown is sanitized and Mermaid runs in strict mode, so opening an untrusted document is safe.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Open or Save does nothing, or "Open folder" is missing | Your browser lacks the File System Access API (Firefox, Safari). Use Chrome, Edge or another Chromium-based browser, or the desktop app |
| `Ctrl+N` / `Ctrl+W` close or open browser tabs | In the browser use `Alt+N` / `Alt+W` |
| A diagram shows an error | Read the "Line N" message; the line number refers to your document |
| Image was embedded instead of saved to `assets/` | Save the document into a folder first, then drop the image again |
| Spell check not showing | It is the platform's native checker; enable it in your browser or OS settings |

Found a bug or want a feature? Open an issue: https://github.com/boudou/Markloom/issues
