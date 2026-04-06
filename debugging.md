# 调试指南

本页面介绍 Graphene 集成开发中最实用的诊断工具。

## 远程开发者工具

远程调试功能默认禁用，需要显式配置启用:

```java
GrapheneConfig config = GrapheneConfig.builder()
        .global(GrapheneGlobalConfig.builder()
                .remoteDebugging(GrapheneRemoteDebugConfig.builder()
                        .randomPort()
                        .allowedOrigins("https://chrome-devtools-frontend.appspot.com")
                        .build())
                .build())
        .build();

GrapheneCore.register(MyModClient.class, config);
```

运行时状态查询:

```java
int port = GrapheneCore.runtime().getRemoteDebuggingPort();
if (port > 0) {
    String endpoint = "http://127.0.0.1:" + port + "/json";
}
```

端口值说明:
- `-1`: 远程调试已禁用
- `> 0`: 正在使用的调试端口

在浏览器中打开 `http://127.0.0.1:<端口号>/json` 即可选择目标页面附加 DevTools。

![开发者工具目标页面](images/devtools-targets.png)

## 仓库内置调试界面

在本仓库的调试模组中:

- 按下 `F10` 打开 `GrapheneBrowserDebugScreen` 调试界面
- 使用导航控件和 `DevTools` 按钮
- 通过内置测试页面测试桥接与页面行为

常用内置示例页面:

- `app://assets/graphene-ui-debug/graphene_test/pages/welcome.html`
- `app://assets/graphene-ui-debug/graphene_test/pages/tests.html`
- `app://assets/graphene-ui-debug/graphene_test/pages/js-bridge.html`
- `app://assets/graphene-ui-debug/graphene_test/pages/automated-tests.html`

也可以使用对应的 Classpath 地址访问。

![调试界面概览](images/debug-screen-overview.png)

## 日志系统

Graphene 通过 JVM 属性 `graphene.debug` 支持基于包前缀的调试日志选择器。

使用示例:

- `-Dgraphene.debug=*`
- `-Dgraphene.debug=tytoo.grapheneui.internal.bridge`
- `-Dgraphene.debug=tytoo.grapheneui.internal.cef,tytoo.grapheneuidebug`

选择器行为:

- `*` 启用所有 Graphene 调试日志
- 逗号分隔的包前缀会启用匹配包/子包的日志

调试运行便捷命令:

- `./gradlew runDebugClient -PgrapheneDebug=*`
- `./gradlew runDebugClient -PgrapheneDebug=tytoo.grapheneui.internal.bridge`

当为 `runDebugClient` 设置 `-PgrapheneDebug=...` 参数时，运行配置会自动启用 `fabric.log.level=debug`。

## 快速检查清单

- 运行时启动后 `GrapheneCore.isInitialized()` 返回 `true`
- 运行时就绪后 `GrapheneCore.runtime().isInitialized()` 返回 `true`
- 页面控制台中存在 `globalThis.grapheneBridge` 全局对象
- 页面桥接引导完成后 `bridge.onReady(...)` 监听器会被触发

## API 说明

`GrapheneCore.LOGGER` 不属于公开 API。
在你的模组代码中请使用类本地的 SLF4J 日志记录器。

---

下一篇：[高级渲染表面](advanced-surface.md)