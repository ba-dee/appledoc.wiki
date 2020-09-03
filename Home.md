# Redis的基本数据接口(5种)
## string
set mset del exists get mget  expire setex setnx  incr incrby 
## list
* list相当于LinkedList 插入删除快O(1) 而索引定位慢O(n) 列表弹出最后一个元素后 数据结构会被回收.
* 根据其特性适合做异步队列
* 右进左出(队列) rpush llen lpop 
* 右进右出（栈） rpush llen rpop 
* 慢操作 lindex ltrim (负数表示倒数第几个)

## map 
 
## set 
## zset 
## hash
