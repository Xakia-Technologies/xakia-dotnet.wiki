### Document API Examples
These documents API example are only valid for a location when the feature is enabled in Xakia Admin.

#### Get folders and documents on a Matter

```csharp
var matterId = Guid.Parse("matterId");
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();
var documentsService = new DocumentsService(xakiaClient, dmsProviders.First(d => d.DmsProviderType == "XakiaDms").DmsProviderId);
var matterDocuments = await documentsService.GetMatterDocumentsAsync(matterId);
```

#### Create a folder on a Matter

```csharp
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();
var documentsService = new DocumentsService(xakiaClient, dmsProviders.First(d => d.DmsProviderType == "XakiaDms").DmsProviderId);

var folder = new FolderMetadata { Name = "FolderName" };
var folderResponse = await documentsService.CreateMatterFolderAsync(matterId, folder);
```

#### Create a sub-folder on a Matter

```csharp
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();
var documentsService = new DocumentsService(xakiaClient, dmsProviders.First().DmsProviderId);
var matterDocuments = await documentsService.GetMatterDocumentsAsync(matterId);

var folder = new FolderMetadata { Name = "SubFolderName", ParentId = matterDocuments.Folders.First(d => d.DmsProviderType == "XakiaDms").FolderId };
var folderResponse = await documentsService.CreateMatterFolderAsync(matterId, folder);
```

#### Upload a document to a Matter

```csharp
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();
var documentsService = new DocumentsService(xakiaClient, dmsProviders.First(d => d.DmsProviderType == "XakiaDms").DmsProviderId);

var file = new FileInfo("pathOfDocument");
using (var streamReader = new StreamReader(file.FullName))
{
     var documentContent = new DocumentContent
     {
          Filename = file.Name,
          Stream = streamReader.BaseStream
     };

     var documentResponse = await documentsService.CreateMatterDocumentAsync(matterId, documentContent);
}
```

#### Upload a document to a sub-folder on a Matter

```csharp
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();
var documentsService = new DocumentsService(xakiaClient, dmsProviders.First(d => d.DmsProviderType == "XakiaDms").DmsProviderId);
 var matterDocuments = await documentsService.GetMatterDocumentsAsync(matterId);

var file = new FileInfo("pathOfDocument");
using (var streamReader = new StreamReader(file.FullName))
{
     var documentContent = new DocumentContent
     {
          Filename = file.Name,
          Stream = streamReader.BaseStream
     };
      var documentMetaData = new DocumentMetadata
     {
         Description = "Document uploaded via API",
         FolderId = matterDocuments.Folders.First().FolderId.ToString()
     };

     var documentResponse = await documentsService.CreateMatterDocumentAsync(matterId, documentMetaData, documentContent);
}
```


#### Rename a document on a Matter

```csharp
var adminService = new AdminService(xakiaClient);
var dmsProviders = await adminService.GetDmsProvidersAsync();

var documentsService = new DocumentsService(xakiaClient, dmsProviders.First(d => d.DmsProviderType == "XakiaDms").DmsProviderId);
var matterDocuments = await documentsService.GetMatterDocumentsAsync(MatterId);
var document = matterDocuments.Documents.First();
var documentRequest = new DocumentNameRequest
{
     Name = $"Updated_{document.Filename}"
};

var documentResponse = await documentsService.RenameMatterDocumentAsync(MatterId, document.DocumentId, documentRequest);
```