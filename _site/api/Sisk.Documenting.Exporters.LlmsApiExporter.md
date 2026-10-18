# LlmsApiExporter

Kind: Class  
Namespace: `Sisk.Documenting.Exporters`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.html

Exports API documentation in a simple markdown format that can be easily rendered by LLMs or other tools.

```csharp
public sealed class LlmsApiExporter : IApiDocumentationExporter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[LlmsApiExporter](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.md)

#### Implements

[IApiDocumentationExporter](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.IApiDocumentationExporter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

| Name | Description |
| --- | --- |
| [LlmsApiExporter\(\)](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.-ctor.md#Sisk_Documenting_Exporters_LlmsApiExporter__ctor) | Initializes a new instance of the LlmsApiExporter class. |
| [LlmsApiExporter\(string?\)](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.-ctor.md#Sisk_Documenting_Exporters_LlmsApiExporter__ctor_System_String_) | Initializes a new instance of the LlmsApiExporter class with the specified hostname. |
| [LlmsApiExporter\(string?, string\)](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.-ctor.md#Sisk_Documenting_Exporters_LlmsApiExporter__ctor_System_String_System_String_) | Initializes a new instance of the [LlmsApiExporter](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.md) class with the specified hostname and header text. |
| [LlmsApiExporter\(string?, string?, string?\)](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.-ctor.md#Sisk_Documenting_Exporters_LlmsApiExporter__ctor_System_String_System_String_System_String_) |  |

## Properties

| Name | Description |
| --- | --- |
| [FooterText](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.FooterText.md#Sisk_Documenting_Exporters_LlmsApiExporter_FooterText) |  |
| [HeaderText](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.HeaderText.md#Sisk_Documenting_Exporters_LlmsApiExporter_HeaderText) | Gets or sets the header text to be displayed at the beginning of the exported documentation. |
| [Hostname](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.Hostname.md#Sisk_Documenting_Exporters_LlmsApiExporter_Hostname) | Gets or sets the hostname to be used in generated endpoint URLs. If not set, the exporter will attempt to use the Host header from the current HTTP request, or fall back to relative URLs if no Host information is available. |

## Methods

| Name | Description |
| --- | --- |
| [ExportDocumentationContent\(ApiDocumentation\)](https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.ExportDocumentationContent.md#Sisk_Documenting_Exporters_LlmsApiExporter_ExportDocumentationContent_Sisk_Documenting_ApiDocumentation_) | Exports the specified API documentation content. |
