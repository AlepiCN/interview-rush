# 会话记录 - 2026-01-21

## 会话概述

**日期**: 2026-01-21
**持续时间**: 约 2 小时
**格式**: 交互式学习
**主要主题**: Spring 核心（IOC、AOP、DI）

## 学习内容

### 1. IOC（控制反转）

#### 1.1 核心概念
- **定义**: IOC（Inversion of Control，控制反转）是一种设计思想，它将对象的创建、管理和依赖关系的控制权从应用程序代码转移到外部容器（Spring 容器）
- **核心思想**:
  - 传统方式：开发者通过 `new Xxx()` 直接创建对象，对象的创建由开发者决定
  - IOC 方式：Spring 容器负责创建对象、组装对象之间的依赖关系、销毁对象
- **工作原理**:
  - Spring 容器通过读取配置（XML 或注解）来管理所有 Bean 的生命周期
  - 容器负责创建对象、组装对象之间的依赖关系、销毁对象
  - 开发者只需要声明需要什么对象，而不需要关心如何创建和获取

#### 1.2 实际应用
```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;  // Spring 自动注入
}
```

### 2. DI（依赖注入）

#### 2.1 核心概念
- **定义**: DI（Dependency Injection，依赖注入）是 IOC 的一种实现方式。在创建对象时，自动将对象所依赖的其他对象注入进来，而不是由对象自己去创建依赖
- **核心思想**:
  - 当 A 对象需要 B 对象时，不是 A 自己去创建 B，而是由 Spring 容器在创建 A 时，自动将 B 注入到 A 中
  - DI 关注的是"如何获取依赖"，而不是"依赖的创建顺序"

#### 2.2 三种注入方式

**1. 构造器注入（推荐）**
- 优点：保证依赖不可变、易于测试、保证对象完全初始化
- 推荐：Spring 官方推荐使用构造器注入
- 示例：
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

**2. Setter 注入**
- 适用场景：依赖是可选的（可以为 null）、需要在运行时改变依赖（很少见）
- 示例：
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

**3. 字段注入（不推荐）**
- 缺点：难以测试、依赖不可变、无法在构造时保证依赖存在
- 不推荐：Spring 官方不推荐使用字段注入
- 示例：
```java
@Service
public class OrderService {
    @Autowired
    private UserService userService;
}
```

#### 2.3 @Qualifier 注解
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

#### 2.4 @Primary 注解
- 作用：标记默认的实现类
- 示例：
```java
@Service
@Primary
public class AlipayGateway implements PaymentGateway {
    // 实现
}
```

### 3. AOP（面向切面编程）

#### 3.1 核心概念
- **定义**: AOP（Aspect-Oriented Programming，面向切面编程）是一种编程范式，它将程序中与核心业务逻辑无关的横切关注点（如日志、事务、权限）从业务逻辑中分离出来，通过"切面"统一管理

#### 3.2 核心概念

**1. 切面（Aspect）**
- 定义：横切关注点的模块化，如日志切面、事务切面
- 示例：
```java
@Aspect
@Component
public class LoggingAspect {
    // 切面逻辑
}
```

**2. 连接点（Join Point）**
- 定义：程序执行的某个特定位置，如方法调用、字段访问
- 示例：方法的调用、方法的执行、异常的抛出

**3. 切入点（Pointcut）**
- 定义：匹配连接点的表达式，定义"在哪里"执行切面逻辑
- 示例：
```java
@Pointcut("execution(* com.example.service.*.*(..))")
public void serviceLayer() {}
```

**4. 通知（Advice）**
- 定义：在切入点执行的动作，如"在方法执行前记录日志"
- 类型：
  - 前置通知（@Before）：在方法执行前执行
  - 后置通知（@After）：在方法执行后执行（无论成功或失败）
  - 返回通知（@AfterReturning）：在方法成功执行后执行
  - 异常通知（@AfterThrowing）：在方法抛出异常后执行
  - 环绕通知（@Around）：在方法执行前后执行

#### 3.3 5 种通知类型

**1. 前置通知（@Before）**
```java
@Before("execution(* com.example.service.*.*(..))")
public void logBefore(JoinPoint joinPoint) {
    System.out.println("执行方法：" + joinPoint.getSignature().getName());
}
```

**2. 后置通知（@After）**
```java
@After("execution(* com.example.service.*.*(..))")
public void logAfter(JoinPoint joinPoint) {
    System.out.println("方法执行结束（无论成功或失败）");
}
```

