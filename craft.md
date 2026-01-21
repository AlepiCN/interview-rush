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

### JVM

1. 内存模型
   - 类加载器
     - 类加载概述
       - 定义：JVM 将类的字节码文件加载到内存中，并进行校验、解析和初始化的过程
       - 原因：
         - 按需加载：只在需要时才加载类，减少内存占用
         - 动态加载：支持运行时动态加载类，提高灵活性
         - 隔离性：不同类加载器加载的类相互隔离，避免冲突
       - 作用：
         - 加载类文件：将类的字节码文件加载到内存中
         - 创建 Class 对象：为每个加载的类创建 Class 对象
         - 初始化类：执行类的初始化代码

     - 类加载过程
       1. 加载（Loading）
          - 定义：获取类的二进制流，转换为方法区的运行时数据结构，创建 Class 对象
          - 步骤：
            - 获取二进制流：从文件系统、网络、ZIP 包、JAR 包等获取类的二进制流
            - 转换为运行时数据结构：将二进制流转换为方法区的运行时数据结构
            - 创建 Class 对象：在堆内存中创建 Class 对象，作为方法区数据的访问入口
          - 来源：
            - 文件系统：从本地文件系统加载类文件
            - 网络：从网络下载类文件
            - ZIP 包：从 ZIP 包中加载类文件
            - JAR 包：从 JAR 包中加载类文件
            - 运行时计算：在运行时动态生成类

       2. 链接（Linking）
          - 验证（Verification）
            - 定义：确保加载的类信息符合 JVM 规范，保证类的安全性
            - 验证内容：
              - 文件格式验证：验证类文件是否符合 JVM 规范
              - 字节码验证：验证字节码的合法性
              - 符号引用验证：验证符号引用的正确性
            - 作用：防止恶意代码、保证类的安全性

          - 准备（Preparation）
            - 定义：为类的静态变量分配内存，并设置默认初始值
            - 默认初始值：
              - 基本类型：0（int、short、byte、long）、0.0（float、double）、false（boolean）、\u0000（char）
              - 引用类型：null
            - 注意：准备阶段不执行赋值语句，只设置默认值

          - 解析（Resolution）
            - 定义：将常量池中的符号引用转换为直接引用
            - 符号引用：使用字符串描述引用的目标
            - 直接引用：使用指针、句柄等直接指向目标的引用
            - 解析内容：
              - 类或接口的解析
              - 字段的解析
              - 类方法的解析
              - 接口方法的解析

       3. 初始化（Initialization）
          - 定义：执行类的初始化代码，为静态变量设置正确的初始值
          - 初始化时机：
            - 主动使用：创建类的实例、访问类的静态变量、调用类的静态方法、反射调用、初始化子类、作为程序入口
            - 被动使用：访问类的常量、通过数组引用类、加载类的 Class 对象
          - 初始化顺序：
            - 父类优先：先初始化父类，再初始化子类
            - 静态代码块：按照代码顺序执行静态代码块
            - 静态变量：按照代码顺序执行静态变量赋值

     - 类加载器
       - 启动类加载器（Bootstrap ClassLoader）
         - 定义：JVM 的核心类加载器，负责加载 Java 的核心类库
         - 加载内容：
           - 核心类库：rt.jar、resources.jar 等
           - 核心类：java.lang.*、java.util.*、java.io.* 等
         - 特点：
           - C++ 实现：启动类加载器是 JVM 的一部分，使用 C++ 实现
           - 无法获取：Java 程序无法获取启动类加载器的引用，返回 null
           - 最高优先级：是类加载器层次结构中的最高层

       - 扩展类加载器（Extension ClassLoader / Platform ClassLoader）
         - 定义：负责加载 Java 的扩展类库
         - 加载内容：
           - 扩展类库：ext 目录下的 JAR 包
           - JDK 8：jre/lib/ext 目录
           - JDK 9+：java.ext.dirs 系统属性指定的目录
         - 特点：
           - Java 实现：扩展类加载器使用 Java 实现
           - 父类加载器：启动类加载器
           - 可获取：Java 程序可以获取扩展类加载器的引用

       - 应用程序类加载器（Application ClassLoader）
         - 定义：负责加载应用程序的类
         - 加载内容：
           - 应用程序类：用户编写的类
           - 类路径：classpath 环境变量指定的目录
         - 特点：
           - Java 实现：应用程序类加载器使用 Java 实现
           - 父类加载器：扩展类加载器
           - 默认加载器：是 Java 程序的默认类加载器

       - 自定义类加载器（Custom ClassLoader）
         - 定义：用户自定义的类加载器，用于加载特定的类
         - 使用场景：
           - 隔离加载：不同版本的类库隔离加载
           - 动态加载：运行时动态加载类
           - 热部署：不重启应用的情况下更新类
         - 实现方式：
           - 继承 ClassLoader：继承 java.lang.ClassLoader 类
           - 重写 findClass：重写 findClass 方法，实现自定义的类加载逻辑
           - 调用 defineClass：调用 defineClass 方法，将字节码转换为 Class 对象

     - 双亲委派模型
       - 定义：类加载器收到类加载请求时，先委派给父类加载器加载，父类加载器无法加载时，子类加载器才尝试自己加载
       - 工作流程：
         1. 收到类加载请求：类加载器收到类加载请求
         2. 委派给父类加载器：类加载器将类加载请求委派给父类加载器
         3. 父类加载器继续委派：父类加载器继续将类加载请求委派给它的父类加载器
         4. 到达启动类加载器：类加载请求最终到达启动类加载器
         5. 启动类加载器尝试加载：启动类加载器尝试加载类
         6. 返回结果：
            - 加载成功：返回加载的 Class 对象
            - 加载失败：返回 null 或抛出 ClassNotFoundException
         7. 子类加载器尝试加载：如果父类加载器加载失败（返回 null 或抛出 ClassNotFoundException），子类加载器尝试自己加载
         8. 最终结果：
            - 加载成功：返回加载的 Class 对象
            - 加载失败：抛出 ClassNotFoundException
       - 优势：
         - 避免重复加载：保证类只被加载一次，避免重复加载
         - 安全性：防止恶意代码替换核心类，保证 Java 核心类的安全性
         - 隔离性：不同类加载器加载的类相互隔离，避免冲突
       - 示例：
         - 加载 java.lang.String：启动类加载器加载，保证核心类的安全性
         - 加载用户类：应用程序类加载器加载，保证用户类的隔离性

     - 双亲委派模型的破除
       - 原因：
         - SPI（Service Provider Interface）：Java 提供基础接口，由各厂商提供实现类
         - 动态加载：需要动态加载类，无法使用双亲委派模型
         - 无法加载：父类加载器无法加载子类加载器的类
       - 场景：
         - JDBC：Java 提供 DataSource 接口，各厂商提供实现类
         - JNDI：Java 提供命名和目录接口，各厂商提供实现类
         - JAXP：Java 提供 XML 解析接口，各厂商提供实现类
         - SPI：Java 提供服务提供接口，各厂商提供实现类
       - 方式：
         - 重写 loadClass：重写 loadClass 方法，直接调用 findClass 方法
         - 使用线程上下文类加载器：使用线程上下文类加载器加载类
       - JDBC 示例：
         - 问题：Java 提供 DataSource 接口（启动类加载器加载），各厂商提供实现类（应用程序类加载器加载）
         - 解决：使用线程上下文类加载器加载实现类，打破双亲委派模型

     - 类加载机制面试题
       - 什么是双亲委派模型？
         - 定义：类加载器收到类加载请求时，先委派给父类加载器加载，父类加载器无法加载时，子类加载器才尝试自己加载
         - 优势：避免重复加载、安全性、隔离性

       - 为什么要使用双亲委派模型？
         - 避免重复加载：保证类只被加载一次，避免重复加载
         - 安全性：防止恶意代码替换核心类，保证 Java 核心类的安全性
         - 隔离性：不同类加载器加载的类相互隔离，避免冲突

       - 如何打破双亲委派模型？
         - 重写 loadClass：重写 loadClass 方法，直接调用 findClass 方法
         - 使用线程上下文类加载器：使用线程上下文类加载器加载类

       - 什么时候需要打破双亲委派模型？
         - SPI（Service Provider Interface）：Java 提供基础接口，由各厂商提供实现类
         - 动态加载：需要动态加载类，无法使用双亲委派模型
         - 无法加载：父类加载器无法加载子类加载器的类

       - 类加载过程包括哪些阶段？
         - 加载（Loading）：获取类的二进制流，转换为方法区的运行时数据结构，创建 Class 对象
         - 链接（Linking）：验证、准备、解析
         - 初始化（Initialization）：执行类的初始化代码，为静态变量设置正确的初始值

       - 类加载器的种类有哪些？
         - 启动类加载器（Bootstrap ClassLoader）：负责加载 Java 的核心类库
         - 扩展类加载器（Extension ClassLoader / Platform ClassLoader）：负责加载 Java 的扩展类库
         - 应用程序类加载器（Application ClassLoader）：负责加载应用程序的类
         - 自定义类加载器（Custom ClassLoader）：用户自定义的类加载器，用于加载特定的类
   - 运行时数据区
     - 程序计数器（Program Counter）
       - 定义：是一块较小的内存空间，可以看作是当前线程所执行的字节码的行号指示器
       - 特点：
         - 线程私有：每个线程都有独立的程序计数器
         - 内存占用小：占用内存很小，可以忽略不计
         - 不会 OOM：程序计数器是 JVM 中唯一不会发生 OutOfMemoryError 的区域
       - 作用：
         - 字节码执行：记录当前线程执行的字节码行号
         - 线程切换：为线程切换提供指引，恢复到正确的执行位置
         - 分支、循环、跳转：支持字节码的分支、循环、跳转等操作

     - Java 虚拟机栈（Java Virtual Machine Stack）
       - 定义：描述 Java 方法执行的内存模型，每个方法在执行的同时都会创建一个栈帧（Stack Frame）用于存储局部变量表、操作数栈、动态链接、方法出口等信息
       - 特点：
         - 线程私有：每个线程都有独立的 Java 虚拟机栈
         - 生命周期：栈的生命周期与线程相同，随着线程的创建而创建，随着线程的销毁而销毁
         - 可能 OOM：如果线程请求的栈深度大于 JVM 所允许的深度，将抛出 StackOverflowError；如果 JVM 栈可以动态扩展，扩展时无法申请到足够的内存，将抛出 OutOfMemoryError
       - 栈帧（Stack Frame）：
         - 定义：是方法运行时的基础数据结构，每个方法从调用到执行完成，对应一个栈帧在栈中从入栈到出栈的过程
         - 栈帧包含的内容：
           - 局部变量表：存储方法参数和方法内部定义的局部变量
           - 操作数栈：存储方法执行过程中的操作数
           - 动态链接：将符号引用转换为直接引用
           - 返回地址：方法正常退出或异常退出的返回地址

     - 本地方法栈（Native Method Stack）
       - 定义：为 JVM 使用到的 Native 方法服务，类似于 Java 虚拟机栈，只不过本地方法栈为 Native 方法服务
       - 特点：
         - 线程私有：每个线程都有独立的本地方法栈
         - 生命周期：栈的生命周期与线程相同，随着线程的创建而创建，随着线程的销毁而销毁
         - 可能 OOM：如果线程请求的栈深度大于 JVM 所允许的深度，将抛出 StackOverflowError；如果 JVM 栈可以动态扩展，扩展时无法申请到足够的内存，将抛出 OutOfMemoryError
       - 作用：
         - Native 方法执行：存储 Native 方法的调用和执行信息
         - 与操作系统交互：通过 JNI（Java Native Interface）调用操作系统提供的功能

     - 堆（Heap）
       - 定义：是 JVM 中最大的一块内存区域，被所有线程共享，在 JVM 启动时创建，用于存储对象实例和数组
       - 特点：
         - 线程共享：所有线程共享堆内存
         - 垃圾回收：堆是垃圾回收器管理的主要区域
         - 可能 OOM：如果堆中没有足够的内存完成实例分配，并且无法再扩展时，将抛出 OutOfMemoryError: Java heap space
       - 堆内存结构：
         - 新生代（Young Generation）：
           - Eden 区：新创建的对象分配在 Eden 区
           - Survivor 区：经过一次或多次 Young GC 后仍然存活的对象会被移动到 Survivor 区
           - Survivor 0 区和 Survivor 1 区：两个 Survivor 区交替使用
         - 老年代（Old Generation）：
           - 对象：经过多次 Young GC 后仍然存活的对象会被移动到老年代
           - 大对象：大对象直接分配到老年代
       - 对象分配过程：
         1. Eden 区分配：新创建的对象分配在 Eden 区
         2. Young GC：当 Eden 区满时，触发 Young GC
         3. Survivor 区移动：存活的对象被移动到 Survivor 区
         4. 老年代移动：经过多次 Young GC 后仍然存活的对象被移动到老年代
         5. Full GC：当老年代满时，触发 Full GC

     - 方法区（Method Area）
       - 定义：存储已被 JVM 加载的类信息、常量、静态变量、即时编译器编译后的代码等数据
       - 特点：
         - 线程共享：所有线程共享方法区
         - 垃圾回收：方法区也会进行垃圾回收，但回收效率较低
         - 可能 OOM：如果方法区无法满足新的内存分配需求时，将抛出 OutOfMemoryError: PermGen space（JDK 8 之前）或 OutOfMemoryError: Metaspace（JDK 8 之后）
       - JDK 8 之前：永久代（PermGen）
         - 存储内容：类信息、常量、静态变量等
         - 内存大小：固定大小，可以通过 -XX:PermSize 和 -XX:MaxPermSize 配置
         - OOM 问题：永久代大小有限，容易发生 OOM
       - JDK 8 之后：元空间（Metaspace）
         - 存储内容：类信息、常量、静态变量等
         - 内存大小：动态调整，默认使用本地内存，可以通过 -XX:MetaspaceSize 和 -XX:MaxMetaspaceSize 配置
         - OOM 问题：元空间使用本地内存，降低了发生 OOM 的概率
         - 元空间的优势：
           - 动态调整：元空间大小动态调整，不需要手动配置
           - 本地内存：元空间使用本地内存，不受堆内存大小限制
           - 降低 OOM：降低了发生 OOM 的概率

     - 直接内存（Direct Memory）
       - 定义：不是 JVM 运行时数据区的一部分，也不是 JVM 规范中定义的内存区域，但是这部分内存也被频繁使用，而且可能导致 OOM
       - 特点：
         - 线程共享：所有线程共享直接内存
         - 不受 JVM 管理：直接内存不受 JVM 堆内存管理
         - 可能 OOM：如果直接内存不足，将抛出 OutOfMemoryError: Direct buffer memory
       - 作用：
         - NIO 操作：使用 NIO 进行网络和文件 I/O 操作时，使用直接内存可以提高性能
         - 避免拷贝：直接内存避免了 Java 堆和本地内存之间的数据拷贝
   - 执行引擎
   - 本地方法接口

