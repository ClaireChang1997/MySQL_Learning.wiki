# 資料庫管理系統
## 定義
Data Base Management System 簡稱 DBMS

  | 關聯式資料庫   SQL | 非關聯式資料庫    noSQL / not just SQL
-- | -- | --
定義 | 把資料用多個表格存放起來，並把這些表格串連起來 | 只要不是SQL，就是noSQL   儲存方式包含把資料存成圖、存成檔案、存成key &   value等等   因此也沒有統一的語言   (各個軟體有自己可以認得語言)
全稱 | Structured   Query Language   結構性詢問語言   (其實就是拿來跟關聯式資料庫溝通的語言) |  
代表軟體 | •MySQL   •Oracle   •PostgreSQL   •SQL   Server | •MongoDB   •Redis   •DynamoDB   •Elasticsearch
軟體統稱 | 關聯式資料庫管理系統   RDBMS | 非關聯式資料庫管理系統   NRDBMS

## SQL基本邏輯
* 要在表格(Table)中設定KEY，就可以把不同的表格資訊連接在一起
* Table
   * 行 Row ：表示資料
   * 列 Column ：表示屬性
* 每句結尾都要有”；”
   * 只要沒有分號結尾，既使換行也會被是為是同一句
* 要打備註的時候，在文字前面加上--即可

## Primary Key VS Foreign Key

Primary Key | Foreign Key
-- | -- 
主鍵 | 外鍵
唯一的表示每一筆資料 | 當今天Primary Key出現在其他表格，就會是Foreign Key
就像是名字可以取一樣，但身分證字號一定有唯一性 | 

### 範例
* Primary Key – 橘色 / Foreign Key – 綠色
* “Employee”表格是員工名單， Primary Key就是工號
* “Branch”表格是公司組織架構， Primary Key是單位編號
* 這時就可以在員工名單的表格增加一欄單位編號(branch_id)，讓系統可以抓到每位員工是屬於哪個單位，這時員工名單裡的單位編號就是Foreign Key
* “Works_With”表格是哪個員工服務哪個客戶的對照
   * 因為沒有任何一項數據具有唯一性，因此 “emp_ip” 及 “client_ip”就會同是被設為 Primary Key，亦即當這兩個都相同時，這個數據具有唯一性
![image](https://user-images.githubusercontent.com/48508770/228534708-9ed093fd-5ecd-473a-bdd2-340dd077f731.png)


***

# MySQL 基本語法
## 創建資料庫
* 創建資料庫：CREATE DATABASE `xxx` ;
* 顯示資料庫：SHOW DATABASES;
* 刪除資料庫：DROP DATABASE  `xxx`;
* 使用資料庫：USE `xxx` ;

```SQL=
create database `sql_tutorial` ;
show databases;
use `sql_tutorial` ;
```
## 屬性/資料型態

屬性 | 寫法 | 備註
-- | -- | --
整數 | INT |  
有小數點的數 | DECIMAL(m,n) | 總共有m位數，小數點後面有n位數
字串 | VARCHAR (n) | 字串最多有n個字元
圖片、影片、檔案 | BLOB | 全名 Binary Large Object <br>  用來存放二進制資料
日期 | DATE | YYYY-MM-DD
紀錄時間 | TIMESTAMP | YYYY-MM-DD   HH:MM:SS

## 創建表格

* 建立表格：CREATE TABLE `xxx`( );
   * ( ) 內要填入你的表格資訊
* 檢視表格：DESCRIBE `xxx`;
* 刪除表格：DROP TABLE `xxx`( );
* 增加表格屬性：ALTER TABLE `xxx` ADD xxx  XXX ( );
* 移除表格屬性：ALTER TABLE `xxx` DROP COLUMN xxx ;

```SQL=
CREATE TABLE `student`(
	`student_id` INT AUTO_INCREMENT,
	`name` VARCHAR(20) ,
	`major` VARCHAR(20) ,
	`score` INT ,
	PRIMARY KEY(`student_id`)
);
DESCRIBE `student`;
```

```SQL=
CREATE TABLE `student`(
	`student_id` INT AUTO_INCREMENT,
	`name` VARCHAR(20) ,
	`major` VARCHAR(20) ,
	`score` INT ,
	PRIMARY KEY(`student_id`)
);
ALTER TABLE `student` ADD gpa DECIMAL(3,2);
ALTER TABLE `student` DROP COLUMN `name`;
```

### Primary Key 寫法: 兩種皆可

```SQL=
CREATE TABLE `student`(
	`student_id` INT,
	`name` VARCHAR(20) ,
	`major` VARCHAR(20) ,
	PRIMARY KEY(`student_id`)
);
```

```SQL=
CREATE TABLE `student`(
	`student_id` INT PRIMARY KEY,
	`name` VARCHAR(20) ,
	`major` VARCHAR(20) ,
);
```

## 存入資料
* 填入資料：INSERT INTO `xxx` VALUES(1,"小白","歷史");
   * ( ) 內要填入的資料要按照表格順序；如果想要不按照順序，就要在表格名稱後面加上你想要的順序
   * 如果是填入字串(Varchar)，需要在前後加上單引號或雙引號
   * 其中如果有想要空著的表格，可以填入NULL
* 搜尋表格全部資料：SELECT * FROM `xxx`;
   * “*” 表示 (要撈) 全部資料

```SQL=
INSERT INTO `student` VALUES("小白","英語",50);
INSERT INTO `student` VALUES("小黃","生物",90);
INSERT INTO `student` VALUES("小綠","歷史",NULL);
INSERT INTO `student`(`name`,`score`,`major`) VALUES("小藍",80,"英語");
INSERT INTO `student`(`name`,`major`) VALUES("小黑","化學");

SELECT * FROM `student`;
-- 取得`student`中的所有資料
```

## Constraints 約束

![image](https://user-images.githubusercontent.com/48508770/228540275-38d8a896-eafb-477e-929c-2e07ecea0d2b.png)

## 修改資料

![image](https://user-images.githubusercontent.com/48508770/228541383-d2ea390a-47ec-45c8-af40-a91201d734cd.png)

## 刪除資料

![image](https://user-images.githubusercontent.com/48508770/228541599-b326e7d3-1a4c-408c-b687-f1d813866618.png)

## 取得/搜尋 資料

![image](https://user-images.githubusercontent.com/48508770/228541805-3e361e0b-5b5e-4b1d-aebf-e559d02ba37f.png)


***

# MySQL 進階語法











































































