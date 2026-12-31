![ReadWorkshop · 从一句摘录，回到原文。](media/cover-zh.png)

[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md)

# ReadWorkshop 0.2.0-r13 · Windows x64

**简体中文 · English · 日本語**　/　Windows x64 · Microsoft Edge WebView2 · OpenSSL 3.5.10 (Static HTTPS LAN Transfer)

## 简体中文

**0.2.0-r13（R13 第四次修订版）** 是经 Claude Opus 5.6 独立只读源码终审通过后离线构建的 Windows x64 修订版本，同时升级了带实时进度条的全新三语 MSI 安装界面：

- **长 PDF 分页与跨页复制**：优化后台文字重排批次调度，修复双页翻页跳页漏读与页数停顿；修复单页连续滚动及未挂载页面的正反向跨页复制缺页问题。
- **离线 OCR 校对与导出保护**：支持识别校对后直接应用至本机书库文字版（原 PDF 字节保持不变），打通复制、朗读与六种文字格式另存导出；补齐窗口缩放目标页保持、批量识别中途关闭保留已完成页及退出程序未保存草稿拦截。
- **跨页批注返回、左侧栏文件夹树与书库二级菜单**：修复混排 OCR 页与原版页跨页/跨书查看批注返回后的双页栏位、字体与页内像素位置恢复；左侧边栏在「图书分组」正下方并列展示**本地文件夹目录树**（支持一键选择本地文件夹、自动展开根目录层级、点击子文件夹筛选书架或点击文稿直接打开阅读）；书库管理保留弹出式二级菜单。
- **HTTPS 局域网传书与全新 MSI 安装界面**：Windows 临时局域网传书仅走 HTTPS（静态链接 OpenSSL `3.5.10`）；MSI 安装包采用松墨海岸与暖宣纸双栏界面，新增实时安装进度条、阶段与当前处理文件提示、已安装修复/卸载维护页及中途取消自动回滚确认。

**升级与已知限制提示：** 本安装包产品版本号仍为 `0.2.0`（支持同版本覆盖升级），安装前请先在「阅读设置」中导出 `.rwlib` 书库备份并退出旧版。批量导入或同步期间建议避免同时执行 OCR，重要校对请及时应用。Windows 包未附商业数字签名，请核对 `SHA256SUMS.txt` 并保持系统保护开启。

## English

**0.2.0-r13 (R13 Revision 4)** is the Windows x64 maintenance release built offline from the Claude Opus 5.6 final-audited source tree, paired with a redesigned trilingual MSI installer featuring a live progress bar:

- **Long-PDF Pagination & Cross-Page Copy:** Improves background PDF reflow batching, eliminates spread page-skipping and total-page stalls, and preserves intermediate text across hundreds of unmounted pages when copying in continuous scroll.
- **Offline OCR Draft & Export Safety:** Applies proofread OCR text to the local library text layer without altering original PDF bytes, enabling search, TTS, and 6-format Save-As text exports; locks target page across window resizes, keeps completed pages on mid-batch close, and warns before closing with unapplied drafts.
- **Annotation Round-Trip, Left-Sidebar Folder Tree & Popup Library Menu:** Restores spread columns, fonts, and in-page pixel positions when returning from annotations across mixed OCR/original pages; adds a collapsible **Local Folders** directory tree directly below **Groups** in the left sidebar for 1-click folder connection, shelf filtering, and file opening; retains the popup Library Management submenu.
- **HTTPS LAN Transfer & Redesigned MSI Setup UI:** Enforces HTTPS-only LAN Book Drop on Windows via statically linked OpenSSL `3.5.10`; introduces a Coastal Pine & Archival Paper split MSI installer UI with a real-time `ProgressBar`, live stage/file status, Repair/Uninstall maintenance mode, and cancel-rollback confirmation.

**Upgrade & limits:** Internal MSI product version remains `0.2.0` (`AllowSameVersionUpgrades=yes`); export a `.rwlib` backup and close ReadWorkshop before upgrading. Avoid interleaving multi-file imports or sync with active OCR editing. Windows packages are unsigned; verify hashes with `SHA256SUMS.txt`.

## 日本語

**0.2.0-r13（R13 改訂 4）** は、Claude Opus 5.6 による最終ソース審査を通過した Windows x64 向けオフラインビルドであり、リアルタイム進行状況バーを備えた新設計の 3 言語 MSI インストーラーを同梱しています。

- **長文 PDF 組版とページまたぎコピー**：バックグラウンド再組版のバッチ制御を最適化し、見開きページ飛ばしやページ集計の停滞、未描画ページをまたぐコピー時のテキスト欠落を修正しました。
- **オフライン OCR 校正保護と 6 形式書き出し**：原本 PDF を変更せずに校正結果を本棚へ適用し、検索・読み上げ・6 形式書き出しに対応。ウィンドウサイズ変更後の適用先維持、一括認識の途中終了時の完了ページ保持、終了時の未保存確認を追加しました。
- **注釈往復の位置復元・左サイドバーのフォルダーツリー・本棚サブメニュー**：OCR ページ混在文書での注釈ジャンプ往復時に見開き段・書体・ページ内位置を正確に復元。左サイドバーの「グループ」直下に**ローカルフォルダー階層ツリー**を並列表示し、ワンクリックでのフォルダー選択・絞り込み・ファイル閲覧に対応しました。
- **HTTPS 専用 LAN 転送と新 MSI セットアップ UI**：OpenSSL `3.5.10` 静的リンクによる HTTPS 専用 LAN 転送に対応。MSI インストーラーに松墨海岸イラスト・和紙カード配色、リアルタイム進行状況バー、修復/削除メンテナンス画面、中止時のロールバック確認を搭載しました。

**更新時の注意と制限**：内部製品バージョンは `0.2.0` のため、上書き更新の前に「読書設定」から `.rwlib` バックアップを書き出し、旧版を終了してください。一括取込や同期の最中は OCR 編集を避け、校正後は早めに適用してください。未署名のため `SHA256SUMS.txt` でハッシュを照合してください。

## Assets · 文件清单 · ファイル一覧

| Platform / 平台 | Package / 文件 |
| --- | --- |
| Windows x64 多语言自适应安装程序（简中 / English / 日本語） | `ReadWorkshop-0.2.0-r13-Windows-x64.msi` |
| Windows x64 独立书库便携包 / Portable ZIP | `ReadWorkshop-0.2.0-r13-Windows-x64.zip` |
| SHA-256 校验清单 / Checksums | `SHA256SUMS.txt` |
| 第三方开源许可声明 / Third-party notices | `THIRD-PARTY-NOTICES.txt` |

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ReadWorkshop-0.2.0-r13-Windows-x64.msi, .\ReadWorkshop-0.2.0-r13-Windows-x64.zip
```
