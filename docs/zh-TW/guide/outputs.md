# 取得與儲存輸出

`convertTo()` 回傳的 `ConvertedOffice` 只能使用一次。用 `output()` 讀取內容，或用 `storeAs()` 儲存。

## 取得完整內容

```php
use Mattmy\OfficeConverter\Enums\Format;

$bytes = $document->convertTo(Format::PDF)->output();
```

`output()` 會先重新檢查檔案，再讀取並回傳完整的二進位字串。完整輸出必須能放入 PHP 記憶體。

## 串流至 Laravel Storage

這個範例須使用 DOCX 等 Writer 格式作為輸入。`filename` 只決定儲存時使用的名稱。

```php
use Mattmy\OfficeConverter\Enums\Format;

$storedPath = $document
    ->convertTo(Format::DOCX)
    ->storeAs(
        path: 'converted-documents',
        filename: 'quarterly-report.xlsx',
        disk: 's3',
    );
```

成功時，`storeAs()` 回傳 `converted-documents/quarterly-report.xlsx.docx`。

```php
storeAs(string $path, ?string $filename = null, ?string $disk = null): string|false
```

- `$path` 是所選磁碟內的相對資料夾。根目錄用 `''` 表示。
- `$filename` 可省略。傳入檔名時，請省略路徑分隔符。
- `$disk` 為 `null` 時使用 Laravel 預設磁碟。

## 檔名範例

`storeAs()` 會附加目標格式的副檔名，並保留其他副檔名。檔名若已有相同的副檔名，只會把該副檔名轉成小寫。

| 目標 | 傳入檔名 | 儲存檔名 |
| --- | --- | --- |
| `Format::DOCX` | `report` | `report.docx` |
| `Format::DOCX` | `png-38.jpg` | `png-38.jpg.docx` |
| `Format::DOCX` | `report.DOCX` | `report.docx` |
| `Format::HTML` | `report.docx` | `report.docx.html` |
| `Format::JPEG` | `preview.jpeg` | `preview.jpeg.jpg` |

省略 `$filename` 時，會使用來源檔名去掉最後副檔名後的名稱。沒有來源檔名或名稱不安全時，
改用隨機名稱，例如 `converted-a1b2c3d4e5f60718`，再附加輸出副檔名。

## 安全路徑與檔名

資料夾路徑使用 `/` 分隔，根目錄用 `''` 表示。移除結尾的 `/` 後，各區段不可為空、`.` 或 `..`，例如
`a//b` 無效。絕對路徑、磁碟機路徑、反斜線、無效 UTF-8 與 Unicode 控制字元
（包含 NUL）都不接受。

檔名不得為空字串、`.` 或 `..`，也不得包含路徑分隔符、無效 UTF-8 或 Unicode 控制字元。
`storeAs()` 先檢查儲存路徑與檔名，無效時會拋出 `InvalidArgumentException`。兩者通過後，會重新檢查
輸出檔案再寫入 Storage。

## 覆寫與失敗行為

`storeAs()` 沿用所選磁碟的覆寫行為。寫入成功時回傳儲存路徑，失敗時原樣回傳磁碟傳回的 `false`，
或讓 Storage／Flysystem 例外繼續拋出。寫入失敗時是否留下部分檔案，也由磁碟驅動程式決定。
套件不提供原子寫入、回復或自動重試。應用程式若需要輸出的 MIME 類型或
Content-Type 中繼資料，請自行判斷或設定。

即使第一次呼叫 `output()` 或 `storeAs()` 失敗，結果仍不能重用，套件也會清理暫存檔案。
需要重試時，請重新建立輸入並轉換。
