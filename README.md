# 个人健康服务预约系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51682) · [GitHub](https://github.com/ouyangxiaobai/personal-health-booking) · [Gitee](https://gitee.com/asdfasdasdfe/personal-health-booking)

从科室列表进入出诊信息，用户可以选择时间、提交挂号并在就诊后评价。与 [健康医疗预约系统](https://github.com/ouyangxiaobai/health-appointment-vue) 共用基础框架，本版调整了预约控制器、门户页面和管理端注册流程，数据库名为 health。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 个人健康服务首页

![个人健康服务首页](docs/1.png)

### 科室浏览

![科室浏览](docs/2.png)

### 用户登录

![用户登录](docs/3.png)

### 后台查询

![后台查询](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 15 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE health CHARACTER SET utf8mb4;
USE health;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven。在 [config.properties](src/main/resources/config.properties) 设置 jdbc_url、jdbc_username 和 jdbc_password。运行 `mvn clean package`，将 target/ssm50460.war 部署到 Tomcat 8.5，门户位于 front/index.html。进入 [管理端目录](src/main/webapp/admin/package.json) 执行 `npm install` 和 `npm run serve`，核对接口前缀与部署路径。固定密码重置已关闭，地图需自行配置密钥。 涉及 AES 工具类时，需在本机设置 keyBytes 与 keyBytesOut 两个环境变量，使用独立的 16 字节测试值。

若 Tomcat 使用 8080 端口，部署上下文设为 `/ssm50460`，访问 `http://localhost:8080/ssm50460/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

先配置测试科室和虚构医生，再增加一个出诊时段并提交预约。查看后台记录，确认医生与时间匹配。不要使用真实患者数据。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
