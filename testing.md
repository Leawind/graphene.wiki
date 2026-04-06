# 测试指南

Graphene 提供两层实用的验证体系:

- `src/test/java/...` 目录下的单元测试
- 调试模组中的游戏内调试流程

## 单元测试覆盖范围

当前包含的测试类:

- `GrapheneBridgeJsonApiTest`
- `GrapheneBridgeMessageCodecTest`
- `GrapheneBridgeOutboundQueueTest`
- `GrapheneAppUrlsTest`
- `GrapheneClasspathUrlsTest`
- `GrapheneHttpUrlsTest`
- `GrapheneHttpConfigTest`
- `GrapheneConfigTest`
- `GrapheneHttpServerRuntimeTest`
- `GrapheneMimeTypesTest`
- `BrowserSurfaceViewportMapperTest`
- `GrapheneDebugLogSelectorTest`
- `GrapheneLinuxKeyEventPlatformResolverTest`

这些测试覆盖了桥接序列化与路由行为、URL/路径标准化、HTTP 服务器行为、MIME 类型检测、视口/输入映射以及调试日志选择器解析。

## 游戏内调试验证

使用调试客户端与内置测试页面进行端到端行为验证:

1. 执行 `./gradlew runDebugClient` 启动调试客户端
2. 按下 `F10` 打开 `GrapheneBrowserDebugScreen` 调试界面
3. 访问 `graphene_test/pages/tests.html` 和 `graphene_test/pages/automated-tests.html`
4. 通过页面 UI 触发桥接交互和自动化测试运行

`automated-tests.html` 页面会通过桥接调用 Java 端调试运行器（`debug:tests:run`）并展示测试通过/失败结果。

## 常用命令

在仓库根目录执行:

```bash
./gradlew compileJava          # 编译 Java 代码
./gradlew test                 # 运行所有单元测试
./gradlew build                # 完整构建
./gradlew runDebugClient       # 启动调试客户端
./gradlew runDebugClient -PgrapheneDebug=*                          # 启用全部调试日志
./gradlew runDebugClient -PgrapheneDebug=tytoo.grapheneui.internal.bridge  # 仅启用桥接模块调试日志
```

进行日志验证时，请分别在不使用 `-PgrapheneDebug` 参数和使用选择器参数的情况下各运行一次进行对比。

## 开发新功能时的测试规范

保持测试聚焦且结果可复现:

- 桥接协议变更: 编写编解码器/路由/请求生命周期测试
- 渲染/输入计算: 编写映射器/状态测试
- 生命周期行为: 覆盖导航/关闭/未完成请求等边界情况

对于面向桥接的功能，建议同时提供:

1. 针对核心逻辑的单元测试
2. 调试页面/手动验证用于集成行为测试

---

返回: [项目概述](overview.md)