# MyGraduate

传统 Java Web 毕业设计工程，采用 WAR 部署。

## 技术与模块

Spring、Spring MVC、JPA、MyBatis、PageHelper、Druid；Shiro 认证授权；MySQL、Redis、RabbitMQ；ZooKeeper/Curator/Dubbo；Jackson、文件上传和 WebService。根 pom 统一管理大量历史依赖，src/main 包含 Web、数据访问、权限和基础设施代码。

## 构建

    mvn clean package

产物部署到 Servlet 容器。恢复前确认 JDK、Tomcat、数据库、Redis、RabbitMQ 和 ZooKeeper 的兼容性，并逐项补齐配置。