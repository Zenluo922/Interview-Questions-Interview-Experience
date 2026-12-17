# Spring 重点（背诵版）

> 对应题单「Spring6 / IoC·AOP」一节。用法：**先遮住要点自己口述 1 分钟 → 再对照补漏**，别直接读。
> 答案来源：JavaGuide `docs/system-design/framework/spring/spring-knowledge-and-questions-summary.md`（本地已扒）+ 你的 Spring6 跑通代码。
> ⭐ 数 = 实习面试出现频率。你 ch16 事务暂停时说"细节留面试前补"——第四节就是那次补课。

## 一、全局认知 ⭐⭐⭐

**Spring / Spring MVC / Spring Boot 什么关系？**（题单 Boot 第 5 题，答在这）

- **Spring**：全家桶容器，核心是 **IoC**（管理对象）+ **AOP**（增强方法），MVC/事务/Data 都建立在它上面
- **Spring MVC**：Spring 生态里的 **Web 层框架**，基于 Servlet，负责 HTTP 请求的分发与响应
- **Spring Boot**：不是新框架，是 Spring 的**脚手架**——约定优于配置，自动装配 + starter + 内嵌容器，解决 Spring 时代"配置地狱"
- 一句话：Boot 让你**用 Spring 时少写配置**，底层跑的还是 Spring MVC + Spring 容器

## 二、IoC 与 Bean ⭐⭐⭐

**1. IoC 和 DI 的区别？**

- IoC 是**思想**：对象的创建和依赖关系不由程序员控制，交给容器
- DI 是**实现手段**：容器在创建 Bean 时把它需要的依赖**注入**进去
- 好处：解耦（不用 new）、好测试（可注入 mock）、生命周期统一管理

**2. 声明 Bean 的注解？@Component 和 @Bean 的区别？**

- 声明：`@Component`（通用）+ 三个语义化衍生：`@Service` / `@Repository` / `@Controller`
- `@Component`：**加在类上**，类扫描时注册（你自己写的类用它）
- `@Bean`：**加在方法上**，方法返回值注册为 Bean（第三方库的类你改不了源码，只能在配置类里手动 new）
- 追问「@Configuration 类里 @Bean 方法互相调用为什么不是 new 新对象？」→ CGLIB 代理了配置类，容器里拿

**3. @Autowired vs @Resource？**

| | @Autowired | @Resource |
|--|-----------|-----------|
| 来源 | Spring 提供 | JDK 标准（JSR-250） |
| 默认注入方式 | **按类型**，多个候选再按字段名 | **按名称**，找不到再按类型 |
| 配合 | `@Qualifier` 指定名字 | 自带 `name` 属性 |

**4. 构造器注入 vs 字段注入？**

- 字段注入写法最省事，但：不能 final、脱离容器没法用（NPE）、隐藏依赖过多
- **构造器注入**（官方推荐，Lombok `@RequiredArgsConstructor` 一行搞定）：依赖不可变、强依赖启动就暴露、好单测
- 追问「循环依赖为什么构造器注入解决不了？」→ 见第六节

**5. Bean 作用域？Bean 线程安全吗？**

- 作用域：**singleton**（默认）/ **prototype** / request / session / application / websocket（后四个 Web 环境才有）
- **singleton Bean 线程不安全**：多个线程共享同一个实例，改它的**有状态成员变量**就会串数据
- 为什么平时没出事：Controller/Service 一般**无状态**（不写可变成员变量），只调方法
- 答法：不安全但有解法——别在有状态 Bean 里放可变成员 / 作用域改 prototype / 用 ThreadLocal

**6. Bean 的生命周期？**（⭐⭐⭐，必能讲）

> 实例化 → 属性填充 → 初始化 → 销毁，四阶段，中间穿插 Aware 和 BeanPostProcessor

1. **实例化**：反射调构造器，创建出半成品对象
2. **属性填充**：@Autowired / @Resource 依赖注入
3. **Aware 回调**：BeanNameAware、ApplicationContextAware 等，把容器组件塞给 Bean
4. **初始化前** → `BeanPostProcessor.postProcessBeforeInitialization`
5. **初始化**：@PostConstruct → InitializingBean#afterPropertiesSet → init-method（按此顺序）
6. **初始化后** → `BeanPostProcessor.postProcessAfterInitialization`，**AOP 代理对象就在这一步生成**（这是第三级缓存的伏笔）
7. 单例 Bean 放入单例池随容器存活；容器关闭时销毁：@PreDestroy → DisposableBean#destroy → destroy-method

**追问链**：`BeanPostProcessor 和 BeanFactoryPostProcessor 区别？` → 前者作用于 **Bean 实例**（初始化前后），后者作用于 **Bean 定义**（实例化前，占位符解析就在这）。

## 三、AOP ⭐⭐⭐

**1. 什么是 AOP？解决什么问题？**

- 把**日志、事务、权限**这类横切逻辑从业务代码里抽出来，动态织入目标方法
- 代码里没写事务，@Transactional 却生效——这就是 AOP 织入的

**2. JDK 动态代理 vs CGLIB？**（必能白板讲）

| | JDK 动态代理 | CGLIB |
|--|-------------|-------|
| 原理 | **实现接口**，反射生成 $Proxy | **继承目标类**，字节码生成子类 |
| 要求 | 目标必须有接口 | 类和方法不能是 final |
| 核心 API | Proxy + InvocationHandler | Enhancer + MethodInterceptor |

- Spring 默认策略：**有接口用 JDK，没接口用 CGLIB**；Spring Boot 2.x 起**默认全用 CGLIB**（`proxy-target-class=true`）
- 追问「Spring AOP 和 AspectJ 区别？」→ Spring AOP 是**运行时动态代理**，只能代理 Spring Bean；AspectJ 是**编译期/类加载期静态织入**，功能强（字段级、构造器级切入），Spring 只借了它的注解风格

