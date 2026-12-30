<div align="center">

# 🎯 Essay Focus Trainer
### 扣題訓練器

**練習「答中題目」，而唔係只係背內容**
*Practise answering the question that is actually asked.*

![Status](https://img.shields.io/badge/status-early%20prototype-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Language](https://img.shields.io/badge/language-中文%20%7C%20English-green)

</div>

---

## 📌 為什麼要做 | Why

大學 essay 失分，常見原因係**答咗內容，但冇答中題目**。
現有 quiz 工具多數測試記憶，較少訓練「扣題」。

Most quiz tools test recall. Few train students to address the exact question asked.

## ✨ 功能 | Features

| 功能 | 說明 | 狀態 |
|---|---|---|
| 題目拆解 | 標出指令詞、範圍、限制條件 | 🟡 Prompt 草稿 |
| 答案診斷 | 判斷是否扣題、有冇層次 | 🟡 Prompt 草稿 |
| 錯誤記錄 | 統計常犯錯誤類型 | ⚪ 計劃中 |
| 變題訓練 | 同一內容，換不同問法 | ⚪ 計劃中 |

## 📂 專案結構 | Structure

```
essay-focus-trainer/
├── prompts/
│   ├── question-breakdown.md
│   └── answer-diagnosis.md
├── samples/
│   └── sample-questions.md
├── LICENSE
└── README.md
```

## 🚀 如何使用 | How to use

1. 打開 `prompts/question-breakdown.md`，複製 prompt。
2. 貼入任何 AI 對話工具，將 `{題目}` 換成你嘅 essay 題目。
3. 睇完拆解後，寫出大綱，再用 `answer-diagnosis.md` 做診斷。

## 🗺️ 路線圖 | Roadmap

- [x] 建立 repo 同 prompt 草稿
- [ ] 加入 5–10 條示範題目
- [ ] 同學試用，記錄扣題判斷準確度
- [ ] 做成簡單網頁介面
- [ ] 錯誤類型統計

## ⚠️ 注意 | Notes

- 目前只評「扣題」同「結構」，唔評內容事實對錯。
- 示範題目均為自擬，唔包含任何課程講義或考試原卷。

## 📄 授權 | License

MIT License，詳見 [LICENSE](LICENSE)。
