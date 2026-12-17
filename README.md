# CodeHawk-SAAS

Software Architecture Analysis Services of CodeHawk Portal

CodeHawk Portal 的軟體架構分析服務（網頁標題為「Software Measure」）。使用者註冊、登入後可以建立專案、上傳 UML 模型匯出的 XMI 檔案，系統會解析檔案中的 Component、Interface 與 Class 及其操作（operation），計算 function point 並保存分析紀錄。

> **專案狀態**：版本庫只有一次提交（2021-12-14，加入原始碼），之後沒有再更新，目前不再維護。

## 技術組成

- 純 PHP（未使用框架），以 `session` 管理登入狀態
- MySQL / MariaDB，透過 PHP `mysqli` 連線
- 以 PHP 內建的 XML Parser（`xml_parser_create()`）解析 XMI 檔案
- 前端使用 Bootstrap 4.4.1 與 jQuery（由 CDN 載入）

## 環境需求

- 可執行 PHP 的網頁伺服器（需啟用 `mysqli` 與 `xml` 擴充）
- MySQL 或 MariaDB 資料庫 `software_measure`

資料庫連線設定寫在 `db/dbFunctions.php`（預設主機 `localhost`、資料庫 `software_measure`）。程式會使用 `users`、`project`、`file` 與 `function_point_record` 資料表，但版本庫中沒有建立資料表的 SQL 檔案，需要依 `db/` 內的查詢自行建立。

## 使用方式

1. 將專案放到網頁伺服器的文件根目錄，並設定好資料庫。
2. 開啟 `index.php`，點選「開始使用」。
3. 於 `signup.php` 註冊、`signin.php` 登入。
4. 在專案頁面（`projectPage.php`）建立專案，於檔案頁面（`filePage.php`）上傳 XMI 檔案並進行分析，分析紀錄可在 `recordPage.php` 查看。

上傳的檔案會存放在 `upload/{使用者 ID}/{專案 ID}/{上傳時間}/` 目錄下，伺服器需要對 `upload/` 有寫入權限。

## 專案結構

```
index.php, signin.php, signup.php, signout.php   # 首頁與帳號相關頁面
account.php, team.php                            # 帳號與團隊頁面
projectPage.php, filePage.php, recordPage.php    # 專案、檔案與分析紀錄頁面
header.php, footer.php                           # 共用頁首與頁尾
ajax/      # 前端呼叫的後端程式（帳號、專案、檔案、XMI 分析、分析紀錄）
db/        # 資料庫存取類別（dbFunctions 與 users / project / file / function point 紀錄）
js/        # 各頁面的 JavaScript
css/, img/ # 樣式與圖片
upload/    # 上傳的 XMI 檔案
remove/    # 舊版頁面與程式，目前的頁面沒有使用
```
