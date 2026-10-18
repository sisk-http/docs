---
title: "SSL プロキシ（廃止）"
linkTitle: "SSL プロキシ（廃止）"
weight: 100
aliases:
  - "/docs/jp/extensions/ssl-proxy.html"
sourceHash: "f89a3a3135ad2068"
---

> [!CAUTION]
> **廃止されました。使用しないでください。** Sisk.SslProxy パッケージはもはやメンテナンスされておらず、NuGet で非推奨となっています。代替パッケージはありません。現在の Cadente API に対してコンパイルできません。HTTPS を提供するには、[Cadente engine](/docs/cadente) のネイティブ SSL サポートまたは [Working with SSL](/docs/ssl) のいずれかのオプションを使用してください。このページは歴史的参照のために残されています。

Sisk SSL Proxy は、Sisk の [ListeningHost](/api/Sisk.Core.Http.ListeningHost) に HTTPS 接続を提供し、HTTPS メッセージを安全でない HTTP コンテキストへルーティングするモジュールです。このモジュールは、SSL をサポートしない [HttpListener](https://learn.microsoft.com/pt-br/dotnet/api/system.net.httplistener?view=net-8.0) を使用して実行するサービスに対して SSL 接続を提供するために作られました。

プロキシは同じアプリケーション内で実行され、HTTP/1.1 メッセージをリッスンし、同じプロトコルで Sisk に転送します。現在、この機能は非常に実験的であり、製品環境で使用するには不安定な可能性があります。

現時点では、SslProxy は keep-alive、チャンク化エンコーディング、WebSocket など、ほぼすべての HTTP/1.1 機能をサポートしています。SSL プロキシへのオープン接続の場合、ターゲットサーバーへの TCP 接続が作成され、プロキシは確立された接続へ転送されます。

SslProxy は次のように HttpServer.CreateBuilder と組み合わせて使用できます:

```csharp
using var app = HttpServer.CreateBuilder(port: 5555)
    .UseRouter(r =>
    {
        r.MapGet("/", request =>
        {
            return new HttpResponse("Hello, world!");
        });
    })
    // プロジェクトに SSL を追加
    .UseSsl(
        sslListeningPort: 5567,
        new X509Certificate2(@".\ssl.pfx", password: "12345")
    )
    .Build();

app.Start();
```

プロキシ用に有効な SSL 証明書を提供する必要があります。ブラウザーが証明書を受け入れるようにするため、証明書をオペレーティングシステムにインポートして正しく機能するようにしてください。
