#Overview

##The Telerik Document Processing is a set of libraries, which provide you with a complete set of APIs, for manipulation of the most commonly used flow, fixed and spreadsheet document formats for web and desktop .NET applications without relying on third party software (MS Office, Adobe Acrobat).
![img](./images/Document2.PNG)
### Added P8.DocumentProcessing library in template.
![img](./images/Document1.PNG)
#### PDF Document Processing 
* Telerik PdfProcessing provides easy to use API which allows code-only generation of PDF documents. 
* This example demonstrates how to create a document containing images, text and shapes and export it to PDF.
![img](./images/Document3.png)
![img](./images/Document4.PNG)

Blazor Client
```
<TelerikButton OnClick="@ExportPDF" Icon="file-pdf" Title="Export PDF"></TelerikButton>

@code{
public async Task ExportPDF() {
        IsLoad = true;
        var response = await _httpUtil.GetAsync("documentprocessing/exporttopdf");
        var fileData = await response.Content.ReadAsByteArrayAsync();
        Save(fileData, "application/pdf", "Sample Document.pdf");
    }
}
```
API Server
```
    [HttpGet]
    [Route("exporttopdf")]
    [AccessCodeAuthorize("AA01")]
    public async Task<IActionResult> ExportToPDF() {
        RadFixedDocument? document = DocumentGenerator.CreateDocument();
        WaterMark waterMark = new WaterMark {
            Text = "Water Mark Demo",
            Transparency = 100,
            Angle = -45
        };
        _pdfProcessing.AddWaterMark(document, waterMark);
        var pdfFile = _pdfProcessing.GetPDFByte(document);
        return File(pdfFile, "application/pdf");
    }
```
```
 public byte[] GetPDFByte(object generatedDocument) {
            if (generatedDocument == null) {
                throw new ArgumentNullException(nameof(generatedDocument));
            }
            FontsProviderBase fontsProvider = new FontsProvider();
            FixedExtensibilityManager.FontsProvider = fontsProvider;
            PdfFormatProvider formatProvider = new PdfFormatProvider();
            formatProvider.ExportSettings.ImageQuality = ImageQuality.High;
            using MemoryStream stream = new MemoryStream();
            RadFixedDocument? document = generatedDocument as RadFixedDocument;
            formatProvider.Export(document, stream);
            var fileData = DataConverter.StreamToByte(stream);
            return fileData;

        }
```

#### Word Document Processing
* The Telerik WordsProcessing toolset allows you to convert documents from one rich text file format to another - DOCX, RTF, HTML and TXT. Use intuitive API to also generate documents programmatically.
* This example demonstrates how to create a document containing font style, text and shapes and export it to .docx file. 

Blazor Client
```
<TelerikButton OnClick="@ExportDocx" Icon="file-word" Title="Export Docx"></TelerikButton>

@code{
public async Task ExportDocx() {
        IsLoad = true;
        var response = await _httpUtil.GetAsync("documentprocessing/exporttodocx");
        var fileData = await response.Content.ReadAsByteArrayAsync();
        Save(fileData, "application/vnd.openxmlformats-officedocument.wordprocessingml.document", "Sample Document.docx");
    }
}
```
API Server
```
    [HttpGet]
    [Route("exporttodocx")]
    [AccessCodeAuthorize("AA01")]
    public async Task<IActionResult> ExportToDocx() {
        RadFlowDocument? document = DocumentGenerator.CreateFlowDocument();
        var wordFile =_wordProcessing.GetWordByte(DocumentFormat.docx, document);
        if (wordFile == null) {
            return NotFound();
        }
        return File(wordFile, "application/vnd.openxmlformats-officedocument.wordprocessingml.document");
    }
```
```
 public byte[]? GetWordByte(DocumentFormat documentFormat, object generatedDocument) {
            if (generatedDocument is RadFlowDocument flowDocument) {
                string selectedFormat = documentFormat.ToString();
                IFormatProvider<RadFlowDocument> formatProvider = FormatDocumentType(selectedFormat);
                using MemoryStream stream = new MemoryStream();
                formatProvider.Export(flowDocument, stream);
                var fileData = DataConverter.StreamToByte(stream);
                return fileData;
            }
            return null;
        }
```

#### Excel Document Processing
* With Telerik SpreadProcessing you can effortlessly convert documents from one file format to another - XLSX, CSV and TXT, as well as generate documents from your data.
* This example demonstrates how to create a document containing cell style, text and data table and export it to .xlsx file. 

