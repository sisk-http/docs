# ApiDocumentationHandler.HandleApiEndpointResponse

Kind: Method  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentationHandler.HandleApiEndpointResponse.html

## HandleApiEndpointResponse(ApiEndpointResponse, Route) {#Sisk_Documenting_ApiDocumentationHandler_HandleApiEndpointResponse_Sisk_Documenting_ApiEndpointResponse_Sisk_Core_Routing_Route_}

Filters or customizes a documented response for a route.

```csharp
public virtual bool HandleApiEndpointResponse(ApiEndpointResponse value, Route route)
```

### Parameters

`value` [ApiEndpointResponse](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiEndpointResponse.md)

The response documentation collected from the route or one of its request handlers.

`route` Route

The route that owns the documented response.

### Returns

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)

[`true`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) to include the response; otherwise, [`false`](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).
