## Swagger（API 仕様書）

### 前提

#### 前提 ①DockerDesktop をインストールする

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)をインストールする。

#### 前提 ②npm パッケージをインストールする

- `specs/` にて npm パッケージをインストールする。
  - `cd specs`
  - `npm ci`

### ①Swagger の統合 watch 処理を起動する

Swagger は `specs/`直下の `swagger.yaml` を見て、SwaggerUI を表示しています。<br>
このリポジトリでは、`src/`配下に記載したコンポーネントファイル（`.yaml`形式）を自動で統合する形で `swagger.yaml`を作成しています。<br>
本処理を走らせることで、初めて SwaggerUI が更新されるので、コンポーネントファイルを編集する際には必ず、本処理を走らせてください。

#### 操作

- 新規ターミナルを開く
- `specs/`にて、`gulpfile.js`を起動する
  - `cd specs`
  - `npm start`

### ①Swagger の統合 watch 処理を起動する

Swagger は `specs/`直下の `swagger.yaml` を見て、SwaggerUI を表示しています。<br>
このリポジトリでは、`src/`配下に記載したコンポーネントファイル（`.yaml`形式）を自動で統合する形で `swagger.yaml`を作成しています。<br>
本処理を走らせることで、初めて SwaggerUI が更新されるので、コンポーネントファイルを編集する際には必ず、本処理を走らせてください。

#### 操作

- 新規ターミナルを開く
- `specs/`にて、`gulpfile.js`を起動する
  - `cd specs`
  - `npm start`

### ②SwaggerUI をコンテナを利用して起動する

SwaggerUI を起動する際、Docker コンテナを使用します。

#### 操作

- 新規ターミナルを開く
- `specs/`にて、コンテナを立ち上げる
  - `cd specs`
  - `docker-compose up`
- [http://localhost:50000](http://localhost:50000)にアクセスする。
  - ※ [http://localhost:50001](http://localhost:50001)は API モックになっています。（今回は使用しなくてよいとは思っています）
