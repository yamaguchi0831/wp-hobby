# 作業ログ

## 2026-10-07 更新担当者向けマニュアル草案を作成

- 状態: 完了
- 実施内容: テーマREADME、ACFエクスポート、独自ブロック、主要テンプレート、CSV更新機能、問い合わせフォーム設定を確認し、非技術者向けに管理画面での更新場所、表示条件、並び順、オリジナルブロックの使い方を整理した運用マニュアルを作成した。
- 主な変更ファイル: `docs/UPDATE-MANUAL.md`、`WORK-LOG.md`
- 未完了事項: 実際のWordPress管理画面のメニュー名・入力画面と照合したスクリーンショット付き手順化。
- 次回の着手点: 管理画面を見ながら、各投稿タイプの作成手順と画像付きの操作説明を追記する。

## 2026-09-24 モバイル用ハンバーガーメニューの操作モックアップを作成

- 状態: 確認用モックアップ作成
- 実施内容: テーマ本体には変更を加えず、モバイル用ヘッダー、無料査定CTA、ハンバーガーボタン、右側ドロワーメニューの操作モックアップを作成した。指定された「買取方法」「買取品目一覧」「コラム」「よくある質問」「会社概要」を配置し、開閉、背景クリック、閉じるボタン、Escキー、メニュー選択の動作を実装した。
- 主な変更ファイル: `test/header-mobile-menu-mock.html`、`WORK-LOG.md`
- 未完了事項: ユーザーによるモックアップのデザイン・導線の確認。本体テーマへの実装。
- 次回の着手点: 承認後、`header.php`、共通CSS、共通JavaScriptへWordPressメニューを用いた実装として反映する。

## 2026-09-03 最近の買取実績カード画像を全体表示へ変更

- 状態: 完了
- 実施内容: 最近の買取実績セクションで使う共通カードのサムネイルを、アスペクト比を維持したまま4:3の画像エリア内へ最大サイズで収める表示へ変更。`object-fit: cover` によるトリミングを廃止し、画像エリアの背景を #f3f3f3 に設定した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/tokens.css`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、縦長・横長の買取実績画像を含むカード表示確認。
- 次回の着手点: 最近の買取実績セクションで画像全体が見えることをPC・モバイルで確認する。

## 2026-09-03 コラム詳細のジャンルリンクカード画像を全体表示へ変更

- 状態: 完了
- 実施内容: コラム詳細下部の「◯◯をまとめて高価買取」ジャンルリンクカードで、画像エリアを4:3に固定し、サムネイルをアスペクト比を維持したまま最大サイズで収める表示へ変更。`object-fit: cover` によるトリミングを廃止し、横組み時の画像エリアはカード高の中央へ揃える。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、縦長・横長のジャンル画像を含む表示確認。
- 次回の着手点: コラム詳細ページをPC・モバイルで確認し、画像エリア内でサムネイル全体が見えることを確認する。

## 2026-08-04 ヘッダー・フッターロゴのテキストを固定化

- 状態: 完了
- 実施内容: 共通ロゴのサービス名とサブテキストを、WordPressのサイトタイトル・キャッチフレーズ設定ではなく「売買コムズ」「hobbyベース」の固定文言へ変更。カスタムロゴ設定による差し替えも使用せず、ヘッダーとフッターで同じロゴ表示を維持する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/template-functions.php`、`WORK-LOG.md`
- 未完了事項: WordPress実画面でヘッダー・フッターのロゴ表示確認。
- 次回の着手点: サイトタイトル・キャッチフレーズやカスタムロゴを変更しても、ロゴの表示文言が変わらないことを確認する。

## 2026-08-04 お問い合わせフォームの管理メニュー名を短縮

- 状態: 完了
- 実施内容: 管理画面のトップレベルメニュー表記を「お問い合わせフォーム」から「問合せフォーム」へ変更。設定画面のページタイトルは従来表記を維持した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面でのメニュー表記確認。
- 次回の着手点: 管理画面を再読み込みし、外観の直前に「問合せフォーム」と表示されることを確認する。

## 2026-08-04 purchase-price CSVからの新規作成に対応

- 状態: 実装完了（WordPress実機での新規作成確認は未実施）
- 実施内容: `post_id` が空欄のCSV行を新規 `purchase-price` として公開作成できるよう拡張。タイトルと既存genreを必須とし、同名投稿、CSV内の新規タイトル重複、存在しないgenreを検証。確認画面で新規／更新を区別し、新規作成失敗時は同じ処理内で作成済みの投稿を取り消す。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/purchase-price-csv.php`、`theme/buybuycoms-hobby/README.md`、`WORK-LOG.md`
- 未完了事項: 新規1件・複数件、既存更新との混在、複数genre、同名タイトル、存在しないgenre、作成失敗時の実環境確認。
- 次回の着手点: DBバックアップ後、post_id空欄のテスト行を追加したCSVを検証・確定し、投稿、genre、ACF値、公開画面を確認する。

## 2026-08-04 purchase-price CSVへgenre列を追加

- 状態: 実装完了（WordPress実機でのCSV確認は未実施）
- 実施内容: CSVダウンロード、アップロード検証、確認表へ `genre` 列を追加。複数ジャンルは名前を安定順に並べて ` | ` で区切る。genreは参照・照合項目とし、CSVからは更新せず、投稿ID・タイトルと同様にDBとの不一致を検出する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/purchase-price-csv.php`、`WORK-LOG.md`
- 未完了事項: ジャンルなし・単一・複数ジャンルのCSV出力と再アップロード確認。
- 次回の着手点: 管理画面から新形式CSVを再ダウンロードし、genre列を変更せずに検証・更新できることを確認する。

## 2026-08-04 purchase-priceのCSV一括更新機能を実装

- 状態: 実装完了（WordPress実機での入出力確認は未実施）
- 実施内容: 管理画面に「買取価格CSV」を追加し、`purchase-price` の投稿ID、タイトル、genre、買取強化フラグ、最小価格、最大価格をUTF-8 BOM付きCSVで出力可能化。アップロード時は投稿ID・タイトル・genre・投稿タイプ・重複・列・フラグ・価格範囲・最小最大の整合性を全件検証し、確認後に3つのカスタムフィールドだけを一括更新する二段階処理を実装。エラーが1件でもあればDBへ反映しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/purchase-price-csv.php`、`theme/buybuycoms-hobby/functions.php`、`WORK-LOG.md`
- 未完了事項: WordPress実環境でのCSVダウンロード、Excel編集、UTF-8／Excel由来CSVのアップロード、エラー表示、確定更新、ACF画面への反映確認。CSVからの新規作成は今回の対象外。
- 次回の着手点: バックアップ取得後、正常CSVと価格範囲外・ID不一致・タイトル不一致・重複ID・最小最大逆転の各CSVで検証する。

## 2026-08-04 お問い合わせメールを項目別タグへ対応

- 状態: 実装完了（WordPress実機でのメール表示確認は未実施）
- 実施内容: `[details]` にまとめていた買取方法別の入力値を、数量、段ボール準備、S〜LLサイズ、希望日時の個別メールタグとして利用可能化。CF7風のメールタグ一覧を管理画面へ表示し、既定の管理者宛本文を「見出し：値」形式へ変更。既存の旧タグと `[details]` は互換性のため維持した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: 宅配・出張・持込それぞれのテスト送信と、空の任意項目を含むメール表示の確認。
- 次回の着手点: 管理画面でタグ一覧と本文保存を確認後、3種類の買取方法で管理者宛・入力者宛メールを確認する。

## 2026-08-04 お問い合わせフォーム設定を独立メニューへ移動

- 状態: 完了
- 実施内容: 管理画面の「外観」配下にあった「お問い合わせフォーム」をトップレベルメニューへ変更し、「外観」の直前に表示される位置へ移動。既存の権限、設定画面、保存処理は維持した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面でメニュー位置、アイコン、設定保存を実画面確認する。
- 次回の着手点: 管理者権限で「お問い合わせフォーム」が「外観」の1つ上に表示され、既存設定を保存できることを確認する。

## 2026-08-04 現状に合わせて進捗資料を更新

- 状態: 完了
- 実施内容: 7月31日時点で止まっていたテーマREADMEと進捗資料を、買取実績・価格表・ジャンルフィルター・お問い合わせ送信機能の実装状況へ同期。完了チェックリストの検証日と備考も更新し、実装済み項目と実環境での確認待ちを区別した。
- 主な変更ファイル: `theme/buybuycoms-hobby/README.md`、`theme/buybuycoms-hobby/PHASE-1-STATUS.md`、`THEME-COMPLETION-CHECKLIST.md`、`WORK-LOG.md`
- 未完了事項: WordPress実環境での境界値、SMTPメール配送、PC・モバイル、複数ブラウザ、公開前確認。
- 次回の着手点: `THEME-COMPLETION-CHECKLIST.md` に沿ってLocal実画面の未確認項目を消化する。

日をまたぐ作業をスムーズに再開するため、各作業の終了時に要点だけを記録します。
細かな変更履歴はGitに任せ、このログには判断内容、進捗、未完了事項、次の着手点を残します。

## 2026-07-31 お客様の声セクションの空状態対応

- 状態: 完了
- 実施内容: お客様の声の共通パーツを先にレンダリングし、該当する `review` 投稿が0件の場合は見出しや余白を含むセクション全体を出力しないよう変更。トップ、買取方法、ジャンル一覧、買取実績一覧、買取実績詳細へ適用し、対応済みのジャンルページと挙動を統一。
- 主な変更ファイル: `theme/buybuycoms-hobby/front-page.php`、`theme/buybuycoms-hobby/page-flow.php`、`theme/buybuycoms-hobby/page-genre-list.php`、`theme/buybuycoms-hobby/archive-purchase-record.php`、`theme/buybuycoms-hobby/single-purchase-record.php`
- 未完了事項: WordPress実画面でレビュー0件・1件以上、ジャンル一致・不一致の各状態を確認。
- 次回の着手点: 全レビュー非公開時と、詳細ページのジャンルに一致するレビューがない状態で、`#reviews` セクションがHTMLへ出力されないことを確認する。

## 記録形式

```md
## YYYY-MM-DD：作業名

- 状態：完了／作業中／保留
- 実施：行ったこと
- 変更：主な変更ファイル（変更がない場合は「なし」）
- 未完了：残っていること（ない場合は「なし」）
- 次回：次に着手すること
```

## 2026-07-31：作業ログ運用の開始

- 状態：完了
- 実施：今後の作業ごとに簡単な進捗記録を残す方針を決定
- 変更：`WORK-LOG.md`、`AGENTS.md`
- 未完了：なし
- 次回：次の実作業終了時に、その進捗と再開地点を追記する

## 2026-07-31：取り扱い品目カードのDB接続

- 状態：完了
- 実施：`genre` の全タームを取得し、画像 `genre-thumb`、ターム名、説明文 `genre-excerpt` からカードを動的生成
- 変更：`template-parts/common/genre-table.php`、`asset/css/component.css`
- 未完了：実際のWordPress環境におけるタームデータと表示の確認
- 次回：TOPでカード数、画像、リンク、未設定項目の表示を確認する

## 2026-07-31：TOP買取実績カードのDB接続

- 状態：完了
- 実施：`purchase-record` の最新8件を取得し、画像、タイトル、説明、買取日・エリア、下限・上限金額をカードへ接続
- 変更：`template-parts/front/purchase-records.php`、`front-page.php`、`asset/css/component.css`
- 未完了：実際のWordPress環境における投稿データと表示の確認
- 次回：TOPで8件表示、画像、詳細リンク、金額未入力時の `ASK` 表示を確認する

## 2026-07-31：TOP買取実績カードの詳細リンク追加

- 状態：完了
- 実施：買取実績カードの画像とタイトルから各 `purchase-record` 詳細ページへ移動できるように設定
- 変更：`template-parts/front/purchase-records.php`、`asset/css/component.css`
- 未完了：実際のWordPress環境におけるリンク動作の確認
- 次回：TOPで画像・タイトルの両方から正しい詳細ページへ移動できるか確認する

## 2026-07-31：お知らせ一覧のDB接続

- 状態：完了
- 実施：通常投稿のメインクエリを使い、公開日、カテゴリー、タイトル、詳細リンク、ページネーション、0件表示を動的化
- 変更：`home.php`、`asset/css/page-static.css`
- 未完了：WordPressの投稿ページ設定後に一覧・ページ送りを確認
- 次回：`info` を投稿ページに指定し、投稿件数と2ページ目以降の表示を確認する

## 2026-07-31：お知らせ詳細のDB接続

- 状態：完了
- 実施：通常投稿のタイトル、公開日、カテゴリー、本文、アイキャッチ画像を詳細テンプレートへ接続
- 変更：`single.php`
- 未完了：WordPress環境で本文ブロックとアイキャッチ有無の表示確認
- 次回：画像あり・なしの投稿を開き、本文、パンくず、一覧へ戻るリンクを確認する

## 2026-07-31：ヘッダーメニューへコラムを追加

- 状態：完了
- 実施：「カテゴリー一覧」と「よくある質問」の間に、`column` 投稿タイプのアーカイブへ移動する「コラム」を追加
- 変更：`inc/template-functions.php`、`components/header.html`
- 未完了：管理画面で独自メニューを割り当てている場合は、そのメニューにも同項目の追加が必要
- 次回：ヘッダーの表示順とコラム一覧への遷移をWordPress環境で確認する

## 2026-07-31：コラム一覧と新着記事のDB接続

- 状態：完了
- 実施：`column` の一覧をメインクエリへ接続し、1ページ10件、ページネーション、最新3件の新着記事、0件表示を実装
- 変更：`archive-column.php`、`inc/template-functions.php`、`asset/css/page-static.css`
- 未完了：WordPress環境で11件以上のページ送りと新着記事の表示確認
- 次回：アイキャッチ有無、genreラベル、抜粋、2ページ目、新着記事リンクを確認する

## 2026-07-31：コラム用no-image画像の生成と設定

- 状態：完了
- 実施：サイト配色に合わせたホビー系の汎用画像を生成し、コラム一覧・新着記事のアイキャッチ未設定時に表示
- 変更：`images/no-image-column.png`、`archive-column.php`、`asset/css/page-static.css`
- 未完了：WordPress環境で画像の表示サイズと読み込みを確認
- 次回：アイキャッチ未設定の記事を一覧と新着記事で確認する

## 2026-07-31：一般的なno-image画像を生成

