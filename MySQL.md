# 設定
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