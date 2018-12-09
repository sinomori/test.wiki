#Docker for Windowsの入れ方
https://blog.ipswitch.com/jp/creating-your-first-windows-container-with-docker-for-windows

# laradockの使い方
https://qiita.com/tdkn/items/b8aa24cca0ba2904f8e7

https://qiita.com/niisan-tokyo/items/d4485b8bb4fbfcfcc6be

https://tadaken3.hatenablog.jp/entry/laradock-laravel

# できなかったこと
my.confのコピーして文字コードの変更

# Dockerのコマンド
## bash
docker exec -it mysql bash
## 停止
### 停止
docker stop
### そしてコンテナを削除
docker down
## 作成
docker build 
### 作成テスト
docker build -t mysql.
## 開始
### 未作成なら作成しバックグラウンド実行
docker-compose up -d mysql
### 作成済みを実行
docker-compose start

# Dockerのmysql
/etc/mysql/conf.d　配下にある*.cnfを読み込んで開始する。