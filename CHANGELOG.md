<!-- markdownlint-configure-file {"MD024": {"siblings_only": true}} -->

# Changelog

このファイルはこのプロジェクトの主要な変更履歴を記録します。

運用方針:

- 形式は Keep a Changelog を参考
- バージョンは `v0.x.y` で管理
- 変更区分は `Added / Changed / Fixed` を基本とする
- v0.1.x までの記録は、v0.2.0 作成時に git 履歴から再構成したもの

## [v0.2.0] - 2026-12-13

### Changed

- 本文全体を「バイブコーディング」から「エージェンティック・コーディング」（AIエージェントが計画・実装・テストを担う開発）前提の記述へ更新（サイト名「ソフトウェア設計のことば」、公開URL、リポジトリ名は維持）
- ヒーローのタグを「Design for Agentic Coding」に変更し、title・description・OGP・Twitter Card・OGP画像（SVG）の文言を更新
- 「AIに伝える」の章：設計情報を渡す方法の表を更新し、ルールファイルの例を `.cursorrules` / Project Instructions から `AGENTS.md` / ツール別ルールファイル（`CLAUDE.md` など）へ変更
- ルールファイルの例に「設計文書の置き場所」「設計と食い違う場合は質問する」「マイグレーションは確認を取る」を追加
- 「匙加減」の章：エージェントの速さで無自覚な負債が積み上がる点と、省略箇所を設計文書に書き残す方法を追記
- Deep Dive プロンプトと用語コピー用プロンプトをエージェント前提の文面に更新
- 姉妹ガイドへのリンクの表示名を現在の名称に更新（Agentic Coding Preflight Guide、AI Coding Companion Guide）

### Added

- 名称変更の経緯と、バイブコーディング／エージェンティック・コーディングの違いの説明
- 導入に「エージェントは設計の空白を推測で埋める」「設計は検証の物差しになる」の説明
- データ設計の章に「データ構造の変更をエージェントに任せるとき」の注意
- システム構成の章に「構成を指定しないとエージェントが自分で選ぶ」の説明
- 「AIに伝える」の章に「ルールファイルと設計文書の書き分け」「設計を検証の物差しにする」「実装の前に計画と設計を突き合わせる」
- チェックリスト D・E に、エージェントが選んだ技術の把握、設計文書のファイル化、計画の照合、設計からの確認項目づくりを追加
- 用語索引に AGENTS.md、受入基準、コンテキスト、プランモードを追加
- Vibe Coding Security Guide へのリンク
- 参照元に AGENTS.md と Claude Code ドキュメント（CLAUDE.md / AGENTS.md）を追加
- `CHANGELOG.md` を新規作成

### Fixed

- canonical・OGP・Twitter Card・`robots.txt`・`sitemap.xml` の URL が誤った User Pages 形式（`oshirohiroki.github.io/`）になっていた問題を、実際の公開先 `hirokioshiro.github.io/software_design_guide/` に修正
- `404.html` の「トップページに戻る」リンクがユーザーサイトのルート（`/`）を指していた問題を修正
- 画面遷移図（Lv.2）の Mermaid の例が文法エラー（flowchart に存在しない `note:` 記法）で表示できなかった問題を修正
- Mermaid 記法の表で、`erDiagram;` / `stateDiagram-v2;` のように1行で書いた例がパースエラーになる問題を、改行した書き方に修正
- `sitemap.xml` の lastmod とフッターの最終更新日の不一致を解消

## [v0.1.1] - 2026-02-15

### Changed

- ガイド説明文と関連ガイドへのリンク（Vibe Coding Preflight Guide、AI Coding Guide）を更新
- title・メタ情報の文言を調整

## [v0.1.0] - 2026-02-14

### Added

- 公開用の静的サイト構成（`index.html`、`assets/css/main.css`、`assets/js/main.js`、OGP画像、`404.html`、`robots.txt`、`sitemap.xml`）
