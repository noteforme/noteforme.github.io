---
title: kotlin-ext-func
comments: true
date: 2021-08-22 13:27:15
tags:
categories: Kotlin
---



### 拓展函数

扩展可以给自定义类以及 `List`、`String` 等标准库类型增加调用方式。即使拿不到类的源码，或者类没有用 `open` 修饰、无法继承，也可以在类定义外声明扩展。

```kotlin
//给字符串追加若干个 !
fun String.addExt(amount:Int=1)= this + " !".repeat(amount)

fun Any.easyPrint() = println(this) //默认是public
//fun Any.easyPrint() = println(this) //不能定义两次

fun main() {
    println("abc".addExt(2))
    "abc".easyPrint()
    15.easyPrint()
}
```



##### 类型别名 typealias

 如果类型名称太长，你可以另外引入较短的名称，并使用新的名称替代原类型名。

https://www.kotlincn.net/docs/reference/type-aliases.html



##### 泛型拓展函数

泛型扩展函数用类型参数表示接收者，因此同一个扩展可以用于多种类型，同时保留接收者的类型信息。

```kotlin
//给字符串追加若干个 !
fun String.addExt(amount:Int=1)= this + " !".repeat(amount)

fun <T> T.easyPrint():T{
    println(this)
    return this
}

fun main() {
    "abc".addExt(2).easyPrint()
    15.easyPrint()
    15.also {  }
    val let = "abc".let { 50 }
}
```

##### Let源码

```kotlin
// "abc"调用let，传进来参数就是"abc"类型T为String
// let返回lambda表达式执行的结果 50 类型R为Int
public inline fun <T, R> T.let(block: (T) -> R): R {
    contract {
        callsInPlace(block, InvocationKind.EXACTLY_ONCE)
    }
    return block(this)
}
```



##### 拓展属性

给String类添加一个拓展

```kotlin
//给字符串追加若干个 !
fun String.addExt(amount: Int = 1) = this + " !".repeat(amount)
val String.numVowels
    get() = count { "aeiou".contains(it) }


fun <T> T.easyPrint(): T {
    println(this)
    return this
}

fun main() {
    "abc".addExt(2).easyPrint()

    "The people's Republic of China".numVowels.easyPrint()
}
```



##### 可空类拓展

可以定义拓展函数用于可空类型，在可空类型上定义拓展函数，你可以直接在拓展函数体内借鉴可能出现的空值问题。

```kotlin
//就是String后加?
fun String?.printWithDefault(default:String) =print(this ?: default) //null打印默认值,不为null 打印自身

fun main() {
//    val nullableString:String? = null
    val nullableString:String? = "hehe"
    nullableString.printWithDefault("abc") // nullableString?就不会设置默认值
}
```



##### Infix

只有一个值参数的成员函数或扩展函数，可以用 `infix` 声明中缀调用。调用时，接收者、函数名和参数之间用空格隔开，省去点号和参数两侧的括号。

```kotlin
infix fun String?.printWithDefault(default:String) =print(this ?: default) //null打印默认值,不为null 打印自身

fun main() {
//    val nullableString:String? = null
    val nullableString:String? = "hehe"
    nullableString.printWithDefault("abc") // nullableString?就不会设置默认值
    nullableString printWithDefault "abc"  // 加了infix可以简化成这样
    "girl".to(18)
    mapOf("girl" to 18)
}
```

```kotlin
//to是拓展函数，返回 Pair<A,B>
public infix fun <A, B> A.to(that: B): Pair<A, B> = Pair(this, that)
```



##### 定义拓展文件

```kotlin
package com.util.kotin.extension

fun <T> Iterable<T>.randomTake(): T = this.shuffled().first()

fun main() {
    var list = listOf("Jack", "Json", "John")
    var set = listOf("Jack", "Json", "John")
    list.shuffled().first()

    list.randomTake()
}
```



##### 重命名拓展

```kotlin
import com.util.kotin.extension.randomTake as Randomizer
fun main() {
    var list = listOf("Jack", "Json", "John")
    var set = listOf("Jack", "Json", "John")
    list.shuffled().first()

//    list.randomTake()
    list.Randomizer()
}
```

Kotlin 标准库的许多功能由扩展函数和扩展属性实现。包含这些扩展的文件常用类型名的复数形式命名，例如 `Sequences.kt`、`Ranges.kt` 和 `Maps.kt`。



##### Apply源码



**T.()什么意思**

