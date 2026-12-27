---
title: "pstackに足した自作Skillを全部解説する"
emoji: "🧩"
type: "tech"
topics: ["cursor", "ai", "pstack", "agentskills", "llm"]
published: false
# published_at: 2026-12-28 12:00
publication_name: "genai"
---

# はじめに

年末は餅と雑煮を食べるのが楽しみなオメガマスターです。
餅は何派ですか？私はもっぱら磯辺焼きでござんす。

さて2026年12月12日に、「pstackに足した自作Skill紹介」というタイトルでLTをしました。pstackというSkill集を土台にして、そこに自分で足したSkillやコマンドを5つのジャンルに分けて紹介する内容です。

@[speakerdeck](01f5535abc654169b77d2b9e51e20e05)

ただ、LTでは話せなかった事、話しておけばよかった事があったので、LTの補足として、各Skill・コマンドの中身を実際の定義ファイルをもとに詳しく解説したいな〜と思い筆（キーボード？）を取ります。

:::message
この記事で紹介するSkill・コマンドは、私が管理している[cursor-rules/omega](https://github.com/omegamaster86/cursor-rules/tree/main/omega) に入っているものです（2026年12月26日時点）。
:::

# pstackとは

[pstack](https://github.com/cursor/plugins/tree/main/pstack) は、potetoさんが公開しているCursor向けのSkill集です。READMEでは「AIが雑なコードを大量に書いてしまう」という問題意識から、「速く進むために、まず深くやる」ことを目指した、厳密なエンジニアリングワークフローだと説明されています。

中身は大きく分けるとこんな感じです。

- **`/poteto-mode`**：タスクの入口になるSkill。依頼内容を読んでプレイブック（Feature、Bug fix、Refactoring、Opening a PR など）を選び、必要なSkillを順番に使っていきます
- **原則（principle）のSkill群**：`principle-prove-it-works`（動くことを証明する）、`principle-subtract-before-you-add`（足す前に削る）など、判断の基準になるSkill
- **調査・設計系のSkill**：`how`、`why`、`architect`、`blast-radius` など
- **複数モデルの使い分け**：役割ごとに使うモデルを割り当てて、それぞれの得意分野を活かす設計

pstackのREADMEには「fork it. improve it. make it yours.」とあります。私はこの言葉どおり、pstackを土台にして、自分の開発で困ったことを埋めるSkillを足していきました。それが今回紹介する自作Skillたちです。

# 全体図：土台はpstack、そこに自分で足したもの

LTでは、作ったSkillを次の5ジャンルに分けて紹介しました。

| ジャンル | Skill・コマンド | ひとことで |
|---|---|---|
| レビュー | agent-review | 観点別に並列レビュー → 1本に統合 |
| 記録 | decision-log・session-log・study-log | 決めた理由・作業状態・学びを残す |
| ふりかえり | daily-chat-digest → engineer-retrospective | 1日のチャットから聞き方をふりかえる |
| 見える化 | visualize-er | スキーマからER図のHTMLを作る |
| 小さいコマンド | file-brief・reuse-check・verify-change・verify-done ほか | 調べる・流用探し・完了チェック |



# レビュー：agent-review

## なぜ作ったか
PRの差分をAIにレビューさせると、1回のレビューで「バグ」「保守性」「セキュリティ」をまとめて見てもらうことになります。そうすると、どうしても観点が偏ったり、指摘が抜けたりします。agent-reviewは、**観点ごとに担当を分けて並列でレビューさせ、最後に1本のレポートにまとめる**Skillです。

このskillを作った後しばらくして、[Thermos](https://github.com/cursor/plugins/tree/main/thermos)がpluginとして登場しました。agent-reviewではなくThermosを使用することも検討しましたが、下記の理由から却下しました。
- これから先レビュー系のプラグインが出るたびに乗り換えるの？
- 毎回どう動くか理解しないといけないのか…（認知負荷が高い）
- 自分で作ったagent-reviewに愛着があった

おそらくこれからレビュー系だけでも似たようなpluginが出てくる中で、毎回切り替えるのは面倒と中身の認知負荷が高い。あと中身はそんなに変わらないはずと思っていたので、既存のagent-reviewとThermosを比較し、agent-reviewに無い観点を追加する方向にしていきました。

## どう動くか

レビューは「レーン」という単位に分かれています。

| レーン | 担当 | モデル（現在の設定） |
|---|---|---|
| A | 正しさ（挙動バグ・回帰・境界条件・テスト欠落） | Opus5.6 |
| B | 正しさのクロスチェック | GPT Astro  |
| C | 品質（保守性・構造・モジュール境界） | Opus5.6 |
| D | セキュリティ（信頼境界・認可・入力・秘密情報など） | Opus5.6 |
| E | 影響範囲（blast radius）※条件付き | Opus5.6 |

ポイントは、**正しさだけ2つのモデルで見ている**ことです。AとBが同じ指摘をしていれば信頼度が高く、片方だけなら「要追加検証」として扱います。モデルが違えば見落とし方も違うので、そこを補い合う狙いです。

:::message
各レーンのモデルは、設定ファイル `forge-models.mdc` の `review orchestrator *` の行で決まります。実行の直前に `resolve-lane-models.mjs` というスクリプトがこのファイルを読み、レーンごとのモデルを決めます。なお、レーンの手順ファイル名は `correctness-codex.md` / `correctness-sonnet.md` のままですが、現在の設定ではAがOpus、BがGemini 4 Neonです。
:::

全体の流れはこうです。

```mermaid
flowchart TB
  S["/agent-review"] --> B["1. base を解決して差分を取る<br/>git diff base...HEAD"]
  B --> O["プロジェクト固有の観点があれば読む<br/>.cursor/review/agent-review-overlay.md"]
  O --> RT{"2. Router で E レーンを<br/>起動するか判定"}
  RT --> SA["構造チェック<br/>依存・import・二重export・クローン"]
  SA --> LA["A 正しさ（Opus）"]
  SA --> LB["B 正しさ（Gemini）"]
  SA --> LC["C 品質"]
  SA --> LD["D セキュリティ"]
  RT -- "起動する" --> LE["E 影響範囲"]
  LA --> AB["A × B を統合"]
  LB --> AB
  AB --> M["4. 全レーン完了後に1本へ統合"]
  LC --> M
  LD --> M
  LE --> M
  M --> OUT["Triple Hybrid Review Result<br/>（チャットに全文）"]
```

### 1. 差分を取る

比較の基準になるブランチ（base）は、次の優先順で決めます。

1. ユーザーが明示したブランチ
2. 今のブランチを作ったときの元のブランチ（`git reflog` から検出）
3. `origin/develop`、なければ `origin/main`

レビュー対象は **コミット済みの差分だけ** で、未コミットの変更は見ません。

### 2. Router で E レーンを起動するか判定

影響範囲（E）のレーンは毎回ではなく、差分の内容から「別の場所を壊しそうか」を点数で判定して、必要なときだけ起動します。

| 信号 | 点数 |
|---|---|
| migration / schema / `prisma/schema` / `supabase/migrations` | +2 |
| `packages/` / `shared/` / `lib/` の公開APIの変更 | +2 |
| feature flag / 環境変数の削除・デフォルト変更 | +1 |
| ルーティング・middleware・認可ポリシーの変更 | +1 |
| 変更ファイル数 ≥ 25 | +1 |
| rename が多いリファクタ | +1 |

合計が **2点以上なら E レーンを起動** します。あわせて、変更の規模を tier として S / M / L に分けます（S: 10ファイル以下、M: 11〜49ファイル、L: 50ファイル以上、または migration がある場合）。

### 3. A〜D（＋E）を同時に起動

各レーンはサブエージェントとして同時に動きます。レーンごとに「見るもの」と「見ないもの」が決まっていて、同じ指摘を何重にもしないようにしています。たとえば正しさレーンは、セキュリティの深掘りをDに、別の場所への影響をEに任せます。

品質レーン（C）には、こんな基準があります。

- ファイルが500行を超える変更は、原則として `QUALITY-BLOCKER`
- 「少しきれいに」ではなく、分岐やヘルパーごと消せる再構成（code judo）を探す
- 既存のユーティリティがあるのに、似たヘルパーを新しく作っていないか

### 4. 全レーン完了 → 1本に統合して出力

起動したレーンがすべて終わってから、親のエージェントが結果をまとめます。AとBの正しさは、次のルールで統合します。

- 両方が同じ問題を `CRITICAL` とした → Must Fix（高信頼）
- 片方だけ → Must Fix 候補 + 要追加検証

結果はファイルには保存せず、チャットに `# Triple Hybrid Review Result` の全文を1回で出します。

## どう使うか

commandとして作成したので、チャットで `/agent-review` と叩きます。

```text
/agent-review
```

agent-review は **チャットで明示的に叩いたときだけ動く** ようにしています（`disable-model-invocation: true`）。複数のサブエージェントを並列で起動するので、勝手に走ると重くなってしまうためです。

## 出力例

チャットには、次のような形で表示されます（中身はサンプルです）。

 **Triple Hybrid Review Result**

 **Inputs**
 - Base Branch:
 - Changed Files Count:
 - Resolved lane models:

 **Dimension Router**
 - blast_score:
 - launch_blast_radius: yes | no
 - tier: S | M | L

 **Subagent Outputs**
 - レーンA（Correctness）— Model: ...
   - Overall Risk: High / Medium / Low
 - レーンB〜E も同じ形で並ぶ

 **Correctness Lane（A × B 統合）**
 - [IMPORTANT] 例：空配列のときの分岐が抜けている
 - Source: Both

 **Quality Lane（C）** / **Security Lane（D）** / **Blast Radius Lane（E）** / **Cross-Cut Consolidated Findings**

 **Must Fix Before Merge** / **Quality Conditions** / **Can Defer**

 **Merge Recommendation**
 - Correctness: Approve / Approve with conditions / Block
 - Quality: Pass / Pass with conditions / Fail
 - Overall: Approve / Approve with conditions / Block

 **Reviewed Files** / **No-Issue Statement**

最後の **Merge Recommendation** で、Overall が `Approve` / `Approve with conditions` / `Block` のどれかになります。判定の目安はこうです。

- **Block**：正しさの CRITICAL、ビルドが壊れる構造の問題、セキュリティの Critical
- **Approve with conditions**：品質の `QUALITY-BLOCKER`、セキュリティの High、影響範囲が未検証（unproven）で tier L

:::message
agent-review はあくまで補助のレビューです。CI・人間のレビュー・ペンテストの代わりにはなりません。
:::

# 記録：decision-log

## なぜ作ったか

きっかけは、Dress Code TECH BLOG の記事「[アーキテクチャに限らず意思決定を全部残す「ADR（Any Decision Record）」という文化](https://zenn.dev/dress_code/articles/c73500ae73361c)」です。

この記事で特に刺さったのは、次の考え方でした。

- 意思決定は「再構築するための事実」
- 今の構成は派生物で、守るべきは「なぜそう作ったか」
- アーキテクチャに限らず、意思決定を全部残す
- 「書くほどのことか？」で消える決定をなくす
- 品質より記録の網羅性を優先し、あえて雑多に何でも書く

こうして残しておけば、「なぜそうなったか」「この案はどうしてなしになったのか」が後から追えます。過去の経緯を掘り返す考古学ではなく、理由をもとに作り直すエンジニアリングができる、という話です。

ちなみに、pstackにも `show-me-your-work` という、決定を1行ずつTSVファイルに残すSkillがあります。decision-logは、この「決定と理由を残す」という考え方を、Notionのデータベースに残す形にしたものです。

## どう動くか

決定を **Notion のデータベースに1件ずつ** 残します。1件は1ページで、項目は次の4つです。

| 項目 | 内容 |
|---|---|
| 決定日 | `YYYY-MM-DD` |
| Name | 決定の要約（1行） |
| 決定詳細 | 何をしたか・何に決めたか |
| 決定理由 | 困っていたこと、起きていた現象、制約、トレードオフ |

「決定詳細」と「決定理由」を分けるのがポイントです。特に決定理由は、「ユーザーが依頼したため」だけで終わらせず、現象や課題から「だからこの変更にした」と読める文にするよう指示しています。

Skillの中にある作成例を、内容だけ抜き出すとこんな形です。

```markdown
Name: 得点比較チャートの横軸刻みを 10 点刻みに変更
決定日: 2026-05-24

決定詳細
得点比較チャートの横軸刻みを、最大得点 11 点以上のとき 5 点刻みから 10 点刻みに変更した

決定理由
5 点刻みだと目盛りが多く、チャート幅が狭い画面ではラベルが詰まって読みにくかった。刻みを粗くして軸を見やすくする必要があった
```

## どう使うか

`/decision-log` で明示的に呼ぶほか、長時間の作業や、人があとからレビューする作業のときに使います。保存先のNotionデータベースは、`.cursor/decision-log/notion.json` で指定します。書き込みには Notion MCP を使います。

# ふりかえり：daily-chat-digest → engineer-retrospective

## なぜ作ったか

AIエージェントとの開発では、「聞き方」や「指示の出し方」で結果が大きく変わります。でも、自分の聞き方をあとから客観的に見る機会はなかなかありません。そこで、**その日のチャットを材料にして、自分の聞き方をふりかえる**仕組みを作りました。
まぁ最近あまり使用してないんですけど…

## どう動くか

2つのSkillがセットになっています。

```mermaid
flowchart LR
  C["その日のチャット<br/>（日本時間がデフォルト）"] --> D["daily-chat-digest"]
  D --> DC[".cursor/chat-digest/日付/<br/>daily-chat.md"]
  DC --> E["engineer-retrospective"]
  E --> ER[".cursor/chat-digest/日付/<br/>engineer-retrospective.md"]
  ER --> T["明日試すことを1つ"]
```

### daily-chat-digest

指定した日に、そのワークスペースで送ったチャットを集めて、`daily-chat.md` にまとめます。

- 日付を指定しなければ、**今日（日本時間）** が対象
- **ユーザーの発言は原文のまま**、エージェントの応答はチャットごとに1〜3行で要約
- チャットごとにトピックタグを1〜3個つける
- 機密情報・トークン・個人情報は `[REDACTED]` に置き換える

### engineer-retrospective

`daily-chat.md` を読んで、その日のエージェントへの聞き方・指示を批評します。批評するのは主に **ユーザーの発言** で、エージェントの失敗は「指示の曖昧さが原因だったか」という観点でだけ触れます。

批評の軸は次の3つです。

1. **聞き方（エンジニアとして）**：目的・制約・完了条件が伝わっているか、エラーや再現手順が具体的か
2. **アーキテクト視点**：設計判断を先に決めるべき場面で、いきなり実装を指示していないか、トレードオフを意識しているか
3. **指示の質**：「いい感じに」のような曖昧な言葉がないか、成功条件を検証できるか。その日の指示の中で、最も効果が高かった1件と、最も改善余地が大きい1件を選ぶ

そして最後に、**「明日から試す1つ」** を1文で残します。点数はつけず、定性的な批評だけにしています。

## どう使うか

「今日の振り返り」と1回頼むだけで、digest → ふりかえりまで一気に進みます。`daily-chat.md` がなければ、同じターンの中で daily-chat-digest を先に実行してから批評に入ります。digest だけ欲しいときは「今日のチャットを出力」のように頼めばOKです。

出力先はこうなります。

```text
.cursor/chat-digest/<日付>/
├── daily-chat.md
└── engineer-retrospective.md
```

`.cursor/chat-digest/` はローカル専用なので、`.gitignore` に入れておくのがおすすめです。

# 記録：session-log ／ study-log

どちらも「あとで読み返すためにファイルに残す」Skillですが、残すものが違います。

| | session-log | study-log |
|---|---|---|
| 残すもの | 長いセッションの作業状態 | チャットで学んだこと |
| 目的 | 新しいチャットへ引き継ぐ | 「これってどういう意味？」を読み返せる形にする |
| 出力先 | `.cursor/session-log/YYYY-MM-DD-<タスク名>.md` | `.cursor/study-log/YYYY-MM-DD-<topic>.md` |

## session-log

### なぜ作ったか

1つのチャットで作業を続けていると、コンテキストがどんどん膨らんでいきます。そうなったら、区切りのいいところで新しいチャットに移りたい。でも、会話の中身をそのまま持っていくと、また同じように膨らんでしまいます。session-logは、**会話は捨てて、作業状態だけをファイルにして持っていく**ためのSkillです。

### どう動くか

1. **区切りのいいところで止める**：途中の編集を中途半端な状態で止めない。force-pushやデプロイのような取り消せない操作はしない
2. **ローカルの状態を確認する**：`git branch --show-current` と `git status -sb` で、ブランチ名と未コミットのファイルを確認する
3. **ファイルに書き出す**：本文は5,000文字以内。diffの全文や長いログは載せず、パス・行番号・結論だけを書く
4. **このチャットでは続けない**：新しいチャットでの再開手順を返す

ファイル名は日本語で付けます（例：`2026-07-10-認証フロー修正.md`）。中身はこんなテンプレートです。

```markdown
Session log — <短い日本語タスク名>

カプセル
- （最大5箇条。何の作業で、全体としてどこにいるか）

確定 / 未確定
変更ファイル
試してダメだったこと
次の一手
参照（中身は載せない。新チャットで Read）
```

### どう使うか

「session-log 書いて新チャット」「context が 70%」「handoff」のように頼むと動きます。書き終わると、新しいチャットで次のように貼るよう案内されます。

```text
@.cursor/session-log/2026-07-10-認証フロー修正.md
session-log の「次の一手」から続けて。
```

## study-log

### なぜ作ったか

開発中に「これってどういう意味？」と聞いて理解したことは、チャットを閉じると流れていってしまいます。study-logは、そうした学びを **テックブログ形式の記事** にして残すSkillです。

### どう動くか

- チャットから「意味・文法・挙動」についての疑問を中心にまとめる
- 1ファイル = 1トピック。既存ファイルには追記せず、常に新しく作る
- ファイル名は `YYYY-MM-DD-<slug>.md`（slug は英語のケバブケース）
- 流れは **結論 → なぜ → どう動く → つまずき → まとめ**

記事のテンプレートはこうなっています。

```markdown
<わかりやすいタイトル>

はじめに
結論（先に答え）
背景・前提
詳しく見る
具体例
つまずきやすいポイント
まとめ
r参照
```

チャットのやり取りをそのまま貼るのではなく、チャットの流れを知らない人が読んでも分かるように書き直します。

### どう使うか

「study-log に書いて」「学習ログにまとめて」のように頼むと動きます。

# 見える化：visualize-er

## なぜ作ったか
テーブルの関係を把握したいとき、スキーマ定義を上から読んでも全体像はつかみにくいものです。
また従来のER図(drawio)ではとても見にくいとも思っていました。
visualize-erは、**DBやスキーマから、ビルド不要のHTML 1枚のER図** を作ります。

## どう動くか

1. **スキーマを調べる**
   - DBに読み取り接続できるなら、`information_schema` などからテーブルと外部キーを調べる
   - 接続できないなら、SQLマイグレーション、DDL、`schema.rb`、Prisma の `schema.prisma`、Drizzle、TypeORM、Laravel のマイグレーションなどから読む
   - 外部キーがないレガシーDBでは、`〇〇_id` のような命名規則から関係を推測する。推測した関係は図の上で破線になる
2. **件数と多重度を実データで確認する**：読み取り専用のクエリで、「1対多」なのか「1対1」なのかを確かめる
3. **ドメイン分類と日本語の呼び名をつける**：発注・商品・顧客のような業務のまとまりごとにテーブルを並べ、物理名と日本語名の両方を出す
4. **中間JSON（`er-data.json`）を書き、HTMLを生成する**
5. **ブラウザで開いて確認する**

HTMLの生成は、同梱のスクリプトで行います。

```bash
node <skill dir>/scripts/embed-data.mjs \
  --data er-data.json \
  --out er-diagram.html
```

できあがるHTMLは、ダークテーマの1枚ものです。SVGと素のJavaScriptだけでできていて、外部のCDNは使いません。関係線の端はIE記法（鳥の足）で描かれます。

![](/images/pstack-custom-skills-deep-dive/1.png)

操作できることもいろいろあります。

- テーブルにホバーすると、直接つながっているテーブルと線だけが強調され、ほかは暗くなる
- ホバー中は、下に関係を説明する文章が出る（例：「1人のお客さまは、何回でも注文する」）
- クリックで強調を固定できる
- 検索欄でテーブル名を探せる
- `flows` を書いておくと、「再生」ボタンで業務1件がテーブルを順に流れる様子を見られる

## どう使うか

`/visualize-er` を明示的に呼んで使います。

# 小さいコマンドたち

最後は、稀に使うコマンドです。

| コマンド | ひとことで |
|---|---|
| file-brief | ファイルの役割・API・呼び出し元を調べてブリーフにする |
| reuse-check | 新しく書いたコードを、既存コードで置き換えられないか探す |
| refactor-check | 削減・簡素化の目線で調べて、修正案とコミット順を出す |
| verify-change | PR 前の証明手順を1本にまとめる。最後は verify-done |
| verify-done | 「終わった」と言う前に、変更に合った proof を実行する |
| create-commit-message | 未コミットのファイルごとにコミットメッセージを書く |
| create-pr-video | 検証動画つきで PR を作成・更新する |
| fix-uncommitted-eof | 未コミットファイルの末尾の余計な空行を直す |

いくつか抜粋して紹介します。

## verify-change

### なぜ作ったか

pstack では、PR を開く前の証明がいくつかの手順に分かれていました。Prove It Works で実物を確認する。UI などを触る変更なら、プロジェクト用の `verify-<app>` があるか見る。無ければ `/create-verification-skill` で作る。feature map が古ければ `/maintain-verification-skill` で直す。そのあと変更した操作を Drive して、証拠を残す。

どれも必要な手順なのですが、1本化した方が楽だなと思いました。
verify-change は、この PR 作成前の手順を **`/verify-change` 1本** にまとめた入口です。

### どう動くか

最初に、今回の差分にユーザーが触る操作経路があるかを見ます。

- **操作経路なし**（ドキュメント、コメント、設定だけ。または挙動が変わらない型・リネーム・import 整理）なら、作成も保守も Drive もせず、そのまま verify-done へ進みます
- **操作経路あり**（UI、CLI、API など）なら、次の順で進めます

1. `.cursor/skills/verify-*/` が無ければ、`create-verification-skill` で作る
2. 触る feature の map が古ければ、`maintain-verification-skill` で直す
3. 選んだ `verify-*` で、今回の差分が触る feature だけ Drive する
4. 最後に `verify-done` で PASS / FAIL / PARTIAL を判定する

判定の正本は verify-done です。差分のレビューは `/agent-review`、PR を開くのはそのあとです。

最終報告は、通った経路を1行書いたあとに、verify-done の結果表だけです。

```text
route: drive | create | maintain | verify-done-only
```

### どう使うか

PR 前や、「今回の変更が本当に動くか」をまとめて確認したいときに叩きます。

```text
/verify-change
```

## verify-done

verify-change の最後で走る、完了判定の正本です。「終わった」と言う前に、**変更に合った proof（証拠）を実際に実行する** コマンドです。「コンパイルできた」「動きました」という自己申告だけでは完了と言わない、という考え方です。

変更の種類に応じて、1〜3個の proof を選びます。

| Tier | 変更例 | proof の例 |
|---|---|---|
| A | ドキュメント・コメント・設定のみ | 差分の内容確認 |
| B | 型・リネーム・import 整理 | 型チェック / lint ＋ 既存のテスト |
| C | ロジック・API・DB・フォーム・認証 | 影響するパスの実行（テスト、curl、SQL など） |
| D | 複数の層にまたがる変更・UIの流れ | E2E、手動での動作確認など |

`.ts` / `.tsx` を1行でも変えたら、プロジェクト全体の型チェックを必ず実行します。結果は PASS / FAIL / PARTIAL で報告し、**PASS するまで「完了」とは言いません**。


## fix-uncommitted-eof

未コミットのテキストファイルの末尾に、余計な空行（改行が2つ以上）があれば直します。正しい末尾は「最後の意味のある行の直後に改行1つだけ」です。問題がなければ何もしません。コミットは、頼まれたときだけ行います。
なんか最近エージェントが編集したファイルの末に余計な改行を1行追加するので、このcommandを作成しました。どうやったら防げることやら…

# 作ってみて思ったこと

LTのまとめで話したのは、次の3つです。

- **困りごと起点で作る**：先に「こういうSkillが欲しい」と考えるのではなく、開発で実際に困ったことを埋めるところから作る
- **借り物を土台に育てる**：ゼロから全部作るのではなく、pstackのようなよくできたものを土台にして、自分用に足していく
- **小さいコマンドからでいい**：大きな仕組みでなくても、よくやる作業を1つのコマンドにするだけで、開発はかなり楽になる


# おわりに

今回は、LT「pstackに足した自作Skill紹介」の内容を、実際のSkill・コマンドの定義をもとに詳しく解説しました。

pstackはそれだけでも十分よくできたSkill集ですが、自分の開発の困りごとに合わせて少しずつ足していくと、もっと手になじむ道具になっていきます。この記事が、自分用のSkillを作ってみようかな、と思うきっかけになれば嬉しいです。

それでは、よいSkillライフを〜

# 参考

- [LT資料：pstackに足した自作Skill紹介（Speaker Deck）](https://speakerdeck.com/omegamaster86/omega-skills-v9)
- [pstack（cursor/plugins）](https://github.com/cursor/plugins/tree/main/pstack)
- [アーキテクチャに限らず意思決定を全部残す「ADR（Any Decision Record）」という文化（Dress Code TECH BLOG）](https://zenn.dev/dress_code/articles/c73500ae73361c)
