# 生命周期

理解 Graphene 的生命周期规则可以避免桥接状态过期和浏览器资源泄漏。

## 运行时生命周期

- 在 `onInitializeClient()` 方法中为每个模组调用 `GrapheneCore.register(...)` 进行注册
- 注册需要指定锚类，Graphene 会在第一次客户端 tick 之前关闭注册入口
- 允许重复注册同一个消费者，但配置必须完全一致
- 为同一个消费者使用不同配置注册会抛出 `IllegalStateException` 异常
- 当至少有一个消费者已注册时，运行时会在第一次客户端 tick 之前自动初始化
- 运行时也可以在第一次调用 `GrapheneCore.runtime()` 或创建第一个渲染表面时延迟初始化

如果没有注册任何消费者，第一次使用 Graphene API 会抛出 `IllegalStateException` 异常。

## 共享配置合并生命周期

在运行时初始化之前，Graphene 会合并所有已注册模组的全局配置贡献:

- `jcefDownloadPath` 或 `remoteDebugging` 配置冲突会导致启动失败
- `extensionFolder` 配置会进行并集合并
- `fileSystemAccessMode` 只要有一个模组请求 `ALLOW` 就会启用，否则默认为 `DENY`

HTTP 服务器配置从每个模组的容器配置中合并:

- 当多个模组启用 HTTP 服务时，`bindHost`、`baseUrlScheme` 和端口绑定策略必须一致
- `fileRoot` 和 `spaFallback` 配置属于每个模组私有，相互隔离

## 渲染表面与控件生命周期

- `GrapheneWebViewWidget` 拥有一个 `BrowserSurface` 实例
- 控件创建时会自动注册所有权以便后续自动清理
- `close()` 方法会移除控件跟踪并关闭该控件所有者名下的所有渲染表面

`BrowserSurface.close()` 方法按顺序执行以下操作:

1. 注销所有者登记
2. 清理加载监听器作用域
3. 分离桥接连接
4. 关闭浏览器实例

## 界面自动关闭机制

`ScreenMixin` 会跟踪 Graphene Web 视图，并默认在 `Screen.onClose()` 被调用时自动关闭它们。

启用自动关闭时的清理流程:

1. 关闭所有被跟踪的 `GrapheneWebViewWidget` 实例
2. 关闭该界面所有者名下的所有渲染表面
3. 清除控件跟踪记录

## 禁用自动关闭

如果你需要在界面切换时保持长生命周期的渲染表面:

```java
import tytoo.grapheneui.api.screen.GrapheneScreens;

GrapheneScreens.setWebViewAutoCloseEnabled(screen, false);
```

禁用自动关闭后，你必须手动关闭控件和渲染表面。

## 桥接生命周期

- 当页面导航或开始加载时，桥接就绪状态会重置
- 页面切换时未完成的 Java 请求会失败
- 页面加载完成后，Graphene 会自动注入桥接脚本
- 渲染过程中会在必要时重试引导脚本注入
- 当 JS 端发送 `ready` 信号时，Java 端队列中的外发消息会被刷新，`onReady` 监听器会被执行
- 桥接关闭时，所有监听器、处理器、消息队列和未完成请求都会被清理

## 订阅生命周期

以下对象需要显式进行资源清理:

- `GrapheneBridgeSubscription`
- `BrowserSurface.Subscription`（加载监听器）

两者都支持 try-with-resources 语法。

---

下一篇：[调试指南](debugging.md)