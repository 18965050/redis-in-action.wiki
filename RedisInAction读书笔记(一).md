## Redis和其他一些数据库的比较
![redis和其他数据库比较](attachment/img/1/redis-and-other-dbs.png)

## Redis其他特性
### 数据持久化
redis支持两种持久化策略:
- snapshot方式: 满足一定的写入数量或一定的时间,或手动调用两个dump命令
- AOF方式(*append-only file*): 每个修改数据的命令都会持久化

## redis数据结构
5种数据结构: STRING,HASH,LIST,SET,ZSET

### STRING
![string基本操作](attachment/img/1/string-basic-oper.png)

### LIST
![list基本操作](attachment/img/1/list-basic-oper.png)

### SET
redis set数据结构是无序的
![set基本操作](attachment/img/1/set-basic-oper.png)

### HASH
![hash基本操作](attachment/img/1/hash-basic-oper.png)

### ZSET
zset在redis中称之为排序set,其数据结构和hash类似:key是唯一的, value固定为浮点数字类型(*redis称之为score*). 数据获取可通过排序score获取
![zset基本操作](attachment/img/1/zset-basic-oper.png)