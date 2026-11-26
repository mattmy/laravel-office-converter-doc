# 開始使用

## 系統需求

| 需求 | 支援版本或設定 |
| --- | --- |
| PHP | PHP 8.2 以上的 8.x 版本，並啟用 DOM、XML 與 ZIP 擴充功能 |
| Laravel | 12（PHP 8.2 以上）或 13（PHP 8.3 以上） |
| 作業系統 | Windows、Linux 或 macOS |
| LibreOffice | 另外安裝，並將執行檔加入 `PATH`，或透過 `LIBREOFFICE_BINARY` 指定位置 |

相容性取決於安裝的 LibreOffice 能否完成指定轉換。套件不檢查最低版本。

## 安裝套件

```bash
composer require mattmy/laravel-office-converter
```

## 安裝 LibreOffice

使用下列指令，或從 [LibreOffice 官網](https://www.libreoffice.org/download/)下載安裝程式。

### macOS

使用 [Homebrew LibreOffice cask](https://formulae.brew.sh/cask/libreoffice) 安裝：

```bash
brew install --cask libreoffice
```

未使用 Homebrew 時，請從 LibreOffice 官網下載 Apple Silicon 或 Intel 對應的 `.dmg`，再依官方說明
將 LibreOffice 移至「應用程式」資料夾。

若應用程式的 `PATH` 找不到 `soffice`，請在 `.env` 設定 `LIBREOFFICE_BINARY`。安裝在「應用程式」
資料夾時，路徑為 `/Applications/LibreOffice.app/Contents/MacOS/soffice`。
[Homebrew 套件定義](https://github.com/Homebrew/homebrew-cask/blob/HEAD/Casks/l/libreoffice.rb)

### Ubuntu 與 Debian

安裝發行版提供的套件：

```bash
sudo apt update
sudo apt install libreoffice
```

### RHEL 與 Fedora

發行版的軟體來源有提供時，可直接安裝：

```bash
sudo dnf install libreoffice
```

RHEL 是否提供套件取決於版本與已啟用的軟體來源；找不到時，請依
[官方安裝說明](https://www.libreoffice.org/installation-instructions/)安裝 `.rpm` 套件。

### Windows

請從 LibreOffice 官網下載 Windows 安裝程式。若執行檔不在 `PATH`，請在 `.env` 加上路徑。
一般安裝位置的設定如下：

```dotenv
LIBREOFFICE_BINARY='C:\Program Files\LibreOffice\program\soffice.com'
```

請保留單引號，讓空白與反斜線能正確讀取。安裝在其他位置時，請改成實際路徑。

## 設定

套件預設在 Windows 尋找 `soffice.com`，其他平台尋找 `soffice`。若執行檔不在 `PATH`，
在 `.env` 指定路徑即可。

```dotenv
LIBREOFFICE_BINARY=/usr/bin/soffice
```

要調整逾時時間、大小上限或暫存資料夾，請先發布設定檔。[設定參考](./configuration)

## 快速開始

傳入 Laravel 請求中的有效 `UploadedFile`，轉成 PDF 後串流寫入預設的 Storage 磁碟。

```php
use Mattmy\OfficeConverter\Enums\Format;
use Mattmy\OfficeConverter\Facades\Office;

$path = Office::fromUploadedFile($request->file('document'))
    ->convertTo(Format::PDF)
    ->storeAs('converted-documents', 'report.pdf');
```

成功時 `$path` 為 `converted-documents/report.pdf`。若磁碟驅動程式回傳 `false`，`storeAs()` 會原樣回傳。
[覆寫與失敗行為](./outputs#覆寫與失敗行為)

## 下一步

- [選擇輸入方式](./inputs)。
- [查看支援的轉換](./supported-conversions)。
- [讀取內容或儲存結果](./outputs)。
- [處理錯誤](./errors-and-troubleshooting)。
