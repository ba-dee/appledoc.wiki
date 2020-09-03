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
```java:
tag = random.nextint() # 随机数
if (redis.set(key, tag, nx=True, ex=5){
    do_something()
    redis.delifequals(key, tag)
}
```
* 上述问题代码操作非元原子性使用lula保证原子性
```java:
#delifequals
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
```
# 可重入锁
```java:
public class RedisWithReentrantLock {
    private ThreadLocal<Map> lockers = new ThreadLocal<>();
    private Jedis jedis;
    public RedisWithReentrantLock(Jedis jedis) {
        this.jedis = jedis;
    }

    private boolean _lock(String key) {
        return jedis.set(key, "", "nx", "ex", 5L) != null;
    }
    private void _unlock(String key) {
        jedis.del(key);
    }

    private Map <String, Integer> currentLockers() {
        Map <String, Integer> refs = lockers.get();
        if (refs != null) {
            return refs;
        }
        lockers.set(new HashMap<>());
        return lockers.get();
    }

    public boolean lock(String key) {
        Map refs = currentLockers();
        Integer refCnt = refs.get(key);
        if (refCnt != null) {
            refs.put(key, refCnt + 1); 
            return true;
        }
        boolean ok = this._lock(key);
        if (!ok) {
            return false;
        }
        refs.put(key, 1);
        return true;
    }
    public boolean unlock(String key) {
        Map refs = currentLockers();
        Integer refCnt = refs.get(key);
        if (refCnt == null) {
            return false;
        }
        refCnt -= 1;
        if (refCnt > 0) {
        refs.put(key, refCnt);
        } else {
            refs.remove(key);
            this ._unlock(key);
        }
        return true;
    }

    public static void main(String[] args) {
        Jedis jedis = new Jedis();
        RedisWithReentrantLock redis = new RedisWithReentrantLock(jedis);
        System.out.println(redis.lock("codehole"));
        System.out.println(redis.lock("codehole"));
        System.out.println(redis.unlock("codehole"));
        System.out.println(redis.unlock("codehole"));
     }
}
```
#锁冲突的解决（没有加上锁）
* 直接抛出异常，通知用户稍后重试；
* sleep 一会再重试；
* 将请求转移至延时队列，过一会再试；







