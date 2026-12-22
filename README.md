# 数学教材ポータル（Imamu-Lab / Mathematics Learning Hub）

Imamu-Lab が提供する、授業・演習・研修で活用できる Web 数学教材のポータルサイトおよび教材HTML群の管理リポジトリです。

このファイルは、**生成AIを活用して教材の追加・修正を行う際の共通ガイドライン**としても機能します。作業をAIに依頼する際は、この `README.md` と対象ファイルをあわせて参照させてください。

---

## 1. 基本方針

- **既存URLの維持**: 公開済みの教材ファイル名は、授業資料や外部リンク切れを防ぐため**原則として変更・移動しない**。
- **現状のデザイン・表記の維持**: ポータル（`index.html`）のデザインシステム、カテゴリ構成、クレジット表記、更新履歴の仕組みは現状を維持する。
- **単一ファイル完結**: 各教材は原則として 1 つの `.html` ファイル内に HTML / CSS / JavaScript を収める。
- **最小限の変更**: 教材の追加・修正時は、依頼された箇所のみを変更し、無関係な教材やポータルの既存デザイン・文言を勝手に書き換えない。

---

## 2. ディレクトリ構成と共有ライブラリ

```text
/
├── index.html                  # ポータルサイト本体
├── README.md                   # 本ガイドライン
├── lib/
│   └── katex/                  # ローカル同梱の KaTeX（数式表示用）
│       ├── katex.min.css
│       └── katex.min.js
└── *.html                      # 各数学教材（ルート直下に配置）
```

### 共有ライブラリ・外部依存のルール
- 数式表示が必要な教材は、可能な限りローカルの `lib/katex/` を相対パスで読み込む。
  ```html
  <link rel="stylesheet" href="lib/katex/katex.min.css">
  <script src="lib/katex/katex.min.js"></script>
  ```
- ルート直下に教材を置く前提のため、参照パスは `./` または `lib/katex/...` を使用する（階層を変更しない）。
- 学校ネットワークやオフライン環境への配慮として、不要な外部 CDN への依存は避ける。
- KaTeX が読み込めない場合に備えた簡易フォールバック処理を入れることが望ましい（正規表現のエスケープ漏れ等に注意）。

---

## 3. 命名規則・表記ルール（現状維持＋新規基準）

### ファイル名
- **既存ファイル**: そのまま維持する（リネームしない）。
- **新規教材**: 原則として **小文字のケバブケース（ハイフン区切り）** を使用する。
  - 良い例: `quadratic-formula-practice.html`, `vector-addition-explorer.html`
  - 避ける例: 大文字混在、スペース、日本語、`v2` / `final` などのバージョン番号付きファイル名
  - 既存教材を大幅に作り直し、別教材として併設する場合のみ、内容を区別できる語句を追加する。

### タイトル・クレジット表記
- **ポータル (`index.html`)**:
  - サイト名: `Imamu-Lab` / `Mathematics Learning Hub`
  - `<title>`: `数学教材ポータル | Imamu-Lab`
  - フッター: `Mathematics Learning Hub` / `Created by Imamu-Lab`
- **教材HTML（Imamu-Lab 作成）**:
  - フッター表記は現状に合わせて `Produced by Imamu-Lab` を基本とする。
  - 教材内の `<title>` / `<h1>` と、ポータルのカードタイトルは可能な限り一致させる（既存教材の表記ゆれはそのまま維持してよい）。
- **他教員・外部制作者の教材を紹介する場合**:
  - 教材ファイル本体はオリジナルを尊重し、必要な環境対応（外部 CDN の無効化など）のみ最小限で行う（`Produced by Imamu-Lab` 表記は無理に追加しない）。
  - ポータルのカード内には、作成者表記として `<span class="card-author">作成：〇〇先生</span>` を付記する（Imamu-Lab 作成の教材には付記しない）。

### カテゴリとタグ
ポータルのカテゴリ構成（順序・`id`）は以下を維持する。

| カテゴリ名 | セクション `id` |
| --- | --- |
| 中学校 | `category-junior-high` |
| 数学Ⅰ | `category-math-1` |
| 数学Ⅱ | `category-math-2` |
| 数学Ⅲ | `category-math-3` |
| 数学A | `category-math-a` |
| 数学B | `category-math-b` |
| 数学C | `category-math-c` |
| その他 | `category-other` |

- **タグ書式**: `<span class="tag">カテゴリ ＞ 単元</span>`（全角の `＞` の前後に半角スペース1つ）
  - 例: `中学校 ＞ 1次関数`、`数学Ⅰ ＞ 2次関数`、`数学A ＞ 円順列`
- **ローマ数字表記**: `数学Ⅰ`, `数学Ⅱ`, `数学Ⅲ` は現状どおり環境依存文字のローマ数字を使用する。

---

## 4. 教材HTMLの作成・修正ガイドライン

