---
switcher-label: JavaAPI风格
---

<show-structure for="chapter,procedure" depth="3"/>

# 走马观花

<tldr>
<p>春风得意马蹄疾，一日看尽长安花。</p>
<p>—— 唐·孟郊《登科后》</p>
</tldr>

> 本章节展示常见的代码示例与使用风格。初次使用时，可以先阅读 [](first-event.md) 来运行一个完整的纯本地示例，
> 再选择组件接入实际平台。

## 构建Application

<tabs group="impl">
<tab title="核心库">

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
val application = launchSimpleApplication {
    // 配置...
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
var applicationAsync = Applications.launchApplicationAsync(
        Simple.INSTANCE,
        appConfigurer -> {
            // 配置 ...
        });

// 异步结果可转化为 CompletableFuture
var future = applicationAsync.asFuture();
// ...
```
{switcher-key="%ja%"}

```Java
var application = Applications.launchApplicationBlocking(
        Simple.INSTANCE, 
        appConfigurer -> {
            // 配置 ...
        });
// ...
```
{switcher-key="%jb%"}
```Java
var applicationAsync = Applications.launchApplicationAsync(
        Simple.INSTANCE,
        appConfigurer -> {
            // 配置 ...
        });

// 异步结果可转化为 CompletableFuture,
// 进而转化为响应式类型
var future = applicationAsync.asFuture();
var mono = Mono.fromFuture(future);
// ...
```
{switcher-key="%jr%"}

<tip switcher-key="%jr%">

响应式示例使用 Reactor，依赖与桥接方式参考 [](java-friendly.md#reactive-bridging)。

</tip>

</tab>
</tabs>

</tab>
<tab title="Spring">

在 Spring Boot 启动类上添加 `@EnableSimbot` 后，starter 会创建 `Application`。具体用法参见 [启用 simbot](Spring-Boot.md#启用-simbot)。
</tab>
</tabs>

## 事件监听

### 任意事件

<tabs group="impl">
<tab title="核心库">

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
application.listeners {
    register { // this: EventListenerContext
        println("收到事件: $event")
        EventResult.of(42)
    }

    // 不需要返回 EventResult 的扩展函数
    process { // this: EventListenerContext
        println("收到事件: $event")
    }
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.async(context -> {
            System.out.println("收到事件: " + context.getEvent());
            return CompletableFuture.completedFuture(
                    EventResult.of(42)
            );
        })
);
```
{switcher-key="%ja%"}

```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.block(context -> {
            System.out.println("收到事件: " + context.getEvent());
            return EventResult.of(42);
        })
);
```
{switcher-key="%jb%"}
```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.nonBlock(context -> {
            System.out.println("收到事件: " + context.getEvent());
            // EventResult.of 包裹任意响应式或可收集类型，
            // 也支持 CompletableFuture
            return EventResult.of(Mono.just("Value"));
        })
);
```
{switcher-key="%jr%"}
</tab>
</tabs>

</tab>
<tab title="Spring">

在 Spring 管理的 `@Component` 中声明监听方法。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
@Listener
suspend fun onEvent(event: Event) {
    println("收到事件: $event")
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
@Listener
public CompletableFuture<?> onEvent(Event event) {
    System.out.println("收到事件: " + event);
    return CompletableFuture.completedFuture(42);
}
```
{switcher-key="%ja%"}

```Java
@Listener
public void onEvent(Event event) {
    System.out.println("收到事件: " + event);
}
```
{switcher-key="%jb%"}

```Java
@Listener
public Mono<?> onEvent(Event event) {
    System.out.println("收到事件: " + event);
    return Mono.just(42);
}
```
{switcher-key="%jr%"}

</tab>
</tabs>
</tab>
</tabs>

### 指定类型事件

这里以 `ChatGroupMessageEvent`(聊天群消息事件) 为例。

<tabs group="impl">
<tab title="核心库">

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
application.listeners {
    listen<ChatGroupMessageEvent> { event -> 
        // this: EventListenerContext
        println("收到事件: $event")
        EventResult.empty()
    }

    // 不需要返回 EventResult 的扩展函数
    process<ChatGroupMessageEvent> { event ->
        // this: EventListenerContext
        println("收到事件: $event")
    }
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.async(
            ChatGroupMessageEvent.class,
            (context, event) -> {
                System.out.println("收到事件: " + event);
                return CompletableFuture.completedFuture(
                        EventResult.of(42)
                );
            }
        )
);
```
{switcher-key="%ja%"}

```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.block(
            ChatGroupMessageEvent.class,
            (context, event) -> {
                System.out.println("收到事件: " + context.getEvent());
                return EventResult.of(42);
            }
        )
);
```
{switcher-key="%jb%"}
```Java
var eventListenerRegistrar = application.getEventDispatcher();

eventListenerRegistrar.register(
        EventListeners.nonBlock(
            ChatGroupMessageEvent.class,
            (context, event) -> {
                System.out.println("收到事件: " + context.getEvent());
                // EventResult.of 包裹任意响应式或可收集类型，
                // 也支持 CompletableFuture
                return EventResult.of(Mono.just(42));
            }
        )
);
```
{switcher-key="%jr%"}
</tab>
</tabs>

</tab>
<tab title="Spring">

将监听方法的参数换成具体的事件类型。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
@Listener
suspend fun onEvent(event: ChatGroupMessageEvent) {
    println("收到事件: $event")
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
@Listener
public CompletableFuture<?> onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
    return CompletableFuture.completedFuture(42);
}
```
{switcher-key="%ja%"}

```Java
@Listener
public void onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
}
```
{switcher-key="%jb%"}

```Java
@Listener
public Mono<?> onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
    return Mono.just(42);
}
```
{switcher-key="%jr%"}

</tab>
</tabs>
</tab>
</tabs>


### 注解式条件过滤

<tabs group="impl">
<tab title="核心库">

> 核心库中没有预设的注解式条件过滤方案。
> 直接在代码中使用逻辑过滤，
> 比如 `if(xxx) {...}`。

</tab>
<tab title="Spring">

`@Filter` 默认对提取的纯文本进行正则全文匹配。例如，消息 `你好 @某用户` 提取后可能带有尾随空格，添加 `@ContentTrim` 可在匹配前清理首尾空白。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
@Listener
@Filter("你好")
@ContentTrim
suspend fun onEvent(event: ChatGroupMessageEvent) {
    println("收到事件: $event")
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
@Listener
@Filter("你好")
@ContentTrim
public CompletableFuture<?> onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
    return CompletableFuture.completedFuture(42);
}
```
{switcher-key="%ja%"}