2. 垃圾回收算法
   - 标记-清除：标记所有需要回收的对象，清除所有被标记的对象。缺点是容易产生内存碎片，后续内存分配效率低。
   - 标记-整理：标记所有需要回收的对象，清除所有被标记的对象，然后将剩余对象整理到一段连续的内存空间中。缺点是需要整理内存碎片，相比标记清除有多余的性能消耗
   - 复制：复制算法将内存分成大小相等的两片区域，分为to和from，垃圾回收时将存活的对象从from区复制到to区，同时也能保证内存片段连续。两个区域在垃圾回收后交换方向。缺点是要将内存分为两片，增加了空间损耗
   - 分代收集：是指在不同代使用不同的垃圾回收算法，此算法根据不同代的特点将性能影响降到最低。比如青年代使用复制算法，因为青年代进行垃圾回收的频率和量都比较大，使用清除算法会造成大量内存碎片，使用整理算法则需要频繁地整理内存空间，虽然复制算法会使空间使用率降低，但是显然时间效率更为重要；老年代则使用标记-整理算法，因为对象到老年代后回收频率不高，且老年代的对象普遍比较大，使用清除算法和复制算法在空间和时间的权衡上就不如整理算法

3. 垃圾回收器
   - Serial GC
     - 特点：单线程垃圾回收器，适合小内存堆（< 512MB）
     - 优点：简单、稳定
     - 缺点：GC 停顿时间长
     - 使用场景：单核 CPU、小内存堆

   - Parallel GC
     - 特点：多线程并行垃圾回收器，适合中小内存堆（512MB - 4GB），吞吐量优先
     - 优点：吞吐量高（95%）、CPU 使用率高
     - 缺点：GC 停顿时间长（200ms - 500ms）
     - 使用场景：吞吐量优先、批处理系统、数据分析

   - CMS（Concurrent Mark Sweep）
     - 特点：并发标记-清除垃圾回收器，适合中小内存堆（512MB - 4GB），延迟优先
     - 优点：延迟低（100ms - 300ms）、可预测
     - 缺点：吞吐量较低（90%）、内存碎片、已废弃（JDK 9 废弃，JDK 14 移除）
     - 使用场景：延迟优先、实时交易系统、在线游戏

   - G1（Garbage First）
     - 特点：增量回收垃圾回收器，适合大内存堆（4GB - 32GB），延迟适中
     - 优点：可预测的停顿时间、无内存碎片、并发处理
     - 缺点：吞吐量中等（90%）、CPU 使用率高
     - 使用场景：大内存堆、延迟适中、微服务、API 网关
     - 核心概念：
       - Region：堆内存分成多个 Region（1MB - 32MB），按需回收
       - 分代回收：年轻代（Eden + Survivor）、老年代（Old + Humongous）
       - GC 类型：Young GC、Mixed GC、Full GC

   - ZGC（Z Garbage Collector）
     - 特点：并发回收垃圾回收器，适合超大内存堆（> 16GB），超低延迟
     - 优点：超低延迟（< 10ms）、支持超大内存（16TB）、并发处理
     - 缺点：吞吐量较低（85%）、CPU 使用率高
     - 使用场景：超大内存堆、超低延迟、AI 模型训练、大数据分析
     - 核心概念：
       - 读屏障：在读取对象引用时检查对象是否被移动
       - 染色指针：在指针中存储对象的标记信息
       - 并发处理：标记和重定位阶段与应用线程并发执行

   - 垃圾回收器选择决策树
     - < 512MB → Serial GC
     - 512MB - 4GB
       - 吞吐量优先 → Parallel GC
       - 延迟优先 → CMS
     - 4GB - 32GB
       - 延迟 < 100ms → ZGC
       - 延迟 ≥ 100ms → G1
     - > 32GB → ZGC

