# ApiDocumentationHandler.HandleApiEndpointRequestExample

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointRequestExample.html

## HandleApiEndpointRequestExample(ApiEndpointRequestExample, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointRequestExample_Sisk_Documenting_ApiEndpointRequestExample_Sisk_Core_Routing_Route_}

Filters or customizes a documented request example for a route.

```csharp
public virtual bool HandleApiEndpointRequestExample(ApiEndpointRequestExample value, Route route)
```

### Parameters

`value` [ApiEndpointRequestExample](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointRequestExample.md)

The request example documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented request example.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the request example; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
