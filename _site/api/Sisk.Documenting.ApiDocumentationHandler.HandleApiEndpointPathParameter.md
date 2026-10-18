# ApiDocumentationHandler.HandleApiEndpointPathParameter

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointPathParameter.html

## HandleApiEndpointPathParameter(ApiEndpointPathParameter, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointPathParameter_Sisk_Documenting_ApiEndpointPathParameter_Sisk_Core_Routing_Route_}

Filters or customizes a documented path parameter for a route.

```csharp
public virtual bool HandleApiEndpointPathParameter(ApiEndpointPathParameter value, Route route)
```

### Parameters

`value` [ApiEndpointPathParameter](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointPathParameter.md)

The path parameter documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented path parameter.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the path parameter; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