4. JVM 性能调优（基础）
   - JVM 参数配置
     - 堆内存参数
       - -Xms：初始堆内存，建议与 -Xmx 相同，避免动态调整
       - -Xmx：最大堆内存，建议设置为物理内存的 60% - 80%
       - -Xmn：新生代内存，建议设置为堆内存的 1/3 - 1/2
       - -XX:NewRatio：新生代和老年代的比例，默认 2（新生代:老年代 = 1:2）

     - 垃圾回收器参数
       - -XX:+UseG1GC：启用 G1 垃圾回收器（JDK 9+ 默认）
       - -XX:+UseParallelGC：启用 Parallel 垃圾回收器（JDK 8 默认）
       - -XX:+UseConcMarkSweepGC：启用 CMS 垃圾回收器（JDK 9 废弃）
       - -XX:+UseZGC：启用 ZGC 垃圾回收器（JDK 11+）

     - GC 日志参数（JDK 8）
       - -XX:+PrintGCDetails：启用 GC 日志
       - -XX:+PrintGCDateStamps：启用 GC 时间戳
       - -XX:+PrintGCApplicationStoppedTime：启用 GC 事件原因
       - -Xloggc:/path/to/gc.log：设置 GC 日志文件

     - GC 日志参数（JDK 9+）
       - -Xlog:gc*:file=/path/to/gc.log:time,uptime,level,tags：启用 GC 日志

     - 性能调优参数
       - -XX:MaxGCPauseMillis：最大 GC 停顿时间（G1），默认 200ms
       - -XX:ParallelGCThreads：并行 GC 线程数，默认 CPU 核心数
       - -XX:ConcGCThreads：并发 GC 线程数，默认 ParallelGCThreads / 4
       - -XX:G1HeapRegionSize：G1 Region 大小，默认 16MB

   - GC 日志分析
     - Young GC 日志详解
       - [GC (Allocation Failure) [PSYoungGen: 512K->384K(1024K)] 512K->384K(2048K), 0.0012345 secs] [Times: user=0.00 sys=0.00, real=0.00 secs]
       - GC：垃圾回收类型（Young GC）
       - Allocation Failure：GC 原因（分配失败）
       - PSYoungGen：新生代垃圾回收器（Parallel Scavenge）
       - 512K->384K(1024K)：新生代回收前 512K，回收后 384K，总大小 1024K
       - 512K->384K(2048K)：整个堆回收前 512K，回收后 384K，总大小 2048K
       - 0.0012345 secs：GC 停顿时间（1.2345ms）
       - Times: user=0.00 sys=0.00, real=0.00 secs：CPU 时间和实际时间

     - Full GC 日志详解
       - [Full GC (Allocation Failure) [PSYoungGen: 1024K->0K(1024K)] [PSOldGen: 2048K->512K(2048K)] 3072K->512K(3072K), [Metaspace: 512K->512K(1024K)], 0.0123456 secs] [Times: user=0.01 sys=0.00, real=0.01 secs]
       - Full GC：垃圾回收类型（Full GC）
       - Allocation Failure：GC 原因（分配失败）
       - PSYoungGen：新生代垃圾回收器（Parallel Scavenge）
       - PSOldGen：老年代垃圾回收器（Parallel Old）
       - Metaspace：元空间
       - 3072K->512K(3072K)：整个堆回收前 3072K，回收后 512K，总大小 3072K
       - 0.0123456 secs：GC 停顿时间（12.3456ms）
       - Times: user=0.01 sys=0.00, real=0.01 secs：CPU 时间和实际时间

     - GC 性能指标
       - 吞吐量：GC 时间占比，目标 > 95%
       - GC 停顿时间：GC 停顿时间，目标 < 200ms
       - GC 频率：GC 次数/分钟，目标 < 10 次/分钟
       - Full GC 频率：Full GC 次数/小时，目标 < 1 次/小时
       - 堆内存使用率：堆内存使用率，目标 < 80%

     - GC 日志分析工具
       - GCViewer：可视化 GC 日志，https://github.com/chewiebug/GCViewer
       - GCEasy：在线 GC 日志分析，https://gceasy.io/
       - JVM 参数优化：根据 GC 日志优化 JVM 参数，https://jvm-options.tech/

   - JVM 性能监控工具
     - jstat：监控 JVM 统计信息
       - jstat -gcutil <pid> 1000：监控堆内存使用情况
       - jstat -gc <pid> 1000：监控 GC 情况
       - jstat -class <pid> 1000：监控类加载情况

     - jmap：查看 JVM 内存使用情况
       - jmap -heap <pid>：查看堆内存使用情况
       - jmap -histo <pid>：查看堆内存中的对象
       - jmap -dump:format=b,file=/path/to/heap.hprof <pid>：导出堆内存快照

     - jstack：查看 JVM 线程堆栈
       - jstack <pid>：查看线程堆栈
       - jstack <pid> > /path/to/thread.dump：查看线程堆栈并保存到文件

     - jinfo：查看和修改 JVM 参数
       - jinfo -flags <pid>：查看 JVM 参数
       - jinfo -flag <flag> <pid>：查看特定 JVM 参数
       - jinfo -flag <flag>=<value> <pid>：修改 JVM 参数

     - jcmd：JVM 诊断命令
       - jcmd <pid> VM.flags：查看 JVM 信息
       - jcmd <pid> VM.version：查看 JVM 版本
       - jcmd <pid> VM.system_properties：查看 JVM 系统属性
       - jcmd <pid> GC.heap_dump /path/to/heap.hprof：导出堆内存快照
       - jcmd <pid> GC.heap_info：查看 GC 信息

   - 常见的 JVM 性能问题和优化技巧
     - 内存不足（OOM）
       - 问题：堆内存不足导致频繁 GC 或 OOM
       - 优化技巧：
         - 增加堆内存：-Xms6g -Xmx6g
         - 优化新生代和老年代的比例：-Xmn2g -XX:NewRatio=2
         - 使用更高效的垃圾回收器：-XX:+UseG1GC

     - GC 停顿时间长
       - 问题：GC 停顿时间长导致延迟高
       - 优化技巧：
         - 使用 G1 垃圾回收器：-XX:+UseG1GC
         - 设置最大 GC 停顿时间：-XX:MaxGCPauseMillis=200
         - 增加 GC 线程数：-XX:ParallelGCThreads=4 -XX:ConcGCThreads=2

     - 吞吐量低
       - 问题：吞吐量低，CPU 使用率低
       - 优化技巧：
         - 使用 Parallel 垃圾回收器：-XX:+UseParallelGC
         - 增加 GC 线程数：-XX:ParallelGCThreads=4
         - 优化堆内存大小：-Xms6g -Xmx6g

     - 频繁 Full GC
       - 问题：频繁 Full GC 导致性能下降
       - 优化技巧：
         - 使用 G1 垃圾回收器：-XX:+UseG1GC
         - 优化新生代和老年代的比例：-Xmn2g -XX:NewRatio=2
         - 启用 GC 日志分析 Full GC 原因：-XX:+PrintGCDetails -Xloggc:/path/to/gc.log

