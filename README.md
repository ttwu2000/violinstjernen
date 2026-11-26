# Violinstjernen 🎻⭐

給 10 歲 Suzuki 小提琴學生的丹麥文練習遊戲網頁。整個 app 只有一個檔案：`index.html`，不需要安裝任何東西。

## 怎麼打開

收音功能需要瀏覽器允許使用麥克風，而麥克風只能在 **https** 或 **localhost** 下使用：

- **最簡單：** 把 `index.html` 放上任何 https 靜態網站，例如 GitHub Pages 或 Netlify Drop（把資料夾拖進 https://app.netlify.com/drop），再用 iPad 或手機打開，並選「加入主畫面」。
- **在電腦上測試：** 在這個資料夾執行 `python3 -m http.server 8000`，然後打開 http://localhost:8000。

如果麥克風無法使用，每個練習下面都有一個「手動完成」的連結，所以 app 還是可以照常使用。

## 功能

| 區塊 | 內容 |
|---|---|
| 左上 Logo | 圓形，由上到下是淺藍、深藍、紫色漸層，中間是高音譜記號 |
| **Start** | 隨機抽一個小遊戲，再抽一段幾小節的練習：約 45% 是現在在學的曲子，27% 是舊曲目，其餘是讀譜練習 |
| **Det lærer jeg nu** | 現在在學的曲子（預設是第二冊第 10 首 Lully 的 Gavotte），只顯示一段有代表性的幾個小節 |
| **Lykkehjulet** | 轉盤，從目前曲子之前的所有 Suzuki 曲目和自訂曲目中隨機抽一首。轉動時每經過一格會發出「喀」的音效，停下時會響一聲叮 |
| 收音按鈕 | 用 YIN 演算法即時偵測音高，一個音一個音跟著譜走：正在等的音標成金色，拉對的音變綠色。整段都拉對時，按鈕變成勾勾、放煙火，並得到一顆星星。還沒輸入音符的曲子也一樣用麥克風：拉超過 8 秒、停下來 2.5 秒後就算完成 |
| ⚙︎ Forældre | 家長區：選擇目前的曲子、輸入音符、新增自訂曲目、設定音準嚴格度和麥克風靈敏度 |

音名使用丹麥慣用的寫法（H = B，B = 降 B，Fis、Cis 等）。

## 輸入音符（家長區）

每首曲子只有一段代表性的練習。在家長區選好曲子後，填兩個欄位：

- **Hvilke takter?**（哪幾個小節，會顯示給孩子看）：例如 `Takt 9–12`
- **Noder**（音符）：例如 `D5/4 G4/8 A4/8 B4/8 C5/8 | D5/4 G4/4 G4/4`

- `A4/4` 代表 A4 四分音符；`/1` 全音符、`/2` 二分音符、`/8` 八分音符，加 `.` 是附點
- `F#5`、`Bb4` 是升降記號，`Fn5` 是還原記號，`r/4` 是休止符，`|` 是小節線
- 小提琴的空弦是 `G3 D4 A4 E5`

> ⚠️ 目前在學的 Gavotte (Lully) 還沒有輸入音符。我無法確認 Suzuki 版本的音符和調性，請依照女兒的譜，在家長區輸入一段有代表性的 2–4 小節，並確認調性設定。第一冊有幾首已經預先輸入開頭幾小節（Twinkle、Lightly Row、Song of the Wind、Minuet 1），也請核對一下。

## 讀譜練習

這些是自己寫的練習，精神類似 *I Can Read Music*，但沒有複製書裡的內容：空弦、各弦上的手指、節奏、跳音、G 大調和 D 大調音階、3/4 拍。如果想加入書裡的練習，可以在家長區用「新增自訂曲目」加入。

## 小遊戲的來源

這些遊戲整理自 Suzuki 老師和家長分享的點子，再改編成 app 裡的互動版本：骰子決定次數、填珠子、計時挑戰、角色卡、拼圖揭曉。

- 骰子、卡片決定曲目和次數，硬幣或珠子計數、拼圖、連連看、蠟燭計時、閉眼拉、每個房間巡迴演出：[violinist.com](https://www.violinist.com/blog/callen46/20147/16039)、[Make repetition fun](https://dominic-destefano-56su.squarespace.com/new-blog/2016/11/10/practice-tips-make-repetition-fun)、[Belinda Bunt – Practice Games](https://belindabunt.mymusicstaff.com/Practice-Games)
- 玩偶觀眾、照鏡子、角色互換、視訊演奏給親友聽：[UNI Suzuki – Practice Activities](https://music.uni.edu/node/610)、[8 ways to make practicing fun](https://meadowlarkviolin.squarespace.com/violinblog/2017/5/3/8-ways-to-make-practicing-fun)、[Connolly Music](https://connollymusic.com/revelle/blog/how-can-i-make-violin-practice-fun-for-my-child)
- 節奏遊戲：[Violinspiration – Rhythm games](https://violinspiration.com/rhythm-flash-cards-with-10-fun-rhythm-games/)
- 用不同力度和個性拉（例如像大象、像老鼠）：[The Strad – 8 ways to make practice playful](https://thestrad.com/student-hub/8-ways-to-make-practice-playful-susanna-klein/15924.article)

## 資料儲存

星星數、練習日和家長的設定都存在瀏覽器的 localStorage，只保存在那一台裝置上。
