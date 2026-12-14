---
title: kotlin-inline
date: 2022-07-24 11:54:53
categories: Kotlin
---

- `inline` 将函数体展开到调用处，传入的 Lambda 也可以一起展开。
- `noinline` 关闭指定函数参数的内联，使它可以作为普通函数对象被保存或传递。
- `crossinline` 允许在另一个执行上下文中间接调用这个内联参数。传入的 Lambda 不能用不带标签的 `return` 从外层函数返回。



#### inline 

4:00分钟 

```kotlin
fun main() {
    hello {
        println("Bye")
    }
}
```



##### 不加inline

```kotlin
fun hello(postAction: () -> Unit) {
    println("Hello!")
    postAction()
}
```

实际编译结果大致

```kotlin
fun main(){
	val post. = object: Function0<Unit>{
    override fun nvoke(){
      return prinltn("Bye!")
    }
  }
}
```

如果在for(i in 1.. 100) 就会创建很对个对象



##### 加 inline

```kotlin
fun hello(postAction: () -> Unit) {
    println("Hello!")
    postAction()
}
```

不仅把函数内连过来,也会把它内部的函数的类型的参数 ，lambda表达式也内联过来.

//编译代码 类似

```kotlin
fun main(){
  println("Hello!");
  println("Bye!")
}
```

这样就不存在，对象的创建





noinline

crossinline







https://www.bilibili.com/video/BV1kz4y1f7sf