**3. 返回通知（@AfterReturning）**
```java
@AfterReturning(pointcut = "execution(* com.example.service.*.*(..))", returning = "result")
public void logAfterReturning(JoinPoint joinPoint, Object result) {
    System.out.println("方法执行成功，返回值：" + result);
}
```

**4. 异常通知（@AfterThrowing）**
```java
@AfterThrowing(pointcut = "execution(* com.example.service.*.*(..))", throwing = "exception")
public void logAfterThrowing(JoinPoint joinPoint, Exception exception) {
    System.out.println("方法执行失败，异常：" + exception.getMessage());
}
```

**5. 环绕通知（@Around）**
```java
@Around("execution(* com.example.service.*.*(..))")
public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {
    System.out.println("环绕通知：方法执行前");
    Object result = joinPoint.proceed();  // 执行目标方法
    System.out.println("环绕通知：方法执行后");
    return result;
}
```

#### 3.4 Spring AOP vs AspectJ

| 特性 | Spring AOP | AspectJ |
|------|-----------|---------|
| 实现方式 | 运行时织入（基于代理） | 编译时织入或类加载时织入（基于字节码操作） |
| 织入时机 | 运行时动态生成代理 | 编译时（编译器）或类加载时（类加载器） |
| 代理技术 | JDK 动态代理或 CGLIB | 字节码操作（不使用代理） |
| 性能 | 相对较慢（运行时生成代理） | 相对较快（编译时织入） |
| 连接点 | 只能代理方法 | 可以代理方法、字段、构造器、静态初始化块等 |
| 使用场景 | 简单的 AOP 需求 | 复杂的 AOP 需求，需要高性能 |

#### 3.5 Spring AOP 的局限性
1. 只能代理方法，不能代理字段、构造器、静态初始化块
2. 只能代理 public 方法，不能代理 private、protected 方法
3. 基于代理模式，无法解决同类内部方法调用的问题
4. 性能相对较差，因为运行时需要生成代理对象

### 4. Spring Bean 的生命周期

#### 4.1 Bean 生命周期的完整流程

**1. 实例化**
- Spring 容器创建 Bean 的实例
- 调用构造函数

**2. 属性赋值**
- Spring 容器将配置的属性值注入到 Bean 中
- 执行依赖注入

**3. 初始化**
- 执行 `BeanNameAware` 接口的 `setBeanName()` 方法
- 执行 `BeanFactoryAware` 接口的 `setBeanFactory()` 方法
- 执行 `ApplicationContextAware` 接口的 `setApplicationContext()` 方法
- 执行 `BeanPostProcessor` 接口的 `postProcessBeforeInitialization()` 方法
- 执行 `@PostConstruct` 注解的方法
- 执行 `InitializingBean` 接口的 `afterPropertiesSet()` 方法
- 执行 XML 配置的 `init-method` 方法
- 执行 `BeanPostProcessor` 接口的 `postProcessAfterInitialization()` 方法

**4. 使用**
- Bean 可以被应用程序使用

**5. 销毁**
- 执行 `@PreDestroy` 注解的方法
- 执行 `DisposableBean` 接口的 `destroy()` 方法
- 执行 XML 配置的 `destroy-method` 方法

#### 4.2 初始化方法的执行顺序
1. `@PostConstruct`（JSR-250 标准，优先级最高）
2. `afterPropertiesSet()`（Spring 接口）
3. `init-method`（XML 配置，优先级最低）

#### 4.3 示例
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

### 5. Spring Bean 的作用域

#### 5.1 5 种作用域

**1. singleton（默认）**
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

**2. prototype**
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

**3. request**（Web 环境）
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

**4. session**（Web 环境）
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

**5. application**（Web 环境）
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

### 6. 循环依赖

#### 6.1 定义
- 循环依赖是指两个或多个 Bean 相互依赖，形成闭环，导致对象无法实例化的问题

#### 6.2 示例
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

#### 6.3 Spring 的解决方案：三级缓存

| 缓存级别 | 缓存名称 | 存储内容 | 作用 |
|---------|---------|---------|------|
| 一级缓存 | `singletonObjects` | 完全初始化的 Bean | 存储已经完全初始化的 Bean |
| 二级缓存 | `earlySingletonObjects` | 早期暴露的 Bean（未完全初始化） | 存储已经实例化但未完全初始化的 Bean |
| 三级缓存 | `singletonFactories` | Bean 工厂（用于生成代理对象） | 存储用于生成早期 Bean 的工厂对象 |

