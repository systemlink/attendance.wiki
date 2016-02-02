## リモート接続先を追加

1. git remote -v # 現在のリモート接続先を確認
2. git remote add inoh https://github.com/inoh/attendance.git # 最新化元のリモート先を追加 

## リポジトリ最新化

1. git checkout master # リポジトリ作成
2. git fetch origin master # originの最新情報をローカルリポジトリにもってくる
3. git reset --hard FETCH_HEAD # ローカルリポジトリを最新にする