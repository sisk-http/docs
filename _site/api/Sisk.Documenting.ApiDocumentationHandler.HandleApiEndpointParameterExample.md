# ApiDocumentationHandler.HandleApiEndpointParameterExample

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointParameterExample.html

## HandleApiEndpointParameterExample(ApiEndpointParameterExample, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointParameterExample_Sisk_Documenting_ApiEndpointParameterExample_Sisk_Core_Routing_Route_}

Filters or customizes a documented request parameter example for a route.

```csharp
public virtual bool HandleApiEndpointParameterExample(ApiEndpointParameterExample value, Route route)
```

### Parameters

`value` [ApiEndpointParameterExample](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointParameterExample.md)

The parameter example collected from the route or one of its request handlers.

`route` Route

The route that owns the documented parameter example.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the parameter example; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
