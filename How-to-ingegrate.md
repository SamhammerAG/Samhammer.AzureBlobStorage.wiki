- reference this package to your main project: https://www.nuget.org/packages/Samhammer.AzureBlobStorage/
- initialize the connection in Program.cs
- add the health check to Program.cs (optional)
- add the connection configuration to the appsettings (if the lib is initialized with IConfiguration in Program.cs)

#### Example Program.cs:
```csharp
   var builder = WebApplication.CreateBuilder(args);

   builder.Services.AddDefaultAzureBlobStorage(builder.Configuration);

   builder.Services.AddHealthChecks()
      .AddDefaultAzureBlobStorage()
```

#### Example appsettings configuration:
```json
  "AzureBlobStorageOptions": {
    "ConnectionString": "DefaultEndpointsProtocol=https;AccountName=xxxxxx;AccountKey=xxxxxx;EndpointSuffix=core.windows.net",
    "ContainerName": "DefaultContainerName"
  },
```