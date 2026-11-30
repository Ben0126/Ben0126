# <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" alt="Waving Hand" width="35" height="35" /> 你好，我是葉舜斌 (Ben)

<div align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README_zh.md">🇹🇼 中文</a>
</div>

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&pause=1000&color=0C8AF7&center=true&vCenter=true&width=460&lines=%E6%A9%9F%E5%99%A8%E4%BA%BA%E8%BB%9F%E9%AB%94%E5%B7%A5%E7%A8%8B%E5%B8%AB;%E5%A4%9A%E7%84%A1%E4%BA%BA%E6%A9%9F%E8%87%AA%E4%B8%BB%E7%B3%BB%E7%B5%B1+(PX4%2C+ROS+2);%E5%BC%B7%E5%8C%96%E5%AD%B8%E7%BF%92%E8%88%87%E6%8E%A7%E5%88%B6" alt="Typing SVG" />
</div>

<div align="center">

[![Email](https://img.shields.io/badge/Email-spyeh26%40gmail.com-blue?style=flat-square&logo=gmail)](mailto:spyeh26@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-benyeh26-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/benyeh26/)
[![Personal Website](https://img.shields.io/badge/Website-Portfolio-9cf?style=flat-square&logo=vercel)](https://my-web-gules.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Ben0126-black?style=flat-square&logo=github)](https://github.com/Ben0126)

</div>

## 🌱 關於我

奧勒岡州立大學電機與計算機工程 (ECE) 工程碩士 (M.Eng.) 學生，專注於機器人軟體：強化學習、控制與多無人機自主系統。在工研院開發無人機群避碰系統，從 Gazebo 模擬一路做到實機飛行測試，同時最多 8 架在空中 (C++、ROS 2、PX4)。正在尋找 2027 年暑期 Robotics Software / Autonomy 實習機會。

- 🎓 **目前**：電機與計算機工程 工程碩士 (M.Eng.)，**奧勒岡州立大學** (2026 年 9 月 - 預計 2028 年 3 月)
- 🎓 綠色與資訊科技學士學位學程 學士，**國立臺東大學** (2020 年 9 月 - 2024 年 6 月) · GPA: 3.3/4.0｜大專學生研究計畫
- 💼 機器人軟體工程實習生，**工業技術研究院 (ITRI)** – 資訊與通訊研究所 (2026)
- 💼 工程師實習生，**工業技術研究院 (ITRI)** – 電子與光電系統研究所 (2023–2024)

## 📊 數據一覽

<div align="center">

| ✈️ **`8`** | 🚁 **`10`** | 💻 **`50`** | 📚 **`4`** |
|:---:|:---:|:---:|:---:|
| 架無人機同時實機飛行 | 架無人機 Gazebo PX4 模擬 | 架無人機離線擴展模擬 | 篇論文發表 |

</div>

## 🔬 經歷

### 🚁 工業技術研究院 (ITRI) | 資訊與通訊研究所
**機器人軟體工程實習生** _(2026 年 7 月 - 2026 年 8 月)_
- 以 C++ 開發集中式無人機群的避碰系統 (ROS 2、PX4)，採用新的 APF (人工勢場) 演算法，在避免碰撞的同時維持隊形。
- 在 Gazebo PX4 SITL 中以最多 10 架無人機進行紅綠對照實驗驗證（對飛／交叉最小間距：開啟避撞 ≥5.4 m，關閉時最近僅 0.04 m），並以離線閉迴路模擬擴展到 50 架（規劃器只用掉 20 ms 控制週期的不到 1%）；在這個規模下，瓶頸是通訊而不是運算。
- 實機飛行測試同時最多 8 架在空中，包含飛行中刻意切斷一台僚機連線，以及一次迎面交會（RTK-GPS 紀錄最近距離 3.8 m）。
- 為無人機群專案設定 Claude Code（AI 寫碼助手）工作流程：每個重大根因結論都要先交給專門反駁的 skeptic subagent 攻擊過才能動手修；另有一個 hook，在工作目錄有未 commit 的改動時，刪檔或丟棄變更的 git 指令要先經人確認。

### 🏫 中華民國陸軍 | 
**義務役** _(2025 年 1 月 - 2025 年 4 月)_

### 👨‍💻 工業技術研究院 (ITRI) | 電子與光電系統研究所
**工程師實習生** _(2023 年 11 月 - 2024 年 8 月)_
- 以 C/C++ 與 ROS 整合並維護無 GPS 環境的四旋翼平台 (飛控、機載電腦、深度相機)，使用視覺慣性里程計 (VIO) 進行定點懸停。
- 除錯視覺跟隨 (follow-me) 功能在追蹤模型、ROS 與飛控之間的串接：於飛行測試中找出模型輸出正確、但無人機沒有動作或動作幅度錯誤的失效情況，並調整反應。

### 🏫 國立臺東大學 | 智慧能源管理實驗室
**研究助理** _(2023 年 8 月 - 2024 年 2 月)_
- 指導 4 位實驗室新成員學習啟發式演算法。
- 優化粒子群演算法 (PSO) 於 3D 路徑規劃的應用，運算效率提升 32%。
- 執行實驗與數據分析，參與智慧能源管理相關學術論文。

### 🏫 國立臺東大學 | 智慧綠能控制課程
**課程助教** _(2022 年 2 月 - 2022 年 6 月)_
- 帶領超過 34 位學生完成無人機控制專題，教授 MATLAB 與 Tello 無人機控制。
- 介紹無人機原理與群飛概念，啟發學生的專題設計。

### 🏫 國立臺東大學 | 智慧控制實驗室
**研究助理** _(2021 年 7 月 - 2021 年 12 月)_
- 研究 GA-PID、模糊控制與 PID 等無人機控制方法，並發表室內四旋翼高度控制的研討會論文。
- 協助撰寫科技部無人機控制與避障研究計畫，並指導實驗室成員無人機組裝與維護。

## 🔭 專案

### 🚁 Vision-DPPO
> 以 Flow Matching 實現視覺四旋翼懸停（模擬）

建立 6 自由度四旋翼模擬器（四元數姿態、200 Hz RK4 積分、一階馬達延遲）與合成、加入領域隨機化的 64×64 FPV 渲染器，並由基於狀態的 PPO 專家與 PID 教師錄製示範資料（HDF5）。以模仿學習訓練 1,350 萬參數的 flow-matching 策略（CNN 編碼器、IMU→影像交叉注意力、1D U-Net），由 2 張 FPV 影像、IMU 與懸停／修正模式旗標輸出推力與機體角速度指令（50 Hz），內迴路為 200 Hz INDI 角速度控制器。發現自己先前的 RMSE 指標只對已飛行的步數取平均、等於獎勵提早墜機的策略；建立固定的評估協議（配對初始條件、只計存活回合的誤差、bootstrap 信賴區間、實測 oracle），證明先前最佳模型的優勢其實是提早墜機造成的假象。以此協議進行 3 個 seed 的消融實驗：讀論文並參考原作者程式碼、改寫到自己 flow-matching policy 上的 Dispersive Loss 沒有提升通過率（−2.2 pp；兩組合併的 seed 標準差 6.3 pp）；改善感測、加入遠距教師資料、模型容量放大 3.3 倍，懸停位置誤差都仍約 2.4–3.0 m（oracle 為 0.07 m）。

- 🛠️ **技術**：PyTorch、PPO
- 🗓️ **期間**：2026 年 2 月 - 2026 年 6 月
- 🚩 **狀態**：已完成・論文草稿

### 🏭 工廠 ERP 系統

設計並部署全端 ERP（Django REST、PostgreSQL、React、Docker），取代原本只有負責人會操作的 MS Access 系統，讓新進人員也能接手日常作業；現場設有 5 個站點看板。發現以產品為主軸的資料模型與工廠「訂單先行」的實際運作衝突後，改以訂單為主軸重整「訂單到出貨」流程：訂單核准後，庫存不足時自動建立生產工單，缺料時建立採購草稿。撰寫 14 支可重跑（冪等）、皆有試跑（dry-run）模式的匯入指令，從 31 個舊資料庫遷移資料（來源約 69 萬列）。實作報價引擎，結合產品規格與材料成本倍率，以保留毛利的公式計算，並透過 DRF API 提供。設計 ERP 的 AI 對話助理，包含提示詞與約 70 個可呼叫的工具；員工用對話查詢產品或訂單的特定資訊，客戶來電時能快速回答；任何會寫入資料的動作都要等人核准。設計採購單讀取功能，從客戶採購單抽出欄位。兩個功能都跑在一張 RTX 3090 上的本機 Qwen 2.5-14B (llama.cpp)，Gemini 為備用；在 5 份真實採購單上比較：下單客戶欄位 14B 5 份全對，7B 有 1 份把我方公司填進去。發現第一版料號比對約每 5 次錯 1 次，改為每個採購單欄位都帶出處：確定的自動填入，不確定的以「建議」顯示並附依據，同一品名對到多個料號時留空並列出候選；存檔也不會把建議變成確認值。

- 🛠️ **技術**：Django REST Framework、React、JavaScript、PostgreSQL
- 🗓️ **期間**：2023 - 至今
- 🚩 **狀態**：導入中

### 🔧 NoteHub 筆記本

設計 MCP 伺服器（6 個工具），讓 Claude 桌面版透過 App 的 HTTP API 搜尋與閱讀筆記；寫入只開放兩個「只增不改」的工具（附加到今天的隨手記、新建閃卡筆記），代理無法改寫或刪除既有筆記。修正檔案監聽器與匯入流程同時索引同一篇筆記時、匯入資料夾回 HTTP 500 的競態條件：以 asyncio 鎖序列化索引並改用 SQLite upsert，並補上並行回歸測試。

- 🛠️ **技術**：FastAPI、React、SQLite FTS5
- 🚩 **狀態**：個人專案

### 🌐 其他小專案

- 🍽️ **食來運轉 FoodFate**
  > 開發餐廳推薦 App，提供個人化篩選、輪盤式隨機選擇，並整合 Google Maps。

- ⌨️ **英文打字與聽力練習**
  > 提升英文打字速度與聽力理解的網頁應用。
  - 🔗 [前往 App](https://ben0126.github.io/english_typing_practice/)

- ☕ **Corvallis 咖啡地圖**
  > Corvallis 地區咖啡廳與餐廳的互動式推薦地圖。
  - 🔗 [前往 App](https://ben0126.github.io/corvallis-coffee-map/)

- 💰 **記帳小幫手**
  > 簡單實用的個人記帳與預算工具。
  - 🔗 [前往 App](https://bookkeeping-app-three.vercel.app/)

## 💻 技術能力

### 程式語言與工具
<div>
  <img src="https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/-MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" />
  <img src="https://img.shields.io/badge/-ROS%20%2F%20ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/-PX4-00A1DE?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/-Gazebo%20SITL-F58113?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/-PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/-Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/-Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</div>

### 專業領域
- 🚁 **機器人** - ROS 2 / ROS、多機器人避碰 (APF)、Gazebo SITL、視覺慣性里程計 (VIO)、PX4、飛行測試、PX4 ULog 飛行日誌分析
- 🔧 **AI 工程** - LLM 整合 (本機 Qwen 2.5 / llama.cpp、Gemini API)、Prompt 工程、工具呼叫與人工核准、MCP 伺服器、Claude Code (Skills、Subagents、Hooks)、評估協議設計
- 🤖 **AI / 機器學習** - 強化學習 (PPO)、Diffusion Policy / Flow Matching、超參數調校、PyTorch、Actor-Critic、PSO / GA (metaheuristics)
- 🔧 **軟體** - C++、C、Python、JavaScript、MATLAB、SQL (PostgreSQL)、Git、Linux、Docker、Django、React、Flutter

## 📚 論文發表

### 期刊論文
- Liu, C.H., **Yeh, S.P.**, Wang, Y.C., Lai, W.L., Shen, S.C., Ding, Z.A., Chu, L.M.\* (2023). "Design of Reinforcement Learning Controller for Quadcopter in Flight Environment with Random Disturbance," *Green Science & Technology Journal (ISSN: 2223-6961), Vol. 13, No. 1, pp. 45-54*.

### 研討會論文
- Liu, C.H.\*, **Yeh, S.P.**, Wang, Y.C., Lai, W.L., Luo, G.Y., Shen, S.C., Ding, Z.A., Chu, L.M. (2023). "Performance Evaluation of Proximal Policy Optimization Algorithm in Controlling Quadcopters," *IEEE International Symposium on Computer, Consumer and Control (IEEE-IS3C), Taichung, Taiwan*.

- Liu, C.H.\*, **Yeh, S.P.**, Wang, Y.C., Lai, W.L., Luo, G.Y., Chu, L.M.\* (2023). "Analysis of Various Control Strategies for Indoor Quadcopter Applications," *Conference of Research and Development in Technology Education (CRDTE), Kaohsiung, Taiwan*.（口頭發表）

- Liu, C.H.\*, Lai, W.L., Shen, S.C., **Yeh, S.P.**, Wu, P.C., Wang, Y.C., Luo, G.Y. (2022). "Impact of control strategies on altitude control in indoor quadcopter," *IET International Conference on Engineering Technologies and Applications (IET ICETA), Changhua, Taiwan*.（海報發表）

## 🏆 獲獎與榮譽

- 🎓 **大專學生研究計畫** - 科技部 (共同作者)
- 🥇 **SOS-IPO (第一名)** - 院級創新創業提案競賽
- 🥇 **創業實習成果展 (第一名)** - 院級競賽

## 📊 開發者概覽

<div align="center">

  <a href="https://github.com/Ben0126">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=Ben0126&theme=tokyonight" alt="GitHub Streak" />
  </a>
</div>

<div align="center">

  <img src="https://skillicons.dev/icons?i=python,cpp,matlab,pytorch,ros,django,react,flutter,postgres,git,linux&perline=6" alt="Skills" />
</div>

<details>
  <summary>📈 GitHub 統計</summary>
  <div align="center">
    <img height="180em" src="https://github-readme-stats.vercel.app/api?username=Ben0126&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true"/>
    <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ben0126&layout=compact&langs_count=7&theme=tokyonight"/>
  </div>
</details>

## 🔗 聯絡方式

正在尋找 2027 年暑期 Robotics Software / Autonomy 實習機會。歡迎聯繫：

- 📧 Email：[spyeh26@gmail.com](mailto:spyeh26@gmail.com)
- 💼 LinkedIn：[linkedin.com/in/benyeh26](https://www.linkedin.com/in/benyeh26/)
- 🌐 個人網站：[https://my-web-gules.vercel.app/](https://my-web-gules.vercel.app/)

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Ben0126&color=blue&style=flat-square&label=Profile+Views" alt="Profile Views Counter" />
</div>
