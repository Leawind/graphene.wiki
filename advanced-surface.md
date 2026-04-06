# 高级渲染表面

`BrowserSurface` 提供对渲染、尺寸、视口裁剪、导航和桥接访问的直接控制。

## 构建器选项

- `url(String)` 初始加载地址，默认为 `about:blank`
- `transparent(boolean)` 离屏渲染透明度，默认为 `true`
- `surfaceSize(int, int)` 逻辑渲染尺寸
- `resolution(int, int)` 显式指定浏览器像素分辨率
- `autoResolution()` 分辨率自动跟随表面尺寸和窗口缩放比例
- `viewBox(int, int, int, int)` 裁剪源内容区域
- `client(CefClient)` 自定义 CEF 客户端
- `requestContext(CefRequestContext)` 自定义 CEF 请求上下文
- `requestContextCustomizer(Consumer<CefRequestContext>)` 在使用前修改请求上下文
- `renderer(GrapheneRenderer)` 自定义渲染器
- `config(BrowserSurfaceConfig)` 浏览器设置配置
- `maxFps(int)` 无窗口渲染帧率快捷设置
- `settingsCustomizer(Consumer<CefBrowserSettings>)` 修改底层 CEF 设置
- `owner(Object)` 注册所有者以支持生命周期自动清理

当对同一个 `BrowserSurfaceConfig` 或 `BrowserSurface.Builder` 多次设置 `maxFps(...)` 时，Graphene 会保留最大的显式设置值。

## 尺寸模式

固定分辨率示例:

```java
BrowserSurface surface = BrowserSurface.builder()
        .url("app://assets/my-mod-id/web/index.html")
        .surfaceSize(400, 240)
        .resolution(800, 480)
        .build();
```

自动分辨率示例:

```java
surface.useAutoResolution();
surface.setSurfaceSize(600, 340);
```

## 视口裁剪

```java
surface.setViewBox(100, 50, 300, 200);
```

重置为完整帧:

```java
surface.resetViewBox();
```

## 渲染控制

如果你不使用 `GrapheneWebViewWidget`，需要每一帧调用 `render(...)` 方法:

```java
surface.render(guiGraphics, x, y, width, height);
```

提供了针对 `GuiGraphics` 和 `GrapheneRenderTarget` 的重载方法。
`render(...)` 方法同时会触发桥接引导回退检查和绘制帧更新。

## 导航与状态

`BrowserSurface` 暴露浏览器导航与状态方法:

- `loadUrl`、`reload`、`goBack`、`goForward`
- `currentUrl`、`canGoBack`、`canGoForward`、`isLoading`

## 输入适配器

使用 `BrowserSurfaceInputAdapter` 实现自定义输入管道:

```java
BrowserSurfaceInputAdapter input = new BrowserSurfaceInputAdapter(surface);
input.setFocused(true);

input.mouseMoved(localMouseX, localMouseY, width, height);
input.mouseClicked(button, isDoubleClick, localMouseX, localMouseY, width, height);
input.mouseReleased(button, localMouseX, localMouseY, width, height);
input.mouseDragged(button, localMouseX, localMouseY, width, height);
input.mouseScrolled(localMouseX, localMouseY, scrollY, width, height);
```

同时提供了针对事件对象和原始键值的键盘转发方法。

## 坐标映射辅助方法

手动转发输入时使用:

- `toBrowserPoint(...)`
- `toBrowserX(...)`
- `toBrowserY(...)`

这些方法会应用当前视口设置和渲染尺寸进行坐标转换。

## 所有权与清理

所有者跟踪生命周期:

```java
BrowserSurface surface = BrowserSurface.builder()
        .owner(owner)
        .build();

surface.setOwner(otherOwner);
surface.clearOwner();

surface.close();
```

始终记得关闭你创建的渲染表面。

---

下一篇：[故障排除](troubleshooting.md)