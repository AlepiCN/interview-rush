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