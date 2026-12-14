![ReadWorkshop · 从一句摘录，回到原文。](media/cover-zh.png)

[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md)

# ReadWorkshop 0.1.23 · Windows x64

**简体中文 · English · 日本語**　/　Windows x64 · Microsoft Edge WebView2

## 简体中文

**从一句摘录，回到原文。** 选中可复制的文字，点「写入手记」。在手记的阅读视图点出处链接，即可回看上下文。原批注须仍在同一书库，位置也需能核对。

这一版把常用操作放回书页：右键或 `Shift+F10` 可以预览纸色、查找、批注、编辑、保存和打印。分页时页码放在页底留白处，双页分别编号。双击从书库打开文稿，不再把第二击当作正文选词。常用 Mermaid 流程图优先直连，切换窗口时可自动减弱动效。

**先备份再升级。** 退出旧版前，先重试撤销或单独导出待恢复批次，它们不在 `.rwlib` 完整备份里。请在「阅读设置 → 界面语言」切换语言。原版 PDF 在 Windows 上限为 256 MiB、10,000 页，复杂页面可能更早达到上限。DOCX、XLSX 以内容预览为主。

四个应用包任选一个。首次体验建议完整解压 ZIP，运行 `Start-Isolated.cmd`，不要直接打开 EXE。独立书库不能阻止写回磁盘，请使用文件副本。**Windows 未签名**，请确认来源并核对哈希；不要绕过系统保护。Android 未签名、不可直接安装，不列入附件。

## English

**From a quote back to its source.** Select a passage and choose **Add to notebook**. In reading view, follow the source link to read the surrounding text. This needs the original annotation and a verifiable location in the same library.

Right-click or press `Shift+F10` for paper previews, search, notes, editing, saving and printing. Page numbers sit in the lower margin, one per page in a spread. Double-clicking a book no longer selects text as it opens. Common Mermaid flows favor direct lines. Window transitions can ease off under load.

**Back up before upgrading.** Retry undo or export pending recovery batches separately before exiting the old version. A full `.rwlib` backup excludes them. Switch languages in **Reading settings → Interface language**. Windows PDF limits are 256 MiB and 10,000 pages; complex pages can hit other limits sooner. DOCX and XLSX are content previews.

Pick one of the four application packages. For a first look, extract the whole ZIP and run `Start-Isolated.cmd`, not the EXE. A separate library does not block disk writes. Test on copies. **Windows builds are unsigned.** Verify the source and hash; keep system protections enabled. The unsigned Android build cannot be installed as built and is not included.

## 日本語

**手帖の一節から、原文へ。** 文章を選んで「手帖に追記」を押し、手帖を「読む」に切り替えて出典を開くと、前後を読み返せます。同じ本棚に元の注釈が残り、位置を確認できる場合に限ります。

右クリックまたは `Shift+F10` で用紙の色を試したり、検索、注釈、編集、保存、印刷を行ったりできます。ページ番号は下の余白に、見開きでは左右別々に表示します。本棚でダブルクリックしても、開いた本文が誤って選択されなくなりました。一般的な Mermaid の図は直線を優先し、負荷が高いときは画面の動きを自動で抑えられます。

**更新前にバックアップをお取りください。** 復元待ちの本は `.rwlib` に含まれません。旧版を終了する前に復元を再試行するか、別途書き出してください。言語の切り替えは「読書設定 → 表示言語」から。Windows での PDF の上限は 256 MiB、10,000 ページです。複雑なページではこれより小さくても開けない場合があります。DOCX と XLSX は内容のプレビューが中心です。

アプリは四つのうち一つを選んでください。初めての方は ZIP 全体を展開し、EXE ではなく `Start-Isolated.cmd` を開きます。本棚を分けても原本に書き込めるため、コピーでお試しください。**Windows 版は未署名です。** 入手元とハッシュを確認し、OS の保護機能は無効にしないでください。Android 版は未署名でそのままではインストールできないため、配布対象外です。

## Assets · 文件清单 · ファイル一覧

| Windows x64 | v0.1.23 |
| --- | --- |
| 独立书库 / Separate library / 独立した本棚 | `ReadWorkshop-0.1.23-Windows-x64.zip` |
| 简体中文 MSI | `ReadWorkshop-0.1.23-Windows-x64-zh-CN.msi` |
| English MSI | `ReadWorkshop-0.1.23-Windows-x64-en-US.msi` |
| 日本語 MSI | `ReadWorkshop-0.1.23-Windows-x64-ja-JP.msi` |
| 校验值 / Checksums / ハッシュ値 | `SHA256SUMS.txt` |
| 第三方许可 / Third-party notices / ライセンス | `THIRD-PARTY-NOTICES.txt` |

## SHA-256 · PowerShell

在下载目录中运行，逐位对照对应文件的校验值。哈希不代表发布者身份。  
Run in your download folder. Match the full hash for your file; it does not authenticate the publisher.  
ダウンロード先で実行し、該当ファイルのハッシュ全体を照合します。発行元の証明にはなりません。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ReadWorkshop-0.1.23-Windows-x64.zip
```

MSI：把 ZIP 名替换为所选文件名。 / Substitute the chosen MSI name. / 選んだ MSI のファイル名に置き換えてください。
