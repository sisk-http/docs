---
title: "Ручная (расширенная) настройка"
linkTitle: "Ручная настройка"
weight: 10
aliases:
  - "/docs/ru/advanced/manual-setup.html"
sourceHash: "da8290825816a1da"
---

Используйте ручную настройку, когда необходимо собрать части сервера самостоятельно, например, когда один процесс должен предоставлять несколько хостов, портов, маршрутизаторов или пользовательскую конфигурацию сервера. Для большинства приложений API построителя короче и предпочтительнее. Ручная настройка полезна, когда нужен прямой контроль над четырьмя основными компонентами: `Router`, один или несколько объектов `ListeningHost`, `HttpServerConfiguration` и конечный `HttpServer`.

Сначала нам нужно понять концепцию запрос/ответ. Она довольно проста: для каждого запроса должен быть ответ. Sisk следует этому принципу. Давайте создадим метод, который отвечает сообщением «Hello, World!» в HTML, указывая код статуса и заголовки.

```csharp
// Program.cs
using Sisk.Core.Http;
using Sisk.Core.Routing;

static HttpResponse IndexPage(HttpRequest request)
{
    HttpResponse indexResponse = new HttpResponse
    {
        Status = System.Net.HttpStatusCode.OK,
        Content = new HtmlContent(@"
            <html>
                <body>
                    <h1>Hello, world!</h1>
                </body>
            </html>
        ")
    };

    return indexResponse;
}
```

Следующий шаг — связать этот метод с HTTP‑маршрутом.

## Маршрутизаторы

Маршрутизаторы — это абстракции маршрутов запросов и служат мостом между запросами и ответами сервиса. Маршрутизаторы управляют маршрутами сервиса, функциями и ошибками.

Маршрутизатор может иметь несколько маршрутов, и каждый маршрут может выполнять разные операции по этому пути, такие как вызов функции, отдача страницы или предоставление ресурса с сервера.

Создадим наш первый маршрутизатор и привяжем метод `IndexPage` к пути индекса.

```csharp
Router mainRouter = new Router();

mainRouter.MapGet("/", IndexPage);
```

Теперь наш маршрутизатор может принимать запросы и отправлять ответы. Однако `mainRouter` не привязан к хосту или серверу, поэтому сам по себе он не будет работать. Следующий шаг — создать наш `ListeningHost`.

## Хосты прослушивания и порты

[ListeningHost](/api/Sisk.Core.Http.ListeningHost) может размещать маршрутизатор и несколько прослушиваемых портов для одного и того же маршрутизатора. [ListeningPort](/api/Sisk.Core.Http.ListeningPort) — это префикс, на котором HTTP‑сервер будет слушать.

Здесь мы можем создать `ListeningHost`, который указывает на два конечных пункта для нашего маршрутизатора:

```csharp
ListeningHost myHost = new ListeningHost
{
    Router = mainRouter,
    Ports = new ListeningPort[]
    {
        new ListeningPort("http://localhost:5000/")
    }
};
```

Теперь наш HTTP‑сервер будет слушать указанные конечные пункты и перенаправлять запросы к нашему маршрутизатору.

## Конфигурация сервера

Конфигурация сервера отвечает за большую часть поведения самого HTTP‑сервера. В этой конфигурации мы можем связать `ListeningHosts` с нашим сервером.

```csharp
HttpServerConfiguration config = new HttpServerConfiguration();
config.ListeningHosts.Add(myHost); // Добавляем наш ListeningHost в эту конфигурацию сервера
```

Общие параметры конфигурации сервера:

