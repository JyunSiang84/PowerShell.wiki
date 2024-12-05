# A. 基礎概念
## A1. 命令結構
PowerShell 的命令（Cmdlet）遵循「動詞-名詞」的命名規則，這種設計讓命令具有一致性和可預測性。

基本格式：動詞-名詞 [-參數名稱] [參數值]

## A2. 核心動詞分類
PowerShell 的動詞代表了操作的類型：
### A2-1.) 資料操作類
- Get-    : 取得資料（如：Get-Process）
- Set-    : 設定資料（如：Set-Location）
- New-    : 建立新物件（如：New-Item）
- Remove- : 移除物件（如：Remove-Item）

### A2-2.) 生命週期管理類
- Start-  : 啟動物件/服務（如：Start-Service）
- Stop-   : 停止物件/服務（如：Stop-Service）
- Suspend-: 暫停執行
- Resume- : 繼續執行

### A2-3.) 資料傳輸類
- Import- : 匯入資料（如：Import-Csv）
- Export- : 匯出資料（如：Export-Csv）
- Add-    : 新增到現有物件
- Clear-  : 清除資料

# B. 參數系統
常用通用參數
- -Verbose       # 顯示詳細資訊
- -Debug         # 顯示偵錯資訊
- -ErrorAction   # 錯誤處理方式
- -WhatIf        # 模擬執行
- -Confirm       # 執行前確認
- -ErrorVariable # 錯誤變數名稱

## B1. 命令探索
命令探索是學習和使用 PowerShell 的基礎：
### B1-1.) 查詢命令
- Get-Command                    # 列出所有命令

- Get-Command -Verb Get          # 查詢特定動詞的命令,請告訴我所有可以'查詢'的動詞命令有哪些
```powershell
# 執行這個命令會得到類似這樣的結果：
Get-Command -Verb Get
# 輸出可能包括：
# Get-Process（獲取處理程序資訊）
# Get-Service（獲取服務資訊）
# Get-Content（獲取檔案內容）
# Get-Date（獲取日期時間）
# ...等等
```
- Get-Command -Noun Content      # 查詢特定名詞的命令,請告訴我所有可以'查詢'的Content名詞命令有哪些
```powershell
# 執行這個命令會得到與 Content 相關的所有命令：
Get-Command -Noun Content
# 可能的輸出包括：
# Get-Content（讀取內容）
# Set-Content（設定內容）
# Add-Content（新增內容）
# Clear-Content（清除內容）
```
- Get-Command -Name Get-Content  # 查詢特定名稱的命令,請告訴我所有可以'查詢'的Get-Content命令內容

### B1-2.) 取得說明
- Get-Help 命令名稱              # 基本說明
- Get-Help 命令名稱 -Examples    # 查看範例
- Get-Help 命令名稱 -Full        # 完整說明

## B2. 參數使用
參數使用方式多樣化，可依需求選擇：
```powershell
# 最基本用法：列出所有正在運行的進程
Get-Process
```
Get-Process 是一個用來查看電腦當前正在運行的所有程序（進程）的 PowerShell 命令。你可以把它想像成 Windows 工作管理員的命令列版本。

讓我用一個生活比喻來解釋：
想像你是一個餐廳經理，需要知道現在廚房裡有哪些廚師在工作、他們在做什麼菜。Get-Process 就像是你走進廚房查看的動作 - 它會告訴你每個「工作」（進程）的狀態。

### B2-1.) 具名參數：明確指定參數名稱 
查看特定程式的進程
- 當你需要監控特定程式的特定實例時
- 在撰寫自動化腳本需要操作特定進程時
- 排除系統問題時需要檢查特定程式的狀態

```powershell
# 只用名稱查找：會顯示所有的記事本進程
Get-Process -Name "notepad"

# 只用 ID 查找：會顯示 ID 為 1234 的任何進程
Get-Process -Id 1234

# 同時使用名稱和 ID：非常精確的查找
Get-Process -Name "notepad" -Id 1234

# 查看所有 Chrome 瀏覽器的進程
Get-Process -Name "chrome"              
```
### B2-2.) 位置參數：省略參數名稱
位置參數的概念可以用日常生活中點餐來比喻：
想像你在一家咖啡店點餐：
- 完整說法：「我要一杯【大小】中杯的【飲料】美式咖啡」
- 簡短說法：「中杯美式」

```powershell
# 完整寫法（具名參數）
Get-Process -Name "notepad"

# 簡短寫法（位置參數）
Get-Process "notepad"
```
#### B2-2-1.) 優點:
為什麼要允許省略？主要有三個原因：

