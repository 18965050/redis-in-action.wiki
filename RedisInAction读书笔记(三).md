--------
- 数据磁盘存储
- 复制
- 处理系统崩溃
- redis事务
- 非事务管道
- 性能诊断 

--------

## 数据存储
- redis的两种数据存储方式
	- snapshot:根据一定的时间或写入次数等触发.存在数据丢失情况 
	- AOF:每个触发写操作的命令触发
  两种方式可以分开, 结合,或根本不使用

  如果你熟悉MySQL, 可理解为snapshot相当于redo日志, AOF相当于binlog日志

### snapshot
快照方式生成的文件名称和存放路径在配置项 *dbfilename* 和 *dir* 中指定
- 快照启用的5种方式:
	- 执行BGSAVE命令. 会使redis fork一个子进程进行快照处理, 而主进程进行读写请求
	- 执行SAVE命令. redis会阻塞所有读写请求, 直到快照重新生成
	- 配置save行. 比如:
	```
	save 60 10000
	```
	表示60秒内达到10000次写操作就会触发BGSAVE,进行快照操作
	如果存在多个save行配置, 则只要其中一个满足就会触发
	- 当redis收到SHUTDOWN或TERM信号, 触发SAVE进行快照操作
	- 当一个redis连接到另一个redis并发起SYNC命令, 主redis server会触发BGSAVE进行快照操作

### AOF
AOF(*append-only log file*)会将每次数据变更请求刷新到日志文件中.这样,在redis崩溃后,可根据logfile还原从头到尾的数据记录情况. 

- AOF方式的配置项有两个
	- appendonly: 设置为yes表示打开AOF方式
	- appendfsync: append同步方式. 可配置为*always*(每个写命令同步. 这种方式性能最差, 普通磁盘200次写/秒. SSD磁盘大概几千次写/秒,且会极大缩短SSD磁盘寿命),*everysec*(每秒同步)和*no*(由操作系统控制同步)

- AOF方式的问题: 由于AOF保存的是命令操作记录,且严格保证命令的顺序. 因此AOF file会大很多.在还原时也会花更长的时间. 此问题可通过BGREWRITEAOF命令解决.BGREWRITEAOF类似BGSAVE,也会fork一个子进程来重写AOF,并删除其中冗余的命令. BGREWRITEAOF命令有两个配置项:
	- auto-aof-rewrite-percentage: 当日志文件已达到上次AOF后大小的百分比后触发BGREWRITEAOF操作
	- auto-aof-rewrite-min-size: 当日志文件达到配置大小后触发BGREWRITEAOF操作

## 复制
redis可进行主从配置. 设置为slave server可通过:
- 配置文件中配置
  ```
   slaveof host port
  ```  
- SLAVEOF host port命令. 如果要取消slave配置, 通过SLAVE no one命令

redis复制启动流程:
![复制启动](attachment/img/3/master-slave-flow.png)

当slave连接到master复制时,slave内存的中的数据就会丢失掉,转而变成从master同步过来的数据
redis不支持master-master复制. 即两个server互设为对方的slave

### master-slave链
slave也可以再拥有slave,这种方式可减轻从单一master同步的压力

## 处理系统崩溃
两个检查存储文件的工具:
- redis-check-aof
- redis-check-dump
这两个工具会修复aof或dump文件,直到出现第一个错误

## 事务
- 简单的事务科通过multi/exec来执行
- watch,unwatch和discard: watch会在一个监视的对象上加锁.当这个对象发生变化时, 事务就会被取消(*discard*)
![watch用法](attachment/img/3/watch-usage.png)

- redis client api提供了pipeline()和sync()方法, 这可看作是批次执行的方式. 将批次所有请求一次发送,极大提升了性能(Jedis Pipeline事件上相当于对multi/exec进行了封装)

## 性能诊断
redis提供了一个工具 `redis-benchmark` 可用于诊断redis的性能.
当实际性能比redis-benchmark测试值低很多时,可能
- 如果只达到50%~60%: 考虑是否使用pipeline
- 如果只达到25%~30%: 是否单个命令一个连接?如果是,考虑复用连接
- 如果client报"Cannot assign requested address": 是否单个命令一个连接?如果是,考虑复用连接