| Свойство | По умолчанию | Когда использовать | Примечания |
| --- | --- | --- | --- |
| [RemoteRequestsAction](/api/Sisk.Core.Http.HttpServerConfiguration.RemoteRequestsAction) | `RequestListenAction.Accept` | Сервис должен отклонять нелокальные запросы, если они не проходят через доверенный обратный прокси. | Устанавливайте `Drop` только при ясной топологии развертывания. |
| [IncludeRequestIdHeader](/api/Sisk.Core.Http.HttpServerConfiguration.IncludeRequestIdHeader) | `false` | Клиентам или прокси нужен идентификатор запроса Sisk в заголовке ответа `X-Request-Id`. | Сочетайте с журналами, содержащими `HttpRequest.RequestId`. |
| [IdleConnectionTimeout](/api/Sisk.Core.Http.HttpServerConfiguration.IdleConnectionTimeout) | `120` seconds | Неактивные keep-alive соединения следует закрывать рано или поздно. | Применяется движком HTTP. |
| [NormalizeHeadersEncodings](/api/Sisk.Core.Http.HttpServerConfiguration.NormalizeHeadersEncodings) | `false` | Вы получаете заголовки с несоответствием кодировок. | Это требует дополнительных ресурсов; оставляйте отключённым, если не требуется. |
| [SendSiskHeader](/api/Sisk.Core.Http.HttpServerConfiguration.SendSiskHeader) | `true` | Нужно скрыть или показать заголовок `X-Powered-By` от Sisk. | Отключайте для более строгих политик заголовков в продакшене. |
| [OptionsLogMode](/api/Sisk.Core.Http.HttpServerConfiguration.OptionsLogMode) | `LogOutput.Both` | Нужно уменьшить или перенаправить логи, генерируемые автоматической обработкой `OPTIONS`. | Использует те же значения режима логов, что и маршруты. |
| [AsyncRequestProcessing](/api/Sisk.Core.Http.HttpServerConfiguration.AsyncRequestProcessing) | `true` | Требуется детерминированная обработка одиночных запросов для диагностики. | Отключение снижает пропускную способность. |
| [DisposeDisposableContextValues](/api/Sisk.Core.Http.HttpServerConfiguration.DisposeDisposableContextValues) | `true` | Значения в контейнере запроса, реализующие `IDisposable`, должны автоматически освобождаться. | Оставляйте включённым, если управление владением не реализовано иначе. |
| [ConvertIAsyncEnumerableIntoEnumerable](/api/Sisk.Core.Http.HttpServerConfiguration.ConvertIAsyncEnumerableIntoEnumerable) | `true` | Обработчики значений должны получать асинхронные перечисления как блокирующие перечисления. | Отключайте, если реализуете собственную обработку async‑stream. |
| [KeepAlive](/api/Sisk.Core.Http.HttpServerConfiguration.KeepAlive) | `true` | Соединения должны оставаться переиспользуемыми после ответов. | Отключайте для клиентов или промежуточных узлов, плохо работающих с постоянными соединениями. |
| [ForceTrailingSlash](/api/Sisk.Core.Http.HttpServerConfiguration.ForceTrailingSlash) | `false` | GET‑маршруты должны перенаправлять на URL с завершающим слешем. | Применяется только к маршрутам без регулярных выражений. |
| [MaximumContentLength](/api/Sisk.Core.Http.HttpServerConfiguration.MaximumContentLength) | `100 MB` | Тела запросов или сообщения WebSocket требуют другого ограничения размера. | По умолчанию было `0` (неограниченно) до Sisk 1.7. Установите `0`, чтобы снять ограничение. |
| [EnableAutomaticResponseCompression](/api/Sisk.Core.Http.HttpServerConfiguration.EnableAutomaticResponseCompression) | `false` | Ответы должны автоматически сжиматься, если клиент это поддерживает. | Уже сжатые ответы `CompressedContent` не сжимаются повторно. |

Далее создаём наш HTTP‑сервер:

```csharp
HttpServer server = new HttpServer(config);
server.Start();    // Запускает сервер
Console.ReadKey(); // Предотвращает завершение приложения
```

Теперь мы можем собрать исполняемый файл и запустить наш HTTP‑сервер командой:

```bash
dotnet watch
```

Во время выполнения откройте браузер и перейдите по пути сервера — вы должны увидеть:

<img src="/assets/img/localhost.png" >