- 提高效率：
打字更少，可以更快完成命令，對於經常使用的命令，可以減少重複輸入，特別是在命令列環境中，簡短的命令更受歡迎
- 符合直覺：
很多參數的用途從它的位置就能明顯理解
```powershell
# 更直覺
Copy-Item "source.txt" "destination.txt"  
# 不直覺
Copy-Item -Path "source.txt" -Destination "destination.txt" 
```
- 歷史原因：
這種設計源自早期的命令列介面傳統，保持了與其他命令列工具的一致性

#### B2-2-2.) 缺點:
但是，使用位置參數也有潛在的風險：
- 可讀性問題：
```powershell
# 具名參數版本 - 清楚明瞭
Get-Process -Name "notepad" -Id 1234

# 位置參數版本 - 較難理解參數的意義
Get-Process "notepad" 1234
```
- 維護性問題：
當命令變得複雜時，沒有參數名稱可能導致混淆，其他人閱讀程式碼時可能需要查文件才能理解

#### B2-2-3.) 建議的使用原則：
- 簡單命令使用位置參數：Get-Process "notepad"  # 很清楚是在查找記事本進程
- 複雜命令使用具名參數：Get-Process -Name "notepad" -Id 1234 -FileVersionInfo
- 在腳本中最好使用具名參數：
提高可讀性，方便後期維護，避免因參數順序改變造成錯誤

### B2-3.) 開關參數：不需要值的參數 （不需要值）
開關參數就像是一個開關，只有「開」和「關」兩種狀態，不需要額外的值。就像電燈開關一樣，你只需要切換它，不需要告訴它要開到多亮。

```powershell
# 1. 基本的開關參數用法
# -Verbose：顯示詳細執行資訊
Get-Process -Verbose    # 顯示詳細執行資訊
# 輸出範例：
# VERBOSE: 正在查詢進程清單...
# VERBOSE: 發現 82 個進程...

# -Debug：顯示偵錯層級的詳細資訊
Get-Process -Debug
# 輸出範例：
# DEBUG: 正在初始化進程查詢...
# DEBUG: 正在載入進程資訊...

Get-ChildItem -Recurse  # 遞迴列出所有子目錄的內容

Copy-Item "file.txt" "backup.txt" -Force  # 強制複製，即使目標已存在

# 2. 常見的開關參數
-Verbose     # 顯示詳細資訊
-Debug       # 顯示除錯資訊
-Force       # 強制執行
-Confirm     # 執行前確認
-WhatIf      # 模擬執行，顯示會發生什麼但不實際執行
-Recurse     # 遞迴處理子目錄
```

#### B2-3-1.) 實際應用場景：

```powershell
# 1. 詳細資訊查看(資訊顯示參數)：
# 不使用開關參數
Get-Process chrome
# 使用 -Verbose 開關參數查看詳細執行過程
Get-Process chrome -Verbose

# 2. 安全操作(執行控制參數)：
# 使用 -WhatIf 預覽操作結果，模擬執行命令但不實際執行
Remove-Item "important.txt" -WhatIf
# 輸出範例：
# What if: 即將刪除檔案 'C:\test.txt'

# 使用 -Confirm 在執行前確認，在執行命令前要求使用者確認
Remove-Item "important.txt" -Confirm
# 輸出範例：
# 確認
# 是否確定要執行此操作?
# [Y] 是  [N] 否  [S] 暫停  [?] 說明 (預設值為 "Y"):

# 3. 強制操作：
# 一般複製可能會因檔案已存在而失敗
Copy-Item "source.txt" "target.txt"
# 使用 -Force 強制覆蓋現有檔案
Copy-Item "source.txt" "target.txt" -Force
```

#### B2-3-2.) 開關參數的特點：
- 不需要額外的值
- 可以直接使用或省略
- 通常用於控制命令的行為
- 可以組合使用多個開關參數

#### B2-3-3.) 命名慣例：
- 開關參數通常使用形容詞或動詞
- 名稱應該能清楚表達其功能
- 常見的有：Verbose, Force, Confirm, Debug, Quiet, Silent 等

#### B2-3-4.) 使用建議：
```powershell
# 1. 安全性考量：
# 先用 -WhatIf 測試
Remove-Item * -WhatIf
# 確認無誤後再執行實際操作
Remove-Item *

# 2. 除錯時：
# 使用 -Verbose 和 -Debug 查看詳細資訊
Get-Process -Verbose -Debug

# 3. 自動化腳本：
# 使用 -Force 避免互動式提示
Install-Module PowerShellGet -Force
```

