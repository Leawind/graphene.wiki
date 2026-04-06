# 桥接机制

`GrapheneBridge` 是 Graphene 中 Java 与网页 JavaScript 之间的消息通信层。

- Java API: 每个 `BrowserSurface` 或 `GrapheneWebViewWidget` 都提供 `GrapheneBridge` 实例
- JS API: 页面中会自动注入 `globalThis.grapheneBridge` 全局对象

## 消息模型

- `event`: 发送即忘模式，在指定通道上发送单向消息
- `request`: 请求/响应模式，支持成功或错误返回
- `ready`: JS 端启动握手信号，标志桥接已准备就绪

## Java API

获取桥接实例:

```java
GrapheneBridge bridge = webView.bridge();
```

订阅事件与请求:

```java
GrapheneBridgeSubscription readySub = bridge.onReady(() -> {
    // 页面的 JS 桥接已准备就绪
});

GrapheneBridgeSubscription eventSub = bridge.onEvent("chat:ping", (channel, payloadJson) -> {
    // payloadJson 是 JSON 格式字符串
});

GrapheneBridgeSubscription requestSub = bridge.onRequest("math:add", (channel, payloadJson) -> {
    return CompletableFuture.completedFuture("{\"result\":42}");
});
```

从 Java 端发送消息:

```java
bridge.emit("chat:ping", "{\"text\":\"hello\"}");

CompletableFuture<String> responseFuture = bridge.request("math:add", "{\"a\":10,\"b\":32}");
responseFuture.thenAccept(responseJson -> {
    // responseJson 是来自 JS 的 JSON 响应
});
```

提供了类型安全的 JSON 辅助方法:

- `emitJson(channel, payloadObject)`
- `requestJson(channel, payloadObject, responseType)`
- `onEventJson(channel, payloadType, listener)`
- `onRequestJson(channel, requestType, handler)`

## JavaScript API

注入的全局对象提供以下方法:

- `on(channel, listener)` 订阅事件，返回取消订阅函数
- `off(channel, listener)` 取消事件订阅
- `handle(channel, handler)` 注册请求处理器，返回取消注册函数
- `emit(channel, payload)` 发送事件，返回 Promise
- `request(channel, payload)` 发送请求，返回 Promise

```js
const bridge = globalThis.grapheneBridge;

const off = bridge.on("chat:ping", (payload) => {
  console.log("收到 Java 事件", payload);
});

const unhandle = bridge.handle("math:add", (payload) => {
  return { result: Number(payload.a) + Number(payload.b) };
});

await bridge.emit("chat:pong", { ok: true });
const result = await bridge.request("math:add", { a: 1, b: 2 });

off();
unhandle();
```

## 就绪状态与页面导航

- Java 端外发消息会在 JS 发送 `ready` 信号前进行队列缓存
- `onReady` 会在队列刷新完成后触发
- 当页面导航或重新加载时，就绪状态会重置，未完成的 Java 请求会失败
- 当桥接关闭或分离时，所有处理器、队列状态和未完成请求都会被清理

## 错误代码

桥接请求失败时可能返回的通用错误码:

- `handler_not_found` 未找到对应的处理器
- `java_handler_error` Java 处理器执行错误
- `js_handler_error` JS 处理器执行错误
- `invalid_request` 无效的请求格式
- `invalid_response` 无效的响应格式
- `bridge_error` 桥接内部错误

Java 端请求失败会抛出 `GrapheneBridgeRequestException` 异常（包含 `getCode`、`getRequestId`、`getChannel` 方法）。
JS 端 Promise 被拒绝时包含 `error.code` 属性（如可用）。

## 通道与载荷规则

- 通道名称不能为空或空白字符串
- Java 端事件/请求载荷必须是 JSON 字符串
- JS 端载荷是普通 JavaScript 值，由桥接自动序列化
- Java 端使用无效 JSON 载荷会抛出 `IllegalArgumentException` 异常

## 鼠标侧键桥接

Graphene 还会注入 `globalThis.grapheneMouse` 用于支持鼠标侧键（按钮编号 `3` 到 `7`，对应 GLFW 按钮 4 到 8）。

- 事件通道: `graphene:mouse:button`
- 状态查询通道: `graphene:mouse:state`
- 事件载荷格式: `{ button: number, pressed: boolean, released: boolean }`

```js
const mouse = globalThis.grapheneMouse;

const unsubscribe = mouse.on((event) => {
  if (event.button === mouse.BUTTON_4 && event.pressed) {
    console.log("侧键 4 被按下");
  }
});

const isButton8Down = mouse.isPressed(mouse.BUTTON_8);
const snapshot = mouse.snapshot();

unsubscribe();
```

`snapshot()` 方法返回 `eventCount` 事件计数、`lastEvent` 最后事件和 `pressedButtons` 按下按钮集合。

## 资源清理

当不再需要监听器时请取消订阅:

```java
readySub.unsubscribe();
eventSub.unsubscribe();
requestSub.unsubscribe();
```

`GrapheneBridgeSubscription` 实现了 `AutoCloseable` 接口，支持 try-with-resources 语法。

---

下一篇：[资源与地址](assets-and-urls.md)