# personal-portfolio

個人網站（https://duckyit.com），放在 GitHub Pages。
首頁內容全部來自 `data/*.json`，平常用 **後台 `/admin`** 修改就好，不需要動程式碼。

## 後台怎麼用

1. 打開 `https://duckyit.com/admin/`
2. 第一次要貼 GitHub Token（後台登入頁有步驟說明）：
   - 到 GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
   - Repository access：只選 `personal-portfolio`
   - Permissions → Contents：**Read and write**
3. 新增／編輯 → 按「套用」→ 全部改完按右上角「🚀 發布到網站」
4. 約 1 分鐘後網站自動更新（每次發布 = 一個 commit，可以在 GitHub 上回溯）

可以管理：作品、開發工具、旅遊（含封面＋相簿＋內文）、證照、網站文字（大頭照、自我介紹、標籤、社群連結、經歷、學歷、近期動態、頁尾）。
每個文字欄位都有 6 種語言，沒填的語言會自動顯示繁中。

## 資料夾結構

```
index.html          首頁（讀 data/*.json 產生內容）
travel.html         內建旅遊頁：travel.html?id=xxx（旅遊項目「連結」留空時自動使用）
admin/index.html    後台
data/
  site.json         網站文字：大頭照、自我介紹、標籤、社群、關於我、頁尾
  projects.json     我的作品
  tools.json        開發工具
  travel.json       旅遊分享
  certs.json        證照
  ui.json           固定介面文字（選單、按鈕）的 6 國語言，後台不改這個
assets/img/
  projects/ tools/ travel/ profile/   後台上傳的圖片（自動壓縮成 WebP）

# 下面是各自獨立的頁面，路徑不變（避免舊連結失效）
marker.html  meeting.html  gaia-meeting.html  milestone.html  trip-1.html
PPT_Templates/   trip-1-images/   ducky-pic.*（分享預覽圖 og:image）
```

## 本機預覽

首頁用 fetch 讀 JSON，直接雙擊 index.html 會讀不到，請開本機伺服器：

```
python3 -m http.server 8000
# 打開 http://localhost:8000
```