5. JVM 性能调优（进阶）
   - JVM 参数优化（进阶）
     - 堆内存优化
       - -XX:MinHeapFreeRatio：最小空闲比例（30%），如果堆内存空闲比例低于 30%，JVM 会扩大堆内存
       - -XX:MaxHeapFreeRatio：最大空闲比例（60%），如果堆内存空闲比例高于 60%，JVM 会缩小堆内存
       - -XX:NewSize：新生代初始大小（1GB）
       - -XX:MaxNewSize：新生代最大大小（1GB）

     - 新生代优化
       - -XX:SurvivorRatio：Eden 区和 Survivor 区的比例（8:1:1），Eden 区占 8/10，Survivor 0 和 Survivor 1 各占 1/10
       - -XX:TargetSurvivorRatio：目标 Survivor 区使用率（50%），如果 Survivor 区使用率超过 50%，对象会提前晋升到老年代
       - -XX:MaxTenuringThreshold：对象晋升年龄（15），对象在 Survivor 区存活 15 次 Young GC 后晋升到老年代

     - 老年代优化
       - -XX:PretenureSizeThreshold：大对象直接进入老年代的阈值（3MB），如果对象大小超过 3MB，直接分配到老年代

     - 元空间优化
       - -XX:MetaspaceSize：元空间初始大小（256MB）
       - -XX:MaxMetaspaceSize：元空间最大大小（256MB）
       - -XX:MinMetaspaceFreeRatio：最小空闲比例（40%），如果元空间空闲比例低于 40%，JVM 会扩大元空间
       - -XX:MaxMetaspaceFreeRatio：最大空闲比例（70%），如果元空间空闲比例高于 70%，JVM 会缩小元空间

     - 直接内存优化
       - -XX:MaxDirectMemorySize：直接内存最大大小（1GB）
       - -XX:+UnlockExperimentalVMOptions：解锁实验性 JVM 选项
       - -XX:+UseCGroupMemoryLimitForHeap：使用 CGroup 内存限制

   - GC 日志分析（进阶）
     - GC 性能瓶颈分析
       - 频繁 Young GC
         - 表现：Young GC 频率 > 10 次/分钟，Young GC 停顿时间 < 10ms，新生代使用率 > 80%
         - 原因：新生代太小、对象创建过多、对象生命周期短
         - 优化：增大新生代、调整 Eden 区和 Survivor 区比例、优化对象创建和生命周期

       - 频繁 Full GC
         - 表现：Full GC 频率 > 1 次/小时，老年代使用率 > 80%，GC 停顿时间长
         - 原因：老年代空间不足、对象晋升过多、内存泄漏
         - 优化：增大老年代、调整目标 Survivor 区使用率、设置大对象直接进入老年代的阈值、分析内存泄漏

       - GC 停顿时间长
         - 表现：GC 停顿时间 > 200ms，GC 频率正常，堆内存使用率正常
         - 原因：堆内存太大、GC 线程数太少、垃圾回收器不合适
         - 优化：使用更高效的垃圾回收器、设置最大 GC 停顿时间、增加 GC 线程数

     - GC 优化策略
       - 优化堆内存大小：-Xms6g -Xmx6g
       - 优化新生代和老年代比例：-XX:NewRatio=1
       - 优化垃圾回收器：-XX:+UseG1GC
       - 优化 GC 线程数：-XX:ParallelGCThreads=4 -XX:ConcGCThreads=2

   - 性能监控工具（进阶）
     - VisualVM
       - 功能：监控 JVM 运行状态、分析堆内存快照、分析线程堆栈、分析 GC 日志
       - 下载：https://visualvm.github.io/
       - 使用：jvisualvm

     - JProfiler
       - 功能：监控 JVM 运行状态、分析堆内存快照、分析线程堆栈、分析 CPU 使用率、分析方法执行时间
       - 下载：https://www.ej-technologies.com/products/jprofiler/overview.html
       - 使用：jprofiler

     - Arthas
       - 功能：监控 JVM 运行状态、分析堆内存快照、分析线程堆栈、分析 GC 日志、热更新代码、反编译类
       - 下载：https://arthas.aliyun.com/
       - 使用：
         - java -jar arthas-boot.jar：启动 Arthas
         - dashboard：查看系统概况
         - thread：查看线程堆栈
         - jvm：查看 JVM 信息
         - sc：查看类信息
         - sm：查看方法信息
         - monitor：监控方法执行时间
         - watch：监控方法调用
         - trace：追踪方法调用链

     - Prometheus + Grafana
       - 功能：监控 JVM 运行状态、分析 GC 日志、分析性能指标、可视化监控数据
       - 下载：
         - Prometheus：https://prometheus.io/
         - Grafana：https://grafana.com/
       - 使用：
         - prometheus --config.file=prometheus.yml：启动 Prometheus
         - grafana-server：启动 Grafana
         - java -javaagent:jmx_prometheus_javaagent.jar=8080:config.yaml -jar app.jar：配置 JVM 暴露监控数据

   - 性能优化技巧（进阶）
     - 对象分配优化
       - 优化前：List<String> list = new ArrayList<>();
       - 优化后：List<String> list = new ArrayList<>(INITIAL_CAPACITY);
       - 说明：设置初始容量，避免扩容，减少对象创建

     - 对象生命周期优化
       - 优化前：private List<String> list = new ArrayList<>();
       - 优化后：public void process() { List<String> list = new ArrayList<>(); }
       - 说明：缩短对象的生命周期，避免内存泄漏

     - 并发优化
       - 优化前：private int count = 0; public void increment() { count++; }
       - 优化后：private AtomicInteger count = new AtomicInteger(0); public void increment() { count.incrementAndGet(); }
       - 说明：使用 AtomicInteger 替代 synchronized，性能更高

     - 缓存优化
       - 优化前：public String getValue(String key) { return calculateValue(key); }
       - 优化后：public String getValue(String key) { return cache.computeIfAbsent(key, this::calculateValue); }
       - 说明：使用缓存避免重复计算，使用 ConcurrentHashMap 保证并发安全

6. JVM 性能调优（专家）
   - JVM 性能调优（专家）最佳实践
     - 性能调优流程
       1. 性能测试：压力测试、负载测试、稳定性测试
       2. 性能分析：GC 日志分析、性能监控数据分析、堆内存快照分析
       3. 性能优化：JVM 参数优化、代码优化、架构优化
       4. 性能验证：性能测试、性能对比、性能评估

     - 性能调优原则
       - 先测量，后优化：先进行性能测试，找出性能瓶颈，再进行优化
       - 先优化瓶颈，后优化细节：先优化性能瓶颈，再优化细节
       - 先优化架构，后优化代码：先优化架构，再优化代码
       - 先优化算法，后优化实现：先优化算法，再优化实现
       - 先优化热点，后优化冷点：先优化热点代码，再优化冷点代码
       - 先优化简单，后优化复杂：先优化简单的优化点，再优化复杂的优化点

     - 性能调优策略
       - 垂直优化：优化单个组件的性能，适用于单点性能瓶颈
       - 水平优化：优化多个组件的性能，适用于多点性能瓶颈
       - 分层优化：优化不同层的性能，适用于分层性能瓶颈
       - 全局优化：优化整个系统的性能，适用于全局性能瓶颈

   - JVM 性能调优（专家）架构优化
     - 分层架构优化
       - 表现层：使用 CDN 加速静态资源、使用 HTTP/2 提升性能、使用 Gzip 压缩
       - 应用层：使用线程池提升并发性能、使用异步非阻塞提升性能、使用缓存提升性能
       - 数据层：使用读写分离提升性能、使用分库分表提升性能、使用索引提升性能

     - 微服务架构优化
       - 服务拆分：按业务领域拆分服务、按数据拆分服务、按功能拆分服务
       - 服务通信：使用 RPC 框架提升性能、使用消息队列提升性能、使用服务网格提升性能
       - 服务治理：使用服务发现提升性能、使用负载均衡提升性能、使用熔断降级提升性能

     - 分布式架构优化
       - 数据一致性：使用分布式事务保证一致性、使用最终一致性提升性能、使用幂等性保证一致性
       - 分布式锁：使用 Redis 实现分布式锁、使用 ZooKeeper 实现分布式锁、使用数据库实现分布式锁
       - 分布式缓存：使用 Redis 实现分布式缓存、使用 Memcached 实现分布式缓存、使用本地缓存提升性能

   - JVM 性能调优（专家）代码优化
     - 对象创建优化
       - 优化前：List<String> list = new ArrayList<>();
       - 优化后：List<String> list = new ArrayList<>(INITIAL_CAPACITY);
       - 说明：设置初始容量，避免扩容，减少对象创建

     - 对象生命周期优化
       - 优化前：private List<String> list = new ArrayList<>();
       - 优化后：public void process() { List<String> list = new ArrayList<>(); }
       - 说明：缩短对象的生命周期，避免内存泄漏

     - 并发优化
       - 优化前：private int count = 0; public void increment() { count++; }
       - 优化后：private LongAdder count = new LongAdder(); public void increment() { count.increment(); }
       - 说明：使用 LongAdder 替代 AtomicInteger，性能更高（高并发场景）

     - 缓存优化
       - 优化前：public String getValue(String key) { return calculateValue(key); }
       - 优化后：使用 Guava Cache，设置最大容量和过期时间
       - 说明：使用 Guava Cache 避免重复计算，保证并发安全

     - I/O 优化
       - 优化前：BufferedReader reader = new BufferedReader(new FileReader(path)); ... reader.close();
       - 优化后：try (BufferedReader reader = new BufferedReader(new FileReader(path))) { ... }
       - 说明：使用 try-with-resources 自动关闭资源，避免资源泄漏

     - 算法优化
       - 优化前：双重循环查找重复元素，时间复杂度 O(n²)
       - 优化后：使用 HashSet 查找重复元素，时间复杂度 O(n)
       - 说明：优化时间复杂度，性能提升明显

   - JVM 性能调优（专家）案例分析
     - 电商平台高并发场景
       - 场景：1000 万用户，10 万 QPS，16GB 堆内存，G1 垃圾回收器
       - 性能问题：Young GC 频率 20 次/分钟，Full GC 频率 5 次/小时，GC 停顿时间 500ms，延迟 1000ms
       - 性能优化：
         - JVM 参数优化：-XX:NewRatio=1 -XX:TargetSurvivorRatio=60 -XX:PretenureSizeThreshold=5m -XX:InitiatingHeapOccupancyPercent=60 -XX:MaxGCPauseMillis=200
         - 代码优化：设置 ArrayList 初始容量
         - 架构优化：使用 Redis 缓存、使用消息队列异步处理
       - 性能验证：Young GC 频率 5 次/分钟（降低 75%），Full GC 频率 0.5 次/小时（降低 90%），GC 停顿时间 100ms（降低 80%），延迟 200ms（降低 80%）

     - 实时交易系统低延迟场景
       - 场景：100 万用户，1 万 QPS，8GB 堆内存，Parallel 垃圾回收器
       - 性能问题：Young GC 频率 10 次/分钟，Full GC 频率 2 次/小时，GC 停顿时间 300ms，延迟 500ms
       - 性能优化：
         - JVM 参数优化：使用 ZGC，-XX:ConcGCThreads=4
         - 代码优化：设置 ArrayList 初始容量，复用 List 对象
         - 架构优化：使用线程池异步处理
       - 性能验证：Young GC 频率 2 次/分钟（降低 80%），Full GC 频率 0.1 次/小时（降低 95%），GC 停顿时间 10ms（降低 97%），延迟 50ms（降低 90%）

     - 大数据分析系统高吞吐量场景
       - 场景：100TB 数据，1 万 QPS，32GB 堆内存，G1 垃圾回收器
       - 性能问题：Young GC 频率 15 次/分钟，Full GC 频率 3 次/小时，GC 停顿时间 1s，吞吐量 5000 QPS
       - 性能优化：
         - JVM 参数优化：使用 Parallel GC，-XX:ParallelGCThreads=16 -XX:NewRatio=1 -XX:TargetSurvivorRatio=60 -XX:PretenureSizeThreshold=10m
         - 代码优化：使用并行流
         - 架构优化：使用 Redis 缓存、使用读写分离
       - 性能验证：Young GC 频率 3 次/分钟（降低 80%），Full GC 频率 0.3 次/小时（降低 90%），GC 停顿时间 200ms（降低 80%），吞吐量 10000 QPS（提高 100%）

