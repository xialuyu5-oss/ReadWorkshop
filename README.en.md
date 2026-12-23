[简体中文](README.md) · **English** · [日本語](README.ja.md)　|　**Private engineering** · [Build and verification](RELEASE.md)

![ReadWorkshop 0.2.0 · Read, annotate, write](media/cover-en.png)

# One local library, one reading surface across two hosts

ReadWorkshop keeps PDFs, DRM-free EPUB and AZW3/MOBI ebooks, DOCX/XLSX documents, clippings and Markdown notes on the device. When someone follows a note back to its source, the reader needs to find **the passage in the same document**, not just a page number that may have changed with the font. That distinction matters during reflow, window transitions and recovery.

**0.2.0**　Adds PDF metadata scrubbing, headers/footers/watermarks, batch page-image ZIP export, page image insertion, multi-page offline OCR, and double-click margin trim; clean-room DRM-free AZW3/MOBI reading (strictly refusing DRM), surgical unknown-XML-preserving DOCX block/cell write-back, and a multi-sheet XLSX 37-function formula grid; Neat Reader style book grouping, real ebook cover and PDF/DOCX/XLSX first-page/sheet thumbnails, dedicated multi-line category rows, native Japanese typography (`:lang(ja)`), and trilingual app/launcher branding (`阅读工坊` / `ReadWorkshop` / `読書工房`) with offline common-category translation; opt-in self-owned folder/`.rwsync` delta sync and temporary LAN Wi-Fi Book Drop (zero listening sockets by default); plus Windows `--commercial` `OS/2.fsType` font gating, optional `--sign-sha1` Authenticode signing, and Android `--android-keystore` v3 APK signing with zero-permission multi-format intent filters.

> **For authorized maintainers only.** This is a standalone 0.2.0 build snapshot. It does not indicate a mainline merge or publication. Keep this repository, source archives, build records and the unsigned APK private.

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
- **Android:** `app.readworkshop`, minimum API 28, target 35, zero requested permissions, localized launcher names (`阅读工坊` / `ReadWorkshop` / `読書工房`), and system `VIEW`/`SEND` intents for PDF/EPUB/DOCX/XLSX/AZW3/Markdown. Builds an aligned unsigned APK by default and produces an installable v3-signed `ReadWorkshop-0.2.0-Android.apk` when `--android-keystore` is supplied (verified offline on Android 16 AVD via SAF; physical OEM devices remain to be tested manually).
- **Format limits:** DOCX/XLSX provide structured previews and surgical unknown-XML-preserving write-back (37 spreadsheet functions recalculated live; unsupported formulas retain cached values), not full Office page layout fidelity. AZW3/MOBI strictly rejects DRM. Windows OCR depends on installed OS languages. Sync and LAN Book Drop are disabled by default with zero background network traffic.

[Commands and open checks](RELEASE.md) · [Input hashes](release/INPUTS.sha256) · [Dependencies and notices](release/dependencies.json) · [Build record](release/build.json)
