--------
- String, list, 和set命令
- hash, sorted set命令
- pub/sub命令
- 其他命令 

--------

## STRING
- string数字操作命令
![string数字操作](attachment/img/2/string-number-command.png)

- value操作命令
![string值操作](attachment/img/2/string-value-command.png)

## LIST
- list通用操作
![list通用操作](attachment/img/2/list-common-command.png)

- list位元和元素移动操作
![list位元和元素移动操作](attachment/img/2/list-bit-command.png)

## SET
- set通用操作
![set通用操作](attachment/img/2/set-common-command.png)

- set集合操作
![set集合操作](attachment/img/2/set-collection-command.png)

## HASH
![hash通用操作-1](attachment/img/2/hash-common-command-1.png)

![hash通用操作-2](attachment/img/2/hash-common-command-2.png)

## ZSET
![zset通用操作](attachment/img/2/zset-common-command.png)

![zset其他操作](attachment/img/2/zset-other-command.png)

## Pub/Sub
![pub/sub操作](attachment/img/2/pub-sub-command.png)
- pub/sub命令使用的两个注意:
	- 如果一个client订阅(*subscribe*)了某个通道(*channel*),但处理速度比较慢, 会导致消息不断缓存在redis server上,最终因超过内存分配上限而被操作系统停掉.(redis新版本中不会出现此问题, 因为新增了个配置项 client-output-buffer-limit, 当buffer超过此限制, 会disconnect 订阅的client)
	- 可靠性问题. 如果订阅client断开并在重连过程中有消息发送过来, 则client收不到此消息

## 其他命令
### 排序
![排序操作](attachment/img/2/sort-command.png)

### 事务
WATCH, MULTI, EXEC, UNWATCH,和 DISCARD
- redis事务不同于数据库事务, 他是完全窜行的,且不存在成功提交, 失败回滚的概念
- 基本的redis事务由multi/exec两个命令完成. 当redis看到multi命令后, 会队列缓存(*queue*)其后的命令. 直到遇到exec命令,将队列命令一条一条顺序执行.
- redis使用事务的两种情况:
	- 消除竞态
	- 提升性能(类似于批次处理的功能)

#### watch
WATCH命令可以监控一个或多个键，一旦其中有一个键被修改（或删除），之后的事务就不会执行。监控一直持续到EXEC命令（事务中的命令是在EXEC之后才执行的，所以在MULTI命令后可以修改WATCH监控的键值）
```
  #利用watch实现原子incr
  WATCH mykey
  val = GET mykey
  val = val + 1
  MULTI
  SET mykey $val
  EXEC
```

#### 事务回滚
multi/exec 对于queue中的命令是否回滚分为两种情况:
- 语法错误: 比如`set key`这种问题, 是属于静态问题. 在redis 2.6.5之前的版本中会忽略语法错误, 成功执行的命令也不会滚. 在2.6.5之后的版本,会整个事务回滚
- 运行错误: 比如queue中有连两条命令`set aa bb; set aa cc`. 这种情况下只有在运行时才能发现, 事务不会完全回滚, 成功执行的命令不会回滚

### 过期
![过期操作](attachment/img/2/expire-command.png)