### デザイン
- **ポータル (`index.html`)**: 既存のダークテーマ（`--bg: #07111f`, `--accent: #00d4ff` 等）を維持する。
- **教材本体**: 学習内容や視認性に合わせた自由なデザインでよい（例: 紙面風・グラフ用紙風など）。

### 品質・アクセシビリティ
- `<html lang="ja">` と `<meta name="viewport" content="width=device-width, initial-scale=1.0">` を必ず指定する。
- PC・タブレット・スマートフォンの画面幅で崩れないレスポンシブ設計にする。
- 動的なメッセージ更新箇所には `aria-live="polite"` を付与し、ボタンやフォームには適切なラベルを付ける。
- アニメーションを使う場合は、`@media (prefers-reduced-motion: reduce)` への配慮を入れる。

### 保守性（AIで修正しやすくするため）
- **新規教材では過度な 1 行圧縮（ミニファイ）を行わない**。HTML / CSS / JS は適切に改行・インデントし、役割ごとにコメントを添える。
- 1文字変数の多用を避け、意味が伝わる変数名・関数名を使う。
- 既存教材を修正する際は、必要な箇所だけ変更し、動作しているロジックを壊さない。
- `innerHTML` 等を使う場合は、ユーザー入力や外部データを未エスケープのまま埋め込まない。
- グローバル汚染を防ぐため、JavaScript は原則として即時関数（`(() => { "use strict"; ... })();`）で囲む。

---

## 5. ポータル（`index.html`）更新手順

教材を追加・更新する際は、**以下の 3〜4 点を必ずセットで確認**する。

### A. 新規教材を追加する場合
1. **教材カードの追加**
   - 該当カテゴリの `<div class="material-grid">` 内に追加する。
   - これまで **0教材** だったカテゴリへ追加する場合は、`<p class="empty-message">現在、掲載中の教材はありません。</p>` を `<div class="material-grid">...</div>` に置き換える。
   - カードテンプレート（通常 / Imamu-Lab 作成）:
     ```html
     <a
         class="card-link"
         href="./new-material-name.html"
         target="_blank"
         rel="noopener noreferrer"
         aria-label="教材名を新しいタブで開く"
     >
         <article class="card">
             <h3>教材名</h3>
             <p>
                 教材の概要（2〜3文程度。何を操作でき、何を視覚的に考察できるかを簡潔に記述）。
             </p>
             <span class="tag">カテゴリ ＞ 単元</span>
         </article>
     </a>
     ```
   - カードテンプレート（他教員・外部制作者の教材を紹介する場合）:
     - 単元タグと作成者表記を下端に横並び配置するため、`<div class="card-meta">` で囲む。
     ```html
     <a
         class="card-link"
         href="./new-material-name.html"
         target="_blank"
         rel="noopener noreferrer"
         aria-label="教材名を新しいタブで開く"
     >
         <article class="card">
             <h3>教材名</h3>
             <p>
                 教材の概要（2〜3文程度。何を操作でき、何を視覚的に考察できるかを簡潔に記述）。
             </p>
             <div class="card-meta">
                 <span class="tag">カテゴリ ＞ 単元</span>
                 <span class="card-author">作成：〇〇先生</span>
             </div>
         </article>
     </a>
     ```
2. **件数表示（`.category-count`）の更新**
   - 該当カテゴリの `<span class="category-count">○教材</span>` を実際のカード数に合わせる。
3. **更新履歴（`updateHistory` 配列）への追記**
   - `<script>` 内の `updateHistory` 配列の先頭へ追記する。
   - `date`: `"YYYY-MM-DD"` 形式（例: `"2026-12-22"`）
   - `materialId`: 新規教材は原則として **ファイル名から `.html` を除いた文字列** を使用する。
   - `title`: `「教材名」を追加しました。`
   - `description`: 教材の特徴を1〜2文で簡潔に記載（他教員・外部制作者の教材の場合は「〇〇先生作成の〜」のように作成者名を明記する）。
   - 補足: 同じ `materialId` が複数ある場合、最新日付の履歴だけが自動表示される仕様になっている。直近1か月以内（最低3件）が上部表示され、それ以前は自動でアーカイブに格納される。

### B. 既存教材を修正・更新した場合
- 機能追加や大きな修正を行った場合は、`updateHistory` に**既存と同じ `materialId`** で新しい日付のエントリを追加する（`title` は `「教材名」を更新しました。`）。
- 既存カードの説明文と実際の機能が食い違う場合は、カードの説明文も更新する。
- 既存の `materialId` が不明な場合は `index.html` の `updateHistory` 配列を確認して合わせる。

