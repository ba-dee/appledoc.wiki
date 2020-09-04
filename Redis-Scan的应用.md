# 原理
key 其实保存在一个类似HashMap的结构中 渐进式 rehash
# keys 
* keys *
* keys a*
* keys a*c
缺点1 无分页， 数据量大时候      
确定2 复杂度为O(n)   
# scan   
* 参数 [cursor]match[key正则]count[limit]  
* zscan sscan  hscan  
# 大key扫描命令
redis-cli -h 127.0.0.1 -p 7001 –-bigkeys  
redis-cli -h 127.0.0.1 -p 7001 –-bigkeys -i 0.1  
