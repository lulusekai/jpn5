# JLPT N5 日文學習與雙向測驗模版

此資料夾集中存放 JLPT N5 單檔離線 HTML 模版與結構化詞庫／文法資料，方便日後擴充完整 N5 字表及升級為桌面版（Windows SAPI / edge-tts / 本地 Whisper ASR）。

## 線上試用（GitHub Pages）

* https://lulusekai.github.io/jpn5/

## 目錄結構

```text
jlpt-n5-trainer/
├── index.html                 # 100% 單檔離線 HTML 模版（GitHub Pages 入口，含五十音、生字、文法、測驗與語音比對）
├── .nojekyll                  # 讓 GitHub Pages 直接提供靜態 HTML
├── data/
│   ├── n5_kana.json           # 五十音表（清音 46・濁音/半濁音 25・拗音 33，含平/片假名與發音提示）
│   ├── n5_vocab.json          # N5 生字表（目前 68 個核心字，可擴充至 ~800 字）
│   └── n5_grammar.json        # N5 核心句式文法（目前 15 條，含填空題與重組題）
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
