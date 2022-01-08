#  认识领域驱动设计（DDD）

## DDD的相关概念

- DDD是一种软件架构设计方法，它并不定义软件的开发过程（DevOps）

- DDD利用面向对象的特性，以业务为核心驱动，而不是传统的数据库（表）驱动开发

  传统的方法是设计库表，然后对库表进行CRUD、if else、for、while、Switch...操作即可

## 从概念上理解什么是领域驱动设计（DDD）

### 理解什么是领域

1. 领域是对功能需求的划分；大的领域下面还有许多小的子领域



2. 对领域进行建模

   - 分析领域模型，推演实体（库表）、值对象（传输的数据信息）、领域服务（Service）
   - 找出聚合边界（降低服务耦合）
   - 为聚合配备存储仓库（数据持久化）
   - 实践DDD，并不断推到和重构

   ![image-20220108173747563](D:\typora\workspace\e-commerce-springcloud电商微服务系统\e-commerce-springcloud电商微服务系统.assets\image-20220108173747563.png)

# 电商工程业务解读和微服务模块拆分

## 电商工程业务解读

- Tips：学习领域知识最好的方式就是参考和借鉴

  ![image-20220108174937857](D:\typora\workspace\e-commerce-springcloud电商微服务系统\e-commerce-springcloud电商微服务系统.assets\image-20220108174937857.png)

## 微服务模块拆分

### 工程入口及用户鉴权服务

- 网关是微服务架构的唯一入口

  ![image-20220108175403590](D:\typora\workspace\e-commerce-springcloud电商微服务系统\e-commerce-springcloud电商微服务系统.assets\image-20220108175403590.png)

### 电商功能微服务

- 四大功能微服务模块：账户、商品、订单、物流

  只有订单服务才会依赖其他服务，其他三个服务则是相对独立，没有依赖关系 

  ![image-20220108175531956](D:\typora\workspace\e-commerce-springcloud电商微服务系统\e-commerce-springcloud电商微服务系统.assets\image-20220108175531956.png)





# 功能模块设计与实现

## common与mvc-config模块的设计

​	**common：**在common模块中定义了一些公共的信息，如：工具类、统一响应出参实体类、常量

​	**mvc-config：**在mvc-config模块中定义了一些公共处理的功能，如：统一异常处理、统一响应处理

​	:question:**为什么不将common模块和mvc-config模块合成一个模块:question:**

​	因为在mvc-config模块的pom文件中，引入了web依赖，它是一个web工程，当某一个工程引入了mvc-config，那么该工程就会是一个`spring-boot-starter-web`工程，

```
<!-- 引入 Web 功能 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
```

​	但是如果直接引入的是common，而没有引入mvc-config工程，**那么它就不一定是一个web工程，这就是两者的区别**；要让我们的工程可变性、应用性比较强，比如说：Getway网关，getway它是基于`WebFlux`实现，不能够有Tomcat或者filterweb相关的依赖代码。如果将common和mvc-config定义为一个工程，那么getway就不能在使用该模块了，为了实现解耦、通用隔离所以将common和mvc-config进行分开定义


