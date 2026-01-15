## 核心元素

1. **Repository (儲存庫)**：放程式碼的地方。
2. **Issue (議題)**：我們的**最小工作單位**。每一個 Bug、新功能或待辦事項都應該是一個 Issue。
3. **Pull Request (PR)**：當你寫好程式碼，請求合併到主計畫時發起的申請。

## 進入到issue頁面

### 添加 issue
1. 點擊 New Issue
2. 可以選擇模板
3. 選擇標籤(Labels)
4. 選擇屬於哪個project
5. 選擇屬於哪個milestone
6. 指定負責人(Assignees)
- 點進issue可以添加sub-issue，會有進度條

### 若需要創建依賴關係
- 在 issue 內文中使用 **depends on #123** 的方法 tag 前置任務
- 將前置任務設為 sub-issue

## 進入到 Wiki 頁面
- 用於存放開發文檔，說明文件等不會變動的東西

## 進入到 Porject 頁面

### 也有三種方式將issue加到project中
- New issue 用於明確的開發任務，是** 正式的 issue **
- Draft issue 草稿議題，用於** 隨手紀錄(未明確的想法) **
- From repository 用於導入**「已經存在」**的任務

### 添加Field
- 點擊 New Field 可以添加新的標籤
- Field 可以用於排序和過濾 ( Sort和Filter功能 )

### 完成時發PR
- 打 # 就可以選擇完成的 issue，會像這樣: farther 2
Fixes #3
- 當 PR 被 Merge 的時候：
 Issue #3 會自動被關閉 (Closed)，Project 看板上的這張卡片會自動從 In Progress 跳到 Done。

### Board View
- 卡片形式

### Table View
- 條列式顯示，可以看到 Field 的詳細訊息

### Roadmap View
- 關鍵是時間，要有開始時間和結束時間
- 可以顯示 milestone

### Label 和 Field 的差別
- Label 屬於靜態標籤，是跨專案的「通用屬性」
- Field 在 project 內使用的標籤，目的是在協作**過程中**更好的進行分類和管理

## 任務流程

1. **認領任務**：
* 前往 Project 看板的 `Todo` 欄位。
* 找到你想做的 Issue，將右側的 **Assignees** 設為你自己。

2. **開始執行**：
* 將該 Issue 拖移至 `In Progress` 欄位。
* 設定該任務的 **Start Date**（開始日期）。

3. **開發與提交**：
* 在本地開發完成後，上傳程式碼並發起 **Pull Request (PR)**。
* **重要：** 在 PR 的描述欄位寫上 `Closes #Issue編號` (例如 `Closes #12`)。

4. **自動化關閉**：
* 當 PR 被管理者 Merge（合併）後，關聯的 Issue 會自動關閉，並自動移至看板的 `Done` 欄位。