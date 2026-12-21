# readable-japanese

日本語の文章を読みやすくする、Claude のプラグインです。

つぎの原則に沿って、Claude が文章を書いたり直したりします。

| 原則 | 出典 |
|---|---|
| Technical Writing の原則 | Google「Technical Writing Courses」 |
| 日本語向けの原則 | 文化審議会「公用文作成の考え方」 |

## 導入方法

Claude アプリのウェブ版かデスクトップ版で、つぎの手順でプラグインを追加します。

1. ［カスタマイズ］→［プラグイン］を開く
2. ［追加］→［マーケットプレイスを追加］→［リポジトリから追加］を選び、`y-chip/readable-japanese` と入力する
3. ［発見］タブで readable-japanese を選び、［追加］をクリックする

追加したプラグインは Claude アカウントに保存されるので、つぎのどこでも使えます。

- Claude アプリのチャット（ウェブ・デスクトップ・モバイル）
- Claude アプリの Cowork
- Claude Code v2.1.273 以降（同じアカウントでサインインしたとき）

リポジトリの変更は、マーケットプレイスの更新を確認すると取り込めます。くわしくは、ヘルプセンターの「[Claude でプラグインを使用する](https://support.claude.com/ja/articles/13837440)」を参照してください。

## 利用方法

指定の文章を読みやすくするときは、Claude につぎのように頼みます。

- つぎのメールを読みやすくして
- 経費精算の手順が変わることを、社員に説明して

普段の回答を読みやすくするときは、Claude アプリの［設定］→［あなたのClaude］→［指示］を開きます。そこに、つぎの文を書き足します。

```text
日本語で文章を書くときは、making-japanese-readable のスキルを利用してください。
```

## 構成

リポジトリの中身は、つぎのとおりです。

```text
readable-japanese/
├── .claude-plugin/
│   └── marketplace.json           # マーケットプレイスの定義
├── README.md
├── plugin/                        # プラグインの本体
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
