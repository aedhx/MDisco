<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/mark-dark.svg">
  <img src=".github/readme/mark.svg" width="104" alt="">
</picture>

<h1>MDisco</h1>

**Markdown, rendered in Quick Look.**<br>
Select a `.md` file in the Finder, press <kbd>space</kbd>, and read it formatted.

<a href="https://github.com/aedhx/MDisco/releases/latest"><img src=".github/readme/download.png" height="52" alt="Download for macOS"></a>

<sub>Free · macOS 26 Tahoe or later · Apple silicon and Intel</sub>

[Website](https://mdisco.adx.cool/) · [Changelog](https://mdisco.adx.cool/changelog/) · [Support](https://mdisco.adx.cool/support/) · [En français](https://mdisco.adx.cool/fr/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/quicklook-dark.png">
  <img src=".github/readme/quicklook-light.png" width="840" alt="A Markdown file shown by MDisco: a heading, formatted text with links, a Swift code block in colour, and Note and Important alerts.">
</picture>

</div>

Out of the box, macOS shows a Markdown file as plain text, with its pound signs, asterisks and
pipes. MDisco is a small app that adds a real preview, and keeps the gesture you already know.

Most previewers turn your file into a web page and open a hidden browser to show it. MDisco has
macOS draw the text directly, so nothing in your file can run.

## Install

1. [Download MDisco](https://github.com/aedhx/MDisco/releases/latest), open the disk image and drag the app to **Applications**.
2. Open MDisco once.
3. Select a Markdown file in the Finder and press <kbd>space</kbd>.

If you see another preview, choose **Help › Check Quick Look…** in MDisco. It tells you what to do.

## Read it in a window

Open a document in MDisco, or click a link to another `.md` file in Quick Look. You get a reading
window with a table of contents, search, and the source one click away.

<p align="center">
  <img src=".github/readme/reader.png" width="840" alt="A MDisco reading window with its table of contents open over the document.">
</p>

Select across paragraphs, tables and code, then copy: you can paste rich text, HTML or the original
Markdown. Export to a paginated PDF or a single HTML file from the window, from a right-click in the
Finder, or with the Shortcuts app.

## What it renders

| In your document | In MDisco |
|---|---|
| **Text** | CommonMark and GitHub Flavored Markdown: tables, task lists, strikethrough, footnotes, highlights, subscript and superscript, emoji |
| **Callouts** | GitHub alerts, plus the callouts of Obsidian, MkDocs, Docusaurus and VitePress |
| **Code** | Syntax colours for about twenty languages |
| **Formulas** | LaTeX, drawn natively |
| **Diagrams** | Mermaid, as an option, drawn offline by WebKit |
| **Images** | Local images, SVG included |
| **Links** | Between documents, wikilinks included |
| **Front matter** | YAML, folded at the top of the document |
| **Left out on purpose** | Raw HTML and remote images. The document says where they were |

<p align="center">
  <img src=".github/readme/math.png" width="840" alt="A Mermaid diagram with three linked boxes, then LaTeX formulas, in the same document.">
</p>

<details>
<summary><b>File types</b></summary>
<br>

`.md`, `.markdown`, `.mdown`, `.mkd`, `.mdtext`, `.mdx`, `.qmd`, `.rmd`, `.mdc`, and TextBundle packages.

</details>

## Eight themes, or your own

Pick one theme for light mode and one for dark. MDisco switches with macOS.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/themes-dark.png">
    <img src=".github/readme/themes-light.png" width="668" alt="The eight built-in themes, each shown as a disco ball in its own colours: System, GitHub Light, GitHub Dark, Nord, Dracula, Tokyo Night, Solarized Light and Solarized Dark.">
  </picture>
</p>

To make yours, start from any theme and change its colours, code included. The editor measures the
contrast of the text as you go.

<p align="center">
  <img src=".github/readme/theme-editor.png" width="840" alt="The theme editor on a copy of GitHub Dark: the list of colours with their contrast ratios on the left, a live preview of the document on the right.">
</p>

## Readable for more people

- **Atkinson Hyperlegible** is built in. One switch applies it to every theme.
- **Text size and line spacing** are yours to set, in the app and in Quick Look.
- **VoiceOver** reads headings with their level and table cells with their column.
- **Increase Contrast and Reduce Motion** are followed, on top of any theme.

## Private by design

Your documents never leave your Mac. There is no account and no analytics in the app, remote images
are never loaded, and MDisco never changes your files. It goes online for one thing: checking for
updates, which you can turn off. [Read the privacy page](https://mdisco.adx.cool/privacy/).

## Feedback and support

Found a bug, or a document that looks wrong? [Open an issue](https://github.com/aedhx/MDisco/issues/new).
A small sample `.md` file helps most; leave anything private out of it.

MDisco is free. If it's useful to you, you can [support its development on Ko-fi](https://ko-fi.com/antoinedx).

<br>

<p align="center">
  <sub>Made by <a href="https://adx.cool/">Antoine Deshoux</a>, who also makes <a href="https://hydrobar.adx.cool/">HydroBar</a>.</sub><br>
  <sub>Built with <a href="https://github.com/swiftlang/swift-markdown">swift-markdown</a>, <a href="https://github.com/mgriebling/SwiftMath">SwiftMath</a>, <a href="https://mermaid.js.org/">Mermaid</a> and <a href="https://sparkle-project.org/">Sparkle</a>. Atkinson Hyperlegible is by the <a href="https://www.brailleinstitute.org/freefont/">Braille Institute</a>.</sub><br>
  <sub>This repository hosts the downloads and the issues, not the source code.</sub>
</p>
