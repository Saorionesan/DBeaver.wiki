# 二、DBeaver备份还原

> 原生DBeaver还原功能较弱，在此基础上拓展了备份还原功能。
>
> 当前DBeaver 支持以下数据库备份还原:MySQL、Oracle、SQL server、DM、瀚高、人大金仓、Oscar、Clickhouse
>
> 注意:Oracle、SQL server、Clickhouse备份生成的文件只有DBeaver可以还原

**注意:Windows机器请尽量使用exe包进行安装，否则部分备份还原功能将无法使用**

## 1. MySQL备份还原

### 1.1 MySQL备份

1. 在要备份的数据库右击选择工具，点击导出数据库

   ![mysql1](https://images.gitee.com/uploads/images/2021/1009/114642_23123c03_2225904.png "image-20211009111539822.png")

2. 设置备份参数，点击导出按钮

   ![mysql2](https://images.gitee.com/uploads/images/2021/1009/114655_e9cc2f60_2225904.png "image-20211009111800528.png")

3. 等待导出完成

   ![mysql3](https://images.gitee.com/uploads/images/2021/1009/114706_1c32f144_2225904.png "image-20211009111824918.png")

### 1.2 MySQL还原

1. 在要备份的数据库上右击，点击导入数据库

   ![mysql3](https://images.gitee.com/uploads/images/2021/1009/114720_ace29766_2225904.png "image-20211009112248353.png")

2. 点击开始进行导入

   ![mysql4](https://images.gitee.com/uploads/images/2021/1009/114733_a5d5bb75_2225904.png "image-20211009112334917.png")

3. 等待导入完成

   ![mysql5](https://images.gitee.com/uploads/images/2021/1009/114743_ff5988f7_2225904.png "image-20211009112358175.png")

## 2. Oracle数据库备份还原

> Oracle、SQL server、Clickhouse备份还原操作方法大致相同此处只演示Oracle
>
> 如果数据库大小超过10G以上建议走原生的备份方式

### 2.1 Oracle数据库备份

1. 在要备份的模式上右键，点击导出

   ![oracle1](https://images.gitee.com/uploads/images/2021/1009/114824_705c6f0e_2225904.png "image-20211009112739132.png")

2. 直接点击开始即可进行导出，一般选择默认配置即可

   ![oracl2](https://images.gitee.com/uploads/images/2021/1009/114934_28dfea84_2225904.png "image-20211009112820565.png")

3. 等待导出完成

   ![oracle3](https://images.gitee.com/uploads/images/2021/1009/114950_9d55ad11_2225904.png "image-20211009113223165.png")

### 2.2 Oracle数据库还原

> 注意;还原前请保证当前模式对其表空间有写入权限，否则将导入失败

1. 在需要导入的模式上右键，点击导入

   > 导入前如果没有权限请先执行这条SQL语句: `ALTER  USER TEST(模式名) QUOTA UNLIMITED ON USERS(该模式所属表空间名)`

![oracle4](https://images.gitee.com/uploads/images/2021/1009/115110_2a27389b_2225904.png "image-20211009113949707.png")

2. 选择备份文件，点击导入

   ![oracle5](https://images.gitee.com/uploads/images/2021/1009/115149_2572267b_2225904.png "image-20211009114021342.png")

3. 等待还原完成

  ![oracle6](https://images.gitee.com/uploads/images/2021/1009/115049_8c7bd47d_2225904.png "image-20211009114335606.png")

FAQ: 如果出现java.io.StreamCorruptedException: invalid stream header: 00000000这种报错,
     极有可能是备份文件前面数据为空，但是输入流仍然读取了数据。可以使用下面代码来读取备份文件进行测试:

```java
        byte[] bytes=new byte[1024*1024*100]; //读取前100M
        File file =new File("C:\\Users\\surive\\Desktop\\test.edb");
        InputStream inputStream=new BufferedInputStream(new FileInputStream(file),100000);
        inputStream.read(bytes);
        System.out.println(new String(bytes));
```

## 3. DM 数据库备份还原

> Oscar、DM、瀚高、人大金仓备份还原方式大致相同，此处只演示DM的备份还原

### 3.1 DM 数据库备份

1. 在要导出的模式上右键，点击备份

   ![DM1](https://images.gitee.com/uploads/images/2021/1009/140819_d74c0966_2225904.png "image-20211009115323238.png")

2. 直接使用默认配置即可导出

  ![DM2](https://images.gitee.com/uploads/images/2021/1009/140831_ebb23b51_2225904.png "image-20211009115354246.png")

3. 等待备份完成

  ![DM3](https://images.gitee.com/uploads/images/2021/1009/140840_509e244b_2225904.png "image-20211009134039793.png")

### 3.2 DM数据库还原

1. 在需要导入的模式上右键点击导入

   ![DM4](https://images.gitee.com/uploads/images/2021/1009/140852_a9cebced_2225904.png "image-20211009140208288.png")

2. 设置导入参数,点击导入

   ![DM5](https://images.gitee.com/uploads/images/2021/1009/140902_72e802b4_2225904.png "image-20211009140331642.png")

3. 等待还原完成

   ![DM6](https://images.gitee.com/uploads/images/2021/1009/140914_2c014aca_2225904.png "image-20211009140553887.png")

