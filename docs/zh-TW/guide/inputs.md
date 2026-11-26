# 選擇輸入方式

三種輸入方式都會建立含有來源快照的 `OfficeDocument`。之後修改原始檔案，不會影響已建立的快照。

## 本機絕對路徑

```php
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromPath(storage_path('app/private/report.docx'));
```

路徑必須是絕對路徑，並指向可讀取、非符號連結的一般檔案。不接受相對路徑、URL、資料夾、
Storage 內的相對路徑或 Windows UNC 路徑。應用程式須自行確認呼叫端有權讀取該檔案。

套件依檔名最後一段副檔名判斷格式，再檢查內容。副檔名不區分 ASCII 大小寫，`.htm` 視為 HTML，
`.jpeg` 視為 JPEG。

## 原始內容

```php
use Mattmy\OfficeConverter\Enums\InputFormat;
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromContent($bytes, InputFormat::DOCX);
```

請傳入與內容相符的 `InputFormat`。PHP 會將整個 `$bytes` 字串留在記憶體中。

## Laravel 上傳檔案

```php
use Mattmy\OfficeConverter\Facades\Office;

$document = Office::fromUploadedFile($request->file('document'));
```

呼叫 `fromUploadedFile()` 前，請確認請求含有有效、可讀取的 `UploadedFile`，並檢查應用程式的
上傳權限與大小上限。套件依原始檔名的副檔名判斷格式，再驗證檔案內容，並忽略瀏覽器提供的 MIME 類型。

## 格式檢查

三種輸入方式都會做相同的檢查。

- TXT、CSV、HTML 與 SVG 的整個檔案都須使用有效的 UTF-8。
- 檢查 HTML 時，套件會跳過開頭的 UTF-8 BOM、空白與註解，只辨識 `html` 起始標記或 HTML doctype。
- SVG 必須是以 `svg` 為根元素、結構完整的 XML。即使檔案大小低於設定上限，單一大型屬性仍可能超過 XML 解析器的限制。
- DOC、XLS、PPT 只檢查 OLE 容器識別碼。若實際格式與宣告不同，LibreOffice 仍可能拒絕讀取。

[支援的轉換](./supported-conversions)

## 只能轉換一次

同一個 `OfficeDocument` 只能呼叫一次 `convertTo()`，即使目標不支援或轉換失敗也不能重用：

```php
use Mattmy\OfficeConverter\Enums\Format;

$result = $document->convertTo(Format::PDF);
```

需要重試或轉成另一種格式時，請重新建立輸入物件。
