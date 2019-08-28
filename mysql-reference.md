[MySQL 5.6 Reference Manual](https://dev.mysql.com/doc/refman/5.6/en/)

## 建表

### 数据类型

#### Numeric

> [Numeric Type Overview](https://dev.mysql.com/doc/refman/5.6/en/numeric-type-overview.html)

> [Required Storage and Range for Integer Types Supported by MySQL](https://dev.mysql.com/doc/refman/5.6/en/integer-types.html)


- 为整型数据指定宽度不会影响其数据其数据允许范围和占用空间，对`ZEROFILL`有效
- `2 is true`但是`2 <> true`


#### Date and Time

> [Date and Time Type Overview](https://dev.mysql.com/doc/refman/5.6/en/date-and-time-type-overview.html)

> [Automatic Initialization and Updating for TIMESTAMP and DATETIME](https://dev.mysql.com/doc/refman/5.6/en/timestamp-initialization.html)

- 每个表中第一个`TIMESTAMP`默认是`DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`，可以通过设置默认值或允许为`null`解除

#### String

> [String Type Overview](https://dev.mysql.com/doc/refman/5.6/en/string-type-overview.html)

> [Character Sets, Collations, Unicode](https://dev.mysql.com/doc/refman/5.6/en/charset.html)

- 字符串默认为不区分大小写，通过指定`COLLATE`为`xx_cs`改为大小写敏感
- 使用适当的字符集，如使用`ascii`存储手机号

#### 存储空间

> [Data Type Storage Requirements](https://dev.mysql.com/doc/refman/5.6/en/storage-requirements.html)

### 原则

> [Optimizing Database Structure](https://dev.mysql.com/doc/refman/5.6/en/optimizing-database-structure.html)

- 数据类型越小越好，应选择足够保存数据的最小数据类型
- 数据类型越简单越好，数字优于字符串
- 选择适当的`charset`和`collate`
- 根据业务、阶段和冷热拆分表
    - 商品基本信息和详情
    - 订单、物流、售后
- 关联字段使用相同数据类型，防止隐式转换导致索引失效

    > [Type Conversion in Expression Evaluation](https://dev.mysql.com/doc/refman/5.6/en/type-conversion.html)

## 查询

### 命令

#### show create table

#### show indexes

#### show table status

#### show status

#### show variables

#### show processlist

#### explain



### 索引




#### 主键

#### 唯一键

#### 单列索引

#### 多列索引

#### 前缀索引

#### 部分索引

#### 聚簇索引与非聚簇索引

#### 覆盖索引

#### 创建好的索引

##### 基数

##### 重复索引

##### 控制数量

##### 主键长度

## 事务

### 隔离级别

### 在spring-boot中使用事务
