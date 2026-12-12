# 阿金 Jin｜五號商務會所 × 集合商務會所 經理幹部

台中市西屯區寧夏路 79 號｜10F 五號商務會所・4F 集合商務會所

網址：https://xieyaozhong.github.io/No.5/

## 檔案結構
- `index.html`：整個網站（樣式與程式都在這一個檔案）
- `assets/img/`：包廂實景、海報（WebP，已壓縮）
- `assets/qr-line.svg`：官方 LINE（@no.5_jin）QR Code
- `assets/jin.vcf`：「存入通訊錄」用的聯絡人檔
- `assets/og.jpg`：分享到 LINE / FB 時的預覽圖

## 常改的資料（在 index.html 內搜尋取代即可）
- 電話：`0966-569693`、`+886966569693`
- 官方 LINE：`@no.5_jin`、`https://lin.ee/o1Zyps0`
- 阿金個人 LINE ID：`gwagwa0426`（加好友連結 `https://line.me/ti/p/vgmJEgPkr8`）
- 特助阿駿：電話 `0966-259693`／`+886966259693`，LINE ID `no5club`（`assets/jun.vcf` 為阿駿的聯絡人檔）

## 喝酒遊戲（目前沒有從主網站連結）
- `games/dice.html` 吹牛骰・`games/bomb.html` 終極密碼・`games/wheel.html` 懲罰轉盤
- `games/kings.html` 國王杯・`games/truth.html` 真心話大冒險・`games/spy.html` 誰是臥底
- 每個遊戲都能單機玩，也能多人連線：右上角「人像」建立房間，朋友掃 QR Code、點 LINE 分享連結或輸入 5 碼房號加入。
- 連線透過免費公共 MQTT 伺服器（EMQX／HiveMQ／Mosquitto，自動切換），訊息以房號衍生的金鑰 AES-GCM 加密。