### Java 8 新特性

#### 1. Lambda 表达式

**核心概念**: Lambda 表达式是 Java 8 引入的一个重要特性，它允许我们将函数作为方法参数传递，使代码更加简洁和灵活。Lambda 表达式本质上是函数式接口的实例。

**基本语法**:
```java
(parameters) -> { body }
```

**语法说明**:
- 参数列表：可以是 0 个、1 个或多个参数
- 箭头符号：`->` 分隔参数列表和函数体
- 函数体：可以是一个表达式或一个代码块

**常见用法**:
- 无参数：`Runnable runnable = () -> System.out.println("Hello, Lambda!");`
- 单个参数：`Consumer<String> consumer = s -> System.out.println(s);`
- 多个参数：`BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;`

**方法引用**:
- 静态方法引用：`Function<String, Integer> parseInt = Integer::parseInt;`
- 实例方法引用：`Consumer<String> printer = System.out::println;`
- 对象方法引用：`BiFunction<String, String, Boolean> equals = String::equals;`
- 构造器引用：`Supplier<List<String>> supplier = ArrayList::new;`

**Lambda 表达式的本质**: Lambda 表达式本质上是函数式接口的实例。函数式接口：只有一个抽象方法的接口。

**常见的函数式接口**:
- `Function<T, R>`：接受一个参数，返回一个结果
- `Consumer<T>`：接受一个参数，不返回结果
- `Supplier<T>`：不接受参数，返回一个结果
- `Predicate<T>`：接受一个参数，返回布尔值
- `BiFunction<T, U, R>`：接受两个参数，返回一个结果

**闭包（Closure）**:
- 定义：闭包是指一个函数可以访问其外部作用域中的变量，即使该函数在外部作用域之外执行
- 限制：
  - 只能访问 final 或 effectively final 的变量
  - 不能修改外部变量的值
  - 不能声明与外部变量同名的参数

**@FunctionalInterface 注解**:
- 作用：声明该接口为函数式接口，编译器检查确保接口只有一个抽象方法
- 可选的：即使不添加该注解，只要接口只有一个抽象方法，它仍然是函数式接口

#### 2. Stream API

**核心概念**: Stream API 是 Java 8 引入的用于处理集合数据的 API，它提供了一种高效、声明式的方式来处理集合数据。

**Stream 的特点**:
1. 不存储数据：Stream 不是数据结构，不存储数据
2. 不可变性：Stream 不会修改源数据，而是返回新的 Stream
3. 惰性求值：中间操作不会立即执行，只有在终端操作时才会执行
4. 可并行：Stream 支持并行处理，提高性能

**Stream 的操作类型**:

**1. 中间操作（Intermediate Operations）**
- 返回新的 Stream，可以链式调用
- 惰性求值，只有在终端操作时才会执行
- 常见操作：filter、map、sorted、distinct、limit、skip、flatMap

**2. 终端操作（Terminal Operations）**
- 返回结果或副作用
- 触发 Stream 的执行
- 常见操作：forEach、collect、reduce、count、anyMatch、allMatch、noneMatch、findFirst、findAny、max、min

**惰性求值**:
- 定义：只有在终端操作调用时才会执行操作求取最终值，而不是每次操作都会求值
- 优势：
  - 性能优化：避免不必要的计算
  - 短路操作：可以提前终止计算
  - 无限流：支持无限流的处理
  - 组合操作：可以灵活组合多个操作

**短路操作（Short-circuiting Operations）**:
- 定义：短路操作是指在满足特定条件时，可以提前终止 Stream 的处理，不需要处理所有元素
- 常见操作：
  - `findFirst()`：查找第一个元素
  - `findAny()`：查找任意一个元素
  - `anyMatch(Predicate<? super T> predicate)`：任意匹配
  - `allMatch(Predicate<? super T> predicate)`：全部匹配
  - `noneMatch(Predicate<? super T> predicate)`：全部不匹配
  - `limit(long maxSize)`：限制元素数量

**并行流（Parallel Stream）**:
- 定义：并行流使用 ForkJoinPool 实现，将任务拆分成多个子任务，并行执行
- 优势：提高处理速度、适用于大数据量、适用于计算密集型任务
- 劣势：线程安全问题、顺序问题、性能开销、共享资源
- 适用场景：大数据量、计算密集型任务、无状态操作
- 不适用场景：小数据量、有状态操作、需要顺序

**map() vs flatMap()**:
- `map()`：一对一映射，将 Stream<T> 转换为 Stream<R>
- `flatMap()`：一对多映射，将 Stream<T> 转换为 Stream<R>，扁平化嵌套的集合

#### 3. Optional

**核心概念**: Optional 是 Java 8 引入的一个容器类，用于解决空指针异常（NullPointerException）问题。Optional 就像一个包装盒，它可能包含一个值，也可能不包含值。

**Optional 的创建**:
- `Optional.of("Hello")`：创建一个包含值的 Optional
- `Optional.ofNullable("Hello")`：创建一个可能为空的 Optional
- `Optional.empty()`：创建一个空的 Optional

**Optional 的常用方法**:

**1. 判断值是否存在**
- `isPresent()`：判断值是否存在，返回 boolean
- `ifPresent(Consumer<? super T> consumer)`：如果值存在，执行 Consumer

**2. 获取值**
- `get()`：获取值，如果值不存在，抛出 NoSuchElementException
- `orElse(T other)`：获取值，如果值不存在，返回默认值（总是会执行参数）
- `orElseGet(Supplier<? extends T> supplier)`：获取值，如果值不存在，调用 Supplier 获取默认值（只有在 Optional 为空时才会执行 Supplier）
- `orElseThrow()`：获取值，如果值不存在，抛出异常

