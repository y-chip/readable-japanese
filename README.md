# readable-japanese

Claude が日本語を読みやすく書き、読みやすく直すためのプラグインです。スキル `making-japanese-readable` が入っています。

柱は次の2つです。

- Technical Writing の原則（Google の講座「Technical Writing One」「Technical Writing Two」の要約ページをもとに、日本語に合わせたもの）
- 漢字をひらく

## 入れ方

`plugin/` フォルダを、プラグインとして Claude アカウントに保存します。アカウントに保存したプラグインは、Claude アプリ（チャット・Cowork）と Claude Code（ターミナル・クラウド）で使えます。

保存の方法は、次のどちらかです。

- Claude Code に「plugin/ を Claude アカウントに保存して」と頼む
- Claude アプリの［カスタマイズ］→［プラグイン］から、アップロードする

## ふだんのチャットにも使う

Claude アプリの個人設定に、次の1行を書きます。

```text
日本語で文章を書くときは、making-japanese-readable スキルに従ってください。
```

原則の中身はスキルの1か所にだけあるので、この1行は書き換える必要がありません。

## 使い方の例

- 次のメールを、読みやすく直して
- この手順書を推敲して。指摘だけでいい
- 経費精算のやり方が変わることを、社員向けに説明する文章を書いて

## 構成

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

- プロンプトは `plugin/skills/making-japanese-readable/` の1か所にだけ置く
- 原則を足すのは、テストで必要だとわかってから
- textlint や、日本語独自の作文ルールは使わない

## 出典

Technical Writing の原則は、Google の講座をもとに日本語に合わせて書き直しています。

- Google「Technical Writing One」「Technical Writing Two」 https://developers.google.com/tech-writing （CC BY 4.0）
