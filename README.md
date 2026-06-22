# Quinn Qin — AI in Education Portfolio

這是你（秦天 / Quinn）的個人作品集網站原始碼。

網站地址：**https://qintianquinn-cpu.github.io/quinn-portfolio**

---

## 🖼️ 網站一覽

打開 `index.html` 就是整個網站，包括：
- 個人定位（Hero）
- 4 個項目作品（Projects）
- 2 個教案展示（Lesson Plans）
- 個人背景 + 履歷（About）
- 聯絡方式（Contact）
- 英文 / 繁體中文 雙語切換

---

## ✏️ 如何修改網站內容

### 第一步：打開檔案
用任何文字編輯器打開 `index.html`（Notepad、VS Code、甚至記事本都可以）。

### 第二步：找到你要改的地方
檔案中所有你可以修改的地方，我都用 `<!-- 🔧 改这里 -->`（或英文版 `<!-- EDIT HERE -->`）標記了。用搜尋功能（Ctrl+F / Cmd+F）找 `🔧` 就能快速跳轉到每個可修改區塊。

### 第三步：改完保存 + 推送
改完後儲存檔案，然後按照下面的「更新網站」步驟推送。

---

## 📝 常見修改教學

### 1. 改名字 / 定位 / 自我介紹
- 搜尋 `🔧 改你的名字` → 修改 Hero 區塊
- 搜尋 `🔧 改你的个人简介` → 修改 About 區塊

### 2. 加一個新項目
- 搜尋 `🔧 加新项目在这里复制一个` → 複製一個 `.project-card` 的區塊
- 修改裡面的：截圖、項目名稱、技術棧、描述、Live Demo 連結、GitHub 連結

### 3. 加一個新教案
- 搜尋 `🔧 加新教案在这里` → 複製一個 `.lesson-item` 的區塊
- 修改標題、科目、描述、查看連結

### 4. 換項目截圖
1. 把你的截圖放到 `images/` 資料夾裡
2. 找到對應的 `.card-img` 區塊
3. 把 `<span class="placeholder-text">...</span>` 替換為：
```html
<img src="images/你的檔名.png" alt="項目名稱" style="width:100%;height:180px;object-fit:cover;">
```

### 5. 更新履歷（CV）連結
- 把 CV PDF 檔案放到這個資料夾裡（例如 `cv-en.pdf`、`cv-zh.pdf`）
- 搜尋 `🔧 改 CV 链接`，把 `href="#"` 改成 `href="cv-en.pdf"`

### 6. 改聯絡方式
- 搜尋 `🔧 改邮箱` → 修改 Email
- 搜尋 `🔧 加 LinkedIn 链接` → 加上你的 LinkedIn 個人檔案連結

### 7. 改雙語文字
每個要翻譯的地方都有兩個版本：
```html
<p data-lang="en">English version here</p>
<p data-lang="zh">繁體中文版本在這裡</p>
```
改英文就改 `data-lang="en"` 的，改中文就改 `data-lang="zh"` 的。沒有 `data-lang="zh"` 的東西（比如技術棧標籤）就不需要翻譯。

---

## 🔄 更新網站（推送變更到線上）

每次改完 `index.html` 後：

```bash
git add .
git commit -m "更新網站內容"
git push
```

等 1-2 分鐘，網站就會自動更新。不需要你做任何其他操作。

---

## 🎨 想換配色？

如果你以後想換網站的顏色，打開 `index.html`，找到最上面的 `<style>` 區塊裡的 `:root { ... }`，修改這些變數：

```css
--bg: #0f172a;        /* 背景色 */
--accent: #38bdf8;    /* 強調色（按鈕、標題） */
--accent-warm: #f59e0b; /* 暖色點綴（技術標籤） */
```

常用的顏色值可以在 [coolors.co](https://coolors.co) 上挑。

---

## 📁 檔案結構

```
quinn-portfolio/
├── index.html    ← 🌟 整個網站就在這個檔案裡，改這個就對了
├── images/       ← 放項目截圖和頭像
│   ├── vocabexercises.png
│   ├── ai-town.png
│   └── teaching-assistant.png
└── README.md     ← 你正在看的這個檔案
```

---

## ❓ 遇到問題？

- 網站沒更新？等 2 分鐘再刷新，GitHub Pages 需要一點時間部署
- 改了文字沒顯示？確認你有 `git push` 並且沒有報錯
- 截圖顯示不出來？確認圖片檔名和 HTML 裡寫的一致（大小寫敏感！）
- 其他問題？發郵件給自己或問 Claude Code 😄
