Несмотря на то, что реактивное программирование является относительно новой парадигмой, оно получило очень широкое распространение. Для многих языков уже реализованы библиотеки позволяющие писать код реактивно, которые пользуются большой популярностью: RxJava, RxKotlin, RxSwift, RxJS и т.д.

Довольно сложно дать простое и понятное определение что такое реактивное программирование. Я не смог найти такого. Можно сказать, что реактивное программирование это шаблон `Observer` на стероидах. Или иначе,  реактивное программирование это программирование прежде всего ориентированное на потоки. Основная идея заключается в том, что события и данные представляются в виде потоков, которые можно совмещать, фильтровать, разделять, трансформировать. Звучит довольно-таки абстракно, но надеюсь, что примеры ниже помогут понять как это работает.


Observable
---

Java программисту должен быть известен интерфейс `Iterator`. 

```
interface Iterator<E> {
    boolean hasNext();
    E next();
}
```
Этот интерфейс предоставляет данные в так называемой `pull-based` манере - мы должны сами запрашивать данные у него.

Одним из основных классов в RxJava является `Observable<T>`.  Его публичный интерфейс имеет такие методы: `onNext()`, `onComplete()`, `onError()`.

Концепция этого класса довольно похожа на `Iterator`, с одним важным отличием - данные предоставляются в `push-based` манере. `Observable` со своей стороны решает когда предоставлять данные. Мы лишь должны каким-либо образом реагировать на их поступление. Этот класс предоставляет тот самый поток данных или событий о котором мы говорили в определении.

Пример:

```
    // Iterator
    val iterator = IntStream.range(1, 10).iterator()
    while (iterator.hasNext()) {
        println(iterator.next()) // запрашиваем данные в цикле
    }

    // Observable
    Observable.range(1, 10).subscribe { println(it) } // реагируем на поставляемые данные

```

Следует отметить, что для того чтобы `Observable` начал посылать данные мы должны подписаться на их получение с помощью метода `subscribe`, в который передается параметр с типом `Observer`: 

```
interface Observer<T> {
    void onNext(T t);
    void onError(Throwable t);
    void onCompleted()
}
```

В примере выше с `Observable.range(1, 10)` мы использовали лямбда выражение в качестве метода `onNext`, при этом `onError` и `onCompleted` пустые.

`Observable` может передать произвольное количество данных вызывая метод `onNext` c последующим вызовом `onCompleted` если передача закончена или `onError` если возникла какая-либо ошибка. Так же поток данных может быть бесконечным (например секундомер `Observable.interval(1, TimeUnit.SECONDS)`), тогда `onCompleted` не будет вызван никогда.

`Observable` можно создать самостоятельно:

```
val usersObservable = Observable.create<List<User>> { observer ->
    getUsersFromServer { users ->
        try {
            observer.onNext(users)
            observer.onComplete()
        } catch (e: Throwable) {
            observer.onError(e)
        }
    }
}
```

Еще раз отмечу что создание `Observable` само по себе не приводит к передаче данных. Для этого нужно подписаться к `Observable`, после чего он будет активирован.

```
usersObservable.subscribe(
        { users -> println("Users: $users") },
        { error -> println("Error: $error") },
        { println("Completed.") })
```


### Холодные и горячие Observable
 
Различают два вида `Observable` - холодные (Cold) и горячие (Hot) 
 
В случае холодного `Observable`, каждый подписавшийся к нему `Observer` получит все данные с самого начала, не важно когда он был подписан. Холодный `Observable` можно сравнить с CD-диском - каждый слушатель может прослушать запись с самого начала.

В случае горячего `Observable`, если какой-либо `Observer` подписан не сразу, например с некоторой задержкой после первого, то он может пропустить часть данных. Горячий `Observable` можно сравнить с радиопередачей - если вы начали слушать не сначала, вы очевидно пропустите ее часть. 


Операторы для обработки потока данных
---

Как уже было сказано суть реактивного программирования это работа с потоками. У нас есть класс `Observable` который предоставляет поток данных. Теперь, в качестве примера, рассмотрим некоторые операторы для работы c потоками.

### flatMap

В предыдущем примере нами был реализован `Observable` у которого в потоке данных был всего лишь один элемент - список пользователей, полученный с сервера

```
usersObservable.subscribe { users -> println("Users: $users") }
```
Результат:

```
Users: [Вася, Костя, Лена, Витя]
```
Предположим нам нужно разбить этот список. Сделать из потока с элементам `List<User>` поток с элементами `User`. Для этого существует оператор `flatMap`

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.subscribe { user -> println(user) }
```
Результат:

```
Вася
Костя
Лена
Витя
```

### filter

Предположим нам нужно выбрать только пользователей чьи имена начинаются на определенную букву. Для этого есть оператор `filter`

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.filter { it.name.startsWith("в", ignoreCase = true) }
	.subscribe { user -> println(user) }
```
Результат:

```
Вася
Витя
```

### take

