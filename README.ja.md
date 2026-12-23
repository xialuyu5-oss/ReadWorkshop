[简体中文](README.md) · [English](README.en.md) · **日本語**　｜　**開発者向け・非公開** · [ビルドと検証](RELEASE.md)

![ReadWorkshop 0.2.0 · 読む、注釈を付ける、書く](media/cover-ja.png)

# 端末内の本棚と、両 OS に共通の読書・執筆画面

ReadWorkshop は PDF、DRM のない EPUB・AZW3/MOBI、DOCX/XLSX 文書、抜き書き、Markdown の手帖を端末内に保存します。注釈から原文に戻るときに必要なのは、字体を変えるとずれてしまうページ番号ではなく、**同じ文書のどの一節か**という情報です。組み直し、ウィンドウの切り替え、本棚の復元でもこの対応を保ちます。

**0.2.0**　PDF メタデータ消去、ヘッダー・フッター・斜め透かし、ページ画像 ZIP 一括出力、ページへの画像挿入、複数ページ一括オフライン OCR、余白ダブルクリックによる余白カットを追加しました。DRM なし AZW3/MOBI の閲覧（DRM は厳格に拒否）、未知の OOXML 要素を保持する DOCX 段落・表セル更新、37 関数対応の複数シート XLSX 数式グリッド、Neat Reader 風のグループ整理・表紙および 1 ページ目/先頭シートのサムネイル・独立カテゴリ行・日本語ネイティブ書体スタック・3 言語ブランド名（`阅读工坊` / `ReadWorkshop` / `読書工房`）と定番カテゴリ名の自動翻訳、既定オフの自選フォルダー/`.rwsync` 差分同期と一時 LAN ブックドロップ（既定で待受ポートゼロ）、Windows `--commercial` フォント埋め込み検査・`--sign-sha1` 署名および Android `--android-keystore`（v3 署名・権限ゼロ）を備えます。

> **権限のある開発・保守担当者専用です。** 0.2.0 の独立したビルド用スナップショットです。本流への統合や公開を示すものではありません。リポジトリ、ソース一式、ビルド記録、未署名の APK は公開しないでください。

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
- **Android**：`app.readworkshop`、最小 API 28、対象 API 35、要求権限ゼロ、3 言語ランチャー名（`阅读工坊` / `ReadWorkshop` / `読書工房`）、PDF/EPUB/DOCX/XLSX/AZW3/Markdown のシステム共有・閲覧連携に対応します。既定の未署名整列 APK に加え、`--android-keystore` 指定時はインストール可能な v3 署名済み `ReadWorkshop-0.2.0-Android.apk` を出力します（Android 16 エミュレーターの機内モードで SAF 多形式取込・再起動永続化を検証済み。物理端末各社 ROM は未検証）。
- **対応範囲**：DOCX/XLSX は構造化プレビューと未知の XML 要素を保持する限定的な更新（主要 37 関数の即時再計算、未対応関数はキャッシュ値保持）であり、Office の完全な組版再現ではありません。AZW3/MOBI は DRM 保護ファイルを拒否します。同期と LAN 転送は既定で無効（外部通信ゼロ）です。

[コマンドと未検証項目](RELEASE.md) · [入力ファイルのハッシュ](release/INPUTS.sha256) · [依存関係とライセンス](release/dependencies.json) · [ビルド記録](release/build.json)
