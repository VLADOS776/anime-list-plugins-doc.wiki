### Содержание

-   [$event](#event)
-   [newPlugin](#newplugin)
-   [hasPlugin](#hasplugin)
-   [getAllPlugins](#getallplugins)
-   [loadAllPlugins](#loadallplugins)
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
    -   `plug.init` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается при загрузке скрипта
    -   `plug.onEvent` **[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)?** Функция, которая вызывается при каком-то событии

## hasPlugin

Проверка на наличие плагина

**Parameters**

-   `params` **[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)** Параметры (optional, default `{}`)
    -   `params.name` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Название плагина
    -   `params.id` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** id плагина
    -   `params.version` **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)?** Версия плагина

Returns **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**

## getAllPlugins

Получить список всех плагинов

Returns **[array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)** Список всех плагинов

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

##