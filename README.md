# MyGraduate

一个较早期的 Java Web/毕业设计工程，采用传统 WAR 部署方式，整合 Spring、Spring MVC、JPA、MyBatis、Shiro、Redis、RabbitMQ 和 ZooKeeper 等组件。

## 构建

```bash
mvn clean package
```

构建产物为 WAR 包，需要部署到兼容的 Servlet 容器。项目依赖和配置均为历史版本，首次恢复时建议先检查数据库、缓存、消息队列及注册中心配置。