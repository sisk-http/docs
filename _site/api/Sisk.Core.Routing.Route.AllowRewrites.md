# Route.AllowRewrites

Kind: Property  
Namespace: `Sisk.Core.Routing`  
Assembly: `Sisk.Core.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Core.Routing.Route.AllowRewrites.html

## AllowRewrites {#Sisk_Core_Routing_Route_AllowRewrites}

Gets whether the router can redirect requests to this route into their trailing-slash path when
[ForceTrailingSlash](https://docs.sisk-framework.org/api/Sisk.Core.Http.HttpServerConfiguration.ForceTrailingSlash.md) is enabled.

```csharp
public virtual bool AllowRewrites { get; }
```

### Property Value

[bool](https://learn.microsoft.com/dotnet/api/system.boolean)
