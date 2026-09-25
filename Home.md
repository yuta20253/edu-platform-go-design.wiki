# edu-platform-go-design

教育プラットフォーム(edu-platform)のバックエンドを、Ruby on Rails から Go へ移行するための設計ドキュメントを管理するリポジトリです。

## 現在の状況

見てもらいたい範囲と、まだ見なくてよい範囲は、次のとおりです。

|場所|状態|レビュー|
|-|-|-|
|[`計画書/規約/`](https://github.com/yuta20253/edu-platform-go-design/tree/main/計画書/規約)|レビューしてもらえる状態|**依頼中**(下記の Issue)|
|[`計画書/`](https://github.com/yuta20253/edu-platform-go-design/tree/main/計画書) の規約以外(Rails現行仕様書・GO移行・設計仕様書・Go実装仕様書)|暫定です。作成・修正の途中で、今後も変わります|一旦不要|
|[`.claude/`](https://github.com/yuta20253/edu-platform-go-design/tree/main/.claude)|暫定です|一旦不要|

**「計画書」は暫定です。** 規約以外は、あくまで現状の内容です。

## レビューのお願い

規約ごとに Issue を作っています。全部でなくて構いません。気になるものだけ見てください。

|規約|Issue|
|-|-|
|アーキテクチャ規約|[#1](https://github.com/yuta20253/edu-platform-go-design/issues/1)|
|コーディング規約|[#2](https://github.com/yuta20253/edu-platform-go-design/issues/2)|
|Gorm規約|[#3](https://github.com/yuta20253/edu-platform-go-design/issues/3)|
|Gin規約|[#4](https://github.com/yuta20253/edu-platform-go-design/issues/4)|

各 Issue には、章の一覧、特に見てほしい点、レビュー観点のチェックリストを書いています。

### コメントの書き方

- 該当する Issue に、コメントで書いてください。
- 章番号(例: 「12章」)と、気になった内容を書いてください。代案があれば、書いてもらえると助かります。
- 「ここは良い」という感想も歓迎です。

## レビューの記録と管理

- **議論の場**: Issue のコメントです。
- **記録と進捗**: GitHub の Project [規約レビュー](https://github.com/users/yuta20253/projects/5) で管理します(作成者が更新します)。届いた指摘ごとに、対象の規約、章、判断と理由、対応したコミットを記録します。
- 各項目の Status(未確認・検討中・対応済み・不採用・保留)の意味と、流れは、Project の説明に書いています。

## リポジトリの構成

```
計画書/
├── 規約/                  開発規約(アーキテクチャ・コーディング・Gorm・Gin)
├── Rails現行仕様書/        ① 現行の Rails の仕様(機能単位)
├── GO移行・設計仕様書/      ② Go での設計方針(機能単位)
├── Go実装仕様書/           ③ Go での実装仕様(機能単位)
└── tmp/                   作業メモ(未確定・保留事項)
.claude/commands/impl/     実装時に使う予定のコマンド
```

仕様書は、機能ごとに ①(現行の仕様) → ②(設計) → ③(実装仕様)の順に作っています。規約は、②③が従うルールです。

## `.claude` について

実装時に使う予定のコマンドが入っています。実装の6つの手順(実行計画書、セルフチェック、コード生成、セルフチェック、カバレッジ、Quality Review)に対応しています。**暫定です。**

これらのコマンドは、③Go実装仕様書と規約を入力として読みます。そのため、仕様書や規約を修正するときは、コマンドへの影響も考えてください。特に、次を変えるときは要注意です。

- ③の書式: [`計画書/Go実装仕様書/Go実装仕様書_自動生成プロンプト.md`](https://github.com/yuta20253/edu-platform-go-design/blob/main/計画書/Go実装仕様書/Go実装仕様書_自動生成プロンプト.md)
- 規約の章立て、ファイルの名前と置き場所

