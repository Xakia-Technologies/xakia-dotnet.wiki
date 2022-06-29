Creating Legal Intake requests requires the following workflow:

#### Get the Legal Intake request type
This is the definition of the Legal Request and contains all information relevant to the legal request including fields, 
validation requirements and custom fields.

```csharp
var legalIntakeRequestTypeId = Guid.Parse("{legalIntakeRequestTypeId}");
var adminService = new AdminService(xakiaClient);
var legalIntakeRequestType = await adminService.GetLegalRequestTypeAsync(legalIntakeRequestTypeId);
```

#### Create the Legal Request
```csharp
 var legalRequest = new XakiageLegalRequest(legalIntakeRequestType);
```

#### Set the property values
```csharp
legalRequest.ContactName = "Contact Name";
legalRequest.ContactEmail = "Contact Email";
legalRequest.Required = NodaTime.LocalDate.FromDateTime(DateTime.Now);

legalIntakeRequestType.LegalRequestCustomFields?.CustomFieldXakiageRequestTypeAssignments_i18n.ForEach(x =>
{
   var fieldDefinition = legalRequest.LegalRequestType.LegalRequestCustomFields
                            .CustomFieldDefinitions_i18n
                            .FirstOrDefault(fd => fd.CustomFieldDefinitionId == x.CustomFieldDefinitionId);
   var field = legalRequest.CustomFields.FirstOrDefault(f => f.Id == x.CustomFieldDefinitionId);
   if (field != null)
   {
      field.Value = "Field value"; // Ensure type from fieldDefintion.Type
   }
});

legalRequest.CategoryId = legalIntakeRequestType.Categories.FirstOrDefault()?.EntityId ?? Guid.Empty;
legalRequest.DivisionId = legalIntakeRequestType.Divisions.FirstOrDefault()?.EntityId ?? Guid.Empty;
legalRequest.Description = "Description";
legalRequest.Required = NodaTime.LocalDate.FromDateTime(DateTime.Now.AddDays(30));
// etc

legalRequest.DocumentLinks.Add("https://xakiatech.com");
```

#### Submit the request
```csharp
var mattersService = new MattersService(xakiaClient);
var legalRequestId = await mattersService.CreateLegalRequestAsync(Guid.NewGuid(), legalRequest);
```

#### Upload a document to the Legal Request
```csharp
var document = new DocumentContent("C:\\Temp\\Document1.pdf");
await mattersService.CreateLegalRequestDocumentAsync(legalRequestId, document);
```