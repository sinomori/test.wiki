# DockerからのMySQL
環境変数<br>
MYSQL_DATABASE<br>
MYSQL_USER<br>
MYSQL_PASSWORD<br>
MYSQL_ROOT_PASSWORD<br>
ポート<br>
3306:3306<br>
データ格納ディレクトリ指定<br>
空フォルダーならどこでもいい、空出ないとエラーになる。<br>


# WorkBenchのショートカットキー
https://programmingnavi.com/666/#1SQL

# 設定
https://qiita.com/yamazaki/items/d9d3c56f8058ec1e5f65
## 謎
character_set_database
が変わらない

## 文字コードの調べ方
show variables like '%char%';

## confの場所
cd /etc/mysql/conf.d/

## ログイン
mysql --user=root --password=pass

## 文字コードなどの設定
status

## 文字コード
カラム毎に文字コードが設定されている。
テーブルDefaultを変えても、反映されていない場合がある。
ALTER TABLE id_country CHARSET=utf8;
ALTER TABLE id_country CONVERT TO CHARACTER SET utf8;

https://qiita.com/yukiyoshimura/items/d44a98021608c8f8a52a

## テーブルデータの削除
delete from table_name

## 文字列の結合
「||」と「+」は使えない。前者は演算子にあたる。
CONCAT('','','')を使用

## 一時テーブル
DROP TABLE IF EXISTS hope_work_place_abroad;
create temporary table hope_work_place_abroad(
		can_pano varchar(15),
		hope_work_place_abroad varchar(128)
);


カーソルは、SELECTの戻り値のポインタ的なもので、cursor型として定義します。
「DECLARE cr1 cursor FOR」の後に、そのカーソルで呼び出したいSQLを記述します。
「DECLARE continue handler FOR not found SET eod = 1;」は、カーソル呼び出しの際に、データが存在しなくなったら変数eodに1をセットするというhandlerを定義します。これでSELECTが終了したかどうかを判定します。
カーソルのDECLAREは通常変数のDECLAREの後に定義する必要があります。
    DECLARE cr1 cursor FOR SELECT a, b FROM test_table;
    DECLARE out_c int;

のようにしてしまうと、
ERROR 1337 (42000): Variable or condition declaration after cursor or handler declaration

というエラーになります