这个就是 带接收者的函数字面量，拓展函数里自带了接收者对象的this隐式调用



```kotlin
public inline fun <T> T.apply(block: T.() -> Unit): T {
    block()
    return this
}

T.() -> Unit //T.() 表示 任何类型无参数的拓展函数，匿名函数也可以是拓展函数
```



```kotlin
import java.io.File

//fun String.addExt(amount: Int = 1) = this + " !".repeat(amount)
fun String.addExt() = " !".repeat(this.count())

// 泛型的拓展函数
fun <T> T.easyPrint(): Unit = println(this)


// T.apply 返回的还是T
// T.() -> Unit 传入拓展函数(泛型), 而不是普通的匿名函数() -> Unit ,没用泛型T就会报错,T表示可以用任意类型
// 拓展函数里自带了接收者对象的this隐式调用
// 匿名函数，也可以是 拓展函数
//普通的匿名函数 ()->Unit
//匿名函数内部this指向一个File对象,隐式调用，File.() -> Unit
public inline fun <T> T.apply(block: T.() -> Unit): T {
    block()
    return this
}

/*public inline fun <File> File.apply(block: File.() -> Unit): File {
    block()
    return this
}*/


fun main() {
    val file = File("xx").apply {
        this.setReadable(true) //默认又一个对象指向File
    }
  
    val file = File("xx").apply {
        this.setReadable(true) //如果是 () -> Unit这样，这里就会报错，没有File类型了
    }
  

    //这里分解一下
    //1. 定义拓展函数
    fun File.ext(): Unit {
        setReadable(true)
    }
    //2.给block变量赋值
    val block = File::ext
    //3.传入apply函数
    File("xxx").apply { block }





    doSomething {
        goFix()
    }
    "abcefg".addExt().easyPrint() // "abcefg"调用addExt() ,addExt()有一个对象指向"abcefg"

    "abc".apply {
    }


}

fun doSomething(fix: () -> Unit) {
    fix
}

fun goFix(): Unit {
    "goFxi"
}
```



##### 案例LoginModel.kt

```kotlin
RpcExpress.pack {
    request.mobileNo = mobileNo
    request.metaInfo = metaInfo
}
```



```kotlin
inline fun <reified T : RpcRequest, reified R : RpcResult, reified E : RpcTask> pack(
        build: RpcPackage<T, R, E>.() -> Unit
): RpcExecutor<T, R, E> {
    val rpcPackage =
        RpcPackage<T, R, E>(T::class.java.newInstance(), R::class.java, E::class.java)
    build(rpcPackage) // 也可以写成 rpcPackage?.build() , 给rpcPackage赋值
    return this.pack(rpcPackage)
}
```



### 函数式编程

领域特定语言（DSL）可以用带接收者的 Lambda 设计 API。接收者提供当前领域的函数和属性，使用者在 Lambda 中直接调用这些函数、读取或配置属性。

函数式编程起源于数学中的 λ 演算。高阶函数可以接收函数作为参数，也可以返回函数。处理集合时，可以把多个简单的高阶函数串起来，逐步得到复杂计算的结果。Kotlin 支持在同一程序中结合函数式和面向对象的写法。

函数类别

集合上的函数式操作可以按用途分为变换（transform）、过滤（filter）和合并（combine）。每个函数完成一个步骤，再把结果交给下一个函数，多步组合起来得到最终结果。



##### Map变换

变换函数遍历集合，把传入的转换函数应用于每个元素，生成结果集合，供后续操作使用。常见的变换函数有 `map` 和 `flatMap`。



`map` 遍历接收者集合，对每个元素调用转换函数，并把每次调用的结果按顺序放进新集合。这个集合可以继续作为下一个函数的输入。



```kotlin
val animals = listOf("zebra", "giraffe", "elephant", "rat")
val banies = animals.map { animal ->
    "A baby $animal"
}.map {
    baby -> "$baby , with the cutest little tail ever!"
}

println(animals)
println(banies)
```

这里的 `map` 将转换结果放入新集合，原集合保留原有内容。链上的函数依次接收上一步的结果，因此可以连续处理数据，省去反复给同一变量赋值的步骤。

`map` 的每个输入元素对应一个输出元素。新集合与原集合的元素个数相同，元素类型可以不同。

```kotlin
val animalsLength = animals.map { it.length }
println(animalsLength)
```



##### flatMap

faltMap函数操作一个集合的集合，将其中多个**集合中的元素的合并**后返回一个包含所有元素的单一集合。

