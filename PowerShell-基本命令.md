# 1. 基本命令結構 (Cmdlet 結構)
動詞-名詞 [-參數名稱] [參數值]

## 常用動詞：
- Get-    : 取得資料
- Set-    : 設定資料
- New-    : 建立新物件
- Remove- : 移除物件
- Start-  : 啟動物件/服務
- Stop-   : 停止物件/服務
- Add-    : 新增到現有物件
- Clear-  : 清除資料
- Import- : 匯入資料
- Export- : 匯出資料


# 2. 參數使用方式
## 2.1 具名參數
Get-Process -Name "notepad" -Id 1234

## 2.2 位置參數（省略參數名稱）
Get-Process notepad

## 2.3 開關參數（不需要值）
Get-Process -Verbose

## 2.4 多個參數值
Get-Process -Name "notepad", "chrome"


# 3. 管道命令 (Pipeline)
## 3.1 基本管道
命令1 | 命令2

## 3.2 多重管道
命令1 | 命令2 | 命令3

## 3.3 實際範例
Get-Process | Sort-Object CPU | Select-Object -First 5


# 4. 常用運算子
## 4.1 比較運算子
- -eq  # 等於
- -ne  # 不等於
- -gt  # 大於
- -lt  # 小於
- -ge  # 大於或等於
- -le  # 小於或等於
- -like # 模式匹配
- -match # 正則表達式匹配

## 4.2 邏輯運算子
-and # 邏輯和
-or  # 邏輯或
-not # 邏輯非

###############################################
# 5. 資料輸出格式化
###############################################
## 5.1 基本輸出格式
命令 | Format-Table    # 表格形式
命令 | Format-List     # 列表形式
命令 | Format-Wide     # 寬型顯示
命令 | Format-Custom   # 自訂顯示

## 5.2 輸出到檔案
命令 | Out-File -FilePath "路徑"
命令 | Export-Csv -Path "路徑"
命令 | Export-Excel -Path "路徑"  # 需要安裝模組

###############################################
# 6. 錯誤處理
###############################################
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
}

###############################################
# 7. 常用通用參數
###############################################
-Verbose       # 顯示詳細資訊
-Debug         # 顯示偵錯資訊
-ErrorAction   # 錯誤處理方式
-WhatIf        # 模擬執行
-Confirm       # 執行前確認
-ErrorVariable # 錯誤變數名稱

###############################################
# 8. 說明文件查詢
###############################################
Get-Help 命令名稱              # 基本說明
Get-Help 命令名稱 -Detailed    # 詳細說明
Get-Help 命令名稱 -Examples    # 範例
Get-Help 命令名稱 -Full        # 完整說明
Get-Help 命令名稱 -Online      # 線上說明

## 操作的規則：
PowerShell 命令（又稱 Cmdlet）遵循一個特定的格式：動詞-名詞
### 主要的動詞包括：
- Get (獲取)
- Set (設置)
- New (新建)
- Remove (移除)
- Start (啟動)
- Stop (停止)
- Add (添加)
- Clear (清除)

## 基本操作命令
- `Get-Command`: 查詢可用命令
- `Get-Help`: 獲取命令幫助
- `Get-Process`: 查看進程

## 檔案系統命令
- `Get-ChildItem`: 列出目錄內容
- `New-Item`: 創建新檔案或目錄
- `Remove-Item`: 刪除檔案或目錄

## 學習心得
- 命令名稱採用動詞-名詞格式
- 可以使用別名簡化操作
- Tab 鍵可以自動補全命令