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