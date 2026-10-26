# Welcome to the shih-chien wiki!

這是 **實踐大學高雄校區介紹網站** 的說明文件，也是「網頁程式設計」課程的總作業。

🔗 **線上網址**：https://boris05291-dev.github.io/shih-chien/home.html

---

## 📖 網站內容

| 頁面 | 說明 |
| --- | --- |
| [首頁](https://boris05291-dev.github.io/shih-chien/home.html) | 本校沿革、簡史、校名由來、校歌及校徽 |
| [創辦人](https://boris05291-dev.github.io/shih-chien/Founder.html) | 創辦人介紹 |
| [董事長](https://boris05291-dev.github.io/shih-chien/president.html) | 董事長介紹 |
| [校長](https://boris05291-dev.github.io/shih-chien/headmaster.html) | 校長介紹 |
| [副校長](https://boris05291-dev.github.io/shih-chien/Vice.html) | 副校長介紹 |

## 🛠 使用技術

- **HTML + CSS + JavaScript**：純手寫，沒有使用框架或建置工具
- **Font Awesome 6.4.0**（CDN）：網站圖示
- **GitHub Pages**：網站託管
- **Phoenix Code**：開發編輯器

## 📁 檔案結構

| 檔案 | 用途 |
| --- | --- |
| `all.css` | 全站共用樣式與顏色變數（`:root`） |
| `components.js` | 用 `fetch` 載入共用頁首、頁尾，並處理手機版漢堡選單 |
| `components/header.html`、`components/footer.html` | 共用的頁首與頁尾 |
| `home.js` | 回到頂部按鈕等互動功能 |
| `總作業.css`、`Founder.css`、`president.css`、`headmaster.css`、`Vice.css` | 各頁面專屬樣式 |
| `Vice.js` | 副校長頁面的互動 |
| `p/`、`m/` | 圖片、PDF 與影片素材 |

## 💻 在本機預覽

頁首與頁尾是用 `fetch` 載入的，所以**直接雙擊開啟 HTML 檔會看不到頁首頁尾**。
請用以下任一種方式開啟：

1. 使用 Phoenix Code 的「即時預覽」
2. 使用 VS Code 的 Live Server 擴充功能
3. 或在專案資料夾中執行：`python -m http.server`，再開啟 `http://localhost:8000/home.html`

## 🎨 設計規範

- 顏色一律使用 `all.css` 的 CSS 變數，例如 `var(--primary-color)`、`var(--text-main)`
- 卡片樣式統一使用圓角 `--border-radius-main` 與陰影 `--box-shadow-main`
- 響應式設計：手機版斷點為 **900px**

## 👤 作者

**瓢蟲** — 實踐大學「網頁程式設計」課程總作業