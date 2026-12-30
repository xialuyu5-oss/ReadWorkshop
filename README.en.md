[简体中文](README.md)　·　**English**　·　[日本語](README.ja.md)　｜　[0.2.0-r13 Release Notes and Files](RELEASE.md)

![ReadWorkshop · From a quote back to its source.](media/cover-en.png)

# One local library, from a quote back to its source

**ReadWorkshop** brings PDF, DRM-free EPUB and AZW3/MOBI ebooks, DOCX/XLSX documents, annotations, and Markdown notebooks together on your device. No account required, zero background network connections by default, and no automatic uploads.

> The tide returns twice a day. It never leaves the same line.  
> — Coastal log · North Pier　[View reading desk](media/reader-en.png)

1. **Select a passage** — Drag across text on the page (or run offline OCR on scanned pages and proofread).
2. **Add to notebook** — Keep the quotation and its verifiable source anchor together in Markdown.
3. **Jump back to context** — Follow the citation link in reading view to return to the exact passage across font changes and layout reflows.

---

## What's New in 0.2.0-r13 (Windows x64)

- **Long-PDF Pagination & Cross-Page Copy Hardening:** Faster background PDF text reflow without spread page-skipping or total-page count stalls; full cross-page copy preservation across hundreds of unmounted pages in continuous scroll.
- **Offline OCR Proofreading & Draft Safety:** Apply proofread OCR text directly to your local library's text layer (keeping original PDF bytes untouched) for search, TTS, and 6-format text export; locks target page across window resizes, preserves completed pages on mid-batch cancel, and protects unsaved drafts on window close.
- **Annotation Round-Trip & Library Submenu:** Restores exact spread columns, font preferences, and in-page vertical offsets when jumping between original and OCR-enhanced pages; unifies Library Management with the popup submenu style.
- **HTTPS-Only LAN Book Drop & Single Multi-Language MSI Setup:** Windows temporary LAN transfer now enforces HTTPS via statically linked OpenSSL 3.5.10; the Windows x64 MSI installer ships as a **single multi-language auto-adaptive `.msi`** (`en-US` / `zh-CN` / `ja-JP`) featuring a Coastal Pine & Archival Paper split UI, live byte-driven progress bar, stage/filename status readout, Repair/Uninstall maintenance mode, and safe cancel-rollback confirmation.

![Night writing view: Markdown source on the left with offline flowchart preview on the right](media/writer-en.png)

## Supported Formats & Boundaries

| Format | Capabilities & Boundaries |
| --- | --- |
| **PDF** | Single/spread reading, headers/footers/watermarks, metadata scrubbing, page-image ZIP export, double-click margin trim, batch offline OCR, and annotated PDF export. |
| **EPUB · AZW3 / MOBI** | DRM-free personal files only (DRM-protected files are strictly refused); bundled/custom font reflow, cover previews, TOC navigation, and passage-accurate back-links. |
| **Markdown · UTF-8 TXT** | Distraction-free or split-pane live writing, offline Mermaid diagrams and KaTeX math, table editing, and opt-in original-file write-back with `.rw-original` backup. |
| **DOCX · XLSX** | Structured previews and surgical unknown-XML-preserving paragraph/table write-back; multi-sheet XLSX grid with live recalculation across 37 common functions. |

## Choose Your Package

> **First launch & upgrade note:** Windows packages do not carry a commercial Authenticode publisher signature yet. Keep Windows protections enabled and verify downloads against [SHA256SUMS.txt](SHA256SUMS.txt). Microsoft Edge WebView2 Runtime is required.

Download from **Releases → v0.2.0-r13 → Assets** ([full asset list](RELEASE.md)):

1. **Single Multi-Language Per-User MSI (`ReadWorkshop-0.2.0-r13-Windows-x64.msi`):** Automatically adapts setup UI language to Simplified Chinese, Japanese, or English without administrator elevation, featuring live progress feedback and Repair/Uninstall maintenance. UI language can still be switched anytime inside Reading Settings. **Back up your library (`.rwlib`) and close any running ReadWorkshop instance before upgrading from an earlier 0.2.0 build.**
2. **Separate-Library Portable ZIP:** Extract `ReadWorkshop-0.2.0-r13-Windows-x64.zip` to a writable local folder and run `Start-Isolated.cmd` (`Library\Profile` stays inside that folder). Launching `ReadWorkshop.exe` directly opens the regular user library.
3. **Android:** The zero-permission v3-signed Android 9+ APK remains available under the `v0.2.0` release.

This repository hosts public documentation, checksums, and release binaries; application source code remains private. Third-party software and font notices are provided in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and inside `notices\` in the portable ZIP.
