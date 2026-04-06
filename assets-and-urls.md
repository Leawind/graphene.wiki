# 资源与地址

Graphene 提供基于句柄作用域的 URL 辅助方法，用于从你的模组命名空间加载 Web 资源，也可以选择通过运行时 HTTP 服务器加载。

## URL 辅助方法

App 协议 (`app://`):
- `grapheneHandle.appAssets().asset(path)`

Classpath 协议 (`classpath:///`):
- `GrapheneClasspathUrls.asset(namespace, path)`
- `grapheneHandle.classpathAssets().asset(path)`

Classpath 共享资源的运行时 HTTP 地址:
- `grapheneHandle.httpAssets().asset(path)`

当前模组挂载路由的运行时 HTTP 地址:
- `grapheneHandle.httpUrl(path)`

使用示例:

```java
String appUrl = grapheneHandle.appAssets().asset("web/index.html");
// 结果: app://assets/my-mod-id/web/index.html

String classpathUrl = GrapheneClasspathUrls.asset("my-mod-id", "web/index.html");
// 结果: classpath:///assets/my-mod-id/web/index.html

String classpathHttpUrl = grapheneHandle.httpAssets().asset("web/index.html");
// 结果: http://127.0.0.1:<端口号>/assets/my-mod-id/web/index.html

String mountedHttpUrl = grapheneHandle.httpUrl("web/index.html");
// 结果: http://127.0.0.1:<端口号>/mods/my-mod-id/web/index.html
```

## 资源目录结构

标准资源布局:

```text
src/client/resources/
  assets/
    my-mod-id/
      web/
        index.html
        app.js
        styles.css
        images/logo.png
```

加载资源文件:

```java
String url = grapheneHandle.appAssets().asset("web/index.html");
```

## HTML 内的相对路径

如果页面通过 `app://assets/my-mod-id/web/index.html` 加载，相对引用会自动正确解析:

```html
<link rel="stylesheet" href="styles.css">
<script src="app.js"></script>
<img src="images/logo.png" alt="logo">
```

## URL 标准化

Graphene 在解析 Classpath 资源前会对 `app://` 和 `classpath:///` 资源请求进行标准化处理。
你也可以使用 `GrapheneClasspathUrls.normalizeResourcePath(url)` 方法手动处理公开 Classpath URL:

处理步骤:
1. 验证协议格式
2. 移除查询参数和片段标识符
3. 解码 URL 编码的路径段
4. 返回标准化的 Classpath 资源路径

示例:
- 输入: `classpath:///assets/graphene-ui/a%20b.html?x=1#top`
- 输出: `assets/graphene-ui/a b.html`

## MIME 类型

Graphene 内置支持 HTML、CSS、JS、JSON、图片、字体和 WASM 等常见文件的 MIME 类型解析。
未知扩展名的文件默认使用 `text/plain` 类型。

## HTTP 模式

通过 `GrapheneContainerConfig` 启用 HTTP 模式:

```java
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

GrapheneHandle graphene = GrapheneCore.handle(MyModClient.class);

String classpathHttpUrl = graphene.httpAssets().asset("web/index.html");
String mountedHttpUrl = graphene.httpUrl("web/index.html");
```

重要行为说明:

- HTTP 服务器未运行时调用 `graphene.httpAssets().asset(...)` 和 `graphene.httpUrl(...)` 会抛出 `IllegalStateException` 异常
- `graphene.httpAssets().asset(...)` 始终指向 `/assets/<模组ID>/...` 下的共享 Classpath 资源
- `graphene.httpUrl(...)` 指向 `/mods/<模组ID>/...` 下的模组挂载路由
- 挂载 HTTP 请求的解析顺序:
  1. 文件系统 (`fileRoot/请求路径`)
  2. Classpath 回退路径 `assets/<模组ID>/<请求路径>`
  3. 可选的 SPA 单页应用回退

## 最佳实践

- 将 Web 资源放在 `assets/<模组ID>/web/...` 目录下
- 使用句柄或 `GrapheneClasspathUrls` 辅助方法，避免手动拼接字符串
- 保持文件名小写并明确使用文件扩展名
- 访问模组挂载内容优先使用 `grapheneHandle.httpUrl(...)`，访问共享 Classpath 资源使用 `grapheneHandle.httpAssets().asset(...)`

---

下一篇：[生命周期](lifecycle.md)