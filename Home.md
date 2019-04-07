能够在 “运行时” 创建实例属性，是 python 类的优秀特性之一

> * [使用手册](https://github.com/meetbill/redis-orm/wiki/use)
> * [代码说明](https://github.com/meetbill/redis-orm/wiki/code)

[metaclass](https://github.com/meetbill/redis-orm/wiki/metaclass)

## pipeline 与 transation

pipeline 不仅仅用来批量的提交命令，还用来实现事务 transation。
```
使用 transaction 与否不同之处在与创建 pipeline 实例的时候，transaction 是否打开，默认是打开的。即
（1） r.pipeline(transaction=False) 使用的 pipeline 功能
（2） r.pipeline() 使用的事务功能，python 中 redis 事务是通过 pipeline 的封装实现的
```