- 状態：完了
- 実施：参考画像の簡潔さを踏まえ、一般的な画像アイコンと「NO IMAGE」表記によるオリジナル素材を生成して800×600pxへ調整
- 変更：`images/no-image-column.png`、`archive-column.php`、`asset/css/page-static.css`
- 未完了：WordPress環境で一覧・新着記事の表示確認
- 次回：画像全体が切れずに表示されているか確認する

## 2026-07-31：コラムのカテゴリ・タグブロックをDB接続

- 状態：完了
- 実施：公開済み`column`投稿に紐づく`genre`と`column-tag`のみを取得し、各タームアーカイブへのリンクを表示
- 変更：`archive-column.php`
- 未完了：WordPress環境でタームリンクと絞り込み先の表示確認
- 次回：記事あり・なしのタームを用意し、ブロックの表示条件とリンク先を確認する

## 2026-07-31：コラム人気記事を手動選定方式へ変更

- 状態：完了
- 実施：既存ACFの`column-featured`が有効な公開記事を、`column-featured-order`の数値が小さい順に最大3件表示
- 変更：`archive-column.php`
- 未完了：WordPress環境でACFの保存値と表示順を確認
- 次回：対象0件でボックス全体が非表示になり、対象記事が指定順で表示されることを確認する

## 2026-07-31：コラム一覧カードの抜粋を接続

- 状態：完了
- 実施：各カードの説明文を`column`投稿のWordPress標準「抜粋」へ接続し、未入力時は説明文要素を非表示
- 変更：`archive-column.php`
- 未完了：WordPress環境で抜粋入力済み・未入力の記事表示を確認
- 次回：一覧カードに管理画面の抜粋だけが表示され、本文から自動生成されないことを確認する

## 2026-07-31：コラム詳細ページとgenreリンクカードをDB接続

- 状態：完了
- 実施：`column`のタイトル、所属`genre`、アイキャッチ、本文、更新日を詳細ページへ接続。本文下カードを先頭の所属`genre`のアーカイブ、ターム名、`genre-text-for-card`へ接続
- 変更：`single-column.php`、`template-parts/content/blog-card.php`
- 未完了：WordPress環境で記事本文、アイキャッチ有無、複数genre、ACFタームフィールドの表示確認
- 次回：genre設定あり・なしの記事で、詳細表示とリンクカードの表示条件・リンク先を確認する

## 2026-07-31：コラム詳細の関連記事をDB接続

- 状態：完了
- 実施：表示中の記事を除外し、同じ`genre`に属する公開コラムをランダムで最大3件表示。対象0件では関連記事セクション全体を非表示
- 変更：`single-column.php`、`asset/css/page-static.css`
- 未完了：WordPress環境で同一genreの記事数別表示とランダム取得を確認
- 次回：関連記事0～3件、複数genre、アイキャッチ未設定の記事で表示とリンク先を確認する

## 2026-07-31：コラムサイドバーを共通パーツ化

- 状態：完了
- 実施：新着記事、ACF選定の人気記事、記事が存在する`genre`、`column-tag`を取得するサイドバーを共通化し、コラム一覧・詳細の両方で使用
- 変更：`template-parts/column/sidebar.php`、`archive-column.php`、`single-column.php`、`asset/css/page-static.css`
- 確認：ローカルWordPressの一覧・詳細で新着、人気、カテゴリ、タグと各リンクを確認。詳細ページの関連記事2件とコンソールエラーなしも確認
- 未完了：対象データ0件時の各ブロック非表示とモバイル表示の確認
- 次回：空データとアイキャッチ未設定の記事を用意し、非表示条件とno-image表示を確認する

## 2026-07-31：進捗資料と完了チェックリストを更新

- 状態：完了
- 実施：通常投稿・コラムのDB接続状況とLocal確認結果を進捗資料へ反映し、リポジトリ上で確認できたテーマ基盤、必須フック、静的HTML移植、テンプレート、enqueue関連の完了項目をチェック
- 変更：`theme/buybuycoms-hobby/PHASE-1-STATUS.md`、`theme/buybuycoms-hobby/README.md`、`THEME-COMPLETION-CHECKLIST.md`、`WORK-LOG.md`
- 未完了：CPT・タクソノミー・ACFの登録主体と運用資料、空データ・画像未設定・ページネーション・モバイル・WP_DEBUG・複数ブラウザ・公開前検証
- 次回：Localで境界値とモバイル表示を確認し、検証結果に対応するチェック項目を更新する

## 2026-07-31：TOP買取実績カードの価格表示を単一金額へ変更

- 状態：完了
- 実施：価格データを`item-min-price`・`item-max-price`の範囲表示から`item-price`の単一金額へ切り替え、数値を桁区切り付きの「XX円」で中央表示。未入力時は価格要素を非表示
- 変更：`template-parts/front/purchase-records.php`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了：Localで`item-price`入力済み・未入力の表示とカード幅ごとの中央揃えを確認
- 次回：数値入力時の「XX円」、未入力時の価格非表示、PC・モバイルの中央揃えを確認する

## 2026-07-31：買取実績詳細のメイン画像をDB接続

- 状態：完了
- 実施：詳細ページの固定プレースホルダー画像を`purchase-record`の`item-image`へ接続し、ACFの画像配列・添付ID・URL形式に対応。未入力時は空の画像枠を表示
- 変更：`single-purchase-record.php`、`asset/css/page-static.css`、`WORK-LOG.md`
- 未完了：Localで画像の各返り値形式、代替テキスト、未入力時、PC・モバイルの表示を確認
- 次回：実データの`item-image`を設定し、画像比率と未入力時のレイアウトを確認する

## 2026-07-31：買取実績詳細の主要情報をDB接続

- 状態：完了
- 実施：詳細ページのタイトルを投稿タイトル、タイトル下を`genre`ターム、金額を`item-price`、スタッフコメントを投稿内容へ接続。元の「MG」ラベル位置には、紐づく`genre`のうち親を持つ小カテゴリをすべて個別表示。複数genreは読点区切り、金額・投稿内容の未入力時は対応する表示を非表示
- 変更：`single-purchase-record.php`、`asset/css/page-static.css`、`WORK-LOG.md`
- 未完了：Localで親・子genre、複数の小カテゴリ、金額・本文の入力有無、本文ブロックの表示を確認
- 次回：実データでタイトル、親・子genre、小カテゴリラベル、金額、本文と各未入力状態を確認する

## 2026-07-31：お客様の声の共通パーツをDB接続

- 状態：完了
- 実施：共通テンプレートパーツで`review`の最新3件を取得。タイトル、`review-age`、`review-job`、`review-star`、投稿内容、アイキャッチを接続。アイキャッチ未設定時は、参考イメージを基に新規生成した汎用人物アイコンを表示。トップ等は全口コミ、`genre`アーカイブは表示中のジャンル、genreが紐づく詳細ページは同じジャンルに絞り込み。ジャンルページへ該当口コミがある場合だけ共通パーツを表示するセクションを追加
- 変更：`template-parts/common/customer-reviews.php`、`front-page.php`、`taxonomy-genre.php`、`asset/css/component.css`、`images/icon/review-default-avatar.png`、`WORK-LOG.md`
- 未完了：Localでアイキャッチあり・なし、全件表示、親・子genreアーカイブ、買取事例詳細、該当0件、各フィールド未入力、星数境界値、PC・モバイル表示を確認
- 次回：ジャンルが異なる口コミと買取事例を用意し、アイキャッチのフォールバック、各ページの最新3件と絞り込み条件を確認する

## 2026-07-31：買取実績カードをジャンル対応の共通パーツ化

- 状態：完了
- 実施：トップ用のDB接続済み買取実績カードを共通パーツへ昇格。通常ページは全実績、`genre`アーカイブは表示中のジャンル、genreが紐づく詳細ページは同じジャンルに絞り、最新8件を表示
- 変更：`template-parts/common/purchase-records.php`、`front-page.php`、`taxonomy-genre.php`、`single-purchase-record.php`、`WORK-LOG.md`
- 未完了：Localでトップ、親・子genre、複数genreの事例詳細、該当0件、8件超の表示を確認
- 次回：複数ジャンルの買取実績を用意し、各ページの絞り込みと最新順を確認する

## 2026-07-31：ジャンル一覧ページの買取実績を20件表示

- 状態：完了
- 実施：ジャンル一覧ページでは全ジャンルの最新買取実績を最大20件取得し、初期8件・「もっと見る」で残りを展開。実績が8件以下の場合はボタンを非表示。公開済み買取実績が存在するgenreだけを抽出し、各ジャンルページへのタグリンクを表示
- 変更：`page-genre-list.php`、`template-parts/common/purchase-records.php`、`asset/js/pages/page-genre-list.js`、`inc/enqueue.php`、`asset/css/page-static.css`、`WORK-LOG.md`
- 未完了：Localで実績0件・8件・9件・20件以上、genreなし投稿、親・子genre、タグリンク、JavaScript無効時を確認
- 次回：20件以上のテストデータで初期8件、残り12件、最新順、存在するgenreだけのタグ表示を確認する
## 2026-07-31 買取実績ジャンルタグの取得修正

- 状態: 完了
- 実施内容: ジャンル一覧ページの買取実績タグについて、公開中の全 `purchase-record` に紐づく `genre` を一括取得し、タームIDで重複を除外してすべて表示する方式へ変更。サンプルデータの設定ミスと判明したため、投稿ごとの個別取得処理は取り消した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-genre-list.php`
- 未完了事項: WordPress実データを使用した表示件数の最終確認。
- 次回の着手点: 公開中の買取実績に複数ジャンルを割り当てた状態で、各ジャンルタグとリンクを実画面確認する。
## 2026-07-31 買取実績ジャンルタグの表示順対応

- 状態: 完了
- 実施内容: ジャンル一覧ページの買取実績タグを、`genre` タームの `genre-order` の数値が小さい順に表示するよう変更。未入力は入力済みタームの後ろ、同値は名前順とした。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-genre-list.php`
- 未完了事項: WordPress実データでの表示順の最終確認。
- 次回の着手点: 各ジャンルへ異なる `genre-order` を設定し、画面上の並び順を確認する。
## 2026-07-31 買取品目カードの表示順対応

- 状態: 完了
- 実施内容: 共通の買取品目カードを `genre-order` の数値が小さい順に表示。ジャンルタグとカードで同じ並び順関数を使用する構成へ整理。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/template-functions.php`、`theme/buybuycoms-hobby/template-parts/common/genre-table.php`、`theme/buybuycoms-hobby/page-genre-list.php`
- 未完了事項: WordPress実データでの表示順の最終確認。
- 次回の着手点: トップページ、ジャンル一覧、その他の買取品目セクションで同じ順番になることを確認する。
## 2026-07-31 買取価格の目安をDB接続

- 状態: 完了
- 実施内容: `purchase-price` の公開データを `genre` ごとに表示。`genre-purchase-table-flag` が有効なジャンルだけを `genre-order` 順で出力し、`genre-purchase-table-number-of-display` をジャンルごとの上限に適用（未入力時は10件）。商品名は投稿タイトル、買取強化中バッジ、`product-min-price`、`product-max-price`を各フィールドへ接続し、両価格未入力時は `ASK` と表示。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-price-table.php`
- 未完了事項: WordPress実データでの表示内容と各ジャンルの件数上限の最終確認。
- 次回の着手点: フラグ有無、表示件数、片側価格未入力、両価格未入力の各状態を実画面確認する。
## 2026-07-31 選ばれる理由ページの買取実績をDB接続

- 状態: 完了
- 実施内容: `/reason/` の買取実績を旧固定パーツから、トップページと同じ `purchase-record` DB接続済み共通パーツへ変更。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-reason.php`
- 未完了事項: WordPress実画面での最終表示確認。
- 次回の着手点: `/reason/` で最新の買取実績が最大8件表示されることを確認する。
## 2026-07-31 買取の流れページの買取実績をDB接続

- 状態: 完了
- 実施内容: `/flow/` の買取実績を旧固定パーツから、トップページと同じ `purchase-record` DB接続済み共通パーツへ変更。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-flow.php`
- 未完了事項: WordPress実画面での最終表示確認。
- 次回の着手点: `/flow/` で最新の買取実績が最大8件表示されることを確認する。
## 2026-07-31 買取の流れページの価格目安をDB接続

- 状態: 完了
- 実施内容: `/flow/` の固定表示だった買取価格の目安を、トップページと同じ `purchase-price` DB接続済み共通パーツへ変更。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-flow.php`
- 未完了事項: WordPress実画面での最終表示確認。
- 次回の着手点: `/flow/` でジャンル順、表示件数、価格、バッジがトップページと一致することを確認する。
## 2026-07-31 買取価格表のジャンル導線を共通化

- 状態: 完了
- 実施内容: 買取価格表の各ジャンル末尾へ「ジャンル名をもっと見る」ボタンを追加し、該当ジャンルページへ接続。flow専用だったボタンCSSを共通パーツ用クラスへ移行。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-price-table.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/asset/css/page-static.css`
- 未完了事項: WordPress実画面でのボタン表示とリンク先の最終確認。
- 次回の着手点: トップ、flow、reason等で各ジャンルボタンが正しいジャンルページへ遷移することを確認する。
## 2026-07-31 ジャンルページの買取価格相場を限定表示

- 状態: 完了
- 実施内容: `genre` ページでは現在のジャンルに紐づく `purchase-price` のみ表示し、`genre-purchase-table-flag` の値は参照しないよう変更。対象データが0件の場合は「買取価格相場」セクション全体を非表示化。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-price-table.php`、`theme/buybuycoms-hobby/taxonomy-genre.php`
- 未完了事項: WordPress実画面でのジャンル別表示と0件時の最終確認。
- 次回の着手点: フラグ未設定でもデータがあるジャンル、データが0件のジャンルの双方を確認する。
## 2026-07-31 ジャンル価格表の段階表示

- 状態: 完了
- 実施内容: `genre` ページではジャンルリンクボタンを非表示化し、価格データを初期10件表示へ変更。11件以上の場合のみ「もっと見る」を表示し、クリックで残りを一括表示する挙動を追加。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-price-table.php`、`theme/buybuycoms-hobby/asset/js/pages/taxonomy-genre.js`、`theme/buybuycoms-hobby/asset/css/component.css`
- 未完了事項: WordPress実画面で10件以下・11件以上の両状態を最終確認。
- 次回の着手点: 10件以下でボタンが出ないこと、11件以上で展開後にボタンが消えることを確認する。
## 2026-07-31 買取実績セクションの共通パーツ化

