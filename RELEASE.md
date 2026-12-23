# ReadWorkshop 0.1.26 · Private build 01

**内部交接 / Internal handoff / 社内引き継ぎ**　·　Windows x64 + Android

## 简体中文

- **如何重建**：在全新的本地工作副本根目录执行下方命令，输出目录必须不存在。使用快照内已校验的前端包；不需要下载依赖。工具链须提前备齐，锁文件不等于已经安装依赖。不要手改生成的 JS。
- **0.1.26**　Windows 根据 GPU 性能调整自定义窗口边框和缩放动效。桌面版为界面和阅读提供未经修改的 Noto Sans SC 与 Noto Serif SC（OFL-1.1），字体不可用时回退到系统字体。重排页面的页码上移，给底部留出更多空间。
- **交付前**：在干净环境验证安装、跨语言升级、卸载与重新安装，人工验证剪贴板授权和打印。Android 需正式签名、真机与 SAF 验收。签名后须重做成品校验。没有合并或公开发布结论。
- **范围**：不含开发者工具链、私钥、书库、运行日志或外部样本。恢复测试另需受控合成样本，不能使用真实书库替代。

## English

- **Rebuild:** Run the commands from the root of a fresh local working copy with unused output paths. Use the verified bundles in the snapshot. No download is needed with the toolchain already installed. Lockfiles are not installations. Do not edit generated JS by hand.
- **0.1.26**　Windows adapts the custom frame and resize transitions to the GPU. The desktop UI and reader use unmodified Noto Sans SC and Noto Serif SC (OFL-1.1) with system font fallback. Page numbers sit higher on reflowable pages for more bottom clearance.
- **Before distribution:** Validate installation, cross-language upgrades, removal and reinstall in a clean environment. Check clipboard permission and printing manually. Android still needs release signing, a device and the Storage Access Framework (SAF). Recheck artifacts after signing. No mainline merge or public release is implied.
- **Scope:** No toolchains, private keys, libraries of books, raw logs or external fixtures. Recovery tests require separate controlled fixtures. Never substitute a real reader profile.

## 日本語

- **再ビルド**：新しい作業コピーのルートで、未使用の出力先を指定して下記コマンドを実行します。同梱の検証済みフロントエンドを使います。必要な開発環境があればダウンロードは不要です。ロックファイルだけではツールは揃いません。生成済みの JS は直接編集しないでください。
- **0.1.26**　Windows では GPU の性能に応じてウィンドウ枠とサイズ変更時の動きを調整します。デスクトップ版の操作画面と本文には、改変していない Noto Sans SC と Noto Serif SC（OFL-1.1）を同梱し、利用できない場合はシステムフォントで表示します。リフロー時はページ番号を少し上に移し、下端に余白を設けました。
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
python -B -X utf8 src/native/tools/build.py windows --shell src/web/shell --out tmp/windows-026
python -B -X utf8 src/native/tools/build.py android --shell src/web/shell --out tmp/android-026
node src/web/checks/r025-native.cjs tmp/windows-026/ReadWorkshop.exe tmp/r025-native tmp/android-026/ReadWorkshop-Android-release-unsigned.apk
```

## Inputs · 输入与读回 · 入力と検証

`src/web/shell` → `src/native/tools/build.py` → Windows `ReadWorkshop.exe` + MSI / Android `ReadWorkshop-Android-release-unsigned.apk`

`locks/poc3` → Playwright · `locks/poc4` → PDF.js · `locks/poc5` → esbuild + CodeMirror · `src/web/markdown` → Markdown

`release/INPUTS.sha256` · `release/dependencies.json` · `release/build.json` · `release/Start-Isolated.cmd`

重新打包不保证相同的安装包哈希，请逐包读回。`Start-Isolated.cmd` 需要与 `ReadWorkshop.exe` 放在同一个可写目录。  
Installer hashes may vary between builds. Inspect each new package. Place `Start-Isolated.cmd` beside `ReadWorkshop.exe` in a writable folder.  
再ビルドでインストーラーのハッシュが変わる場合があります。都度内容を検証してください。`Start-Isolated.cmd` は `ReadWorkshop.exe` と同じ書き込み可能なフォルダーに置きます。
