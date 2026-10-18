# LlmsApiExporter.Hostname

Kind: Property  
Namespace: `Sisk.Documenting.Exporters`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.Exporters.LlmsApiExporter.Hostname.html

## Hostname {#Sisk_Documenting_Exporters_LlmsApiExporter_Hostname}

Gets or sets the hostname to be used in generated endpoint URLs. If not set, the exporter will attempt to use the Host header from the current HTTP request, or fall back to relative URLs if no Host information is available.

```csharp
public string? Hostname { get; set; }
```

### Property Value

[string](https://learn.microsoft.com/dotnet/api/system.string)?
