# Flask 30 天教學 - 從入門到入土

本儲存庫收錄 2023 iThome 鐵人賽 **Modern Web** 組別系列文章——**《Flask30天教學-從入門到入土》**（共 30 天、30 篇文章）的完整練習與範例程式碼。

- **系列文章連結**：[Flask30天教學-從入門到入土 - iT 邦幫忙鐵人賽](https://ithelp.ithome.com.tw/users/20156616/ironman/5998)
- **作者**：[samwang1228](https://github.com/samwang1228)

---

## 30 天目錄與主題對照

### 第一階段：Flask 基礎與核心功能（Day 1 – Day 15）

| 天數 | 資料夾 | 主題 |
| --- | --- | --- |
| Day 1 | `Day-1_why_flask` | why flask? |
| Day 2 | `Day-2_建置flask web` | 如何建置 Flask Web |
| Day 3 | `Day-3_如何綁定html和設定路由` | 如何綁定 HTML 與設定路由 |
| Day 4 | `Day-4_好用的Jinja2` | Jinja2 模板語法套入 HTML |
| Day 5 | `Day-5_HTTP_Method` | HTTP Method in Flask |
| Day 6 | `Day-6_上傳檔案(1)` | Flask 上傳檔案 (1) |
| Day 7 | `Day-7_上傳檔案(2)` | Flask 上傳檔案 (2) |
| Day 8 | `Day-8_例外處理` | Flask 例外處理 |
| Day 9 | `Day-9_登入功能(1)` | 登入功能 (1) — 使用 SQLite |
| Day 10 | `Day-10_登入功能(2)` | 登入功能 (2) — 串接 SQLite |
| Day 11 | `Day-11_登入功能(3)` | 登入功能 (3) |
| Day 12 | `Day-12_登入功能(4)` | 登入功能 (4) |
| Day 13 | `Day-13_登入功能(5)` | 登入功能 (5) |
| Day 14 | `Day-14_登入功能(6)` | 登入功能 (6) |
| Day 15 | `Day-15_包裝API` | 包裝 API |

### 第二階段：Blueprint 模組化與視覺化（Day 16 – Day 20）

| 天數 | 資料夾 | 主題 |
| --- | --- | --- |
| Day 16 | `Day-16_Blueprint(1)` | Blueprint (1) |
| Day 17 | `Day-17_Blueprint(2)` | Blueprint (2) |
| Day 18 | `Day-18_blueprint(3)` | Blueprint (3) |
| Day 19 | `Day-19_Plotly與flask(1)` | Plotly 與 Flask (1) |
| Day 20 | `Day-20_Plotly與flask(2)` | Plotly 與 Flask (2) |

### 第三階段：LINE Bot + ShazamAPI 實戰與部署（Day 21 – Day 30）

| 天數 | 資料夾 | 主題 |
| --- | --- | --- |
| Day 21 | `Day-21_line_bot_ngrok` | LINE Bot 與 ngrok |
| Day 22 | `Day-22_line傳送訊息、圖片、貼圖` | LINE 傳送訊息、圖片、貼圖 |
| Day 23 | `Day-23_傳送影片音檔` | 傳送影片音檔 |
| Day 24 | `Day-24_card-下方資訊欄` | Card 下方資訊欄 |
| Day 25 | `Day-25_Line_liff_app` | LINE LIFF App |
| Day 26 | `Day-26_Line_上傳檔案` | LINE 上傳檔案 |
| Day 27 | `Day-27-ShazamAPI` | ShazamAPI 串接 |
| Day 28 | `Day-28_回傳資訊給使用者` | 回傳資訊給使用者 |
| Day 29 | `Day-29_歷史紀錄` | 歷史紀錄 |
| Day 30 | *(部署教學，無獨立資料夾)* | Render IO 與結語 |

---

## 快速開始

### 1. 複製專案

```bash
git clone https://github.com/samwang1228/IT-2023-flask.git
cd IT-2023-flask
```

### 2. 建立並啟用虛擬環境（建議）

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows
.venv\Scripts\activate
```

### 3. 安裝套件

```bash
pip install flask
```

> 後續天數有用到 SQLite、Plotly、LINE Bot SDK、ShazamAPI 等套件，請依各資料夾的 `import` 項目安裝對應套件。

### 4. 執行範例

進入對應天數的資料夾後執行主程式，例如：

```bash
cd "Day-2_建置flask web"
python app.py
```
