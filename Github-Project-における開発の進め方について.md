## Github Project is 何

GitHub が提供するプロジェクト運用のためのツール

## なぜ導入したのか

* GitHub とのシームレスな連携が行えるから(issue、PRとの紐付け)
* 進捗状況を視覚化
* issue駆動で開発を進めるため相性が良い

## 基本的なダッシュボードの見方

* `No Status` 👉 ステータスが`no status`に設定されてあるタスクのみをテーブル形式で表示します。(issue作成時に自動で作成されるものがここに入る感じ)

* `Assign Me` 👉 自分がアサインされているタスクのみをカンバン形式で表示します。

* `All` 👉 チーム全体のタスクをカンバン形式で表示します。

* `Frontend` 👉 `Frontend`のラベルが付いてあるタスクのみをカンバン形式で表示します。

* `Backend` 👉 `Backend`のラベルが付いてあるタスクのみをカンバン形式で表示します。

<img width="1585" alt="image" src="https://github.com/qin-team-recipe/06-recipe-app/assets/95360878/514aa582-f31b-46b1-8519-caaa381dbdcb">

## 使い方・注意点

* issueを作成すると自動的に ステータス:No Status 状態のタスクが追加されるため、Backlog:ステータス に切り替え、適切なマイルストーンを設定してください。

* issueとPull Requestを紐付けることを意識してください。(連携を取りやすくするために導入しているため)

参考 : https://docs.github.com/ja/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue


私自身、実案件で運用しているわけではないので、運用方法に間違いがあると思いますので、何かありましたらSlack等でご連絡下さい。

その他、Github Project の使い方については以下を参考にして下さい🙏 

https://docs.github.com/ja/issues/planning-and-tracking-with-projects
