### 线程

1. 定义：线程是进程中的一个执行单元，负责执行程序中的指令。每个进程可以包含多个线程，这些线程共享进程的资源；线程是操作系统的基本操作单元
2. 生命周期
  1. NEW：线程被创建但未执行start()方法，尚未开始运行
  2. RUNNABLE：线程可执行状态，包括两种情况：
     - 线程正在CPU上执行
     - 线程在等待CPU资源（就绪状态）
     注：由操作系统决定CPU分配，JVM不区分就绪和运行中
  3. BLOCKED：线程阻塞，尝试获取synchronized锁失败时进入
  4. WAITING：不限时等待状态，通过以下方式进入：
     - 在同步代码块中执行wait()方法
     - 执行join()方法（无需在同步块中）
     - 执行LockSupport.park()方法
  5. TIMED_WAITING：限时等待状态，通过以下方式进入：
     - 在同步代码块中执行wait(time)方法
     - 执行sleep(time)方法（无需在同步块中，不释放锁）
     - 执行join(time)方法（无需在同步块中）
     - 执行LockSupport.parkNanos()/parkUntil()方法
  6. TERMINATED：线程执行完毕或因异常终止

- 可能的状态转换
  1. NEW->RUNNABLE：执行start()方法
  2. RUNNABLE->BLOCKED：尝试获取synchronized锁失败
     RUNNABLE->WAITING：执行wait()、join()等方法
     RUNNABLE->TIMED_WAITING：执行sleep(time)、wait(time)、join(time)等方法
     RUNNABLE->TERMINATED：线程执行完毕或异常终止
  3. BLOCKED->RUNNABLE：成功获取synchronized锁
  4. WAITING->RUNNABLE：被notify()/notifyAll()唤醒，或join的线程执行完毕
  5. TIMED_WAITING->RUNNABLE：等待超时自动唤醒，或被notify()/notifyAll()唤醒
  6. 所有等待状态->TERMINATED：线程被中断或出现未捕获异常

#### 请详细描述一个线程从创建到终止的完整生命周期，包括可能的状态转换和触发条件

- 生命周期
  1. NEW：线程被创建但未执行start()方法
  2. RUNNABLE：线程可执行，包括等待和运行中
  3. BLOCKED：线程阻塞，线程挣钱锁失败
  4. WAITING：不限时等待，在同步代码块中执行wait()或join()方法
  5. TIMED_WAITING：限时等待，在同步代码块中执行wait(time)/sleep(time)/join(time)等方法时
  6. TERMINATED：线程终止或执行完毕

- 可能的状态转换
  1. NEW->RUNNABLE(执行start()方法)
  2. RUNNABLE->BLOCKED(争抢锁失败);RUNNABLE->WAITING(同步代码块中执行wait()等方法);RUNNABLE->TIMED_WAITING(同步代码块中执行wait(time)等方法);RUNNABLE->TERMINATED(线程执行完毕或终止)
  3. WAITING->RUNNABLE(线程被唤醒);WATING->TERMINATED(线程终止)
  4. TIMED_WAITING->RUNNABLE(线程被唤醒);TIMED_WAITING->TERMINATED(线程终止)
  5. BLOCKED->RUNNABLE(重试争抢锁成功)

### wait() vs sleep()

1. 核心区别
   - 锁的释放：sleep() 不释放锁，wait() 释放锁
   - 调用位置：wait() 必须在同步块/方法中，sleep() 可以在任何位置
   - 唤醒方式：wait() 需要 notify()/notifyAll() 唤醒，sleep() 超时自动唤醒
   - 归属类：wait() 属于 Object 类，sleep() 属于 Thread 类（静态方法）

2. 使用场景
   - wait()：等待条件改变（如缓冲区有空间、有数据可读）
   - sleep()：暂停执行一段时间（如限流、重试间隔）

3. 示例
   - 生产者-消费者模型：生产者调用 wait() 释放锁，消费者可以消费
   - 限流场景：使用 sleep() 控制速率

### 限流算法

1. RateLimiter（Guava）
   - 原理：令牌桶算法
   - 特点：平滑限流，允许突发流量
   - 使用：RateLimiter.create(10.0) 创建每秒 10 个请求的限流器

