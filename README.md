# readable-japanese

Claude が日本語を読みやすく書き、読みやすく直すためのプラグインです。スキル `making-japanese-readable` が入っています。

スキルは、次の2つの原則に沿って、文章を書いたり直したりします。

- Technical Writing の原則：Google が公開している、技術文書の書き方の講座の原則です。英語向けの原則を、日本語に合わせました。
- 漢字をひらく：漢字で書ける語を、ひらがなで書くことです。たとえば「出来る」を「できる」、「〜する事」を「〜すること」と書きます。

## プラグインを入れる

`plugin/` フォルダを、プラグインとして Claude アカウントに保存します。保存したプラグインは、Claude アプリ（チャット・Cowork）でも Claude Code（ターミナル・クラウド）でも使えます。

保存するには、Claude Code に次のように頼みます。

```text
plugin/ を Claude アカウントに保存して
```

## ふだんのチャットでも使う

ふだんのチャットの返答にもスキルを使わせるには、Claude アプリの［設定］→［あなたのClaude］→［指示］に、次の1行を書きます。

```text
日本語で文章を書くときは、making-japanese-readable スキルに従ってください。
```

原則はスキルの中にだけ書いてあります。原則を変えても、この1行は書き換えなくてかまいません。

## 頼み方の例

次のように頼みます。

- 次のメールを、読みやすく直して
- この手順書を推敲して。指摘だけでいい
- 経費精算のやり方が変わることを、社員向けに説明する文章を書いて

## 構成

リポジトリの中身は、次のとおりです。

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

このリポジトリは、次の方針で作っています。

- プロンプトは、`plugin/skills/making-japanese-readable/` の1か所にだけ置く
- 原則は、テストで必要だとわかってから足す
- textlint や、日本語独自の作文ルールは使わない

## 出典

Technical Writing の原則は、次の講座をもとに、日本語に合わせて書き直しています。

- Google「Technical Writing One」「Technical Writing Two」 https://developers.google.com/tech-writing （CC BY 4.0）
