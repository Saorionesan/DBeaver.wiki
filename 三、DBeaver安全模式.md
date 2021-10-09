# 三、DBeaver安全模式

> 当前安全模式只支持MySQL、Oracle、SQLServer、DM 四个数据库

## 1. 安全模式解析

> 当在SQL编辑框中执行delete、update、drop等危险操作语句时将会弹出提示。

由于用户在执行删除或者更新语句时，如果产生误操作将会导致数据删除，而从MySQL binlong中去恢复数据又过于麻烦。为此开发了安全模式。当数据库连接开启安全模式时，DBeaver在执行delete、update、drop等语句将会弹出提示并且会将删除的数据存入备份表中，方便误删除数据时进行恢复。

## 2. 安全模式开启与关闭

> 安全模式默认关闭，需要手动打开

**FAQ:如果开启安全模式，数据库中将会产生额外的以YANYSK后缀结尾的备份表存放在数据回收站模块下。业务中可能需要根据相应的后缀进行过滤**

1. 右击需要开启安全模式的连接，点击编辑连接

   ![MySQL1](https://images.gitee.com/uploads/images/2021/1009/151321_65406131_2225904.png "image-20211009143426715.png")

2. 选择常规 勾选安全连接按钮

   ![MySQL2](https://images.gitee.com/uploads/images/2021/1009/151336_f7e1b843_2225904.png "image-20211009143528879.png")

## 3. 安全模式使用

> 开启安全连接后，执行delete、drop等语句将会进行提示并修改。

### 3.1 执行delete、update语句

1. 开启安全模式后执行delete语句将会弹出提示并且需要确认

   ![MySQL3](https://images.gitee.com/uploads/images/2021/1009/154039_05ab2f2e_2225904.png "image-20211009144420101_mosaic.png")

2. 选择存入数据库将会产生备份表放在数据回收站中

   ![MySQL4](https://images.gitee.com/uploads/images/2021/1009/151403_ca7d2cf4_2225904.png "image-20211009144511504.png")

3. 数据回收站中将会拥有一张以yanysk结尾的对应备份表

   ![MySQL5](https://images.gitee.com/uploads/images/2021/1009/151414_fa0d5e2b_2225904.png "image-20211009144740843.png")

### 3.2  寻找对应的备份表

> 随着delete语句执行的增多，数据回收站中的备份表也将越来越多。此处介绍几个能够快速寻找备份表的SQL

#### 3.2.1 MySQL 寻找备份表SQL

```mysql
-- 例:此处寻找 2021-10-09 在accounts表上执行的delete操作生成的备份表
-- 该SQL将查出对应备份表的所有信息
select
	*
from
	information_schema.TABLES
where
	TABLE_SCHEMA = 'ysk2' -- 备份表所在的模式
	and TABLE_NAME like '%accounts%' -- 执行delete操作的原表名
	and TABLE_COMMENT like '%2021-10-09%' -- 执行delete操作的时间
```

#### 3.2.2 Oracle寻找备份表SQL

```mysql
-- 例:此处寻找 2021-10-09 在ACCOUNTS表上执行的delete操作生成的备份表
-- 该SQL将查出对应备份表的所有信息
SELECT
	*
FROM
	SYS.ALL_TAB_COMMENTS
WHERE
	OWNER = 'YSK9' -- 备份表所在的模式
	AND TABLE_NAME LIKE '%ACCOUNTS%' -- 执行delete操作的原表名
	AND COMMENTS LIKE '%2021-10-09%' -- 执行delete操作的时间
```

