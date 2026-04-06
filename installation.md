# 安装指南

Graphene 作为 Fabric 模组发布在 Maven Central 仓库。
推荐的集成方式是将 Graphene 作为独立运行时模组进行依赖。

## 1) 依赖坐标

- 组织名: `io.github.trethore`
- 构件名: `graphene-ui`
- 版本号: `<version>`

Maven Central 构件路径:

- `https://repo1.maven.org/maven2/io/github/trethore/graphene-ui/<version>/`

发布版本:

- `https://github.com/trethore/graphene/releases`

## 2) Gradle 配置（推荐方式）

在你的模组 `build.gradle.kts` 文件中添加:

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    modImplementation("io.github.trethore:graphene-ui:<version>")
}
```

在 `fabric.mod.json` 文件中声明 Graphene 为依赖项:

```json
{
  "depends": {
    "graphene-ui": ">=<version>"
  }
}
```

运行时部署方式:

1. 发布你的模组
2. 将 `graphene-ui-<version>.jar` 安装到同一个 `mods/` 目录下

## 3) 可选 Jar-In-Jar 内嵌模式

如果你需要发布单一可执行 Jar 文件，可以选择内嵌 Graphene:

```kotlin
dependencies {
    modImplementation("io.github.trethore:graphene-ui:<version>")
    include("io.github.trethore:graphene-ui:<version>")
}
```

权衡考虑:

- 如果多个模组内嵌了不同版本的 Graphene，更容易出现版本冲突
- 用户不应该同时安装内嵌版和独立版的 Graphene

## 4) 注册你的模组

在客户端初始化阶段调用一次 `GrapheneCore.register(...)`。
之后可以通过 `GrapheneCore.handle(MyModClient.class)` 获取你的模组作用域句柄。

```java
package com.example.mymod;

import net.fabricmc.api.ClientModInitializer;
import tytoo.grapheneui.api.GrapheneCore;

public final class MyModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        GrapheneCore.register(MyModClient.class);
    }
}
```

如果重复注册同一个消费者，配置必须保持完全一致。
使用不同配置重复注册同一个消费者会抛出 `IllegalStateException` 异常。

## 5) 可选运行时配置

`GrapheneConfig` 分为两部分:

- `GrapheneContainerConfig`: 当前模组的私有配置
- `GrapheneGlobalConfig`: 当前模组对共享 Graphene 运行时的配置贡献

```java
import java.nio.file.Path;
import net.fabricmc.api.ClientModInitializer;
import tytoo.grapheneui.api.GrapheneCore;
import tytoo.grapheneui.api.config.GrapheneConfig;
import tytoo.grapheneui.api.config.GrapheneContainerConfig;
import tytoo.grapheneui.api.config.GrapheneGlobalConfig;
import tytoo.grapheneui.api.config.GrapheneHttpConfig;
import tytoo.grapheneui.api.config.GrapheneRemoteDebugConfig;

public final class MyModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        GrapheneConfig config = GrapheneConfig.builder()
                .container(GrapheneContainerConfig.builder()
                        .http(GrapheneHttpConfig.builder()
                                .bindHost("127.0.0.1")
                                .randomPortInRange(20_000, 21_000)
                                .fileRoot(Path.of("C:/dev/my-ui-dist"))
                                .spaFallback("/assets/my-mod-id/web/index.html")
                                .build())
                        .build())
                .global(GrapheneGlobalConfig.builder()
                        .jcefDownloadPath(Path.of("./graphene-jcef"))
                        .extensionFolder(Path.of("./config/my-mod/extensions"))
                        .remoteDebugging(GrapheneRemoteDebugConfig.builder()
                                .randomPort()
                                .allowedOrigins("https://chrome-devtools-frontend.appspot.com")
                                .build())
                        .allowFileSystemAccess()
                        .build())
                .build();

        GrapheneCore.register(MyModClient.class, config);
    }
}
```

注意事项:

- `jcefDownloadPath(...)` 是基础目录。Graphene 会在其下创建 `<jcef-mvn-version>/<平台>` 子目录进行安装
- 如果没有任何模组配置 HTTP 服务，`GrapheneRuntime.httpServer().isRunning()` 会返回 `false`
- 如果未配置远程调试，`GrapheneRuntime.getRemoteDebuggingPort()` 会返回 `-1`

## 6) 共享配置合并规则

Graphene 在运行时初始化前会合并所有已注册模组的全局配置贡献:

- `GrapheneGlobalConfig.jcefDownloadPath(...)`: 所有显式设置的值必须完全一致
- `GrapheneGlobalConfig.remoteDebugging(...)`: 所有显式设置的值必须完全一致
- `GrapheneGlobalConfig.extensionFolder(...)`: 对所有模组的配置进行并集合并
- `GrapheneGlobalConfig.fileSystemAccessMode(...)`: 只要有一个模组请求允许，就会启用文件系统访问

HTTP 服务器配置通过每个模组的 `GrapheneContainerConfig.http(...)` 单独贡献:

- 使用 HTTP 服务的所有模组的 `bindHost`、`baseUrlScheme` 和端口选择策略必须一致
- `fileRoot` 和 `spaFallback` 配置属于每个模组私有，不会相互影响

配置冲突会在启动时抛出 `IllegalStateException` 异常，并明确指出冲突的两个模组。

## 7) 兼容性基线

当前仓库支持的运行环境:

- Minecraft `1.21.11`
- Fabric Loader `0.18.4`
- Fabric API `0.141.3+1.21.11`
- Java `21`

---

下一篇：[快速开始](quickstart.md)