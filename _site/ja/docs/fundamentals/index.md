# 基礎

Source: https://docs.sisk-framework.org/ja/docs/fundamentals/index.html



## 基礎

- [ルーティング](https://docs.sisk-framework.org/ja/docs/fundamentals/routing.md): Router はサーバー構築の最初のステップです。URL とそのメソッドをサーバーが実行するアクションにマッピングするエンドポイントである Route オブジェクトを保持する役割を担います。各アクションはリクエストを受け取り、クライアントへレスポンスを返すことを担当します。
ルートはパス式（「パスパターン」）とリッスン …
- [リクエストハンドリング](https://docs.sisk-framework.org/ja/docs/fundamentals/request-handlers.md): リクエストハンドラ（ミドルウェアとも呼ばれます）は、ルーター上でリクエストが実行される前後に実行される関数です。ルート単位またはルーター単位で定義できます。
リクエストハンドラには 2 種類あります。
BeforeResponse: ルーターアクションを呼び出す前にリクエストハンドラが実行されることを示します。 …
- [リクエスト](https://docs.sisk-framework.org/ja/docs/fundamentals/requests.md): Requests は HTTP リクエストメッセージを表す構造体です。 HttpRequest オブジェクトは、アプリケーション全体で HTTP メッセージを処理するための便利な機能を提供します。
HTTP リクエストは、メソッド、パス、バージョン、ヘッダー、ボディで構成されます。
このドキュメントでは、これらの要素を …
- [Responses](https://docs.sisk-framework.org/ja/docs/fundamentals/responses.md): Responses は HTTP リクエストに対する HTTP レスポンスのオブジェクトを表します。サーバーはリソース、ページ、ドキュメント、ファイル、またはその他のオブジェクトへの要求の結果として、クライアントに送信します。
HTTP レスポンスはステータス、ヘッダー、コンテンツで構成されます。
このドキュメントでは …


