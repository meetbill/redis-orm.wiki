## 使用手册


<!-- vim-markdown-toc GFM -->

* [1 设置 redis](#1-设置-redis)
* [2 创建表类](#2-创建表类)
* [3 操作表中数据](#3-操作表中数据)
    * [3.1 创建数据](#31-创建数据)
    * [3.2 查找数据](#32-查找数据)
    * [3.3 查询数据](#33-查询数据)
        * [3.3.1 根据条件获取数据](#331-根据条件获取数据)
        * [3.3.2 获取所有数据](#332-获取所有数据)
    * [3.4 删除数据](#34-删除数据)
    * [3.5 清理过期数据](#35-清理过期数据)
* [4 其他操作](#4-其他操作)
    * [4.1 设置 unique](#41-设置-unique)
        * [使用方法](#使用方法)
    * [4.2 设置忽略字段](#42-设置忽略字段)
        * [使用方法](#使用方法-1)

<!-- vim-markdown-toc -->

## 1 设置 redis 

```
redisorm.setup_redis("default","127.0.0.1",6379)
print redisorm.SYSTEMS
```
## 2 创建表类
```
import redisorm
class User(redisorm.Model):pass
```
## 3 操作表中数据
### 3.1 创建数据
```
print "########################## create"
print User.objects.create(name='wangbin', age=26)
print User.objects.create(name='meetbill', age=26)
print User.objects.create(name='meetbill_expire', age=26,expire=3)
print User.objects.create(name='meetbill', age=25)
```
### 3.2 查找数据
```
print "########################## find"
print User.objects.find(age=26)
print User.objects.find(age=26).list()
print User.objects.find(age=26).list()[0].tags
```
### 3.3 查询数据
#### 3.3.1 根据条件获取数据
```
print "########################## [get data]"
for info in User.objects.find(age=26).list():
    print "attrs:[%s] expire:[%s]"%(info.attrs,User.ttl(info))
print "-------------------------- [get data] test expire"
time.sleep(4)
for info in User.objects.find(age=26).list():
    print info.attrs

```

> instance demo
```
{
	'unique_tag': u 'name:wise-miplimit',
	'_saved_tags': [u 'slot:0', u 'handshake:0', u 'slice:4', u 'name:wise-miplimit', u 'id:vQKjQMqGqj56z2Gc', u 'expire:None', u 'time:2020-02-07 19:30:01', u 'fail:0', u 'controller_check:1'],
	'tags': [u 'handshake:0', u 'slice:4', u 'time:2020-02-07 19:30:01', u 'name:wise-miplimit', u 'controller_check:1', u 'slot:0', u 'fail:0'],
	'expire': None,
	'attrs': {
		'slot': 0,
		'handshake': 0,
		'slice': 4,
		'name': 'wise-miplimit',
		'time': '2020-02-07 19:30:01',
		'fail': 0,
		'controller_check': 1
	},
	'id': 'vQKjQMqGqj56z2Gc'
}
```
#### 3.3.2 获取所有数据
```
print "########################## all"
for info in User.objects.all().list():
    print info.attrs
```
### 3.4 删除数据
```
print "########################## delete_instance"
for info  in  User.objects.all().list():
    print "[id]%s [tags]%s \n"%(info.id,info.tags)
    print User.objects.delete_instance(info)
```
### 3.5 清理过期数据
```
User.objects.expire()
```
备注：进行 get 数据时，有 1% 的机会会触发清理过期数据操作，代码如下：
```
if random_true(0.01):
    self.expire()
```

## 4 其他操作

### 4.1 设置 unique

设置表中的 unique 字段，如果发现已存在，则会删除已有的数据，使用最新的数据

#### 使用方法

```
class User(redisorm.Model):
    unique_field = "name"
    pass
```

### 4.2 设置忽略字段

有些字段内容过多时，生成 tag 就会比较占用空间，这个时候可以进行将某些字段进行忽略

#### 使用方法

```
class User(redisorm.Model):
    unique_field = "name"
    # 可以通过设置 exclude_attrs 来进行设置忽略字段 
    exclude_attrs = ["desc"]
    pass
```
