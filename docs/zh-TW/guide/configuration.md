# 設定參考

LibreOffice 已加入 `PATH` 時，可直接使用預設設定。若安裝在其他位置，在 `.env` 指定路徑即可：

```dotenv
LIBREOFFICE_BINARY=/usr/bin/soffice
```

## 發布設定檔

需要調整大小上限、逾時時間或暫存資料夾時，再發布 `config/office-converter.php`：

```bash
php artisan vendor:publish --tag=office-converter-config
```

## 設定項目

| 設定鍵 | 環境變數 | 預設值 | 用途 |
| --- | --- | --- | --- |
| `binary` | `LIBREOFFICE_BINARY` | Windows 為 `soffice.com`，其他平台為 `soffice` | 每次轉換使用的執行檔 |
| `timeout` | — | `60` 秒 | 一次轉換程序的最長執行時間 |
| `max_input_bytes` | — | 100 MiB | 輸入快照的大小上限 |
| `max_output_bytes` | — | 200 MiB | 轉換完成後的輸出大小上限 |
| `temporary_directory` | — | `storage/framework/laravel-office-converter` | 轉換暫存檔案的上層資料夾 |

`binary` 必須是非空字串。`timeout` 必須是有限的正整數或正浮點數。
兩個大小上限都須填入正整數，單位是位元組，適用於整個檔案，包含 HTML 與 SVG。暫存資料夾須使用
本機絕對路徑。套件必須能在需要時建立該資料夾，並能寫入其中。

套件在建立 `OfficeDocument` 時讀取並驗證設定。設定無效會拋出 `EnvironmentUnavailable`。
該物件的轉換會沿用建立時的設定。如果使用 Laravel `config:cache`，請在修改設定檔或
`LIBREOFFICE_BINARY` 後重建設定快取。

程序結束後才會檢查輸出大小，因此轉換期間的暫存磁碟用量可能超過這個上限。

## 執行範圍

`LIBREOFFICE_BINARY` 可指定 LibreOffice 或相容的執行檔。逾時只適用於套件直接管理的程序。
[效能與安全](./performance-and-security)
