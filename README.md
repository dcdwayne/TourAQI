# 空氣旅行社 (TourAQI)

## 一、 專案介紹

您的國旅補助用了嗎？想來一場說走就走的旅行？

「空氣旅行社 (TourAQI)」是一個整合台灣全區地圖圖資與即時環境數據的 Web 應用系統。為了協助旅客規劃健康、舒適的行程，系統將空氣品質指標 (AQI)、測站點位與鄉鎮邊界等資訊，轉化為直觀的視覺化地圖圖層。使用者可以快速瀏覽全台各觀光區的即時空汙狀況，並藉由點擊地圖上的測站標記或景點點位，喚出屬性資料彈出視窗。透過視窗內的按鈕，您可以無縫進入詳細的景點頁面，將客觀的數據轉化為旅遊決策的最佳依據。

> 🏆 **專案榮譽：** WeHelp 軟體工程師訓練營 第二階段小組專案 **冠軍 (1st Place)**

* **成果展示與測試連結：** 👉 http://touraqi.dcdwayne.com:8000/

---

## 二、 核心功能亮點

* **多圖層互動式圖台 (Interactive GIS Map)：** 整合 Leaflet 與 OpenStreetMap，支援自由切換「鄉鎮 AQI 填色圖層」、「測站點位」、「觀光景點」與「鄉鎮行政區邊界」四種圖層疊加顯示。
* **即時空氣品質視覺化：** 依據環境部 AQI 標準自動將全台鄉鎮區塊進行六色分級渲染，點擊區塊即可檢視該區測站的即時污染物濃度（PM2.5、PM10、O3、CO、SO2、NO2）與風速風向。
* **景點篩選與詳細資訊導覽：** 透過資料清洗管線過濾出具備完整交通資訊、景點介紹與多張實景照片的優質觀光景點，支援地圖點位點擊預覽及獨立景點介紹頁輪播瀏覽。
* **自動化資料更新排程：** 後端背景排程器每小時自動向政府資料開放平臺擷取最新環境數據，透過資料庫交易機制 (Transaction) 確保線上數據的即時性與完整性。

---

## 三、 專案分工表

團隊採用 Scrum 管理風格進行開發，成員分工如下：

| 團隊成員 | 角色定位 | 負責開發項目 |
| :--- | :--- | :--- |
| **陳⚪翰** | Data Pipeline & DevOps | <ul><li>0-1 UI/UX 雛型設計與系統架構規劃</li><li>AWS EC2 雲端伺服器部署、Swap 記憶體優化與背景服務維護</li><li>MySQL 資料庫建置與正規化資料表設計</li><li>建立自動化資料流 (Pandas/GeoPandas ETL、APScheduler 排程器)</li></ul> |
| **陳⚪樺** | Backend | <ul><li>後端資料介接與 RESTful API 開發 (FastAPI)</li><li>API 規格規劃與系統文件維護</li><li>專案簡報製作與成果發表報告</li></ul> |
| **王⚪菱** | Frontend | <ul><li>圖資平台 Leaflet 導入與多圖層套疊邏輯實作</li><li>前後端資料串接 (Fetch API) 與非同步渲染</li><li>首頁圖台及景點詳細頁面切版與互動功能實作</li></ul> |

---

## 四、 技術棧 (Tech Stack)

系統採用前後端分離架構，確保開發彈性與系統效能：

* **前端 (Front-end)：** HTML5, CSS3, JavaScript (ES6+), Leaflet.js (圖資渲染與互動)
* **後端 (Back-end)：** Python, FastAPI, Uvicorn, SQLAlchemy, Pandas, GeoPandas, APScheduler
* **資料庫 (Database)：** MySQL 8.0
* **部署與版控 (Deployment & VCS)：** AWS EC2 (Ubuntu Linux), Git / GitHub (Forking Workflow)

---

## 五、 系統架構與資料流 (System Architecture)

```text
[政府資料開放平臺 / 國土測繪中心圖資]
         │
         ▼  (1) 靜態圖資與景點清洗 (Pandas / GeoPandas Simplification)
         │  (2) 每小時排程抓取即時空品 (APScheduler + Requests)
┌────────────────────────────────────────────────────────┐
│                    MySQL Database                      │
│  • aqi_stations (測站基本資料)                          │
│  • aqi_records  (即時空品數據，每小時自動更新)           │
│  • town_boundaries (簡化後鄉鎮界線 GeoJSON)             │
│  • attractions & attraction_images (景點與圖片一對多)   │
└────────────────────────────────────────────────────────┘
         │
         ▼  (3) RESTful API 查詢 (FastAPI + MySQL Connector)
┌────────────────────────────────────────────────────────┐
│               Client Browser (Frontend)                │
│  • 初始化載入輕量點位與邊界 GeoJSON                      │
│  • 點擊標記時按需請求單一測站/景點詳細資訊 (Popup 渲染)   │
└────────────────────────────────────────────────────────┘