- 状態: 完了
- 実施内容: `/genre-list/` の見出し、実績が存在するジャンルへの導線、最新20件、初期8件と「もっと見る」を含む買取実績セクションを共通テンプレートパーツへ切り出し、買取事例詳細ページでも使用。詳細ページでは投稿に紐づく `genre` と同じジャンルの実績を表示。段階表示のJavaScriptとセクションCSSを共有アセットへ移行。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-records-section.php`、`theme/buybuycoms-hobby/page-genre-list.php`、`theme/buybuycoms-hobby/single-purchase-record.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/asset/js/component.js`、`theme/buybuycoms-hobby/inc/enqueue.php`
- 未完了事項: WordPress実画面で `/genre-list/` と買取事例詳細の表示、同一ジャンルへの絞り込み、8件以下・9件以上の段階表示を確認。
- 次回の着手点: 複数ジャンルの買取実績を用意し、両ページのジャンルリンク、カード件数、「もっと見る」の表示と展開をPC・モバイルで確認する。

## 2026-08-01：買取品目一覧の買取実績をジャンルでフィルター化

- 状態：完了
- 実施：`/genre-list/` のジャンル導線を遷移リンクからフィルターボタンへ変更。全件（最新20件）または各ジャンル（ジャンルごとに最新20件）を切り替え、各状態で初期8件・「もっと見る」による残り表示となるよう実装。
- 変更：`theme/buybuycoms-hobby/page-genre-list.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-records-section.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`theme/buybuycoms-hobby/asset/js/component.js`、`WORK-LOG.md`
- 未完了：Localで全件・各ジャンルの20件上限、8件／9件／20件、複数ジャンルが付いた投稿、0件、キーボード操作、PC・モバイルの表示を確認。
- 次回の着手点：複数ジャンルを設定した`purchase-record`で、選択ボタンの状態、対象カード、もっと見るの再表示を実画面で確認する。

## 2026-08-01：買取実績フィルターの全件表記を変更

- 状態：完了
- 実施：`/genre-list/` の買取実績フィルターで、全件表示ボタンの文言を「すべて」から「ALL」へ変更。
- 変更：`theme/buybuycoms-hobby/template-parts/common/purchase-records-section.php`、`WORK-LOG.md`
- 未完了：Localで表記とフィルター動作を確認。
- 次回の着手点：全件・ジャンル選択時のカード表示と「もっと見る」を実画面で確認する。

## 2026-08-01：買取実績詳細の関連実績をジャンルフィルターへ統一

- 状態：完了
- 実施：買取実績詳細ページでも`/genre-list/`と同じフィルター付き共通パーツを利用するよう統一。詳細投稿に設定されたgenreを並び順の先頭から初期選択し、同ジャンルの買取実績を初期表示するよう変更。
- 変更：`theme/buybuycoms-hobby/single-purchase-record.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-records-section.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`theme/buybuycoms-hobby/asset/js/component.js`、`WORK-LOG.md`
- 未完了：Localでジャンルあり・なし、複数ジャンル、各ジャンルの20件上限、初期8件ともっと見るを確認。
- 次回の着手点：詳細投稿のgenreと初期選択されたフィルターボタン、表示カードが一致することを実画面で確認する。

## 2026-08-01：買取方法ページのリード画像を差し替え

- 状態：完了
- 実施：`/flow/`のプレースホルダーを、提供されたホビー用品のドット絵へ差し替え。4:3表示枠向けに構図を保持した`800×600`のWebP（約87KB）へ最適化し、テーマ内アセットとして参照。
- 変更：`theme/buybuycoms-hobby/images/flow-hobby-collection.webp`、`theme/buybuycoms-hobby/page-flow.php`、`WORK-LOG.md`
- 未完了：LocalでPC・モバイル表示、画像の読み込み、レイアウトシフトがないことを確認。
- 次回の着手点：`/flow/`のリード画像が4:3枠内で切れずに表示されることを実画面で確認する。
## 2026-08-02 お問い合わせフォームの送信・管理機能を実装

- 状態: 実装完了（WordPress実機でのメール配送確認は未実施）
- 実施内容: `/contact/` の確認用JavaScript停止処理を実送信へ切り替え、nonce、ハニーポット、入力値の許可リスト・サーバー側検証、送信回数制限、固定送信先、Reply-To、303リダイレクトを追加。外観を維持したまま、テーマ設定画面で送信先・差し込み可能な自動返信文面・送信後の固定ページを管理できるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/functions.php`、`theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`theme/buybuycoms-hobby/asset/css/page-static.css`
- 未完了事項: SMTP等のメール配送設定と、WordPress実機での送信・自動返信・リダイレクトの確認。
- 次回の着手点: 本番と同等のメール送信環境で、管理画面の設定値ごとに送信試験を行う。

## 2026-08-02 静的確認ページの旧送信ポップアップを同期

- 状態: 完了
- 実施内容: 静的確認用 `pages/page-contact.html` にだけ残っていた、送信を停止する旧ポップアップ処理を削除。WordPressテーマ側のフォーム送信フローと矛盾しない状態にした。
- 主な変更ファイル: `pages/page-contact.html`、`WORK-LOG.md`
- 未完了事項: 静的HTMLはWordPressのnonce・送信エンドポイントを持たないため、メール送信の実機確認はテーマをWordPress環境で有効化して行う。
- 次回の着手点: `/contact/` をWordPress環境から開き、SMTP設定を含めた送信試験を行う。

## 2026-08-02 お問い合わせフォームのWordPress互換性を修正

- 状態: 完了
- 実施内容: Local環境で未定義だった `wp_strlen()` を、PHP標準／mbstringを使うテーマ内ヘルパーへ置換した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: Local環境でのメール送信・自動返信・リダイレクトの実機確認。
- 次回の着手点: キャッシュを更新して再送信し、配送設定を確認する。

## 2026-08-02 お問い合わせメールを送信先別に編集可能化

- 状態: 完了
- 実施内容: 管理者宛・入力者宛それぞれに、独立した件名と本文の設定を追加。送信時には管理者宛に1通、入力者宛に1通を送信するよう明示した。旧自動返信文面の設定値は入力者宛本文へ自動的に引き継ぐ。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: Local環境のメール受信箱で両メールの配送確認。
- 次回の着手点: 「外観 → お問い合わせフォーム」で件名・本文を保存後、テスト送信する。

## 2026-08-02 お問い合わせメールの宅配買取値を日本語化

- 状態: 完了
- 実施内容: 管理者宛メールに出力する内部値を、`over` は「点数OK」、`self` は「自分で用意する」、`kit` は「買取キット希望」へ変換した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: Local環境でのメール表示確認。
- 次回の着手点: 宅配買取の各分岐でテスト送信する。

## 2026-08-02 お問い合わせフォームのテスト送信制限を調整

- 状態: 完了
- 実施内容: Localでの連続テスト時に送信不能となったため、送信回数制限を10分間3回から10回へ調整。制限中は専用メッセージを表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 未完了事項: Local環境での再送信確認。
- 次回の着手点: 管理者宛・入力者宛の両メールが届くか確認する。

## 2026-08-02 お問い合わせメールの物量ラベルを変更

- 状態: 完了
- 実施内容: 宅配買取メールの「宅配買取の箱数」を「物量チェック」へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: Local環境でのメール表示確認。
- 次回の着手点: 宅配買取のテスト送信で表示を確認する。

## 2026-08-05 お問い合わせ完了ページを追加

- 状態: 完了
- 実施内容: お問い合わせ送信後に表示する `thanks` 固定ページ用テンプレートを追加。添付キャラクターを横幅120pxで配置し、既存トークンを使った案内・メール受信設定・電話案内・トップへ戻る導線を実装した。送信後の遷移先が管理画面で未指定の場合は、スラッグ `thanks` の固定ページを自動選択する。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-thanks.php`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/images/thanks-character.webp`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面でスラッグ `thanks` の固定ページを作成し、実際の送信後遷移を確認する。ローカルサイトは現在接続できず表示確認は未実施。
- 次回の着手点: Localを起動後、PC・モバイル表示とフォーム送信後の遷移を確認する。

## 2026-08-05 お問い合わせ完了ページの文言と表示を調整

- 状態: 完了
- 実施内容: 自動返信メールが届かない場合の案内文を削除。メール受信設定案内ブロックの左枠線を削除し、完了見出しはスマホ幅のみ「お問い合わせ」の後で改行するよう調整した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-thanks.php`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: Localを起動してPC・モバイル表示を確認する。
- 次回の着手点: 送信後遷移と完了ページの表示を実機確認する。

## 2026-08-05 パンくずリストを動的化

- 状態: 完了
- 実施内容: テンプレートにベタ書きされていたパンくずを共通関数へ置き換えた。現在の固定ページ階層、投稿一覧・詳細、カスタム投稿タイプアーカイブ・詳細、タクソノミー階層、検索結果、404ページに応じてWordPressのデータから表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/template-functions.php`、各テンプレートファイル、`WORK-LOG.md`
- 未完了事項: Localを起動して主要ページの表示を確認する。
- 次回の着手点: トップ階層・親子固定ページ・コラム詳細・ジャンル詳細のパンくずを実機確認する。

## 2026-08-05 フッターの許認可番号を更新

- 状態: 完了
- 実施内容: フッター最下部の許認可番号を「兵庫県公安委員会 第631331400008号」へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/footer.php`、`WORK-LOG.md`
- 未完了事項: Localでの表示確認。
- 次回の着手点: 送信後遷移と完了ページの表示を実機確認する。

## 2026-08-05 CTAのLINE査定リンクを更新

- 状態: 完了
- 実施内容: 共通CTAの「LINEで査定する」リンク先をLINE公式アカウントの指定URLへ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/parts-cta.php`、`WORK-LOG.md`
- 未完了事項: Localでのリンク遷移確認。
- 次回の着手点: CTAからLINE公式アカウントへ遷移することを確認する。

## 2026-08-05 パンくずコンテナの背景色を追加

- 状態: 完了
- 実施内容: パンくずリストの `.hb__l-container` に白背景を追加し、親要素と同じ背景色を明示した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/base.css`、`WORK-LOG.md`
- 未完了事項: Localでの表示確認。
- 次回の着手点: 各ページのパンくず背景を実機確認する。

## 2026-08-05 選ばれる理由ページのリンク先を修正

- 状態: 完了
- 実施内容: `reason/` の「よくあるご質問について」をFAQページへ、「LINE査定はこちら」をLINE公式アカウントへリンクした。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-reason.php`、`WORK-LOG.md`
- 未完了事項: Localでのリンク遷移確認。
- 次回の着手点: FAQページとLINE公式アカウントへの遷移を確認する。

## 2026-08-05 選ばれる理由ページからの宅配買取フォーム遷移を追加

- 状態: 完了
- 実施内容: `reason/` の「買取方法はこちら」と「宅配買取はこちら」を、宅配買取が初期選択されたお問い合わせフォームへリンクした。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-reason.php`、`WORK-LOG.md`
- 未完了事項: Localでのフォーム初期選択確認。
- 次回の着手点: 両リンクから宅配買取が選択済みで表示されることを確認する。

## 2026-08-05 選ばれる理由ページからのフォーム初期選択を修正

- 状態: 完了
- 実施内容: 「買取方法はこちら」は通常の`/contact/`へ戻した。「宅配買取はこちら」は`type=takuhai`を付けて遷移し、フォーム側ではPHPとJavaScriptの両方で宅配買取を初期選択するようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-reason.php`、`theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`WORK-LOG.md`
- 未完了事項: Localでの表示確認。
- 次回の着手点: 宅配買取リンクからの初期選択とフォーム表示を実機確認する。

## 2026-08-05 買取方法別リンクのフォーム遷移を追加

- 状態: 完了
- 実施内容: 共通の「3つの買取方法」セクションにある宅配・出張・持ち込み買取の各リンクを、該当する買取方法が初期選択されたお問い合わせフォームへ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`WORK-LOG.md`
- 未完了事項: Localでの各買取方法の初期選択確認。
- 次回の着手点: 宅配・出張・持ち込みの各リンクからフォーム表示を確認する。

## 2026-08-05 買取の流れセクションのフォーム遷移を確認・統一

- 状態: 完了
- 実施内容: 買取の流れにある宅配・出張・店頭買取の申込みリンクを、各方法が初期選択されたお問い合わせフォームへ遷移するWordPress標準のURL生成へ統一した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/flow-tab.php`、`WORK-LOG.md`
- 未完了事項: Localでの各買取方法の初期選択確認。
- 次回の着手点: 各フロータブの申込みリンクからフォーム表示を確認する。
# 2026-08-10 taxonomy-genreの指定セクションを非表示

- 状態: 完了
- 実施内容: 「買取強化中のアイテム」と「対応メーカー、シリーズ一覧」を、テンプレートから出力しないようにしました。再表示が必要になった場合は、該当する条件分岐を有効化します。
- 主な変更ファイル: `theme/buybuycoms-hobby/taxonomy-genre.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での画面確認
- 次回の着手点: taxonomy-genreの各ジャンルページで、指定2セクションが表示されないことを確認する。

## 2026-08-10 genreカードの強化中バッジを追加

- 状態: 完了
- 実施内容: カスタムタクソノミー `genre` の真偽フィールド `genre-badge1-flag` が真のカードにのみ、左上へ「強化中」バッジを表示するようにしました。バッジはオレンジ背景・白字・14px太字のピル型です。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/genre-table.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、フィールドが真・偽の各ジャンルの表示確認
- 次回の着手点: トップページなど `genre-table` を利用するページでバッジ表示を確認する。

## 2026-08-10 問い合わせ自動返信の送信者名を変更

- 状態: 完了
- 実施内容: 問い合わせフォームの自動返信メールのみ、送信者名を「売買コムズ hobbyベース」に変更しました。差出人メールアドレスは既存のWordPressまたはSMTP設定を維持します。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: 本番SMTP設定での実メール受信確認
- 次回の着手点: 問い合わせを1件送信し、受信メールの差出人名を確認する。

## 2026-08-10 問い合わせ自動返信の送信者名を管理画面で設定可能化

- 状態: 完了
- 実施内容: 「お問い合わせフォーム」設定画面に、入力者宛メールの送信者名入力欄を追加しました。未入力時は「売買コムズ hobbyベース」を使用します。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: 本番管理画面での保存・メール受信確認
- 次回の着手点: 送信者名を変更して問い合わせを送信し、反映を確認する。

