# IExampleParameterTypeHandler.GetParameterExamplesForType

Kind: Method  
Namespace: `Sisk.Documenting.Content`  
Assembly: `Sisk.Documenting.dll`  
Source: https://docs.sisk-framework.org/api/Sisk.Documenting.Content.IExampleParameterTypeHandler.GetParameterExamplesForType.html

## GetParameterExamplesForType(Type) {#Sisk_Documenting_Content_IExampleParameterTypeHandler_GetParameterExamplesForType_System_Type_}

Gets example parameters for the specified `type`.

```csharp
ParameterExampleResult[] GetParameterExamplesForType(Type type)
```

### Parameters

`type` [Type](https://learn.microsoft.com/dotnet/api/system.type)

The type for which to generate example parameters. Cannot be [`null`](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null).

### Returns

[ParameterExampleResult](https://docs.sisk-framework.org/api/Sisk.Documenting.Content.ParameterExampleResult.md)\[\]

An array of [ParameterExampleResult](https://docs.sisk-framework.org/api/Sisk.Documenting.Content.ParameterExampleResult.md) containing example values for the type.
