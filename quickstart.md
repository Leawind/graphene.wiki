# 快速开始

本指南将演示在 Minecraft 界面中渲染 Web UI 的最简流程。

## 1) 客户端初始化阶段注册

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

如需自定义配置，请使用 `GrapheneCore.register(MyModClient.class, GrapheneConfig)`。
之后可以通过 `GrapheneCore.handle(MyModClient.class)` 获取作用域句柄。

## 2) 使用 `GrapheneWebViewWidget` 创建界面

```java
package com.example.mymod.client.screen;

import com.example.mymod.MyModClient;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.network.chat.Component;
import tytoo.grapheneui.api.GrapheneCore;
import tytoo.grapheneui.api.widget.GrapheneWebViewWidget;

public final class MyWebScreen extends Screen {
    private GrapheneWebViewWidget webView;

    public MyWebScreen() {
        super(Component.literal("我的 Web 界面"));
    }

    @Override
    protected void init() {
        int margin = 8;
        int webX = margin;
        int webY = margin;
        int webWidth = width - margin * 2;
        int webHeight = height - margin * 2;

        String url = GrapheneCore.handle(MyModClient.class).appAssets().asset("web/index.html");
        webView = new GrapheneWebViewWidget(this, webX, webY, webWidth, webHeight, Component.empty(), url);
        addRenderableWidget(webView);
    }
}
```

注意事项:

- 该控件会自动管理浏览器表面的渲染与输入事件转发
- `ScreenMixin` 默认会在界面关闭时自动释放关联的 Web 视图资源

## 3) 按命名空间放置资源文件

标准目录结构:

```text
src/client/resources/
  assets/
    my-mod-id/
      web/
        index.html
        app.js
        styles.css
```

加载资源文件:

```java
String url = GrapheneCore.handle(MyModClient.class).appAssets().asset("web/index.html");
```

本仓库调试模组的示例页面地址:

```java
String url = GrapheneCore.handle(GrapheneDebugClient.class).appAssets().asset("graphene_test/pages/welcome.html");
```

## 4) 打开界面

在任意客户端上下文中打开界面，例如按键绑定处理、命令回调或 tick 钩子中。
例如在暴露了 `client` 参数的 Fabric 回调中:

```java
client.setScreen(new MyWebScreen());
```

## 5) 可选: 启用远程调试

替换第一步中的默认注册代码:

```java
import tytoo.grapheneui.api.config.GrapheneConfig;
import tytoo.grapheneui.api.config.GrapheneGlobalConfig;
import tytoo.grapheneui.api.config.GrapheneRemoteDebugConfig;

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

查询运行时状态:

```java
int debugPort = GrapheneCore.runtime().getRemoteDebuggingPort();
// 禁用时返回 -1，启用时返回实际端口号
```

## 6) 可选: 启用 HTTP 模式

替换第一步中的默认注册代码:

```java
import tytoo.grapheneui.api.config.GrapheneConfig;
import tytoo.grapheneui.api.config.GrapheneContainerConfig;
import tytoo.grapheneui.api.config.GrapheneHttpConfig;

GrapheneConfig config = GrapheneConfig.builder()
        .container(GrapheneContainerConfig.builder()
                .http(GrapheneHttpConfig.builder()
                        .bindHost("127.0.0.1")
                        .randomPortInRange(20_000, 21_000)
                        .fileRoot("C:/dev/my-ui-dist")
                        .spaFallback("/assets/my-mod-id/web/index.html")
                        .build())
                .build())
        .build();

GrapheneCore.register(MyModClient.class, config);

String classpathHttpUrl = GrapheneCore.handle(MyModClient.class).httpAssets().asset("web/index.html");
String mountedHttpUrl = GrapheneCore.handle(MyModClient.class).httpUrl("web/index.html");
```

`handle.httpUrl("...")` 的资源解析顺序:

1. `<fileRoot>/<请求路径>`
2. Classpath 中的 `assets/<模组ID>/<请求路径>`
3. 可选的 `spaFallback` 单页应用回退路径

`handle.httpAssets().asset(...)` 始终指向 Classpath 下 `/assets/<模组ID>/...` 的共享资源。

当你需要通过 `fileRoot(...)` 进行文件系统优先的开发时使用 `handle.httpUrl(...)`，当你只需要 Classpath 共享资源时使用 `handle.httpAssets().asset(...)`。

---

下一篇：[桥接机制](bridge.md)