Мы можем выбрать несколько первых элементов с помощью оператора `take`. Например только первый

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.filter { it.name.startsWith("в", ignoreCase = true) }
	.take(1)
	.subscribe { user -> println(user) }
```

Результат:

```
Вася
```

Или последний

```
usersObservable
	...
	.takeLast(1)
	.subscribe { user -> println(user) }
```

Результат:

```
Витя
```

Для того чтобы `takeLast` мог вернуть значение поток должен быть конечным, т.е. `onComplete` был вызван.

### map

Предположим нам нужно преобразовать элементы потока из одного типа в другой. Например мы хотим получить количество букв в именах пользователей

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.map { it.name.length }
	.subscribe { println(it) }
```

результат

```
4
5
4
4
```

### distinct

Или убрать дупликаты из потока

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.map { it.name.length }
	.distinct()
	.subscribe { println(it) }
```

результат

```
4
5
```

Как видно операторы можно легко комбинировать между собой, решая самые различные задачи. Приведенный список далеко не полон и дан только в качестве примера. Кроме того операторы можно создавать самостоятельно.


Мультипоточность
---

Допустим что у нас есть локальная база, в которой кешируются данные с сервера и получить список всех пользователей можно таким образом:

```
usersDao.loadAll()
```

Мы можем легко превратить получение списка пользователей в `Observable`:

```
val usersObservable = Observable.fromCallable {
    usersDao.loadAll()
}
```

Когда мы подпишемся к этому `Observable` мы получим список всех пользователей, аналогично тому как мы это делали раньше. Если это происходит в UI потоке и пользователей достаточно много то UI поток может быть заблокирован достаточно долго, что вряд ли понравится пользователю. `Observable` позволяет легко решить эти проблемы:

```
usersObservable
	.subscribeOn(Schedulers.io())
	.observeOn(AndroidSchedulers.mainThread())
	.subscribe { println(it) }
```

Что здесь происходит - мы запрашиваем данные не в главном потоке, а в пуле потоков для ввода / вывода, используя метод `subscribeOn`. Результат будет получен обратно в главном потоке, благодаря вызову метода `observeOn`.

### subscribeOn

С помощью `subscribeOn` мы даем понять в каком бэкграунд потоке будет создаваться и обрабатываться поток данных. 

`subscribeOn` принимает в качестве параметра `Scheduler`. `Scheduler` это абстракция для управления пулом потоков, аналогично тому как работает `ExecutorService` в Java. В RxJava есть несколько готовых реализаций `Scheduler`, вот некоторые из них: 

 - Schedulers.computation() содержит несколько потоков для вычислений, число потоков зависит от количества процессоров доступных Java на этом устройстве.
 - Schedulers.io() подойдет для операций ввода / вывода, например, чтение или запись в базу данных, запросов к серверу, чтения или записи на диск. Т.е. операций, которые не требуют интенсивных вычислений, и зачастую ожидающих когда данные будут отправлены или получены.
 - Schedulers.newThread() этот поток создаст новый поток когда кто-либо подпишется на `Observable` и после завершения работы поток будет завершен.
 - Можно создать `Scheduler` из `ExecutorService` с помощью `Schedulers.from(executorService)`.
 
`subscribeOn` применяется единожды ко всему пулу операций, неважно где и в каком порядке вы вызвали этот метод. Повторные вызовы `subscribeOn` не будут иметь эффекта.

```
usersObservable
	.subscribeOn(Schedulers.io())
	.flatMap { users -> Observable.from(users) }
	.map { it.name.length }
	.distinct()
	.subscribe { println(it) }
```

аналогично

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.map { it.name.length }
	.distinct()
	.subscribeOn(Schedulers.io())
	.subscribe { println(it) }
```

аналогично

```
usersObservable
	.flatMap { users -> Observable.from(users) }
	.subscribeOn(Schedulers.io())
	.map { it.name.length }
	.distinct()
	.subscribeOn(Schedulers.computation()) // бессмысленно вызывать во второй раз
	.subscribe { println(it) }
```

### observeOn

`observeOn` предназначен для перенаправления цепочки операций в другой поток. В отличие от `subscribeOn` положение `observeOn` влияет на то как будут обрабатываться операции стоящие после него в цепочке операций. Кроме того `observeOn` может быть вызван несколько раз.


```
usersObservable
	.subscribeOn(Schedulers.io())
	.flatMap { users -> Observable.from(users) }
	.observeOn(Schedulers.computation()) // операции ниже будут выполнены на потоках из пулла computation
	.map { it.name.length }
	.distinct()
	.observeOn(AndroidSchedulers.mainThread()) // результат будет напечатан в главном потоке
	.subscribe { println(it) }
```

Как видно любой `Observable` легко использовать как синхронно так и асинхронно, легко переключаясь между потоками, если это необходимо.


Примеры использования
---

Как видно из вышесказанного использование реактивного подхода может быть полезным в самых разных случаях, например:

- взаимодействие с пользователем  (клики, жесты и т.п.), обработка системных событий (GPS, гироскоп и т.п.)
- обработка данных поступающих асинхронно (взаимодействие с сервером)
- многое другое :)

