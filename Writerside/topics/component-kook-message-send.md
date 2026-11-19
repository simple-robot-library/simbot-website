---
switcher-label: Java API 风格
---
# 消息发送

在 KOOK 组件中，主要有两种发送消息的方式。

<include from="component-kook-KookBot.md" element-id="need-help"/>


<list type="decimal">
<li>直接构建并使用 API 发送消息。这是最原始的消息发送方式。</li>
<li>

在使用 simbot 核心库时，配合使用 **消息元素 `Message.Element`** 发送消息。

</li>
</list>

本章介绍原生 API 调用、组件发送入口及其拦截行为。消息元素的用法见 [](component-kook-message-element.md)。

## 使用 API

KOOK API 中用于发送消息的 API 主要就是 **向子频道发送消息** 和 **向用户发送私聊消息**。
它们的 API 封装分别为：

- `SendChannelMessageApi`: [发送频道聊天消息](https://developer.kookapp.cn/doc/http/message#发送频道聊天消息)
- `SendDirectMessageApi`:  [发送私信聊天消息](https://developer.kookapp.cn/doc/http/direct-message#发送私信聊天消息)

<note>

它们可以在 <a href="component-kook-api-list.md" /> 中找到。

</note>

这两个 API 的用法非常接近，但仍有两个区别需要先记住：

<deflist>
<def title="SendChannelMessageApi">

面向频道消息。
支持 `quote`、`nonce`、`tempTargetId`，并在 `4.2.0` 起支持 `templateId`。

</def>
<def title="SendDirectMessageApi">

面向私聊消息。
可通过 `targetId` 或 `chatCode` 两条路径构建请求。

</def>
</deflist>

下面以 `SendChannelMessageApi` 为主说明。

### 仅在API模块使用  {id="only_api"}

当你不依赖其他模块，仅依赖 **_API 模块 `simbot-component-kook-api`_** 时，
你可以使用比较贴合原始的方式直接使用 API。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
val client = HttpClient()
val authorization = "Bot xxxxx"

val api = SendChannelMessageApi.create(
    targetId = "1234567890",
    content = "Hello KOOK"
)

val result = api.requestData(client, authorization)
```

</tab>
<tab title="Java" group-key="Java">

```Java
var client = ApiRequests.createHttpClient();
var authorization = "Bot xxxxx";

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

ApiRequests.requestDataAsync(api, client, authorization)
        .thenAccept(result -> {
            // 发送成功
        });
```
{switcher-key="%ja%"}

```Java
var client = ApiRequests.createHttpClient();
var authorization = "Bot xxxxx";

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

var result = ApiRequests.requestDataBlocking(
        api,
        client,
        authorization
);
```
{switcher-key="%jb%"}

```Java
var client = ApiRequests.createHttpClient();
var authorization = "Bot xxxxx";

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

Mono.fromFuture(() -> ApiRequests.requestDataAsync(api, client, authorization))
        .block();
```
{switcher-key="%jr%"}

</tab>
</tabs>

### 在标准库中使用 {id="use_in_stdlib"}

当你依赖使用 **_标准库模块 `simbot-component-kook-stdlib`_** 时，
标准库提供的 `Bot` 中基本已经包含了请求 API 所需要的基本信息，
因此其会提供一些扩展/辅助方法来简化你的请求逻辑。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
val bot: Bot = ...

val api = SendChannelMessageApi.create(
    targetId = "1234567890",
    content = "Hello KOOK"
)

val result = api.requestDataBy(bot)
```

</tab>
<tab title="Java" group-key="Java">

```Java
Bot bot = ...;

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

BotRequests.requestDataByAsync(api, bot)
        .thenAccept(result -> {
            // 发送成功
        });
```
{switcher-key="%ja%"}

```Java
Bot bot = ...;

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

var result = BotRequests.requestDataByBlocking(api, bot);
```
{switcher-key="%jb%"}

```Java
Bot bot = ...;

var api = SendChannelMessageApi.create(
        null,
        "1234567890",
        "Hello KOOK"
);

Mono.fromFuture(() -> BotRequests.requestDataByAsync(api, bot))
        .block();
```
{switcher-key="%jr%"}

</tab>
</tabs>

### 在组件库配合simbot核心库时使用

<warning>

虽然在使用组件库配合simbot核心库时，我们更建议你使用 **消息元素** (
可参考
<a href="component-kook-message-element.md" />
)，而不是直接使用原始的API类型发送消息，但凡事都有例外。

**如果你明确确定此时必须要使用原始的API请求**，继续阅读即可。

</warning>

在 `simbot-component-kook-core` 中有两种常见做法：

<list>
<li>

继续使用原始 API：`KookBot.requestData(api)`、`api.requestDataBy(bot)`

</li>
<li>

直接使用对象上的发送能力：`KookChatCapableChannel.send(...)`、`KookUserChat.send(...)`

</li>
</list>

后者通常更贴近 simbot 的使用方式。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
suspend fun send(channel: KookChatCapableChannel) {
    channel.send("hello from kook core")
    channel.send("reply message", quote = null, tempTargetId = null)
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
KookChatCapableChannel channel = ...;

channel.sendAsync("hello from kook core")
        .thenAccept(receipt -> { });
```
{switcher-key="%ja%"}

```Java
KookChatCapableChannel channel = ...;

var receipt = channel.sendBlocking("hello from kook core");
```
{switcher-key="%jb%"}

```Java
KookChatCapableChannel channel = ...;

Mono.from(channel.sendReactive("hello from kook core"))
        .subscribe(receipt -> { });
```
{switcher-key="%jr%"}

</tab>
</tabs>

如果你只是需要把 `KookBot` 当作 stdlib 的 Bot 使用，也可以直接拿到 `sourceBot`：

<tabs>
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
val kookBot: KookBot = ...
val bot = kookBot.sourceBot // 得到标准库的 Bot
```

</tab>
<tab title="Java" group-key="Java">

```Java
KookBot kookBot = ...;
Bot bot = kookBot.getSourceBot(); // 得到标准库的 Bot
```

</tab>
</tabs>

<tip>

如果你的目标只是“正常发一条消息”，
更推荐优先使用 simbot 的消息元素与 `send` / `reply` 能力；
直接操作原始 API 更适合：

- 需要用到平台专属字段
- 需要发送模板消息、卡片消息等原始结构
- 正在编写更底层封装

</tip>

## 消息发送拦截与选项 {id="message-send-interception"}

<secondary-label ref="since-5.0"/>

官方组件的频道、私聊、成员发送与消息事件回复经过 [消息发送拦截器](advanced-message-send-interception.md)。
`KookChatCapableChannel.send(request)` 及接收 `quote`、`nonce`、`tempTargetId` 的组件重载也经过拦截。
直接执行 `KookBot.requestData(api)` 或 `api.requestDataBy(bot)` 会绕过消息拦截链。

### 协议选项

`KookChannelMessageSendOption` 可用于发送与回复。频道发送支持以下选项，私聊请求只使用 `quote` 与 `nonce`。

| 选项 | 作用 |
| --- | --- |
| `quote(id)` | 引用指定消息。 |
| `nonce(value)` | 添加由平台原样返回的 nonce。 |
| `tempTarget(id)` | 将频道消息仅发送给指定用户。 |
| `defaultTempTarget(id)` | 为消息链中的 `KookTempTarget.Current` 提供用户 ID。 |
| `template(id)` | 使用指定模板，消息内容作为模板输入。 |

相同类型的选项只能出现一次。重复选项会抛出 `IllegalArgumentException`，未识别的选项会被忽略。
消息链显式携带的 `MessageReference` 和 `KookTempTarget` 可覆盖转换消息链时使用的默认值。
频道消息事件的 `reply(...)` 在构造请求时默认引用当前消息。来自其他用户的频道消息还会为 `KookTempTarget.Current` 提供消息作者的 ID。
回复时可用 [`StandardReplyOption.NO_REFERENCE`](basic-messages.md#standard-reply-options) 省略引用。临时目标、nonce 等协议选项继续由发送终端处理。

以下示例为 `KookChatCapableChannel` 发送的消息指定模板。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
val receipt = channel.send(input, KookChannelMessageSendOption.template(templateId))
```

</tab>
<tab title="Java" group-key="Java">

```Java
var receipt = channel.sendAsync(input, KookChannelMessageSendOption.template(templateId));
```
{switcher-key="%ja%"}

```Java
var receipt = channel.sendBlocking(input, KookChannelMessageSendOption.template(templateId));
```
{switcher-key="%jb%"}

```Java
var receipt = Mono.from(channel.sendReactive(input, KookChannelMessageSendOption.template(templateId)));
```
{switcher-key="%jr%"}

</tab>
</tabs>

### 原生频道请求

通过 `send(SendChannelMessageApi)` 发送时，拦截上下文的消息是 `KookChannelRequestMessage`。
可以读取 `request` 的 `type`、`targetId`、`content`、`quote`、`nonce`、`tempTargetId` 与 `templateId`。
原生字段随请求传递，初始选项列表为空。

在拦截器中添加对应选项可覆盖当前请求的 `quote`、`nonce`、`tempTargetId` 或 `templateId`。
未覆盖的字段取自当前请求。要清空请求本身的字段或改变其目标，请构造新的原生请求并通过 `withMessage(...)` 传给下游。
上下文的 `destination` 保留调用入口确定的目标描述，实际原生请求按其自带的 `targetId` 发送。

### 通过消息扩展发送

`Message.sendToChannel`、`sendToDirectByTargetId` 和 `sendToDirectByChatCode` 在传入官方组件 Bot 时也进入拦截链。
此时 `source` 为扩展函数的接收消息，`destination` 分别为 `KookMessageSendTarget.Channel`、`User` 和 `ChatCode`。

三个扩展的签名均返回 `KookMessageReceipt?`，消息拦截点要求非空回执。
使用官方 Bot 时，消息转换未产生任何请求会在发送终端抛出 `NullPointerException`，也不会发出成功通知。
传入自定义 `KookBot` 实现时，扩展直接调用消息转换和发送流程，未产生有效请求时返回 `null`。

`KookUserChat.send(String)` 的回执类型为 `KookMessageReceipt`，具体回执可能由拦截器替换。
