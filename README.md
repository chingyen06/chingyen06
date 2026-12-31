## About Me
大家好，我是曾靖諺。  
我目前會將演算法、解題筆記更新到我的個人網站，同時也會將課程內容、自製專案整理至此。

- 就讀於國立臺北科技大學電資學士班  
- 畢業於臺北市立中正高中  

## Contact Me
個人網站: [www.tseng-school.com](https://www.tseng-school.com/)  
學術網站: [acad.tseng-school.com](https://acad.tseng-school.com/)  **(尚未完成)**  
Email: mail@tseng-school.com  
linkedin: [曾靖諺](https://tw.linkedin.com/in/靖諺-曾-bb34b52b9)  

## Project 
### [**LEAD**](https://github.com/LEAD-Project): 
開發中的專題。  

**技術:** `Python`, `Docker`, `TDD (Test-Driven Development)`, `Fault Localization`, `Search-Based Software Engineering`, `AI4SE`

### [**影像辨識**](https://github.com/chingyen06/Multimedia-Applications/):
包含多項專案內容:  
1. 以邊緣偵測的方式，對同個圖片新增不同濾鏡效果  
2. 以MediaPipe Face Mesh 擷取臉部關鍵點並計算嘴部幾何特徵，若微笑則以邊緣偵測的方式套用濾淨效果
3. 以 YOLO26m 辨識監視器影像中的車輛，自建資料集 200 張並標示 Bounding Box 進行訓練
4. 以 ResNet-18 辨識車道線 (直線 / 曲線皆可)，使 Jetbot 能自行根據車道線行走，自建資料集 200 張進行訓練  
5. 以 Canny + Hough Transform 與 YOLOv4-tiny，分別辨識車道線 (直線) 以及道路指示牌，使 Jetbot 能自行根據車道線行走，並針對辨識出的指示牌內容做出不同行為  
6. 以 ResNet-18 與 YOLOv4-tiny，分別辨識車道線 (直線 / 曲線皆可) 以及道路指示牌，使 Jetbot 能自行根據車道線行走，並針對辨識出的指示牌內容做出不同行為

**技術:** `Python`, `OpenCV`, `MediaPipe`, `PyTorch`, `ResNet-18`, `YOLO26m`, `YOLOv4-tiny`, `TensorRT`, `ONNX`, `Jetbot`, `Jetson Nano`

### [**InfoSec ChatRoom**](https://github.com/chingyen06/InfoSec-ChatRoom-System): 
資安專案。端對端加密聊天室，伺服器只接受加密後的訊息，無法讀取內容。  
1. 以 X25519 交換金鑰、Ed25519 簽章驗證身分，並以 AES-256-GCM 加密訊息  
2. 支援裝置驗證與撤銷、金鑰指紋核對，以及金鑰備份與復原  

**技術:** `Python`, `FastAPI`, `WebSocket`, `PostgreSQL`, `SQLAlchemy`, `JWT`, `Argon2`, `X25519`, `Ed25519`, `AES-256-GCM`, `Tkinter`, `Docker`, `pytest`

### [**Forge 數位遊戲商城**](https://github.com/chingyen06/Database-System): 
資料庫專案。參考 Steam 製作的遊戲發行與購物平台。  
1. 玩家可搜尋遊戲、以錢包結帳、管理遊戲庫、撰寫評論與加好友  
2. 提供賣家與管理員功能，包含銷售榜單、客服回報處理與操作紀錄查詢  

**技術:** `Vue 3`, `Pinia`, `Vue Router`, `Vite`, `PHP`, `Laravel`, `PostgreSQL`, `Docker`, `Nginx`

### [**超級炸彈人**](https://github.com/chingyen06/Object-Oriented-Programming-Implementation): 
基於 [PTSD (Practical Tools for Simple Design)](https://github.com/ntut-open-source-club/practical-tools-for-simple-design) 以及物件導向程式設計 (Object-Oriented Programming, OOP) 開發的遊戲專案。  

**技術:** `C++`, `OOP (Object-Oriented Programming)`, `PTSD (Practical Tools for Simple Design)`    

### [**Gobang Game**](https://github.com/chingyen06/Gobang-Program): 
這是一款人機對戰模式的的五子棋遊戲，以 Unity 製作。  

**技術:** `C#`, `Unity`  

### [**Alt tab**](https://github.com/chingyen06/Readmd-alt-tab): 
在 txt 檔案中每行結尾增加兩個空格，以節省編寫 markdown 檔案的時間（markdown 檔案換行符號之間需要兩個空格）。  

**技術:** `Python`  

## Paper
N/A

## Most Used Languages
### 主要
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=chingyen06&theme=tokyonight&hide=asp.net,html,scss,javascript)

### 備用
![Top Langs](https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=chingyen06&theme=tokyonight&hide=asp.net,html,scss,css,javascript,jupyter%20notebook&langs_count=100)

## Stat Of My Github
### 主要
![Top Langs 2](https://github-readme-stats.vercel.app/api?username=chingyen06&theme=algolia&show_icons=true)

### 備用
![Top Langs 2](https://github-readme-stats-eight-theta.vercel.app/api?username=chingyen06&theme=algolia&show_icons=true)

---

![Contribution Graph](https://github-readme-activity-graph.vercel.app/graph?username=chingyen06&theme=tokyo-night&hide_border=true&area=true)