Blazor Client
```
<TelerikButton OnClick="@ExportXlsx" Icon="file-excel" Title="Export Xlsx"></TelerikButton>

@code{
public async Task ExportXlsx() {
        IsLoad = true;
        var response = await _httpUtil.GetAsync("documentprocessing/exporttoxlsx");
        var fileData = await response.Content.ReadAsByteArrayAsync();
        Save(fileData, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "Sample Document.xlsx");

    }
}
```
API Server
```
    [HttpGet]
    [Route("exporttoxlsx")]
    [AccessCodeAuthorize("AA01")]
    public async Task<IActionResult> ExportToXlsx() {
        Workbook workbook = DocumentGenerator.CreateWorkbook();
        var excelFile =_spreadProcessing.GetXlsxByte(workbook);
        if (excelFile == null) {
            return NotFound();
        }
        return File(excelFile, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
    }
```
```
public byte[]? GetXlsxByte(object workbook) {
            if (workbook is Workbook telerikWook) {
                IWorkbookFormatProvider formatProvider = new XlsxFormatProvider();
                using MemoryStream stream = new MemoryStream();
                formatProvider.Export(telerikWook, stream);
                var fileData = DataConverter.StreamToByte(stream);
                return fileData;
            }
            return null;
        }
```


#### File Upload and Zip Archived Document Processing
* The example demonstrates how to easily compress streams with the preferred compression level and use data protection by password through Telerik ZipLibrary.
* You can upload files and compress.

![img](./images/Document5.PNG)

Blazor Client
```
<div class="k-form k-form-horizontal div-container">
    <label>Zip Files Demo</label>
    <div class="k-form-field-wrap">
        <TelerikUpload SaveUrl="@SaveUrl"
                       AllowedExtensions="@AllowedExtensions"
                       AutoUpload="false"
                       MinFileSize="@MinFileSize"
                       MaxFileSize="@MaxFileSize"
                       Multiple="true"
                       OnUpload="@UploadHandler">
        </TelerikUpload>
        <div class="k-form-hint">Accepted files: <strong>DOCX, PDF, JPG and PNG</strong></div>
        <div calss="div-container">
            <TelerikTextBox Width="200px" Value="@Password" Title="Password" ValueChanged="@PasswordChanged" PlaceHolder="Password for protect."></TelerikTextBox>
            <TelerikButton OnClick="@ZipFiles" Icon="file-zip" Title="Zip all uploaded files."></TelerikButton>
        </div>

    </div>
</div>

@code{
 public string SaveUrl => "documentprocessing/uploadfiles";
    public List<string> AllowedExtensions { get; set; } = new List<string>() { ".docx", ".pdf", ".jpg", ".png" };
    public int MinFileSize { get; set; } = 1024;
    public int MaxFileSize { get; set; } = 4 * 1024 * 1024;
    public async Task UploadHandler(UploadEventArgs e) {
        e.RequestHeaders = new Dictionary<string, object>();
        await _httpUtil.RefreshToken(e.RequestHeaders);
    }
    public async Task ZipFiles() {
        IsLoad = true;
        var response = await _httpUtil.GetAsync($"documentprocessing/zipfiles?password={Password}");
        var fileData = await response.Content.ReadAsByteArrayAsync();
        Save(fileData, "application/x-zip-compressed", "ZipDemo.zip");
    }
}
```
API Server
```
    [HttpGet]
    [Route("zipfiles")]
    [AccessCodeAuthorize("AA01")]
    public async Task<IActionResult> ZipFiles(string password) {
        DeflateSettings compressionSettings = new DeflateSettings {
            CompressionLevel = CompressionLevel.Best,
            HeaderType = CompressedStreamHeader.ZLib
        };
        DefaultEncryptionSettings encryptionSettings = new DefaultEncryptionSettings {
            Password = password
        };
        Dictionary<string, Stream> zipArchiveFiles=new Dictionary<string, Stream>();
        foreach (FileDetails? fileItem in _uploadedFiles) {
            zipArchiveFiles[fileItem.Name] = new MemoryStream(fileItem.Data);
        }
        var zipFile = _zipProcessing.GetZipBytes(zipArchiveFiles, entryNameEncoding: null, compressionSettings, encryptionSettings);
        return File(zipFile, "application/x-zip-compressed");
    }
```
```
public byte[] GetZipBytes(Dictionary<string, Stream> zipArchiveFiles, Encoding? entryNameEncoding, CompressionSettings? compressionSettings, EncryptionSettings? encryptionSettings) {           
            using (MemoryStream stream = new MemoryStream()) {
                using (ZipArchive archive = new ZipArchive(stream, ZipArchiveMode.Create, false, entryNameEncoding, compressionSettings, encryptionSettings)) {
                    foreach (var file in zipArchiveFiles) {
                        ZipArchiveEntry entry;
                        using (entry = archive.CreateEntry(file.Key)) {
                            using (Stream entryStream = entry.Open()) {
                                file.Value.CopyTo(entryStream);
                            }
                        }
                    }
                }               
                var fileData = DataConverter.StreamToByte(stream);
                return fileData;
            }
        }
```