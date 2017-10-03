Kotlin. Как он есть
================

После того как Google на конференции I/O 2017 объявил об официальной поддержке Kotlin, избегать изучение этого языка , на мой взгляд, стало нецелесообразным. Как минимум, стоило бы присмотреться какие новые возможности он дает.

По своему опыту могу сказать, что для того чтобы начать писать код на Kotlin не нужно много времени. Достаточно изучить [basic syntax](https://kotlinlang.org/docs/reference/basic-syntax.html) и пройти курс коротких интерактивных упражнений [Kotlin Koans](https://kotlinlang.org/docs/tutorials/koans.html). 

Если же у вас есть опыт работ со Swift, освоить Kotlin будет легко – базовые концепции (например, принцип работы с nullable типами) и синтаксис этих языков [очень похожи](http://nilhcem.com/swift-is-like-kotlin/). Переключаться между разработкой программ под iOS и Android стало намного проще, чем это было ранее с Objective-C и Java. 

Ключевые отличия Kotlin и Java
----
Как показало время, не все концепции заложенные при проектировании Java оказались удачными. Разработчики Kotlin постарались исправить некоторые из них.

**Безопасность при работе с null.**

Система типов Kotlin построена таким образом, чтобы минимизировать вероятность возникновения  NullPointerException. Подробнее об этом чуть ниже. 

**Отсутствие Checked Exceptions.**

Польза или бесполезность проверяемых исключений являются предметом нескончаемых споров. Однако, мало кто поспорит, что навязывание обработки ошибок зачастую приводит к появлению бойлерплейт кода.

**Функциональные типы.**

В Kotlin возможно передать функцию как параметр в другую функцию, в отличие от Java, где для этого используются SAM (Single Abstract Method) интерфейсы – Runnable, Callable и т.д. 

**Инвариантность массивов**

В отличии от Java где массивы ковариантны (covariant), в Kotlin массивы инварианты (invariant). Простой пример на Java:

```
Number[] numbers = new Number[1];
Object[] objects = numbers;
objects[0] = "hello";
```

Мы можем присвоить переменной Object[] значение Number[] потому что  массивы в Java ковариантны. Вы не получите ошибку во время компиляции, это произойдет во время выполнения.

**Отсутствие простых типов**

В Java до появления дженериков (generics) широко использовались так называе](мые простые типы (raw types). Приведем проблемный пример:

```
List rawList = new ArrayList();
rawList.add(new Object());
List<String> strings = rawList;
System.out.println(strings.get(0));        
```

Здесь  ```new ArrayList()``` создает список с простым типом. И снова ошибка во время выполнения, а не во время компиляции.

**Переработана система дженериков (generics)**

Создатели Kotlin постарались решить некоторые проблемы с дженериками, которые присутствовали в Java. Подробности можно узнать [здесь](https://kotlinlang.org/docs/reference/generics.html). Однако, к сожалению, система дженериков в Kotlin все еще работает на стадии компиляции, аналогично Java, а не в рантайм.


Что есть в Kotlin, чего нет в Java
----

**Функции высшего порядка, лямбда выражения и встраиваемые функции**

Как уже было сказано, в Kotlin у функций появилась возможность принимать в качестве аргументов другие функции. Такая функция называется [функцией высшего порядка (Higher-Order Functions)](https://kotlinlang.org/docs/reference/lambdas.html#higher-order-functions). Помимо этого в Kotlin реализована удобная система [лямбда выражений (Lambda expressions)](https://kotlinlang.org/docs/reference/lambdas.html#lambda-expressions-and-anonymous-functions). 

Согласно принятым в Kotlin соглашениям:

* Можно переместить или опустить круглые скобки в методе, если лямбда идёт последней либо является единственным аргументом метода. Например, вместо ```customers.filter({ customer -> customer.city == search })``` можно написать ```customers.filter { customer -> customer.city == search }```.

* Если вы решили не объявлять аргумент одноаргументной лямбды, то он будет неявно объявлен под именем it. Предыдущий пример можно переписать так: ```customers.filter { it.city == search }```

Лямбда выражения позволяют писать функциональный код в безопасном, кратком и выразительном виде:

```
	// Return the most expensive product among all delivered products
	orders
		.filter { it.isDelivered }
    	.flatMap { it.products }
    	.maxBy { it.price }       
```	

**Расширения**

В Kotlin существуют так называемые [расширения (Extensions)](https://kotlinlang.org/docs/reference/extensions.html), которые позволяют добавлять новые функции и свойства в старые классы, не изменяя их искодный код. 

```
fun String.lastChar() = get(length - 1)
...
"abc".lastChar()
```

Так же, в Kotlin можно вызвать лямбда выражение для заданного объекта ([Function Literals with Receiver](https://kotlinlang.org/docs/reference/lambdas.html#function-literals-with-receiver)). Внутри такого выражения непосредственно доступны поля и функциям объекта без каких-либо квалификаторов. Это позволяет создавать так называемые [Type-safe Groovy-style builders](https://kotlinlang.org/docs/reference/type-safe-builders.html):

```
html {
    body {
        div {
            a("http://kotlinlang.org") {
                target = ATarget.blank
                +"Main site"
            }
        }
    }
}
```

**Умное приведения типов**

Компилятор Kotlin отслеживает логику кода и по возможности автоматически выполняет [автоматическое приведение типов (Smart Casts)](https://kotlinlang.org/docs/reference/typecasts.html#smart-casts):

```
if (obj is String) {
    print(obj.length) // obj is automatically cast to String
}
```

**Безопасность при работе с null**

Как было сказано выше, в Kotlin реализована [система безопасной работы с null (null safety)](https://kotlinlang.org/docs/reference/null-safety.html). Эта проблема решена посредством разделения на типы, допускающие и не допускающие значение null (Nullable types and Non-Null Types). По умолчанию типы не допускают ```null```, но их можно преобразовать в допускающие, если добавить ```?```. Kotlin принудительно выполняет проверки во время компиляции, запрещая использовать nullable переменные без проверки на `null`, так что можно не бояться NullPointerException. Также нельзя присвоить `null` переменной объявленной как non-nullable.

Non-Null тип:

```
    var a: String = "abc"
    a = null // compilation error
    val l = a.length // it's guaranteed not to cause an NPE
```
Обращение к любому полю или функции ```a``` безопасно, потому что она имеет Non-Null тип.


Nullable тип:

```    
	var b: String? = "abc"
	b = null // ok
	val l = b.length // compilation error: variable 'b' can be null
```

Компилятор Kotlin не позволит напрямую обратиться к полю или функции переменной `b`, потому что она может быть `null`. У нас есть несколько возможностей выполнить это обращение:

* Можно проверить значение перед обращением. При этом после проверки `(b != null)` тип `b` будет автоматически приведен к Non-Null типу `String`.

	```
	val l = if (b != null) b.length else -1 
	```

* Можно воспользоваться оператором `?` для безопасного вызова

	```
	val l = b?.length
	```
Результат этого выражения имеет тип `Int?` и будет равен `b.length` если `b` не `null`, или `null` в обратном случае.

* Если, вдруг, мы хотим получить NullPointerException, мы можем воспользоваться оператором `!!`. Выражение `b!!` вернет Non-Null тип `String` если `b != null`, иначе будет вызвана ошибка NullPointerException.

	```
	val l = b!!.length
	```

>Фактически появление NullPointerException возможно только в таких случаях: 
>
>* ошибка вызывается явным способом: `throw NullPointerException()` или используется оператор `!!`.
>* NPE возникает на стороне Java кода.
>* несогласованность данных при инициализации. Например, где-либо используется недоинициализированный ```this```:
>
>```
>	class Foo {
>	    val c: String
>	
>	    init {
>	        bar()
>	        c = ""
>	    }
>	
>	    fun bar() = println(c.length) // NPE here
>	}
>```


**Значения по умолчанию для функций**

Частой практикой в Java является перегрузка методов и конструкторов для реализации аргументов со значением по умолчанию. Для этой цели в Kotlin есть аргументы со [значением по умолчанию](http://kotlinlang.org/docs/reference/functions.html#default-arguments):

```
fun read(b: Array<Byte>, off: Int = 0, len: Int = b.size) {
...
}
```

По факту, аргументы со значением по умолчанию позволяют убрать практически все случаи перегрузки методов и конструкторов, позволяя избавиться от такого бойлерплейт кода.

**Строковые шаблоны**

Строки в Koltin могут содержать [шаблонные выражения (String Templates)](https://kotlinlang.org/docs/reference/basic-types.html#string-templates), т.е. код, результат которого будет высчитан и включен в строку:

```
val s = "abc"
val str = "$s.length is ${s.length}" // evaluates to "abc.length is 3"
```

**Расширенная система свойств и полей классов**

Классы в Kotlin могут иметь [поля и свойства](https://kotlinlang.org/docs/reference/properties.html#properties-and-fields) с расширенными возможностями:

Кастомизируемые геттеры и сеттеры:

```
var stringRepresentation: String
	get() = this.toString()
	set(value) {
		setDataFromString(value) // parses the string and assigns values to other properties
	}		
```
	
Частой задачей является реализация свойства (property), которое вычисляется один раз при первом обращении - так называемое lazy property. В Kotlin такое поле создается очень просто:

```
val lazyValue: String by lazy {
    println("computed!")
    "Hello"
}
```	  

Реализовано это с помощью системы [делегируемых свойств](https://kotlinlang.org/docs/reference/delegated-properties.html). 
	
```
class Example {
	var p: String by Delegate()
}
```
	
Выражение после by — делегат: обращения (get(), set()) к свойству будут обрабатываться этим выражением. Делегат не обязан реализовывать какой-то интерфейс, достаточно, чтобы у него были методы get() и set() с определённой сигнатурой.

Стандартная библиотека Kotlin предоставляет несколько полезных видов делегатов: Ленивые свойства (lazy properties), Observable свойства, свойства хранимые в ассоциативном списке (Map). 

**Автовывод типов**

Kotlin умеет самостоятельно выводить тип выражения (type inference) :

```
val result = sequenceOf(10).map { it.toString() }.flatMap { it.toCharArray().asSequence() }.toList()
```

Kotlin знает что результат выражения `result` имеет тип List\<Char>


**Синглтоны на уровне языка**

Singletone - часто используемый паттерн програмиирования. В Koltin объявить его очень просто с помощью ключевого слова object:

```
object DataProviderManager {
    fun registerDataProvider(provider: DataProvider) {
        // ...
    }

    val allDataProviders: Collection<DataProvider>
        get() = // ...
}
```

**Корутины (Сопрограммы)**

Использование [coroutines](https://kotlinlang.org/docs/reference/coroutines.html) позволяет писать асинхронный код последовательно, т.е. логика в коде последовательная (синхроннная), а работает он асинхронно. При этом потоки не блокируются а суспендятся. 

Если вам приходилось реализовывать последовательность асинхронный операций, то вам скорее всего знакомо такое явление как Callback Hell - это когда колбэки вкладываются друг в друга. Чем длиннее цепочка асинхронных операций, тем больше вложенных колбэков. Читать такой код сложно и в нем велика вероятность ошибки. Корутины позволяют избежать этого.

```
fun sendEmailAsync() = async(CommonPool) {
    val emailTask = async(CommonPool) {
        Thread.sleep(500)
        "email@example.com"
    }

    val messageTask = async(CommonPool) {
        Thread.sleep(200)
        "The message"
    }

    sendEmail(emailTask.await(), messageTask.await())
}
```

Корутины являются так называемыми "легковесными потоками" - их создание и работа требует минимальных затрат. Тогда как создание нативных потоков довольно дорогостоящее занятие. Например:

```
fun main(args: Array<String>) = runBlocking<Unit> {
    val jobs = List(100_000) { // create a lot of coroutines and list their jobs
        launch(CommonPool) {
            delay(1000L)
            print(".")
        }
    }
    jobs.forEach { it.join() } // wait for all jobs to complete
}
```
Этот код запускает 100K корутин, и после одной секунды, каждая из них печатает точку. Этот код запускается без проблем и выполняется достаточно быстро. Повторить такое с нативными потоками достаточно проблематично.

Корутины — очень мощный функционал, который позволяет использовать различные подходы для написания конкурентного кода. Можно использовать готовые решения из библиотеки (kotlinx.coroutine), либо реализовывать свои собственные. 

Небольшой пример демонстрирующий широкие возможности и простоту использования корутин. Предположим у нас есть ненадежные (например подверженные ошибкам соединения) функции `f1` и `f2`. И нам необходимо получить сумму этих функций, пытаясь вызвать каждую из них несколько раз с заданным таймаутом, но не более заданного количества попыток.

```
suspend fun f1(i: Int): Int {
    delay(if (i != 2) 2000L else 200L)
    return 1
}

suspend fun f2(i: Int): Int {
    delay(if (i != 2) 2000L else 200L)
    return 2
}

inline fun <T> retry(n: Int, block: (Int) -> T): T {
    var ex: Throwable? = null
    repeat(n) { i ->
        try { return block(i) }
        catch (e: Throwable) {
            println("Failed with $e")
            ex = e
        }
    }
    throw ex!! /* rethrow last failure */
}

fun <T> asyncRetry(n: Int, time: Long, block: suspend (Int) -> T) =
    async(CommonPool) {
        retry(n) { i ->
            withTimeout(time) {
                block(i)
            }
        }
    }

suspend fun coroutineExample() {
    val retryCount = 3
    val timeout = 500
    val v1 = asyncRetry(retryCount, timeout) { i -> f1(i) }
    val v2 = asyncRetry(retryCount, timeout) { i -> f2(i) }
    println(r1.await() + r2.await())
}
```

Для того чтобы решить такую задачу на Java потребуется написать гораздо больше кода. Тут мог бы помочь RxJava, но даже его использование не даст такую же простоту и легкочитаемость.


Проблемы или вернее сказать нюансы
----

Чтобы статья не получилось излишне хвалебной, следует упомянуть о некоторых проблемах с которыми я столкнулся при написании проекта на Kotlin. Вернее даже сказать это не проблемы, а скорее нюансы использования языка.


**Автоконвертация Java кода**

Android Studio, как и Intelij Idea, позволяют автоматически конвертировать Java код в Kotlin - как файлы целиком так и отдельные куски при копировании и вставке. Конвертация работает очень хорошо, однако сконвертированный код все равно нуждается в проверке. Так в моем случае при конвертации потерялись некоторые строковые константы.

**Приведение типов**

Kotlin очень строг к приведению типов. Следующий код не скомпилируется:

```
var longValue = 1L
...
if (longValue == 0) println("zero") // ошибка компиляции
```

Мы не можем сравнить Long переменную с Int значением `0`, мы должны сравнивать её с Long значением `0L`. Тем не менее компилятор позволяет такое сравнение (по крайней мере в версии 1.1):

```
if (longValue > 0) println("positive")
```
Что, как мне кажется, немного непоследовательно.

**Строгость при использованию var переменных**

Компилятор очень строг при доступе к mutable переменным, предполагая что переменная может использоваться мультипоточно. Утрированный пример:

```
var value : String? = null

fun foo() : Int {
  if (value != null) {
    println("Length is: ${value.length}")  // ошибка компиляции 
  }
}
```

Компилятор выдаст ошибку: Smart cast to 'String' is impossible, because 'value' is a mutable property that could have been changed by this time. 

В данном случае лучше написать:

```
  value?.let {
    println("Length is: ${it.length}")
  }
```

**Модифицированный цикл for**

Привычная по C и Java конструкция для циклических действий `for` в Kotlin была модифицирована:

```
for (step in 0..10) println(step)
```

Т.е. конструкция `for` работает только с итераторами. В данном случае 0..10 это range, у которого есть итератор.


Заключение
----

При всей моей большой любви к Java, можно все-таки сказать что этот язык в некотором роде морально устарел. Java создавалась еще в прошлом веке и, не смотря на активное развитие, её синтаксис и концепции ограничены обратной совместимостью со всеми предыдущеми версиями, начиная с 1995 года. 

Если вам хочется попробовать что-то новое и при этом совместимое с Java тогда Kotlin ваш выбор.


