# SEO・集客 変更ログ

Search Consoleで変更の前後を比べるための記録。変更は1つずつ入れて、2〜4週間あけて効果を見る。

## 基準値（2026/8/27〜11/26 の3か月・Search Console）

| 対象 | 表示 | クリック | CTR | 平均掲載順位 |
|---|---|---|---|---|
| サイト全体 | 508 | 24 | 4.7% | 9.8 |
| /hps-method.html | 415 | 7 | 1.7% | 7.8 |
| クエリ「hpsプログラム」 | 39 | 0 | 0% | 9.2 |
| クエリ「hps法」 | 28 | 1 | 3.6% | - |
| クエリ「hps 筋トレ」 | 21 | 0 | 0% | - |
| クエリ「hps トレーニング」 | 15 | 0 | 0% | - |
| /bench-100kg.html | 26 | - | - | 13.5 |
| /progressive-overload.html | - | 0 | - | 83.5 |

- 表示の97%以上が日本、77%がモバイル

## 変更履歴

### 2026-11-28 HPSコラム：冒頭にアプリ計画タブへの導線
- タイトル直下に「今すぐHPS計画を作る →」（`/?tab=plan`、GA4イベント `hps_app_click` / `from: article_top`）
- トップ紹介画面を「アプリを始める／使い方・機能を見る」の選択式に

### 2026-11-28 HPSコラム：タイトル・メタディスクリプション変更
- 旧タイトル: `HPS法とは?筋肥大・パワー・筋力を1週間で回す6週間プログラムを解説`
- 新タイトル: `HPSプログラムのやり方とメニュー表｜BIG3の重量で自動生成`
- h1: `HPSプログラム(HPS法)のやり方と6週間メニュー表`
- 説明文を「メニュー表を公開・1RMを入れるだけで自動計算」が先頭に来る形に変更
- sitemap.xml の lastmod を 2026-11-28 に更新
- **確認予定日: 2026-12-12（2週間後）、2026-12-26（4週間後）**
  - 見る指標: /hps-method.html の CTR（目標 3%以上）、「hpsプログラム」の順位とクリック

### 2026-11-28 X導線のUTM
- プロフィール・投稿のリンクにUTMを付与（値は下の表）

| 用途 | URL |
|---|---|
| プロフィールのリンク | `https://www.kintore-shinkaron.com/?utm_source=x&utm_medium=social&utm_campaign=profile` |
| 固定ポスト（HPS計画） | `https://www.kintore-shinkaron.com/?tab=plan&utm_source=x&utm_medium=social&utm_campaign=pinned` |
| 記録スクショの投稿 | `https://www.kintore-shinkaron.com/?utm_source=x&utm_medium=social&utm_campaign=post_record` |
| コラム告知の投稿 | `https://www.kintore-shinkaron.com/hps-method.html?utm_source=x&utm_medium=social&utm_campaign=post_column` |

- GA4での確認場所: レポート → 集客 → トラフィック獲得 → 「セッションのソース/メディア」が `x / social` の行。キャンペーン別は「セッションのキャンペーン」に切り替え
