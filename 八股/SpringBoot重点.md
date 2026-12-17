# Spring Boot 重点（背诵版）

> 对应题单「Spring Boot」一节。你 Boot 3.3.x + JDK17，项目（黑马点评）也是 Boot 3.3.5——**所有回答按 Boot 3 口径**，被问老版本差异反而能反杀。
> 答案来源：JavaGuide `docs/system-design/framework/spring/spring-boot-auto-assembly-principles.md`（免费篇）+ 你的 Boot3 学习笔记；JavaGuide 的 Boot 问答汇总篇是付费星球内容，别找。

## 一、自动配置原理 ⭐⭐⭐（本模块唯一必背到能画图的题）

**一句话版**：Spring Boot 启动时，把依赖 jar 包里准备好的**配置类清单**读出来，经过**条件注解过滤**，符合条件的注册成 Bean——所以你只加了依赖没写配置，功能就自动生效了。

**展开（四步，白板可画）**：

1. **@SpringBootApplication 拆开是三个注解**：
   - `@SpringBootConfiguration` → 本质是 @Configuration，标识这是个配置类
   - `@ComponentScan` → 扫**自己包**下的组件（所以启动类要放根包）
   - `@EnableAutoConfiguration` → **自动配置的开关，核心在这**
2. **@EnableAutoConfiguration** = @AutoConfigurationPackage + `@Import(AutoConfigurationImportSelector)`
3. **AutoConfigurationImportSelector 干的事**：去读各 jar 包里的
   `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件
   （Boot 2.7 之前是 `META-INF/spring.factories`，**面试报 Boot 3 口径后补一句这个演变是加分项**）——拿到上百个自动配置类的全限定名
4. **条件注解过滤**：列表里的类不全都生效，逐一检查注解：
   - `@ConditionalOnClass`：类路径有这个类才生效（引了依赖才触发）
   - `@ConditionalOnMissingBean`：**用户没自己配才生效**（用户配置优先的原理）
   - `@ConditionalOnProperty`：配置文件里开关打开才生效

**追问链**：
- 「怎么证明自动配置生效了？」→ 配置类上加断点 / `--debug` 启动看 ConditionEvaluationReport
- 「引了依赖但没生效的可能原因？」→ 条件注解不满足（如缺另一个依赖、开关没开）
- 「底层机制是什么？」→ **SPI 思想**：约定文件路径 + ImportSelector 批量导入，和 Java SPI / Dubbo SPI 一个思路

## 二、Starter ⭐⭐⭐

**是什么**：一组**依赖聚合 + 自动配置**的打包。如 `spring-boot-starter-web` = spring-webmvc + jackson + 内嵌 tomcat + 一个 web 自动配置类。

**解决了什么**：没有 starter 时，你要自己找齐 5 个依赖、对版本、写一堆 @Bean 配置；有了 starter，**一个依赖 = 能跑的功能集**，版本兼容 Boot 的 BOM（dependency-management）统一管。

**追问链**：
- 「怎么自定义 starter？」→ 写 XxxAutoConfiguration + 条件注解，注册到 `AutoConfiguration.imports`，打成 jar 给别人依赖。**命名规范**：官方 `spring-boot-starter-xxx`，第三方 `xxx-spring-boot-starter`（如 mybatis-spring-boot-starter）
- 「starter 和普通依赖的区别？」→ 普通依赖只给类，starter 还**带自动配置**把类装配好
- 「你的项目里用过哪个三方 starter？」→ 你 hmdp 的 mybatis-plus-boot-starter、（AI 模块上线后）spring-ai starter——**把八股接到自己项目上，这题就赢了**

## 三、内嵌 Tomcat ⭐⭐

**怎么回事**：starter-web 带入 `tomcat-embed-core`；自动配置类 `ServletWebServerFactoryAutoConfiguration` 按条件（classpath 有没有对应类）注入 **TomcatServletWebServerFactory**，容器 refresh 的 onRefresh 阶段创建并启动 Tomcat——应用起来，服务就在 8080 监听了。想换容器：排除 tomcat 依赖、加 jetty/undertow 即可（工厂是条件装配的，自动切换）。

**为什么不用外置容器**：

- 外置：先装 Tomcat → 部署 war → 改配置要动服务器
- 内嵌：**应用自包含**，`java -jar` 一条命令起服务，容器版本随项目走，云原生/容器化友好
- 追问「打的是什么包？」→ **fat jar**（依赖都打进一个 jar），Boot 自定义类加载器 LaunchedURLClassLoader 从 `BOOT-INF/lib` 加载——为什么普通 jar 不行、为什么 fat jar 里的依赖 jar 不能被别的项目引用，知道到这层就够

## 四、配置文件 ⭐⭐

**优先级（高 → 低）**，背这个顺序：

```
命令行参数 > java系统属性 > OS环境变量 > application-{profile}.yml > application.yml > 默认属性
```

- 同名同位置时 **properties > yml > yaml**
- profile 激活方式：`spring.profiles.active`；多环境各写一份 dev/test/prod，打包时指定
- 追问「配置怎么注入？」→ @Value（单个）/ @ConfigurationProperties（**前缀批量绑定 + 类型安全**，推荐；配合 `@EnableConfigurationProperties` 或 @Component）
- 加分：Boot 3.4+ / Spring Boot 新版在推 `application.yaml` 的结构化与配置元数据提示，说「我用 yml 因为层级清晰、能配提示」即可，别背版本细节

## 五、启动流程 ⭐⭐（了解即可，能讲个大概）

1. `SpringApplication.run()` → 推断应用类型（Servlet/Reactive）、加载 spring.factories 里的初始化器和监听器
2. **准备 Environment**（读配置）
3. **创建 ApplicationContext**（容器）
4. prepareContext：把主类注册成 Bean
5. **refreshContext**：容器刷新——**内嵌 Tomcat 在这启动、自动配置在这生效**
6. 回调 Runner（ApplicationRunner / CommandLineRunner）

一句话总结版：「run 方法 = 环境 → 容器 → refresh（自动装配 + 起内嵌容器） → Runner 回调」。

## 六、Boot 2 → Boot 3 的关键差异 ⭐（你项目就是 Boot 3，主动说）

- **javax → jakarta** 命名空间（JavaEE 移交 Eclipse 后的 Jakarta EE 9+）
- **JDK 17 基线**（Boot 3 要求最低 17，你是 17）
- 官方 AOT/GraalVM 原生镜像支持（Spring Native → 正式化）
- 可观测性升级（Micrometer Observation 统一指标/日志/链路）
- 面试场景：面试官项目多是 Boot 2，你主动补「**我用的是 Boot 3.3，主要差异是 jakarta 包名和 JDK17**，开发上没踩大坑，就是老教程的 javax 导包要改」——展示你在用新版本且有迁移实战（你真升级过 hmdp）

## 七、其他高频小题 ⭐

- **Actuator**：生产监控端点 /health /metrics /env，配合 Prometheus + Grafana；知道用途即可，实习没真上过生产别吹深了
- **@Configuration 和 @Component 的区别**：@Configuration 类被 CGLIB 代理，**@Bean 方法互相调用不会重复创建**（走容器）；@Component 会。追到这一步说明面试官懂行，答对直接加分
- **devtools 原理**：两个 classloader（重启只重载应用类），一句话即可
- **Spring Boot 不推荐 JSP**：内嵌容器对 JSP 支持差、官方推 Thymeleaf；你走前后端分离 + nginx，直接说「前后端分离架构，后端只出 JSON」

---

**对照自测**：自动配置四步必须脱稿画出来（面试 Boot 就靠这一题撑）；starter 和配置优先级口述 30 秒；第六节主动抛出来的话术练一遍。
