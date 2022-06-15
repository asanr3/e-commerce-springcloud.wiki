# 一些中间件的启动命令（Windows环境）

1. **启动 `ZK` 和 `kafka server` 即可（使用默认配置）**

   ```
   zookeeper启动命令：bin\windows\zookeeper-server-start.bat config\zookeeper.properties
   kafka启动命令：bin\windows\kafka-server-start.bat config\server.properties
   ```

2. **启动 `zipkin`**

   ```
   java -DKAFKA_BOOTSTRAP_SERVERS=127.0.0.1:9092 -jar zipkin-server-2.23.16-exec.jar --STorage_type=mysql --MYSQL_HOST=127.0.0.1 --MYSQL_TCP_PORT=3306 --MYSQL_USER=ROOT --MYSQL_PASS=123456 --MYSQL_DB=asan_zipkin
   ```

3. **启动 `Redis`** 

   ```
   redis启动命令：redis-server     
   登录到redis客户端：redis-cli
   ```

4. **启动 `nacos`**

   ```
   单机模式启动：startup.cmd -m standalone
   集群模式启动：startup.cmd -m 
   ```

5. 启动`RocketMQ`

   ```
   先启动
   start mqnamesrv.cmd
   再启动
   start mqbroker.cmd -n 127.0.0.1:9876
   注：启动过程中如果报了找不到主类的错误，只需将bin目录下的runserver.cmd 和 runbroker.cmd 文件中的
   set "JAVA_OPT=%JAVA_OPT% -Djava.ext.dirs=%BASE_DIR%lib;%JAVA_HOME%\jre\lib\ext"
   set "JAVA_OPT=%JAVA_OPT% -cp %CLASSPATH%"
   改为（加上引号）：
   set "JAVA_OPT=%JAVA_OPT% -Djava.ext.dirs=%BASE_DIR%lib;"%JAVA_HOME%"\jre\lib\ext"
   set "JAVA_OPT=%JAVA_OPT% -cp "%CLASSPATH%""
   ```

6. 启动 `Sentinel`

   ```
   java -Dserver.port=7777 -Dcsp.sentinel.dashboard.server=localhost:7777 -Dproject.name=asan-sentinel-dashboard -jar sentinel-dashboard-1.8.3.jar
   
   # 集成gateway方式启动
   java -Dcsp.sentinel.app.type=1 -Dserver.port=7777 -Dcsp.sentinel.dashboard.server=localhost:7777 -Dproject.name=e-commerce-gateway -jar sentinel-dashboard-1.8.3.jar
   ```

   

#  认识领域驱动设计（`DDD`）

## `DDD`的相关概念

- `DDD`是一种软件架构设计方法，它并不定义软件的开发过程（`DevOps`）

- `DDD`利用面向对象的特性，以业务为核心驱动，而不是传统的数据库（表）驱动开发

  传统的方法是设计库表，然后对库表进行CRUD、if else、for、while、Switch...操作即可

## 从概念上理解什么是领域驱动设计（`DDD`）

### 理解什么是领域

