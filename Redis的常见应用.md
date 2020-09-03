# 分布式锁
保证分布式环境下数据操作的原子性
# 基本锁（在没有expire的情况下回出现死锁的问题）
* setnx lock:codehole true
* expire lock:codehole 5 (确保程序出错是能够顺利释放锁)
* del
#