**3. 转换值**
- `map(Function<? super T, ? extends U> mapper)`：转换值，一对一映射
- `flatMap(Function<? super T, Optional<U>> mapper)`：转换值，扁平化 Optional<Optional<R>> 为 Optional<R>

**4. 过滤值**
- `filter(Predicate<? super T> predicate)`：过滤值

**Optional 的优势**:
- 明确表示值可能不存在
- 提供链式调用，代码更简洁
- 强制处理空值情况，避免空指针异常

**Optional 的局限性**:
- 理解性不高：相比 if 判断，Optional 的链式调用可能更难理解
- 需要额外包装：需要调用 `Optional.ofNullable()` 进行包装
- 性能开销：Optional 是一个包装类，有一定的性能开销
- 不能用于字段：Optional 不能用作类的字段，只能用于方法返回值
- 不能序列化：Optional 不能序列化

**Optional 的最佳实践**:
- 推荐：方法返回 Optional、链式调用、使用 ifPresent
- 不推荐：用作字段、用作参数、用作集合的元素

**orElse() vs orElseGet()**:
- `orElse(T other)`：总是会执行参数，用于简单的值，参数的执行开销很小
- `orElseGet(Supplier<? extends T> supplier)`：只有在 Optional 为空时才会执行 Supplier，用于复杂的计算或需要延迟求值的情况，参数的执行开销很大

**ifPresent() vs isPresent()**:
- `ifPresent(Consumer<? super T> consumer)`：如果值存在，执行 Consumer，用于执行操作
- `isPresent()`：判断值是否存在，返回 boolean，用于判断

#### 4. 其他重要特性

**方法引用**:
- 定义：方法引用是 Lambda 表达式的一种简化写法，用于直接引用已存在的方法
- 类型：
  - 静态方法引用：`ClassName::staticMethod`
  - 实例方法引用：`instance::instanceMethod`
  - 对象方法引用：`ClassName::instanceMethod`
  - 构造器引用：`ClassName::new`
  - 数组引用：`TypeName[]::new`

**接口默认方法**:
- 定义：Java 8 允许在接口中定义默认方法，使用 `default` 关键字
- 示例：
```java
interface MyInterface {
    void doSomething();
    
    default void doSomethingElse() {
        System.out.println("Default implementation");
    }
}
```

**接口静态方法**:
- 定义：Java 8 允许在接口中定义静态方法，使用 `static` 关键字
- 示例：
```java
interface MyInterface {
    static void staticMethod() {
        System.out.println("Static method");
    }
}
```

**新的日期时间 API**:
- 定义：Java 8 引入了全新的日期时间 API，位于 `java.time` 包中
- 主要类：
  - `LocalDate`：日期
  - `LocalTime`：时间
  - `LocalDateTime`：日期时间
  - `Instant`：时间戳
  - `Duration`：时间段
  - `Period`：日期段
  - `DateTimeFormatter`：日期时间格式化

### Spring

#### 1. IOC（控制反转）

**核心概念**: IOC（Inversion of Control，控制反转）是一种设计思想，它将对象的创建、管理和依赖关系的控制权从应用程序代码转移到外部容器（Spring 容器）。

**核心思想**:
- 传统方式：开发者通过 `new Xxx()` 直接创建对象，对象的创建由开发者决定
- IOC 方式：Spring 容器负责创建对象、组装对象之间的依赖关系、销毁对象

**工作原理**:
- Spring 容器通过读取配置（XML 或注解）来管理所有 Bean 的生命周期
- 容器负责创建对象、组装对象之间的依赖关系、销毁对象
- 开发者只需要声明需要什么对象，而不需要关心如何创建和获取

**实际应用**:
```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;  // Spring 自动注入
}
```

#### 2. DI（依赖注入）

**核心概念**: DI（Dependency Injection，依赖注入）是 IOC 的一种实现方式。在创建对象时，自动将对象所依赖的其他对象注入进来，而不是由对象自己去创建依赖。

**核心思想**:
- 当 A 对象需要 B 对象时，不是 A 自己去创建 B，而是由 Spring 容器在创建 A 时，自动将 B 注入到 A 中
- DI 关注的是"如何获取依赖"，而不是"依赖的创建顺序"

**三种注入方式**:

**1. 构造器注入（推荐）**:
```java
@Service
public class OrderService {
    private final UserService userService;
    private final ProductService productService;
    
    @Autowired
    public OrderService(UserService userService, ProductService productService) {
        this.userService = userService;
        this.productService = productService;
    }
}
```
- 优点：保证依赖不可变、易于测试、保证对象完全初始化
- 推荐：Spring 官方推荐使用构造器注入

**2. Setter 注入**:
```java
@Service
public class OrderService {
    private UserService userService;
    
    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```
- 适用场景：依赖是可选的（可以为 null）、需要在运行时改变依赖（很少见）

**3. 字段注入（不推荐）**:
```java
@Service
public class OrderService {
    @Autowired
    private UserService userService;
}
```
- 缺点：难以测试、依赖不可变、无法在构造时保证依赖存在
- 不推荐：Spring 官方不推荐使用字段注入

**@Qualifier 注解**:
- 作用：指定注入的 Bean 名称，用于解决多个实现类的情况
- 示例：
```java
@Service
public class PaymentService {
    private final PaymentGateway paymentGateway;
    
    @Autowired
    public PaymentService(@Qualifier("alipayGateway") PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }
}
```

**@Primary 注解**:
- 作用：标记默认的实现类
- 示例：
```java
@Service
@Primary
public class AlipayGateway implements PaymentGateway {
    // 实现
}
```

#### 3. AOP（面向切面编程）

**核心概念**: AOP（Aspect-Oriented Programming，面向切面编程）是一种编程范式，它将程序中与核心业务逻辑无关的横切关注点（如日志、事务、权限）从业务逻辑中分离出来，通过"切面"统一管理。

**核心概念**:

**1. 切面（Aspect）**:
- 定义：横切关注点的模块化，如日志切面、事务切面
- 示例：
```java
@Aspect
@Component
public class LoggingAspect {
    // 切面逻辑
}
```

**2. 连接点（Join Point）**:
- 定义：程序执行的某个特定位置，如方法调用、字段访问
- 示例：方法的调用、方法的执行、异常的抛出

**3. 切入点（Pointcut）**:
- 定义：匹配连接点的表达式，定义"在哪里"执行切面逻辑
- 示例：
```java
@Pointcut("execution(* com.example.service.*.*(..))")
public void serviceLayer() {}
```

**4. 通知（Advice）**:
- 定义：在切入点执行的动作，如"在方法执行前记录日志"
- 类型：
  - 前置通知（@Before）：在方法执行前执行
  - 后置通知（@After）：在方法执行后执行（无论成功或失败）
  - 返回通知（@AfterReturning）：在方法成功执行后执行
  - 异常通知（@AfterThrowing）：在方法抛出异常后执行
  - 环绕通知（@Around）：在方法执行前后执行

**5 种通知类型**:

**1. 前置通知（@Before）**:
```java
@Before("execution(* com.example.service.*.*(..))")
public void logBefore(JoinPoint joinPoint) {
    System.out.println("执行方法：" + joinPoint.getSignature().getName());
}
```

**2. 后置通知（@After）**:
```java
@After("execution(* com.example.service.*.*(..))")
public void logAfter(JoinPoint joinPoint) {
    System.out.println("方法执行结束（无论成功或失败）");
}
```

**3. 返回通知（@AfterReturning）**:
```java
@AfterReturning(pointcut = "execution(* com.example.service.*.*(..))", returning = "result")
public void logAfterReturning(JoinPoint joinPoint, Object result) {
    System.out.println("方法执行成功，返回值：" + result);
}
```

**4. 异常通知（@AfterThrowing）**:
```java
@AfterThrowing(pointcut = "execution(* com.example.service.*.*(..))", throwing = "exception")
public void logAfterThrowing(JoinPoint joinPoint, Exception exception) {
    System.out.println("方法执行失败，异常：" + exception.getMessage());
}
```

**5. 环绕通知（@Around）**:
```java
@Around("execution(* com.example.service.*.*(..))")
public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
    System.out.println("环绕通知：方法执行前");
    Object result = joinPoint.proceed();  // 执行目标方法
    System.out.println("环绕通知：方法执行后");
    return result;
}
```

**Spring AOP vs AspectJ**:

| 特性 | Spring AOP | AspectJ |
|------|-----------|---------|
| 实现方式 | 运行时织入（基于代理） | 编译时织入或类加载时织入（基于字节码操作） |
| 织入时机 | 运行时动态生成代理 | 编译时（编译器）或类加载时（类加载器） |
| 代理技术 | JDK 动态代理或 CGLIB | 字节码操作（不使用代理） |
| 性能 | 相对较慢（运行时生成代理） | 相对较快（编译时织入） |
| 连接点 | 只能代理方法 | 可以代理方法、字段、构造器、静态初始化块等 |
| 使用场景 | 简单的 AOP 需求 | 复杂的 AOP 需求，需要高性能 |

