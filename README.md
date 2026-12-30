# SpringMVC-Demo

纯手工导入 JAR 包搭建的传统 Spring MVC（4.3.18.RELEASE）入门示例项目。

## 目录结构

```text
.
├── lib/                   # Spring 4.3.18、commons-logging、servlet-api 等依赖 JAR
├── src/com/               # Controller 与业务源码
└── web/
    ├── WEB-INF/           # web.xml 及 Spring MVC 配置文件
    ├── images/            # 静态图片
    └── index.jsp          # 默认首页
```

## 运行方式

在 IDE（如 IntelliJ IDEA / Eclipse）中配置 Tomcat 与 `web/` 目录为 Web 根路径后部署启动。