```kotlin
val result = listOf(listOf(1, 2, 3), listOf(4, 5, 6)).flatMap { it }
println(result)
```



##### 过滤

过滤函数接收一个返回布尔值的判断函数（predicate），逐个检查集合元素。对 `filter` 来说，判断结果为 `true` 的元素进入新集合，为 `false` 的元素被跳过。

```kotlin
val result = listOf("Jack","Jimmy","Rose","Tom").filter {
    it.contains("J")
}
println(result)
```



```kotlin
val items = listOf(
        listOf("rea apple", "green apple", "blue apple"),
        listOf("red fish", "blue fish"),
        listOf("yellow banana", "teal banana")
)
val redItems = items.flatMap { it.filter { it.contains("red") } }
println(redItems)
```



素数是大于 1、只有 1 和自身两个正因数的整数。查找素数时，可以把检查整除条件、过滤候选数等步骤分别交给简单函数，再组合这些函数得到结果。



##### 找素数

找素数，除了1和它本身，不能被任何数整除的数。

```kotlin
// 除了1和它本身， 不梦被任何数整除的数
// 取模等于0，说明能够整除，如果没有一个是等于0的，说明是素数。
val numbers = listOf(7, 4, 8, 4, 3, 22, 18, 11)
val primes = numbers.filter { number ->
    (2 until number).map { number % it }.none { it == 0 }
}
println(primes)
```

#### 合并

合并是函数式编程的第三大类函数，合并能将不同的集合合并成一个新的集合。这个接收者是包含集合的的集合的flatmap函数不同。

##### zip



```kotlin
val list1 = listOf("jon", "john1", "john2")
val list2 = listOf("l1", "l2", "l3")

val toMap = list1.zip(list2).toMap()
println(toMap)
```

> {jon=l1, john1=l2, john2=l3}



##### Fold 

可以用来合并值的合并函数是fold，这个合并函数接受一个初始累加器值，随后会**根据匿名函数的结构更新**。

fold(0)  accumulator从0开始

```kotlin
//将每个元素值 乘以3后累加起来
val foldedValue = listOf(1, 2, 3, 4).fold(0) { accumulator, number ->
    println("Accmulator value: $accumulator")
    accumulator + (number * 3)
}
println("Find value: $foldedValue")
```



>Accmulator value: 0
>Accmulator value: 3
>Accmulator value: 9
>Accmulator value: 18
>Find value: 30

##### 序列

序列（`Sequence`）按需产生元素，无须预先给所有元素建立索引或记录总数。如果数据源可以一直产生新元素，序列就可以是无限的。



`generateSequence` 可以接收一个初始种子和一个计算后继值的函数。种子是序列的起点。遍历时，每当需要下一个元素，就把当前值交给该函数，由它决定接下来产生什么值。





```kotlin
//判断是否是素数
fun Int.isPrime(): Boolean {
    (2 until this).map {
        if (this % it == 0) {
            return false
        }
    }
    return true
}

fun main() {
    //产生头1000个元素
    //假定 0 - 5000之内，可以找到1000个元素
    val toList = (1..5009).toList().filter { it.isPrime() }.take(1000)
    println(toList.size)

    val oneThousandPrimes = generateSequence(2) { value ->
        value + 1
    }.filter { it.isPrime() }.take(1000)
    println(oneThousandPrimes.toList().size)
}
```

##### 互操作性与可空性

从 Kotlin 调用 Java 方法时，要留意返回值的可空性。Java 方法即使声明返回 `String`，也可能返回 `null`，调用处需要考虑这种情况。



```java
public class Jhava {
    private int hitPoints = 3232320;

    public int getHitPoints() {
        System.out.println("----hitPoints-----");
        return hitPoints;
    }

    public String utterGreeting() {
        return "HELLO";
    }


    public static void main(String[] args) {
//        System.out.println(HeroKt.makeProclamation());
    }

    @Nullable
    public String determineFriends() {
        return null;
    }
}

```



```kotlin
fun main() {
    val adversary = Jhava()
    println(adversary.utterGreeting())

    // determineFriends String! 平台类型
//    val level = adversary.determineFriends().toLong()
//    level?.toLong()
    println(adversary.hitPoints)
}
```

HELLO
----hitPoints-----
3232320



##### @JvmName注解指定编译类的名字

​	

```kotlin
@file:JvmName("Hero")

import senior.Jhava

fun makeProclamation() = "Greetings , beast!"
```



