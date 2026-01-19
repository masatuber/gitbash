# gitbash
git コマンドのみ
```text
リモートの複製とローカルに落とす
git clone ブランチ名（もしくはURL）

readme なしで追加リモートコマンド実行
git remote add origin url

ローカルに「.git」ディレクトリが作成される。
git init

空でもコミットする
git commit --allow-empty -m "　"

全てステージングする
git add *  git add .

変更コメントのみ
git commit -m “追加”

リモートに反映
git push --all


現在のリモートリポジトリ（ローカルがオリジン）に反映
git push origin　main

ブランチ切り替え
git checkout main

テストブランチ発行し移動
git checkout -b test1

マージ先のブランチに切り替えます。ここではmainブランチに切替
git merge めいん

ブランチの変更をローカルリポジトリに取得してマージするコマンド
git pull　origin　main

現在のブランチをURL付きで確認する
git remote -v 

ローカルブランチの一覧を表示
git branch -vv

ローカルブランチとリモートブランチの一覧表示
git branch -a

フォルダとファイルを表示
git ls-tree --name-only --full-name HEAD src/

強制プッシュする
git push -f

対象ファイルを 削除し 、Gitの管理外にする
git rm {ファイルパス}

git init でローカルリポジトリを作る
git add でコミットするファイルを指定する
git commit でコミット（セーブ）
GitHub上にリモートリポジトリを作る
git remote add でローカルリポジトリとリモートリポジトリを紐づける
git push -u origin head でローカルリポジトリでコミットしたものをリモートリポジトリに反映して同期

! [rejected] practice1 -> practice1 (fetch first) error: failed to push some refs to
自分のローカルには存在しないコミットがあるため、push が拒否されている状態です。
通常は git pull でリモートの変更を取り込んでから git push すれば解決します。
git pull origin  branch
プッシュできないとき
git status
git branch
git log --oneline --graph --all
```