### C. 作業後の確認チェックリスト
- [ ] `index.html` の `href="./..."` と実際のファイル名が完全一致しているか
- [ ] 新しいタブで開く設定（`target="_blank" rel="noopener noreferrer"`）と `aria-label` が付いているか
- [ ] 該当カテゴリの `category-count` の数値が実際のカード数と一致しているか
- [ ] `tag` が `カテゴリ ＞ 単元` の書式になっているか
- [ ] `updateHistory` の `date` が `YYYY-MM-DD` 形式になっているか
- [ ] 既存教材の URL や他カテゴリのコードを意図せず変更していないか
- [ ] ブラウザで実際に開き、レイアウト崩れやコンソールエラーがないか確認したか

---

## 6. 生成AIを使う際のガイドライン

### AIが守るべき制約
1. 作業前に `README.md` と対象ファイルを確認する。
2. 依頼されていない既存教材・スタイル・文言のリファクタリングや表記変更を行わない。
3. `index.html` を更新する際は、必ず **カード・`category-count`・`updateHistory` の整合性** を検証する。
4. 作業完了時に、以下を箇条書きで簡潔に報告する。
   - 新規作成／変更したファイル名
   - `index.html` の更新箇所（カテゴリ名、変更前→変更後の件数、追加した `updateHistory` 内容）
   - 確認事項・注意点（KaTeX の利用有無、既知の制限など）

### コピペ用プロンプト例（新規教材の追加）
```text
README.md のガイドラインに従って、以下の新しい数学教材を追加してください。
既存教材のファイル名やポータルの既存デザイン・他カテゴリは変更しないでください。

【教材名】（ここに記入）
【カテゴリ / 単元】（例: 数学Ⅰ ＞ 2次関数）
【ファイル名案】（例: xxx-yyy.html ※未定なら命名規則に沿って提案）
【更新日】（YYYY-MM-DD）
【教材の概要・操作仕様】（ここに記入）
【KaTeXの利用】あり / なし

作業内容：
1. 新規教材 HTML の作成（単一ファイル完結、可読性を保って記述）
2. index.html の更新（カード追加、category-count 更新、updateHistory 追記）
3. README.md のガイドラインに沿った完了報告
```

### コピペ用プロンプト例（既存教材の修正）
```text
README.md のガイドラインに従って、以下の既存教材を修正してください。
対象ファイルと指定箇所のみ変更し、他の教材やポータルのデザインは変更しないでください。

【対象ファイル】（例: circular-permutation-explorer.html）
【修正内容】（ここに記入）
【更新履歴への追記】必要 / 不要（必要な場合の更新日: YYYY-MM-DD）
```

---

## 7. 現在の掲載教材一覧（参照用）

※ 教材の追加・削除時は必要に応じて更新してください。

### 中学校（8教材）
- `proportional-inverse-table-graph.html` — 比例・反比例の表からグラフをつくろう（`中学校 ＞ 比例・反比例`）
- `math_graph_lesson_responsive_table_text.html` — 対応表からグラフをつくろう（`中学校 ＞ 比例・反比例`）
- `microwave-heating-time.html` — 電子レンジの加熱時間を考えよう（`中学校 ＞ 比例・反比例`）
- `delayed-start-motion-graph.html` — 時間差で出発する2人の動きとグラフ（`中学校 ＞ 1次関数`）
- `circle_necklace_math.html` — 外接して並ぶ円と多角形で作る面積の考察（`中学校 ＞ 面積`）
- `kaku_2bai_interactive_v3.html` — 角の2倍の作図（`中学校 ＞ 作図`）
- `right-triangle-congruence.html` — 直角三角形の合同条件を確かめよう（`中学校 ＞ 図形の合同`）
- `PQRS_parallel_question_auto_labels.html` — 四角形PQRSと平行条件（`中学校 ＞ 平行線と角`）

### 数学Ⅰ（6教材）
- `quadratic_translation_y.html` — 2次関数のy軸方向への平行移動（`数学Ⅰ ＞ 2次関数`）
- `quadratic_translation_x.html` — 2次関数のx軸方向への平行移動（`数学Ⅰ ＞ 2次関数`）
- `quadratic_translation_xy.html` — 2次関数のx軸・y軸方向への平行移動（`数学Ⅰ ＞ 2次関数`）
- `quadratic-function-transform-programming.html` — 関数変換プログラミング（`数学Ⅰ ＞ 2次関数`）
- `unit-circle-triangle.html` — 単位円と正弦定理（`数学Ⅰ ＞ 三角比`）
- `correlation-simulator.html` — 相関関係シミュレータ（`数学Ⅰ ＞ データの分析`／作成：T.Y先生）

### 数学Ⅱ（1教材）
- `unit-circle-angle.html` — 単位円と角度（`数学Ⅱ ＞ 三角関数`）

### 数学Ⅲ（0教材）
- （現在、掲載なし）

### 数学A（1教材）
- `circular-permutation-explorer.html` — 円順列を探索しよう（`数学A ＞ 円順列`）

### 数学B（0教材）
- （現在、掲載なし）

### 数学C（0教材）
- （現在、掲載なし）

### その他（0教材）
- （現在、掲載なし）