## 2026-08-10 管理画面メニューからコメントを非表示

- 状態: 完了
- 実施内容: WordPress管理画面の左メニューから「コメント」を非表示にしました。コメント機能や既存データは削除していません。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/setup.php`、`WORK-LOG.md`
- 未完了事項: 本番管理画面での表示確認
- 次回の着手点: 管理画面にログインし、コメントメニューが表示されないことを確認する。

## 2026-08-19 ヘッダー・フッターロゴの表記を統一

- 状態: 完了
- 実施内容: 共通ブランド出力の表記を「hobbyベース」から「Hobbyベース」へ変更し、ヘッダーとフッターのロゴ表記を統一した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/template-functions.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: ヘッダーとフッターで「Hobbyベース」と表示されることを確認する。

## 2026-08-19 お客様の声カードの最大幅を調整

- 状態: 完了
- 実施内容: お客様の声セクションの各カードへ最大幅 `325px` を設定し、表示幅が余る画面ではカードをグリッド内で中央配置するようにした。
- 主な変更ファイル: `asset/css/component.css`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: PC・モバイルの実表示確認。
- 次回の着手点: 各ページのお客様の声セクションで、カード幅と中央配置を確認する。

## 2026-08-19 電話番号の自動リンク化を無効化

- 状態: 完了
- 実施内容: 共通ヘッダーに `format-detection` の電話番号自動検出を無効化するmetaタグを追加し、WordPressテーマの全公開ページへ適用した。
- 主な変更ファイル: `theme/buybuycoms-hobby/header.php`、`WORK-LOG.md`
- 未完了事項: iOS Safariでの表示確認。
- 次回の着手点: 電話番号テキストが意図しない自動リンクにならないことを確認する。

## 2026-08-19 メインビジュアルCTAの遷移先を更新

- 状態: 完了
- 実施内容: TOPページとジャンル詳細ページのメインビジュアルにある「無料査定を申し込む」を `/contact/` へ、「LINEで写真査定する」をLINE公式アカウントへ遷移するよう変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/front-page.php`、`theme/buybuycoms-hobby/taxonomy-genre.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での各CTA遷移確認。
- 次回の着手点: TOPページとジャンル詳細ページのメインビジュアルから、指定URLへ遷移することを確認する。

## 2026-08-19 フッターCTAのLINE査定リンクを更新

- 状態: 完了
- 実施内容: フッターCTA内の「LINEで写真査定する」ボタンを、指定のLINE公式アカウントURLへ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/footer-cta.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのリンク遷移確認。
- 次回の着手点: フッターCTAのLINE査定ボタンから、指定URLへ遷移することを確認する。

## 2026-08-19 お問い合わせ完了ページのメールリンクを削除

- 状態: 完了
- 実施内容: `/thanks/` ページに表示するメールアドレスから `mailto:` リンクを外し、テキスト表示へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-thanks.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: `/thanks/` ページでメールアドレスがリンクにならないことを確認する。

## 2026-08-19 宅配買取の少量時モーダル文言を更新

- 状態: 完了
- 実施内容: 宅配買取で「9点以下」を選択した際のモーダルについて、タイトルと本文の「商品点数が10点未満の場合」を「商品点数が9点以下の場合」へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのモーダル表示確認。
- 次回の着手点: 宅配買取・9点以下を選択し、モーダルのタイトルと本文を確認する。

## 2026-08-19 フォーム同意文のプライバシーポリシーをリンク化

- 状態: 完了
- 実施内容: フォーム下部の同意文にある「プライバシーポリシー」を `/privacy/` へのテキストリンクに変更し、添付のリンクアイコンを右側に配置した。キーボードフォーカス時の視認性も追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`theme/buybuycoms-hobby/images/icon/icon-link.svg`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのリンク遷移・PC／モバイル表示確認。
- 次回の着手点: 同意文のリンクとアイコン、チェックボックス操作が自然に機能することを確認する。

## 2026-08-19 フォームに郵便番号検索と分割住所入力を追加

- 状態: 完了
- 実施内容: お客様情報に郵便番号、都道府県・市区町村、番地、建物名・部屋番号を追加。郵便番号7桁入力時はzipcloud APIで町域まで含む住所を自動入力し、失敗時は手入力できるようにした。サーバー側の入力検証、管理者宛・自動返信メール、メールタグも分割住所へ対応した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での郵便番号検索、送信、管理者宛・自動返信メールの実機確認。
- 次回の着手点: 有効・無効郵便番号、住所の手入力、住所未入力、メール本文の各住所項目を確認する。

## 2026-08-19 郵便番号欄の表示幅を調整

- 状態: 完了
- 実施内容: お問い合わせフォームの郵便番号入力欄だけを `8em` 幅にし、他の入力欄の全幅表示は維持した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: ブラウザでの最終表示確認。
- 次回の着手点: 郵便番号入力欄がPC・モバイルで意図した幅になっていることを確認する。

## 2026-08-19 郵便番号欄を縦並びへ調整

- 状態: 完了
- 実施内容: 郵便番号入力欄をブロック要素に変更し、ラベルの下に表示されるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: ブラウザでの最終表示確認。
- 次回の着手点: 郵便番号入力欄がラベルの下に表示されることをPC・モバイルで確認する。

## 2026-08-19 郵便番号欄の幅を再調整

- 状態: 完了
- 実施内容: 郵便番号欄のプレースホルダーが見切れないよう、入力欄の幅を `8em` から `10em` へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: ブラウザでの最終表示確認。
- 次回の着手点: 郵便番号のプレースホルダーがPC・モバイルで見切れないことを確認する。

## 2026-08-19 本番環境での郵便番号検索の動作条件を確認

- 状態: 確認完了
- 実施内容: お問い合わせページで郵便番号検索用JavaScriptがenqueueされることを確認。zipcloud APIは7桁郵便番号と住所フィールドを提供し、API応答に`Access-Control-Allow-Origin: *`が付くことを確認した。
- 主な変更ファイル: `WORK-LOG.md`
- 未完了事項: 本番環境での実機確認。
- 次回の着手点: 本番公開後に、有効な郵便番号で住所が自動入力されることを確認する。

## 2026-08-19 買取価格CSVの最低金額を変更

- 状態: 完了
- 実施内容: 買取価格CSV一括更新・新規登録の入力可能な最低金額を1,000円から50円へ変更し、管理画面の注意書きとバリデーションエラー文も更新した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/purchase-price-csv.php`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面でのCSV実機確認。
- 次回の着手点: 50円、49円、空欄（ASK）のCSVをそれぞれ検証する。

## 2026-08-19 買取実績カードに地域表示を追加

- 状態: 完了
- 実施内容: 買取実績カードに投稿日時を `Y/n/j` 形式で表示し、直後にカスタムフィールド `item-purchase-date` の値と「で買取」を続ける表示へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での実データ表示確認。
- 次回の着手点: `item-purchase-date` に都道府県を設定した実績カードが「2026/7/27 千葉県で買取」と表示されることを確認する。

## 2026-08-19 買取実績カードの地域フィールドを訂正

- 状態: 完了
- 実施内容: 買取地域の取得元を誤っていた `item-purchase-date` から、正しいカスタムフィールド `item-purchase-area` へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での実データ表示確認。
- 次回の着手点: `item-purchase-area` に都道府県を設定した実績カードが「2026/7/27 千葉県で買取」と表示されることを確認する。

## 2026-08-19 買取実績詳細の日時・地域表示を動的化

- 状態: 完了
- 実施内容: 買取実績詳細の固定文言を、`item-purchase-date` と `item-purchase-area` のカスタムフィールドによる「日付 地域で宅配買取」表示へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/single-purchase-record.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での実データ表示確認。
- 次回の着手点: 両フィールドを設定した買取実績詳細で表示内容を確認する。

## 2026-08-19 コラム用の買取方法コンポーネント確認ページを追加

- 状態: 完了
- 実施内容: TOPで利用している買取方法パーツにコラム用バリエーションを追加。635px幅ではタブ＋選択中のカード1枚を表示し、見出しをコラム本文と同じ左ボーダー形式にした。確認用ページテンプレートも追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`theme/buybuycoms-hobby/page-column-purchase-methods-preview.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのPC・モバイル表示確認。
- 次回の着手点: 固定ページへ「コラム用買取方法コンポーネント確認」テンプレートを設定し、カード幅とタブ操作を確認する。

## 2026-08-19 コラム用買取方法コンポーネントの表示パターンを追加

- 状態: 完了
- 実施内容: 常時タブ表示パターンの最大幅を400pxにして中央揃えへ変更。あわせて、親ボックス幅が450px未満の場合だけタブ表示に切り替わるカード一覧優先パターンを確認ページへ追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/page-column-purchase-methods-preview.php`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのPC・モバイル表示確認。
- 次回の着手点: 確認ページで400pxのタブ表示と、450px境界での一覧・タブ切替を確認する。

## 2026-08-19 カード一覧優先パターンを3列表示へ変更

- 状態: 完了
- 実施内容: コラム用のカード一覧優先パターンで、親ボックス幅が450px以上の場合は買取方法カードを横3列で表示するように変更した。450px未満では従来どおりタブ＋1枚表示へ切り替わる。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での境界幅表示確認。
- 次回の着手点: 確認ページで450px以上の3列表示と、450px未満のタブ表示を確認する。

## 2026-08-19 コラム用買取方法の細幅3列カードを調整

- 状態: 完了
- 実施内容: 450px以上の3列表示時だけ、カード間隔・内側余白・文字サイズを細幅向けに調整し、本文・リスト・ボタンの折返しを許可した。縦長でも内容が切れずに表示されるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での3列表示の視覚確認。
- 次回の着手点: 450px以上でカード内テキストとボタンが切れず、450px未満でタブ表示に切り替わることを確認する。

## 2026-08-19 コラム用買取方法を動的ブロックとして登録

- 状態: 完了
- 実施内容: ブロックエディターから挿入できる「買取方法（コラム用）」動的ブロックを追加。公開画面では既存の `column-auto-tabs` コンポーネントをPHPで出力し、編集画面では同じコンポーネントをプレビュー表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/asset/js/blocks/column-purchase-methods.js`、`theme/buybuycoms-hobby/functions.php`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面でのブロック挿入・公開画面でのタブ操作確認。
- 次回の着手点: コラム投稿編集画面で「買取方法（コラム用）」を挿入し、プレビューと公開画面の表示を確認する。

## 2026-08-21 買取方法カードの見た目と名称を統一

- 状態: 完了
- 実施内容: 共通の「3つの買取方法」カードから宅配買取だけに設定されていた緑の枠線を削除し、他カードと統一した。あわせて、表示名・代替テキスト・導線ラベルを「持ち込み買取」から「店頭買取」へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`components/purchase-methods.html`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのTOPページと`/flow/`ページの表示確認。
- 次回の着手点: 3枚のカードが同じ枠線で表示され、店頭買取の文言が反映されていることを確認する。

## 2026-08-23 プロジェクト状態の確認

- 状態: 確認完了
- 実施内容: 静的参照データ、WordPressテーマ、テーマ化計画、完了チェックリスト、直近の作業履歴を確認した。テーマ基盤と対象画面の移植は完了している一方、実環境・境界値・公開前検証と運用仕様の文書化が残っている。
- 主な変更ファイル: `WORK-LOG.md`
- 未完了事項: SMTPを含むフォーム実機確認、主要画面のPC・モバイル表示、空データ・ページネーション・未入力データ、`WP_DEBUG`、エディター表示、公開前チェックリストの確認。
- 次回の着手点: WordPress実行環境で主要導線とフォームを確認し、残る運用仕様を確定・文書化する。

## 2026-08-23 出張買取の第1希望日時を必須化

- 状態: 完了
- 実施内容: 出張買取では第1希望の日付のみ必須とし、時間帯および第2・第3希望は任意に変更した。ブラウザ側とサーバー側の両方で第1希望日を検証する。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、時間帯未選択でも第1希望日を入力すれば送信できることを確認する。
- 次回の着手点: 出張買取を選択し、第1希望日の未入力時と入力時のバリデーションを確認する。

## 2026-08-23 出張買取の第1希望日に必須バッジを追加

- 状態: 完了
- 実施内容: 出張買取の第1希望ラベルへ、既存のお名前欄と同じ「必須」バッジを追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での視覚確認。
- 次回の着手点: 出張買取選択時に必須バッジと入力欄の表示を確認する。

## 2026-08-23 お問い合わせメールの差出人名を統一

- 状態: 完了
- 実施内容: 管理者宛メールと入力者宛の自動返信メールの差出人名を「売買コムズ ホビーベース」に統一した。管理者宛メールの返信先は、フォームへ入力されたメールアドレスを継続して使用する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: SMTPを経由した実メールで、差出人名と返信先が表示・動作するかの確認。
- 次回の着手点: フォームを送信し、管理者宛メールの返信操作が入力者のメールアドレスへ向くことを確認する。

## 2026-08-23 郵便番号の入力中バリデーションを抑制

- 状態: 完了
- 実施内容: 郵便番号が7桁未満の間は入力中にエラーを表示せず、入力欄から離れた時にだけエラーを表示するよう変更した。7桁入力後の住所自動検索は維持している。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/js/pages/page-contact.js`、`WORK-LOG.md`
- 未完了事項: ブラウザでの操作確認。
- 次回の着手点: 郵便番号を途中まで入力した時、7桁入力した時、入力欄から離れた時の表示を確認する。

## 2026-08-23 管理者宛メールのお申込内容を買取方法別に切替

