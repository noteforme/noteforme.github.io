---
id: 12
title: 'kotlin coroutine'
date: '2024-05-10T06:25:21+00:00'
author: Jon
layout: post
guid: 'http://jonblog.site/?p=12'
permalink: /2024/05/10/kotlin-coroutine/
categories: Kotlin
---

### 建议阅读顺序

1. 先看「高阶函数」笔记里的 Login01。能说清谁调用 `block(model)`、它在 `loginOptions` 返回前还是返回后执行，就直接进入下一步。
2. 运行下方的挂起示例。先预测把 `delay(100)` 换成 `Thread.sleep(100)` 后 A、B、C 的打印顺序，再运行两版，解释线程在等待期间能做什么。
3. 接着读任务归属与取消。画出父子任务，运行文末的取消测试，解释为什么记录中有 `closed`，却没有 `result`。学习页面状态时，再看 Flow 和生命周期一节。

遇到函数类型或扩展语法时，再查「函数」和「扩展函数」笔记。集合、泛型和内联函数可等遇到具体问题时再读。

### 从回调开始

大致上是将本来函数该返回的值通过参数中的回调函数进行返回。

这句话描述了挂起函数实现中的一个思路。先对照自己在 Login01 里写过的 `loginOptions`：它创建 `ResModel(8)`，立即调用 `block(model)`，回调执行结束后函数才返回。传入回调本身不会产生异步执行。

### 挂起时，线程还能做什么？

下面是一个完整的 Kotlin/JVM 入口。运行需要 JDK、Kotlin 编译器和 `kotlinx-coroutines-core`。命令行程序用 `runBlocking` 等待子任务完成；Android 页面通常从已有的生命周期作用域启动任务。

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    val task = launch(start = CoroutineStart.UNDISPATCHED) {
        println("A")
        delay(100)
        println("C")
    }
    println("B")
    task.join()
}
```

**在本机终端运行。** 将上面的完整示例保存为 `Demo.kt`，在该文件所在目录打开 Bash。下面使用本机 Android Studio 附带的 Kotlin 编译器和协程库，终端默认 JDK 为 21。

```bash
k=/opt/android-studio-for-platform/plugins/Kotlin/kotlinc
bash "$k/bin/kotlinc" Demo.kt -classpath "$k/lib/kotlinx-coroutines-core-jvm.jar" -include-runtime -d demo.jar
java -cp "demo.jar:$k/lib/kotlinx-coroutines-core-jvm.jar" DemoKt
```

本机运行输出依次为 A、B、C。子协程立即执行到第一个挂起点，打印 A 后在 delay 处让出线程。外层便能打印 B。join 等待子任务完成，子任务恢复后打印 C。如果只把 delay 换成 Thread.sleep，当前线程会一直阻塞到睡眠结束，预期顺序变成 A、C、B。suspend 表示函数允许挂起；是否真的挂起取决于执行路径，它本身也不会自动切换线程。

### 谁启动任务，谁等待结果？

同一协程中的两次挂起调用默认按顺序执行。需要同时等待两项独立工作时，可在 coroutineScope 中先创建两个 async 子任务，再分别 await 结果。launch 返回 Job，适合等待或取消；async 返回 Deferred，await 可以取得返回值或抛出异常。coroutineScope 要等自己的子任务结束后才返回。

作用域确定任务的生命周期，Dispatcher 决定如何调度执行。比如 ViewModel 发起的数据加载可以属于 viewModelScope；耗时的阻塞文件读取可以在挂起函数里用 withContext(Dispatchers.IO) 执行，再把结果返回给调用方。

### 取消和失败如何传播？

父 Job 被取消时，仍在运行的子任务会收到取消。delay、await 等可取消挂起点会响应；一个持续占用 CPU 的循环需要主动检查 ensureActive()。把资源释放放在 finally，捕获宽泛异常时要重新抛出 CancellationException。cancelAndJoin() 能等到任务结束，适合在检查清理结果前使用。

普通 coroutineScope 中，一个子任务抛出非取消异常会使作用域失败，其余仍在运行的子任务会被取消。supervisorScope 允许兄弟任务独立失败，但每个失败仍需要处理。对于旧 SDK，还应把协程的取消传给 SDK 的请求句柄，才能尝试停止底层工作。

### 页面离开后，谁还在产生数据？

一次结果可用挂起函数表示，多次更新可用 Flow。用 flow { } 构造的冷流每次 collect 都会执行生产逻辑。StateFlow 保存当前值，适合表示页面状态。SharedFlow 可广播给活跃订阅者，replay 决定新订阅者能收到多少历史值。

在 Fragment 的 onViewCreated 中，可以用下面的方式订阅 ViewModel 的状态。这里假设已有 viewModel 和 render 函数。

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { state -> render(state) }
    }
}
```

页面低于 STARTED 时，这一轮收集会被取消；重新进入 STARTED 后会重新订阅。若状态来自独立作用域里的热流，上游是否继续工作取决于它的作用域和共享策略。KMP 中可将业务状态放在 commonMain，Android 层负责页面生命周期。

### 用测试证明取消发生在结果之前

测试源集需要与 core 版本匹配的 kotlinx-coroutines-test，以及 kotlin-test。runTest 使用虚拟时间。先让子任务进入 delay，再取消并等待清理完成。下面是可放入测试源集的用例；本文在本机实际运行的是前面的 JVM 入口。

```kotlin
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlinx.coroutines.*
import kotlinx.coroutines.test.*

@OptIn(ExperimentalCoroutinesApi::class)
class CancellationTest {
    @Test fun cancelWhileWaiting() = runTest {
        val trace = mutableListOf<String>()
        val task = launch {
            try {
                trace += "started"
                delay(1000)
                trace += "result"
            } finally {
                trace += "closed"
            }
        }
        runCurrent()
        task.cancelAndJoin()
        assertEquals(listOf("started", "closed"), trace)
    }
}
```

对照练习：把 cancelAndJoin() 换成 advanceUntilIdle()，再把预期顺序改为 started、result、closed。两组断言共同区分“等待中被取消”和“正常完成”。

### 参考阅读

[Kotlin 协程指南](https://kotlinlang.org/docs/coroutines-guide.html) · [Android 协程测试](https://developer.android.com/kotlin/coroutines/test)

<https://flaneur2020.github.io/2020/07/04/kotlin-coroutine-cps/>

<https://time.geekbang.org/column/article/497868>
