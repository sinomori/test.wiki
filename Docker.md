# 最初にやっておくこと
* SQLとLaravelの文字コード設定
* Apacheのぶつからないポート8000とか
* MySQLのユーザー名パスワード設定

# apacheのエラー
PS D:\laravel\laradock> docker-compose up -d apache2
laradock_docker-in-docker_1 is up-to-date
laradock_workspace_1 is up-to-date
laradock_php-fpm_1 is up-to-date
Recreating laradock_apache2_1 ... error

ERROR: for laradock_apache2_1  Cannot start service apache2: driver failed programming external connectivity on endpoint laradock_apache2_1 (d9a1984b5b47962b05f65569d0711b9b9ce87dd71b1585172e05f39da9c358e0): Error starting userland proxy: Bind for 0.0.0.0:80: unexpected error Permission denied

ERROR: for apache2  Cannot start service apache2: driver failed programming external connectivity on endpoint laradock_apache2_1 (d9a1984b5b47962b05f65569d0711b9b9ce87dd71b1585172e05f39da9c358e0): Error starting userland proxy: Bind for 0.0.0.0:80: unexpected error Permission denied
ERROR: Encountered errors while bringing up the project.

→.envのポートを空いているポートへ8000など

# Docker for Windowsの入れ方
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

## Dockerでのphp artisan
`PS D:\laravel\site> docker exec -it laradock_workspace_1 bash`
`root@1df4fc02af12:/var/www# ls`
`laradock  my_app_old  site`
`root@1df4fc02af12:/var/www# cd site`
`root@1df4fc02af12:/var/www/site# ls`
`app        composer.json  database      phpunit.xml  resources   storage  webpack.mix.js`
`artisan    composer.lock  nbproject     public       routes      tests`
`bootstrap  config         package.json  readme.md    server.php  vendor`
`root@1df4fc02af12:/var/www/site# php artisan make:provider HelloServiceProvider`
`Provider created successfully.`
`root@1df4fc02af12:/var/www/site#`

# Dockerのmysql
/etc/mysql/conf.d　配下にある*.cnfを読み込んで開始する。