- 状態: 実装中
- 実施内容: 管理者宛メールの共通本文へ `[detail]` を配置し、宅配（ダンボール必要／不要）・出張・店頭の4種類のお申込内容だけを送信時に切り替える設計へ変更。管理画面では共通本文を1か所、各お申込内容をタブで編集できるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/asset/js/admin/contact-form-settings.js`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面と実メールでの表示・切替確認。
- 次回の着手点: 4つの買取方法でテスト送信し、`[detail]` だけが切り替わることを確認する。

## 2026-08-23 お問い合わせのご依頼番号を自動採番

- 状態: 完了
- 実施内容: ご依頼番号をサイト全体で重複しない連番として自動採番する処理を追加。初回は1000000、以降はフォーム送信ごとに1ずつ増加し、管理者宛メールの `[request-number]` に差し込む。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、連続送信時の番号増分とメール表示の確認。
- 次回の着手点: テスト送信を2回行い、1000000、1000001の順にご依頼番号が出力されることを確認する。

## 2026-08-23 買取方法別メール文面の差し込みを修正

- 状態: 完了
- 実施内容: 買取方法を表示名へ変換した後に詳細テンプレートを参照していたため、`[detail]` が空になる不具合を修正。変換前のテンプレートキーを保持して参照するよう変更し、入力者宛メールの既定本文にも `[detail]` を追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で4種類の買取方法別メールを確認。
- 次回の着手点: 各買取方法でテスト送信し、管理者宛・入力者宛メールの `[detail]` が置換されることを確認する。
## 2026-08-25 Google Tag Managerを設定

- 状態: 完了
- 実施内容: コンテナID `GTM-5BPG8RCN` のGoogle Tag Managerスニペットを共通ヘッダーに追加。head内の上部へスクリプトを、開始bodyタグ直後へnoscript iframeを配置し、全公開ページで読み込まれるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/header.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でGTMプレビューおよびタグ配信を確認する。
- 次回の着手点: GTMのプレビュー機能で対象ページへの接続とイベント受信を確認する。

## 2026-08-27 お問い合わせフォームのプライバシーポリシーリンクを移動

- 状態: 完了
- 実施内容: 送信ボタン直前の同意文からプライバシーポリシーのリンクとリンクアイコンを削除し、注意事項リスト内の「プライバシーポリシー」へ正しいURLとリンクアイコンを設定した。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: 各買取方法の注意事項に、プライバシーポリシーリンクとアイコンが表示されることを確認する。

## 2026-08-27 お問い合わせメールへ依頼番号付きMessage-IDを設定

- 状態: 完了
- 実施内容: 各お問い合わせの管理者宛メールと自動返信メールに、依頼番号を含む個別のMessage-IDと `X-Contact-Request-Number` ヘッダーを設定した。両メールのMessage-IDは重複しないよう区別している。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: SMTPを設定したWordPress実行環境でのメールヘッダーとGmailスレッド表示の確認。
- 次回の着手点: 管理者宛件名へ `[request-number]` を設定し、テスト送信で各メールのMessage-IDとGmail上のスレッドを確認する。

## 2026-08-27 Google広告用GCLIDの取得・保持・メール連携を追加

- 状態: 完了
- 実施内容: 全ページでURLの`gclid`を90日間・Path `/`・SameSite=LaxのファーストパーティCookieへ保存し、申込フォームのhidden項目へ設定する処理を追加。管理者宛メールで使える`[GCLID]`と`[application-date]`を追加し、未取得時はGCLIDを`ID:なし`として出力する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/gclid.php`、`theme/buybuycoms-hobby/asset/js/gclid.js`、`theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/inc/enqueue.php`、`theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境とGmailでのCookie・hidden項目・メールタグの実機確認。
- 次回の着手点: `?gclid=`付きURLからフォーム送信を行い、Cookie保存期間と管理者メールのGCLID・申込日時を確認する。

## 2026-08-27 お問い合わせメールの送信元アドレスを固定

- 状態: 完了
- 実施内容: 申込みフォームが送る管理者宛メールと自動返信メールの送信元アドレスを `info@byebyecoms.com` に固定した。フォーム外のWordPressメールには影響しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`WORK-LOG.md`
- 未完了事項: SMTP実行環境でのFromヘッダーと配送可否の確認。
- 次回の着手点: テスト送信後にGmailのメッセージソースでFromが `info@byebyecoms.com` となっていることを確認する。

## 2026-08-27 申込完了時のGoogle Tag Managerコンバージョンイベントを追加

- 状態: 完了
- 実施内容: 管理者宛メールの送信成功後、完了画面への303リダイレクトに一度だけ利用できるトークンを付与。遷移先でのみ `buyback_complete` をdataLayerへ送信し、買取方法に応じて `delivery`、`home_visit`、`store` を設定する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/contact-form.php`、`theme/buybuycoms-hobby/inc/enqueue.php`、`theme/buybuycoms-hobby/asset/js/buyback-complete.js`、`WORK-LOG.md`
- 未完了事項: GTMプレビューとGA4 DebugViewでの実機確認。
- 次回の着手点: 各買取方法でテスト送信し、完了画面でイベントが1回だけ発火することを確認する。

## 2026-08-27 Localテーマのジャンクションを復旧

- 状態: 完了
- 実施内容: 通常ディレクトリへ置き換わっていたLocal側テーマを作業フォルダへ復元し、Localのテーマパスを作業フォルダへのジャンクションとして再作成した。既存のLocalテーマはバックアップとして退避した。
- 主な変更ファイル: `theme/buybuycoms-hobby/`、`WORK-LOG.md`
- 未完了事項: 各機能の実機操作確認。
- 次回の着手点: Localでフォーム送信、メール、GTMイベントを確認する。

## 2026-09-01 買取事例カードの日付をカスタムフィールドへ接続

- 状態: 完了
- 実施内容: 買取事例カードの日付表示を投稿公開日ではなく、カスタムフィールド `item-purchase-date` を優先して表示するよう修正した。ACFの保存形式（`Ymd`）を含む日付は `Y/n/j` に整形し、未入力または解釈できない値の場合は安全に投稿公開日または入力値へフォールバックする。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、入力した買取日が一覧・関連実績・トップの買取事例セクションへ表示されることを確認する。
- 次回の着手点: `item-purchase-date` を設定した買取実績を複数用意し、日付表示と並び順を確認する。

## 2026-09-01 フッターの著作権表記を更新

- 状態: 完了
- 実施内容: フッターの著作権表記を「Copyright © 2013-2026 byebyecoms all rights reserved.」へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/footer.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: フッターの著作権表記が全ページで指定どおり表示されることを確認する。

## 2026-09-01 ヘッダーメニューの品目一覧表記を更新

- 状態: 完了
- 実施内容: ヘッダーのグローバルナビゲーションにある「カテゴリー一覧」を「買取品目一覧」へ変更した。メニュー未割当時のフォールバックと、管理画面で割り当てたプライマリメニューの両方で表示を統一する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/template-functions.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: PC・モバイルのヘッダーで「買取品目一覧」と表示され、リンク先が従来どおり `genre-list` ページであることを確認する。

## 2026-09-07 汎用ページ内リンクカードブロックを追加

- 状態: 完了
- 実施内容: 既存のジャンル用blog-cardを説明文なしの汎用internal-link-cardへ移行し、エディターで「ジャンル」または「コラム」を選択後、タイトル検索可能な候補からリンク先を指定できる動的ブロックを追加した。ジャンルはカスタムフィールド`genre-mv`、コラムはアイキャッチを表示する。コラムのボタン文言は「詳細をみる」。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/asset/js/blocks/internal-link-card.js`、`theme/buybuycoms-hobby/template-parts/content/internal-link-card.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面での候補検索・プレビュー、およびジャンル画像・コラム画像の実表示確認。
- 次回の着手点: ジャンルとコラムをそれぞれ選択してブロックを挿入し、公開画面のリンク先、画像、モバイル表示を確認する。

## 2026-09-07 汎用ページ内リンクカードの幅を調整

- 状態: 完了
- 実施内容: `internal-link-card` の最大幅を646pxへ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: エディターと公開画面で、カードが646pxを上限に自然に収まることを確認する。

## 2026-09-07 汎用ページ内リンクカードの横幅を明示

- 状態: 完了
- 実施内容: 横方向の自動マージンを外し、カード幅を`min(100%, 646px)`で明示した。親コンテナに十分な幅がある場合は646pxで表示し、狭い画面では横幅100%で収まる。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境でのPC・モバイル表示確認。
- 次回の着手点: コラム本文と通常のブロック本文で、カードが左寄せかつ646px上限で表示されることを確認する。

## 2026-09-07 汎用ページ内リンクカードを600px中央揃えへ変更

- 状態: 完了
- 実施内容: 最大幅を600pxに変更し、横方向の自動マージンで中央揃えに戻した。狭い画面では横幅100%で表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: コラム本文でカードが600pxを上限に中央揃えで表示されることを確認する。

## 2026-09-07 汎用ページ内リンクカードの画像を全体表示へ変更

- 状態: 完了
- 実施内容: 画像領域を4:3に固定し、画像を`object-fit: contain`で中央表示するよう統一した。縦長・横長いずれの画像もトリミングせず、領域内へ縮小して全体を表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、縦長・横長のアイキャッチを使った表示確認。
- 次回の着手点: ジャンルの`genre-mv`とコラムのアイキャッチで、画像全体が見切れないことを確認する。

## 2026-09-07 汎用ページ内リンクカードの画像縮小を強化

- 状態: 完了
- 実施内容: 画像を幅・高さとも最大値で制約し、元画像の縦横比を保ったまま画像領域内へ縮小する指定へ変更した。親要素のクリッピングも解除し、画像が見切れないようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: 透明背景・縦長・横長の各画像で、表示領域から切り抜かれないことを確認する。

## 2026-09-07 マルチサイズ対応のファビコンを追加

- 状態: 完了
- 実施内容: 指定された透明PNGを16・32・48・64・128・192pxを含むICOへ変換し、テーマ共通ヘッダーから読み込むよう設定した。
- 主な変更ファイル: `theme/buybuycoms-hobby/images/favicon.ico`、`theme/buybuycoms-hobby/header.php`、`WORK-LOG.md`
- 未完了事項: ブラウザでのアイコン表示確認。
- 次回の着手点: キャッシュを更新して、ブラウザのタブおよびブックマークでファビコンが表示されることを確認する。

## 2026-09-07 Localテーマのジャンクションを復旧

- 状態: 完了
- 実施内容: Local管理画面からのテーマアップロード後に作業フォルダ側のテーマが空となり、ジャンクションが消失していることを確認。Local側に残ったテーマ本体を作業フォルダへ復元し、最新コミットとの全193追跡ファイルのハッシュ照合で欠損・内容差分ともに0件を確認した。Local側の通常フォルダはバックアップへ移動して保持した上で、作業フォルダを参照するジャンクションを再作成した。
- 主な確認対象: `theme/buybuycoms-hobby/`、`C:\Users\yamag\Local Sites\test-hobby\app\public\wp-content\themes\buybuycoms-hobby/`
- バックアップ: `C:\Users\yamag\Local Sites\test-hobby\app\public\wp-content\themes\buybuycoms-hobby.backup-20260907/`
- 未完了事項: Local管理画面と公開画面でテーマが通常どおり認識・表示されるかの確認。
- 次回の着手点: Localを再読み込みし、テーマ有効化状態と最新変更（ファビコン・リンクカード）を確認する。

## 2026-09-07 本番エディターの内部リンクカード表示を調査

- 状態: 原因特定
- 実施内容: 本番エディターのカード表示崩れを確認。`add_editor_style()`では`tokens.css`と`editor-style.css`だけを読み込み、カード定義を持つ`component.css`は`enqueue_block_editor_assets`だけで読み込んでいるため、本文iframe内へ届かないWordPress環境では生のリンクと画像だけが表示される。あわせて、ジャンルカードの`No Image`は本番の`genre-mv`が未設定、またはACF／タームメタが未移行・未有効である場合のフォールバック表示であることを確認した。
- 主な確認ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/inc/setup.php`、`theme/buybuycoms-hobby/asset/css/editor-style.css`
- 未完了事項: `component.css`をエディターiframeへ読み込む修正、本番のACF有効化・`genre-mv`データ確認。
- 次回の着手点: エディター用スタイル読込を修正し、LEGOタームの`genre-mv`とメディアデータを本番で確認する。

## 2026-09-07 エディター内リンクカードのレイアウト崩れを修正

- 状態: 完了
- 実施内容: ブロックエディター本文iframeへ`component.css`を読み込むよう、`add_editor_style()`へ追加した。公開側と同じカード定義がエディター本文でも適用されるため、画像・タイトル・ボタンがカードレイアウトで表示される。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/setup.php`、`WORK-LOG.md`
- 未完了事項: 本番エディターでの実表示確認。
- 次回の着手点: 本番環境でコラムとジャンルのリンクカードを開き、カードレイアウトが公開側と整合することを確認する。

## 2026-09-07 内部リンクカードブロック名を変更

- 状態: 完了
- 実施内容: エディターのブロック挿入画面で表示する名称を「ページ内リンクカード」から「サイト内リンクカード」へ変更した。ブロック識別子は変更していないため、既存の挿入済みブロックへの影響はない。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/js/blocks/internal-link-card.js`、`WORK-LOG.md`
- 未完了事項: WordPress管理画面での表示確認。
- 次回の着手点: ブロック挿入画面で「サイト内リンクカード」と表示されることを確認する。

## 2026-09-07 ファビコンをHBロゴへ更新

- 状態: 完了
- 実施内容: 指定された`favicon.png`を元に、16・32・48・64・128・192・256pxを収録するマルチサイズICOへ変換し、既存の`favicon.ico`を置き換えた。共通ヘッダーは同ファイルを参照済みのため、追加のテンプレート変更は不要。
- 主な変更ファイル: `theme/buybuycoms-hobby/images/favicon.ico`、`WORK-LOG.md`
- 未完了事項: ブラウザでの表示確認。
- 次回の着手点: キャッシュを更新して、ブラウザのタブおよびブックマークでHBロゴが表示されることを確認する。

## 2026-09-07 コラム画像をトリミングなしの全体表示へ変更

- 状態: 完了
- 実施内容: コラム詳細のアイキャッチとコラム一覧のサムネイルを、固定比率の表示領域内で`object-fit: contain`により全体表示するよう変更した。画像が領域より大きい場合は縦横比を保って縮小し、余白には`--hb-color-surface-thumbnail`を使用する。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`asset/css/tokens.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での縦長・横長アイキャッチの表示確認。
- 次回の着手点: コラム詳細と一覧で、画像が切り抜かれず、背景色付きの表示領域内に収まることを確認する。

## 2026-09-07 コラム画像の全体表示を強化

- 状態: 完了
- 実施内容: コラム詳細アイキャッチと一覧サムネイルの画像要素を表示領域の幅・高さ100%に固定し、`object-fit: contain`で領域内に必ず収めるよう変更した。詳細右カラムの関連記事・新着記事サムネイルにも同じ設定と`--hb-color-surface-thumbnail`背景を適用した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での縦長・横長アイキャッチの表示確認。
- 次回の着手点: コラム詳細のアイキャッチと右カラム、一覧サムネイルで、画像全体が領域内に収まることを確認する。

## 2026-09-07 コラムのサムネイル取得サイズを元画像へ変更

