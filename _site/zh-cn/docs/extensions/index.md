# 扩展

Source: https://docs.sisk-framework.org/zh-cn/docs/extensions/index.html



## 扩展

- [模型上下文协议](https://docs.sisk-framework.org/zh-cn/docs/extensions/mcp.md): 可以使用 Sisk.ModelContextProtocol 包构建为使用大型语言模型（LLM）的代理模型提供上下文的应用程序：
dotnet add package Sisk.ModelContextProtocol --prerelease 此包提供有用的类和方法，用于构建在 Streamable HTTP 上运行 …
- [JSON-RPC 扩展](https://docs.sisk-framework.org/zh-cn/docs/extensions/json-rpc.md): Sisk 提供了一个实验性的 JSON-RPC 2.0 API 模块，帮助你创建更简洁的应用程序。此扩展严格实现 JSON-RPC 2.0 传输接口，并提供通过 HTTP GET、POST 请求以及 Sisk 的 WebSocket 进行传输。
你可以使用下面的命令通过 Nuget 安装此扩展。请注意，在实验/测试版中 …
- [服务提供者](https://docs.sisk-framework.org/zh-cn/docs/extensions/service-providers.md): Service Providers 是一种将你的 Sisk 应用程序迁移到不同环境的方式，使用可移植的配置文件。此功能允许你在不修改每个环境的应用代码的情况下，更改服务器端口、参数以及其他选项。该模块依赖于 Sisk 的构建语法，可通过 UsePortableConfiguration 方法进行配置。
配置提供程序通过 …
- [INI 配置提供程序](https://docs.sisk-framework.org/zh-cn/docs/extensions/ini-configuration.md): Sisk 提供了一种获取除 JSON 之外的启动配置的方法。实际上，任何实现了 IConfigurationReader 的管道都可以与 PortableConfigurationBuilder.WithConfigurationPipeline 一起使用，从任意文件类型读取服务器配置。 …
- [API 文档](https://docs.sisk-framework.org/zh-cn/docs/extensions/api-documentation.md): Sisk.Documenting 扩展允许您自动为 Sisk 应用程序生成 API 文档。它利用您的代码结构和特性创建一个完整的文档站点，支持导出为 Open API（Swagger）格式。
警告
This package is published as a prerelease (1.7.0-rc3). Its …
- [基本认证（已停用）](https://docs.sisk-framework.org/zh-cn/docs/extensions/basic-auth.md): 小心
已停用，请勿使用。 Sisk.BasicAuth 包不再维护，并已在 NuGet 上标记为已弃用，且没有替代包。其 BasicAuthenticateRequestHandler 不会解码标准 HTTP 客户端发送的 Base64 凭证，导致已认证的请求被拒绝。请使用您自己的请求处理程序实现 Basic 认证，读 …
- [SSL 代理（已停用）](https://docs.sisk-framework.org/zh-cn/docs/extensions/ssl-proxy.md): 小心
已停用，请勿使用。 Sisk.SslProxy 包不再维护，在 NuGet 上已被标记为已弃用，且没有替代包。它已无法针对当前的 Cadente API 编译。若要提供 HTTPS，请使用 Cadente engine 的原生 SSL 支持或在 Working with SSL 中的选项之一。此页面仅作历史参考保 …


