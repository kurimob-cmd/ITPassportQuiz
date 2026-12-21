# ITパスポート 過去問 無料クイズ（ITPassportQuiz）

ITパスポート試験のIPA公開過去問（令和6年度）36問を、無料・登録不要で演習できる単一HTMLクイズアプリ。
ストラテジ系／マネジメント系／テクノロジ系 各12問、全問解説付き、分野別出題、忘却曲線（Leitner式）復習、計算問題用電卓付き。

- 公開URL（想定）: https://kurimob-cmd.github.io/ITPassportQuiz/
- GitHub（想定）: https://github.com/kurimob-cmd/ITPassportQuiz
- 構成: `index.html`（単一ファイル）+ `sitemap.xml` + このREADME

## 出典・利用条件

- 問題文・選択肢・正答: 独立行政法人情報処理推進機構（IPA）「令和6年度 ITパスポート試験 公開問題」より36問を収録。
  各問に「出典：令和6年度 ITパスポート試験 公開問題 問○」を明記。
  収録問番号: ストラテジ系 問1・2・3・6・8・9・11・14・15・16・18・19／マネジメント系 問36・37・38・39・40・42・44・45・47・50・51・53／テクノロジ系 問56・58・59・61・63・64・66・68・69・70・71・74
- 利用条件: IPAの試験問題は、教育目的など制度の意義に反しない範囲で、許諾・使用料不要で利用可。
  条件は出典明記（年度・試験区分・問番号）と、改変した場合はその旨の明記。
  出典: IPA「試験に関するよくある質問」 https://www.ipa.go.jp/shiken/faq.html
  調査メモ: `~/workspace/proactivity/shikaku-quiz-expansion-2026-12-21.md`
- 改変の明記: 本アプリでは表示の都合で (1) 選択肢の順序を毎回シャッフル、(2) 表形式の問題（問8）をテキスト表記に変換、している。
  その旨を各問の解説欄とフッター・説明セクションに明記済み。
- 解説は本アプリ独自に作成したもので、IPA公式の解説ではない。
- 著作権はIPAに帰属し、放棄されていない。

## 検索流入（SEO）対応

- title / meta description に「ITパスポート」「過去問」「無料」「解説」「登録不要」を含む
- canonical / OGP / Twitter Card / JSON-LD（WebApplication + FAQPage）
- 静的説明セクション（使い方・FAQ、日本語中心約800字＋英語1行）を素のHTMLで掲載
- `sitemap.xml` 同梱（公開URL想定で記載）

## repo作成手順（よし本人作業・未実施）

1. GitHubで新規リポジトリ `ITPassportQuiz` を作成（Public、README初期化なし）。
2. このフォルダの `index.html` / `sitemap.xml` / `README.md` をpushする。
3. Settings → Pages → Branch: `main` / `(root)` を有効化し、デプロイ成功と公開ページ表示を確認する。
4. リポジトリのAboutに公開URLと説明（例: 「ITパスポート過去問 無料クイズ｜IPA公開問題36問・解説付き」）を設定する。
5. 公開後、Google Search Console に `sitemap.xml` を送信する（任意）。

※ 本作業ではrepo作成・push・告知は行っていない。

## ルート一覧への追加案（`~/workspace/kurimob-cmd.github.io/index.html`、pushはしない）

現状: 資格試験セクションは「資格試験（1本）」で基本情報のみ、全40本表記。
追加時は次の変更案（公開・告知の許可が出てから反映）:

- 資格試験セクション見出し: `資格試験（1本）` → `資格試験（2本）`
- リストに1行追加:
  ```html
  <li><a href="https://kurimob-cmd.github.io/ITPassportQuiz/">ITパスポート 過去問クイズ</a><span>IPA公開過去問36問、分野別・解説・復習付き、無料</span></li>
  ```
- 全体本数の表記: meta description・本文の「全40本」→「全41本」、内訳「資格試験1本」→「資格試験2本」に合わせて更新。
- ルートの `sitemap.xml` に `https://kurimob-cmd.github.io/ITPassportQuiz/` を追加。
- ついでに確認: ルート一覧の基本情報の説明は「全171問」だが、現行アプリは全250問表記。追加作業の際に合わせて直すか要確認。

## 動作確認（2026-12-21）

- JS構文チェック・問題データ整合（36問、分野別12問ずつ、選択肢4つ、正解index範囲、出典明記）をスクリプトで検証済み。
- UIチェック: コントラスト4.5:1以上、タッチターゲット44px以上、aria属性、ズーム禁止なし（viewportに maximum-scale なし）、
  prefers-reduced-motion対応、スマホ幅（min(96vw,640px)・横スクロールなし）をコード上で確認。
