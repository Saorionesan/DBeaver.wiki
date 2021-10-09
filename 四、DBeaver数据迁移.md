# 四、DBeaver数据迁移

> 由于项目国产化的需要，我们在数据源比较的基础上增加了数据迁移功能

**DBeaver 目前支持以下数据库进行迁移，后续将会不断支持其他数据库**

1. DM、Kingbase、SQLServer、Oracle、Oscar、PgSQL ==> MySQL
2. MySQL ==> ClickHouse
3. Kingbase、MySQL、Oracle、Oscar、SQLServer ==> DM
4. MySQL、Oracle、SQLServer ==> Kingbase
5. MySQL 、Oracle ==> SQLServer
6. DM、MySQL、Oscar、SQLServer ==> Oracle
7. DM、MySQL、Oracle、SQLServer ==> Oscar

**当前数据迁移仅为全量迁移**

## 1、数据迁移操作方法

**注意: 如果目标库为Kingbase 或者SQLServer时请将目标库设置为默认对象，否则执行SQL将会出现问题 ！！！**

比如此处kingbase目标库为bak，那么就需要在bak上面右键设置为默认对象

![tranfer1](https://images.gitee.com/uploads/images/2021/1009/160601_43628d73_2225904.png "image-20211009154701898.png")

**此处以MySQL数据库 ysktest123 到Oracle 数据库 YSKTEST123为例，其他数据库迁移方式大致相同**

**请确保需要迁移的数据库保留足够的资源，因为在迁移前会执行大量的SQL进行数据库结构比较**

1. 右击MySQL数据库 ysktest123，选择比较更新结构

   ![tranfer2](https://images.gitee.com/uploads/images/2021/1009/160617_b74065b7_2225904.png "image-20211009155040032.png")

2. 选择需要比较的Oracle数据库，点击compare等待比较完成

  ![tranfer3](https://images.gitee.com/uploads/images/2021/1009/160701_a5c3d5f7_2225904.png "image-20211009155750106.png")

3. 比较完成点击数据迁移，进行数据库结构与数据迁移

   ![tranfer4](https://images.gitee.com/uploads/images/2021/1009/160719_b7eab3be_2225904.png "image-20211009160032082.png")

4. 配置相关性能参数，一般默认即可

   ![tranfer5](https://images.gitee.com/uploads/images/2021/1009/160738_4354b650_2225904.png "image-20211009160112279.png")

5. 点击确定，迁移模式下结构与数据，并查看迁移日志

   ![tranfer6](https://images.gitee.com/uploads/images/2021/1009/160800_73e8ea36_2225904.png "image-20211009160331582.png")

6. 根据日志中的报错进行修正