```Java
@Listener
@Filter("你好")
@ContentTrim
public void onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
}
```
{switcher-key="%jb%"}

```Java
@Listener
@Filter("你好")
@ContentTrim
public Mono<?> onEvent(ChatGroupMessageEvent event) {
    System.out.println("收到事件: " + event);
    return Mono.just(42);
}
```
{switcher-key="%jr%"}

</tab>
</tabs>
</tab>
</tabs>

### 信息获取

以下片段中的 `event` 为 `ChatGroupMessageEvent`。可以在监听方法内读取消息内容和所在群。异步或响应式监听器可返回 `groupInfo`，使调度器能够等待结果。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
println(event.id)
println(event.time)
println(event.messageContent.plainText)

val group = event.content()
println(group.id)
println(group.name)
```

</tab>
<tab title="Java" group-key="Java">

```Java
System.out.println(event.getId());
System.out.println(event.getTime());
System.out.println(event.getMessageContent().getPlainText());

var groupInfo = event.getContentAsync().thenAccept(group -> {
    System.out.println(group.getId());
    System.out.println(group.getName());
});
```
{switcher-key="%ja%"}

```Java
System.out.println(event.getId());
System.out.println(event.getTime());
System.out.println(event.getMessageContent().getPlainText());

var group = event.getContent();
System.out.println(group.getId());
System.out.println(group.getName());
```
{switcher-key="%jb%"}

```Java
System.out.println(event.getId());
System.out.println(event.getTime());
System.out.println(event.getMessageContent().getPlainText());

var groupInfo = Mono.from(event.getContentReactive()).doOnNext(group -> {
    System.out.println(group.getId());
    System.out.println(group.getName());
});
```
{switcher-key="%jr%"}

</tab>
</tabs>

通过 `event.messageContent.messages` 或 Java 的 `event.getMessageContent().getMessages()` 可以读取完整消息链。

### 回复/发送消息

先回复当前消息，再向事件所在的群发送一条消息。异步或响应式监听器可以返回 `sent`，让调度器等待发送完成。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
event.reply("你也好")
event.content().send("你好呀")
```

</tab>
<tab title="Java" group-key="Java">

```Java
var sent = event.replyAsync("你也好")
        .thenCompose(receipt -> event.getContentAsync())
        .thenCompose(group -> group.sendAsync("你好呀"));
```
{switcher-key="%ja%"}

```Java
event.replyBlocking("你也好");
event.getContent().sendBlocking("你好呀");
```
{switcher-key="%jb%"}

```Java
var sent = Mono.from(event.replyReactive("你也好"))
        .then(Mono.from(event.getContentReactive()))
        .flatMap(group -> Mono.from(group.sendReactive("你好呀")));
```
{switcher-key="%jr%"}

</tab>
</tabs>

有关如何传入 [发送与回复选项](basic-messages.md#send-options)，请参阅消息指南。


## 组件协同

安装多个组件，并监听它们的事件。

这里以 `QGGuildEvent` (QQ频道事件) 和 `OneBotEvent` (OneBot协议事件) 为例。

<tabs group="code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
@Component
class MyHandles1 {
    @Listener
    suspend fun onQGEvent(event: QGGuildEvent) {
        println("QQ频道: $event");
    }
    @Listener
    suspend fun onOBEvent(event: OneBotEvent) {
        println("OB协议: $event");
    }
}
```

</tab>
<tab title="Java" group-key="Java">

```Java
@Component
public class MyHandles {
    @Listener
    public void onQGEvent(QGGuildEvent event) {
        System.out.println("QQ频道: " + event);
    }
    @Listener
    public void onOBEvent(OneBotEvent event) {
        System.out.println("OB协议: " + event);
    }
}
```

</tab>
</tabs>
