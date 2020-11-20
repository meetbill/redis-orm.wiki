# 五行（配置管理）
<!-- vim-markdown-toc GFM -->

* [1 项目概述](#1-项目概述)
    * [1.1 背景介绍及目标](#11-背景介绍及目标)
        * [1.1.1 背景](#111-背景)
        * [1.1.2 目标](#112-目标)
    * [1.2 名词说明](#12-名词说明)
    * [1.3 Roadmap](#13-roadmap)
* [2 需求分析](#2-需求分析)
    * [2.1 功能需求](#21-功能需求)
    * [2.2 非功能需求](#22-非功能需求)
    * [2.3 调研](#23-调研)
        * [2.3.1 业界方案](#231-业界方案)
        * [2.3.2 paas 平台](#232-paas-平台)
            * [配置创建](#配置创建)
            * [配置存储](#配置存储)
            * [配置生成](#配置生成)
* [3 总体设计](#3-总体设计)
    * [3.1 系统架构](#31-系统架构)
    * [3.2 模块简介](#32-模块简介)
    * [3.3 设计与折衷](#33-设计与折衷)
        * [3.3.1 配置发布方式](#331-配置发布方式)
        * [3.3.2 配置版本管理](#332-配置版本管理)
        * [3.3.3 存储 key 的类型](#333-存储-key-的类型)
    * [3.4 潜在风险](#34-潜在风险)
* [4 详细设计](#4-详细设计)
    * [4.1 模块 xx](#41-模块-xx)
        * [4.1.1 交互流程](#411-交互流程)
        * [4.1.2 数据库设计](#412-数据库设计)
            * [表结构 1](#表结构-1)
            * [表结构 2](#表结构-2)
        * [4.1.3 接口形式](#413-接口形式)
            * [4.1.3.1 section （类似 Python 的类）](#4131-section-类似-python-的类)
                * [增](#增)
                * [查](#查)
            * [4.1.3.2 instance （类似将类实例化）](#4132-instance-类似将类实例化)
                * [增](#增-1)
                * [查](#查-1)
                * [删](#删)
            * [4.1.3.3 item (instance 的各个属性）](#4133-item-instance-的各个属性)
                * [增](#增-2)
* [5 传送门](#5-传送门)

<!-- vim-markdown-toc -->

# 1 项目概述
## 1.1 背景介绍及目标

### 1.1.1 背景

配置管理是 PAAS 的基础组件，是业务迭代的重要组成部分，目前存在如下问题：

> * 配置分发
> * 配置检查
> * 配置回滚

### 1.1.2 目标

> * 解决配置文件的管理、存储、发布问题
> * 针对配置文件的**版本管理**、**存储**、**查询**、**修改**进行设计
> * 提供配置文件的文件级的依赖管理，提供配置文件变更的触发机制

## 1.2 名词说明

## 1.3 Roadmap

# 2 需求分析
> 需求分析重点是需求

## 2.1 功能需求

## 2.2 非功能需求

## 2.3 调研

### 2.3.1 业界方案

> * [天猫 App 的动态化配置中心实践](https://www.infoq.cn/article/app-dynamic-configuration/)
> * Facebook 配置中心
> * [360 https://github.com/Qihoo360/QConf](https://github.com/Qihoo360/QConf)

### 2.3.2 paas 平台
#### 配置创建

所谓配置其实就是 "应用程序的变量", 和应用程序息息相关

当我们发布了程序包时，也会有对应需要的配置文件生成，即配置是和发布包绑定的

> * 确定了应用程序包对应配置的默认值
> * 确定了应用程序包涉及哪些配置（不同的版本间可能会增减）

通过 `name`, `program`, `version` 联合主键来标记配置唯一性

> config_item
```
+-------------+--------------+------+-----+---------+-------+
| Field       | Type         | Null | Key | Default | Extra |
+-------------+--------------+------+-----+---------+-------+
| name        | varchar(128) | NO   | PRI | NULL    |       |
| description | varchar(512) | YES  |     | NULL    |       |
| type        | varchar(16)  | NO   |     | NULL    |       |
| default     | varchar(128) | YES  |     | NULL    |       |
| program     | varchar(64)  | NO   | PRI | NULL    |       |
| version     | varchar(32)  | NO   | PRI | NULL    |       |
+-------------+--------------+------+-----+---------+-------+

三个联合组件来标识不同的 version 的 program 的配置项 name

此表是存储的部署包的配置项
```
> 例子 (twemproxy)
```
+-------------------------+-----------------------------------------------------------------------------------------------------+------+---------+-----------+----------+
| name                    | description                                                                                         | type | default | program   | version  |
+-------------------------+-----------------------------------------------------------------------------------------------------+------+---------+-----------+----------+
| auto_eject_hosts        | set if server should be ejected temporarily when it fails consecutively server_failure_limit times. | bool | true    | twemproxy | 1.0.0.0  |
| client_connections      | set the maximum number of client connections can be opened to each server pool                      | int  | 0       | twemproxy | 1.0.0.0  |
| mbuf                    | set size of mbuf chunk in bytes (default: 16384 bytes)                                              | int  | 16384   | twemproxy | 1.0.0.0  |
| server_failure_interval | set time in usecs before we reset the server failures counter                                       | int  | 100000  | twemproxy | 1.0.0.0  |
| server_failure_limit    | set the number of consecutive failures on a server that would lead to it being temporarily ejected  | int  | 3       | twemproxy | 1.0.0.0  |
| server_retry_timeout    | set timeout value in msec to wait for before retrying on a temporarily ejected server               | int  | 2000    | twemproxy | 1.0.0.0  |
| timeout                 | set timeout in msec that we wait for to establish a connection for receive a response               | int  | 20      | twemproxy | 1.0.0.0  |
| verbosity               | set logging level (default: 5, min: 0, max: 11)                                                     | int  | 4       | twemproxy | 1.0.0.0  |
+-------------------------+-----------------------------------------------------------------------------------------------------+------+---------+-----------+----------+
```
#### 配置存储

> redis
```
HGETALL "config:{service}:normal"
1) "config_info"
2) "{\"access_rule\":\"\",\"adapter_timeout\":\"1000\",\"auto_eject_hosts\":\"true\",\"client_connections\":\"0\",\"conn_num\":\"500\",\"conn_retry\":\"1\",\"distribution\":\"random\",\"env\":\"online\",\"hash\":\"crc16\",\"log_level\":\"4\",\"max_response_size\":\"65535\",\"mbuf\":\"16384\",\"msg_max_length_limit\":\"6553600\",\"preconnect\":\"true\",\"redis\":\"true\",\"rediscluster\":\"true\",\"server_failure_limit\":\"3\",\"server_retry_timeout\":\"2000\",\"slowlog\":\"true\",\"slowlog_slower_than\":\"100\",\"thread_num\":\"4\",\"timeout\":\"1000\",\"user_name\":\"meetbill\",\"user_tk\":\"meetbill\",\"verbosity\":\"4\"}"
3) "service"
4) "{service}"
5) "mtime"
6) "1538967701"
7) "type"
8) "normal"
```
每个 service 的配置使用 hash 结构进行存储

```
即默认配置和部署包（镜像）关联，创建 service 时，将会和 service 关联，并将配置存储在 redis 中

类比 Python 语法的话，部署包就是“类”，service 是实例化后的对象，配置就是“类”的属性
```

> 直接获取配置（所有配置 value 都是字符串形式）
```
{
  "access_rule": "",
  "adapter_timeout": "1000",
  "auto_eject_hosts": "true",
  "client_connections": "0",
  "conn_num": "500",
  "conn_retry": "1",
  "distribution": "random",
  "env": "online",
  "hash": "crc16",
  "log_level": "4",
  "max_response_size": "65535",
  "mbuf": "16384",
  "msg_max_length_limit": "6553600",
  "preconnect": "true",
  "redis": "true",
  "rediscluster": "true",
  "server_failure_limit": "3",
  "server_retry_timeout": "2000",
  "slowlog": "true",
  "slowlog_slower_than": "100",
  "thread_num": "4",
  "timeout": "1000",
  "user_name": "meetbill",
  "user_tk": "meetbill",
  "verbosity": "4"
}
```
#### 配置生成

```
服务端 KV + 实例本地的程序
```
程序中含有初始默认配置，通过程序进行生成默认配置和修改配置

# 3 总体设计
> 总体设计重点是设计与折衷

## 3.1 系统架构
> 一般来说会有个简单的架构图，并配以文字对架构进行简要说明；

## 3.2 模块简介
> 架构图中如果有很多模块，需要对各个模块的功能进行简要介绍；

## 3.3 设计与折衷
> 设计与折衷是总体设计中最重要的部分；

### 3.3.1 配置发布方式

> 基本的 KV + 模板生成配置
```
UI 编写模板（模板以.template 为后缀），值
触发上线时，通过本地配置派生工具生成配置
```
> 基本的 KV + 本地的生成脚本进行生成配置
```
程序内编写模板
配置不会主动生成，通过 config-get 获取值 (json)，然后通过 conf-parser 把模板 + 值一起生成配置，这样用户可以加入一些自定义元素
```
### 3.3.2 配置版本管理

> 版本号方式
```
添加版本号字段
配置表只追加不更新
```
> 操作历史方式
```
添加一个操作历史表
对配置的创建，更新，删除时，都对操作历史表进行新增一条记录
```
目前使用"操作历史方式"

### 3.3.3 存储 key 的类型

> zabbix 的 key 类型
```
show tables like 'history%';
+--------------------------+
| Tables_in_rtm (history%) |
+--------------------------+
| history                  | 存放信息类型为浮点数的监控项历史数据
| history_log              | 存放信息类型为日志的监控项历史数据
| history_str              | 存放信息类型为字符的监控项历史数据
| history_text             | 存放信息类型为文本的监控项历史数据
| history_uint             | 存放信息类型为数字（无正负）的监控项历史数据
+--------------------------+
```
类似的配置 / 属性中也可以存储下浮点数，字符，数字三种类型

> * wuxing_float
> * wuxing_uint
> * wuxing_str

这样可以直接使用数据用于统计使用，变更历史可以为：

> * wuxinghistory_float
> * wuxinghistory_uint
> * wuxinghistory_str

## 3.4 潜在风险

# 4 详细设计
> 详细设计重点在“详细”

## 4.1 模块 xx
> （有了数据库 + 接口 + 流程，别的同学拿到详设文档，基本也能够搞定了）

### 4.1.1 交互流程
> 简要的交互可用文字说明，复杂的交互建议使用流程图，交互图或其他图形进行说明

### 4.1.2 数据库设计
#### 表结构 1
> 表结构
```
# Define a model class
class Group(xlib.db.BaseModel):
    """
    group 表结构

    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    appid = IntegerField()
    key = CharField(max_length=64)
    value = CharField(max_length=2048)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)
    u_time = DateTimeField(column_name="u_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_group'
        primary_key = CompositeKey('appid', 'key')
```
#### 表结构 2
> namespace-section- 配置项
```
# Define a model class
class WuxingSection(xlib.db.BaseModel):
    """
    配置模板
    更新频率低
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr), 此处相当于是 1 级分类
    namespace = CharField(max_length=64)
    # 如果 namespace 是 service 的话，这里可能是组件名 twemproxy/memcache, 此处相当于是 2 级分类，对应实际配置的 instance 字段
    section = CharField(max_length=64)
    # 描述此 key 信息
    description = CharField(max_length=64, default="-")
    # 具体配置项字段
    key = CharField(max_length=64)
    # 配置项 value 类型
    type = CharField(max_length=64)
    # 配置项 value 的默认值
    default = CharField(max_length=64)
    # 此模板的版本号
    version = CharField(max_length=64)
    c_time = DateTimeField(column_name="c_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_section'
        primary_key = CompositeKey('namespace', 'section', 'key', 'version')
```
> [namespace-section-version]  - [namespace-instance] 关系表
```
# Define a model class
class WuxingSection2Instance(xlib.db.BaseModel):
    """
    配置模板与配置关联关系
    更新频率低
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr), 此处相当于是 1 级分类
    namespace = CharField(max_length=64)
    # 如果 namespace 是 service 的话，这里可能是组件名 twemproxy/memcache, 此处相当于是 2 级分类，对应实际配置的 instance 字段
    instance = CharField(max_length=64)
    section = CharField(max_length=64)
    version = CharField(max_length=64)
    # 存储配置模板，是个 json
    template = CharField(max_length=4096)
    # 配置是否有效
    is_valid = BooleanField(default=True)
    c_time = DateTimeField(column_name="c_time", default=datetime.now)
    u_time = DateTimeField(column_name="u_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_section_instance'
        primary_key = CompositeKey('namespace', 'instance')

```
> float
```
# Define a model class
class WuxingInstanceFloat(xlib.db.BaseModel):
    """
    五行表结构
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr)
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = DoubleField(default=0)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)
    u_time = DateTimeField(column_name="u_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_instance_float'
        primary_key = CompositeKey('namespace', 'instance', 'key')
```
> int
```
# Define a model class
class WuxingInstanceInt(xlib.db.BaseModel):
    """
    五行表结构
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr)
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = IntegerField(default=0)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)
    u_time = DateTimeField(column_name="u_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_instance_int'
        primary_key = CompositeKey('namespace', 'instance', 'key')
```
> string
```
# Define a model class
class WuxingInstanceString(xlib.db.BaseModel):
    """
    五行表结构
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr)
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = CharField(max_length=2048)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)
    u_time = DateTimeField(column_name="u_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_instance_string'
        primary_key = CompositeKey('namespace', 'instance', 'key')
```
> float
```
# Define a model class
class WuxingHistoryFloat(xlib.db.BaseModel):
    """
    五行表结构，float 历史数据
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = DoubleField(default=0)
    cmd = CharField(max_length=8)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_history_float'
```
> int
```
# Define a model class
class WuxingHistoryInt(xlib.db.BaseModel):
    """
    五行表结构，Int 历史数据
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr)
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = IntegerField(default=0)
    cmd = CharField(max_length=8)
    user = CharField(max_length=64, default="-")
    c_time = DateTimeField(column_name="c_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_history_int'
```
> string
```
# Define a model class
class WuxingHistoryString(xlib.db.BaseModel):
    """
    五行表结构，String 历史数据
    """
    # If none of the fields are initialized with primary_key=True,
    # an auto-incrementing primary key will automatically be created and named 'id'.
    # 命名空间（如 group_config/service_config/group_attr/service_attr/host_attr)
    namespace = CharField(max_length=64)
    instance = CharField(max_length=64)
    key = CharField(max_length=64)
    value = CharField(max_length=2048)
    user = CharField(max_length=64, default="-")
    cmd = CharField(max_length=8)
    c_time = DateTimeField(column_name="c_time", default=datetime.now)

    class Meta(object):
        table_name = 'wuxing_history_string'
```
### 4.1.3 接口形式

#### 4.1.3.1 section （类似 Python 的类）

section 即配置的模板

##### 增
```
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=hostname&type=string&default=-&description=-"
```
> * namespace: 命名空间
> * section: 模块
> * key: 配置项
> * type: 配置项的 value 类型
> * default: 配置项的默认值
> * description: 配置项的简要介绍

> eg:
```
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=hostname&type=string&default=-&description=hostname"
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=region&type=string&default=-&description=host_region"
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=idc&type=string&default=-&description=host_idc"
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=mem_total&type=int&default=-1&description=host_mem"
curl -v "http://127.0.0.1:8222/wuxing/section_create?namespace=hostattr&section=host&version=1.0.0&key=unit_count&type=int&default=-1&description=memcache_and_redis_count"
```
##### 查

```
curl  "http://127.0.0.1:8222/wuxing/section_get?namespace=hostattr&section=host&version=1.0.0"
```

> eg:
```
{
   "data" : {
      "idc" : {
         "namespace" : "hostattr",
         "version" : "1.0.0",
         "section" : "host",
         "default" : "-",
         "description" : "host_idc",
         "key" : "idc",
         "type" : "string",
         "extra" : "{}",
         "c_time" : "2020-10-23 17:14:50"
      },
      "mem_total" : {
         "namespace" : "hostattr",
         "version" : "1.0.0",
         "section" : "host",
         "default" : "-1",
         "description" : "host_mem",
         "key" : "mem_total",
         "type" : "int",
         "extra" : "{}",
         "c_time" : "2020-10-23 17:15:47"
      },
      "unit_count" : {
         "namespace" : "hostattr",
         "version" : "1.0.0",
         "section" : "host",
         "default" : "-1",
         "description" : "memcache_and_redis_count",
         "key" : "unit_count",
         "type" : "int",
         "extra" : "{}",
         "c_time" : "2020-10-23 17:15:55"
      },
      "region" : {
         "namespace" : "hostattr",
         "version" : "1.0.0",
         "section" : "host",
         "default" : "-",
         "description" : "host_region",
         "key" : "region",
         "type" : "string",
         "extra" : "{}",
         "c_time" : "2020-10-23 17:14:42"
      },
      "hostname" : {
         "namespace" : "hostattr",
         "version" : "1.0.0",
         "section" : "host",
         "default" : "-",
         "description" : "hostname",
         "key" : "hostname",
         "type" : "string",
         "extra" : "{}",
         "c_time" : "2020-10-23 17:14:33"
      }
   },
   "stat" : "OK"
}
```

#### 4.1.3.2 instance （类似将类实例化）

##### 增
创建关联关系后，会在表中存储对应 json 字符串，此 json 为配置模板中的默认值
```
curl "http://127.0.0.1:8222/wuxing/instance_create?namespace=hostattr&section=host&version=1.0.0&instance=xx.xx.xx.xx"
```
##### 查
查询数据的返回格式

个人觉得返回 json 是比较友好的，比如
```
{
    key1:{
        key1_attr1: xxx,
        key1_attr2: xxx
    },
    key2:{
        key2_attr1: xxx,
        key2_attr2: xxx
    }
}
```

<details>
<summary>Shiken poller 例子</summary>

poller 返回的 API 接口可以很详细的知道接口的属性（函数，是否会加锁，方法，简要介绍，返回数据 encode 处理方式等）

> curl http://127.0.0.1:7771/api_full
```
{
   "push-actions" : {
      "proto" : "push-actions(actions, sched_id)",
      "need_lock" : true,
      "method" : "POST",
      "doc" : "Push new actions to the scheduler (internal)",
      "encode" : "json"
   },
   "remove-from-conf" : {
      "proto" : "remove-from-conf(sched_id)",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Remove a scheduler connection (internal)",
      "encode" : "json"
   },
   "get-log-level" : {
      "proto" : "get-log-level()",
      "need_lock" : true,
      "method" : "GET",
      "doc" : "Get the current log level in [NOTSET, DEBUG, INFO, WARNING, ERROR, CRITICAL, UNKNOWN]",
      "encode" : "json"
   },
   "api-full" : {
      "proto" : "api-full()",
      "need_lock" : true,
      "method" : "GET",
      "encode" : "json"
   },
   ...
}
```
配置的属性即在 MySQL 新增不同的字段

</details>

> eg:
```
curl -s "http://127.0.0.1:8222/wuxing/instance_get?namespace=hostattr&instance=xx.xx.xx.xx" | json_pp

output:
{
   "data" : {
      "idc" : {
         "value" : "-",
         "name" : "idc",
         "type" : "string",
         "default" : "-",
         "description" : "host_idc"
      },
      "mem_total" : {
         "value" : -1,
         "name" : "mem_total",
         "type" : "int",
         "default" : "-1",
         "description" : "host_mem"
      },
      "unit_count" : {
         "value" : -1,
         "name" : "unit_count",
         "type" : "int",
         "default" : "-1",
         "description" : "memcache_and_redis_count"
      },
      "region" : {
         "value" : "-",
         "name" : "region",
         "type" : "string",
         "default" : "-",
         "description" : "host_region"
      },
      "hostname" : {
         "value" : "-",
         "name" : "hostname",
         "type" : "string",
         "default" : "-",
         "description" : "hostname"
      }
   },
   "stat" : "OK"
}
```
##### 删

删除时仅仅将 is_valid 项设置为 false

```
curl "http://127.0.0.1:8222/wuxing/instance_delete?namespace=hostattr&instance=xx.xx.xx.xx"
```
#### 4.1.3.3 item (instance 的各个属性）

##### 增

创建 instance 的时候会自动创建 instance 的各个 item


# 5 传送门

* [https://github.com/google/gin-config](https://github.com/google/gin-config)
* [https://github.com/mozilla/configman](https://github.com/mozilla/configman)
* [https://github.com/install-logos/ricedb](https://github.com/install-logos/ricedb)
* [https://github.com/opendevops-cn/kerrigan](https://github.com/opendevops-cn/kerrigan) --- 是将整个配置文件当做一个文本存储到数据库中

