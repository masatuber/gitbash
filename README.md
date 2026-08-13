## git コマンドのみ

```text
リモート変更をローカルリポジトリに取得して最新にする
git pull origin main

リモート複製とローカルに落とす
git clone ブランチ名（もしくはURL）

ローカルGit→（リモートリポジトリ）設定する
git remote add origin url

ローカルに「.git」ディレクトリが作成される。
git init

全てステージングする
git add *  git add .

空でもコミットする
git commit --allow-empty -m "　"

変更コメントのみ
git commit -m “追加”

リモートに反映
git push --all

ローカルリポジトリをリモートリポジトリに同期する
git fetch origin

branch切替
git switch

ブランチ切り替え
git checkout main

テストブランチ発行し移動
git checkout -b test

ブランチで行った変更を別のブランチに統合する作業（switch後）
git merge feature

___ここから確認コマンド
ブランチの一覧表示
 git branch

現在のブランチをURL付きで確認する
git remote -v 

ローカルブランチの一覧を表示
git branch -vv

ローカルブランチとリモートブランチの一覧表示
git branch -a

フォルダとファイルを表示
git ls-tree --name-only --full-name HEAD src/

gitのログを確認する
git log

現在の状態
git status

現在のリモートリポジトリ（ローカルがオリジン）に反映
git push origin　main
__ここから削除、強制など
強制プッシュする
git push -f

対象ファイルを 削除し 、Gitの管理外にする
git rm {ファイルパス}

git addを取り消す
 git reset HEAD または　git reset HEAD　(ファイル名)

１つ前に戻る
git reset --hard HEAD^
直前に戻る
git reset --hard HEAD

Gitコマンド一覧
https://qiita.com/fukumone/items/73e1a9a62c5e4454263b

エラーメッセージ
! [rejected] practice1 -> practice1 (fetch first) error: failed to push some refs to
自分のローカルには存在しないコミットがあるため、push が拒否されている状態です。
通常は git pull でリモートの変更を取り込んでから git push すれば解決します。
git pull origin  branch
プッシュできないとき
git status
git branch
git log --oneline --graph --all
```
