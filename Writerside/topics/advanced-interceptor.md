---
switcher-label: JavaAPI风格
---

# 拦截器 Interceptor

| 要拦截的操作 | API | 注册入口 |
| --- | --- | --- |
| 一次事件调度 | `EventDispatchInterceptor` | `eventDispatcher { addDispatchInterceptor(...) }` |
| 单个监听器的一次执行 | `EventInterceptor` | `eventDispatcher { addInterceptor(...) }` 或监听器注册属性的 `addInterceptor(...)` |
| 消息发送与回复 | `MessageSendInterceptionPoint` | 应用的 `interceptorManager` |
| 组件或插件定义的操作 | `InterceptionPoint<C, R>` | 提供给该操作的 `InterceptorRegistrar` |

消息发送的注册、上下文和平台支持见 [消息发送拦截](advanced-message-send-interception.md)。

## 事件调度拦截器 {id="dispatch-interceptors"}

`EventDispatchInterceptor` 包裹整次事件调度。调用 `push(event)` 时会同步执行调度拦截器。拦截器通过 `invoke()` 进入下一层，得到的 `Flow<EventResult>` 在收集时驱动监听器执行。直接返回空流或自定义结果流，可以跳过剩余的调度拦截器和所有监听器。

<tabs group="Code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
import love.forte.simbot.core.application.launchSimpleApplication

suspend fun launch() = launchSimpleApplication {
    eventDispatcher {
        addDispatchInterceptor {
            println(eventContext.event)
            invoke()
        }
    }
}
```

</tab>
<tab title="Java" group-key="Java">

调度拦截器的回调同步返回 `Flow<EventResult>`。以下方法适用于三种 Java API 风格。

```Java
import love.forte.simbot.application.ApplicationFactoryConfigurer;

public class DispatchInterception {
    public static void configure(ApplicationFactoryConfigurer<?, ?, ?> configurer) {
        configurer.eventDispatcher(dispatcher -> dispatcher.addDispatchInterceptor(context -> {
            System.out.println(context.getEventContext().getEvent());
            return context.invoke();
        }));
    }
}
```

</tab>
</tabs>

可以通过 `invoke(eventContext)` 向下传递替换后的事件上下文。自 5.0 起，后续监听器也会收到最终的事件上下文，包括其中的事件和属性。事件调度使用配置中的协程调度器。

## 事件监听器拦截 {id="listener-interceptors"}

`EventInterceptor` 包裹单个监听器的一次执行。通过调度器的 `addInterceptor(...)` 注册时，它适用于该调度器的所有监听器。通过监听器注册属性的 `addInterceptor(...)` 注册时，它只适用于该监听器。这两处的拦截器会合并，按优先级数值从小到大执行。

调用 `invoke()` 继续执行，或通过 `invoke(eventListenerContext)` 传递替换后的监听器上下文。直接返回 `EventResult.empty()` 会跳过当前监听器和这条链的剩余拦截器。整个调度是否继续执行后续监听器由结果的 `isTruncated` 决定。

下面的示例只为一个监听器安装拦截器，并在放行前清理用于匹配的文本。`plainText` 的改动会传递给这个监听器的后续拦截器和过滤逻辑。

<tabs group="Code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
import love.forte.simbot.application.Application
import love.forte.simbot.application.listeners
import love.forte.simbot.event.Event
import love.forte.simbot.event.process

fun registerListener(application: Application) {
    application.listeners {
        process<Event>(propertiesConsumer = {
            addInterceptor {
                eventListenerContext.plainText = eventListenerContext.plainText?.trim()
                invoke()
            }
        }) { event ->
            println(event)
        }
    }
}
```

</tab>
<tab title="Java" group-key="Java">

阻塞回调使用 `EventInterceptors.block`，异步回调使用 `EventInterceptors.async`。响应式监听器可以配合异步拦截器。

```Java
import love.forte.simbot.event.EventDispatcher;
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.event.EventListeners;
import love.forte.simbot.event.EventResult;

public class EventInterception {
    public static void registerListener(EventDispatcher dispatcher) {
        dispatcher.register(properties -> properties.addInterceptor(
                EventInterceptors.block(context -> {
                    var listenerContext = context.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return context.invoke();
                })),
                EventListeners.block(context -> {
                    System.out.println(context.getEvent());
                    return EventResult.empty();
                }));
    }
}
```
{switcher-key="%jb%"}

```Java
import love.forte.simbot.event.EventDispatcher;
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.event.EventListeners;
import love.forte.simbot.event.EventResult;
import java.util.concurrent.CompletableFuture;

public class EventInterception {
    public static void registerListener(EventDispatcher dispatcher) {
        dispatcher.register(properties -> properties.addInterceptor(
                EventInterceptors.async(context -> {
                    var listenerContext = context.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return context.invoke();
                })),
                EventListeners.async(context -> {
                    System.out.println(context.getEvent());
                    return CompletableFuture.completedFuture(EventResult.empty());
                }));
    }
}
```
{switcher-key="%ja%"}

