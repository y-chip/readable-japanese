# readable-japanese

日本語の文章を読みやすくする、Claude のプラグインです。

つぎの原則に沿って、Claude が文章を書いたり直したりします。

| 原則 | 参考にした資料 |
|---|---|
| Technical Writing の原則 | Google Technical Writing Courses |
| 日本語向けの原則 | 文化審議会 公用文作成の考え方 |

## プラグインを入れる

`plugin/` フォルダを、プラグインとして Claude アカウントに保存します。保存すると、Claude アプリ（チャット・Cowork）でも Claude Code（ターミナル・クラウド）でも使えます。

保存するには、つぎのように Claude Code に頼みます。

```text
plugin/ を Claude アカウントに保存して
```

## ふだんのチャットでも使う

ふだんのチャットの返答にもスキルを使わせるには、Claude アプリの［設定］→［あなたのClaude］→［指示］に、つぎの1行を書きます。

```text
日本語で文章を書くときは、making-japanese-readable スキルに従ってください。
```

原則はスキルの中にだけ書いてあります。原則を変えても、この1行は書き換えなくてかまいません。

## 頼み方の例

つぎのように頼みます。

- つぎのメールを、読みやすく直して
- この手順書を推敲して。指摘だけでいい
- 経費精算のやり方が変わることを、社員向けに説明する文章を書いて

## 構成

リポジトリの中身は、つぎのとおりです。

```text
readable-japanese/
├── README.md
├── plugin/                        # Claude アカウントに保存するのは、このフォルダだけ
│   ├── .claude-plugin/
│   │   └── plugin.json            # プラグインの名前と説明
│   └── skills/making-japanese-readable/
│       ├── SKILL.md               # 原則と手順、ひらく語の一覧
│       └── references/
│           └── technical-writing.md   # 原則の理由と例
└── tests/                         # テスト用の文章
```

## 方針

このリポジトリは、つぎの方針で作っています。

- プロンプトは、`plugin/skills/making-japanese-readable/` の1か所にだけ置く
- 原則は、テストや見直しで必要だとわかってから足す
- textlint は使わない

## 出典

原則は、つぎの資料を参考にしています。

- Google「Technical Writing One」「Technical Writing Two」 https://developers.google.com/tech-writing （CC BY 4.0）
- 文化審議会「公用文作成の考え方」（令和4年1月7日） https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf

Technical Writing の原則は、英語の講座をもとに、日本語に合わせて書き直しています。
