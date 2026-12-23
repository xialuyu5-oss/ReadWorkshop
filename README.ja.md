[简体中文](README.md) · [English](README.en.md) · **日本語**　｜　**開発者向け・非公開** · [ビルドと検証](RELEASE.md)

![ReadWorkshop 0.1.26 · 読む、注釈を付ける、書く](media/cover-ja.png)

# 端末内の本棚と、両 OS に共通の読書・執筆画面

ReadWorkshop は PDF、DRM のない EPUB、抜き書き、Markdown の手帖を端末内に保存します。注釈から原文に戻るときに必要なのは、字体を変えるとずれてしまうページ番号ではなく、**同じ文書のどの一節か**という情報です。組み直し、ウィンドウの切り替え、本棚の復元でもこの対応を保ちます。

**0.1.26**　Windows では GPU の性能に応じてウィンドウ枠とサイズ変更時の動きを調整します。デスクトップ版の操作画面と本文には、改変していない Noto Sans SC と Noto Serif SC（OFL-1.1）を同梱し、利用できない場合はシステムフォントで表示します。リフロー時はページ番号を少し上に移し、下端に余白を設けました。

> **権限のある開発・保守担当者専用です。** 0.1.26 の独立したビルド用スナップショットです。本流への統合や公開を示すものではありません。リポジトリ、ソース一式、ビルド記録、未署名の APK は公開しないでください。

![Windows の夜間表示。Markdown のソースと端末内で描画したフローチャート](media/writer-ja.png)

## 変更箇所を探す

| 作業 | 参照先 | 維持する動作 |
| --- | --- | --- |
| 操作と表示言語 | [画面](src/web/shell/desk.js) · [文言](src/web/shell/words.js) | 簡体字中国語・英語・日本語の表示、キーの案内、読み上げ用の名称を合わせて変更します。保存済みの内容は翻訳しません。 |
| 読書と図 | [リーダー](src/web/shell/reader.js) · [図の配置](src/web/markdown/flow-layout.mjs) | ページ番号は原文に重ねません。本を開く操作で本文を選択せず、プレビューで Markdown を書き換えません。 |
| 本棚と保存 | [本棚](src/web/shell/library.mjs) · [原本の更新](src/web/shell/source-save.mjs) | アプリ内の記録、別名保存、原本の更新を区別します。復元待ちの本は本棚のバックアップに含まれません。 |
| OS との連携 | [Windows](src/native/windows/desk.cpp) · [Android](src/native/android/src/DeskActivity.java) | 利用者が許可したローカルファイルだけを扱い、外部スクリプトに依存しません。 |

## 引き継ぎ

- **Windows x64**：ユーザー単位の MSI 3 言語版と本棚を分ける ZIP 版に同じ EXE を使います。表示言語はアプリで変更できます。日本語メニューでは「名前を付けて保存…」を 1 行で表示します。未署名です。
- **Android**：`app.readworkshop`、最小 API 28、対象 API 35。整列済みの APK は未署名で、インストールできません。内蔵 HTML のオフライン試験は実機やシステムのファイル選択画面での検証を代替しません。
- **対応範囲**：DOCX と XLSX は内容のプレビューです。Windows の OCR はインストール済みの認識言語に依存します。Office の完全な編集、中国語 PDF の自由な書き換え、無損失の形式変換は保証しません。

[コマンドと未検証項目](RELEASE.md) · [入力ファイルのハッシュ](release/INPUTS.sha256) · [依存関係とライセンス](release/dependencies.json) · [ビルド記録](release/build.json)
