## ziplist
redis对list,hash, zset提供有ziplist方式的数据结构,用于压缩数据大小.其配置项为:
```
list-max-ziplist-entries 512
list-max-ziplist-value 64
hash-max-ziplist-entries 512
hash-max-ziplist-value 64
zset-max-ziplist-entries 128
zset-max-ziplist-value 64
```
上述配置中, 分别对list,hash和zset进行了ziplist的配置. 如果
- list,hash或zset的条目数大于 `*-max-ziplist-entries` 配置值,或
- 每条目数据大小大于 `*-max-ziplist-value` 配置值
redis就会将这些数据结构从<font color="red">ziplist结构转换为非ziplist结构,内存使用将会增大</font>

## intset
如果set的值可以用十进制的数字表示,并足够短,redis可将set存储为数字数组的形式, 称之为intset.
```
set-max-intset-entries 512
```
上述配置中, 如果set存储值为数字,且条目数量小于等于512,存储为intset结构, 否则存储为set结构

## sharding
目前redis版本还没有提供server端的sharding功能(此功能据说在redis3.0+版本中实现), 都是在client端来实现的.可参考:
http://redis.io/topics/partitioning

