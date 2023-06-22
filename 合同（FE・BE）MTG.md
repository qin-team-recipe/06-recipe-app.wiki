# 定例MTG_20230622
## ✅ 決定事項


## 📝 内容
- 


# 定例MTG_20230615

## ✅ 決定事項


## 📝 内容
### 共有事項
- バックエンドからデータ取得について`tRPC`使いましょう！
  - フロント・バック両方やる人は自分で用意する
  - フロントのみの人はバックの人にお願いする
- ひとまずイシューを立てて開発し始めましょう！

### 相談
- サインアップ/サインイン画面の仕様って公開されていましたっけ…？
  - NextAuthのGoogle

# 開発キックオフMTG_20230607

## ✅ 決定事項
- コミットルールについて、ki-taさんの素案をひとまず実行
  - 前提として、Issue駆動開発
  - ※後日、Wikiに掲載
- タスク割り振りは画面単位だが、各自Issueに分割する
- RuntimeはNode.jsを使用（Prismaとの相性を考慮に入れて。）
- Storybookは使用する方針

## 📝 内容
### 開発キックオフMTGのゴール
各自が自分のTODOがわかり、作業着手できる状態となること

### コミットルール・プルリクエストルール（ki-taさん）

- [ki-taさん考案](https://qinsalon.slack.com/files/T01FHU7HLER/F059ZUXE6MR?origin_team=T01FHU7HLER)

### タスク
- こすさんフロント

### その他
- Storybookの使用是非
- Runtimeは Edge? / Node?
- Wikiページをカッコよくする方法知っている人がいたら募集
- prettier / ESLint の設定をみんなから募集し、設定を決める

### 相談
- かきおが行う場合、ディレクトリ構成の修正について、PR出すのが6/9(金)の朝が期待値となるが大丈夫そう？


# 開発キックオフMTG_20130605

## ✅ 決定事項

- バックエンドは別アプリにするか？→しない。
- APIスキーマ定義はki-taさん＆かきおでおこなう。
- ディレクトリ構成はENDさんの指摘をかきおが取り込む
  - 一度しか使わないコンポーネントは`app/`配下
  - コンポーネントディレクトリ・ファイルはパスカルケース
- コードレビューは特定の担当者をつけず、手が空いている人がやる
- テスト→[Next.jsドキュメント](https://nextjs.org/docs/pages/building-your-application/optimizing/testing#setting-up-jest-with-the-rust-compiler)
- 0605キックオフに参加した人は一画面目確定
  - mumei：トップ画面（検索なし）
  - ki-ta：ナビゲーションバー、お気に入り画面、エラーダイアログ（トースト？）
  - かきお：サインアップ画面、ログイン画面
- データベースはMySQL

## 🚧 残課題
- コミットルール・プルリクエストルール（ki-taさん）
- Storybookを詳しそうなki-taさんにお尋ねする
- Runtimeは Edge? / Node?
- URL　一覧のほとんどは決定だが、材料作成ページなどの微妙なページは様子見（モーダルになる可能性があったり…？）
  - 材料ページのURLは変更した方がよさそう→かきおで修正
- Wikiページをカッコよくする方法知っている人がいたら募集
- prettier / ESLint の設定をみんなから募集し、設定を決める

## 📝 内容
### 開発キックオフMTGのゴール
各自が自分のTODOがわかり、作業着手できる状態となること

### バックエンドの件
- 🚧みんなバックエンド希望！→がっつり別アプリでもよいのでは？
  - Express?
  - NestJS?
  - あと何かある？
  - →バックエンドを別アプリにする場合、ディレクトリ構成の素案どうしましょう？
- APIスキーマ定義は少々お待ちを。。
  - ki-taさんとかきおで進めていく想定です！他にやりたい人いますか？🙋‍♂️

### ディレクトリ構成・使用パッケージ

- [かきお考案](https://github.com/qin-team-recipe/06-recipe-app)
- [ENDさん考案](https://github.com/XNCOAISN/qin-team-recipe-structure-example)

- 持ち寄り式

### コミットルール / PRルール

- [ki-taさん考案](https://qinsalon.slack.com/files/T01FHU7HLER/F059ZUXE6MR?origin_team=T01FHU7HLER)

### コードレビュー担当者

- 誰かがやる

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
  - recipeの中の材料
- Storybook ってどうなんですかね。。？🤔
  - 個人的には使ってみたい（利益考えずの好奇心）
  - そもそも保守前提の技術？
- Wiki のトップがHOMEでダサいのですが、いい感じにできないですかね…？🤔
  - 「こうすると Wiki はみやすいよ！」とかあれば、超教えて欲しい

### アナウンス
- バックエンド側のタスク割り振り等は現在奮闘中ですので、少々お待ちください…🙏
- 今後のざっと流れ（既出話）
  - ENDさんがフロント・バック・DB接続
  - ki-taさん・かきおがAPIスキーマ定義
  - みんなどんどんフロント開発

- Edge使う？