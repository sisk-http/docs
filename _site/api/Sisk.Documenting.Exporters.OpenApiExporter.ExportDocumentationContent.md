# OpenApiExporter.ExportDocumentationContent

Kind: Method  
Namespace: `Sisk.Documenting.Exporters`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.OpenApiExporter.ExportDocumentationContent.html

## ExportDocumentationContent(ApiDocumentation) {#Sisk_Documenting_Exporters_OpenApiExporter_ExportDocumentationContent_Sisk_Documenting_ApiDocumentation_}

Exports the specified API documentation content to OpenAPI format.

```csharp
public HttpContent ExportDocumentationContent(ApiDocumentation documentation)
```

### Parameters

`documentation` [ApiDocumentation](https://docs.sisk-framework.org/api/Sisk.Documenting.ApiDocumentation.md)

The API documentation to export.

### Returns

[HttpContent](https://learn.microsoft.com/dotnet/api/system.net.http.httpcontent)

An [HttpContent](https://learn.microsoft.com/dotnet/api/system.net.http.httpcontent) representing the exported documentation in JSON format.
