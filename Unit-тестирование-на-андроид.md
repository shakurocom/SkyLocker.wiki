# Тестирование кода на android
###### Version 1.0.0

## Что тестировать

В идеальном мире, в котором нет дедлайнов и сроки разработки не ограничены ничем, можно было бы писать тесты покрывающие 100% проекта. В реальном мире, если есть возможность написать тесты, имеет смысл в первую очередь покрыть тестами код, отвечающий за бизнес логику. Если бизнес логика хорошо энкапсулирована в отдельном месте (например в интеракторах, как это предусмотрено в `Clean architecture`) написать тесты для нее будет достаточно просто. 

## Модульное тестирование (Unit tests)
Каждый модуль тестируется отдельно, его зависимости подменяются моками (заглушками). Такое тестирование называется модульным или  unit тестированием. Unit тесты зачастую могут выполнятся на JVM, не требуя запуска на устройстве или эмуляторе, что значительно сокращает время выполнения тестов.

Библиотека [Mockito](https://github.com/mockito/mockito) может быть полезна для создания заглушек и эмулирования нужного поведения.

Например у нас есть `QuizInteractor` в котором есть метод `getQuiz()`. При каждом 5-ом вызове этого метода интерактор должен запросить обновление данных (бизнес логика) при помощи `skyEngRepository.refreshData()`.

Интерактор

```kotlin
class QuizInteractor(val skyEngRepository: SkyEngRepository) {
	
    fun getQuiz(): Single<Quiz> {
    	...
    }
}    
```

Тест

```kotlin
class QuizInteractorTest {

    @Test
    fun check_refresh_called() {
    	val skyEngRepository = mock<SkyEngRepository>()
		val quizInteractor = QuizInteractor(skyEngRepository)
		(1..5).forEach {
		    // проверяем что метод refreshData() еще не вызывался 
		    verify(skyEngRepository, never()).refreshData()
		    // получаем Single<Quiz> и проверяем что ошибок не было
		    quizInteractor.getQuiz().test().apply {
		        awaitTerminalEvent()
		        assertNoErrors()
		    }
		}
		// проверяем что метод `skyEngRepository.refreshData()` был вызван после 5-го вызова `getQuiz()`
    	verify(skyEngRepository).refreshData()
    }
}
```

## Интеграционное тестирование

При интеграционном тестировании отдельные программные модули объединяются и тестируются в группе. Примеры таких групп:  api + model, api + model + presenter, api + model + presenter + view. Зависимости на границах групп подменяются моками (заглушками), аналогично тому как это делается при модульном тестировании.

## Функциональное тестирование

Это тестирование в целях проверки функциональной работоспособности приложения. Как правило для этого составляется карта приложения с точки зрения действий пользователя. Из этой карты можно выделить use cases, которые будут тестироваться.

Например:

- Открыть приложение, проверить видимость элементов
- Ввести тестового пользователя, нажать кнопку Login
- Проверить результат при успешном действии
- Проверить результат в случае ошибки

 Пример функционального теста - в случае нажатия кнопки отмена, текущий экран должен быть закрыт
 
```
 class QuizTest {

    @Rule
    @JvmField
    var activityRule = ActivityTestRule<QuizActivity>(QuizActivity::class.java, false, false)    
    ...

    @Test
    fun test_all_displayed() {
        activityRule.launchActivity(Intent())
        onView(Matchers.allOf(withId(R.id.wordTextView), withText(testQuiz.text)))
                .check(matches(isDisplayed()))
        onView(Matchers.allOf(withId(R.id.definitionTextView), withText(testQuiz.definition)))
                .check(matches(isDisplayed()))
        testQuiz.answers.forEach {
            onView(withText(it.text)).check(matches(isDisplayed()))
        }
    }

    @Test
    fun test_skip() {
        activityRule.launchActivity(Intent())
        onView(withId(R.id.skipQuizButton)).perform(click())
        Assert.assertTrue(activityRule.activity.isFinishing)
    }    
    ...
}
```

# Mockito 

Mockito — очень удобная библиотека для создания мок-объектов. 

Ниже несколько нетривиальных случаев, которых нет в документации / примерах.

## Заглушка с сохранением состояния

Предположим нам нужно  cоздать заглушку, которая позволит сохранять и получать данные (например если нам нужно сделать заглушку для `SharedPreferences`). Во время теста данные должны сохраняться в полях мок-объекта и считываться оттуда.

```
mock<Settings> {
	// текущее состояние будет храниться в этой переменной
   var mockFlag = false 
   // при чтении из settings.flag будет возвращено текущее значение mockFlag
   doAnswer { mockFlag }.whenever(it).flag 
   // при записи в settings.flag значение будет сохранено в mockFlag
   doAnswer { mockFlag = it.arguments[0] as Boolean }.whenever(it).flag = anyBoolean() 
}
```


## Заглушка для метода с колбэком

Предположим нам нужно создать заглушку для метода, у которого есть колбэк (с параметрами или без). При вызове этого метода из теста, в результат должен быть вызван колбэк с нужным результатом. 

Например нам нужно сделать заглушку для метода `Server.login()`.

```
class Server {

	fun login(email: String, password: String, callback: (User?, Throwable?) -> Unit) {
		...
	}
}
```

Заглушка:

```
val server = mock<Server>()

// при вызове server.login() вернется мок юзер
argumentCaptor<(User?, Throwable?) -> Unit>().let {
    verify(server).login(any(), any(), it.capture())
    it.firstValue.invoke(mock<User>(), null)
}
```

## Заглушка для Observable

Предположим у нас есть сервис, отслеживающий некоторое состояние телефона (местоположение, звонки и т.д.). Мы получаем события из сервиса с помощью RxJava. 

Например при вызове `QuizInteractor.registerRingListener()` необходимо вместо реального сервиса подписаться к заглушке. 

```
val mockRingObservable: PublishSubject<Unit> = PublishSubject.create<Unit>()
val mockInteractor = mock<QuizInteractor>() {
    val callbackCaptor = argumentCaptor<(Unit) -> Unit>()
    doAnswer { mockRingObservable.subscribe(callbackCaptor.firstValue) }
            .whenever(it).registerRingListener(callbackCaptor.capture()	
}
```

Теперь мы можем сэмулировать системное событие в тесте (в данном случае звонок) вызвав `mockRingObservable.onNext()`.