1. 领域是对功能需求的划分；大的领域下面还有许多小的子领域

   ![image-20220108173054263](https://gitee.com/AsanR3/blogImg/raw/master/img/20220108230738.png)

2. 对领域进行建模

   - 分析领域模型，推演实体（库表）、值对象（传输的数据信息）、领域服务（Service）
   - 找出聚合边界（降低服务耦合）
   - 为聚合配备存储仓库（数据持久化）
   - 实践`DDD`，并不断推到和重构

   ![image-20220108173747563](https://gitee.com/AsanR3/blogImg/raw/master/img/20220108230809.png)

# 电商工程配置与微服务启动前置依赖

## 电商 工程逻辑架构图

![image-20220220161920079](https://gitee.com/AsanR3/blogImg/raw/master/img/20220220161920.png)

## 电商工程微服务功能交互图

![image-20220220162429002](https://gitee.com/AsanR3/blogImg/raw/master/img/20220220162429.png)

## 电商工程配置

- 工程参数配置：`bootstrap.yml`、`application.yml`等等
- 日志配置：`logback.xml`
- 网关路由配置：`route-all.json`（准备工作）
- 限流规则（需要根据业务需要、实际的场景去设定，不一定是需要的）
- （微服务、工具）数据库、数据表，及其预置数据
- 编译打包电商工程（每一个微服务模块都会独立的`springboot`工程）

## 微服务启动前置依赖

- 数据存储服务：`MySQL`、`Redis`
- 消息队列：`kafka`、`rocketMQ` 等等（选择任意一个就可以，建议不要多选）
- 分布式日志追踪 `dashboard`：`zipkin server`
- 服务注册、发现中心：`nacos server`
- 限流规则管理 `dashboard`：`sentinel server`
- 分布式事务解决方案：`seata server`

# 电商工程业务解读和微服务模块拆分思想

## 电商工程业务解读

- Tips：学习领域知识最好的方式就是参考和借鉴

  ![image-20220108174937857](https://gitee.com/AsanR3/blogImg/raw/master/img/20220108230813.png)

## 微服务模块拆分

### 工程入口及用户鉴权服务

- 网关是微服务架构的唯一入口

  ![image-20220108175403590](https://gitee.com/AsanR3/blogImg/raw/master/img/20220108230821.png)

### 电商功能微服务

- 四大功能微服务模块：账户、商品、订单、物流

  只有订单服务才会依赖其他服务，其他三个服务则是相对独立，没有依赖关系 

  ![image-20220108175531956](https://gitee.com/AsanR3/blogImg/raw/master/img/20220108230825.png)

- 整体目录

  ```
  ├─e-commerce-springcloud
  │  ├─e-commerce-admin  --监控中心服务
  │  ├─e-commerce-alibaba-nacos-client  --功能验证服务（和整个系统无关，作为一些功能的验证作用）
  │  ├─e-commerce-authority-center --授权中心服务
  │  ├─e-commerce-common --整个系统的公共模块
  │  ├─e-commerce-gateway --网关服务
  │  ├─e-commerce-hystrix-dashboard --hystrix熔断降级服务
  │  ├─e-commerce-mvc-config --整个系统的公共配置模块
  │  ├─e-commerce-sentinel-client --限流服务
  │  ├─e-commerce-service --功能微服务父目录
  │  │  ├─e-commerce-account-service --用户账户微服务（提供查看、创建用户地址功能，查看当前用户余额、扣减余额功能）
  │  │  ├─e-commerce-goods-service --商品微服务（提供商品入库、查看商品详情信息、简单商品信息、扣减商品库存功能）
  │  │  ├─e-commerce-logistics-service --物流微服务（提供订阅监听订单微服务发送的物流消息并入库功能）
  │  │  ├─e-commerce-order-service --订单微服务（提供创建订单、查询订单信息功能）
  │  │  ├─e-commerce-service-config --功能微服务公共配置模块
  │  │  └─e-commerce-service-sdk --功能微服务的SDK模块（微服务之间传递的实体对象）
  │  └─e-commerce-stream-client --SpringCloud Stream 消息驱动微服务（主要是将物流消息推送给物流服务）
  ```

  

# `Alibaba Nacos`：服务注册与配置中心

## `Alibaba Nacos` 基本架构解读

- **服务:**指的是一个或一组软件功能，例如：特定信息的检索或一组操作的执行；目的是不同的客户端可以为不同的目的去重用，如：跨进程的网络调用，`nacos`支持主流的服务生态（`k8s`、`JRPC`、`Dubbo RPC`或`springcloud`的`webservice`等等），我们使用的是`webservice`集成`nacos`
- **配置服务：**我们的工程在运行的过程中需要一些动态的配置信息，例如：服务的元数据、数据库地址等等，此时可以使用`nacos`存储并管理这些信息，对标`springcloud`的`config`
- **名字服务：**实现微服务之间的互通互连（服务注册与发现）

![image-20220109104012608](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109104012.png)

## `Alibaba Nacos` 概念解读

- **服务注册中心：**它是服务，实例以及元数据的数据库；服务注册中心可能会调用服务实例的健康检查`API`来验证它是否能够处理请求
- **服务元数据：**包括服务端点、服务标签、服务版本号、服务实例权重、路由规则、安全策略等描述服务的数据
- **服务提供、消费方：**提供可复用和可调用服务的应用方；会发起对某个服务调用的应用方
- **配置：**在系统开发过程中通常会将一些需要变更的参数、变量等从代码中分离出来独立管理，以独立的配置文件的形式存在

## 部署单机版的`Nacos`

1. **下载及安装`nacos`**
   下载地址：https://nacos.io/zh-cn/docs/quick-start.html

   **安装：**下载完成并解压，进入到`bin`目录下，可以看到有几个启动脚本（`cmd`结尾的就是`Windows`启动的脚本）：

   ![image-20220109111349318](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109111349.png)

   **启动：**打开`cmd`进入到`bin`目录，输入启动命令(standalone代表着单机模式运行，非集群模式):`startup.cmd -m standalone`即可

   **访问可视化界面：**打开浏览器，输入`127.0.0.1/nacos`，默认账号密码都是`nacos`

   到此，单机版的`nacos`就部署完成了。

2. **给`Nacos`配置自定义的`MySQL`持久化**

   - **修改配置：指定`MySQL`地址、用户名、端口号**

     进入到`nacos`下的`conf`目录，打开`application.properties`文件，将以下几个注释放开，并修改成自己`MySQL`的信息即可：

     ![image-20220109112712964](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109112713.png)

   - **创建`nacos`需要的数据库及数据表**

     1. 创建数据库：打开自己的`MySQL`，创建一个名为：`nacos_config`的数据库（因为我们在`nacos`的配置文件中指定的数据库名字为：`nacos_config`）
     2. 创建数据表：直接在建好的`nacos_config`的数据库中运行`nacos`为我们提供的sql文件（`conf`下的`nacos-mysql.sql`）即可

3. **验证是否成功**

   1. 重启`nacos`，可以使用上面的脚本进行关闭或启动
   2. 再次进入可视化界面，点击`命名空间`新建`命名空间`，输入相关信息，创建完成
   3. 打开数据表`tenant_info`，发现已经有一条记录了

   ![image-20220109113604477](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109113604.png)

   ![image-20220109113614984](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109113615.png)

   到此，代表我们配置的`nacos`的`MySQL`持久化已经成功！

## 部署Nacos集群

1. 定义集群部署的ip、端口，即`cluster.conf`文件

   在`nacos`的`conf`目录下，创建一个`cluster.conf`文件，并输入自己电脑的ip和不同的端口号

   ![image-20220109120723411](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109120723.png)

2. 集群必须要使用可以共同访问（例如`MySQL`、`pgSql`等等）到的数据源作为持久化方式（上面的配置文件已经配置）

   将单机版的`nacos`文件复制3份，分别是：`nacos-8848`、`nacos-8858`、`nacos-8868`，然后依次修改`nacos-8858`、`nacos-8868`的`conf`目录下的`application.properties`文件中的端口号为8858和8868

   ![image-20220109120620538](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109120620.png)

3. 启动，集群化的启动没有额外的参数：`./startup.cmd`

   分别启动三个`nacos`实例

4. 验证，打开可视化界面，即可看到刚刚配置的三个节点

   ![image-20220109120839363](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109120839.png)

   到此，集群化nacos部署成功！

#  `Spring Boot Admin` 微服务应用监控

## 认识 Spring Boot Actuator

​	**Actuator Endpoints（端点）**

- Endpoints是Actuator的核心部分，它用来监视应用程序及交互；Spring Boot Actuator 内置了很多Endpoints，并支持扩展

- Spring Boot Actuator 提供的原生端点有三类：

  应用配置类：自动配置信息、Spring Bean信息、`yml`信息、环境信息等等

  度量指标类：主要是运行期间的动态信息，例如堆栈、健康指标、metrics信息等等

  操作控制类：主要是shutdown，用户可以发送一个请求将应用的监控功能关闭

## 搭建 `Spring Boot Admin` 监控服务

**搭建步骤：**

1. 添加 `Spring Boot  Admin Starter` 自动配置依赖

   ```xml
   <!-- 实现对 SpringBoot Admin Server的自动化配置
       包含：1、spring-boot-admin-server:server端
            2、spring-boot-admin-server-ui ：UI界面
            3、spring-boot-admin-server-cloud ：对spring cloud的接入
   -->
   <dependency>
       <groupId>de.codecentric</groupId>
       <artifactId>spring-boot-admin-starter-server</artifactId>
       <version>2.2.0</version>
   </dependency>
   ```

2. 在启动类上添加启动注解：`@EnableAdminServer`

3. 相关配置

   ```yaml
   server:
     port: 7001
     servlet:
       context-path: /e-commerce-admin
   
   spring:
     application:
       name: e-commerce-admin
     cloud:
       nacos:
         discovery:
           enabled: true
           server-addr: 127.0.0.1:8848
           namespace: 5db3a2b9-5774-4283-a4fe-246a145117d1
           metadata:
             management:
               context-path: ${server.servlet.context-path}/actuator
     thymeleaf:
       check-template: false
       check-template-location: false
   
   # 暴露端点
   management:
     endpoints:
       web:
         exposure:
           include: '*'  # 需要开放的端点。默认值只打开 health 和 info 两个端点。通过设置 *, 可以开放所有端点
     endpoint:
       health:
         show-details: always
   
   ```

## 其他服务注册到 `Spring Boot  Admin Server`

被监控和管理的应用（微服务），注册到`Admin Server`的两种方式

- 方式一（`springboot`应用使用到，比较麻烦）：被监控和管理的应用程序，使用 `SpringBoot Admin Client` 库，通过 HTTP调用注册到 `Spring Boot Admin Server` 上
- 方式二：首先，被监控和管理的应用程序，注册到 `Spring Cloud` 集成的注册中心，然后 `Spring Boot Admin Server` 通过注册中心获取到被监控和管理的应用程序

我们的项目是 `Spring Cloud`项目，所以我们使用第二种方式将其他需要被监控的服务注册到 `Spring Boot  Admin Server`上，我们只需要将 `Admin Server` 服务中的元信息配置复制到想要监控的微服务的`nacos`配置中（以）：

![image-20220109164123162](https://gitee.com/AsanR3/blogImg/raw/master/img/20220109164123.png)

##  `Admin Server` 开启登录模式

1. 在`pom`文件中添加登录功能依赖

   ```yaml
   <!-- 开启登录认证功能 -->
   <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-security</artifactId>
   </dependency>
   ```

2. 在yml的配置文件中配置用户名和密码

   <img src="https://gitee.com/AsanR3/blogImg/raw/master/img/20220109170344.png" alt="image-20220109170344708"  />

3. 在`Admin Server`工程代码中添加配置信息，使得其他应用可以正常注册到`Admin Server`上（由于开了登录模式，不配置则不能够正常注册）

   ```java
   /**
    * <h1>配置安全认证, 以便其他的微服务可以注册</h1>
    * 参考 Spring Security 官方文档
    *
    * @author mingkai yun
    * @date 2022/1/9
    */
   @Configuration
   public class SecuritySecureConfig extends WebSecurityConfigurerAdapter {
   
       /**
        * 应用上下文路径
        */
       private final String adminContextPath;
   
       public SecuritySecureConfig(AdminServerProperties adminServerProperties) {
   
           this.adminContextPath = adminServerProperties.getContextPath();
       }
   
       @Override
       protected void configure(HttpSecurity http) throws Exception {
   
           SavedRequestAwareAuthenticationSuccessHandler successHandler =
                   new SavedRequestAwareAuthenticationSuccessHandler();
   
           successHandler.setTargetUrlParameter("redirectTo");
           successHandler.setDefaultTargetUrl(adminContextPath + "/");
   
           http.authorizeRequests()
                   // 1. 配置所有的静态资源和登录页可以公开访问
                   .antMatchers(adminContextPath + "/assets/**").permitAll()
                   .antMatchers(adminContextPath + "/login").permitAll()
                   // 2. 其他请求, 必须要经过认证
                   .anyRequest().authenticated()
                   .and()
                   // 3. 配置登录和登出路径
                   .formLogin().loginPage(adminContextPath + "/login")
                   .successHandler(successHandler)
                   .and()
                   .logout().logoutUrl(adminContextPath + "/logout")
                   .and()
                   // 4. 开启 http basic 支持, 其他的服务模块注册时需要使用
                   .httpBasic()
                   .and()
                   // 5. 开启基于 cookie 的 csrf 保护
                   .csrf()
                   .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                   // 6. 忽略这些路径的 csrf 保护以便其他的模块可以实现注册
                   .ignoringAntMatchers(
                           adminContextPath + "/instances",
                           adminContextPath + "/actuator/**"
                   );
       }
   
   }
   ```

## 自定义告警

​	我们可以将`Admin Server` 监控的情况以邮件或者日志的形式通知或者记录。

1. 邮件通知的方式：

   - 需要在admin server 工程pom文件引入 mail 依赖

     ```xml
     <!-- 实现对 Java Mail 的自动化配置 -->
     <dependency>-->
     	<groupId>org.springframework.boot</groupId>-->
     	<artifactId>spring-boot-starter-mail</artifactId>-->
     </dependency>-->
     ```

   - 在yml配置文件中添加邮箱的相关信息

     ```yaml
     spring:
       application:
         name: e-commerce-admin
       # 添加登录访问权限
       security:
         user:
           name: asan
           password: admin
       cloud:
         nacos:
           discovery:
             enabled: true
             server-addr: 127.0.0.1:8848
             namespace: 5db3a2b9-5774-4283-a4fe-246a145117d1
             # 指定actuator端点的访问路径，因为我们上面配置了服务的前缀 context-path ，所以我们需要将它拼接上，不然路径不对会报错
             metadata:
               management:
                 context-path: ${server.servlet.context-path}/actuator
               user.name: asan
               user.password: admin
       thymeleaf:
         check-template: false
         check-template-location: false
      # --------------------------- 邮箱信息 --------------------------------------------------------------
         # 被监控的应用状态变更为 DOWN、OFFLINE、UNKNOWN 时, 会自动发出告警: 实例的状态、原因、实例地址等信息
         # 需要在 pom.xml 文件中添加 spring-boot-starter-mail 依赖
         # 配置发送告警的邮箱服务器
         # 但是, 这个要能连接上, 否则会报错
         #  mail:
         #    host: asan.qq.com
         #    username: asan@qq.com
         #    password: asan
         #    default-encoding: UTF-8
         # 监控告警通知
     #  boot:
     #    admin:
     #      notify:
     #        mail:
     #          from: ${spring.mail.username}
     #          to: asanr3@163.com
     #          cc: asan@qq.com
     ```

2. 自定义日志记录的方式：

   - 创建一个`AsanNotifier`的类，然后自定义一些想要记录的信息

     ```java
     /**
      * <h1>自定义告警</h1>
      *
      * @author mingkai yun
      * @date 2022/1/9
      */
     @Slf4j
     @Component
     @SuppressWarnings("all")
     public class AsanNotifier extends AbstractEventNotifier {
         protected AsanNotifier(InstanceRepository repository) {
             super(repository);
         }
     
         /**
          * <h2>实现对事件的通知</h2>
          *
          * @param event    实例发生的事件
          * @param instance 实例的具体信息
          * @return {@link Mono}
          */
         @Override
         protected Mono<Void> doNotify(InstanceEvent event, Instance instance) {
     
             return Mono.fromRunnable(() -> {
                 // 判断是否是实例的状态发生变化，如果状态没有发生改变就打印一下实例的信息和实例事件的类型，例如刚启动admin服务，那么它就会发生状态的改变
                 // 启动好了之后，需要注册到nacos上，但是状态没有发生改变，只是发生了注册的行为，所以也被记录下来
                 if (event instanceof InstanceStatusChangedEvent) {
                     log.info("Instance Status Change: [{}], [{}], [{}]",
                             instance.getRegistration().getName(), event.getInstance(),
                             ((InstanceStatusChangedEvent) event).getStatusInfo().getStatus());
                 } else {
                     log.info("Instance Info: [{}], [{}], [{}]",
                             instance.getRegistration().getName(), event.getInstance(),
                             event.getType());
                 }
     
             });
         }
     }
     ```

     

## `Spring Boot Admin` 应用监控总结

### 微服务注册到 `Spring Boot Admin Server` 的实现步骤

1. 添加 Spring Boot Actuator依赖（我们已经在父工程的pom文件中添加）

   ```xml
   <!-- 安全检查、监控的依赖-->
   <dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   ```

2. 暴露 Spring Boot Actuator Endpoints，便于`Admin Server` 采集到

   ```yaml
   # 暴露端点
   management:
     endpoints:
       web:
         exposure:
           include: '*'  # 需要开放的端点。默认值只打开 health 和 info 两个端点。通过设置 *, 可以开放所有端点
     endpoint:
       health:
         show-details: always
   ```

3. 指定actuator端点的访问路径

   ```yaml
   # 因为我们上面配置了服务的前缀 context-path ，所以我们需要将它拼接上，不然路径不对会报错
   metadata:
   	management:
   		context-path: ${server.servlet.context-path}/actuator
   ```

# 授权、鉴权功能设计

## 什么是`JWT`

1. **`JWT`的基本概念**

  `JSON Web Token(JWT)`是一个开放标准，它定义了一种紧凑的、自包含的方式，用于作为`JSON`对象在各方之间安全地传输信息。

2. **那些场景下可以考虑使用`JWT`？**

  用户授权、信息交换

3. **`JWT`的结构及其含义**

   - `JWT`有三个部分组成：Header、Payload、Signature，且用圆点连接 `xxxxxxx.yyyyyyy.zzzzzzz`

   - Header：由两部分（Token类型、加密算法名称）组成，并使用`Base64`编码

     ```json
     {
     	'alg':"HS256",
     	'typ':"JWT"
     }
     ```

   - Payload：KV形式的数据，即你想传递的数据（如果是用在授权的话，就是Token信息）

   - Signature：为了得到签名部分，你必须有编码过的Header、编码过的Payload、一个秘钥，签名算法是Header中指定的那个，然后对他们签名即可

     ```
     如：
     HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload),secret)
     ```

## 授权、鉴权中心微服务功能逻辑架构

![image-20220112194603737](https://gitee.com/AsanR3/blogImg/raw/master/img/20220112194817.png)

**注册：**基础功能，注册账号

**授权：**将用户信息生成`JWT Token`然后返回给客户端（由于客户端与服务端的每次交互都存在，所以`JWT`用户数据不宜过多，且不要把私密信息(如：密码)存在里面）

**鉴权：**负责对客户端传递的`JWT`实现鉴权，鉴别用户身份

**为什么要把鉴权单独提取出来？**

**原因1：**`JWT`的本质是经过算法计算得出的加密字符串，而且可以通过反向算法解析得到原来的字符串，所以它不强依赖于某个框架，那么我们就可以认为`JWT`的鉴权部分它其实就是一个Java文件，所以可以将它单独提取出来。

**原因2：**我们的电商系统包含多个微服务，且每个微服务都需要鉴权功能来获取用户信息，所以这个功能应该是某个地方单独提供的，为了**高性能**的解决这个鉴权的问题，把鉴权功能单独提取出来

**为什么放在鉴权、授权中心就做不到高性能鉴权呢？**

因为微服务之间的调用会走HTTP请求，而引入一个工具类`common util`只是Java本地的一个动作，性能提升是非常明显的。

## 授权、鉴权微服务总结

### 对比基于`Token`与基于服务器的身份认证

**基于服务器的身份认证**

- 最传统的做法，客户端存储`Cookie`（一般是`Session i`d）服务器存储`Session`

- `Session` 是每次用户认证通过以后，服务器需要创建一条记录保存用户信息，通常是在内存中，随着认证通过的用户越来越多，服务器在这里的开销就会越来越大

- 在不同域名之前切换时，请求可能会被禁止；即跨域问题

  ![image-20220113161745650](https://gitee.com/AsanR3/blogImg/raw/master/img/20220113161746.png)

**基于`Token（JWT）`的身份认证**

- `JWT` 与 `Session` 的差异相同点是，他们都是存储用户信息；然而，`Session` 是在服务器端的，而 `JWT`是在客户端的

- `JWT` 方式将用户状态分散到了客户端中，可以明显减轻服务端的内存压力

  ![image-20220113162243726](https://gitee.com/AsanR3/blogImg/raw/master/img/20220113162243.png)

**两者优缺点的对比**

- 解析方法：`JWT`使用算法直接解析得到用户信息；`Session` 需要额外的数据映射，实现匹配
- 管理方法：`JWT`只有过期时间的限制；`Session`数据保存在服务器，可控性更强
- 跨平台：`JWT`就是一段字符串，可以任意传播；`Session`跨平台需要有统一的解析平台，较为繁琐
- 时效性：`JWT`一旦生成，独立存在，很难做特殊控制；`Session`时效性完全由服务端的逻辑说了算

**Tips**：各自都有优缺点，都是登录、授权的解决方案

**工程代码总结**

在授权、鉴权微服务工程中，我们只是实现了获取`token`和注册并返回`token`的功能，而真正鉴权的实现则是放在`common`工程里，因为要实现**解耦**和**高性能**

# `Spring Cloud Gateway` 微服务网关

## 认识`Spring Cloud Gateway`

**核心概念**

- `Spring Cloud Gateway` 是 `Spring` 官方最新推出的一款基于 `Spring Framework 5`，`Project Reactor` 和 `Spring Boot 2` 之上开发的网关

- 它与第一代网关 `Zuul` 不同的是：`gateway` 是异步非阻塞的（`netty + webflux`实现）；`zuul`是同步阻塞请求的

- `gateway` 三大组成部分（断言和过滤器其实都是路由的组成部分或者说是路由的一些条件）

  ![image-20220113181436220](https://gitee.com/AsanR3/blogImg/raw/master/img/20220113181436.png)

**`Spring Cloud Gateway`的工作模型**

- 请求发送到网关，经由分发器将请求匹配到相应的 Handler Mapping

- 请求和处理器之间有一个映射，路由到网关处理程序，即 Web Handler

- 执行特定的请求过滤器链

- 最终到达代理的微服务

  ![image-20220113181934271](https://gitee.com/AsanR3/blogImg/raw/master/img/20220113181934.png)

## 集成 `Alibaba Nacos` 实现动态路由配置

### 静态路由配置与动态路由配置

1. **静态路由配置**

   - 静态路由配置写在配置文件中（yml 或者 properties 文件中），端点是：spring.cloud.gateway

     ![image-20220114100709981](https://gitee.com/AsanR3/blogImg/raw/master/img/20220114101102.png)

   - 缺点非常明显，每次改动都需要网关模块重新部署

2. **动态路由配置**

   - 路由信息在 Alibaba Nacos 中维护，可以实现动态变更

     ![image-20220114104303115](https://gitee.com/AsanR3/blogImg/raw/master/img/20220114104303.png)

## `Spring Cloud Gateway Filter`

1. **`Spring Cloud Gateway Filter` 相关概念**

   - `Spring Cloud Gateway` 基于过滤器实现，同 `Zuul` 类似，有 `pre` 和 `post` 两种方式的 `filter`，分别处理**前置逻辑**和**后置逻辑**

   - 客户端的请求先经过 `pre` 类型的 `filter`，然后将请求转发到具体的业务服务，收到业务服务的响应之后，再经过post类型的filter处理，最后返回响应到客户端

   - `Filter` 一共有两大类：全局过滤器和局部过滤器

2. **`Spring Cloud Gateway Filter` 的执行流程**

   - 过滤器有优先级之分，`Order`越大，优先级越低，越晚被执行

   - 全局过滤器所有的请求都会执行

   - 局部过滤器只有配置的请求才会执行

![image-20220114110509872](https://gitee.com/AsanR3/blogImg/raw/master/img/20220114110509.png)

3. **局部过滤器的实现步骤（以校验 `Http` 请求头的 `token` 为例）**

   1. 实现`GatewayFilter`和`Ordered`，然后实现里面相应的方法

      ```java
      /**
       * <h1>HTTP 请求头部携带 Token 验证过滤器</h1>
       *
       * @author mingkai yun
       * @date 2022/1/14
       */
      public class HeaderTokenGatewayFilter implements GatewayFilter, Ordered {
      
          @Override
          public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
      
              // 从 HTTP Header 中寻找 key 为 token, value 为 asan 的键值对
              String name = exchange.getRequest().getHeaders().getFirst("token");
              if ("asan".equals(name)) {
                  return chain.filter(exchange);
              }
      
              // 标记此次请求没有权限, 并结束这次请求
              exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
              return exchange.getResponse().setComplete();
          }
      
          @Override
          public int getOrder() {
              //  设置Order，将最高优先级 +2，使其不是最高优先级
              return HIGHEST_PRECEDENCE + 2;
          }
      }
      ```

   2. 加入到过滤器工厂里面，并将工厂注册到 `Spring` 容器中

      ```java
      /**
       * <h1>请求头部携带 Token 验证过滤器 工厂类</h1>
       * @author mingkai yun
       * @date 2022/1/14
       */
      @Component
      public class HeaderTokenGatewayFilterFactory extends AbstractGatewayFilterFactory<Object> {
      
          @Override
          public GatewayFilter apply(Object config) {
              return new HeaderTokenGatewayFilter();
          }
      }
      ```

   3. 在配置文件（`Nacos`）中配置（`filters`部分，全局不需要加，局部过滤器就要加），如果不配置，那么当前过滤器的规则不被启用

      ```json
      [
        {
          "id": "e-commerce-nacos-client-asan",
          "predicates": [
            {
              "args": {
                "pattern": "/asan/ecommerce-nacos-client/**"
              },
              "name": "Path"
            }
          ],
          "uri": "lb://e-commerce-nacos-client",
          "filters": [
            {
              "name": "HeaderToken"
            },
            {
              "name": "StripPrefix",
              "args": {
                "parts": "1"
              }
            }
          ]
        
        }
      ]
      ```

## `Spring Cloud Gateway` 网关总结

1. **`Spring Cloud Gateway` 在工程中的位置**

   - Spring Cloud Gateway是工程的【最前端】
   - 网关是微服务工程架构的唯一入口（客户端）
   - Gateway 提供了统一的路由方式，基于 Filter链的方式提供了网关的基本功能

   ![image-20220114194736287](https://gitee.com/AsanR3/blogImg/raw/master/img/20220114194736.png)

2. **`Spring Cloud Gateway`（官方推荐使用）和 `Zuul`的区别**

   - `Zuul` 1.x 是一个基于阻塞 I/O 的`API Gateway`

     基于 `Servlet2.5`使用阻塞架构，不支持任何长连接

     `Zuul`的设计模式与`Nginx`很像，每次I/O操作都是从工作线程中选择一个执行，请求线程被阻塞到工作线程完成

   - `Spring Cloud Gateway` 建立在 `Spring5`、 `Project Reactor` 和 `SpringBoot2`之上，使用非阻塞`API`

     `Spring Cloud Gateway` 支持 `WebSocket`，并且与 `Spring` 紧密集成拥有更好的开发体验

3. **`Spring Cloud Gateway` 三大核心概念**

   - Route（路由）：是构建网关的基本模块，由ID、URI、一系列的断言和过滤器组成
   - Predicate（断言）：可以匹配 HTTP 请求中所有的内容（请求头、参数等等），请求与断言相匹配则通过当前断言
   - Filter（过滤器）：包括全局和局部过滤器，可以在请求被路由前后对请求进行更改

   ![image-20220114200000110](https://gitee.com/AsanR3/blogImg/raw/master/img/20220114200000.png)

4. **Spring Cloud Gateway 过滤器**

   **全局过滤器和局部过滤器**

   - 全局过滤器作用于所有的路由，不需要单独配置，通常用来实现统一化处理的业务需求
   - 局部过滤器实现并生效的三个步骤
     1. 需要实现 `Gatewat Filter`，`Ordered`，实现相关的方法
     2. 加入到过滤器工厂，并且将工厂注册到 `Spring` 容器中
     3. 在配置文件中进行配置，如果不配置则不启用此过滤器规则（路由规则）

5. **Spring Cloud Gateway 路由的配置**

   **常见的三种配置方式**

   - 在代码中注入 RouteLocator Bean，并手工编写配置路由定义
   - 在 application.yml、bootstrap.yml等配置文件中配置 spring.cloud.gateway
   - 通过配置中心（Nacos）实现动态路由配置

# `Spring Cloud Sleuth + Zipkin` 实现分布式日志追踪

## `Spring Cloud Sleuth` 

### `Spring Cloud Sleuth` 基础概念

- `Spring Cloud Sleuth` 实现的功能是：它会自动为当前应用构建起各**通信信道**的跟踪机制

  通信信道是指：

  1. 通过诸如 `RabbitMQ`、`Kafka`(或者其他任何 `Spring Cloud Stream` 绑定器实现的消息中间件) 传递的请求
  2. 通过`Zuul`、`Gateway` 代理传递的请求
  3. 通过 `RestTemplate` 发起的请求

  ![image-20220116160240790](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116160242.png)

### `Spring Cloud Sleuth` 跟踪实现原理

- 为了实现请求跟踪：当请求发送到分布式系统的入口端点时，只需要服务跟踪框架为该请求创建一个唯一的跟踪标识：`Trace ID`

- 为了统计各处理单元的时间延迟，当请求到达各个服务组件时，或是处理逻辑到达某个状态时，也通过一个唯一标识来标记它的开始、具体过程以及结束：`Span ID`

  如：要计算`Service B` 到`Service D`所用的时间：`Span ID A11`所记录的时间 减去 `Span ID A1`所记录的时间

![image-20220116160852269](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116160852.png)

## `Zipkin`

### `Zipkin`的基础概念

- `Zipkin` 解决微服务架构中的延迟问题，包括数据的收集、存储、查找和展现

- `Zipkin` 有四大核心组件构成

  1. `Collector`：收集器组件
  2. `Storage`：存储组件
  3. `API`：`RESTFul API`，提供外部访问接口
  4. `UI`：`Web UI`，提供可视化查询页面

  ![image-20220116161901606](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116161901.png)

## 搭建 `Zipkin Server` 实现对跟踪信息的收集

### **搭建 `Zipkin Server` 的步骤**

- Tips：Spring Cloud Finchley 版本（包含）之后，官方不建议自己搭建 Zipkin-Server，官方提供好了已经打包好的jar文件，直接下载启动即可

**配置 `Zipkin Server`**

- 为什么需要对Zipkin Server 做自定义配置？

  1. 默认情况下，`Zipkin Server` 将追踪信息存储在内存中（`JVM`），重启会丢失
  2. `Zipkin Server` 默认使用 `HTTP` 方式上报跟踪数据，性能较差

- `Zipkin Server` 配置`MySQL`跟踪数据持久化

  1. `MySQL`中添加数据表

     ```
     在github上下载：
     https://github.com/openzipkin/zipkin/blob/master/zipkin-storage/mysql-v1/src/main/resources/mysql.sql
     ```

  2. `Zipkin Server` 启动指定`MySQL`路径

     ```
     在 zipkin jar包路径下 通过命令启动
     java -jar zipkin-server-2.23.16-exec.jar --STorage_type=mysql --MYSQL_HOST=127.0.0.1 --MYSQL_TCP_PORT=3306 --MYSQL_USER=ROOT --MYSQL_PASS=123456 --MYSQL_DB=asan_zipkin
     ```

### **`Spring Cloud Sleuth` 整合 `Zipkin` 的步骤**

- 简单的两个步骤（`zipkin server` 使用 `MySQL` 实现跟踪数据持久化）

  1. `pom`文件中添加依赖

  ```xml
    <!-- zipkin = spring-cloud-starter-sleuth + spring-cloud-sleuth-zipkin-->
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-zipkin</artifactId>
  </dependency>
  ```

  2. `bootstrap` 中增加 `zipkin`的配置

### **配和`kafka`配置跟踪数据传输**

- 下载`kafka`

- 解压、启动 `ZK` 和 `kafka server` 即可（使用默认配置）

  ```
  zookeeper启动命令：bin\windows\zookeeper-server-start.bat config\zookeeper.properties
  kafka启动命令：bin\windows\kafka-server-start.bat config\server.properties
  ```

- 启动 `zipkin`

  ```
  java -DKAFKA_BOOTSTRAP_SERVERS=127.0.0.1:9092 -jar zipkin-server-2.23.16-exec.jar --STorage_type=mysql --MYSQL_HOST=127.0.0.1 --MYSQL_TCP_PORT=3306 --MYSQL_USER=ROOT --MYSQL_PASS=123456 --MYSQL_DB=asan_zipkin
  ```

### 基本的整合已经完成，查看效果

打开zipkin的UI页面：http://127.0.0.1:9411/

通过serviceName可以查看相关的链路信息：

![image-20220116183600012](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116183600.png)

![image-20220116183637430](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116183637.png)

点击依赖（可以选择时间段），可以看到整个请求过程

![image-20220116183911463](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116183911.png)

## `Spring Cloud Sleuth` 设置采样率、抽样收集策略

### `Spring Cloud Sleuth`采样收集

- 收集跟踪信息是一把双刃剑，需要做好权衡

  1. 收集的跟踪信息越多，越能反映出系统的实际运行情况
  2. 高并发场景下，大量的请求调用会产生海量的跟踪日志信息，性能开销太大

  ![image-20220116185032736](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116185032.png)

- 可以自由选择 `zipkin brave` 自带的两个抽样策略

  1. `ProbabilityBasedSampler` **采样率策略**
     - 默认使用的策略，以请求百分比的方式配置和收集跟踪信息：它的**默认值为0.1**，代表收集10%的请求跟踪信息
     - `spring.sleuth.sampler.probability=0.5`
  2. RateLimitingSampler **抽样策略（优先级更高）**
     - 限速采集，也就是说它可以用来限制每秒追踪的最大数量
     - `spring.sleuth.sampler.rate=10`

### 设置采样率的两种方式（代码和配置文件）

1. 配置文件：

   ![image-20220116185734450](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116185734.png)

   

2. 代码：

   ![image-20220116185748315](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116185748.png)

## `Spring Cloud Sleuth + Zipkin` 实现分布式日志追踪总结

### `Spring Cloud Sleuth + Zipkin` 逻辑架构

- 跟踪、收集所涉及到的三个组件（模块）

  `Sleuth`、`Zipkin`、`Brave`

- 三个组件之间的关系

  1. `Brave` 是一个 `tracer` 库，提供的是 `tracer` 接口
  2. `Sleuth` 采用了 `Brave` 最为 `tracer` 库
  3. `Sleuth`  可以不使用 `Zipkin`

**逻辑架构图**

![image-20220116190857292](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116190857.png)

### `Brave` 解读

1. **`Brave`的两个最基本、也是最核心的概念**

   - `trace`：以看作是一个逻辑执行过程中的整个链条
   - `span`：是 `trace` 跟踪的基本单位

   ![image-20220116191150907](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116191151.png)

2. **Brave 中常用的数据结构及其说明**

   - `Tracing`：工具类，用于生成`Tracer`类实例
   - `Tracer`：也是工具类，用于生成 `Span`
   - `Span`：实际记录每个功能块执行信息的类
   - `TraceContext`：记录`trace` 的执行过程中的元数据信息类
   - `Propagation`：用于在分布式环境或者跨进程条件下的trace跟踪时实现 `TraceContext` 传递的工具类

   ![image-20220116191801917](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116191802.png)

### `Spring Cloud Sleuth` 如何实现跨服务 Trace 追踪

- `Spring Cloud Sleuth` 和 `Brave` 提供了很多不同的分布式框架的支持，例如 `gRPC`、`Kafka`、`HTTP`等

- Brave 实现跨服务（或者跨线程）Teace 追踪的核心是通过 TraceContext 中核心信息的传递来实现的

  ![image-20220116192155406](https://gitee.com/AsanR3/blogImg/raw/master/img/20220116192155.png)

# 用户账户微服务功能设计

## 用户账户微服务功能逻辑架构

![image-20220117205145306](https://gitee.com/AsanR3/blogImg/raw/master/img/20220117205146.png)

## 微服务开始之前的准备工作

- **用户身份登录拦截（在 `e-commerce-service-config `模块中定义）**

  在 `LoginUserInfoInterceptor`类中配置：

  1. 在请求进入 `service` 之前解析 `header` 中的 `token` 信息，并填充用户信息到上下文中

     ```java
     @Override
         public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                                  Object handler) throws Exception {
     
             // 部分请求不需要带有身份信息, 即白名单
             if (checkWhiteListUrl(request.getRequestURI())) {
                 return true;
             }
     
             // 先尝试从 http header 里面拿到 token
             String token = request.getHeader(CommonConstant.JWT_USER_INFO_KEY);
     
             LoginUserInfo loginUserInfo = null;
             try {
                 loginUserInfo = TokenParseUtil.parseUserInfoFromToken(token);
             } catch (Exception ex) {
                 log.error("parse login user info error: [{}]", ex.getMessage(), ex);
             }
     
             // 如果程序走到这里, 说明 header 中没有 token 信息
             if (null == loginUserInfo) {
                 throw new RuntimeException("can not parse current login user");
             }
     
             log.info("set login user info: [{}]", request.getRequestURI());
             // 设置当前请求上下文, 把用户信息填充进去
             AccessContext.setLoginUserInfo(loginUserInfo);
     
             return true;
         }
     ```

  2. 在请求结束之后，清理掉上下文中的用户信息

     ```java
     /**
       * <h2>在请求完全结束后调用, 常用于清理资源等工作</h2>
       * */
     @Override
     public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                 Object handler, Exception ex) throws Exception {
     
         if (null != AccessContext.getLoginUserInfo()) {
             AccessContext.clearLoginUserInfo();
         }
     }
     ```

  3. 对于一些特定的 HTTP 请求不要拦截（即白名单）

     ```java
         /**
          * <h2>校验是否是白名单接口</h2>
          * swagger2 接口
          * */
         private boolean checkWhiteListUrl(String url) {
     
             return StringUtils.containsAny(
                     url,
                     "springfox", "swagger", "v2",
                     "webjars", "doc.html"
             );
         }
     ```

- 代码即文档：引入`swagger Knife4j`

  1. 在 `pom` 文件中添加依赖
  2. 自定义配置 `Knife4j`

## 用户账户微服务模块的设计思想

- 微服务模块应该是低耦合、尽可能多的重用代码

  ![image-20220119204426917](https://gitee.com/AsanR3/blogImg/raw/master/img/20220119204501.png)

## 用户账户微服务提供的功能

- 用户账户微服务的功能以及在业务中的位置

  ![image-20220119204753031](https://gitee.com/AsanR3/blogImg/raw/master/img/20220119204753.png)

# 商品微服务功能设计

## 商品微服务功能逻辑架构

![image-20220120212226511](https://gitee.com/AsanR3/blogImg/raw/master/img/20220120212227.png)

![image-20220120212413022](https://gitee.com/AsanR3/blogImg/raw/master/img/20220120212413.png)

## 异步任务总结

Spring Boot（Spring）异步任务应该如何写

- 注解 @EnableAsync开启异步任务支持
- 自定义异步任务线程池（线程池配置根据业务需要、一定要指定线程名称前缀，便于追溯问题）
- 异步任务异常捕获处理器（发送邮件、短信报警等待）

异步任务由单独的异步线程去执行，我们没有办法过多的干预异步任务，因此导致了即使异步任务出错了，我们也不知道，所以我们需要有异步任务异常捕获器，当异步任务发生异常可以发送、短信告警。

异步任务一定要有状态监控：在代码里使用：`AOP` + 代理 的方式

# 微服务之间的通信

## 微服务通信方案

1. **微服务通信方案之：`RPC`**

   - **`RPC` 实现微服务通信的核心思想**

     - 全局注册表：将 `RPC` 支持的所有方法都注册进去

     - 通过将 `Java` 对象进行编码（`IDL`，`json`，`xml` 等等） +  方法名传递（`TCP/IP` 协议 ）到目标服务器实现微服务通信

     ![image-20220123163519376](https://gitee.com/AsanR3/blogImg/raw/master/img/20220123163519.png)

   - **`RPC` 的优缺点**

     - 目前市面上最流行的 `RPC` 框架有：`gRPC`、`Thrift`、`Dubbo`，有较多的选择性
     - 速度快、并发性能高
     - 实现复杂（相对 `Rest` 而言），需要做的工作与维护上更多（例如：`server` 的地址一般存储与`zookeeper` 上，就需要引入和维护 `zk`）

2. **微服务通信方案之：`HTTP`**

   - **认识 `HTTP`**
     - 标准化的 `HTTP` 协议（`GET`、`POST`、`PUT`、`DELETE` 等），目前主流的微服务框架通信实现都是 `HTTP`
     - 简单、标准，需要做的工作和维护工作少；几乎不需要做额外的工作即可与其他的微服务集成

3. **微服务通信方案之：`Message`**

   - **认识 `Message`**
     - 通过 `Kafka`、`RocketMQ`等消息队列实现消息的发布与订阅（消费）
     - 可以实现“削峰填谷”，缓冲机制实现数据、任务处理
     - 最大的缺点是只能够做到最终一致性，而不能做到实时一致性；当然，这也是看业务需求

4. **微服务通信该作何选择**

   结合微服务框架与业务的需要做出选择

   `Spring Cloud`建议的通信方案是 `OpenFeign`（`Rest`）

   需要最终一致性而且不要求快速响应的业务场景选择使用 `Message`

   问题来了：`Spring Cloud` 可不可以使用 `RPC` 呢？当然可以使用，但是要有足够的理由说明为何要用 `RPC`，否则选择 `OpenFeign` 是最好的选择

## 实现微服务之间的通信

1. **使用 `RestTemplate` 实现微服务通信**

   **`RestTemplate` 有两种方式实现服务通信：**

   - **第一种：** 写死需要调用的服务的 `url`

     ```java
     /**
          * <h2>从授权服务中获取 JwtToken</h2>
          */
         public JwtToken getTokenFromAuthorityService(UsernameAndPassword usernameAndPassword) {
     
             // 第一种方式: 写死 url
             String requestUrl = "http://127.0.0.1:7000/ecommerce-authority-center" +
                     "/authority/token";
             log.info("RestTemplate request url and body: [{}], [{}]",
                     requestUrl, JSON.toJSONString(usernameAndPassword));
     
             HttpHeaders headers = new HttpHeaders();
             headers.setContentType(MediaType.APPLICATION_JSON);
             return new RestTemplate().postForObject(
                     requestUrl,
                     new HttpEntity<>(JSON.toJSONString(usernameAndPassword), headers),
                     JwtToken.class
             );
         }
     ```

   - **第二种：** 通过注册中心拿到服务的信息(是所有的实例), 再去发起调用

     ```java
      /**
          * <h2>从授权服务中获取 JwtToken, 且带有负载均衡</h2>
          */
         public JwtToken getTokenFromAuthorityServiceWithLoadBalancer(
                 UsernameAndPassword usernameAndPassword
         ) {
     
             // 第二种方式: 通过注册中心拿到服务的信息(是所有的实例), 再去发起调用
             ServiceInstance serviceInstance = loadBalancerClient.choose(
                     CommonConstant.AUTHORITY_CENTER_SERVICE_ID
             );
             log.info("Nacos Client Info: [{}], [{}], [{}]",
                     serviceInstance.getServiceId(), serviceInstance.getInstanceId(),
                     JSON.toJSONString(serviceInstance.getMetadata()));
     
             String requestUrl = String.format(
                     "http://%s:%s/ecommerce-authority-center/authority/token",
                     serviceInstance.getHost(),
                     serviceInstance.getPort()
             );
             log.info("login request url and body: [{}], [{}]", requestUrl,
                     JSON.toJSONString(usernameAndPassword));
     
             HttpHeaders headers = new HttpHeaders();
             headers.setContentType(MediaType.APPLICATION_JSON);
             return new RestTemplate().postForObject(
                     requestUrl,
                     new HttpEntity<>(JSON.toJSONString(usernameAndPassword), headers),
                     JwtToken.class
             );
         }
     ```

   **总结：**使用第一种写死 `URL` 的方式在目标服务多实例情况下并不是很好，而第二种方式我们只需要把后面的`URL`写对（不需要写死`IP` 和 端口），然后通过从注册中心拿到目标服务的`ip`和端口，进行填充即可完成服务的调用。

   

2. **使用 `Ribbon` 实现微服务通信**

   使用 `Ribbon` 实现微服务通信，其实就是增强版的 `RestTemplate` 方式，使用`Ribbon`方式只是将`RestTemplate`中的`IP` 和端口 用目标服务的实例名代替，即可实现服务调用 + 负载均衡。

   **实现方式：**

   1. 先注入`RestTemplate`

      ```java
      @Component
      public class RibbonConfig {
      
          /**
           * <h2>注入 RestTemplate</h2>
           */
          @Bean
          @LoadBalanced
          public RestTemplate restTemplate() {
              return new RestTemplate();
          }
      }
      ```

   2. 然后再调用

      ```java
      @Slf4j
      @Service
      public class UseRibbonService {
      
          private final RestTemplate restTemplate;
      
          public UseRibbonService(RestTemplate restTemplate) {
              this.restTemplate = restTemplate;
          }
      
          /**
           * <h2>通过 Ribbon 调用 Authority 服务获取 Token</h2>
           */
          public JwtToken getTokenFromAuthorityServiceByRibbon(
                  UsernameAndPassword usernameAndPassword) {
      
              // 注意到 url 中的 ip 和端口换成了服务名称
              String requestUrl = String.format(
                      "http://%s/ecommerce-authority-center/authority/token",
                      CommonConstant.AUTHORITY_CENTER_SERVICE_ID
              );
              log.info("login request url and body: [{}], [{}]", requestUrl,
                      JSON.toJSONString(usernameAndPassword));
      
              HttpHeaders headers = new HttpHeaders();
              headers.setContentType(MediaType.APPLICATION_JSON);
      
              // 这里一定要使用自己注入的 RestTemplate
              return restTemplate.postForObject(
                      requestUrl,
                      new HttpEntity<>(JSON.toJSONString(usernameAndPassword), headers),
                      JwtToken.class
              );
          }
      ```

   **总结：**

   `Ribbon`实现服务通信的方式是：

   - 基于`RestTemplate`

   - 把服务调用和负载均衡进行了封装：

     1. 找到服务提供方的地址和端口号（构造 `Ribbon` 服务列表）

     2. 使用负载均衡策略实现远端服务调用（ 构建 `Ribbon` 负载实例 + 设置负载均衡策略）

        

3. **使用 OpenFeign 实现服务通信**

   **`OpenFeign`  = `Feign` + `Ribbon`**

   `Spring Cloud OpenFeign` 最常用的配置

   - `OpenFeign` 开启 `gzip` 压缩

   - 统一 `OpenFeign` 使用配置：日志、重试、请求连接和响应时间限制

   - 使用 `okhttp` 替换 `httpclient`（需要引入`okhttp`依赖）

     

   **配置文件中添加配置：**

   ```yml
   # Feign 的相关配置
   feign:
     # feign 开启 gzip 压缩
     compression:
       # 请求时进行压缩
       request:
         enabled: true
         # 针对什么类型的数据进行压缩
         mime-types: text/xml,application/xml,application/json
         # 大于1M的数据才进行压缩
         min-request-size: 1024
       # 响应时进行压缩
       response:
         enabled: true
     # 禁用默认的 http, 启用 okhttp
     httpclient:
       enabled: false
     okhttp:
       enabled: true
     # OpenFeign 集成 Hystrix
     hystrix:
       enabled: true
   ```

   **`Feign`的自定义配置：**

   ```java 
   @Configuration
   public class FeignConfig {
   
       /**
        * <h2>开启 OpenFeign 日志</h2>
        */
       @Bean
       public Logger.Level feignLogger() {
           //  需要注意, 日志级别需要修改成 debug
           return Logger.Level.FULL;
       }
   
       /**
        * <h2>OpenFeign 开启重试</h2>
        * period = 100 发起当前请求的时间间隔, 单位是 ms
        * maxPeriod = 1000 发起当前请求的最大时间间隔, 单位是 ms
        * maxAttempts = 5 最多请求次数
        */
       @Bean
       public Retryer feignRetryer() {
           return new Retryer.Default(
                   100,
                   SECONDS.toMillis(1),
                   5
           );
       }
   
       public static final int CONNECT_TIMEOUT_MILLS = 5000;
       public static final int READ_TIMEOUT_MILLS = 5000;
   
       /**
        * <h2>对请求的连接和响应时间进行限制</h2>
        */
       @Bean
       public Request.Options options() {
   
           return new Request.Options(
                   CONNECT_TIMEOUT_MILLS, TimeUnit.MICROSECONDS,
                   READ_TIMEOUT_MILLS, TimeUnit.MILLISECONDS,
                   true
           );
       }
   }
   ```

   **`okhttp`的自定义配置：**

   ```java
   @Configuration
   @ConditionalOnClass(Feign.class)
   @AutoConfigureBefore(FeignAutoConfiguration.class)
   public class FeignOkHttpConfig {
   
       /**
        * <h2>注入 OkHttp, 并自定义配置</h2>
        */
       @Bean
       public okhttp3.OkHttpClient okHttpClient() {
   
           return new OkHttpClient.Builder()
                   // 设置连接超时
                   .connectTimeout(5, TimeUnit.SECONDS)
                   // 设置读超时
                   .readTimeout(5, TimeUnit.SECONDS)
                   // 设置写超时
                   .writeTimeout(5, TimeUnit.SECONDS)
                   // 是否自动重连
                   .retryOnConnectionFailure(true)
                   // 配置连接池中的最大空闲线程个数为 10, 并保持 5 分钟
                   .connectionPool(new ConnectionPool(
                           10, 5L, TimeUnit.MINUTES))
                   .build();
       }
   }
   ```

   **`Feign`的原生`API`解析及其实现原理**

   - `Feign`的设计思想

     `Feign` 实现流程图

     ![image-20220123192559448](https://gitee.com/AsanR3/blogImg/raw/master/img/20220123192559.png)

     

   - `Feign`客户端初始化的过程

     `Feign`客户端初始化包含三个部分

     ![image-20220123192736285](https://gitee.com/AsanR3/blogImg/raw/master/img/20220123192736.png)

## 微服务通信总结

1. 三类常用的微服务通信方案

   - `RPC` 效率高，可选实现方式多
   - `REST` 标准化程度高，学习、使用成本低
   - `Message` 对于削峰填谷有重大意义

   **Tips：没有绝对的优劣，只有合适或者不合适**

2. `Rest`、`Ribbon`、`OpenFeign` 一步步的演进过程

   - `Rest`需要写死服务的 `IP` 和 端口（可以通过注册中心手动获取），灵活性低
   - `Ribbon`：提供基于 `RestTemplate`的 `HTTP` 客户端并且支持服务负载均衡功能
   - `OpenFeign`：基于 `Ribbon`，只需要使用注解和接口的配置即可完成对服务提供方的接口绑定

# `Spring Cloud Netflix Hystrix`

## `Spring Cloud Netflix Hystrix`概览

### `Hystrix`是什么、设计目标是什么

- `Hystrix`是一个库，通过添加**延迟容忍**和**容错逻辑**，帮助你控制这些分布式服务之间的交互
- `Hystrix`通过隔离服务之间的访问点、停止级联失败和提供回退选项来实现服务之间的容错
- `Hystrix`有四大设计目标
  1. 对客户端访问的延迟和故障进行保护和控制
  2. 在复杂的分布式系统中组织级联故障
  3. 快速失败，快速恢复
  4. 兜底回，尽可能优雅的降级

### `Hystrix`解决了什么

- 复杂分布式系统中服务之间存在许多依赖项（微服务），依赖项可能会存在故障，如果不做故障隔离，整个服务可能会被拖垮

  ![image-20220124160859163](https://gitee.com/AsanR3/blogImg/raw/master/img/20220124160859.png)

- `Hystrix`是如何实现他的目标的

  - 对依赖项（微服务）进行包装代理，不直接与依赖项交互
  - 调用超时时间允许自行设定，超时之后立刻熔断报错
  - 每一个依赖项都在自己的空间内（线程池或信号量隔离），依赖项之间不存在干扰
  - 请求依赖项失败后，可以选择出错或者是兜底回退

  ![image-20220124161236537](https://gitee.com/AsanR3/blogImg/raw/master/img/20220124161236.png)

## `Spring Cloud Netflix Hystrix`请求缓存

1. **请求缓存的思想**

   `Hystrix` 的结果缓存指的是**一次在 `Hystrix` 的请求上下文**中，如下图：`Service A` 可能会多次调用 `Service B`(注意：是在一次`controller`请求中)，如果我们开启了 `Hystrix` 缓存，只要不去`flushCache`，就只会向`Service B`发起一次请求

   ![image-20220125153148542](https://gitee.com/AsanR3/blogImg/raw/master/img/20220125153148.png)

   `Hystrix`请求缓存的两种实现方式

   - 编程（继承 `HystrixCommand`）方式，重写 `getCacheKey` 方法即可

   - 注解方式

     | 注解           | 描述                                                         | 属性                           |
     | -------------- | ------------------------------------------------------------ | ------------------------------ |
     | `@CacheResult` | 该注解用来标记请求命令返回的结果应该被缓存，它必须与`@HystrixCommand`注解结合使用 | `cacheKeyMethod`               |
     | `@CacheRemove` | 该注解用来让请求命令的缓存失效，失效的缓存根据`commandKey`进行查找 | `commandKey`，`cacheKeyMethod` |
     | `@CacheKey`    | 该注解用来在请求命令的参数上标记，使其作为`cacheKey`，如果没有使用此注解则会使用所有参数列表中的参数作为`cacheKey` | `value`                        |

## `Spring Cloud Netflix Hystrix`请求合并

1. **请求合并的思想**

   - 默认情况下，每一个请求都会占用一个线程和一次网络请求，高并发场景下效率不高

     ![image-20220125174158106](https://gitee.com/AsanR3/blogImg/raw/master/img/20220125174158.png)

   - 使用 `Hystrix` 的请求合并，将多个请求 `merge` 为一个，提高服务的并发能力

     ![image-20220125174305792](https://gitee.com/AsanR3/blogImg/raw/master/img/20220125174305.png)

2. **请求合并的适用场景与注意事项**

   - 适用场景：单个对象的查询并发数很高，服务提供方负载较高，就可以考虑使用请求合并
   - 注意事项
     1. 请求在代码中人为的设置了延迟时间，会降低请求的响应速度
     2. 可能会提高服务提供方的负载，因为返回 `List` 结果数据量偏大
     3. 实现请求合并比较复杂

## `OpenFeign` 集成 `Hystrix` 开启后备模式

1. `OpenFeign` 集成 `Hystrix` 的步骤
   - 在配置文件（`yml`）中开启 `Hystrix` 的熔断功能：`hystrix.enabled:true`
   - `@FeignClient` 注解的 `fallback` 和 `fallbackFactory`属性
     1. `fallback` 和 `fallbackFactory` 都是用于配置响应回退，但是不可以同时使用
     2. `fallbackFactory` 能够获取到 `OpenFeign`  调用抛出的异常

## 使用 `Hystrix` 监控面板监测客户端容错

1. **`Hystrix Dashboard`**

   - `Hystrix Dashboard`是一个单独的应用，用来实时的对 `Hystrix` 的“使用情况”进行实时的监控 

     ![image-20220125175259385](https://gitee.com/AsanR3/blogImg/raw/master/img/20220125175259.png)

## `Spring Cloud Netflix Hystrix` 容错组件总结

1. **`Hystrix` 工作流程图**

   

   ![image-20220125175632343](https://gitee.com/AsanR3/blogImg/raw/master/img/20220125175632.png)

   

2. **Hystrix 完整的工作流程**

   - 构造一个 `Hystrix Command` 或者 `HystrixObservableCommand` 对象
   - 执行命令获取响应
     1. `execute()` : 阻塞，直到收到响应或者抛出异常
     2. `queue()`：返回一个`Future`
     3. `observe()`：订阅代表响应的`Observable`
     4. `toObservable()`：返回一个`Observable`，当你订阅它以后，将会执行 `Hystrix`  命令并且推送它的响应
   - 响应是否已经被缓存
   - 断路器是否打开
   - 线程池、信号量是否已经使用率100%
   - `HystrixObservableCommand.construct() or HystrixCommand.run()`
   - 计算电路健康
   - 回退或返回成功响应

# 基于`Spring Cloud Stream` 构建消息驱动微服务

## `Spring Cloud Stream` 消息驱动组件概览

### **为什么会出现 `Spring Cloud Stream`**

- 如果没有 `Spring Cloud Stream` ，我们会怎么应用消息驱动

  `kafka`? `RocketMQ`?当然可以这样做，但是，这两个中间件之间的代码几乎是不相同的，如果在工程运行之后需要更换消息队列组件，那么代码需要重写，这样无疑会给我们带来额外的工作量，之所以这样是因为我们的业务代码与中间件耦合在一起，**于是`Spring Cloud Stream`就出现了**

  如下图所示，**在`kafka`和`rocketmq`套上一个`Stream`，我们的业务代码不直接与消息队列中间件交互，而是直接与 `Stream`进行交互**，`Stream`提供一种解耦合的方式，让我们的业务代码不直接接触中间件，而是通过 `Spring Cloud Stream`的`API`完成消息的生产和消费，真正与`kafka`和`rocketmq`交互的是`Stream`底层的`API`。

### `Spring Cloud Stream` 解决什么问题

1. **无感知的使用消息中间件**

`Stream`解决了开发人员无感知的使用消息中间件的问题，因为`Stream`对消息中间件的进一步封装，可以做到代码层面对中间件的无感知。

2. **中间件和服务的高度解耦**

`Spring Cloud Stream`进行了配置隔离，只需要调整配置，开发中可以动态的切换中间件(如`rabbitmq`切换为`kafka`)，使得微服务开发的高度解耦，服务可以关注更多自己的业务流程。

所以，简单的理解就是：**`Spring Cloud Stream`实现了消息中间件与业务代码的解耦，让我们一套代码就可以实现任意中间件的切换，我们只需要做一些必须的配置变更即可。**

![image-20220212165250469](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212165251.png)

### **`Spring Cloud Stream`应用模型**

- `Spring Cloud Stream`中的核心概念

  1. 负责与中间件交互的抽象绑定器：`Binder`
  2. 发生消息与接受消息的应用通道信道：`Input`、`Output`

  ![524341-20200121162405204-167426634](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213095046.jpg)

  - 经典的 `Spring Cloud Stream`发布-订阅模型

    1. `Topic` 可以认为就是`Kafka`中的`Topic`概念
    2. `Producer`通过 `Input` 信道发布消息到 `Topic`上
    3. `Consumer`通过 `Output` 信道消费 `Topic`上的消息

    ![image-20220212172245226](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212172245.png)

### **`Spring Cloud Stream` 消费分组**

-  `Spring Cloud Stream` 消费者组模型
   1. 应用的不同实例放在一个消费者组中，每一条消息只会被一个实例消费
   2. x消费者组的思想是通过多实例扩展服务吞吐量，且不会造成消息的重复消费 

![image-20220212202117469](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212202118.png)

### **`Spring Cloud Stream` 消费分区**

- 消费分区的作用就是为了确保具有共同特征标识的数据由同一个消费者实例进行处理

  `Spring Cloud Stream`支持在一个应用程序的多个实例之间数据分区，在分区的情况下，物理通信介质（例如，`topic`代理）被视为多分区结构。一个或多个生产者应用程序实例将数据发送给多个消费应用实例，并保证共同的特性的数据由相同的消费者实例处理。

  `Spring Cloud Stream`提供了一个通用的抽象，用于统一方式进行分区处理，因此分区可以用于自带分区的代理（如`kafka`）或者不带分区的代理（如`rabbiemq`）

  分区在有状态处理中是一个很重要的概念，其重要性体现在性能和一致性上，要确保所有相关数据被一并处理，例如，在时间窗平均计算的例子中，给定传感器测量结果应该都由同一应用实例进行计算。

![image-20220212202322054](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212202322.png)

## `Spring Cloud Stream`消息驱动组件总结

### `Spring Messaging`模块

- `Spring Messaging`是Spring `Framework`中的一个模块，其作用就是统一消息的编程模型
- `Messaging` 对应的模型只包括 `Payload` 和 `Header`

![image-20220212203033128](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212203033.png)

### `Spring Cloud Stream`的核心思想与概念

- 通过 `Binder` 组件实现与外部消息系统通信，屏蔽了底层中间件的使用细节
- 消息分类映射为通信信道，可以伟不同类的消息自定义通信信道

![524341-20200121162405204-167426634](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213095046.jpg)

- 消费分组：应用多实例部署，提高服务吞吐量，且不重复消费消息

  ![image-20220212203634828](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212203634.png)

- 消费分区：是为了确保具有共同特征标识的数据由同一个消费者实例进行处理

  ![image-20220212202322054](https://gitee.com/AsanR3/blogImg/raw/master/img/20220212202322.png)

# `Seata`分布式事务解决方案

## `spring` 声明式事务 `@Transactional` 注解解读

###  `@Transactional` 注解解读

- `@Transactional`是 `spring` 事务管理提供的注解，在一个方法中加上了这个注解，那么这个方法就将是有事务的，方法内的操作要么一起提交、要么一起回滚

  ![image-20220213102219584](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213102219.png)

- `@Transactional` 注解事务传播行为

  它是用来表示当一个事务传播行为修饰的方法被另一个方法调用时，事务如何进行传播

  ![image-20220213102604444](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213102604.png)

  

  1. **默认传播行为（一般只用到这个）：`Propagation.REQUIRED`**

     - 支持当前事务，如果当前没有事务，则新建一个事务；

       怎么理解这句话？首先明确一点，支持当前事务，指的是支持当前线程的事务。假如我们有2个`service`，`serviceA`和`serviceB`，事务传播机制属性为`PROPAGATION_REQUIRED`，非`readOnly`，如果`serviceA`去调用`serviceB`中的方法，考虑下面的场景。

       **第一点：如果`serviceA`没有事务，`serviceB`有事务，`serviceB`拋异常，则`serviceB`回滚，`serviceA`不回滚。**为什么呢，因为当前没有事务，则新建一个事务。新建的事务不受`serviceB`的影响。新建的事务和`serviceB`的事务相互独立。

       **第二点：如果`serviceA`有事务，`serviceB`有事务，`serviceB`拋异常，则`serviceB`回滚，`serviceA`回滚**。为什么呢，因为当前有事务，则支持当前事务。`serviceA`的事务和`serviceB`的事务建立了联系，不是相互独立的。

       ![image-20220213104611932](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213104612.png)

     

  2. **`Propagation.REQUIRES_NEW`**

     - 新建事务；如果当前存在事务，则把当前事务挂起

       通常我们只会用到`@Transactional(propagation = Propagation.REQUIRED)`在特殊需求的时候需要在一个方法内部提前提交一部分事务或者是让内部的一段代码处于单独的一个事务管理的时候需要用到`REQUIRES_NEW`

       他与`PROPAGATION_REQUIRED` 的事务区别在于事务的回滚程度了。因为`ServiceB.methodB`是新起一个事务，那么就是存在
       两个不同的事务。如果`ServiceB.methodB`已经提交，那么`ServiceA.methodA`失败回滚，`ServiceB.methodB`是不会回滚的。如果`ServiceB.methodB`失败回滚，如果他抛出的异常被`ServiceA.methodA`捕获，`ServiceA.methodA`事务仍然可能提交。

       ![image-20220213105441826](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213105441.png)

       

  3. **`Propagation.supports`**

  - 支持当前事务；否则将以非事务方式执行

    如果在第一层调用的`serviceB`上使用了`Propagation.SUPPORTS`，而这个`serviceB`不是上层有事务的`serviceA`调用它，所以这个`serviceB`本身不存在事务，所以这个`serviceB`就会以非事务的方式运行

    ![image-20220213110409229](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213110409.png)

    

  4. **`Propagation.MANDATORY`**

     - 支持当前事务；如果不存在当前事务，则将抛出 `IllegalTransactionStateException`异常

       强制方法内部或外部调用中必须要有事务，没有就抛异常

       ![image-20220213111005614](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213111005.png)

       

  5. **`Propagation.NOTSUPPORTED`**

     - 不支持当前事务，始终以非事务的方式执行

       ![image-20220213111417004](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213111417.png)

       

  6. **`Propagation.NEVER`**

     - 以非事务方式执行，如果当前存在事务，则抛出 `IllegalTransactionStateException` 异常

       ![image-20220213111559787](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213111559.png)

       

     7. **`Propagation.NESTED`**

        - 如果当前存在事务，则对该传播行为修饰的方法会依然使用当前事务

          ![image-20220213112737100](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213112737.png)

### `Spring` 事务 `@Transactional` 注解的应用

- 可以标注在类、方法和接口（不要这样用）上；且方法上的注解会覆盖类上的注解
- 标注在方法上，标识开启事务功能，正常则提交，异常则回滚
- 自行指定`rollbackFor`属性，让`Checked Exception` 也能实现回滚
- 让`TestCase` 也能实现回滚

### `@Transactional`注解失效的场景

一定要记住这些失效的场景，不要犯错误

- 把注解标注在非`public`修饰的方法上
- `propagation`（传播行为）属性配置错误（不合理）
- `rollbackFor` 属性设置错误
- 在同一个类中方法调用，导致事务失效
- 自己主动去`catch`，代表【没有出现异常】，导致事务失效
- 数据库引擎本身就不支持事务（例如`MyISAM`），当然也不会生效

## 分布式事务理论及解决方案概览

### 什么是分布式事务

- 分布式事务是来源于微服务的（或类似的场景），服务之间存在着调用，且整个调用链路上存在着多出（分布在不同的微服务上）写数据表的行为，那么，分布式事务就要保证这些操作要么全部成功，要么全部失败

  ![image-20220213171150906](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213171151.png)

### 分布式事务可能追求的一致性条件不同（业务特性）

- 强一致性：任何一次读都能读到某个数据的最近一次写的数据（要求最高最常见）
- 弱一致性：数据更新后，如果能容忍后续的访问只能访问到部分或者全部访问不到，则是弱一致性（绝大多数的业务场景都不允许）
- 最终一致性：不保证在任意时刻数据都是完整的（状态一致），但是，随着时间的推移（会有个度量），数据总是会达到一致的状态

### 最常用的分布式事务的解决方案

1. **两阶段提交**

   - 两阶段提交指的是分两步提交；存在一个中央协调器负责协调各个分支事务

   ![image-20220213172000986](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213172001.png)

2. **本地消息表**

   - 该方案的核心是将需要分布式处理的任务通过消息日志的方式来异步执行

     ![image-20220213172220460](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213172220.png)

## 分布式事务解决方案 `Seata AT` 模式解读

### 什么是`Seata`

- `Seata`是一款开源的分布式事务解决方案，致力于在微服务架构下提供高性能和简单易用的分布式事务服务，官网：http://seata.io/zh-cn
- `Seata`身上的标签：阿里巴巴、阿里云、金融云、大量企业应用

### `Seata`的过程模型

- **`Seata`中的三个重要角色：`TC`、`TM`、`RM`**

  **`TM`：**事务的发起者，用于通知`TC`，全局事务的开始、提交、回滚

  **`RM`：**事务资源，每一个RM都会作为一个分支事务注册在`TC`上

  **`TC`：**事务协调者，也就是中央协调器；用于接收事务的注册、提交、回滚

![image-20220213174019007](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213174019.png)

### `Seata`的事务模式

- `Seata`定义了全局事务的框架；全局事务定义为若干分支事务的整体协调

  1. `TM` 向 `TC` 请求发起、提交、回滚全局事务
  2. `TM` 把代表全局事务的 `XID` 绑定到分支事务上
  3. `RM` 向 `TC` 注册，把分支事务关联到 `XID` 上
  4. `RM` 把分支事务的执行结果上报给 `TC`
  5. `TC` 发送分支提交或分支回滚命令给 `RM`

  ![image-20220213174405714](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213174405.png)

### `Seata AT`模式的整体机制

- `AT` 对业务代码完全无侵入性，使用非常简单，改造成本低；我们只需要关注自己的业务`SQL`，`Seata`会通过分析我们的业务`SQL`，反向生成回滚数据

  **一阶段：**业务数据和回滚日志记录在同一个本地事务中提交，释放本地锁和连接资源

  **二阶段：**提交异步化，非常快速的完成；回滚通过一阶段的回滚日志进行反向补偿

  ![image-20220213174731339](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213174731.png)

### `Seata AT`模式工作示例

- 两个全局事务 `tx1` 和 `tx2` ，分别对 `a` 表的`m`字段进行更新操作，`m`的初始值1000

  - 一阶段本地事务提交前，需要确保先拿到全局锁
  - 拿不到全局锁，不能提交本地事务
  - 拿全局锁的尝试被限制在一定范围内，超出范围将放弃，并回滚本地事务，释放本地锁

  ![image-20220213175417565](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213175417.png)

- 如果 `tx1` 的二阶段全局回滚，则 `tx1` 需要重新获取该数据的本地锁，进行反向补偿的更新操作，实现分支的回滚

  ![image-20220213175549041](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213175549.png)

## `Seata Server` 单机与高可用模式搭建

### 下载 `Seata Server` 并搞清楚它的目录结构

- `Seata` 目录结构

  ![image-20220213182411122](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213182411.png)

### 搭建单机  `Seata Server` 

1. **使用默认配置**

   启动命令：

   ```
   bin目录下执行：seata-server.bat -p 8091 -h 127.0.0.1 -m file
   ```

   **`-h`：**指定在注册中心注册的 `IP`；不指定时获取当前的`IP`，外部访问部署在云环境和容器中的 `server` 建议指定

   **`-p`：**端口号；默认端口号是8091

   **`-m`：**事务日志存储方式，支持 `file`、`db`、`Redis`，默认 `file`

2. **使用数据库存储事务日志**

   进入`conf` 目录，编辑 `file.conf` 文件，指定存储方式为 `db`并设置数据库的属性

   ![image-20220213191421184](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213191421.png)

   启动命令：

   ```
   bin目录下执行：seata-server.bat -p 8091 -h 127.0.0.1 -m db -n 1
   ```

   **`-n：`**用于指定 `seata-server` 节点 `ID`，如1,2,3...；默认1

   **注意：**需要在`MySQL`中创建库和表

   数据库名：`seata`，表如下：

   ```sql
   -- -------------------------------- The script used when storeMode is 'db' --------------------------------
   -- the table to store GlobalSession data
   CREATE TABLE IF NOT EXISTS `global_table`
   (
       `xid`                       VARCHAR(128) NOT NULL,
       `transaction_id`            BIGINT,
       `status`                    TINYINT      NOT NULL,
       `application_id`            VARCHAR(32),
       `transaction_service_group` VARCHAR(32),
       `transaction_name`          VARCHAR(128),
       `timeout`                   INT,
       `begin_time`                BIGINT,
       `application_data`          VARCHAR(2000),
       `gmt_create`                DATETIME,
       `gmt_modified`              DATETIME,
       PRIMARY KEY (`xid`),
       KEY `idx_gmt_modified_status` (`gmt_modified`, `status`),
       KEY `idx_transaction_id` (`transaction_id`)
   ) ENGINE = InnoDB
     DEFAULT CHARSET = utf8;
   
   -- the table to store BranchSession data
   CREATE TABLE IF NOT EXISTS `branch_table`
   (
       `branch_id`         BIGINT       NOT NULL,
       `xid`               VARCHAR(128) NOT NULL,
       `transaction_id`    BIGINT,
       `resource_group_id` VARCHAR(32),
       `resource_id`       VARCHAR(256),
       `branch_type`       VARCHAR(8),
       `status`            TINYINT,
       `client_id`         VARCHAR(64),
       `application_data`  VARCHAR(2000),
       `gmt_create`        DATETIME,
       `gmt_modified`      DATETIME,
       PRIMARY KEY (`branch_id`),
       KEY `idx_xid` (`xid`)
   ) ENGINE = InnoDB
     DEFAULT CHARSET = utf8;
   
   -- the table to store lock data
   CREATE TABLE IF NOT EXISTS `lock_table`
   (
       `row_key`        VARCHAR(128) NOT NULL,
       `xid`            VARCHAR(96),
       `transaction_id` BIGINT,
       `branch_id`      BIGINT       NOT NULL,
       `resource_id`    VARCHAR(256),
       `table_name`     VARCHAR(32),
       `pk`             VARCHAR(36),
       `gmt_create`     DATETIME,
       `gmt_modified`   DATETIME,
       PRIMARY KEY (`row_key`),
       KEY `idx_branch_id` (`branch_id`)
   ) ENGINE = InnoDB
     DEFAULT CHARSET = utf8;
   
   
   ```

- 单节点 `Seata Server` 、`DB` 存储事务日志、本地（文件）注册模式

  ![image-20220213184049177](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213184049.png)

### 集群   `Seata Server` ，高可用模式

- 高可用模式除了存储方式使用DB之外，还需要注册到注册中心

  进入`conf` 目录，编辑 `file.conf` 文件，指定存储方式为 `db`并设置数据库的属性

  ![image-20220213191421184](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213191421.png)

  编辑 `registry.conf` 文件，指定注册到`nacos`，并设置`nacos`的一些信息

  ![image-20220213191653870](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213191653.png)

  启动命令：

  ```
  bin目录下执行：seata-server.bat -p 8091 -h 127.0.0.1 -m db -n 1
  bin目录下执行：seata-server.bat -p 8092 -h 127.0.0.1 -m db -n 2
  bin目录下执行：seata-server.bat -p 8093 -h 127.0.0.1 -m db -n 3
  ```

  ![image-20220213183846790](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213183846.png)

## `Seata AT` 模式的应用

### `Client` (微服务)使用 `Seata`  （`AT` 模式）的步骤

- `pom.xml` 中引入： `spring-cloud-starter-alibaba-seata`，`HikariCP`
- 创建 `undo_log` 表（如果业务使用了多个数据库，每一个数据库都要有这张表）
- 配置事务分组
- 配置 `Seata`  数据源代理
- 加载拦截器 `SeataHandlerInterceptor`，实现微服务之间`XID`的传递
- 将`@GlobalTransactional`注解标注在需要分布式事务的方法上  

### 以一个实例来看看`Seata AT` 模式的工作机制

1. 有一张业务表 `product`

| Field | Type         | Key  |
| ----- | ------------ | ---- |
| id    | bigint(20)   | PRI  |
| name  | varchar(100) |      |
| since | varchar(100) |      |

​	AT 分支事务的业务逻辑：

```sql
update product set name = 'GTS' where name = 'TXC'
```

2. **`Seata AT` 模式的工作机制：一阶段过程**

   - 解析`SQL`：得到`SQL`的类型（`UPDATE`），表（`product`），条件（`where name = 'TXC'`）等相关信息

   - 查询前镜像：根据解析得到的条件信息，生成查询语句，定位数据

     ```sql
     select id,name,since from product where name = 'TXC'
     ```

     得到前镜像：`id = 1，name=TXC，since=2014`

   - 执行业务`SQL`：更新这条记录的`name`为`'GTS'`

   - 查询后镜像：根据前镜像的结果，通过**主键**定位数据

     ```sql
     select id,name,since from product where id = 1
     ```

     得到后镜像：`id = 1，name=GTS，since=2014`

   - 插入回滚日志：把前后镜像数据以及业务`SQL`相关的信息组成一条回滚日志记录，插入到`undo_log`表中

   - 提交前，向 `TC` 注册分支：申请 `product` 表中，主键值等于1的记录的全局锁

   - 本地事务提交：业务数据的更新和前面步骤中生成的`undolog`一并提交

   - 将本地事务提交的结果上报给`TC`

3. **`Seata AT` 模式的工作机制：二阶段提交**

   - 收到 `TC` 的分支提交请求，把请求放入一个异步任务的队列中，马上返回提交成功的结果给`TC`
   - 异步任务阶段的分支提交请求将异步和批量地删除相应`undolog`记录

4. **`Seata AT` 模式的工作机制：二阶段回滚**

   - 收到 `TC` 的分支回滚请求，开启一个本地事务，执行如下操作

   - 通过 `XID`和`Branch ID` 查找到相应的`undolog`记录

   - 数据校验：拿`undolog`中的后镜像与当前数据进行比较，如果有不同，说明数据被当前全局事务之外的动作做了修改

   - 根据`undolog`中的前镜像和业务`sql`的相关信息生成并执行回滚的语句

     ```sql
     update product set name = 'TXC' where id = 1
     ```

   - 提交本地事务，并把本地事务的执行结果（即分支事务回滚的结果）上报给`TC`

## `Seata AT`  模式的实现原理

1. **回顾`Seata AT` 模式的工作流程**

   - `AT` 模式的工作流程分为两个阶段：一阶段执行业务`SQL`，二阶段提交或回滚

   ![image-20220213201310978](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213201311.png)

2. **一阶段分支事务的实现原理**

   ![image-20220213201419870](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213201420.png)

3. **二阶段 `commit` 流程的实现原理**

   **服务端：**

   ![image-20220213201611232](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213201611.png)

   **客户端：**

   ![image-20220213201656762](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213201656.png)

4. **二阶段 rollback 流程的实现原理**

   ![image-20220213201754003](https://gitee.com/AsanR3/blogImg/raw/master/img/20220213201754.png)

# 订单微服务功能设计

## 订单微服务功能逻辑架构

![image-20220214112601855](https://gitee.com/AsanR3/blogImg/raw/master/img/20220214112627.png)

## 订单微服务集成`Seata`

**步骤：**

- `pom.xml` 中引入： `spring-cloud-starter-alibaba-seata`，`HikariCP`

  ```xml
   <!-- seata -->
          <dependency>
              <groupId>com.alibaba.cloud</groupId>
              <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
          </dependency>
          <!-- 注册 Seata 数据源需要连接池 -->
          <dependency>
              <groupId>com.zaxxer</groupId>
              <artifactId>HikariCP</artifactId>
          <optional>true</optional>
  </dependency>
  ```

- 创建 `undo_log` 表，用于全局事务回滚日志记录（如果业务使用了多个数据库，每一个数据库都要有这张表）

- 配置事务分组（在关联到的每个微服务中都需要添加）

  1. 在`yml`中加入`seata` 全局事务分组配置

     ![image-20220215221911373](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215221912.png)

  2. 工程的`resource`目录下都加入`seata`的两个配置文件（文件在`seata`文件包下有）：`file.conf`、`registry.conf`（这里面配置了`seata`的日志存储方式、数据源、分组配置）

     ![image-20220215221938501](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215221938.png)

  3. 在启动类上加入：`@Import(DataSourceProxyAutoConfiguration.class)`，导入数据源代理配置

- 配置 `Seata`  数据源代理

  ![image-20220215222037855](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215222037.png)

- 加载拦截器 `SeataHandlerInterceptor`，实现微服务之间`XID`的传递

  ![image-20220215222056190](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215222056.png)

- 将`@GlobalTransactional`注解标注在需要分布式事务的方法上  

  ![image-20220215222122665](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215222122.png)

## 订单微服务中的全局事务

**在创建订单时，需要用到全局事务，创建订单的流程：**

1. 创建订单
2. 扣减库存
3. 扣减余额
4. 创建物流信息(Stream + Kafka)

在创建订单时，需要涉及到多个微服务之间的调用以及数据入库的操作，所以需要用到全局事务，在以上四个步骤中，每一步如果有问题，我们都会主动抛出异常，这样才能通过`Seata` 进行全局事务回滚

## 订单微服务业务依赖

- 订单微服务是整个系统中最复杂、最中心的微服务

  ![image-20220215222743617](https://gitee.com/AsanR3/blogImg/raw/master/img/20220215222743.png)

# 物流微服务功能设计

## 物流微服务功能逻辑架构

![image-20220216211206128](https://gitee.com/AsanR3/blogImg/raw/master/img/20220216211206.png)

## 物流微服务是订单微服务的依赖项

- 物流微服务没有外提供任何功能接口实现，只是去消费订单微服务的物流消息

  ![image-20220216211504039](https://gitee.com/AsanR3/blogImg/raw/master/img/20220216211504.png)

# `Spring Cloud Sentinel`

## `Sentinel` 的概念

- `Sentinel` 是面向分布式服务架构的流量控制组件，主要以流量为切入点，从流量控制、熔断降级、系统自适应保护等多个纬度来帮助你保障微服务的稳定性
- **资源：**可以是`java`应用程序中的任何内容，例如，有应用程序提供的服务，或由应用程序调用的其他应用提供的服务，甚至可以是一段代码，如：方法名、`URL`、服务名
- **规则：**围绕资源的实时状态设定的规则，可以包括流量控制规则、熔断降级规则以及系统保护规则；且所有规则可以动态实时调整

## 搭建`Spring Cloud Sentinel`控制台

- `Sentinel`提供一个轻量级的开源控制台，它提供机器发现以及健康情况管理、监控（单机和集群），规则管理和推送的功能

- 获取并启动 `Sentinel Dashboard`(控制台)

  1. 下载控制台jar包：https://github.com/alibaba/sentinel/releases

  2. ```
     java -Dserver.port=7777 -Dcsp.sentinel.dashboard.server=localhost:7777 -Dproject.name=asan-sentinel-dashboard -jar sentinel-dashboard-1.8.3.jar
     ```

  3. 从 `Sentinel 1.6.0` 起， `Sentinel Dashboard`引入了基本的登录功能，默认的用户名密码都是`sentinel`

### `Sentinel`控制台有哪些能力

- 查看机器列表及健康情况：收集`Sentinel` 客户端发送的心跳包，用于判断机器是否在线
- 监控（单机和集群聚合）：通过`Sentinel`客户端暴露的监控`API`，定期拉取并且聚合应用监控信息，最终可以实现秒级的实时监控
- 规则管理和推送：统一管理推送规则

## `Spring Cloud Sentinel` 的限流功能

### **`Spring Cloud Sentinel` 流量控制**

- 服务端需要根据系统的处理能力对流量进行控制，`Sentinel`作为一个调配器，可以根据需要把随机的请求调整成合适的形状

  ![image-20220217224202236](https://gitee.com/AsanR3/blogImg/raw/master/img/20220217224202.png)

### `Spring Cloud Sentinel` 流量控制方向

- 资源的调用关系，例如资源的调用链路，资源和资源之间的关系
- 运行指标、例如：`QPS`、线程池、系统负载等
- 控制的效果，例如直接限流、冷启动、排队等

### 在工程中使用`Sentinel`实现限流

**硬编码方式（通过代码实现）**

**步骤：**

1. 在`pom`文件中引入依赖

   ```xml
    <!-- 创建工程需要的两个依赖 -->
           <dependency>
               <groupId>com.alibaba.cloud</groupId>
               <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
           </dependency>
           <dependency>
               <groupId>com.alibaba.cloud</groupId>
               <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
           </dependency>
   ```

2. 在`yml`配置文件中添加`Sentinel`的简单配置

   ![image-20220217220143677](https://gitee.com/AsanR3/blogImg/raw/master/img/20220217220144.png)

3. 写个`controller`，添加限流配置（注解）

   可以看到，我们将规则通过代码的形式写出来了，然后如果要实现兜底方法的话，有两种：一种是直接在接口的同一个类下写兜底方法（不建议），另一种是把处理兜底的方法写在另外一个中，通过注解引入即可。

   <img src="https://gitee.com/AsanR3/blogImg/raw/master/img/20220217220626.png" alt="image-20220217220626231" style="zoom:50%;" />

## `Spring Cloud Sentinel` 的降级功能

### `Spring Cloud Sentinel` 对降级功能的支持

- `Sentinel`支持对 `RestTemplate` 服务调用进行保护，实现流控降级和异常降级

  ![image-20220217224734199](https://gitee.com/AsanR3/blogImg/raw/master/img/20220217224734.png)

- `@SentinelResource` 中 `fallback`、`fallbackClass` 指定异常降级的类和方法

- `Sentinel` 还对`Feign`实现了适配，支持 `Feign` 的容错降级

  ![image-20220217224938929](https://gitee.com/AsanR3/blogImg/raw/master/img/20220217224939.png)

## `Sentinel` 结合 `Nacos` 实现限流规则持久化

### `Sentinel` 结合 `Nacos` 

- `Sentinel Dashboard` 讲规则保存在内存中，重启之后就会丢失，所以，考虑使用外部持久化方案

- 在 `Nacos` 中创建规则，`Nacos` 会推送到客户端

- `Sentinel Dashboard` 也会从`Nacos` 去获取配置信息

  `sentinel` 存储在 `Nacos` 中的限流数据结构

  ![image-20220219114441724](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219114442.png)

- `Sentinel` 结合 `Nacos`实现规则持久化存储步骤：

  1. 在pom文件中添加依赖

     ```xml
      <!-- Sentinel 使用 Nacos 存储规则 -->
             <dependency>
                 <groupId>com.alibaba.csp</groupId>
                 <artifactId>sentinel-datasource-nacos</artifactId>
             </dependency>
     ```

  2. 在 `yml` 中添加`sentinel`的数据源配置

     ![image-20220219114724783](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219114724.png)

  3. 在`nacos`上添加配置，注意：要和`yml`中配置的 `Data ID`保持一致，资源名也要和代码中使用的一致

     ![image-20220219114931018](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219114931.png)

     ![image-20220219115223796](C:\Users\Asan\AppData\Roaming\Typora\typora-user-images\image-20220219115223796.png)

## `Gateway` 集成 `sentinel` 实现网关限流

### `Gateway`  集成  `sentinel` 实现网关静态限流规则

- 最简单、也是常用的测试方式：网关内硬编码实现对请求的限流

  ![image-20220219120219406](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219120219.png)

- 步骤：

  1. 编写 `Gateway` 集成 `Sentinel` 实现限流的固定配置代码

     <img src="https://gitee.com/AsanR3/blogImg/raw/master/img/20220219180005.png" alt="image-20220219180005049" style="zoom: 50%;" />

  2. 编写限流规则

  3. 初始化限流规则

### `Gateway`  本地文件配置 sentinel限流规则

- 硬编码工作较多，且相对比较繁琐；可以使用配置文件的形式

  ![image-20220219175223112](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219175223.png)

- 步骤：

  1. 编写好相关的配置（`json`形式）

  2. 将配置文件放在`resource`目录下

  3. 在`yml` 配置文件中添加`sentinel`数据源的配置（指定使用本地的配置）

     ```
           datasource:
              # 通过本地文件方式, 基于服务级别的配置
             dsl.file:
               file: classpath:gateway-flow-rule-sentinel.json
               # 代表服务级别的限流, 一步步点进去看, 文件类型
               ruleType: gw-flow
             # 通过本地文件方式, 细粒度对指定 api 进行配置
             ds2.file:
               file: classpath:gateway-flow-rule-api-sentinel.json
               # 代表 API 分组, 一步步点进去看, 文件类型
               ruleType: gw-api-group
     ```

  4. 注释调硬编码方式的启动加载注解（不让程序加载硬编码中的配置）

###  `Gateway` 集成 `Nacos` + `Sentinel` 实现网关动态限流

- 硬编码与配置文件都属于静态限流，如果想要实现动态（随时修改）限流，那么，需要结合 `Nacos`

  ![image-20220219180509346](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219180509.png)

- 步骤：

  1. 将本地的`json`配置，复制到`nacos`中（文件名可以直接当作`nacos`配置的`dataid`）

  2. 修改`yml`中`sentinel`的数据源配置（使用`nacos`中的配置）

     ```
     # 集成 Nacos
             ds1:
               nacos:
                 server-addr: ${spring.cloud.nacos.discovery.server-addr}
                 namespace: ${spring.cloud.nacos.discovery.namespace}
                 # 测试时, 看看 Nacos 中修改是否能让 dashboard 生效, 就把第二个 count 也修改为 3
                 data-id: gateway-flow-rule-sentinel
                 group-id: DEFAULT_GROUP
                 data-type: json
                 rule-type: gw-flow
             ds2:
               nacos:
                 server-addr: ${spring.cloud.nacos.discovery.server-addr}
                 namespace: ${spring.cloud.nacos.discovery.namespace}
                 data-id: gateway-flow-rule-api-sentinel
                 group-id: DEFAULT_GROUP
                 data-type: json
                 rule-type: gw-api-group
     ```

## `Sentinel`实现网关动态限流总结

### 什么是限流，为什么要做限流

1. 顾名思义，限流就是限制流量，控制系统的`QPS`，从而达到保护系统的目的
2. 为什么需要限流（搞清楚这些，再决定系统需不需要限流，真实的流量无法预知，需要边配置边调整）
   - 平台用户增长过快
   - 热点事件、热点接口、热点`key`
   - 恶意请求

### 常见的限流算法

- 计数器算法：最简单的一种，对请求的个数进行计数

  ![image-20220219181651638](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219181651.png)

- 漏桶算法：往桶中以任意速率流入水，以一定速率流出水，当水超过桶流量则丢弃，因为桶容量是不变的，保证了整体的速率

  ![image-20220219182001750](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219182002.png)

- 令牌桶算法：是对漏桶算法的改进，漏桶算法能够限制请求调用的速率，而令牌桶算法能够在限制调用的平均速率的同时还允许一定程度的突发调用

  1. 所有的请求在处理之前都需要拿到一个可用的令牌才会被处理
  2. 根据限流大小，设置按照一定的速率往桶里添加令牌
  3. 桶设置最大的放置令牌限制，当桶满时、新添加的令牌就被丢弃或者拒绝
  4. 请求到达后需要获取令牌桶中的令牌
  5. 令牌桶保持有最低限额，保证足够的限流

  ![image-20220219182540737](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219182540.png)

### `Sentinel` 提供了限流、容错降级的功能

- 基于硬编码实现 `Sentinel` 的限流功能
- 按照资源名称和 `URL` 实现限流
- `Sentinel` 对服务间调用实现降级
- `OpenFeign` 集成 `Sentinel` 实现服务容错降级
- `Sentinel` 结合 `Nacos` 实现限流规则持久化

### `Sentinel` 实现网关流控的原理

- `Sentinel` 通过实现 `Filter`，对路由/`API`分组匹配、请求属性解析和参数组装实现限流

  ![image-20220219183110200](https://gitee.com/AsanR3/blogImg/raw/master/img/20220219183110.png)

# 功能模块设计与实现

## `common`与`mvc-config`模块的设计

​	**`common`：**在`common`模块中定义了一些公共的信息，如：工具类、统一响应出参实体类、常量

​	**`mvc-config`：**在`mvc-config`模块中定义了一些公共处理的功能，如：统一异常处理、统一响应处理

​	:question:**为什么不将`common`模块和`mvc-config`模块合成一个模块:question:**

​	因为在`mvc-config`模块的`pom`文件中，引入了`web`依赖，它是一个`web`工程，当某一个工程引入了`mvc-config`，那么该工程就会是一个`spring-boot-starter-web`工程，

```
<!-- 引入 Web 功能 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
```

​	但是如果直接引入的是`common`，而没有引入`mvc-config`工程，**那么它就不一定是一个`web`工程，这就是两者的区别**；要让我们的工程可变性、应用性比较强，比如说：`Getway`网关，`getway`它是基于`WebFlux`实现，不能够有`Tomcat`或者`filterweb`相关的依赖代码。如果将`common`和`mvc-config`定义为一个工程，那么`getway`就不能在使用该模块了，为了实现解耦、通用隔离所以将`common`和`mvc-config`进行分开定义



**网上学习的课程做的笔记**