#### 6.4 工作流程
1. A 依赖 B，B 依赖 A
2. 创建 A 时，先将 A 的工厂对象放入三级缓存
3. A 需要 B，开始创建 B
4. B 需要 A，从三级缓存获取 A 的工厂对象，生成 A 的代理对象，放入二级缓存
5. B 初始化完成，放入一级缓存
6. A 继续初始化，获取 B，完成初始化，放入一级缓存

#### 6.5 Spring 能解决的循环依赖
- ✅ 单例 Bean 的 Setter 注入（最常见）
- ✅ 单例 Bean 的构造器注入（部分情况）

#### 6.6 Spring 不能解决的循环依赖
- ❌ 原型 Bean（prototype）的循环依赖（每次都创建新实例，无法缓存）
- ❌ 构造器注入的循环依赖（无法提前暴露对象）
- ❌ @Async 注解的循环依赖（会生成代理对象，导致问题）

### 7. Spring AOP 的实现原理

#### 7.1 Spring AOP 的两种实现方式

**1. JDK 动态代理**（基于接口）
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

**2. CGLIB 动态代理**（基于类）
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

#### 7.2 Spring 的选择策略
- 如果目标类实现了接口，**优先使用 JDK 动态代理**
- 如果目标类没有实现接口，**使用 CGLIB 动态代理**
- 可以通过 `@EnableAspectJAutoProxy(proxyTargetClass = true)` 强制使用 CGLIB

#### 7.3 强制使用 CGLIB 的方式
```java
@Configuration
@EnableAspectJAutoProxy(proxyTargetClass = true)  // 强制使用 CGLIB
public class AopConfig {
}
```

### 8. Spring 事务管理

#### 8.1 事务的传播行为（Propagation）

| 传播行为 | 说明 | 使用场景 |
|---------|------|---------|
| REQUIRED（默认） | 如果当前存在事务，就加入该事务；否则创建一个新事务 | 大多数业务场景 |
| REQUIRES_NEW | 创建一个新事务，如果当前存在事务，就挂起当前事务 | 独立事务（如日志记录） |
| SUPPORTS | 如果当前存在事务，就加入该事务；否则以非事务方式执行 | 查询操作 |
| NOT_SUPPORTED | 以非事务方式执行，如果当前存在事务，就挂起当前事务 | 不需要事务的操作 |
| MANDATORY | 如果当前存在事务，就加入该事务；否则抛出异常 | 必须在事务中执行 |
| NEVER | 以非事务方式执行，如果当前存在事务，就抛出异常 | 不能在事务中执行 |
| NESTED | 如果当前存在事务，就嵌套在该事务中执行；否则创建一个新事务 | 嵌套事务 |

#### 8.2 事务的隔离级别（Isolation）

| 隔离级别 | 说明 | 数据库默认 |
|---------|------|-----------|
| DEFAULT | 使用数据库默认的隔离级别 | - |
| READ_UNCOMMITTED | 读未提交（最低隔离级别） | - |
| READ_COMMITTED | 读已提交 | Oracle |
| REPEATABLE_READ | 可重复读 | MySQL |
| SERIALIZABLE | 串行化（最高隔离级别） | - |

#### 8.3 事务的回滚规则
- 默认情况下，只有 `RuntimeException` 和 `Error` 会触发回滚
- `checked exception` 不会触发回滚
- 可以通过 `rollbackFor` 和 `noRollbackFor` 自定义回滚规则

#### 8.4 示例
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

#### 8.5 Spring 事务失效的常见场景

**1. 异常被捕获**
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

**2. 方法访问权限不是 public**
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

**3. 方法是 final 的**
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

**4. 同一个类中方法调用（自调用）**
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

**5. 没有被 Spring 管理**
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

**6. 数据库引擎不支持事务**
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

**7. 多线程调用**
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

**8. 事务注解配置错误**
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

#### 8.6 @Transactional 注解可以加在的位置

**1. 方法上（推荐）**
- 作用范围：只有该方法会应用事务
- 推荐：最常用的方式，精确控制事务范围
- 示例：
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

**2. 类上**
- 作用范围：该类的所有 public 方法都会应用事务
- 适用场景：类中的所有方法都需要事务
- 示例：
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

**3. 接口上（不推荐）**
- 作用范围：该接口的所有实现类的方法都会应用事务
- 不推荐：Spring 建议在实现类上使用，而不是在接口上
- 示例：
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

**4. 组合使用（类 + 方法）**
- 作用范围：方法级别的配置会覆盖类级别的配置
- 适用场景：大部分方法使用相同的事务配置，个别方法需要特殊配置
- 示例：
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

### 9. Spring Boot 自动配置原理

#### 9.1 @SpringBootApplication 注解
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

