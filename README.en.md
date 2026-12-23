[简体中文](README.md) · **English** · [日本語](README.ja.md)　|　**Private engineering** · [Build and verification](RELEASE.md)

![ReadWorkshop 0.1.26 · Read, annotate, write](media/cover-en.png)

# One local library, one reading surface across two hosts

ReadWorkshop keeps PDFs, DRM-free EPUBs, clippings and Markdown notes on the device. When someone follows a note back to its source, the reader needs to find **the passage in the same document**, not just a page number that may have changed with the font. That distinction matters during reflow, window transitions and recovery.

**0.1.26**　Windows adapts the custom frame and resize transitions to the GPU. The desktop UI and reader use unmodified Noto Sans SC and Noto Serif SC (OFL-1.1) with system font fallback. Page numbers sit higher on reflowable pages for more bottom clearance.

> **For authorized maintainers only.** This is a standalone 0.1.26 build snapshot. It does not indicate a mainline merge or publication. Keep this repository, source archives, build records and the unsigned APK private.

![Windows night view with Markdown source beside an offline flowchart preview](media/writer-en.png)

## Where to start

| Task | Entry points | Preserve |
| --- | --- | --- |
| Interaction and locales | [Shell](src/web/shell/desk.js) · [Strings](src/web/shell/words.js) | Update Chinese, English and Japanese labels, shortcut hints and accessible names together. Leave saved content alone. |
| Reading and diagrams | [Reader](src/web/shell/reader.js) · [Flow layout](src/web/markdown/flow-layout.mjs) | Keep folios off the original content. Opening a book must not select text. Previewing a diagram must not rewrite Markdown. |
| Library and files | [Library](src/web/shell/library.mjs) · [Save original](src/web/shell/source-save.mjs) | Distinguish local drafts, copies and write-back. Full backups exclude pending recovery batches. |
| Host boundaries | [Windows](src/native/windows/desk.cpp) · [Android](src/native/android/src/DeskActivity.java) | Restrict document access to user-authorized local files. Load bundled assets without remote scripts. |

## Handoff

- **Windows x64:** Three per-user MSI locales and a separate-library ZIP share one executable. Language can change in the app. The Japanese menu now keeps “Save as” on one line. No publisher signature yet.
- **Android:** `app.readworkshop`, minimum API 28, target 35. The aligned, unsigned APK cannot be installed. An offline test of its HTML does not exercise an Android device or the system file picker.
- **Format limits:** DOCX/XLSX are content previews. Windows OCR depends on installed languages. Do not promise full Office editing, arbitrary Chinese PDF text changes or lossless conversion.

[Commands and open checks](RELEASE.md) · [Input hashes](release/INPUTS.sha256) · [Dependencies and notices](release/dependencies.json) · [Build record](release/build.json)
