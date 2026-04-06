# 故障排除

常见集成问题与直接解决方案。

## `No Graphene consumer registered`

**现象:**
- 创建渲染表面或使用运行时 API 时抛出 `IllegalStateException` 异常提示未注册 Graphene 消费者。

**可能原因:**
- 使用 Graphene 功能前未进行消费者注册。

**解决方案:**
- 在 `ClientModInitializer` 中调用 `GrapheneCore.register(MyModClient.class)` 进行注册
- 确保注册操作发生在第一次创建 Web 视图或渲染表面之前

## `Graphene consumer registration is closed`

**现象:**
- 游戏启动后调用 `GrapheneCore.register(...)` 抛出异常。

**可能原因:**
- 注册操作发生在 `onInitializeClient()` 之后，或者 Graphene 已经完成初始化。

**解决方案:**
- 仅在 `onInitializeClient()` 方法中进行注册
- 避免在第一次客户端 tick 之后进行延迟或懒加载注册

## 桥接未就绪

**现象:**
- 页面刚加载后发送的 Java 事件/请求看起来被忽略了。

**可能原因:**
- JS 端桥接引导尚未发送 `ready` 就绪信号。

**解决方案:**
- 将初始化消息放在 `bridge.onReady(...)` 回调中发送
- 在 DevTools 中验证 `globalThis.grapheneBridge` 是否已存在

## 请求失败返回 `handler_not_found`

**现象:**
- Java Future 失败或 JS Promise 被拒绝，错误代码为 `handler_not_found`。

**可能原因:**
- 接收端没有注册对应的请求处理器。

**解决方案:**
- JS 调用 Java: 在 Java 端注册 `bridge.onRequest("通道名", ...)`
- Java 调用 JS: 在 JS 端注册 `grapheneBridge.handle("通道名", ...)`
- 检查通道名称拼写是否完全一致

## JSON 格式错误

**现象:**
- 发送 Java 载荷时抛出 `IllegalArgumentException`
- 请求失败返回 `invalid_response` 错误

**可能原因:**
- Java 端发送的载荷/响应不是有效的 JSON 文本。

**解决方案:**
- 从 Java 端发送格式正确的 JSON 字符串
- 优先使用序列化辅助方法 (`emitJson`, `requestJson`, `GrapheneBridgeJson`) 而非手动拼接字符串

## 输入坐标映射异常

**现象:**
- 点击位置偏移，尤其是在使用缩放或裁剪时。

**可能原因:**
- 渲染表面尺寸、控件渲染尺寸和/或视口设置不匹配。

**解决方案:**
- 保持渲染尺寸与 `surfaceSize` 一致
- 重新检查 `setViewBox(...)` 的使用方式
- 自定义输入转发时使用 `toBrowserPoint(...)` 进行坐标转换

## 资源地址 404 或空白页面

**现象:**
- `app://assets/...` 页面无法加载。

**可能原因:**
- 命名空间错误或资源路径不正确。

**解决方案:**
- 验证文件确实存在于 `assets/<模组ID>/...` 路径下
- 使用 `handle.appAssets().asset(...)` 方法生成地址
- 本仓库的调试示例页面请使用 `graphene_test/pages/...` 路径

## `Graphene HTTP server is not running`

**现象:**
- 调用 `handle.httpAssets().asset(...)` 或 `handle.httpUrl(...)` 抛出 `IllegalStateException` 异常。

**可能原因:**
- 未在 `GrapheneContainerConfig` 中配置 HTTP 模式。

**解决方案:**
- 注册时配置 `.container(GrapheneContainerConfig.builder().http(GrapheneHttpConfig.builder() ... .build()).build())`
- 生成 HTTP URL 前先检查 `GrapheneCore.runtime().httpServer().isRunning()`

## HTTP `fileRoot` 不提供更新后的文件

**现象:**
- 使用 `fileRoot(...)` 时 HTTP 请求返回旧内容或 404。

**可能原因:**
- 请求路径与 `fileRoot` 目录结构不匹配
- 文件位于配置的根目录之外

**解决方案:**
- 确认请求路径会解析为 `<fileRoot>/<请求路径>`
- 挂载文件请使用 `/mods/<模组ID>/...` 路径，例如 `handle.httpUrl("web/index.html")`
- 仅当访问 Classpath 共享资源时使用 `/assets/<模组ID>/...` 路径

## 页面导航时未完成请求失败

**现象:**
- 页面切换时正在进行的 Java 请求失败。

**可能原因:**
- Graphene 设计上会在页面变更时主动失败所有未完成请求。

**解决方案:**
- 在下一次 `onReady` 事件后重试请求
- 避免在关键请求执行期间进行页面导航

## 关闭缓慢或 CEF 销毁警告

**现象:**
- 客户端退出缓慢或日志中出现 CEF 销毁警告。

**可能原因:**
- 原生 CEF 关闭延迟和/或存在未释放的活跃渲染表面。

**解决方案:**
- 确保控件和渲染表面被正确关闭
- 关闭期间减少页面长时间运行任务
- 捕获日志并使用最小化界面重现问题

---

下一篇：[测试指南](testing.md)