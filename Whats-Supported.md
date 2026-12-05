# What's supported

What Markloom understands, where it shows up, and what is not there yet. ✅ supported · ➖ partly · ❌ not yet.

## Markdown syntax

Markloom follows [CommonMark](https://commonmark.org/) plus the GitHub extensions most people use.

| Syntax | Example | Preview | Rich text | Exports |
| --- | --- | :---: | :---: | :---: |
| Headings | `# Title` … `###### Small` | ✅ | ✅ | ✅ |
| Bold, italic, strikethrough | `**bold**`, `*italic*`, `~~gone~~` | ✅ | ✅ | ✅ |
| Inline code and code blocks | `` `code` ``, ```` ```js ```` | ✅ | ✅ | ✅ |
| Links and images | `[text](url)`, `![alt](assets/pic.png)` | ✅ | ✅ | ✅ |
| Bare URLs become links | `https://example.com` | ✅ | ✅ | ✅ |
| Lists, nested lists | `- item`, `1. item` | ✅ | ✅ | ✅ |
| Task lists | `- [ ] todo`, `- [x] done` | ✅ | ✅ (click to tick) | ✅ |
| Quotes | `> quoted` | ✅ | ✅ | ✅ |
| Callouts | `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]` | ✅ | ✅ | ✅ |
| Tables, with column alignment | `\| a \| b \|` / `\|:--\|--:\|` | ✅ | ✅ | ✅ |
| Horizontal rule | `---` | ✅ | ✅ | ✅ |
| Hard line break | two spaces or `\` at the end of a line | ✅ | ✅ | ✅ |
| Smart quotes and dashes | `"quotes"`, `--` | ✅ | ❌ | ✅ |
| Raw HTML | `<kbd>Ctrl</kbd>`, `<details>` | ✅ sanitized | ✅ sanitized; click to edit the source | ➖ Word keeps the text only |
| Heading links | `[see setup](#setup)` | ✅ | ✅ | ✅ HTML, PDF |
| Footnotes | `[^1]`, inline `^[…]` | ✅ | ✅ styled in place (`[^1]` only) | ✅ real footnotes in Word |
| Math | `$x^2$`, `$$…$$` | ✅ KaTeX | ✅ typeset and editable | ✅ images in Word |
| Front matter | `---` YAML block at the top | ✅ collapsed, lists its keys | ✅ read-only, saved byte for byte | ➖ left out |
| Wikilinks | `[[Other note]]` | ❌ [#14](https://github.com/boudou/Markloom/issues/14) | ❌ | ❌ |
| Emoji shortcodes | `:smile:` | ➖ the Markdown editor inserts the emoji itself as you type; `:smile:` written out stays as text | ❌ [#286](https://github.com/boudou/Markloom/issues/286) | ➖ the emoji itself |

**Raw HTML is sanitized.** Formatting tags work, but scripts, event handlers, `<style>`, `<form>` and `javascript:` links are removed, so opening a document from someone else can't run code. Tags Markloom doesn't recognise, such as `<path>` written as a placeholder, are shown as text instead of disappearing.

**Callouts** follow GitHub's rule: the marker must be alone on the quote's first line.

```markdown
> [!WARNING]
> Back up the folder before you run this.
```

## Diagrams

Any diagram [Mermaid](https://mermaid.js.org/) 12 can draw, in a ```` ```mermaid ```` block: flowcharts, sequence, class, state, ER, Gantt, pie, mind maps, timelines, journeys, quadrant charts, Git graphs, C4, architecture and more.

- The **Insert → Diagram** menu has starter templates for flowchart, sequence, class, state, ER, Gantt, pie and mind map.
- Syntax errors show as "Line N: …" with the line number in **your document**, in both editors and before every export.
- Diagrams keep Mermaid's classic look and curved edges. Mind maps, decision diamonds and wrapped labels in left-to-right flowcharts use Mermaid 12's style.
- Math in labels works with KaTeX: `A["$$x^2$$"]`.
- Diagrams render in Mermaid's strict security mode, so clickable links and scripts inside diagrams are switched off.
- Every export includes diagrams: as vector graphics in HTML and PDF, and as pictures in Word.
- In dark mode diagrams use a dark palette; a shape you colour yourself gets dark or white label text, whichever reads better. Exports use the light diagram.

## Code highlighting

Code blocks are coloured, in the preview and in Rich text, for these languages (aliases in brackets):

JavaScript (`js`), TypeScript (`ts`), Python (`py`), Java, C#, C++, C, Go, Rust (`rs`), Ruby (`rb`), PHP, Swift, Kotlin (`kt`), Scala, SQL, Bash (`sh`), Shell, PowerShell (`ps1`), JSON, XML and HTML, YAML (`yml`), Markdown (`md`), CSS, SCSS, Less, Dockerfile (`docker`), Nginx, GraphQL (`gql`).

Other languages are shown as plain monospaced text, still with their language label and the **Copy** button. In Word exports, code is monospaced without colours.

## Files

| | Supported |
| --- | --- |
| Open | `.md`, `.markdown`, `.mdx`, `.mmd` (Mermaid), `.txt` |
| Double-click to open (desktop app) | `.md`, `.markdown`, `.mdx` |
| Save | Markdown (`.md`, `.markdown`, `.mdx`), with Unix (LF) line endings |
| Images | Dropped or pasted images are saved to `assets/` beside the document; relative image paths are shown in the preview and embedded in exports |

`.mdx` files open as Markdown; JSX components are not rendered.

## Exports

| | Word (.docx) | PDF | HTML | Markdown | Image (PNG) |
| --- | :---: | :---: | :---: | :---: | :---: |
| Text formatting, headings, lists, tables | ✅ | ✅ | ✅ | ✅ | ✅ |
| Task lists | ✅ ☐ / ☑ | ✅ | ✅ | ✅ | ✅ |
| Callouts | ✅ coloured title and border | ✅ | ✅ | ✅ (unchanged source) | ✅ |
| Diagrams | ✅ picture | ✅ vector | ✅ vector | ✅ embedded | ✅ |
| Math | ✅ picture | ✅ | ✅ | ✅ (unchanged source) | ✅ |
| Images | ✅ embedded | ✅ | ✅ embedded | ✅ embedded | ✅ |
| Code colours | ❌ monospaced only | ✅ | ✅ | n/a | ✅ |
| A single self-contained file | ✅ | ✅ | ✅ fonts, images, diagrams built in | ✅ no `assets/` folder needed | ✅ one page, a .zip of pages, or one long image |

Exports always use the light theme, even when Markloom is in dark mode. Front matter is left out of every export except Markdown.

PDF and Image use the page size (A4 or Letter) and orientation you pick, and the dialog previews the pages. PDF: the desktop app saves the PDF directly; in the browser, Markloom opens the print dialog, where you choose **Save as PDF**.

## Where it runs

| | Status |
| --- | --- |
| Windows 10 and 11 (x64) | ✅ installer or portable `.exe` |
| macOS on Apple silicon | ✅ `.dmg` |
| macOS on Intel | ❌ no build yet; use the [web version](https://boudou.github.io/Markloom/app/) |
| Linux (x64) | ✅ AppImage |
| Chrome, Edge, Brave, Opera (web version) | ✅ everything |
| Firefox, Safari (web version) | ➖ you can write and export, but not open or save files |

The web version is hosted at [boudou.github.io/Markloom](https://boudou.github.io/Markloom/app/) and updated with every release.

Installers are not code-signed yet. See [Installation](Installation) for the first-run steps.

## Editing

- **Two editors**, switchable at any time with `Ctrl+Shift+M`: Markdown with a live preview, and rich text. Rich text only rewrites the parts you change.
- **Find and replace** in both editors, with match case, whole word and regular expressions.
- **Dark mode**: follows your system, or pick Light or Dark in Settings → Appearance. Diagrams get a dark palette; exports stay light.
- **Focus mode** (`Ctrl+Shift+Enter`) hides everything but the page.
- **Spell check** uses your system's dictionaries.
- **Version history**: snapshots you save, the latest 50 per file.
- **Counts**: words, characters, reading and speaking time for the document, and for the current selection in either editor.
- **Word goals** per document, with progress in the status bar.
- The interface is in English.

Missing something? [Request a feature](https://github.com/boudou/Markloom/issues/new?template=feature_request.md).