Приведем несколько примеров.

### Retrofit и RxJava

Retrofit очень популярная Android  библиотека для общения с REST сервисами. Поддержка `Observable`, уже включена в нее.

Покажем как с помощью RxJava скомбинировать несколько асинхронных запросов вместе. Например у нас есть два метода API: первый возвращает фотографию, а второй — ее метаданные. 

```
@GET("/user/{id}/photo")
Observable<Photo> getUserPhoto(@Path("id") int id);

@GET("/photo/{id}/metadata")
Observable<Metadata> getPhotoMetadata(@Path("id") int id);
```

Два этих запроса легко скомбинировать вместе.

```
Observable.zip(
    service.getUserPhoto(id),
    service.getPhotoMetadata(id),
    (photo, metadata) -> createPhotoWithData(photo, metadata))
    .subscribeOn(Schedulers.io()) // выполняем в бэкграунд потоке
    .observeOn(AndroidSchedulers.mainThread()) // показываем результат в UI потоке
    .subscribe(photoWithData -> showPhoto(photoWithData));
```

### Поиск с задержкой

Например нам необходимо реализовать поиск с использованием серверного API при этом мы хотим чтобы пользователю в процессе набора сразу показывались результаты. Пока пользователь набирает текст мы не хотим слать все промежуточные строки, чтобы не нагружать устройство ненужными запросами к серверу. Запрос должен быть отправлен если последний ввод от пользователя был, допустим, 300 мс назад.

Сначала создадим `Observable` из `TextWatcher` который следит за вводом пользователя

```
val searchObservable = Observable.create<String?>(object : ObservableOnSubscribe<String?> {
    override fun subscribe(emitter: ObservableEmitter<String?>?) {
        emailEditText.addTextChangedListener(object : TextWatcher {
            override fun afterTextChanged(editable: Editable?) {
                // do nothing
            }

            override fun beforeTextChanged(s: CharSequence?, start: Int, count: Int, after: Int) {
                // do nothing
            }

            override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {
                emitter?.onNext(s?.toString())
            }
        })
    } 
})
```

Этот `Observable` будет поставлять поток пользовательских данных. Наша задача обработать этот поток.

```
searchObservable
        .filter { it.isNotEmpty() }
        .debounce(300, TimeUnit.MILLISECONDS)
        .observeOn(AndroidSchedulers.mainThread())
        .subscribe {
            startSearch(it) // запускаем поиск
        }
```

Здесь всю работу за нас делает оператор `debounce`, который отфильтрует быстрый ввод и вернет последнее значение из потока после заданного периода неактивности.

Если бы мы использовали библиотеку RxBinding, в которой уже реализованы `Observable` для виджетов Android, нам бы не пришлось создавать `Observable` самостоятельно, и пример был бы еще проще.

### Комбинирование асинхронных задач

В статье посвященной Kotlin мы рассматривали следующую задачу, которую решали с помощью `coroutines`. 
У нас есть ненадежные (например подверженные ошибкам соединения) функции `f1` и `f2`. Нам необходимо получить сумму этих функций, пытаясь вызвать каждую из них асинхронно с таймаутом, но не больше заданного числа попыток.  

Решим теперь эту задачу с помощью реактивного подхода.

```
fun f1(i: Int) : Int {
    Thread.sleep(if (i != 2) 2000L else 200L)
    return 1
}
 
fun f2(i: Int) : Int {
    Thread.sleep(if (i != 2) 2000L else 200L)
    return 2
}

fun reactiveExample() {
    val timeout = 500L
    val retryCount = 3
    var counterF1 = 0
    var counterF2 = 0

    val firstTask = Single.fromCallable { f1(counterF1++) }
            .subscribeOn(Schedulers.io())
            .timeout(timeout, TimeUnit.MILLISECONDS)
            .retry { retryNumber, error -> retryNumber < retryCount }

    val secondTask = Single.fromCallable { f2(counterF2++) }
            .subscribeOn(Schedulers.io())
            .timeout(timeout, TimeUnit.MILLISECONDS)
            .retry { retryNumber, error -> retryNumber < retryCount }

    Single.zip(firstTask, secondTask, BiFunction<Int, Int, Int> { a, b -> a + b })
            .observeOn(AndroidSchedulers.mainThread()) 
            .subscribe({ println(it) }, { it.printStackTrace() })
}
```

Здесь `Single` по сути является `Observable`, но только с одним элементом в потоке. У `Single` немного изменен публичный интерфейс, например, вместо `onNext()` и `onComplete()` используется метод `onSuccess()`, который объединяет в себе эти методы.

Результатом работы функции `reactiveExample()` будет `3`. 


Заключение
---

На мой взгляд реактивное программирование, в котором данные и события рассматриваются как потоки, дополняет собой объектно ориентированный подход, в котором события отображаются в виде состояний объектов. Такой подход позволяет легче описать процессы в динамике, так же упрощается написание асинхронного кода. 