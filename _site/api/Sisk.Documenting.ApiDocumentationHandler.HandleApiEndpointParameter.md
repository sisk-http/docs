# ApiDocumentationHandler.HandleApiEndpointParameter

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointParameter.html

## HandleApiEndpointParameter(ApiEndpointParameter, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointParameter_Sisk_Documenting_ApiEndpointParameter_Sisk_Core_Routing_Route_}

Filters or customizes a documented request parameter for a route.

```csharp
public virtual bool HandleApiEndpointParameter(ApiEndpointParameter value, Route route)
```

### Parameters

`value` [ApiEndpointParameter](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointParameter.md)

The parameter documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented parameter.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the parameter; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
