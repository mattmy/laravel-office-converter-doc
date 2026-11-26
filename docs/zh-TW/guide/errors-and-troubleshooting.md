# 錯誤與疑難排解

用 `OfficeConverterException` 捕捉套件例外。儲存路徑或檔名無效時會拋出 `InvalidArgumentException`。
Storage 與 Flysystem 例外會原樣拋出。

## 處理轉換失敗

```php
use Mattmy\OfficeConverter\Contracts\OfficeConverterException;
use Mattmy\OfficeConverter\Exceptions\UnsupportedConversion;
use Mattmy\OfficeConverter\Facades\Office;

try {
    $document = Office::fromUploadedFile($request->file('document'));
    $stored = $document->convertTo($format)->storeAs('converted');

    if ($stored === false) {
        return back()->withErrors(['storage' => '轉換後的檔案無法儲存。']);
    }
} catch (UnsupportedConversion $exception) {
    return back()->withErrors(['format' => '此輸入不支援指定的輸出格式。']);
} catch (OfficeConverterException $exception) {
    report($exception);
}
```

若儲存位置由使用者提供，請先驗證，並另外處理 `InvalidArgumentException`。

向使用者顯示一般錯誤訊息即可。程序執行失敗時，套件提供固定訊息。套件不擷取標準輸出或標準錯誤。
原始例外仍可能包含路徑或指令，請確認應用程式會記錄哪些資訊。

## 例外分類

| 例外 | 原因 |
| --- | --- |
| `EnvironmentUnavailable` | 設定無效，或找不到、無法啟動設定的執行檔 |
| `InvalidOfficeInput` | 來源不存在、不可讀、上傳無效、超限，或格式不符 |
| `UnsupportedConversion` | 輸入家族不支援指定的 `Format` |
| `ConversionFailed` | 程序執行失敗、逾時，或套件無法驗證或讀取單一輸出檔案 |
| `AlreadyConsumed` | 對同一個 `OfficeDocument` 再次呼叫 `convertTo()`，或透過 `output()`、`storeAs()` 再次使用同一個 `ConvertedOffice` |

`AlreadyConsumed` 也繼承 `LogicException`。

## 找不到 LibreOffice

確認 Windows 的 `soffice.com` 或其他平台的 `soffice` 位於 `PATH`，或將
`LIBREOFFICE_BINARY` 設為執行檔的絕對路徑。

## 支援的格式仍然轉換失敗

使用設定的 LibreOffice 執行檔重現轉換，並查看伺服器的錯誤訊息。缺少轉換篩選器或指令不相容時，
可能會拋出 `ConversionFailed`。

## 轉成 HTML 時因圖片失敗

HTML 輸出須為單一檔案。若 LibreOffice 另產生圖片等附屬檔案，套件會判定轉換失敗。
請改用 PDF 或其他單檔格式。

## Storage 回傳 `false` 或拋出例外

檢查所選磁碟的設定、連線與寫入權限。需要重試時，請重新建立輸入並轉換。