```Java
import love.forte.simbot.event.EventDispatcher;
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.event.EventListeners;
import love.forte.simbot.event.EventResult;
import reactor.core.publisher.Mono;

public class EventInterception {
    public static void registerListener(EventDispatcher dispatcher) {
        dispatcher.register(properties -> properties.addInterceptor(
                EventInterceptors.async(context -> {
                    var listenerContext = context.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return context.invoke();
                })),
                EventListeners.nonBlock(context ->
                        EventResult.of(Mono.fromRunnable(() -> System.out.println(context.getEvent())))));
    }
}
```
{switcher-key="%jr%"}


</tab>
</tabs>

5.0 调整了 Java 事件监听器拦截的执行环境。阻塞回调在虚拟线程调度器或 IO 调度器上运行，调用下游时恢复拦截入口的协程上下文，取消可以中断可中断的阻塞回调。异步回调启动的下游 Future 继承入口的执行环境，其生命周期由 Future 管理。直接返回下游 Future 可让框架在取消等待时取消它。组合 Future 时，应管理源 Future 的取消。

## 在 Quantcat 监听函数中使用拦截器 {id="quantcat-interceptors"}

`@Interceptor` 为标记了 `@Listener` 的函数添加事件监听器拦截器。`value` 指定 `AnnotationEventInterceptorFactory` 的实现类型，`priority` 提供给工厂作为注册配置。可以重复使用 `@Interceptor`，也可以将它用作元注解。工厂返回 `null` 时跳过这次注册。工厂实例可能被共享，持有可变状态时应考虑并发。

[Quantcat](advanced-quantcat.md) 自带 `@ContentTrim`。下例用自定义工厂实现相同的文本清理功能，并采用注解声明的优先级。

<tabs group="Code">
<tab title="Kotlin" group-key="Kotlin">

```Kotlin
import love.forte.simbot.event.Event
import love.forte.simbot.quantcat.common.annotations.Interceptor
import love.forte.simbot.quantcat.common.annotations.Listener
import love.forte.simbot.quantcat.common.interceptor.AnnotationEventInterceptorFactory

object TrimFactory : AnnotationEventInterceptorFactory {
    override fun create(context: AnnotationEventInterceptorFactory.Context) =
        AnnotationEventInterceptorFactory.Result.build {
            interceptor {
                eventListenerContext.plainText = eventListenerContext.plainText?.trim()
                invoke()
            }
            configuration { priority = context.priority }
        }
}

@Listener
@Interceptor(TrimFactory::class)
suspend fun handle(event: Event) {
    println(event)
}
```

</tab>
<tab title="Java" group-key="Java">

将工厂放在 `TrimFactory.java` 中。阻塞和异步写法分别通过对应的 `EventInterceptors` 工厂创建监听器拦截器。采用响应式监听函数时，可以搭配异步工厂。

```Java
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.quantcat.common.interceptor.AnnotationEventInterceptorFactory;

public class TrimFactory implements AnnotationEventInterceptorFactory {
    @Override
    public Result create(Context context) {
        return Result.builder()
                .interceptor(EventInterceptors.block(call -> {
                    var listenerContext = call.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return call.invoke();
                }))
                .configuration(properties -> properties.setPriority(context.getPriority()))
                .build();
    }
}
```
{switcher-key="%jb%"}

<if switcher-key="%ja%">

```Java
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.quantcat.common.interceptor.AnnotationEventInterceptorFactory;

public class TrimFactory implements AnnotationEventInterceptorFactory {
    @Override
    public Result create(Context context) {
        return Result.builder()
                .interceptor(EventInterceptors.async(call -> {
                    var listenerContext = call.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return call.invoke();
                }))
                .configuration(properties -> properties.setPriority(context.getPriority()))
                .build();
    }
}
```

</if>

<if switcher-key="%jr%">

```Java
import love.forte.simbot.event.EventInterceptors;
import love.forte.simbot.quantcat.common.interceptor.AnnotationEventInterceptorFactory;

public class TrimFactory implements AnnotationEventInterceptorFactory {
    @Override
    public Result create(Context context) {
        return Result.builder()
                .interceptor(EventInterceptors.async(call -> {
                    var listenerContext = call.getSource().getEventListenerContext();
                    var text = listenerContext.getPlainText();
                    listenerContext.setPlainText(text == null ? null : text.trim());
                    return call.invoke();
                }))
                .configuration(properties -> properties.setPriority(context.getPriority()))
                .build();
    }
}
```

</if>

```Java
import love.forte.simbot.event.Event;
import love.forte.simbot.quantcat.common.annotations.Interceptor;
import love.forte.simbot.quantcat.common.annotations.Listener;

public class AnnotatedListener {
    @Listener
    @Interceptor(TrimFactory.class)
    public void handle(Event event) {
        System.out.println(event);
    }
}
```

</tab>
</tabs>

## 注册和管理通用拦截器 {id="register-interceptors"}

<secondary-label ref="since-5.0"/>

