能够在 “运行时” 创建实例属性，是 python 类的优秀特性之一

> * [使用手册](https://github.com/meetbill/redis-orm/wiki/use)
> * [代码说明](https://github.com/meetbill/redis-orm/wiki/code)

> * 传送门
>   * [redis-py 最新版本 zadd 方法参数有变](https://github.com/meetbill/redis-orm/wiki/zadd)

[metaclass](https://github.com/meetbill/redis-orm/wiki/metaclass)

## pipeline 与 transation

pipeline 不仅仅用来批量的提交命令，还用来实现事务 transation。
```
使用 transaction 与否不同之处在与创建 pipeline 实例的时候，transaction 是否打开，默认是打开的。即
（1） r.pipeline(transaction=False) 使用的 pipeline 功能
（2） r.pipeline() 使用的事务功能，python 中 redis 事务是通过 pipeline 的封装实现的
```
## 概念对比

|SQL 概念	|MongoDB 概念	|Redis orm 概念|解释/说明|
|---|---|---|---|
|database	|database	||数据库|
|table	|collection	||数据库表/集合|
|row	|document	|document|数据记录行/文档|
|column	|field	||数据字段/域|
|index	|index	||索引|
|table joins|	 	||表连接,MongoDB 不支持|
|primary key|	primary key||	主键,MongoDB 自动将 _id 字段设置为主键|

## 使用的 key

[通过 redisorm 写入数据和 redisorm 对 redis 写入的数据对比](https://github.com/meetbill/redis-orm/wiki/demo)

> document 数据记录行/文档
```
string: redisorm:{model_name}:object:{xxxxxxxxxx}
```
> 记录 field 索引
```
set,redisorm:{model_name}:tags:{field_name:field_value}
```