- 状態: 完了
- 実施内容: 一覧・関連記事・右カラムのコラムサムネイルで、切り抜き済みの可能性がある`thumbnail`、`medium`、`medium_large`ではなく、元画像を取得する`full`サイズを使用するよう変更した。既存の`object-fit: contain`と合わせ、画像全体を表示領域内に収める。
- 主な変更ファイル: `theme/buybuycoms-hobby/archive-column.php`、`theme/buybuycoms-hobby/single-column.php`、`theme/buybuycoms-hobby/template-parts/column/sidebar.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境での画像全体表示確認。
- 次回の着手点: 縦長のコラムアイキャッチで、一覧・詳細・右カラムのすべてに全身が表示されることを確認する。

## 2026-09-07 コラム画像のはみ出しを修正

- 状態: 完了
- 実施内容: 開発者ツールで、縦長画像が親要素の220×165pxに対して220×293pxで表示されていることを確認。`aspect-ratio`のみの親要素に対する画像の`height: 100%`は高さが確定しないため、親要素を相対配置、画像を`inset: 0`の絶対配置に変更した。`object-fit: contain`が確実に効き、画像全体を領域内へ縮小表示する。詳細アイキャッチ、一覧、関連記事、右カラムに適用した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 検証: Localのコラム一覧とコラム詳細で、縦長・横長画像の親子サイズが一致し、アイキャッチと右カラムで画像全体が表示されることを確認した。
- 未完了事項: 本番反映後のキャッシュ環境での確認。
- 次回の着手点: 本番環境へアップロード後、スーパーリロードして同じコラム画像の表示を確認する。

## 2026-09-07 コラム一覧サイドバーの画像表示を統一

- 状態: 完了
- 実施内容: 一覧・詳細とも共通の`template-parts/column/sidebar.php`を使用していることを確認。ページごとに付与するclass接頭辞ごとのCSSに差があり、一覧側だけが`object-fit: cover`でトリミングする旧設定だったため、詳細側と同じ絶対配置・`object-fit: contain`・`--hb-color-surface-thumbnail`背景へ統一した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 検証: Localのコラム一覧サイドバーで、縦長画像が88×66pxの画像枠内に全体表示されることを確認した。
- 未完了事項: 本番反映後のキャッシュ環境での確認。
- 次回の着手点: 本番で一覧・詳細のサイドバーが同じ画像表示になることを確認する。

## 2026-09-07 サイト内リンクカードへコラム説明文を追加

- 状態: 完了
- 実施内容: サイト内リンクカードで`column`を選択した場合だけ、投稿に個別登録されたAll in One SEOのメタディスクリプションをタイトル下へ出力するよう追加した。AIOSEOのAPIで取得し、未稼働時・旧データ形式では既知のメタキーを参照する。説明文はHTMLを除去して空白を整形し、50文字を超える場合は末尾を`…`で省略する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/template-parts/content/internal-link-card.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: AIOSEOが有効な本番または検証環境で、説明文の実データ表示確認。
- 次回の着手点: メタディスクリプションが50文字を超えるコラムを選択し、カードの省略表示を確認する。
# 2026-09-08 プロジェクト構成・進捗確認

- 状態: 確認完了
- 実施内容: 静的参照データ、WordPressテーマ本体、設計資料、完了チェックリスト、直近の作業ログを確認した。テーマはクラシックテーマとして主要テンプレート、テンプレートパーツ、アセット、フォーム・CSV・ブロック関連の責務別実装を備える。静的制作専用の`[data-hb-include]`および`include-components.js`はテーマPHP内で検出されなかった。
- 主な確認ファイル: `theme/buybuycoms-hobby/`、`WP-THEME-CONVERSION-PLAN.md`、`THEME-COMPLETION-CHECKLIST.md`、`theme/buybuycoms-hobby/PHASE-1-STATUS.md`
- 未完了事項: CPT／タクソノミー／ACFの登録主体と運用仕様の文書化、SMTPを含むフォームの実環境検証、エディター・レスポンシブ・空データ・境界値・公開前チェックの実表示確認。PHP CLIがこの実行環境で利用できず、今回の構文再検査は未実施。
- 次回の着手点: Localまたは本番相当のWordPress環境で、未確認項目を優先度順に実画面検証する。
# 2026-09-08 サイト内リンクカードのジャンル説明文表示

- 状態: 完了
- 実施内容: カスタムブロック「サイト内リンクカード」で`genre`を選択した場合、タームのカスタムフィールド`genre-excerpt`を説明文として表示するよう追加した。ACFが利用できない環境ではタームメタをフォールバックとして参照する。コラム用説明文と同様にHTML・連続空白を除去し、50文字を超える場合は末尾を`…`で省略する。未入力時は説明文を出力しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/template-parts/content/internal-link-card.php`、`WORK-LOG.md`
- 未完了事項: WordPress実行環境で、`genre-excerpt`が入力済み・空・51文字以上の場合の表示確認。
- 次回の着手点: ジャンルを選択したリンクカードをエディターと公開画面で開き、説明文表示と省略位置を確認する。
# 2026-09-08 目次リンクに連動したコラム用買取方法タブの表示

- 状態: 完了
- 実施内容: Table of Contents Plusが生成する見出しアンカーを押した際、対象の`h3`を含むコラム用買取方法カードが非表示であれば、対応するタブを先に開く処理を追加した。目次リンクのクリック時、URLハッシュの変更時、ハッシュ付きURLを直接開いた場合に対応する。スクロール位置の余白はテーマ側で追加せず、プラグイン設定で管理する。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/js/component.js`、`WORK-LOG.md`
- 未完了事項: Localのスマホ幅で、TOC+の「宅配買取」「出張買取」「店頭買取」各リンク、ハッシュ付きURLの直接表示、ブラウザ履歴での動作確認。
- 次回の着手点: TOC+の固定ヘッダーオフセット設定後、上記の実機相当テストを行う。

# 2026-09-09 コラム用買取方法カードの見出し順を変更

- 状態: 完了
- 実施内容: カスタムブロック「買取方法（コラム用）」で使用する`column-auto-tabs`バリエーションに限り、各カードの見出し（`h3`）をイメージ画像より先に出力するよう変更した。通常ページ用および確認ページの`column-tabs`バリエーションのカード順には影響しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`WORK-LOG.md`
- 未完了事項: WordPressのブロックエディターと公開画面におけるPC・モバイル表示確認。
- 次回の着手点: コラム本文へブロックを挿入し、各カードで見出しの直下に画像が表示されることを確認する。

# 2026-09-09 コラム用買取方法のおすすめバッジ重なりを修正

- 状態: 完了
- 実施内容: コラム用カスタムブロックの3列カード表示時だけ、宅配買取の「おすすめ」バッジを画像領域内の下端へ配置した。見出しを画像より前へ移動したことで発生した説明文との重なりを解消し、1列タブ表示となるスマホ幅の配置は変更していない。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPressのブロックエディターと公開画面における表示確認。
- 次回の着手点: PC幅とスマホ幅で、宅配買取カードのバッジと本文が重ならないことを確認する。

# 2026-09-09 コラム用買取方法のおすすめバッジ位置を微調整

- 状態: 完了
- 実施内容: PC幅のコラム用買取方法カードにおける「おすすめ」バッジの下位置を`--hb-space-xs`から`--hb-space-2xs`へ変更した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPressのブロックエディターと公開画面における表示確認。
- 次回の着手点: PC幅で画像下端とおすすめバッジの余白を確認する。

# 2026-09-09 ジャンル個別ページのヒーローバッジ内余白を追加

- 状態: 完了
- 実施内容: カスタムタクソノミー`genre`の個別ページにあるヒーローバッジへ、12px相当の`--hb-space-sm`を全方向の内側余白として追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 未完了事項: WordPress環境でのPC・モバイル表示確認。
- 次回の着手点: ヒーローバッジ内の複数行テキストが円形の内側に適切な余白を保って収まることを確認する。

# 2026-09-10 プロジェクト現況確認

- 状態: 確認完了
- 実施内容: 静的参照データ、WordPressテーマ本体、テーマ化計画、直近の作業ログ、Git状態を確認した。テーマ本体には主要テンプレートおよび責務別の `inc/` 実装があり、作業ツリーの未追跡ファイルは配布用と見られる `theme/buybuycoms-hobby.zip` のみだった。
- 主な確認ファイル: `WP-THEME-CONVERSION-PLAN.md`、`WORK-LOG.md`、`theme/buybuycoms-hobby/`
- 未完了事項: WordPress実行環境でのレスポンシブ・ブロックエディター・フォーム送信・空データ・本番キャッシュを含む表示検証。
- 次回の着手点: 直近のUI変更（コラム用買取方法カード、ジャンルヒーローバッジ）をPC・モバイルの実画面で確認する。

# 2026-09-10 フッターの買取品目をgenreターム一覧へ変更

- 状態: 完了
- 実施内容: フッターの固定4リンクを廃止し、カスタムタクソノミー`genre`の全タームを取得して一覧表示するよう変更した。既存の`genre-order`メタによる並び順を再利用し、各項目は対応するタームアーカイブへリンクする。タクソノミーが未登録またはターム未登録の場合は、固定リンクを代替表示せず当該列を出力しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/footer.php`、`WORK-LOG.md`
- 検証: XAMPP同梱PHPによる`footer.php`の構文検証、およびGit差分の空白エラー確認を実施。
- 未完了事項: WordPress実行環境での実ターム数に応じたPC・モバイルのフッターレイアウト確認。
- 次回の着手点: `genre`の登録・並び順を管理画面で確認し、各リンク先とフッターの折り返し表示を確認する。

# 2026-09-11 プロジェクト現況確認

- 状態: 確認完了
- 実施内容: WordPressテーマの構成、進捗資料、直近の作業ログ、未完了マーカー、Git状態を確認した。テーマはクラシックテーマとして主要テンプレート、テンプレートパーツ、責務別の`inc/`、CSS・JavaScript・画像アセットを備える。未追跡ファイルは配布用の`theme/buybuycoms-hobby.zip`のみ。
- 主な確認ファイル: `theme/buybuycoms-hobby/`、`theme/buybuycoms-hobby/PHASE-1-STATUS.md`、`theme/buybuycoms-hobby/README.md`、`THEME-COMPLETION-CHECKLIST.md`
- 未完了事項: WordPress実行環境におけるPC・モバイル・エディター・空データ・境界値・フォーム配送・本番キャッシュの検証、およびCPT／タクソノミー／ACFの登録主体と運用手順の文書化。
- 次回の着手点: 直近のUI変更とフッターのgenreターム一覧を、WordPress実行環境でPC・モバイル表示およびリンク先を確認する。

# 2026-09-11 フッターリンクリストの2段レイアウト化

- 状態: 完了
- 実施内容: フッターのリンク領域を2段構成へ変更した。上段は`genre`タームを横並び・折り返しで表示する「買取品目」とし、下段は左から「サービス」「サポート」「会社情報」の3列に配置した。画面幅980px以下ではブランド情報とリンク領域を縦並びにし、640px以下では下段リンクを2列へ再配置する。タクソノミーまたはタームが未登録の場合は従来どおり買取品目欄を出力しない。
- 主な変更ファイル: `theme/buybuycoms-hobby/footer.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 検証: XAMPP同梱PHPで`footer.php`の構文検証、Git差分の空白エラー確認を実施。
- 未完了事項: WordPress実行環境で実ターム数に応じたPC・モバイルの折り返しと、フッターのリンク先を確認する。
- 次回の着手点: `genre`タームが多数ある状態で、上段の横並びと下段3列の表示をPC・モバイルで確認する。

# 2026-09-11 フッターサービスリンクの追加

- 状態: 完了
- 実施内容: フッター下段の「サービス」リンクリストへ、固定ページ`/reason/`の「選ばれる理由」と、コラムアーカイブ`/column/`の「コラム」を追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/footer.php`、`WORK-LOG.md`
- 検証: XAMPP同梱PHPによる`footer.php`の構文検証とGit差分の空白エラー確認を実施。
- 未完了事項: WordPress実行環境で追加リンクの遷移確認。
- 次回の着手点: フッターの全リンクをPC・モバイルで確認する。

# 2026-09-11 お客様の声の標準アバターをWebP化

- 状態: 完了
- 実施内容: 64px表示に対して過大だった1254px角・約759KBの標準アバターPNGを、128px角・品質82のWebPへ変換した。PHPの参照先をWebPへ切り替え、旧PNGを削除した。
- 主な変更ファイル: `theme/buybuycoms-hobby/images/icon/review-default-avatar.webp`、`theme/buybuycoms-hobby/images/icon/review-default-avatar.png`（削除）、`theme/buybuycoms-hobby/template-parts/common/customer-reviews.php`、`WORK-LOG.md`
- 検証: 生成WebPの形式・128px角・358Bを確認し、表示内容を目視確認。テーマ内の旧PNG参照が残っていないこと、`customer-reviews.php`のPHP構文、Git差分の空白エラーを確認。
- 未完了事項: WordPress実行環境で、お客様の声にアイキャッチが未設定の投稿を表示して確認する。
- 次回の着手点: 実画面で標準アバターの表示とネットワーク上のWebP配信を確認する。

# 2026-09-14 買取事例詳細の商品画像を全体表示へ変更

- 状態: 完了
- 実施内容: 買取事例詳細ページの商品画像を、既存の画像領域内で縦横比を維持したまま全体表示するよう変更した。画像領域に収まらない画像は`object-fit: contain`で縮小し、トリミングしない。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 検証: 対象セレクタがPC・モバイル双方で同じ`object-fit: contain`を使用すること、およびGit差分の空白エラーがないことを確認。
- 未完了事項: WordPress実行環境で縦長・横長の商品写真の表示確認。
- 次回の着手点: 買取事例詳細ページをPC・モバイルで開き、写真全体が画像領域内に収まることを確認する。

# 2026-09-14 ACF設定エクスポートの保管

- 状態: 完了
- 実施内容: ACF管理画面から書き出した一括エクスポートJSONをプロジェクト内へ原本のまま保存した。フィールドグループ5件、タクソノミー2件、カスタム投稿タイプ4件を確認し、復元方法とLocal JSONとの違いをREADMEへ記録した。
- 主な変更ファイル: `config/acf-export/acf-export-2026-09-14.json`、`config/acf-export/README.md`、`WORK-LOG.md`
- 検証: JSON構文、11件の設定項目、コピー元と保存先のSHA-256一致、機密情報を示す代表的な文字列がないことを確認した。
- 未完了事項: ACF Local JSONの導入、および別WordPress環境でのインポート確認。
- 次回の着手点: 必要に応じてテーマ内に`acf-json`を導入し、設定を個別JSONとしてGit管理する。

