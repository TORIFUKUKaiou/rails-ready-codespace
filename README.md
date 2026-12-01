# Rails Ready Codespace

Ubuntu 24.04 LTS に Ruby 3.4.13・Rails 8.1.4.1・SQLite を用意した、Rails 学習用の開発環境です。

GitHubへの公開後、リポジトリの **Code → Codespaces → Create codespace on main** から起動できます。ローカルでは、VS CodeのDev Containers拡張機能でこのフォルダを開いてください。

ターミナルの開始位置は `/home/vscode` です。次のコマンドで環境を確認できます。

```bash
whoami
pwd
ruby -v
rails -v
sqlite3 --version
```

ユーザーが `vscode`、作業場所が `/home/vscode`、Ruby の表示が `ruby 3.4.13` で始まることを確認します。Rails が `Rails 8.1.4.1`、SQLite がバージョン番号を表示すれば準備完了です。

アプリ作成は教材に沿って `rails new` から行います。アプリやDBは事前に用意していません。

## 配布環境の完了条件

- 空の Codespace を新規作成でき、ターミナルが `vscode` ユーザーで `/home/vscode` から始まることを `whoami` と `pwd` で確認する。
- `ruby -v`、`rails -v`、`sqlite3 --version` が成功し、Ruby と Rails の版がこの README と利用教材の指定に合っている。
- 起動直後の環境には開発ツールが揃っている。教材のアプリ、DB、RSpec 設定、テストは学生が作成する。アプリの `bundle install`、DB 準備、Rails サーバー起動は学生が実行する。
- 検証用 Codespace で、第16週 Practice の準備手順に沿って新規アプリを作る。依存 gem のインストールと migration が成功し、ポート3000の転送先で記事の登録・表示・更新・削除ができる。
- ベースイメージや Rails の版を変えるときは、当該版のサポート期間と公開済みのセキュリティ修正を確認する。README と利用教材の版指定を揃え、確認した環境・バージョン・操作結果を変更 PR に記録する。

Railsサーバーは `bin/rails server -b 0.0.0.0` で起動し、転送されたポート3000から開きます。

`/home/vscode` に作ったアプリは、Codespacesのコンテナを再ビルドすると失われます。再ビルド前に変更をGitHubなどへ保存してください。
