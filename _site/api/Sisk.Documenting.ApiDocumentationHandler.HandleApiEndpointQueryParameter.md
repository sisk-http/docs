# ApiDocumentationHandler.HandleApiEndpointQueryParameter

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointQueryParameter.html

## HandleApiEndpointQueryParameter(ApiEndpointQueryParameter, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointQueryParameter_Sisk_Documenting_ApiEndpointQueryParameter_Sisk_Core_Routing_Route_}

Filters or customizes a documented query parameter for a route.

```csharp
public virtual bool HandleApiEndpointQueryParameter(ApiEndpointQueryParameter value, Route route)
```

### Parameters

`value` [ApiEndpointQueryParameter](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointQueryParameter.md)

The query parameter documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented query parameter.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the query parameter; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