# 2026-09-15 プロジェクト現況確認

- 状態: 確認完了
- 実施内容: プロジェクト構成、Git状態、テーマ化計画、進捗資料、完了チェックリスト、ACF設定バックアップ、配布ZIPを確認した。クラシックテーマ本体には主要テンプレート、共通パーツ、責務別の`inc/`、CSS・JavaScript・画像が揃っている。XAMPP同梱PHPでテーマ内48ファイルを構文検査し、エラーがないことを確認した。配布ZIPはテーマ本体193ファイルとファイル件数・サイズが一致した。
- 主な確認ファイル: `theme/buybuycoms-hobby/`、`WP-THEME-CONVERSION-PLAN.md`、`THEME-COMPLETION-CHECKLIST.md`、`theme/buybuycoms-hobby/PHASE-1-STATUS.md`、`theme/buybuycoms-hobby/README.md`、`config/acf-export/README.md`、`theme/buybuycoms-hobby.zip`
- 未完了事項: 完了チェックリストは確認済み80件・未確認290件。WordPress実行環境でのPC・モバイル、エディター、空データ・境界値、フォーム配送、本番キャッシュの検証が残る。CPT・タクソノミー・ACFの登録主体と運用仕様、最低対応バージョン等の文書化も未完了。テーマ内には`placehold.co`参照が残り、`header.php`にはGTMのインラインスクリプトがある。Git上の未追跡ファイルは配布用ZIPのみ。
- 次回の着手点: WordPress実行環境で直近のUI変更と主要導線をPC・モバイルで確認し、空データ・境界値・メール送信を優先して完了チェックリストを更新する。あわせてACFエクスポートを基に登録主体と復元・運用手順を文書化する。

# 2026-09-15 FAQの送料無料条件に関する注意書きを追加

- 状態: 完了
- 実施内容: 質問「送料・査定料・返送料は本当に無料ですか？」の既存回答後に改行を加え、「※ただし、査定合計5,000円未満時、送料及び返送料は無料対象外となりますのでご注意ください。」を追記した。対象質問があるトップ、買取方法、買取品目一覧、買取実績一覧・詳細の静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/front.html`、`pages/page-flow.html`、`pages/page-genre-list.html`、`pages/archive-purchase-record.html`、`pages/single-purchase-record.html`、`theme/buybuycoms-hobby/front-page.php`、`theme/buybuycoms-hobby/page-flow.php`、`theme/buybuycoms-hobby/page-genre-list.php`、`theme/buybuycoms-hobby/archive-purchase-record.php`、`theme/buybuycoms-hobby/single-purchase-record.php`、`WORK-LOG.md`
- 検証: 対象質問を含む10ファイルすべてに注意書きが1件ずつ存在すること、変更したPHP 5ファイルの構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境で、FAQを展開した際の改行位置とPC・モバイル表示を確認する。
- 次回の着手点: 対象5画面のFAQを開き、注意書きが既存回答の次行に表示されることを確認する。

# 2026-09-15 店頭買取の営業時間に関するFAQ回答を更新

- 状態: 完了
- 実施内容: 質問「店頭買取の営業時間を教えてください。」の回答を「持込は10:00～17:00で買取可能です。あらかじめフォームまたはお電話にてご予約が必要となります。」へ差し替えた。FAQ専用ページの静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-faq.html`、`theme/buybuycoms-hobby/page-faq.php`、`WORK-LOG.md`
- 検証: 指定した回答が2ファイルへ反映され、旧回答が残っていないこと、`page-faq.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境でのFAQ展開表示確認。
- 次回の着手点: FAQページで対象項目を展開し、営業時間と予約案内が正しく表示されることを確認する。

# 2026-09-15 プライバシーポリシーの返送条件を更新

- 状態: 完了
- 実施内容: プライバシーポリシーページの「返送について」にある「以下の場合、返送は着払いとなります。」の箇条書きへ、「査定合計5,000円未満時」を追加した。静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-privacy.html`、`theme/buybuycoms-hobby/page-privacy.php`、`WORK-LOG.md`
- 検証: 追加項目が2ファイルへ反映されていること、`page-privacy.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: プライバシーポリシーページをPC・モバイルで開き、追加項目の箇条書き表示を確認する。

# 2026-09-15 プライバシーポリシーの連絡方法を更新

- 状態: 完了
- 実施内容: プライバシーポリシーページの「連絡方法について」にある連絡手段の記述を、「ご登録をいただいたパソコン・携帯電話へメールまたはお電話にてご連絡致します。」へ変更した。静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-privacy.html`、`theme/buybuycoms-hobby/page-privacy.php`、`WORK-LOG.md`
- 検証: 修正文が2ファイルへ反映され、旧文が残っていないこと、`page-privacy.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境での表示確認。
- 次回の着手点: プライバシーポリシーページを開き、「連絡方法について」の文章が正しく表示されることを確認する。

# 2026-09-15 宅配買取フォームのスマホ用段ボール画像を修正

- 状態: 完了
- 実施内容: 宅配買取で「買取キットを請求する」を選択した際の段ボールサイズ画像について、WordPressテンプレートのスマホ用`source`に残っていた静的HTML用相対パスを、`get_theme_file_uri()`で生成するテーマ画像URLへ変更した。画面幅767px以下では`box-sizes-sp.webp`、それより広い画面では従来どおり`box-sizes.webp`を表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 検証: スマホ用画像ファイルがテーマ内に存在すること、テーマPHP内に`../images/`形式の画像参照が残っていないこと、`page-contact.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境のスマホ幅で、フォーム操作後に画像が正常表示されることの確認。
- 次回の着手点: 767px以下で宅配買取、10点以上、買取キット希望の順に選択し、`box-sizes-sp.webp`が404にならず表示されることを確認する。

# 2026-09-15 宅配買取フォームの段ボール重量目安を追加

- 状態: 完了
- 実施内容: 宅配買取フォームの「段ボールのサイズと枚数を選択してください」画面で、各サイズの寸法に続けて内容量の上限目安を追加した。Sは10kg未満、Mは15kg未満、Lは20kg未満、LLは25kg未満とし、静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-contact.html`、`theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 検証: 4サイズの重量注記が2ファイルへ反映され、寸法のみの旧表記が残っていないこと、`page-contact.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境でのPC・モバイル表示確認。
- 次回の着手点: 宅配買取で買取キット希望まで進み、各行の寸法・重量注記と枚数選択欄がPC・モバイルで崩れないことを確認する。

# 2026-09-15 コラム用「買取実績」カスタムブロックを追加

- 状態: 実装完了
- 実施内容: `column`本文で使用する動的ブロック「買取実績（コラム用）」を追加した。設置コラムに紐づく`genre`と一致する公開済み`purchase-record`を新着順で最大6件表示する。個別指定した実績を先頭に表示し、6件未満の場合は重複を除いて新着実績で補完する。表示対象がない場合は「実績がありません」と出力する。編集画面にはREST APIを利用した検索付きプルダウンを設け、候補にタイトルと`item-price`を表示し、最大6件まで指定・削除できるようにした。カードは既存の買取実績テンプレートパーツを再利用し、このブロックに限りPC3列・スマホ2列で表示する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/asset/js/blocks/column-purchase-records.js`、`theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/README.md`、`WORK-LOG.md`
- 検証: 変更したPHPファイルの構文検査、ブロックJavaScriptの構文検査、Git差分の空白エラー確認を実施した。選択IDは公開済み買取実績に限定し、重複除外・最大6件・表示順保持・空状態をコード上で確認した。
- 未完了事項: WordPressブロックエディターでの検索・追加・削除・保存・再編集、`genre`未設定／1件／複数件、買取実績0件／6件未満／6件以上、個別指定0〜6件の実データ検証。PC・スマホの実表示確認。保管中のACFエクスポートでは`genre`の対象に`purchase-record`が設定され、`column`投稿タイプ側のタクソノミーにも`genre`が設定されていることを確認済みだが、別環境へ復元後の関連付けは未確認。
- 次回の着手点: `genre`が設定されたコラムへブロックを挿入し、自動6件、個別指定と新着補完、空状態、PC3列・スマホ2列を順に確認する。

# 2026-09-15 コラム用買取実績ブロックのエディター内ボタン表示を修正

- 状態: 完了
- 実施内容: ブロックエディターではフロント用リセットCSSを読み込まないため、買取実績カードのボタンがcontent-box扱いとなり、`width: 100%`にパディングが加算されてカード外へはみ出していた。カードボタンへ`box-sizing: border-box`を追加し、エディター共通リンクスタイルに上書きされていたボタンの文字色と下線もエディター内で補正した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 検証: 対象セレクタの詳細度とCSS読込構成を確認し、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPressブロックエディターでの修正後の目視確認。
- 次回の着手点: コラム編集画面を再読み込みし、各カードの「査定を申し込む」ボタンがカード幅に収まり、白文字・下線なしで表示されることを確認する。

# 2026-09-15 FAQ専用ページの無料条件に関する注意書きを追加

- 状態: 完了
- 実施内容: よくあるご質問ページの質問「本当に無料なの？」の既存回答後に改行を加え、「※ただし、査定合計5,000円未満時、送料及び返送料は無料対象外となりますのでご注意ください。」を追記した。静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-faq.html`、`theme/buybuycoms-hobby/page-faq.php`、`WORK-LOG.md`
- 検証: 対象回答の直後へ改行と注意書きが反映されていること、`page-faq.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境でのFAQ展開表示確認。
- 次回の着手点: よくあるご質問ページで「本当に無料なの？」を展開し、注意書きが既存回答の次行に表示されることを確認する。

# 2026-09-15 FAQ専用ページの送料条件に関する注意書きを追加

- 状態: 完了
- 実施内容: よくあるご質問ページの質問「本当に送料は無料なの？」の既存回答後に改行を加え、「※ただし、査定合計5,000円未満時、送料及び返送料は無料対象外となりますのでご注意ください。」を追記した。静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-faq.html`、`theme/buybuycoms-hobby/page-faq.php`、`WORK-LOG.md`
- 検証: 対象回答の直後へ改行と注意書きが反映されていること、`page-faq.php`にPHP構文エラーがないこと、Git差分に空白エラーがないことを確認した。
- 未完了事項: WordPress実行環境でのFAQ展開表示確認。
- 次回の着手点: よくあるご質問ページで「本当に送料は無料なの？」を展開し、注意書きが既存回答の次行に表示されることを確認する。

# 2026-09-15 コラム用買取実績ブロックの見出し階層を修正

- 状態: 完了
- 実施内容: コラム用「買取実績」ブロックへ、設置コラムの先頭`genre`名を使用した`h2`見出し「○○の買取価格表」を追加した。`genre`未設定時は「買取価格表」と表示する。ブロック内の各カードタイトルは`h3`から`p`へ変更し、既存classを維持して見た目を変えないようにした。共有テンプレートパーツにはタイトルタグ指定を追加し、コラム用ブロック以外の買取実績カードは従来どおり`h3`を使用する。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/README.md`、`WORK-LOG.md`
- 検証: コラム用ブロックが`card_title_tag`へ`p`を渡し、共有テンプレートのデフォルトが`h3`のままであることをコード上で確認した。変更したPHPの構文検査とGit差分の空白エラー確認を実施した。
- 未完了事項: WordPressブロックエディターと公開画面での`genre`名入り見出し、ジャンル未設定時の見出し、カードタイトルのHTML・スタイル確認。
- 次回の着手点: `genre`設定済み／未設定のコラムでブロックを表示し、見出し文言とカードタイトル要素を確認する。

# 2026-09-16 プロジェクト現状確認

- 状態: 調査完了
- 実施内容: プロジェクト構成、Git状態、デザインガイド、デザイントークン、WordPressテーマ変換計画、テーマREADME、第1段階検証状況、完成チェックリスト、主要テーマ基盤、未コミット差分を確認した。テーマは第1段階のPHPテンプレート化と主要データ連携まで実装済みで、実環境・境界値検証と運用仕様の確定が主な残作業であることを整理した。
- 主な変更ファイル: `WORK-LOG.md`（調査記録のみ）
- 検証: テーマ内PHP 48ファイルの構文検査、JavaScript 12ファイルの構文検査、`git diff --check`を実施し、すべて問題なし。`wp_head()`、`wp_body_open()`、`wp_footer()`、`language_attributes()`、`body_class()`の実装と、WordPress側に`include-components.js`依存がないことを確認した。
- 未完了事項: WordPress実行環境でのPC・モバイル表示、操作、メール、空データ・境界値、エディター表示の検証。CPT・タクソノミー・ACFの登録主体、対応バージョン、公開・ロールバック手順等の運用仕様確定。`screenshot.png`、`theme.json`、`comments.php`、`searchform.php`は未配置で、採用要否の判断が必要。`placehold.co`の仮画像と暫定リンクが残る。
- 次回の着手点: コラム用「買取実績」ブロックの実データ検証を行い、その後に主要画面のPC・モバイル表示、404・コンソール・`WP_DEBUG`、フォーム送信を順に確認する。

# 2026-09-16 宅配買取フォームの段ボール重量注記を太字化

- 状態: 完了
- 実施内容: 宅配買取で買取キットを選択した際に表示される段ボールリストについて、S・M・L・LL各サイズの「※内容量は○kg未満」という重量注記を`strong`要素へ変更し、寸法表記と区別して太字表示されるようにした。静的HTMLとWordPressテンプレートを同時に更新した。
- 主な変更ファイル: `pages/page-contact.html`、`theme/buybuycoms-hobby/page-contact.php`、`WORK-LOG.md`
- 検証: 4サイズの重量注記が両ファイルで`strong`要素になっていること、`page-contact.php`のPHP構文、Git差分の空白エラーを確認した。
- 未完了事項: WordPress実行環境でのPC・モバイル表示確認。
- 次回の着手点: 宅配買取フォームで買取キット選択まで進み、4サイズすべての重量注記が太字で表示されることを確認する。

# 2026-09-17 スマホ全画面共通の固定CTAを追加

