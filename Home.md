# Getting Started
* Retrieve your API details
* Navigate to Xakia Admin -> Developers Section
* Select the 'Create Key' button

Note your Client Id, Secret and header values

### Create a XakiaClient

A XakiaClient is the foundation for API calls. Create a client using a new XakiaClientOptions with your API details:
```csharp
var xakiaClient = new XakiaClient(new XakiaClientOptions("clientId",
                "clientSecret",
                XakiaRegion.Australia,
                 Guid.Parse("tenantId"),
                 Guid.Parse("locationId")
            ));
```

Instantiate a service with the XakiaClient instance.
```csharp
var matterService = new MattersService(xakiaClient);
```
