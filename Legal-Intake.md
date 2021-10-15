Creating Legal Intake requests requires the following workflow:

#### Get the Legal Intake request type
```csharp
var legalIntakeRequestId = Guid.Parse("legalIntakeId");
var adminService = new AdminService(xakiaClient);
var legalIntakeRequest = await adminService.GetLegalRequestTypeAsync(legalIntakeRequestId);
```