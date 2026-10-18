# ApiGenerationContext.ContentSchemaTypeHandler

Kind: Property  
Namespace: `Sisk.Documenting`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.ApiGenerationContext.ContentSchemaTypeHandler.html

## ContentSchemaTypeHandler {#Sisk_Documenting_ApiGenerationContext_ContentSchemaTypeHandler}

Gets or sets the handler used to process content schema types.

```csharp
public IContentSchemaTypeHandler? ContentSchemaTypeHandler { get; set; }
```

### Property Value

[IContentSchemaTypeHandler](https://docs.sisk-framework.org/api/Sisk.Documenting.Content.IContentSchemaTypeHandler.md)?

### Remarks

Assign an implementation of [IContentSchemaTypeHandler](https://docs.sisk-framework.org/api/Sisk.Documenting.Content.IContentSchemaTypeHandler.md) to customize how content
            schema types are interpreted or validated. If [`null`](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null), default handling will be used.
