# 共享运行时 API

Graphene 使用多消费者共享注册模型。
本页面总结当前 API 结构与配置合并行为。

## 注册模型

每个消费者在首次使用 Graphene 之前进行注册，之后可以通过锚类获取对应的作用域 `GrapheneHandle` 实例。

```java
GrapheneCore.register(
        MyModClient.class,
        GrapheneConfig.builder()
                .container(GrapheneContainerConfig.builder()
                        .http(GrapheneHttpConfig.builder().randomPortInRange(20_000, 20_050).build())
                        .build())
                .global(GrapheneGlobalConfig.builder()
                        .extensionFolder("./extensions/my-mod")
                        .remoteDebugging(GrapheneRemoteDebugConfig.builder()
                                .randomPort()
                                .allowedOrigins("https://chrome-devtools-frontend.appspot.com")
                                .build())
                        .build())
                .build()
);

GrapheneHandle graphene = GrapheneCore.handle(MyModClient.class);
```

入口方法:

- `GrapheneCore.register(Class<?> anchorClass)`
- `GrapheneCore.register(Class<?> anchorClass, GrapheneConfig config)`
- `GrapheneCore.handle(Class<?> anchorClass)`

## 配置分离

`GrapheneConfig` 由两部分组成:

- `GrapheneContainerConfig`: 每个消费者独立的配置
- `GrapheneGlobalConfig`: 对共享运行时的配置贡献

典型使用场景:
- 容器配置: 当前模组的 HTTP 挂载行为
- 全局配置: JCEF 路径、扩展、远程调试、文件系统访问权限

## 初始化时机

- 消费者应当在 `onInitializeClient()` 方法中进行注册
- 注册入口会在第一次客户端 tick 之前关闭
- 当至少有一个消费者已注册时，运行时会在第一次客户端 tick 之前自动启动
- 必要时仍支持第一次使用 Graphene 时延迟启动
- 在任何消费者注册前使用 Graphene 会抛出 `IllegalStateException` 异常

## 配置合并规则

合并所有消费者的全局配置贡献时:

- `jcefDownloadPath`: 所有显式设置的值必须完全一致
- `remoteDebugging`: 所有显式设置的值必须完全一致
- `fileSystemAccessMode`: 只要有一个模组允许则全局允许
- `extensionFolder`: 对所有模组的配置进行并集合并

合并所有消费者的 HTTP 容器配置时:

- `bindHost`、`baseUrlScheme` 和端口绑定策略必须一致
- `fileRoot` 配置属于每个模组私有
- `spaFallback` 配置属于每个模组私有

配置冲突会抛出 `IllegalStateException` 异常，并明确指出冲突的消费者。

## 句柄辅助方法

`GrapheneHandle` 提供以下方法:

- `id()`: 解析得到的消费者模组 ID
- `config()`: 当前消费者的完整配置
- `containerConfig()`: 当前消费者的容器配置
- `globalConfig()`: 当前消费者贡献的全局配置
- `effectiveGlobalConfig()`: 所有注册消费者合并后的全局配置
- `runtime()`: 共享 Graphene 运行时视图

```java
String appUrl = graphene.appAssets().asset("web/index.html");
String classpathUrl = graphene.classpathAssets().asset("web/index.html");
String classpathHttpUrl = graphene.httpAssets().asset("web/index.html");
String mountedHttpUrl = graphene.httpUrl("web/index.html");
```

相关静态辅助方法:

```java
GrapheneClasspathUrls.assets("my-mod-id").asset("web/index.html");
```

对于 App 协议和 HTTP 地址，建议优先使用上面展示的消费者作用域 `GrapheneHandle` 辅助方法。