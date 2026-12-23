# ReadWorkshop 0.2.0 · Private build 01

**内部交接 / Internal handoff / 社内引き継ぎ**　·　Windows x64 + Android

## 简体中文

- **如何重建**：在全新的本地工作副本根目录执行下方命令，输出目录必须不存在。使用快照内已校验的前端包；不需要下载依赖。工具链须提前备齐，锁文件不等于已经安装依赖。不要手改生成的 JS。
- **0.2.0**　落地 `v0.2a` PDF 专业工具箱（元数据清理、页眉页脚与水印、页面图片 ZIP、插图、多流 `Tj/TJ` 改字、多页批量离线 OCR）、`v0.2b` 格式扩展（无 DRM AZW3/MOBI 阅读、DOCX 保未知 XML 写回、XLSX 多工作表 37 函数实时重算网格）、`v0.2c` 双击切白边与四要素自选增量同步/临时局域网传书，书架 Neat Reader 分组、首页/封面缩略图、独立全宽分类行、原生日语字体栈与三语品牌/分类名联动，以及 `2.1` `--commercial` `OS/2.fsType` 字体门禁、`2.2` WebView2 零外联加固、`1.3` 可选 Authenticode 签名/LaTeX AST 证明与 `1.2` Android `apksigner` v3 签名及 Android 16 SAF 实包验收。
- **交付前**：在干净环境验证安装、跨语言升级、卸载与重新安装，人工验证剪贴板授权和打印。Android 需正式签名、真机与 SAF 验收。签名后须重做成品校验。没有合并或公开发布结论。
- **范围**：不含开发者工具链、私钥、书库、运行日志或外部样本。恢复测试另需受控合成样本，不能使用真实书库替代。

## English

- **Rebuild:** Run the commands from the root of a fresh local working copy with unused output paths. Use the verified bundles in the snapshot. No download is needed with the toolchain already installed. Lockfiles are not installations. Do not edit generated JS by hand.
- **0.2.0**　Delivers `v0.2a` PDF Pro tools (metadata scrubber, headers/footers/watermarks, page-image ZIP, image insertion, multi-stream `Tj/TJ` line edit, multi-page offline OCR), `v0.2b` clean-room DRM-free AZW3/MOBI + surgical DOCX/XLSX 37-function formula editing, `v0.2c` double-click margin trim + opt-in BYOS delta sync & temporary LAN Book Drop, Neat Reader grouping with cover/first-page previews, multi-line category rows, native Japanese fonts & trilingual brand/category localization, `2.1` `--commercial` `OS/2.fsType` font gate, `2.2` zero-network WebView2 flags, `1.3` optional Authenticode signing & LaTeX AST proof, and `1.2` Android `apksigner` v3 signing + Android 16 SAF verification.
- **Before distribution:** Validate installation, cross-language upgrades, removal and reinstall in a clean environment. Check clipboard permission and printing manually. Android still needs release signing, a device and the Storage Access Framework (SAF). Recheck artifacts after signing. No mainline merge or public release is implied.
- **Scope:** No toolchains, private keys, libraries of books, raw logs or external fixtures. Recovery tests require separate controlled fixtures. Never substitute a real reader profile.

## 日本語

- **再ビルド**：新しい作業コピーのルートで、未使用の出力先を指定して下記コマンドを実行します。同梱の検証済みフロントエンドを使います。必要な開発環境があればダウンロードは不要です。ロックファイルだけではツールは揃いません。生成済みの JS は直接編集しないでください。
- **0.2.0**　`v0.2a` PDF ツール（メタデータ消去、ヘッダー・透かし、画像 ZIP、画像挿入、複数ストリーム `Tj/TJ` 置換、一括オフライン OCR）、`v0.2b` DRM なし AZW3/MOBI 閲覧と DOCX/XLSX（37 関数）限定更新、`v0.2c` 余白カットおよび自選差分同期・一時 LAN 転送、グループ整理・表紙/先頭ページプレビュー・独立カテゴリ行・日本語ネイティブ書体・3 言語ブランド/カテゴリ翻訳、`2.1` `--commercial` フォント埋め込み検査、`2.2` 通信ゼロ設定、`1.3` 署名オプションと LaTeX 検証、および `1.2` Android v3 署名と Android 16 SAF 検証を含みます。
- **配布前**：クリーン環境でインストール、言語をまたぐ更新、削除、再インストールを確認します。クリップボードの許可と印刷は手動で、Android は正式署名後に実機と SAF で検証してください。署名後はファイルの再検証が必要です。本流への統合や公開を示すものではありません。
- **対象外**：開発環境、秘密鍵、本棚データ、生ログ、外部の試験資料は含めません。復元試験には別途管理された検証用データが必要です。利用者の本棚を使わないでください。

## Tools · 工具链 · 開発環境

| Target | Prerequisites |
| --- | --- |
| Checks | Node.js 24, Python 3.11 |
| Windows x64 | MSVC x64, Windows SDK, WiX 3.14, WebView2 SDK `1.0.2792.45` (`RW_WIX`, `RW_WEBVIEW2_SDK`) |
| Android | JDK 17, Android SDK 35, Build Tools `36.0.0` (`JAVA_HOME`, `ANDROID_HOME`) |

```powershell
node --test src/web/checks/release-i18n.cjs
node --test --test-isolation=none src/web/checks/ui1.mjs src/web/checks/ui2.mjs src/web/checks/flow-routing.mjs
node src/web/checks/r025-epub.cjs tmp/r025-epub
node src/web/checks/r025-markdown.cjs tmp/r025-markdown
node src/web/checks/r025-export-project.cjs tmp/r025-export-project
node src/web/checks/r020a-pdf.cjs tmp/r020a-pdf src/web/shell
node src/web/checks/r020b-formats.cjs tmp/r020b-formats src/web/shell
python -B -X utf8 src/native/tools/build.py windows --shell src/web/shell --out tmp/windows-020
python -B -X utf8 src/native/tools/build.py android --shell src/web/shell --out tmp/android-020
node src/web/checks/r020c-native.cjs tmp/windows-020/ReadWorkshop.exe tmp/r020c-native
node src/web/checks/r025-native.cjs tmp/windows-020/ReadWorkshop.exe tmp/r025-native tmp/android-020/ReadWorkshop-Android-release-unsigned.apk
```

## Inputs · 输入与读回 · 入力と検証

`src/web/shell` → `src/native/tools/build.py` → Windows `ReadWorkshop.exe` + MSI / Android `ReadWorkshop-Android-release-unsigned.apk`

`locks/poc3` → Playwright · `locks/poc4` → PDF.js · `locks/poc5` → esbuild + CodeMirror · `src/web/markdown` → Markdown

`release/INPUTS.sha256` · `release/dependencies.json` · `release/build.json` · `release/Start-Isolated.cmd`

重新打包不保证相同的安装包哈希，请逐包读回。`Start-Isolated.cmd` 需要与 `ReadWorkshop.exe` 放在同一个可写目录。  
Installer hashes may vary between builds. Inspect each new package. Place `Start-Isolated.cmd` beside `ReadWorkshop.exe` in a writable folder.  
再ビルドでインストーラーのハッシュが変わる場合があります。都度内容を検証してください。`Start-Isolated.cmd` は `ReadWorkshop.exe` と同じ書き込み可能なフォルダーに置きます。
