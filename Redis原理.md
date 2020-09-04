# 内存
# nio
# RESP(Redis Serialization Protocol) 
易于实现异常简单，解析性能极好。大量冗余的回车和空格
# 快照原理（COWCopy ON Write）frok 子进程
```java:   
pid = os.fork()
if pid > 0:
 handle_client_requests() # 父进程继续处理客户端请求
if pid == 0:
 handle_snapshot_write() # 子进程处理快照写磁盘
if pid < 0:
  # fork error
```
# AOF原理
*bgrewriteaof  于对 AOF 日志进行瘦身
Redis 通常是每隔 1s 左右执行一次 fsync 操作，周期 1s

# 管道

# redis的事务

# Watch

#PubSub

#小对象压缩


