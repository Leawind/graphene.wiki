# Graphene 概述

Graphene 是一个面向 Minecraft `1.21.11` Fabric 模组的客户端 UI 库。
它通过 JCEF 内嵌 Chromium 浏览器，让你可以在 Minecraft 界面中渲染 HTML/CSS/JS 页面，并通过桥接机制与 Java 代码进行通信。

![Graphene 演示](images/demo.png)

## 核心概念

- `GrapheneCore`：注册入口与运行时核心
- `GrapheneHandle`：由 `GrapheneCore.register(...)` 返回的模组作用域句柄
- `GrapheneConfig`：顶层配置，分为容器配置与全局配置两部分
- `GrapheneContainerConfig`：每个模组独立的配置，例如 HTTP 挂载行为
- `GrapheneGlobalConfig`：全局共享运行时配置，例如 JCEF 路径、远程调试、扩展与文件访问权限
- `GrapheneRuntime`：运行时状态（`isInitialized` 初始化状态、远程调试端口、HTTP 服务器状态）
- `GrapheneHttpServer`：运行时 HTTP 服务器视图（`isRunning` 运行状态、主机、端口、基础地址）
- `BrowserSurface`：离屏浏览器渲染表面，支持渲染、导航、尺寸调整与输入事件映射
- `GrapheneWebViewWidget`：封装了 `BrowserSurface` 的 Minecraft 原生控件
- `GrapheneBridge`：Java 与 JavaScript 之间的事件/请求消息桥接

## 运行时模型

Graphene 使用共享运行时注册模型：

1. 每个模组调用一次 `GrapheneCore.register(MyModClient.class)` 或 `GrapheneCore.register(MyModClient.class, config)` 进行注册
2. Graphene 会根据传入的锚类自动解析对应的 Fabric 模组 ID
3. Graphene 会合并所有已注册模组的全局配置项
4. 运行时初始化会在以下时机自动执行：
   - 游戏启动后第一次客户端 tick 之前，当至少有一个模组已注册时自动初始化
   - 如果启动阶段未完成初始化，则在第一次使用 Graphene 功能时延迟初始化

如果在未注册任何模组的情况下使用 Graphene API，会抛出 `IllegalStateException` 异常提示你需要先进行注册。

## 典型使用流程

1. 在 `ClientModInitializer` 中注册你的模组并保存返回的 `GrapheneHandle` 实例
2. 创建 `GrapheneWebViewWidget` 或 `BrowserSurface` 实例
3. 加载页面资源，可以使用 `app://assets/...`、`classpath:///assets/...`、HTTP `/assets/...` 路由，或者你自己挂载的 `/mods/<模组ID>/...` 路由
4. 桥接引导脚本会被自动注入到页面中
5. JavaScript 端会发送 `ready` 就绪事件
6. Java 与 JS 之间即可开始双向事件交互与请求调用

## 下一步

- 安装配置与依赖管理：[安装指南](installation.md)
- 快速上手第一个界面集成：[快速开始](quickstart.md)
- Java 与 JS 通信协议：[桥接机制](bridge.md)
- 高级渲染与尺寸控制：[高级渲染表面](advanced-surface.md)

---

下一篇：[安装指南](installation.md)