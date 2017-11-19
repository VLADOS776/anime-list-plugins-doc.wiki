### Содержание

-   [$event](#event)
-   [newPlugin](#newplugin)
-   [newSource](#newsource)
-   [hasPlugin](#hasplugin)
-   [hasSource](#hassource)
-   [require](#require)
-   [getPlugin](#getplugin)
-   [getAllPlugins](#getallplugins)
-   [getAllSources](#getallsources)
-   [loadAllPlugins](#loadallplugins)``
-   [pluginsDir](#pluginsdir)
-   [hasUpdate](#hasupdate)

## $event

Отправить событие всем плагинам

**Parameters**

-   `event` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Объект события
    -   `event.type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Тип события

## newPlugin

Создать новый плагин

**Parameters**

-   `opt` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Параметры плагина
    -   `opt.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Название плагина
    -   `opt.version` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Версия плагина
    -   `opt.id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** id плагина. Может состоять из цифр, английских букв и знаков "-", "\_"
    -   `opt.description` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Описание плагина
    -   `opt.author` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Автор плагина
    -   `opt.dependencies` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Зависимости плагина
-   `plug` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Объект плагина
    -   `plug.init` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается один раз при загрузке плагина
    -   `plug.onEvent` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается при каком-то событии
    -   `plug.mount` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается каждый раз при включении плагина
    -   `plug.dismount` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается каждый раз при выключении плагина

## newSource

Создать новый источник информации.
Доступно с версии 1.6.0

**Parameters**

-   `opt` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Параметры источника
    -   `opt.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Название источника
    -   `opt.id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** ID источника
    -   `opt.version` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Версия
    -   `opt.type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Тип информации в источнике (anime или manga)
    -   `opt.source` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** host адерес источника (например 'mysite.com')
    -   `opt.description` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Описание
    -   `opt.author` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Автор
    -   `opt.dependencies` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Зависимости
-   `source` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Объект источника
    -   `source.init` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция вызывается при старте программы, если источник активирован
    -   `source.search` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Эта функция вызывается, когда пользователь ввел запрос в поиске
    -   `source.info` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Эта функция вызывается, когда пользователь выбирает аниме из поиска
    -   `source.watch` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Эта функция вызывается, когда пользователь нажимает кнопку "Смотреть"

## hasPlugin

Проверка на наличие плагина

**Parameters**

-   `params` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Параметры (optional, default `{}`)
    -   `params.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Название плагина
    -   `params.id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** id плагина
    -   `params.version` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Версия плагина

Returns **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## hasSource

Есть ли источник информации.
Доступно с версии 1.6.0

**Parameters**

-   `type` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** Тип источника (anime или manga)
-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** ID источника

Returns **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## require

Обёртка над require.
Доступно с версии 1.6.0

**Parameters**

-   `name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** название модуля

Returns **any** Модуль

## getPlugin

Получить плагин по id.
Доступно с версии 1.6.0

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** id плагина

Returns **([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | null)** Плагин

## getAllPlugins

Получить список всех плагинов

Returns **[array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)** Список всех плагинов

## getAllSources

Получить список всех источников.
Доступно с версии 1.6.0

Returns **[array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)** Список всех источников

## loadAllPlugins

Загрузить все плагины. Срабатывает при старте программы

## pluginsDir

Путь до папки с плагинами

Returns **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

## hasUpdate

Проверка на наличие обновлений

**Parameters**

-   `id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)** ID плагина

Returns **[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)** Массив с плагинами, у которых совпадает id и версия больше, чем у установленного или пустой массив.