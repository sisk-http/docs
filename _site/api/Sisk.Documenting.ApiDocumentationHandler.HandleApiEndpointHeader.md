# ApiDocumentationHandler.HandleApiEndpointHeader

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointHeader.html

## HandleApiEndpointHeader(ApiEndpointHeader, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointHeader_Sisk_Documenting_ApiEndpointHeader_Sisk_Core_Routing_Route_}

Filters or customizes a documented request header for a route.

```csharp
public virtual bool HandleApiEndpointHeader(ApiEndpointHeader value, Route route)
```

### Parameters

`value` [ApiEndpointHeader](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointHeader.md)

The header documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented header.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the header; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
