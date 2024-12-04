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
- Get-Command -Verb Get          # 查詢特定動詞的命令
- Get-Command -Noun Process      # 查詢特定名詞的命令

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
# 三、進階功能
## 1. 管道操作 管道命令 (Pipeline)
管道是 PowerShell 最強大的功能之一：
#### 1-1.) 基本管道：將一個命令的輸出傳給另一個命令
命令1 | 命令2
```powershell
Get-Process | Sort-Object CPU
```

#### 1-2.) 多重管道：串連多個命令
命令1 | 命令2 | 命令3
```powershell
Get-Process | Sort-Object CPU | Select-Object -First 5
```

## 2. 運算子
運算子用於比較和邏輯操作：
### 2-1.) 比較運算子
- -eq  # 等於
- -ne  # 不等於
- -gt  # 大於
- -lt  # 小於
- -ge  # 大於或等於
- -le  # 小於或等於
- -like # 模式匹配
- -match # 正則表達式匹配

### 2-2.) 邏輯運算子
- -and # 邏輯和
- -or  # 邏輯或
- -not # 邏輯非

## 3. 輸出格式化
PowerShell 提供多種輸出格式：
### 3-1.) 基本輸出格式
```powershell
命令 | Format-Table    # 表格形式
命令 | Format-List     # 列表形式
命令 | Format-Wide     # 寬型顯示
命令 | Format-Custom   # 自訂顯示
```

### 3-2.) 檔案輸出
```powershell
命令 | Out-File -FilePath "路徑"
命令 | Export-Csv -Path "路徑"
命令 | Export-Excel -Path "路徑"  # 需要安裝模組
```

# 四、錯誤處理與除錯
## 1. 錯誤處理結構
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
## 2. 說明文件查詢
`Get-Help`: 獲取命令幫助
- Get-Help 命令名稱              # 基本說明
- Get-Help 命令名稱 -Detailed    # 詳細說明
- Get-Help 命令名稱 -Examples    # 範例
- Get-Help 命令名稱 -Full        # 完整說明
- Get-Help 命令名稱 -Online      # 線上說明

# 五、最佳實務
## 1. 命令撰寫建議
- 善用 Tab 鍵自動完成功能
- 使用 Get-Help 查詢不熟悉的命令
- 先用 -WhatIf 測試危險操作
- 適當使用管道減少中間變數

## 2. 效能考量
- 避免在大型集合中使用管道
- 善用篩選參數減少處理量
- 考慮使用 .NET 方法提升效能


---------------------------------------










## 檔案系統命令
- `Get-ChildItem`: 列出目錄內容
- `New-Item`: 創建新檔案或目錄
- `Remove-Item`: 刪除檔案或目錄


