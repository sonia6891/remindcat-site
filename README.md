# 喵！別忘了！（原名提醒喵 RemindCat）官網

喵！別忘了！（原名提醒喵，英文商店名 Meow! Don’t Forget!）App 的介紹網頁，用 GitHub Pages 公開，網址 https://remindcat.pocketjoystudio.com/ （網域在 Cloudflare，pocketjoystudio.com 是工作室共用網域，這裡只用 remindcat 子網域；CNAME 檔不要刪）。這個 repo 只有網頁檔案（HTML、CSS、圖片），沒有 App 或伺服器的程式。

| 網址 | 語言 |
|---|---|
| `/` | 繁體中文（第一次來會照瀏覽器語言轉到簡中、日文、韓文、泰文或英文版） |
| `/zh-Hans/` | 简体中文 |
| `/en/` | English |
| `/ja/` | 日本語 |
| `/ko/` | 한국어 |
| `/th/` | ไทย |

每個語言都有首頁 `index.html` 和功能頁 `features.html`。

- 新版首頁、功能頁用 `assets/v2.css`，舊的 SEO 文章頁還用 `assets/style.css`；沒有外部字型、沒有追蹤碼、不需要 build。
- 隱私權政策、使用條款連到喵別忘了伺服器上的頁面（`/privacy`、`/terms`）。
- **App 已上架**（iOS／Android 皆已上架）：各語言頁面的商店按鈕已啟用（無 `soon` 樣式與 `aria-disabled`），頁尾也已改為已上架說法。之後若商店狀態有變，記得同步改回。
- 數字（價格、次數、人數）要和 App 一致（`src/config/pricing.ts`）：沒有免費版，登入後 7 天全功能試用，之後訂閱 NT$99／月、NT$790／年；雙人 NT$190／月、NT$1,490／年；家庭 4 人 NT$380／月、NT$2,990／年；AI 每月 300 次；台幣價格只寫在繁中頁，其他語言寫「依地區、以商店顯示為準」；LINE 和團體版只寫在繁中、日文、泰文頁；團體版最多 10 人、旅行團票 NT$290（30 天 200 題、30 則）、年訂 NT$1,490（每月 100 題、15 則）、加購 NT$190（100 題）。App 改了，這裡要一起改。
