<div align="center">

[![MDisco: Markdown, rendered in Quick Look. Select a .md file in the Finder, press space.](.github/readme/hero.png)](https://mdisco.adx.cool/)

![macOS](https://img.shields.io/badge/macOS-26%20Tahoe+-black?logo=apple)
![Price](https://img.shields.io/badge/price-free-2E44C4)
![Rendering](https://img.shields.io/badge/rendering-native-2E44C4)
![Status](https://img.shields.io/badge/status-in%20development-FF5F7A)

### Markdown, rendered in Quick Look.

Select a `.md` file in the Finder, press space, and read it formatted:<br>
headings, tables, code, task lists. Drawn natively by macOS, with no web engine by default.

[**Website**](https://mdisco.adx.cool/) · [Changelog](https://mdisco.adx.cool/changelog/) · [What it renders](#what-it-renders) · [Themes](#eight-themes-or-build-yours) · [Accessibility](#readable-for-more-people) · [Privacy](#privacy) · [En français](https://mdisco.adx.cool/fr/)

</div>

> [!NOTE]
> **MDisco isn't released yet.** It's in development, and this repository opens with the first
> release: the download first, then bug reports and feature requests. Until then, the
> [changelog](https://mdisco.adx.cool/changelog/) shows what version 1.0 will bring.

<br>

## Your .md files, readable

Out of the box, Quick Look shows a Markdown file as plain text: pound signs, asterisks and pipes.
**MDisco is a small Mac app that adds a real Markdown preview to Quick Look.** Nothing to learn:
the gesture stays the one you know.

<p align="center">
  <img src=".github/readme/split.png" width="880" alt="A Finder window with Try MDisco.md selected, and its Quick Look preview split in two: on the left, the raw Markdown with pound signs and pipes; on the right, the same file rendered by MDisco, with a heading, a list, a table and a green Tip alert.">
</p>

|   |   |
|---|---|
| **1 · Install MDisco, open it once.** | The app registers its preview with macOS, then checks that Quick Look really uses it. |
| **2 · Select a `.md` file, press space.** | In any Finder window, on the desktop, or in the preview pane of column view. Space again closes it. |
| **3 · Read the document.** | Headings, tables, code, checklists, alerts and local images, in your theme, light or dark. |

<br>

## Faster, because native

Most Markdown previewers turn your file into a web page, then start a hidden browser to show it.
**MDisco skips both: macOS draws your text directly.** Nothing to start up, and nothing in your
file can run.

<p align="center">
  <img src=".github/readme/route.png" width="880" alt="Two routes from a Markdown file to the screen. The usual route: your file, turned into a web page, a hidden browser starts up, your screen. MDisco: your file, read by MDisco, no browser, drawn by macOS.">
</p>

<sub>An illustration of the steps, not a stopwatch. Our target is under 250 ms from space bar to
document; measured times will be published with the first release. Mermaid diagrams, an option off
by default, are the exception: WebKit draws them, offline.</sub>

<br>

## What it renders

CommonMark and GitHub Flavored Markdown, plus what READMEs, specs and AI-written reports actually
use. Where something isn't rendered, MDisco says so in the document. It never fails silently.

<p align="center">
  <img src=".github/readme/cover.png" width="100%" alt="The Markdown coverage, one square per feature: CommonMark, tables, task lists, strikethrough, footnotes, GitHub alerts, YAML front matter, highlight, sub and sup, emoji, local images and SVG, wikilinks, code colouring, table of contents and LaTeX math are rendered; Mermaid diagrams are an option, off by default; MkDocs admonitions come later; raw HTML and remote images, never.">
</p>

<details>
<summary>The same list, as text</summary>

| Status | Features |
|---|---|
| **Rendered** | CommonMark, tables, task lists, strikethrough, footnotes, GitHub alerts, YAML front matter, highlight, subscript and superscript, emoji, local images and SVG, wikilinks, code colouring, table of contents, LaTeX math |
| **Option, off by default** | Mermaid diagrams |
| **Later** | MkDocs admonitions |
| **Never, by design** | Raw HTML, remote images: nothing is fetched, nothing in the file runs |

</details>

**Rendered or source.** Switch any document to its source, with line numbers if you want them, and
choose which view opens first.<br>
**Formulas and diagrams.** LaTeX formulas, written between `$` signs or in math blocks, are drawn
natively. Mermaid diagrams are an option: turn them on and WebKit draws them, without Internet
access.

<br>

## Eight themes. Or build yours.

Choose one theme for light mode and one for dark; MDisco switches with macOS.

<p align="center">
  <img src=".github/readme/themes.png" width="100%" alt="The eight built-in themes: System (light and dark), GitHub Light, GitHub Dark, Nord, Dracula, Tokyo Night, Solarized Light and Solarized Dark.">
</p>

**Build your own.** Duplicate any theme, then change every colour, code included. The editor
measures the contrast of each colour as you go and flags what becomes hard to read. You also set
the fonts, the size, the spacing and the table style, then share the theme as a `.mdiscotheme`
file.

<p align="center">
  <img src=".github/readme/editor.png" width="880" alt="The MDisco theme editor on a copy of GitHub Dark: a list of colours with their contrast ratios (primary text 17.3:1, secondary text 6.4:1, accent 6.1:1) next to a live preview of a document.">
</p>

<br>

## Readable for more people

<img src=".github/readme/access.png" width="400" align="right" alt="A document window, Lisbon.md, with a heading, an image of the MDisco disco ball, a budget table and a Note alert.">

- **Atkinson Hyperlegible, built in.** One switch sets every theme in the typeface the Braille
  Institute designed for readers with low vision, imported themes included.
- **Increase Contrast.** MDisco follows the macOS setting, on top of any theme.
- **Your text size.** The macOS text size applies, and the Reading settings go from 90% to 150%.
- **VoiceOver.** Headings are read with their level, table cells with their column, images with
  their description.
- **Contrast checked.** The built-in themes meet WCAG AA, and the editor warns you before yours
  stops doing so.

<br clear="right">

<br>

## Reading settings

<img src=".github/readme/reading.png" width="400" align="right" alt="MDisco's Reading settings: text size, reading width, line spacing, Atkinson Hyperlegible; open documents in rendered or source, line numbers, long code lines, YAML header; LaTeX formulas on, Mermaid diagrams off.">

- **Text:** text size, reading width, line spacing, Atkinson Hyperlegible.
- **Display:** open documents rendered or as source, line numbers in source, wrap or scroll long
  code lines, show or hide the YAML header.
- **Formulas and diagrams:** LaTeX formulas on by default, Mermaid diagrams off by default.

The settings apply to the app and to Quick Look, from the next preview.

**Languages.** English and French, with German, Spanish, Italian, Japanese, Dutch, Portuguese and
Simplified Chinese in review.

<br clear="right">

<br>

## Privacy

What happens in Quick Look stays on your Mac.

| | |
|---|---|
| **Nothing in the preview goes online.** | MDisco opens no connection. The preview is allowed network access only because WebKit, which draws the optional Mermaid diagrams, won't start without it; their page blocks every address. |
| **Remote images stay remote.** | They are never loaded. The document tells you one is there instead of showing a broken image. |
| **A narrow view of your disk.** | Read-only, within your home folder. In the preview, only the document and the images in its folder or its subfolders. |
| **No account, no analytics.** | The direct download checks for updates, and you can turn that off. |
| **Your editor stays your editor.** | MDisco previews. Double-clicking a `.md` file still opens it where it always did. |
| **It checks it's really in use.** | Only one app can preview Markdown at a time. MDisco tells you when another one has taken over. |

<br>

## At a glance

| | |
|---|---|
| **Version** | 0.1, pre-release |
| **Requires** | macOS 26 Tahoe or later |
| **Price** | Free. No paid tier. |
| **Dependencies** | 3 · [swift-markdown](https://github.com/swiftlang/swift-markdown), [SwiftMath](https://github.com/mgriebling/SwiftMath), [Mermaid](https://mermaid.js.org/) |
| **Languages** | English, French, and 7 more in review |

<br>

## Feedback

Bug reports and feature requests open here with the first release. When they do, a sample `.md`
file helps most; leave anything private out of it.

<br>

---

<div align="center">

<sub>The pictures in this README are illustrations from <a href="https://mdisco.adx.cool/">mdisco.adx.cool</a>, rebuilt in HTML with the app's own labels and themes.</sub><br>
<sub>MDisco is made by <a href="https://adx.cool/">Antoine Deshoux</a>, who also makes <a href="https://hydrobar.adx.cool/">HydroBar</a>.
Atkinson Hyperlegible is by the <a href="https://www.brailleinstitute.org/freefont/">Braille Institute</a>.
macOS and Quick Look are trademarks of Apple Inc.</sub>

</div>
