# 支援的轉換

輸入格式決定文件家族。`convertTo()` 只接受該家族表列的輸出格式；其他組合會在 LibreOffice
啟動前拋出 `UnsupportedConversion`。

## 輸入與輸出對照

從 `InputFormat` 所在的同一列選擇 `Format`。

| 家族 | 輸入 | 可用輸出 |
| --- | --- | --- |
| Writer | `ODT`、`DOC`、`DOCX`、`DOCM`、`RTF`、`TXT`、`HTML` | `PDF`、`ODT`、`DOCX`、`RTF`、`TXT`、`HTML` |
| Calc | `ODS`、`XLS`、`XLSX`、`XLSM`、`CSV` | `PDF`、`ODS`、`XLSX`、`CSV` |
| Impress | `ODP`、`PPT`、`PPTX`、`PPTM` | `PDF`、`ODP`、`PPTX` |
| Draw | `ODG`、`PDF`、`DXF`、`SVG`、`PNG`、`JPEG`、`WEBP` | `PDF`、`ODG`、`PNG`、`JPEG`、`SVG`、`WEBP` |

允許轉成相同格式，例如 DOCX → DOCX。輸入副檔名 `.htm` 與 `.jpeg` 分別對應
`InputFormat::HTML` 與 `InputFormat::JPEG`。

## 輸出副檔名

最後的副檔名由目標 `Format` 決定，使用列舉名稱的小寫，其中 `Format::JPEG` 使用 `.jpg`。

## 各格式的限制

- CSV 輸出使用 UTF-8，以逗號分隔欄位、雙引號包住文字，且只包含第一個工作表。
- TXT 輸出使用 UTF-8。
- HTML 只有在 LibreOffice 產生單一 HTML 檔案時才成功；另產生圖片等附屬檔案時會失敗。
- PNG、JPEG、SVG 與 WebP 只輸出一張圖片。多頁來源由 LibreOffice 決定匯出哪一頁。
- 要將多頁 Draw 檔案或 PDF 的所有頁面保留在同一個檔案，請轉成 PDF。
- PDF 輸入屬於 Draw 家族。轉換不會執行 OCR 或重建可編輯的文件結構。

轉換成功時會產生一個非空、通過大小與格式檢查的檔案。版面和格式可能因 LibreOffice 版本、
作業系統與已安裝的字型而異。

## HTML 轉換範例

要比較 HTML 轉成 DOCX 和 PDF 的結果，請複製套件的原始碼儲存庫，並使用 `docx_tests/` 裡的檔案。
Composer 發布封裝與 Git 匯出都排除這個資料夾。
[HTML 範例](https://github.com/mattmy/laravel-office-converter/tree/v0.2.4/docx_tests)
