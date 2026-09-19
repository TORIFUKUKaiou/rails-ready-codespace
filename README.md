# Rails Ready Codespace

Ruby 3.2・Rails 8.0.2.1・SQLiteを用意した、Rails学習用の開発環境です。

GitHubへの公開後、リポジトリの **Code → Codespaces → Create codespace on main** から起動できます。ローカルでは、VS CodeのDev Containers拡張機能でこのフォルダを開いてください。

ターミナルの開始位置は `/home/vscode` です。次のコマンドで環境を確認できます。

```bash
ruby -v
rails -v
sqlite3 --version
```

それぞれのバージョンが表示され、Railsが `Rails 8.0.2.1` なら準備完了です。

アプリ作成は教材に沿って `rails new` から行います。アプリやDBは事前に用意していません。

Railsサーバーは `bin/rails server -b 0.0.0.0` で起動し、転送されたポート3000から開きます。

`/home/vscode` に作ったアプリは、Codespacesのコンテナを再ビルドすると失われます。再ビルド前に変更をGitHubなどへ保存してください。
