# Software Design Guide（ソフトウェア設計のことば）

AIエージェントに「作って」と言う前に、「こう作ってほしい」と言えるようになるための、非エンジニア向け設計ガイドです。画面設計・データ設計・状態遷移・システム構成と、それらをAIエージェントに伝え、結果を確かめる方法を扱います。

> v0.2.0 で、バイブコーディング前提の記述からエージェンティック・コーディング（AIエージェントが計画・実装・テストを担う開発）前提の記述へ更新しました。公開URLとリポジトリ名は、既存リンクを保つため変更していません（GitHub Pages の Project Pages はリポジトリ名変更時にURLが転送されないため）。

## 公開先

<https://hirokioshiro.github.io/software_design_guide/>

## ファイル構成

- `index.html`: 本文とコンテンツ構造
- `assets/css/main.css`: スタイル定義
- `assets/js/main.js`: インタラクション（コピー、目次ハイライト、チェック操作）
- `assets/images/ogp-default.svg`: OGP画像
- `404.html`: 404ページ
- `robots.txt`: クローラー制御
- `sitemap.xml`: サイトマップ
- `CHANGELOG.md`: 変更履歴

## 更新手順

1. 本文修正は `index.html` を更新
2. 見た目修正は `assets/css/main.css` を更新
3. 挙動修正は `assets/js/main.js` を更新
4. 公開日更新時は `sitemap.xml` の `lastmod` を更新
5. バージョンを上げるときは、フッターの表記・`CHANGELOG.md`・`sitemap.xml` の lastmod をそろえる

## ローカル確認

```bash
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開いて確認してください。

## 公開後チェック

- [ ] レイアウト崩れがない（PC幅・スマホ幅）
- [ ] 目次の現在地ハイライトが動作する
- [ ] Deep Dive と用語索引のコピーが動作する
- [ ] Mermaid 記法の例が、Mermaid の表示に対応したエディタで図として表示できる
- [ ] 外部リンク（姉妹ガイド、IPA、Mermaid、AGENTS.md など）に誤りがない
- [ ] 姉妹ガイドの表示名が、各ガイドの現在の正式名と一致している
- [ ] フッターのバージョンと `CHANGELOG.md` の最新バージョンが一致する

## 注意

- Project Pages（`https://hirokioshiro.github.io/software_design_guide/`）前提で、`index.html` の canonical / OGP / Twitter Card の URL、`sitemap.xml`、`robots.txt` を設定しています。
- クローラーが参照する `robots.txt` はホストのルート（`https://hirokioshiro.github.io/robots.txt`）のみです。このリポジトリの `robots.txt` は Project Pages では参照されないため、サイトマップを検索エンジンに伝えるには Search Console などで直接登録してください。
- 公開URLを変更する場合は、上記のファイルに加えて `404.html` の戻り先リンクも更新してください。

## 関連ガイド

- [Agentic Coding Preflight Guide](https://hirokioshiro.github.io/vibe_coding_preflight_guide/)
- [Vibe Coding Security Guide](https://hirokioshiro.github.io/vibe_coding_security_guide/)
- [AI Coding Companion Guide](https://hirokioshiro.github.io/ai_coding_guide/)
