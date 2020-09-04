# 简述
*去重、节省空间、提高效率、但不太精确,jedis3.0后才支持
*不精确的set结构
*存在不一定存在 不存在一定不存在
# reids4.0安装
docker pull redislabs/rebloom # 拉取镜像    
docker run -p6379:6379 redislabs/rebloom # 运行
# 使用
bf.add bf.exits bf.madd bf.mexists bf.reserve[key][error_ratge][inital_size]
# 附件

[计算器](https://krisives.github.io/bloom-calculator/)
[算法详解](https://www.cnblogs.com/allensun/archive/2011/02/16/1956532.html)