2. Semaphore
   - 原理：控制并发访问数量
   - 特点：控制同时执行的线程数
   - 使用：new Semaphore(10) 创建允许 10 个线程同时访问的信号量

3. 按用户限流
   - 原理：为每个用户创建独立的限流器
   - 实现：ConcurrentHashMap<String, RateLimiter> 存储每个用户的限流器

4. 分布式限流
   - 基于 Redis 的限流方案
   - 使用 Lua 脚本保证原子性

### synchronized 关键字

1. 基本用法
   - 实例方法：锁是 this
   - 静态方法：锁是 Class 对象
   - 代码块：锁是指定对象

2. 锁升级机制
   - 偏向锁：单线程场景，通过 CAS 将线程 ID 写入对象头
   - 轻量级锁：多个线程交替执行，通过 CAS 自旋获取锁
   - 重量级锁：激烈竞争，线程阻塞，CAS 失败 10 次后升级

3. 对象头
   - Mark Word 存储锁信息
   - 64 位 JVM 的 Mark Word 结构：无锁、偏向锁、轻量级锁、重量级锁

4. 非公平锁
   - synchronized 只支持非公平锁
   - 优点：减少线程切换，提高吞吐量
   - 缺点：可能导致线程饥饿

5. 锁降级
   - synchronized 锁只能升级，不能降级
   - 原因：设计复杂度、性能考虑、使用场景、Monitor 生命周期

### volatile 关键字

1. 三大特性
   - 可见性：修改立即刷新到主内存，其他线程能够立即看到
   - 有序性：禁止指令重排序
   - 不保证原子性：复合操作不是原子的

2. 内存屏障
   - LoadLoad、StoreStore、LoadStore、StoreLoad
   - volatile 通过插入内存屏障保证可见性和有序性

3. 使用边界
   - 只能保证简单赋值的原子性（boolean、int、引用）
   - 复合操作（count++）不是原子的，需要 synchronized 或 Atomic 类
   - long/double 在 32 位 JVM 上不是原子的，需要 volatile

4. 适用场景
   - 状态标志：running = false
   - 单例模式：双重检查锁定
   - 读写锁（读多写少）：读操作不需要加锁

### CAS（Compare-And-Swap）

1. 原理
   - 乐观锁，基于硬件指令的原子操作
   - 包含三个操作数：内存位置（V）、预期原值（E）、新值（N）
   - 操作逻辑：if (V == E) { V = N; return true; } else { return false; }

2. ABA 问题
   - 定义：值从 A 变成 B，又变回 A，CAS 无法检测
   - 危害：可能导致数据不一致
   - 解决方案：AtomicStampedReference（版本号）、AtomicMarkableReference（标记位）

3. 优缺点
   - 优点：无锁，性能高
   - 缺点：高并发时自旋浪费 CPU，ABA 问题

4. LongAdder
   - 原理：分段累加，减少竞争
   - 使用：高并发计数器场景

### 线程池

1. 7 个核心参数
   - corePoolSize：核心线程数
   - maximumPoolSize：最大线程数
   - keepAliveTime：空闲存活时间
   - unit：时间单位
   - workQueue：阻塞队列
   - threadFactory：线程工厂
   - handler：拒绝策略

2. 运行机制
   - 核心线程执行任务
   - 阻塞队列存放任务
   - 非核心线程处理任务
   - 拒绝策略处理溢出任务

3. 拒绝策略
   - AbortPolicy（默认）：抛出 RejectedExecutionException
   - CallerRunsPolicy：由提交任务的线程执行
   - DiscardPolicy：默默丢弃，不抛异常
   - DiscardOldestPolicy：丢弃队列中最老的任务

4. 配置建议
   - CPU 密集型：核心线程数 = CPU 核心数 + 1
   - IO 密集型：核心线程数 = CPU 核心数 × 2~4

### 并发工具类

1. CountDownLatch
   - 作用：等待多个线程完成
   - 特点：单向等待，一次性使用
   - 使用场景：等待多个初始化任务完成

2. CyclicBarrier
   - 作用：多个线程互相等待
   - 特点：双向等待，可以循环使用，有回调
   - 使用场景：多阶段任务、多线程计算汇总

3. Semaphore
   - 作用：控制并发访问数量
   - 特点：控制同时执行的线程数
   - 使用场景：限流、连接池