`Application.interceptorManager` 提供应用级的通用拦截器管理器。Kotlin 可用 `application.interceptors { ... }` 进入该管理器的配置作用域，Java 使用 `application.getInterceptorManager()`。插件可从 `PluginConfigureContext.interceptorManager` 取得同一个管理器。Spring Boot 的自动注册方式见 [Spring Boot 集成](Spring-Boot.md#register-application-interceptors)。

`InterceptorManager` 同时实现 `InterceptorRegistrar` 和 `InterceptorContainer`。注册时通过 `register(point, priority, interceptor)` 选择拦截点，返回 `InterceptorRegistration`。同一个点内，优先级数值越小越先进入，同优先级按注册顺序进入。下游正常返回时，各层按相反的顺序恢复执行。一个拦截器实例可能同时处理多个操作，实现需保证并发安全。

- `interceptors(point)` 枚举指定点的有效注册，`hasInterceptors(point)` 判断该点是否存在有效注册。`interceptors` 可枚举所有点的有效注册，不同点之间的顺序无保证。
- 可以通过 `findById(id)` 查找注册，也可以使用 `findById(id, point)` 限定拦截点。重复注册同一个实例会获得相互独立的 ID 和注销句柄。
- `registration.dispose()` 或 `disposeById(id)` 注销一项注册。注销后会跳过尚未进入的拦截逻辑，已经进入的调用继续执行。注册和查询采用弱一致性，并发修改时，查询结果只反映迭代时可见的注册状态。

事件调度拦截器与监听器拦截器仍在事件调度器上配置。

## 定义通用拦截点 {id="custom-point"}

<secondary-label ref="since-5.0"/>

`InterceptionPoint<C, R>` 关联操作的上下文类型 `C` 和结果类型 `R`。组件和插件通常用单例声明拦截点，并在注册和执行时使用同一个实例。容器按拦截点的 `equals` 和 `hashCode` 查询注册，注册期间应保持两者稳定。

`Interceptor.intercept(point, context, chain)` 可在调用 `chain.proceed(context)` 前后处理业务，也可直接返回结果以短路。向 `proceed` 传入新的上下文会替换下游收到的业务数据。`chain.attributes` 在同一次操作的各层之间共享，可用于传递附加信息。并发更新同一属性值或组合多个读写操作时，由拦截逻辑负责同步。

下面的自定义点在格式化文本前清理首尾空白。

```Kotlin
import love.forte.simbot.interception.InterceptionPoint
import love.forte.simbot.interception.InterceptorContainer
import love.forte.simbot.interception.InterceptorInvoker
import love.forte.simbot.interception.InterceptorManager

object FormatText : InterceptionPoint<String, String>

fun textInterceptors(): InterceptorManager = InterceptorManager().apply {
    register(FormatText) { _, text, chain ->
        chain.proceed(text.trim())
    }
}

suspend fun formatText(container: InterceptorContainer, text: String): String {
    val interceptors = container.interceptors(FormatText).map { it.interceptor }.iterator()
    return InterceptorInvoker(FormatText, interceptors) { current -> "[$current]" }.invoke(text)
}
```

每次操作创建一个 `InterceptorInvoker` 并调用一次 `invoke`。重复调用同一个执行器会抛出 `IllegalStateException`。同一层多次调用 `proceed` 会重复执行相同的下游链和实际操作。拦截点应说明是否允许这种用法。拦截链只在当前拦截调用内使用，异常和取消会沿调用链传播。

### Java 适配器 {id="java-interceptors"}

以下工厂位于 `love.forte.simbot.interception.Interceptors`。也可以继承对应适配器类来实现拦截器。

| 工厂 | 对应类型 | 返回值与执行方式 |
| --- | --- | --- |
| `blocking` | `BlockingInterceptor` | 回调和 `proceed` 直接返回结果。工厂默认使用虚拟线程调度器或 IO 调度器，也可传入 `Executor` 或协程上下文。下游恢复入口的协程上下文。 |
| `async` | `AsyncInterceptor` | 回调返回 `CompletionStage`，`proceed` 返回 `CompletableFuture`。下游任务随 Future 管理，组合 Future 时需注意源任务的取消。 |
| `reactive` | `ReactiveInterceptor` | 回调返回 `Publisher`，必须恰好发出一个结果并完成。 |
| `reactiveNullable` | `NullableReactiveInterceptor` | 适用于结果可空的拦截点，空发布者对应 `null`，有值时只允许发出一个结果。 |

阻塞和异步适配器接受的自定义协程上下文不得包含 `Job`。阻塞回调在取消时可以被中断。响应式适配器需要 Reactive Streams 和 `kotlinx-coroutines-reactive`。其 `proceed` 返回冷 `Publisher`，订阅才执行下游，每次订阅都会重新执行。将该发布者组合进回调返回的结果，订阅和取消便能沿链传递。三种常用风格的 Java 注册示例见 [消息发送拦截](advanced-message-send-interception.md#register)。