### B2-4.) 多值參數：傳入多個值 (多個參數值)
```powershell
Get-Process -Verbose
```
# C. 檔案系統操作
檔案系統操作是 PowerShell 中最常用的功能之一，讓我們能夠有效地管理檔案和目錄。
## C1. 基本檔案操作

### C1-1.) 列出目錄內容 (Get-ChildItem)
Get-ChildItem 命令（別名：ls 或 dir）用於列出目錄的內容，就像是在檔案總管中查看資料夾一樣。

```powershell
# 基本用法：列出當前目錄內容
Get-ChildItem

# 列出特定路徑的內容
Get-ChildItem -Path C:\Users

# 使用篩選器只顯示特定檔案
Get-ChildItem -Filter *.txt

# 遞迴列出所有子目錄的內容
Get-ChildItem -Recurse

# 組合使用：遞迴查找所有 PDF 檔案
Get-ChildItem -Path C:\Documents -Filter *.pdf -Recurse
```

### C1-2.) 創建新檔案或目錄 (New-Item)
New-Item 命令用於創建新的檔案或目錄，提供了靈活的創建選項。
```powershell
# 創建新檔案
New-Item -Path "test.txt" -ItemType File

# 創建新目錄
New-Item -Path "NewFolder" -ItemType Directory

# 創建檔案並添加內容
New-Item -Path "log.txt" -ItemType File -Value "初始日誌內容"

# 在指定路徑創建多層目錄
New-Item -Path "C:\Parent\Child\Grandchild" -ItemType Directory -Force
```

### C1-3.) 刪除檔案或目錄 (Remove-Item)
Remove-Item 命令用於刪除檔案系統中的項目，需要謹慎使用。
```powershell
# 刪除單個檔案
Remove-Item "unwanted.txt"

# 刪除目錄及其所有內容
Remove-Item "OldFolder" -Recurse

# 使用 -WhatIf 預覽將要刪除的項目
Remove-Item "*.tmp" -WhatIf

# 強制刪除唯讀檔案
Remove-Item "readonly.txt" -Force
```
## C2. 進階檔案操作
owerShell 提供了強大的檔案複製和移動功能，讓我們能夠有效管理檔案系統。這些操作就像是在檔案總管中的剪下、複製、貼上，但具有更多的控制選項和自動化能力。

### C2-1.) 檔案複製和移動
Copy-Item 命令用於複製檔案和目錄，其工作方式類似於在檔案總管中的複製貼上操作。

#### C2-1-1.) Copy-Item 命令詳解
```powershell
# 複製檔案
Copy-Item "source.txt" "destination.txt"
# 這行命令會建立 source.txt 的精確複本，如果目標檔案已存在，預設會產生錯誤

# 複製整個目錄
Copy-Item "SourceFolder" "DestFolder" -Recurse
# -Recurse 參數確保複製目錄的所有內容，包括子目錄和檔案
# 如果不使用 -Recurse，只會複製空目錄

# 進階複製選項
Copy-Item "source.txt" "backup.txt" -Force 
# -Force 參數會覆寫已存在的目標檔案

Copy-Item "*.txt" "D:\Backup\" -Include "important*" -Exclude "temp*"
# -Include 和 -Exclude 參數可以篩選要複製的檔案
```
#### C2-1-2.) Move-Item 命令詳解
Move-Item 命令用於移動或重命名檔案和目錄。這個操作相當於剪下貼上，原始位置的檔案會被移除。
```powershell
# 基本檔案移動
Move-Item "file.txt" "NewLocation\"
# 將檔案移動到新位置，保持原始檔名

# 移動並重命名
Move-Item "old.txt" "NewFolder\new.txt"
# 同時完成移動和重命名操作

# 批次移動檔案
Move-Item "C:\Temp\*.log" "D:\Logs\" -Force
# 移動所有 .log 檔案，強制覆寫目標位置的同名檔案
```

### C2-2.) 檔案內容操作
檔案內容操作允許我們讀取和修改檔案的實際內容，這些命令特別適合處理文字檔案。

#### C2-2-1.)Get-Content 命令詳解
```powershell
# 基本讀取
Get-Content "file.txt"
# 讀取並顯示整個檔案內容

# 讀取指定行數
Get-Content "file.txt" -TotalCount 5
# 只讀取檔案的前 5 行，適合查看大檔案的開頭

# 讀取最後幾行
Get-Content "log.txt" -Tail 10
# 讀取檔案的最後 10 行，適合查看最新的日誌記錄

# 即時監控檔案變化
Get-Content "log.txt" -Wait
# -Wait 參數讓命令持續執行，顯示新增的內容
```