**Spring AOP 的局限性**:
1. 只能代理方法，不能代理字段、构造器、静态初始化块
2. 只能代理 public 方法，不能代理 private、protected 方法
3. 基于代理模式，无法解决同类内部方法调用的问题
4. 性能相对较差，因为运行时需要生成代理对象

#### 4. Spring Bean 的生命周期

**Bean 生命周期的完整流程**:

**1. 实例化**:
- Spring 容器创建 Bean 的实例
- 调用构造函数

**2. 属性赋值**:
- Spring 容器将配置的属性值注入到 Bean 中
- 执行依赖注入

**3. 初始化**:
- 执行 `BeanNameAware` 接口的 `setBeanName()` 方法
- 执行 `BeanFactoryAware` 接口的 `setBeanFactory()` 方法
- 执行 `ApplicationContextAware` 接口的 `setApplicationContext()` 方法
- 执行 `BeanPostProcessor` 接口的 `postProcessBeforeInitialization()` 方法
- 执行 `@PostConstruct` 注解的方法
- 执行 `InitializingBean` 接口的 `afterPropertiesSet()` 方法
- 执行 XML 配置的 `init-method` 方法
- 执行 `BeanPostProcessor` 接口的 `postProcessAfterInitialization()` 方法

**4. 使用**:
- Bean 可以被应用程序使用

**5. 销毁**:
- 执行 `@PreDestroy` 注解的方法
- 执行 `DisposableBean` 接口的 `destroy()` 方法
- 执行 XML 配置的 `destroy-method` 方法

**初始化方法的执行顺序**:
1. `@PostConstruct`（JSR-250 标准，优先级最高）
2. `afterPropertiesSet()`（Spring 接口）
3. `init-method`（XML 配置，优先级最低）

**示例**:
```java
@Component
public class UserService implements InitializingBean, DisposableBean {
    
    @Autowired
    private UserRepository userRepository;
    
    @PostConstruct
    public void init() {
        System.out.println("@PostConstruct：初始化方法");
    }
    
    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("InitializingBean：afterPropertiesSet");
    }
    
    public void initMethod() {
        System.out.println("init-method：初始化方法");
    }
    
    @PreDestroy
    public void preDestroy() {
        System.out.println("@PreDestroy：销毁前方法");
    }
    
    @Override
    public void destroy() throws Exception {
        System.out.println("DisposableBean：destroy");
    }
    
    public void destroyMethod() {
        System.out.println("destroy-method：销毁方法");
    }
}
```

#### 5. Spring Bean 的作用域

**5 种作用域**:

**1. singleton（默认）**:
- 定义：整个容器中只有一个实例
- 创建时机：容器启动时（默认）或第一次使用时（lazy-init）
- 适用场景：无状态的服务类、工具类
- 示例：
```java
@Service
@Scope("singleton")
public class UserService {
    // 整个应用中只有一个实例
}
```

**2. prototype**:
- 定义：每次获取都创建新实例
- 创建时机：每次调用 getBean() 时
- 适用场景：有状态的对象、需要频繁创建销毁的对象
- 示例：
```java
@Service
@Scope("prototype")
public class UserContext {
    // 每次获取都创建新实例
}
```

**3. request**（Web 环境）:
- 定义：每个 HTTP 请求创建一个实例
- 创建时机：每次 HTTP 请求时
- 适用场景：Web 应用中请求相关的数据
- 示例：
```java
@Controller
@Scope("request")
public class RequestData {
    // 每个 HTTP 请求创建一个实例
}
```

**4. session**（Web 环境）:
- 定义：每个 HTTP Session 创建一个实例
- 创建时机：每个 HTTP Session 创建时
- 适用场景：Web 应用中会话相关的数据
- 示例：
```java
@Controller
@Scope("session")
public class SessionData {
    // 每个 HTTP Session 创建一个实例
}
```

**5. application**（Web 环境）:
- 定义：整个 ServletContext 创建一个实例
- 创建时机：应用启动时
- 适用场景：应用级别的共享数据
- 示例：
```java
@Component
@Scope("application")
public class ApplicationData {
    // 整个 ServletContext 创建一个实例
}
```

#### 6. 循环依赖

**定义**: 循环依赖是指两个或多个 Bean 相互依赖，形成闭环，导致对象无法实例化的问题。

**示例**:
```java
@Service
public class A {
    @Autowired
    private B b;
}

@Service
public class B {
    @Autowired
    private A a;
}
```

**Spring 的解决方案：三级缓存**:

| 缓存级别 | 缓存名称 | 存储内容 | 作用 |
|---------|---------|---------|------|
| 一级缓存 | `singletonObjects` | 完全初始化的 Bean | 存储已经完全初始化的 Bean |
| 二级缓存 | `earlySingletonObjects` | 早期暴露的 Bean（未完全初始化） | 存储已经实例化但未完全初始化的 Bean |
| 三级缓存 | `singletonFactories` | Bean 工厂（用于生成代理对象） | 存储用于生成早期 Bean 的工厂对象 |

**工作流程**:
1. A 依赖 B，B 依赖 A
2. 创建 A 时，先将 A 的工厂对象放入三级缓存
3. A 需要 B，开始创建 B
4. B 需要 A，从三级缓存获取 A 的工厂对象，生成 A 的代理对象，放入二级缓存
5. B 初始化完成，放入一级缓存
6. A 继续初始化，获取 B，完成初始化，放入一级缓存

**Spring 能解决的循环依赖**:
- ✅ 单例 Bean 的 Setter 注入（最常见）
- ✅ 单例 Bean 的构造器注入（部分情况）

**Spring 不能解决的循环依赖**:
- ❌ 原型 Bean（prototype）的循环依赖（每次都创建新实例，无法缓存）
- ❌ 构造器注入的循环依赖（无法提前暴露对象）
- ❌ @Async 注解的循环依赖（会生成代理对象，导致问题）

**示例**:
```java
// ✅ 可以解决（Setter 注入）
@Service
public class A {
    @Autowired
    private B b;
}

@Service
public class B {
    @Autowired
    private A a;
}

// ❌ 不能解决（构造器注入）
@Service
public class A {
    private final B b;
    
    @Autowired
    public A(B b) {
        this.b = b;
    }
}

@Service
public class B {
    private final A a;
    
    @Autowired
    public B(A a) {
        this.a = a;
    }
}

// ❌ 不能解决（原型 Bean）
@Service
@Scope("prototype")
public class A {
    @Autowired
    private B b;
}

@Service
@Scope("prototype")
public class B {
    @Autowired
    private A a;
}
```

#### 7. Spring AOP 的实现原理

**Spring AOP 的两种实现方式**:

**1. JDK 动态代理**（基于接口）:
- 要求目标类实现接口
- 使用 `java.lang.reflect.Proxy` 类
- 性能相对较差
- 示例：
```java
public interface UserService {
    void addUser(User user);
}

@Service
public class UserServiceImpl implements UserService {
    @Override
    public void addUser(User user) {
        // 实现
    }
}
```

**2. CGLIB 动态代理**（基于类）:
- 不要求目标类实现接口
- 使用字节码生成技术（继承目标类）
- 性能相对较好
- 示例：
```java
@Service
public class OrderService {
    public void addOrder(Order order) {
        // 实现（没有实现接口）
    }
}
```

**Spring 的选择策略**:
- 如果目标类实现了接口，**优先使用 JDK 动态代理**
- 如果目标类没有实现接口，**使用 CGLIB 动态代理**
- 可以通过 `@EnableAspectJAutoProxy(proxyTargetClass = true)` 强制使用 CGLIB

**强制使用 CGLIB 的方式**:
```java
@Configuration
@EnableAspectJAutoProxy(proxyTargetClass = true)  // 强制使用 CGLIB
public class AopConfig {
}
```

#### 8. Spring 事务管理

**事务的传播行为（Propagation）**:

| 传播行为 | 说明 | 使用场景 |
|---------|------|---------|
| REQUIRED（默认） | 如果当前存在事务，就加入该事务；否则创建一个新事务 | 大多数业务场景 |
| REQUIRES_NEW | 创建一个新事务，如果当前存在事务，就挂起当前事务 | 独立事务（如日志记录） |
| SUPPORTS | 如果当前存在事务，就加入该事务；否则以非事务方式执行 | 查询操作 |
| NOT_SUPPORTED | 以非事务方式执行，如果当前存在事务，就挂起当前事务 | 不需要事务的操作 |
| MANDATORY | 如果当前存在事务，就加入该事务；否则抛出异常 | 必须在事务中执行 |
| NEVER | 以非事务方式执行，如果当前存在事务，就抛出异常 | 不能在事务中执行 |
| NESTED | 如果当前存在事务，就嵌套在该事务中执行；否则创建一个新事务 | 嵌套事务 |

