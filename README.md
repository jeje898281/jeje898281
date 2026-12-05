## Ting-Kai Chang 張定楷

**English** · [中文](#中文)

Working on local inference, real-time stream processing and self-hosted services. The projects below come out of that work. They are free to use, and issues, pull requests and email are all welcome.

**Areas of focus**

- **Local inference**: running speech and language models on consumer hardware, and degrading between local, cloud and rule-based paths.
- **Low-latency streams**: processing audio, text and event streams in real time, trading completeness for latency.
- **Self-hosting**: running personal services in containers, including backup, restore and upgrades.

**Featured**

- [CommuCloud](https://github.com/jeje898281/commucloud) — On-site check-in and voting for meetings that must reach a quorum by both headcount and weight, such as floor area. Each paper ballot carries a QR code, so scanning it casts the vote, and the same ballot scanned on several devices at once is counted once. Built first for condominium owners' meetings in Taiwan.
- [StreamGloss](https://github.com/jeje898281/StreamGloss) — Chinese subtitles for English streams, without a second of audio leaving your computer. When translation can't keep up, it drops the stale line instead of drifting further behind the video.
- [PTT Danmaku](https://github.com/jeje898281/ptt-danmaku) — New PTT comments scrolling over whatever you're watching. It listens to the same live-update feed as PTT's own website, so no account is needed, and clicks pass straight through the overlay.

**Not yet open source**

- Tamori — the app I use to learn Japanese vocabulary, hosted on my own machine. Reviews are scheduled with FSRS, and natural Japanese pronunciation is generated on my Mac, once per word.
- TripMate — a LINE bot for travelling with friends. If the free cloud model is down it asks a model running on my desktop at home, and if that fails too it answers from the timetable, so the group never gets silence. Each day's route arrives in the chat as a map.

Email: jeje898281@gmail.com

---

### 中文

關注本地推論、即時串流處理與自架服務，以下是在這些方向上的實作。專案皆可自由使用，歡迎透過 issue、PR 或 email 交流。

**研究方向**

- **本地推論**：在消費級硬體上執行語音與語言模型，以及本地、雲端與規則之間的降級策略。
- **低延遲串流**：音訊、文字與事件流的即時處理，在完整性與延遲之間取捨。
- **自架服務**：以容器部署個人服務，涵蓋備份、還原與升級。

**精選專案**

- [CommuCloud](https://github.com/jeje898281/commucloud) — 現場會議的報到與表決系統，出席與表決同時以人數和權重（例如坪數）兩項門檻即時計算。紙本選票附 QR Code，掃描即計票，多台裝置同時掃到同一張票也只計一次。第一個應用場景是台灣的社區區分所有權人會議。
- [StreamGloss](https://github.com/jeje898281/StreamGloss) — 幫英文直播加上中文字幕，聲音一秒都不離開你的電腦。翻譯跟不上的時候，它會丟掉過時的那句，而不是讓字幕越來越落後畫面。
- [PTT 彈幕](https://github.com/jeje898281/ptt-danmaku) — 讓 PTT 新推文飄過你正在看的畫面。它聽的是 PTT 網頁版自己的即時更新，所以不用登入；滑鼠點擊會直接穿過彈幕層。

**尚未開源**

- Tamori — 我自己架來背日文單字的工具。用 FSRS 安排複習，自然的日文發音在我的 Mac 上生成，每個單字只生成一次。
- TripMate — 和朋友出遊時用的 LINE 群組助理。雲端的免費模型掛了，就改問家裡桌機上的模型；再不行就直接查時刻表回答，群組裡不會冷場。每天的路線也會畫成地圖貼進聊天室。

信箱：jeje898281@gmail.com
