[简体中文](README.md)　·　**English**　·　[日本語](README.ja.md)　｜　[0.1.23 release notes and files](RELEASE.md)

![ReadWorkshop · From a quote back to its source. An open book becomes a coastline. A beacon leads back to the word “source”.](media/cover-en.png)

# Keep the source with the quote

**ReadWorkshop** is an offline reader and Markdown editor. Read PDFs and EPUBs, annotate passages and write notes in one local library. No account, no automatic document uploads.

> The tide returns twice a day. It never leaves the same line.  
> — Coastal log · North Pier　[View the page](media/reader-en.png)

Remember the line but not the paragraph before it?

1. **Select a passage.** Drag across a line of text you can copy.
2. **Save the quote.** Choose **Add to notebook** to keep the quote and its source link together in Markdown.
3. **Go back.** In the notebook, choose **Read** and follow the source link to see the passage in context.

The link works within the same library while the annotation exists and its location can be verified. Sharing a note alone doesn't share the book.

**Windows x64 preview** · Packages will be available only when 0.1.23 is published on GitHub Releases. These builds are unsigned. Keep system protections enabled.

## Work right on the page

Right-click or press `Shift+F10` to find, edit, save or print. Select text and the menu puts copy, highlight and note actions first. Available commands depend on the document.

![Coastal log in daylight, with page commands on the right and a page number in the lower margin](media/reader-en.png)

Hover over a swatch to preview a paper color. Click to keep it. In original PDF view only the area around the page changes. Jump with `Ctrl+G`, toggle full screen with `F11` and dismiss the menu with `Esc`. For less movement, choose **Reading settings → Window transitions → Light** or **Off**.

## See the diagram as you write

Write Markdown continuously or keep the source beside its preview. Common Mermaid flowcharts render offline with straight lines and short bends. The `momaid` fence works too. Choose **Enlarge figure** for a closer look. Unsupported syntax stays in the source.

![Night view with tide observation notes on the left and the rendered flowchart on the right](media/writer-en.png)

| Documents | What to expect |
| --- | --- |
| PDF and DRM-free EPUB | Read, search available text and annotate. A plain PDF copy leaves out your new notes. Choose **Export PDF with notes** to include them. |
| Markdown and UTF-8 TXT | Read, edit and save a copy. Only eligible Markdown files with write access can be saved back to the original. |
| DOCX and XLSX | Preview text and data. Do not rely on Office layout fidelity, formula evaluation or macros. |
| PNG, JPEG and WebP | View and zoom local images. Scans may not have selectable text. |

Single-page OCR on Windows uses locally installed recognition languages. Check important numbers against the page. Editing arbitrary Chinese PDF text and lossless conversion are outside this release’s scope.

## Choose a package

> **First visit?** Try the ZIP on Windows x64. You need the Microsoft Edge WebView2 Runtime already installed. This build has no publisher signature. Check the source and [verify SHA-256](SHA256SUMS.txt). Keep system protections on.

Look for **Releases → v0.1.23 → Assets** in this repository and match the [file names](RELEASE.md). If the release or assets are missing, wait for publication. GitHub’s automatic `Source code` archives are not installers.

1. **Separate library:** Extract the entire ZIP to a new writable local folder. Run `Start-Isolated.cmd` and look for “Separate library” in the title. Keep `Library\Profile` private. Running `ReadWorkshop.exe` directly opens the regular library.
2. **Install for your user:** Pick just one MSI. `en-US`, `zh-CN` and `ja-JP` select English, Simplified Chinese or Japanese setup. Back up your library and exit the older version first. Regular installs may share a library with a previous preview.
3. **Change language:** Under **Reading settings → Interface language**, follow the system or choose 简体中文, English or 日本語. Existing titles, documents and notes stay as written. Windows controls the language of system dialog buttons.

**Android** is unsigned, cannot be installed as built and is not offered for download.

## Before saving

- **Keep the original:** Test with copies. A separate library does not prevent disk writes. `Ctrl+Shift+S` creates a new file. **Save original** writes back to Markdown; after confirmation, subsequent saves in that session can write directly. A working copy in the app is not a disk save.
- **Back up your library:** Choose **Reading settings → Export library backup**. Store the `.rwlib` outside the app folder. It contains documents and notes, not write permissions or **pending recovery batches**. Retry undo or export each pending batch before closing.
- **Share only what you mean to:** Send only the exported file you chose. Check external addresses before confirming; the system browser handles those links.

This repository provides documentation and release files, not application source. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) or `notices` in the ZIP for third-party terms.
