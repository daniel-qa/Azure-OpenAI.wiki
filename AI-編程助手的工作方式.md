# AI 編程助手的工作方式

我給的需求描述，作為 prompt，Copilot 來產生流試場景

我再將這些測試場，提供 Copilit，產生程式碼

並且再附加 DOM 結構的簡要描述（如果需要）

就可以產生測試代碼?

* 生成案例

1 . 請生成一個黑箱測試，測試 Google 搜尋功能。



***

是的，這正是 GitHub Copilot 和類似 AI 編程助手的工作方式。你基本上是將 需求描述 作為提示（prompt）提供給 Copilot，然後它會根據這些描述生成測試場景和代碼。

## 關鍵步驟概述

### 1 .提供測試需求描述（Prompt）：

這是一個簡單的文字描述，說明你希望測試什麼功能，像是「測試用戶能否成功註冊」、「測試 Gmail 登入流程」等。

例如：

```
請生成一個黑箱測試，測試 Gmail 登入流程。用戶應該能夠輸入有效的電子郵件和密碼並成功登入。如果電子郵件或密碼錯誤，應顯示錯誤消息。
```

### 2 .生成測試場景：

Copilot 會根據你的描述自動生成測試場景（例如，成功登入、錯誤的電子郵件、錯誤的密碼等）。

示範：

```
正常登入：用戶成功輸入正確的電子郵件和密碼後成功登入。
錯誤的電子郵件格式：輸入錯誤的電子郵件應顯示錯誤。
錯誤的密碼：輸入正確電子郵件，但密碼錯誤，顯示錯誤消息。
```

### 3 .提供測試代碼的框架和場景：

Copilot 會根據這些測試場景來生成對應的測試代碼。

如果你已經有測試框架（如 Playwright）或測試文件，這些場景會被轉換為具體的測試代碼。

示範測試代碼：

```
const { test, expect } = require('@playwright/test');

test('檢查用戶是否能成功登入 Gmail', async ({ page }) => {
  await page.goto('https://accounts.google.com/');
  await page.fill('input[type="email"]', 'validemail@gmail.com');
  await page.click('button[jsname="LgbsSe"]');
  await page.fill('input[type="password"]', 'validpassword123');
  await page.click('button[jsname="LgbsSe"]');
  await expect(page).toHaveURL('https://mail.google.com/');
});
```

### 4 . 提供 DOM 結構的簡要描述（如果需要）：

在某些情況下，提供簡單的 DOM 結構描述 可以幫助 Copilot 生成更準確的選擇器（例如，表單欄位、按鈕等）。

例子：

```
登入頁面包含：
- 電子郵件欄位：`input[type="email"]`
- 密碼欄位：`input[type="password"]`
- 登入按鈕：`button[jsname="LgbsSe"]`
```

通常來說，**GitHub Copilot 已經能夠推斷常見的選擇器*因此這一步不一定是必須的，但如果你有特殊的 DOM 結構或需要進一步指定，這會更有幫助**。


## 總結

* 1 . 需求描述（Prompt）：向 Copilot 提供簡單的需求描述，讓它理解你想測試什麼功能。

* 2 . 測試場景生成：Copilot 根據描述生成不同的測試場景。

* 3 .測試代碼生成：Copilot 基於測試場景和框架生成對應的測試代碼。

* 4 .（可選）DOM 結構描述：提供頁面元素的簡要結構，幫助 Copilot 正確選擇 DOM 元素，這樣可以提高測試代碼的精確度。

**你完全可以利用這樣的流程來快速生成測試代碼，而不必手動編寫每一行**。

**這樣不僅節省時間，還能減少錯誤，讓測試變得更加自動化。**