- 状態: 完了
- 実施内容: 姉妹サイトの参考画像を基に、電話CTAを除いた「WEB査定」「LINE査定」の2分割固定CTAをスマホ表示へ追加した。WEB査定は既存のブランドオレンジ、LINE査定は既存のLINEグリーンとLINEアイコンを使用した。WordPressでは`footer.php`から共通テンプレートパーツを読み込み、全テンプレートへ適用した。静的確認用の`components/footer.html`にも同じ構成を反映した。固定CTAに隠れない本文下余白、端末セーフエリア、フォーカス表示、PC非表示を実装し、配布用テーマZIPを再生成した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/mobile-fixed-cta.php`、`theme/buybuycoms-hobby/footer.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`components/footer.html`、`asset/css/component.css`、`theme/buybuycoms-hobby.zip`、`design-qa.md`
- 検証: PHP構文、Git差分の空白エラー、390px相当のモバイル表示、1024pxのPC非表示、WEB査定リンク遷移、LINEリンク先、ブラウザコンソールエラー0件を確認した。参考画像と実装の比較結果は`design-qa.md`へ記録し、`final result: passed`とした。配布ZIP内の195ファイルがテーマ本体のファイル数と一致し、新規固定CTAテンプレートを含むことを確認した。
- `THEME-COMPLETION-CHECKLIST.md`: 今回の変更に関係するスマホ表示、リンク、アクセシビリティ、共通パーツ化を確認。テーマ全体の完成チェックは未実施。
- 未完了事項: WordPress実行環境および実機iPhone/Androidでの表示確認。
- 次回の着手点: WordPress環境で主要テンプレートを開き、固定CTAの全ページ表示、端末セーフエリア、フォーム／LINE遷移を実機確認する。

# 2026-09-17 固定CTAのグラデーションを既存CTAへ統一

- 状態: 完了
- 実施内容: 固定CTAのオレンジとLINEグリーンを、既存のフッターCTA・パーツCTAで使用している縦グラデーションへ変更した。重複していたグラデーション値を`--hb-gradient-cta-orange`と`--hb-gradient-cta-line`へ共通トークン化し、既存CTAと固定CTAの両方から参照する構成に整理した。配布用テーマZIPも再生成した。
- 主な変更ファイル: `asset/css/tokens.css`、`asset/css/component.css`、`theme/buybuycoms-hobby/asset/css/tokens.css`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby.zip`、`design-qa.md`、`WORK-LOG.md`
- 検証: スマホプレビューで両ボタンの縦グラデーションを目視し、計算済み`background-image`が共通トークンの値と一致すること、ブラウザコンソールエラーがないことを確認した。配布ZIP内の195ファイルがテーマ本体と一致し、更新後のグラデーショントークンを含むことを確認した。
- 未完了事項: WordPress実行環境および実機での表示確認。
- 次回の着手点: 実機でグラデーションの見え方と屋外・低輝度環境での白文字コントラストを確認する。

# 2026-09-17 フォームページでスマホ固定CTAを非表示

- 状態: 完了
- 実施内容: 買取申し込みフォームでは画面下部の固定CTAを表示しないようにした。WordPressでは`contact`固定ページまたは`page-contact.php`使用時に固定CTAテンプレートの出力を停止し、フォームページでは固定CTA用の下余白も解除した。静的確認ページにも同じ非表示状態を反映した。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/mobile-fixed-cta.php`、`theme/buybuycoms-hobby/asset/css/page.css`、`pages/page-contact.html`、`asset/css/page.css`、`WORK-LOG.md`
- 検証: `page-contact.html`のスマホ表示で固定CTAが非表示かつ`body`下余白が0であること、トップページでは引き続き固定CTAが表示されること、変更したPHPの構文とGit差分の空白エラーを確認した。
- 未完了事項: WordPress実行環境での条件分岐確認。
- 次回の着手点: WordPressのフォームページとその他の主要ページをスマホ幅で開き、フォームだけ非表示になることを確認する。
# 2026-09-24 コラム用買取方法ブロックの見出し削除

- 状態: 完了
- 実施内容: カスタムブロック「買取方法（コラム用）」の表示から「あなたに合わせて選べる、3つの買取方法」の見出しを削除した。共通テンプレートへ見出し表示の切り替えを追加し、ブロック経由の出力だけで見出しを非表示にしているため、確認ページなど他の利用箇所の見出しは維持される。
- 主な変更ファイル: `theme/buybuycoms-hobby/inc/blocks.php`、`theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`WORK-LOG.md`
- 未完了事項: WordPressのブロックエディターと公開画面で、見出しがなくカード表示とタブ操作が維持されることの確認。
- 次回の着手点: コラム本文内の対象ブロックをPC・モバイル幅で確認する。

# 2026-09-24 コラム用買取方法ブロックのカード名をspanへ変更

- 状態: 完了
- 実施内容: カスタムブロック「買取方法（コラム用）」の各カード名（宅配買取・出張買取・店頭買取）を`h3`から`span`へ変更した。既存の`hb__p-method-title` classを維持し、`display: block`を追加して従来の見出しと同じレイアウト・余白・文字スタイルを保持した。ほかのバリエーションで使用する`h3`は変更していない。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-methods.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`WORK-LOG.md`
- 未完了事項: WordPressのブロックエディターと公開画面で、PC・モバイルのカード名の表示確認。
- 次回の着手点: コラム本文内の対象ブロックをPC・モバイル幅で開き、各カード名の見た目とタブ操作を確認する。

# 2026-09-24 コラム詳細ページのモバイル横はみ出しを修正

- 状態: 実装完了
- 実施内容: 公開中のコラム詳細ページを375px幅で調査し、Table of Contents Plusの`#toc_container`が`display: table`の最小幅で460pxまで広がり、本文グリッド全体を押し広げていることを特定した。モバイル時は本文グリッドの列を`minmax(0, 1fr)`で縮小可能にし、目次を幅100%のblock要素へ変更して、記事カード内に収まるようにした。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`WORK-LOG.md`
- 検証: 公開ページ相当の375px幅で、本文列が326px幅、目次を含む記事内容がその幅を超えていないことを確認する。
- 未完了事項: テーマを適用した公開環境でキャッシュを更新後、実機スマホ幅での目視確認。
- 次回の着手点: 公開環境で本修正を反映し、当該コラムと目次を含む他コラムで横はみ出しがないことを確認する。

# 2026-09-25 モバイルメニューモックのスタンドアロン化

- 状態: 完了
- 実施内容: クライアント確認用のモバイルメニューモックを、HTMLファイル単体で表示できるスタンドアロン版として生成した。デザイントークンCSSをHTML内へ展開し、ロゴ画像をPNGのData URIとして埋め込んだ。元のモックは変更せず、再生成用PowerShellスクリプトを追加した。
- 主な変更ファイル: `test/header-mobile-menu-mock-standalone.html`、`tools/build-header-mobile-menu-standalone.ps1`、`WORK-LOG.md`
- 検証: スタンドアロン版に親ディレクトリを参照するCSS・画像URLが残っていないこと、トークンCSSとロゴ画像が埋め込まれていること、390px幅のブラウザ上でロゴ表示とメニューの開閉が動作すること、コンソール警告・エラーがないことを確認した。
- 未完了事項: クライアント側の利用ブラウザでの表示確認。
- 次回の着手点: 元モックのCSSまたはロゴを更新した場合は、`tools/build-header-mobile-menu-standalone.ps1`を再実行して配布用HTMLを更新する。

# 2026-09-25 モバイルメニューモック内CTAの配置調整

- 状態: 完了
- 実施内容: `header-mobile-menu-mock.html`のメニュー内CTAが画面下端に寄りすぎないよう、ヘッダーとナビゲーションの下に残る余白領域の中央へ配置するグリッド構成へ変更した。クライアント送付用のスタンドアロン版は変更していない。
- 主な変更ファイル: `test/header-mobile-menu-mock.html`、`WORK-LOG.md`
- 検証: 390×844pxと375×667pxでメニューを開き、CTAの中心がナビゲーション下の余白領域の中心と一致すること、短い画面でもCTAがドロワー内に収まること、メニューの開閉が維持されること、コンソール警告・エラーがないことを確認した。
- 未完了事項: クライアント側の利用端末での表示確認。
- 次回の着手点: 必要に応じて実機の画面高に合わせてCTA位置を微調整する。

# 2026-09-25 モバイルヘッダーメニューをWordPressテーマへ反映

- 状態: 実装完了
- 実施内容: クライアント確認済みのモバイルヘッダーと右側ドロワーメニューをWordPressテーマへ移植した。既存の`primary`メニューをPC・モバイルで共用しつつ、モバイル側のメニュー項目IDを省略して重複IDを防止した。無料査定CTAはナビゲーション下の残り余白の縦中央に配置し、背景タップ、閉じるボタン、Escキー、リンク選択、PC幅への切り替えで閉じる処理、フォーカス復帰、背景スクロール抑止を追加した。
- 主な変更ファイル: `theme/buybuycoms-hobby/header.php`、`theme/buybuycoms-hobby/inc/template-functions.php`、`theme/buybuycoms-hobby/asset/css/component.css`、`theme/buybuycoms-hobby/asset/js/component.js`、`WORK-LOG.md`
- 検証: PHP構文とGit差分の空白エラーを確認した。テーマ本体のCSS・JavaScriptを読み込む確認ページを使い、390×844pxでCTAが残り余白の中央に配置されること、320×667pxでヘッダーが横にはみ出さないこと、背景タップとEscキーで閉じること、`aria-expanded`・`aria-hidden`・`inert`・bodyスクロール固定が正しく切り替わること、コンソール警告・エラーがないことを確認した。
- `THEME-COMPLETION-CHECKLIST.md`: 今回に関係する共通ヘッダー、WordPressメニュー、外部JavaScript化、モバイル表示、キーボード操作、フォーカス制御、ID重複防止を確認。テーマ全体の完成チェックは未実施。
- 未完了事項: 実際のWordPress環境で管理画面から割り当てた`primary`メニューの内容と実機表示を確認する必要がある。
- 次回の着手点: WordPress環境でログイン・未ログインの両方を確認し、管理バー表示時を含むモバイルドロワーの高さとリンク遷移を実機確認する。

# 2026-09-25 モバイルメニュー確認ファイルの整理

- 状態: 完了
- 実施内容: テーマへの反映完了後、クライアント確認用の`test`フォルダを削除した。削除済みHTMLを参照するスタンドアロン生成スクリプトも不要になったため削除し、テーマ本体だけで完結する状態に整理した。
- 主な変更ファイル: `test/header-mobile-menu-mock.html`（削除）、`tools/build-header-mobile-menu-standalone.ps1`（削除）、`WORK-LOG.md`
- 検証: Git差分を確認し、テーマ実装に必要なファイルが削除対象へ含まれていないことを確認した。
- 未完了事項: なし。
- 次回の着手点: 実際のWordPress環境でモバイルヘッダーメニューを最終確認する。

# 2026-11-09 リポジトリのpullと同期確認

- 状態: 完了
- 実施内容: `main` を `origin/main` から fast-forward pull し、リモートの最新コミットとローカルの一致を確認した。
- 主な変更ファイル: `WORK-LOG.md`（作業記録）
- 検証: pull直後の作業ツリーはクリーン。`HEAD...origin/main` の左右コミット差はともに0件で、差分もなし。`git ls-remote` のリモートmainは `be237fc6f4a1a4ddaf213dd1f8d5898c02e2fe37`。
- 未完了事項: 作業ログの追記分はローカルの未コミット変更として残る。
- 次回の着手点: 作業ログを次回の適切なコミットに含める。

# 2026-11-09 コラム本文の長いURLの折り返し修正

- 状態: 実装完了
- 実施内容: コラム詳細の本文に `min-width: 0` と `overflow-wrap: anywhere` を追加し、長いURLや連続文字列が記事幅からはみ出さないようにした。静的見本にも同じ指定を反映した。
- 主な変更ファイル: `theme/buybuycoms-hobby/asset/css/page-static.css`、`pages/single-column.html`、`WORK-LOG.md`
- 検証: テーマの `single-column.php` が `the_content()` を該当class内に出力し、変更したCSSがテーマからenqueueされることを確認。Git差分を確認した。
- `THEME-COMPLETION-CHECKLIST.md`: コラム本文の長い文字列への対応を確認。テーマ全体の完成チェックは未実施。
- 未完了事項: 実際のWordPress記事とユーザーのブラウザでのPC・モバイル表示確認。
- 次回の着手点: 対象記事で長いURLを表示し、PC・モバイル両方の折り返しを確認する。

# 2026-12-17 本番のメディアURLとHTTPS転送を調査

- 状態: 公開環境からの確認完了
- 実施内容: 本番REST APIでホームURLがHTTPS、WordPressアドレスに対応する値がHTTPで返ることを確認。HTTPSで取得したトップ・コラム一覧のアップロード画像URLと公開メディアAPIの直近3件はいずれもHTTPS。
- 検証: HTTPのトップと画像サンプルは200を返し、HTTPSへ転送されなかった。HTTPの管理入口はHTTPのログイン画面へ転送された。テーマ内にアップロード先や添付URLのスキームを上書きする処理は見当たらなかった。
- 主な変更ファイル: `WORK-LOG.md`
- 未確認事項: ログイン後のメディア詳細、WordPressアドレスの設定元、アップロードURLの上書き、サーバー側の転送ルール。
- 次回の着手点: WordPress管理画面と本番設定でアドレスの設定元を確認し、修正後にメディアのコピーURLとHTTPからの転送を再検証する。

# 2026-12-20 TOP・ジャンル別の買取実績をランダム表示

- 状態: 実装完了
- 実施内容: 共通の買取実績カードにランダム順の任意指定を追加し、TOPページと各ジャンル詳細ページでのみ有効化した。対象ジャンルの絞り込みと最大8件の表示件数は維持し、その他の利用箇所は従来どおり公開日の新しい順とした。
- 主な変更ファイル: `theme/buybuycoms-hobby/template-parts/common/purchase-records.php`、`theme/buybuycoms-hobby/front-page.php`、`theme/buybuycoms-hobby/taxonomy-genre.php`、`docs/UPDATE-MANUAL.md`、`WORK-LOG.md`
- 検証: PHP構文、対象テンプレートからの引数、共通パーツを利用する他ページへの影響、Git差分を確認。
- `THEME-COMPLETION-CHECKLIST.md`: テーマ全体の完成チェックは未実施。
- 未確認事項: WordPress実行環境でのランダム表示と、ページキャッシュ有効時の更新タイミング。
- 次回の着手点: TOPと複数のジャンル詳細ページを再読み込みし、対象データの範囲内で表示内容が切り替わることを確認する。
