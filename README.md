# readable-japanese

日本語の文章を読みやすくする、Claude のプラグインです。

つぎの原則に沿って、Claude が文章を書いたり直したりします。

| 原則 | 出典 |
|---|---|
| Technical Writing の原則 | Google「Technical Writing Courses」 |
| 日本語向けの原則 | 文化審議会「公用文作成の考え方」 |

## インストール

Claude アプリのウェブ版かデスクトップ版で、つぎの手順でプラグインを追加します。

1. ［カスタマイズ］→［プラグイン］を開く
2. ［追加］→［マーケットプレイスを追加］→［リポジトリから追加］を選び、`y-chip/readable-japanese` と入力する
3. ［発見］タブで readable-japanese を選び、［追加］をクリックする

追加したプラグインは Claude アカウントに保存されるので、つぎのどこでも使えます。

- Claude アプリのチャット（ウェブ・デスクトップ・モバイル）
- Claude アプリの Cowork
- Claude Code v2.1.273 以降（同じアカウントでサインインしたとき）

リポジトリの変更は、マーケットプレイスの更新を確認すると取り込めます。くわしくは、ヘルプセンターの「[Claude でプラグインを使用する](https://support.claude.com/ja/articles/13837440)」を参照してください。

## 使い方

頼んだ内容がスキルに合うと、Claude がスキルを読み込みます。たとえば、つぎのように頼みます。

- つぎのメールを、読みやすく直して
- この手順書を推敲して。指摘だけでいい
- 経費精算のやり方が変わることを、社員向けに説明する文章を書いて

スキルを自分で選ぶときは、メッセージ欄に「/」を入力して、making-japanese-readable を選びます。

ふだんのチャットの返答にもスキルを使わせるには、Claude アプリの［設定］→［あなたのClaude］→［指示］に、つぎの1行を書きます。

```text
日本語で文章を書くときは、making-japanese-readable スキルに従ってください。
```

原則はスキルの中にだけ書いてあります。原則を変えても、この1行は書き換えなくてかまいません。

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
