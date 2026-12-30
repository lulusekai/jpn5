# JLPT N5 日文學習與雙向測驗模版

此資料夾集中存放 JLPT N5 單檔離線 HTML 模版與結構化詞庫／文法資料，方便日後擴充完整 N5 字表及升級為桌面版（Windows SAPI / edge-tts / 本地 Whisper ASR）。

## 線上試用（GitHub Pages）

* https://lulusekai.github.io/jpn5/

## 目錄結構

```text
jlpt-n5-trainer/
├── index.html                 # 100% 單檔離線 HTML（GitHub Pages 入口，含五十音、103 漢字、823 生字、75 文法與 TTS/ASR 比對）
├── .nojekyll                  # 讓 GitHub Pages 直接提供靜態 HTML
├── data/
│   ├── n5_kana.json           # 五十音表（清音 46・濁音/半濁音 25・拗音 33，共 104 音）
│   ├── n5_kanji.json          # JLPT N5 基礎漢字（103 字，含筆畫、音讀、訓讀與 N5 常用詞）
│   ├── n5_vocab.json          # JLPT N5 完整常用生字表（823 字・10 大分類，含假名、羅馬音、例句）
│   ├── n5_grammar.json        # JLPT N5 核心句式文法（75 條・6 大分類，含填空題與重組題）
│   └── references.json        # 結構化 JLPT N5 參考資源清單
├── REFERENCES.md              # 參考網站與開源學習資源整理
└── README.md                  # 本說明文件
```

## 使用方式

1. 可直接開啟 GitHub Pages 線上版本，或用 Chrome / Edge 打開本機 `index.html` 離線使用（無需安裝伺服器）。
2. 如需擴充字庫，可在「詞庫與桌面版接口」分頁直接貼上符合 `data/n5_vocab.json` 格式的 JSON 陣列追加，或日後整合回單一 HTML。

## 生字 JSON 格式（`data/n5_vocab.json`）

```json
{
  "id": "v40",
  "category": "核心動詞",
  "kanji": "食べる",
  "kana": "たべる",
  "romaji": "taberu",
  "meaning": "食、吃",
  "altZh": ["食", "吃"],
  "pos": "る動詞",
  "exampleJp": "毎日パンを食べます。",
  "exampleKana": "まいにちパンをたべます。",
  "exampleZh": "每日都食麵包。"
}
```

## 升級桌面版語音接口（TTS / SAPI / ASR）

`index.html` 已抽離 `window.SpeechBridge` 轉接層。將來以 **Python PyWebView**、**Electron** 或 **C# WebView2** 封裝為桌面程式時，只需於頁面載入前注入 `window.DESKTOP_SPEECH_API`，無需改動前端 UI：

```js
window.DESKTOP_SPEECH_API = {
  // 呼叫 Windows SAPI.SpVoice、edge-tts 或本地 TTS
  speak: async (text, { lang, rate, voice }) => { /* ... */ },
  // 呼叫本地 Whisper / Vosk / Windows 語音辨識
  recognize: async ({ lang, expected }) => ({
    transcript: "たべます",
    confidence: 0.94
  })
};
```
