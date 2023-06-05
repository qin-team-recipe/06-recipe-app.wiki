# 開発キックオフMTG_20130605

## ✅ 決定事項

🚧FIXME：会議終了後に埋める

## 📝 内容
### 開発キックオフMTGのゴール
各自が自分のTODOがわかり、作業着手できる状態となること

### バックエンドの件
- みんなバックエンド希望！→がっつり別アプリでもよいのでは？
  - Express?
  - NestJS?
  - あと何かある？
- APIスキーマ定義は少々お待ちを。。
  - ki-taさんとかきおで進めていく想定です！他にやりたい人！🙋‍♂️

### ディレクトリ構成・使用パッケージ

- [かきお考案](https://github.com/qin-team-recipe/06-recipe-app)
- [ENDさん考案](https://github.com/XNCOAISN/qin-team-recipe-structure-example)

### コミットルール / PRルール

- [ki-taさん考案](https://qinsalon.slack.com/files/T01FHU7HLER/F059ZUXE6MR?origin_team=T01FHU7HLER)


### 🚧コードレビュー担当者

- フロントエンド
  - 担当者：END
    - かきお
  - 担当者：かきお
    - END
- バックエンド
  - 担当者：END
    - かきお
  - 担当者： {FIXME}
    - {FIXME}

### タスクの割り振り素案
- [Slackにて投票実施](https://qinsalon.slack.com/archives/C059JSRPRA5/p1685924129863709)
- [【チーム06】レシピアプリ管理台帳](https://docs.google.com/spreadsheets/d/1ZvfixYTq-6rU7vICbrXRhv4G_c8UXRXI5xzdiFWdBPI/edit#gid=0)<br>
👆すみません。。直近時間がなかったため、一旦簡単にスプシに書いております。こちら、おいおいIssueやProjectに落とし込んでいきます。
- 🚧最初の1画面くらいはここで決めたいです！
- エラーハンドリング（フロント）、ki-taさんにおまかせ説

### その他
- 🚧データベースの種類は何使う？（MySQL / PostgreSQL）
  - ローカル環境の ID/PW は合わせたいですね。
  - かきおの方でDockerfileを用意しようかなと考え中。。（テンプレ作成済みなので。）🤔
- 🚧URLはひとまずこんな感じ？→[URL一覧](https://github.com/qin-team-recipe/06-recipe-app/wiki/URL%E4%B8%80%E8%A6%A7)
- Storybook ってどうなんですかね。。？🤔
  - 個人的には使ってみたい（利益考えずの好奇心）
  - そもそも保守前提の技術？
- Wiki のトップがHOMEでダサいのですが、いい感じにできないですかね…？🤔
  - 「こうすると Wiki はみやすいよ！」とかあれば、超教えて欲しい

### アナウンス
- Githubチームリポジトリに招待するため、Githubアカウントを教えてください。
- バックエンド開発する方には　PlanetScaleのメンバー権限を付与しますので、メールアドレスを教えてください。
- バックエンド側のタスク割り振り等は現在奮闘中ですので、少々お待ちください…🙏
- 今後のざっと流れ（既出話）
  - ENDさんがフロント・バック・DB接続
  - ki-taさん・かきおがAPIスキーマ定義
  - みんなどんどんフロント開発