**3. 通知类型与执行顺序？**

- @Around > @Before > 方法本体 > @AfterReturning / @AfterThrowing > @After（finally）
- @Around 环绕最强：能改参数、改返回值、决定调不调 `proceed()`
- 多个切面排序：@Order(n) 数字越小优先级越高

## 四、事务 ⭐⭐⭐（你 ch16 的补课）

**1. Spring 事务怎么实现的？**

- 声明式 @Transactional，底层 **AOP**：代理对象在方法前开事务（getConnection + setAutoCommit(false)），正常提交、异常回滚
- 编程式：TransactionTemplate（一般不说用）

**2. 传播行为 7 种，重点记 3 个**（其余知道名字）

| 传播行为 | 行为 | 场景 |
|----------|------|------|
| **REQUIRED**（默认） | 有事务就加入，没有就新建 | 绝大多数业务 |
| **REQUIRES_NEW** | 挂起当前事务，**另开独立新事务** | 记日志/发通知：主业务回滚，它也要成功落库 |
| **NESTED** | 嵌套事务（savepoint），子回滚不影响外层，外层回滚全滚 | 部分失败可容忍的场景 |

- 其余：SUPPORTS / NOT_SUPPORTED / MANDATORY / NEVER，能念出名字即可

**3. 事务失效的 8 大场景？**（实习高频，结合"为什么"记）

1. **方法不是 public**——代理拦截不到
2. **同类自调用**（this.method()）——绕过了代理对象，this 不是代理 ⭐最常考
3. **异常被 try-catch 吞了**——事务感知不到异常，不回滚
4. **抛 checked 异常**——默认只回滚 RuntimeException 和 Error，要 `@Transactional(rollbackFor = Exception.class)`
5. 类**没被 Spring 管理**（忘了 @Service）
6. **多线程**：事务信息存 ThreadLocal，子线程拿不到
7. 传播行为配错（如 NOT_SUPPORTED）
8. 数据库引擎不支持事务（MyISAM）

**追问链**：「自调用失效怎么解决？」→ 注入自己（代理对象）/ AopContext.currentProxy() / 拆到另一个类。「rollbackFor 为什么默认不回滚 checked？」→ 设计者认为 checked 是业务可预期的，调用方应自己处理。

## 五、常用设计模式（Spring 里的）⭐⭐

- **工厂**：BeanFactory / ApplicationContext
- **单例**：默认作用域 Bean（容器级单例，不是饿汉式那种写法）
- **代理**：AOP 核心
- **模板方法**：JdbcTemplate、RedisTemplate（骨架固定，变化部分回调）
- **观察者**：ApplicationEvent / @EventListener
- **适配器**：SpringMVC 的 HandlerAdapter
- **策略**：Resource 加载多种前缀策略
- 答题技巧：别背全，挑 4~5 个能讲出"在 Spring 哪个地方用的"即可

## 六、循环依赖 ⭐⭐⭐

**1. 什么是循环依赖？什么情况能解？**

- A 依赖 B，B 又依赖 A，创建 A 时要 B、创建 B 时又要 A → 死循环
- **能解**：单例 + 字段/setter 注入
- **不能解**：构造器注入（对象还没出生就要依赖）、prototype（容器不缓存）

**2. 三级缓存各自存什么？**

| 缓存 | 字段 | 存的东西 |
|------|------|----------|
| 一级 | singletonObjects | **成品** Bean |
| 二级 | earlySingletonObjects | **半成品**（已实例化未注入属性）提前曝光的引用 |
| 三级 | singletonFactories | **ObjectFactory 工厂**，能生产早期引用 |

**流程**：A 实例化 → 把工厂放三级缓存 → A 填充属性发现要 B → B 实例化 → B 填充属性要 A → 从三级缓存拿到 A 的工厂 → **调用工厂得到 A 的早期引用**（如果有 AOP，这一步提前生成代理）→ 放二级缓存、删三级 → B 完成，放一级 → A 继续完成

**3. 为什么要三级而不是二级？**（追问必到）

- 关键在 **AOP**：代理应该在**初始化后**才生成，但循环依赖逼着提前曝光引用
- 三级缓存放的是**工厂**——只有真的被别人循环依赖到了，工厂才被调用去生成代理，并保证**只生成一次**（不破坏正常生命周期）；没有循环依赖时永远不会提前创建代理
- 一句话答案：**二级缓存就得在每个 Bean 实例化后立刻判 AOP 建代理，三级缓存把"要不要提前代理"延迟到真正被需要时**

**4. @Lazy 能解吗？**

- 能，但只对**注入点**生效：注入的是代理，第一次真正使用时才创建目标，绕开了死循环；构造器循环依赖 @Lazy 也能破
- Spring Boot 2.6+ **默认禁止循环依赖**（`spring.main.allow-circular-references=false`），报错让你改设计——面试说这句是加分项

## 七、SpringMVC 执行流程 ⭐⭐⭐

→ 你已用 `SpringMVC/README.md` 第二节口述过，这里只留骨架防遗忘：

请求 → DispatcherServlet → **HandlerMapping**（找 Handler + 拦截器链）→ **HandlerAdapter**（适配执行，参数解析/消息转换都在这）→ Controller → 返回值 → **视图解析/直接写 JSON**（前后端分离走 @ResponseBody + Jackson）→ 响应

核心组件记四个：DispatcherServlet（前端控制器）、HandlerMapping、HandlerAdapter、ViewResolver；前后端分离场景 ViewResolver 名存实亡，说清楚是加分点。

---

**对照自测**：合上文件，把每题口述 1 分钟。讲不出的题号记到 `面试题单.md` 对应节，第二天早上先复述昨天的。