##### @JvmField

示例中的 Kotlin 属性 `spells` 默认通过 `getSpells()` 供 Java 读取。给属性加上 `@JvmField` 后，Java 调用者就能直接访问对应字段。

```java
class SpellBook {
    val spells = listOf("Magic Ms . L", "Lay onHans")

    @JvmField
    val spells1 = listOf("Magic Ms . L", "Lay onHans")
}
```



```java
SpellBook spellBook = new SpellBook();

List<String> spells = spellBook.getSpells();
List<String> spells1 = spellBook.spells1; // 直接用这个属性名，不用加get前缀
```



##### @JvmOverloads

```kotlin
//调用者可以指定英雄左手或右手拿什么食物，或者使用默认的配置 - 左手拿浆果，右手拿牛肉
@JvmOverloads
fun handoverFood(leftHand: String = "berries", rightHand: String = "beef") {
    println("Mmmm... you hand over some delicious $leftHand and $rightHand")
}
```



可以看到编译器默认对类添加了重载



```kotlin
@JvmOverloads
public static final void handoverFood(@NotNull String leftHand) {
   handoverFood$default(leftHand, (String)null, 2, (Object)null);
}

@JvmOverloads
public static final void handoverFood() {
   handoverFood$default((String)null, (String)null, 3, (Object)null);
}
```



但是代码中我获取不到 Herokt 类。

https://www.bilibili.com/video/BV1wf4y1s7TG?p=144&spm_id_from=pageDriver



##### @JvmStatic 

@JvmField注解还能用来以静态方式提供伴生对象里定义的值

@JvmStatic注解的作用类似于@JvmField, 允许你直接调用伴生对象里的函数



```kotlin
class SpellBook {

    companion object{
        @JvmField
        val MAX_SPELL_COUNT = 10
        fun getSpellbookGreeting() = println("I am the Great man!")
    }
}
```



加了@JvmField注解 就不用加 Companion调用

```java
//伴生对象
SpellBook.Companion.getSpellbookGreeting();

//添加@JvmField  支持静态调用
int maxSpellCount = SpellBook.MAX_SPELL_COUNT;
```



##### @Throws

如果提供给 Java 的 Kotlin API 可能抛出受检异常，可用 `@Throws` 声明异常类型。这样 Java 调用者就能从方法签名获知需要捕获或继续声明的异常。

​	

```java
public class Jhava {

    public void extendHandInFriendship() throws IOException {
        throw new IOException();
    }
}
```

###### Java异常 java处理

```java
try {
    //在java里面强制 在编译器处理的异常
    new Jhava().extendHandInFriendship();
} catch (IOException e) {
    e.printStackTrace();
}
```



###### Java异常 kotlin处理

Hero.kt

```kotlin
try {
    adversary.extendHandInFriendship()
}catch (e:Exception){
    println("exception")
}
```



kotlin异常Java处理

Hero.kt

```kotlin
fun acceptApology() {
    throw IOException()
}
```



```java
try {
    HeroKt.acceptApology();
} catch (IOException e) {   //报错 Exception 'java.io.IOException' is never thrown in the corresponding try block
    e.printStackTrace();
}
```

编译器把kotlin转成了Throwable

```java
public static final void acceptApology() {
   throw (Throwable)(new IOException());
}
```

所以catch Throwable异常没问题

```java
try {
    HeroKt.acceptApology();
} catch (Throwable e) {   
    e.printStackTrace();
}
```



##### 添加throws注解处理

```
@Throws(IOException::class)
fun acceptApology1() {
    throw IOException()
}
```

```java
try {
    HeroKt.acceptApology1();
} catch (IOException e) {
    e.printStackTrace();
}
```



##### Function

函数类型和 Lambda 让组件可以传递和调用一段行为。Kotlin 的函数类型用 `->` 表示参数和返回值的关系。Java 8 之前没有 Lambda 语法。从 Java 一侧看，常见的 Kotlin 函数类型对应 `Function0` 到 `Function22` 这 23 个接口，数字表示参数个数。每个接口都提供 `invoke` 方法，用来传入参数并调用函数。

```kotlin
//添加一个translator的函数，接收一个字符串
//将其改为小写字面，再大写第一个字符，最后打印结构
var translator : (String)->Unit = { utterance: String ->
    println(utterance.toLowerCase().capitalize())
}
```



```Sjava
Function1<String, Unit> translator = HeroKt.getTranslator();
translator.invoke("TRUECE");
```