#### 9.2 @EnableAutoConfiguration 注解
```java
@Import(AutoConfigurationImportSelector.class)
public @interface EnableAutoConfiguration {
}
```

`AutoConfigurationImportSelector` 会：
- 读取 `META-INF/spring.factories` 文件（Spring Boot 2.x）
- 读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件（Spring Boot 3.x）
- 加载所有自动配置类

#### 9.3 自动配置类的条件注解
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

#### 9.4 常见的条件注解
- `@ConditionalOnClass`：类路径中存在指定的类
- `@ConditionalOnMissingClass`：类路径中不存在指定的类
- `@ConditionalOnBean`：容器中存在指定的 Bean
- `@ConditionalOnMissingBean`：容器中不存在指定的 Bean
- `@ConditionalOnProperty`：配置文件中存在指定的属性
- `@ConditionalOnWebApplication`：当前是 Web 应用
- `@ConditionalOnNotWebApplication`：当前不是 Web 应用

#### 9.5 禁用自动配置的方式

**1. 使用 @EnableAutoConfiguration 的 exclude 属性**
```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**2. 使用 @EnableAutoConfiguration 的 excludeName 属性**
```java
@SpringBootApplication(excludeName = {"org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration"})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**3. 使用配置文件**
```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

#### 9.6 Spring Boot 自动配置的原理
1. Spring Boot 启动时，`@EnableAutoConfiguration` 注解会导入 `AutoConfigurationImportSelector`
2. `AutoConfigurationImportSelector` 会读取 `META-INF/spring.factories` 或 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件
3. 加载所有自动配置类
4. 根据条件注解（如 `@ConditionalOnClass`、`@ConditionalOnMissingBean`）判断是否需要创建 Bean
5. 如果满足条件，就创建对应的 Bean
6. 如果不满足条件，就不创建对应的 Bean

## 学生提出的问题

### Spring 核心
1. 你对 Spring 框架已经了解了什么？
2. 你知道 Spring 主要解决什么问题吗？
3. 你对 IOC、DI、AOP 的了解程度如何？
4. 你使用过哪些 Spring 相关的技术？
5. IOC 和 DI 的关系是什么？它们有什么区别？
6. 在以下场景中，你会选择哪种 DI 注入方式？为什么？
7. AOP 的通知类型有哪些？分别说明它们的执行时机。
8. 在 Bean 生命周期中，`@PostConstruct`、`afterPropertiesSet()` 和 `init-method` 的执行顺序是什么？为什么？
9. 什么是 Spring Bean 的作用域（Scope）？常见的有哪些？它们的区别是什么？
10. 在以下场景中，你会如何解决？
11. Spring AOP 和 AspectJ 的区别是什么？Spring AOP 有什么局限性？
12. 在以下场景中，Spring 会使用哪种代理方式？为什么？
13. 什么是循环依赖？Spring 如何解决循环依赖？Spring 能解决所有类型的循环依赖吗？
14. 在以下场景中，事务的传播行为应该如何选择？为什么？
15. Spring 事务失效的常见场景有哪些？如何避免？
16. @Transactional 注解可以加在哪些位置？有什么区别？
17. Spring Boot 自动配置的原理是什么？@EnableAutoConfiguration 注解是如何工作的？
18. 如何禁用某个自动配置？有哪些方式？
19. 在以下场景中，Spring Boot 会自动配置哪些 Bean？为什么？

## 学生的初始理解

### Spring 核心
- 对 Spring 有一定了解，知道 IOC 是指对象的控制权交给 Spring
- 对 DI 有一定了解，但理解有偏差（认为是对象创建的问题，实际上是依赖注入）
- 对 AOP 有一定了解，知道核心概念（切面、连接点、切入点、通知）和应用场景（日志、事务）
- 使用过 Spring、Spring Boot、Spring Cloud、Spring MVC

## 解释的概念和使用的教学方法

### Spring 核心
- 使用苏格拉底式方法，通过提问引导学生理解 Spring 核心概念
- 通过对比（传统方式 vs IOC/DI）说明 IOC/DI 的优势
- 通过代码示例说明各种概念的实际应用
- 通过理解检查验证学生的理解程度
- 对于理解偏差的地方，及时纠正并提供正确的解释

## 学生对理解检查的回应

### Spring 核心
- 对 IOC 和 DI 的关系理解基本正确，但需要澄清 DI 的本质
- 对 AOP 的通知类型理解基本正确，但遗漏了 @After 通知
- 对 Bean 初始化方法的执行顺序理解正确，但解释有偏差（不应该用类加载的加载、链接、初始化来解释）
- 对 Spring Bean 的作用域理解基本正确，但遗漏了 session 作用域
- 对动态切换 UserRepository 实现的理解有偏差（认为 @Qualifier 是静态的，不能在运行时动态切换）
- 对 Spring AOP 和 AspectJ 的区别理解完全错误（认为 Spring AOP 是通过 JDK 代理实现的，AspectJ 是通过 CGLib 代理实现的）
- 对代理方式选择的理解完全正确
- 对循环依赖的理解基本正确，但不够完整（不知道 Spring 不能解决所有类型的循环依赖）
- 对事务传播行为的选择理解有错误（两个场景都有错误）
- 对 Spring 事务失效的常见场景理解部分正确，但不够完整
- 对 @Transactional 注解可以加在的位置理解完全错误（认为可以加在方法内部）

## 识别的知识差距

### Spring 核心
- 对 DI 的本质理解有偏差（认为是对象创建的问题，实际上是依赖注入）
- 对 AOP 的通知类型理解不完整（遗漏了 @After 通知）
- 对 Bean 初始化方法的执行顺序解释有偏差（不应该用类加载的加载、链接、初始化来解释）
- 对 Spring Bean 的作用域理解不完整（遗漏了 session 作用域）
- 对动态切换 UserRepository 实现的理解有偏差（认为 @Qualifier 是静态的，不能在运行时动态切换）
- 对 Spring AOP 和 AspectJ 的区别理解完全错误
- 对循环依赖的理解不够完整（不知道 Spring 不能解决所有类型的循环依赖）
- 对事务传播行为的选择理解有错误
- 对 Spring 事务失效的常见场景理解不完整
- 对 @Transactional 注解可以加在的位置理解完全错误

## 掌握的主题

### Spring 核心
- IOC（控制反转）（中）
- DI（依赖注入）（中）
- AOP（面向切面编程）（中）
- Spring Bean 的生命周期（中）
- Spring Bean 的作用域（中）
- 循环依赖（中）
- Spring AOP 的实现原理（中）
- Spring 事务管理（中）
- Spring Boot 自动配置原理（低）

## 解决的练习问题

### Spring 核心
- IOC 和 DI 的关系和区别
- AOP 的通知类型和执行时机
- Bean 初始化方法的执行顺序
- Spring Bean 的作用域和区别
- 动态切换 UserRepository 实现
- Spring AOP 和 AspectJ 的区别
- Spring AOP 的代理方式选择
- 循环依赖的解决方案
- 事务传播行为的选择
- Spring 事务失效的常见场景
- @Transactional 注解可以加在的位置
- Spring Boot 自动配置的原理

## 展示的关键见解

### Spring 核心
- IOC 是一种设计思想，DI 是 IOC 的一种实现方式
- Spring AOP 和 AspectJ 的区别在于实现方式、织入时机、代理技术、性能、连接点、使用场景
- Spring AOP 的局限性：只能代理方法、只能代理 public 方法、基于代理模式、性能相对较差
- Spring 不能解决所有类型的循环依赖：原型 Bean、构造器注入、@Async 注解的循环依赖
- 事务传播行为的选择需要根据具体场景来确定
- Spring 事务失效的常见场景有很多，需要特别注意
- @Transactional 注解可以加在方法上、类上、接口上，但不能加在方法内部

## 需要跟进的主题

### Spring 核心
- Spring 事务管理的深入理解（传播行为、隔离级别、回滚规则）
- Spring Boot 自动配置原理的深入理解（条件注解、自动配置类）
- Spring Cloud 微服务架构
- MyBatis/Hibernate 持久层框架

## 表现评估

### Spring 核心
- 对 Spring 核心概念有一定了解，但理解不够深入
- 对一些概念的理解有偏差，需要进一步澄清
- 对一些细节不够了解，需要进一步学习
- 对实际应用场景的理解不够深入，需要进一步实践
- 整体掌握程度：中等

## 学习建议

### Spring 核心
- 加强对 Spring 核心概念的理解，特别是 IOC、DI、AOP 的本质
- 加强对 Spring Bean 的生命周期、作用域、循环依赖的理解
- 加强对 Spring 事务管理的理解，特别是传播行为、隔离级别、回滚规则
- 加强对 Spring Boot 自动配置原理的理解，特别是条件注解、自动配置类
- 加强对实际应用场景的理解，特别是如何在实际项目中使用 Spring
- 多做练习，加深对 Spring 核心概念的理解
- 多看源码，了解 Spring 的实现原理
- 多实践，在实际项目中使用 Spring