**事务的隔离级别（Isolation）**:

| 隔离级别 | 说明 | 数据库默认 |
|---------|------|-----------|
| DEFAULT | 使用数据库默认的隔离级别 | - |
| READ_UNCOMMITTED | 读未提交（最低隔离级别） | - |
| READ_COMMITTED | 读已提交 | Oracle |
| REPEATABLE_READ | 可重复读 | MySQL |
| SERIALIZABLE | 串行化（最高隔离级别） | - |

**事务的回滚规则**:
- 默认情况下，只有 `RuntimeException` 和 `Error` 会触发回滚
- `checked exception` 不会触发回滚
- 可以通过 `rollbackFor` 和 `noRollbackFor` 自定义回滚规则

**示例**:
```java
@Service
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private InventoryService inventoryService;
    
    @Transactional(
        propagation = Propagation.REQUIRED,  // 传播行为
        isolation = Isolation.READ_COMMITTED,  // 隔离级别
        timeout = 30,  // 超时时间（秒）
        readOnly = false,  // 是否只读
        rollbackFor = Exception.class  // 回滚规则
    )
    public void createOrder(Order order) {
        orderRepository.save(order);
        inventoryService.decreaseStock(order.getProductId(), order.getQuantity());
    }
}
```

**Spring 事务失效的常见场景**:

**1. 异常被捕获**:
```java
// ❌ 事务失效
@Transactional
public void createUser(User user) {
    userRepository.save(user);
    try {
        // 其他操作
    } catch (Exception e) {
        // 异常被捕获，事务不会回滚
    }
}

// ✅ 正确做法
@Transactional
public void createUser(User user) {
    userRepository.save(user);
    try {
        // 其他操作
    } catch (Exception e) {
        // 处理异常后重新抛出
        throw e;
    }
}
```

**2. 方法访问权限不是 public**:
```java
// ❌ 事务失效（private 方法）
@Transactional
private void createUser(User user) {
    userRepository.save(user);
}

// ✅ 正确做法
@Transactional
public void createUser(User user) {
    userRepository.save(user);
}
```

**3. 方法是 final 的**:
```java
// ❌ 事务失效（final 方法）
@Transactional
public final void createUser(User user) {
    userRepository.save(user);
}

// ✅ 正确做法
@Transactional
public void createUser(User user) {
    userRepository.save(user);
}
```

**4. 同一个类中方法调用（自调用）**:
```java
// ❌ 事务失效（自调用）
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
        this.decreaseStock(order.getProductId(), order.getQuantity());  // 自调用
    }
    
    @Transactional
    public void decreaseStock(Long productId, Integer quantity) {
        // 减少库存
    }
}

// ✅ 正确做法（注入自己）
@Service
public class OrderService {
    
    @Autowired
    private OrderService self;  // 注入自己
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
        self.decreaseStock(order.getProductId(), order.getQuantity());  // 通过代理调用
    }
    
    @Transactional
    public void decreaseStock(Long productId, Integer quantity) {
        // 减少库存
    }
}
```

**5. 没有被 Spring 管理**:
```java
// ❌ 事务失效（没有 @Service 注解）
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}

// ✅ 正确做法
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
}
```

**6. 数据库引擎不支持事务**:
```java
// ❌ 事务失效（MySQL 的 MyISAM 引擎不支持事务）
@Transactional
public void createUser(User user) {
    userRepository.save(user);
}

// ✅ 正确做法（使用 InnoDB 引擎）
@Transactional
public void createUser(User user) {
    userRepository.save(user);
}
```

**7. 多线程调用**:
```java
// ❌ 事务失效（多线程）
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
    new Thread(() -> {
        inventoryService.decreaseStock(order.getProductId(), order.getQuantity());
    }).start();
}

// ✅ 正确做法（单线程）
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
    inventoryService.decreaseStock(order.getProductId(), order.getQuantity());
}
```

**8. 事务注解配置错误**:
```java
// ❌ 事务失效（rollbackFor 配置错误）
@Transactional(rollbackFor = RuntimeException.class)
public void createUser(User user) throws Exception {
    userRepository.save(user);
    throw new Exception("自定义异常");  // 不会回滚
}

// ✅ 正确做法
@Transactional(rollbackFor = Exception.class)
public void createUser(User user) throws Exception {
    userRepository.save(user);
    throw new Exception("自定义异常");  // 会回滚
}
```

**@Transactional 注解可以加在的位置**:

**1. 方法上（推荐）**:
```java
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
    
    public void cancelOrder(Long orderId) {
        // 不在事务中
    }
}
```
- 作用范围：只有该方法会应用事务
- 推荐：最常用的方式，精确控制事务范围

**2. 类上**:
```java
@Service
@Transactional
public class OrderService {
    
    public void createOrder(Order order) {
        orderRepository.save(order);  // 在事务中
    }
    
    public void cancelOrder(Long orderId) {
        // 在事务中
    }
}
```
- 作用范围：该类的所有 public 方法都会应用事务
- 适用场景：类中的所有方法都需要事务

**3. 接口上（不推荐）**:
```java
public interface OrderService {
    
    @Transactional
    void createOrder(Order order);
    
    void cancelOrder(Long orderId);
}

@Service
public class OrderServiceImpl implements OrderService {
    
    @Override
    public void createOrder(Order order) {
        orderRepository.save(order);
    }
    
    @Override
    public void cancelOrder(Long orderId) {
        // 不在事务中（接口上没有 @Transactional）
    }
}
```
- 作用范围：该接口的所有实现类的方法都会应用事务
- 不推荐：Spring 建议在实现类上使用，而不是在接口上

**4. 组合使用（类 + 方法）**:
```java
@Service
@Transactional
public class OrderService {
    
    public void createOrder(Order order) {
        orderRepository.save(order);  // 在事务中
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logOrder(Order order) {
        logRepository.save(order);  // 在新事务中（覆盖类级别配置）
    }
}
```
- 作用范围：方法级别的配置会覆盖类级别的配置
- 适用场景：大部分方法使用相同的事务配置，个别方法需要特殊配置

#### 9. Spring Boot 自动配置原理

**@SpringBootApplication 注解**:
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`@SpringBootApplication` 是一个组合注解，包含：
- `@SpringBootConfiguration`：标识这是一个配置类
- `@EnableAutoConfiguration`：启用自动配置
- `@ComponentScan`：自动扫描组件

**@EnableAutoConfiguration 注解**:
```java
@Import(AutoConfigurationImportSelector.class)
public @interface EnableAutoConfiguration {
}
```

`AutoConfigurationImportSelector` 会：
- 读取 `META-INF/spring.factories` 文件（Spring Boot 2.x）
- 读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件（Spring Boot 3.x）
- 加载所有自动配置类

**自动配置类的条件注解**:
```java
@Configuration
@ConditionalOnClass(DataSource.class)  // 类路径中存在 DataSource 类
@ConditionalOnMissingBean(DataSource.class)  // 容器中不存在 DataSource Bean
@EnableConfigurationProperties(DataSourceProperties.class)  // 启用配置属性
public class DataSourceAutoConfiguration {
    
    @Bean
    @ConditionalOnMissingBean  // 容器中不存在该 Bean 时才创建
    public DataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().build();
    }
}
```

**常见的条件注解**:
- `@ConditionalOnClass`：类路径中存在指定的类
- `@ConditionalOnMissingClass`：类路径中不存在指定的类
- `@ConditionalOnBean`：容器中存在指定的 Bean
- `@ConditionalOnMissingBean`：容器中不存在指定的 Bean
- `@ConditionalOnProperty`：配置文件中存在指定的属性
- `@ConditionalOnWebApplication`：当前是 Web 应用
- `@ConditionalOnNotWebApplication`：当前不是 Web 应用

**禁用自动配置的方式**:

**1. 使用 @EnableAutoConfiguration 的 exclude 属性**:
```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**2. 使用 @EnableAutoConfiguration 的 excludeName 属性**:
```java
@SpringBootApplication(excludeName = {"org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration"})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**3. 使用配置文件**:
```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

**Spring Boot 自动配置的原理**:
1. Spring Boot 启动时，`@EnableAutoConfiguration` 注解会导入 `AutoConfigurationImportSelector`
2. `AutoConfigurationImportSelector` 会读取 `META-INF/spring.factories` 或 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件
3. 加载所有自动配置类
4. 根据条件注解（如 `@ConditionalOnClass`、`@ConditionalOnMissingBean`）判断是否需要创建 Bean
5. 如果满足条件，就创建对应的 Bean
6. 如果不满足条件，就不创建对应的 Bean
