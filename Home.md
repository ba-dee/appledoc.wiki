# Redis的基本数据接口(5种)
## string
set mset del exists get mget  expire setex setnx  incr incrby 
## list
* list相当于LinkedList 插入删除快O(1) 而索引定位慢O(n) 列表弹出最后一个元素后 数据结构会被回收.
* 根据其特性适合做异步队列
* 右进左出(队列) rpush llen lpop 
* 右进右出（栈） rpush llen rpop 
* 慢操作 lindex ltrim (负数表示倒数第几个)
## hash
* 相当于Hashmap reHash 方法不同
* 其特点使其具备了保存存储整个结构，在获取的时候可以获取单个子项（相比较string的优势）（缺点是存储消耗高于string）
* hset hgetall(获取所有)  hlen hget（获取单个子项） hmset（批量设置） hincrby  
## set
* 相当于HashSet 所有的key无序唯一 值都是NULl
* 可以存储唯一的用户id 如中奖用户的ID 保证唯一性 
* sadd smembers  scard  spop

## zset 
* SortedSet 和 HashMap的结合体
* value 唯一 score得分
* 跳表
* 粉丝列表 value用户id score关注时间 value xxxId score 得分
* zadd  zrang  zrevrang zcard zrank  zrangebyscore  zrem   
* zrangebyscore books -inf 8.91 withscores 

# 通用规则
* create if not exists
* drop if no elements 
* 所有结构可设置过期时间，过去时间只能是整个对象 不可以是内部单个key







