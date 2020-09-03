# 分布式锁
保证分布式环境下数据操作的原子性
* setnx lock:codehole true
* expire lock:codehole 5 (确保程序出错是能够顺利释放锁)
* del
---------------
* 上面会有个潜在问题在 setnx 后程序出现问题会导致死锁
* 上述问题解决办法 set lock:codehole true ex 5 nx （setnx 和 expire结合在一起原子操作）
-----------------------------------
* 超时问题解决
  A(ok)->A(超时释放锁)->B(OK)->A(释放锁)->C(OK)
* 给value一个随机数如果删除是释放锁时匹配这个随机数如果不一致则不去手动释放
    > tag = random.nextint() # 随机数
    > if (redis.set(key, tag, nx=True, ex=5){
       > do_something()
       > redis.delifequals(key, tag)
    >}
* 上述问题代码操作非元原子性









