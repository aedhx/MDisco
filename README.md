<div align="center">

[![MDisco. Press space.](https://mdisco.adx.cool/assets/og.png)](https://mdisco.adx.cool/)

![macOS](https://img.shields.io/badge/macOS-26%20Tahoe+-black?logo=apple)
![Price](https://img.shields.io/badge/price-free-2E44C4)
![Status](https://img.shields.io/badge/status-in%20development-FF5F7A)

**Markdown, rendered in Quick Look.**
Select a `.md` file in the Finder, press space, and read it formatted: headings, tables, code,
task lists. Drawn natively by macOS, with no web engine by default.

[Website](https://mdisco.adx.cool/) · [Changelog](https://mdisco.adx.cool/changelog/) · [En français](https://mdisco.adx.cool/fr/)

</div>

> [!NOTE]
> **MDisco isn't released yet.** It's in development, and this repository opens with the first
> release: the download, then bug reports and feature requests. Until then, the
> [changelog](https://mdisco.adx.cool/changelog/) shows what the first version will bring.

---

## What it renders

CommonMark and GitHub Flavored Markdown, plus what READMEs, specs and AI-written reports actually
use. Where something isn't rendered, MDisco says so in the document. It never fails silently.

| | |
|---|---|
| **Rendered** | CommonMark, tables, task lists, strikethrough, footnotes, GitHub alerts, YAML front matter, highlight, subscript and superscript, emoji, local images and SVG, wikilinks, code colouring, table of contents, LaTeX math |
| **Option, off by default** | Mermaid diagrams |
| **Later** | MkDocs admonitions |
| **Never, by design** | Raw HTML, remote images: nothing is fetched, nothing in the file runs |

## Features

- **Rendered or source.** Switch any document to its source, with line numbers if you want them,
  and choose which view opens first.
- **Eight themes, and an editor to make your own.** Duplicate a theme and change every colour,
  code included. The editor measures the contrast of each colour as you go and flags what becomes
  hard to read.
- **Formulas and diagrams.** LaTeX formulas, written between `$` signs or in math blocks, are drawn
  natively. Mermaid diagrams are an option: WebKit draws them, without Internet access.
- **Readable for more people.** One switch sets every theme in Atkinson Hyperlegible. MDisco
  follows Increase Contrast and the macOS text size, and VoiceOver reads headings with their level
  and table cells with their column.
- **Reading settings.** Text size, reading width, line spacing, long code lines, YAML header. They
  apply to the app and to Quick Look.
- **Languages.** English and French, with German, Spanish, Italian, Japanese, Dutch, Portuguese and
  Simplified Chinese in review.

## Privacy

What happens in Quick Look stays on your Mac.

- **Nothing in the preview goes online.** MDisco opens no connection. The preview is allowed
  network access only because WebKit, which draws the optional Mermaid diagrams, won't start
  without it; their page blocks every address.
- **Remote images stay remote.** They are never loaded. The document tells you one is there
  instead of showing a broken image.
- **A narrow view of your disk.** Read-only, within your home folder. In the preview, only the
  document and the images in its folder or its subfolders.
- **No account, no analytics.**
- **Your editor stays your editor.** MDisco previews. Double-clicking a `.md` file still opens it
  where it always did.

## Requirements

macOS 26 Tahoe or later. Free, with no paid tier.

## Credits

MDisco is made by [Antoine Deshoux](https://adx.cool/), who also makes
[HydroBar](https://hydrobar.adx.cool/). It is built on
[swift-markdown](https://github.com/swiftlang/swift-markdown),
[SwiftMath](https://github.com/mgriebling/SwiftMath) and [Mermaid](https://mermaid.js.org/), and
uses [Atkinson Hyperlegible](https://www.brailleinstitute.org/freefont/), designed by the Braille
Institute.

macOS and Quick Look are trademarks of Apple Inc.
