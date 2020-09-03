# 简述
按位记录数据，节省内存开销
#基本使用
* setbit：sitbit info 0 1
* getbit: getbit 0
#统计查找
* bitcount: bitcount w [start] [end] //start，end为其实是[start*8,start*8]
* bitpos: 查询第一出现的下标 bitpos w 1 ，bitpos w 1 0 [start] [end]  //start，end为其实是[start*8,start*8]
* getrange 冲内存中拿出来自己处理（和遗憾）
##魔术指令 bitfield 一次操作多个位(最多64个连续位)
get/set/incrby
* bitfield w get u[count] [startpos]  //结果无符号整数
* bitfield w get i[count] [startpos]  //结果有符号整数
* bitfield w incrby u[count] [startpos] [n] //无符号操作 在start位开始接下来的count位+n
溢出策略
*  默认位溢出折返 （wrap）
*  失败（fail）
*  截断（sat）
*  bitfield w overflow fail incrby u4 2 1




 







