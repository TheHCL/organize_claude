# Claude Code 資料夾結構指南

> 原文來源：[Threads @this.web](https://www.threads.com/@this.web/post/DXEP6QJkjd7)

## 為什麼要學 .claude/ 資料夾？

身為工程師，不少人用 Claude Code 卻沒有資料夾結構的概念。這就像把 Claude 的手腳綁起來，只發揮它 10% 的能力。

透過設計結構化的 `.claude/` 資料夾，你可以：
- 把個人工作流程、規則和習慣完整紀錄
- 讓 Claude 每次都能精準按照你的方式工作
- 大幅提升開發效率

## .claude/ 資料夾的 7 大目錄用途

`.claude/` 資料夾位於專案根目錄，用於存放 Claude Code 的配置和工作流程文件。

### 1. `commands/`
存放自訂指令（slash commands），讓你用 `/指令名稱` 快速執行常用任務。

### 2. `hooks/`
存放鉤子腳本，可在特定事件觸發時自動執行，例如：
- 指令執行前/後
- 檔案變更時
- 提交前後

### 3. `memory/`
存放持久化記憶，讓 Claude 跨 session 記住你的偏好、習慣和專案上下文。

### 4. `plans/`
存放計畫文件，定義工作流程和任務規劃的結構。

### 5. `settings.json`
存放 Claude Code 的設定，包括：
- 許可權配置
- 模式設定
- 其他全域設定

### 6. `md/`
存放 Markdown 文件，可作為參考資料、文件或任務說明。

### 7. `scheduled_tasks.json`
存放排程任務配置，設定定時或週期性執行的任務。

## 快速上手

在專案根目錄建立 `.claude/` 資料夾：

```bash
mkdir -p .claude
```

根據需求建立對應的子目錄和設定檔。隨著使用經驗累積，逐步客製化適合自己的工作流程。