#### C2-2-2.)Set-Content 和 Add-Content 命令詳解
```powershell
# 覆寫檔案內容
Set-Content "file.txt" "新內容"
# 完全取代檔案現有內容

# 附加內容
Add-Content "log.txt" "新的日誌條目"
# 在檔案末尾新增內容，不影響現有內容

# 進階內容操作
Add-Content "log.txt" (Get-Date).ToString()
# 將當前時間戳記新增到檔案
```

### C2-3.) 檔案屬性操作
檔案屬性操作允許我們查看和修改檔案的中繼資料和系統屬性。

#### C2-3-1.) Get-ItemProperty 和 Set-ItemProperty 詳解
```powershell
# 取得檔案的所有屬性
Get-ItemProperty "file.txt"
# 顯示檔案的完整屬性清單

# 取得特定屬性
(Get-ItemProperty "file.txt").LastWriteTime
# 取得檔案的最後修改時間

# 設定檔案屬性
Set-ItemProperty "file.txt" -Name IsReadOnly -Value $true
# 將檔案設為唯讀

# 修改多個檔案的屬性
Get-ChildItem *.txt | ForEach-Object {
    Set-ItemProperty $_.FullName -Name IsReadOnly -Value $false
}
# 移除所有 .txt 檔案的唯讀屬性
```
#### C2-3-2.) Get-Item 的進階屬性存取
```powershell
# 取得檔案的詳細時間資訊
$file = Get-Item "file.txt"
$file.CreationTime       # 建立時間
$file.LastAccessTime     # 最後存取時間
$file.LastWriteTime      # 最後修改時間

# 檔案大小資訊
$file.Length            # 檔案大小（位元組）
```
# D. 進階功能
## D1. 管道操作 管道命令 (Pipeline)
管道是 PowerShell 最強大的功能之一：
#### D1-1.) 基本管道：將一個命令的輸出傳給另一個命令
命令1 | 命令2
```powershell
Get-Process | Sort-Object CPU
```

#### D1-2.) 多重管道：串連多個命令
命令1 | 命令2 | 命令3
```powershell
Get-Process | Sort-Object CPU | Select-Object -First 5
```

## D2. 運算子
運算子用於比較和邏輯操作：
### D2-1.) 比較運算子
- -eq  # 等於
- -ne  # 不等於
- -gt  # 大於
- -lt  # 小於
- -ge  # 大於或等於
- -le  # 小於或等於
- -like # 模式匹配
- -match # 正則表達式匹配

### D2-2.) 邏輯運算子
- -and # 邏輯和
- -or  # 邏輯或
- -not # 邏輯非

## D3. 輸出格式化
PowerShell 提供多種輸出格式：
### D3-1.) 基本輸出格式
```powershell
命令 | Format-Table    # 表格形式
命令 | Format-List     # 列表形式
命令 | Format-Wide     # 寬型顯示
命令 | Format-Custom   # 自訂顯示
```

### D3-2.) 檔案輸出
```powershell
命令 | Out-File -FilePath "路徑"
命令 | Export-Csv -Path "路徑"
命令 | Export-Excel -Path "路徑"  # 需要安裝模組
```

# E.錯誤處理與除錯
## E1. 錯誤處理結構
```powershell
try {
    # 可能發生錯誤的命令
    Get-Process -Name "非存在程序"
}
catch {
    # 錯誤處理邏輯
    Write-Error "發生錯誤：$($_.Exception.Message)"
}
finally {
    # 最後一定會執行的程式碼
    # 清理工作
}

```
## E2. 說明文件查詢
`Get-Help`: 獲取命令幫助
- Get-Help 命令名稱              # 基本說明
- Get-Help 命令名稱 -Detailed    # 詳細說明
- Get-Help 命令名稱 -Examples    # 範例
- Get-Help 命令名稱 -Full        # 完整說明
- Get-Help 命令名稱 -Online      # 線上說明

# F. 最佳實務
## F1. 命令撰寫建議
- 善用 Tab 鍵自動完成功能
- 使用 Get-Help 查詢不熟悉的命令
- 先用 -WhatIf 測試危險操作
- 適當使用管道減少中間變數

## F2. 效能考量
- 避免在大型集合中使用管道
- 善用篩選參數減少處理量
- 考慮使用 .NET 方法提升效能
