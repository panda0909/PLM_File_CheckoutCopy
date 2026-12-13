# PLM_File_CheckoutCopy

Aras PLM 測試簽出、檔案複製、檔案複製到遠端。這是 2017 年的 Windows Forms 小程式，登入 Aras Innovator 後，依 File 的 ID 把檔案簽出到本機資料夾，再複製到本機其他位置或網路共用資料夾。

## 功能

主程式是 `TLTC_MES_Test/TLTC_MES_Test/FileCoy.cs`（視窗標題「檔案簽出」），畫面上的按鈕依序是：

- **Login**：用畫面上填的 PLM 網址、資料庫、帳號、密碼，透過 Aras IOM 的 `IomFactory.CreateHttpServerConnection` 登入。
- **checkout**：以 `FileID` 欄位的值查詢 Aras 的 `File` 物件，呼叫 `checkout()` 簽出到指定資料夾，簽出後的完整路徑顯示在「Checkout After」欄位。
- **copy to**：把簽出的檔案複製到本機路徑。
- **copy to network**：以目前 Windows 登入身分，把檔案複製到網路路徑。
- **copy to network AD**：用畫面上填的帳號、網域、密碼呼叫 Windows API `LogonUser` 取得權杖並模擬該身分，再把檔案複製到網路路徑（會覆蓋同名檔）。

## 使用方式

1. 下載後打開 `TLTC_MES_Test/PLM_FileCopy.sln` 專案檔。
2. 建置後即可執行。
3. 執行後先填好 PLM 連線資料按「Login」，出現「Login OK!」後再填 FileID 與各路徑，依序按 checkout 與複製按鈕。

## 環境需求

- Windows、Visual Studio 2015（方案檔格式為 Visual Studio 14）
- .NET Framework 4.0
- Aras Innovator 伺服器，以及對應版本的 `IOM.dll`（`app.config` 綁定到 11.0.0.6296）
- NLog 4.0.0（NuGet 套件，已放在 `packages/`）

## 使用前要注意

- 方案檔裡只有 `PLM_FileCopy` 一個專案。資料夾中的 `TLTC_MES` 只有一個空類別，`TLTC_Method` 是把 Aras Method 程式碼存成 XML 檔的類別（路徑讀自 Aras 的 `Variable` 表），兩者都沒有被主程式使用。（待作者補充：這兩個專案是否保留）
- `PLM_FileCopy.csproj` 參照的 `IOM.dll`、`bwERPAppLayer.dll`、`bwLangResources.dll` 指向 `TLTC_MES/bin/Debug/`（這些 DLL 已一併提交），刪除該資料夾會導致無法建置；`TLTC_Method.csproj` 的 `IOM.dll` 參照則寫死為某台電腦的 `C:\Users\...` 絕對路徑，換電腦要改。
- 畫面上的各欄位（PLM 網址、資料庫、帳號密碼、網域帳號密碼、本機與網路路徑）在 `FileCoy.Designer.cs` 裡有寫死的預設值，`FileCoy.cs` 的 `btnCopyNetAD_Click` 也有一行註解掉的登入呼叫帶著帳密，使用或公開前要清掉這些值。
- 登入失敗時程式不會顯示任何訊息；未登入就按 checkout 會因為 `inn` 為空而發生例外。
- 專案裡一併提交了 `bin/`、`obj/`、`.suo` 與壓縮檔（`.rar`），其中包含 Aras 等第三方的 DLL。（待作者補充：這些第三方 DLL 是否可以公開散布）
