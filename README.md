# 人工智慧代理人　作業資料

輔仁大學資訊管理學系碩士班．2026 秋季

本 repo 提供課程作業所需的語料、起始 notebook、作答本與作業說明。

---

## 開放時程

**整學期的內容列在下表，但檔案是逐週放上來的。** 標示「未開放」的項目在該週課堂上才會出現在這個 repo 裡，現在點了會是 404，這是正常的。

| 週 | 日期 | 開放的檔案 | 狀態 |
|---|---|---|---|
| **W3** | 09-30 | `HW1/`、`hw-corpus/01-系級/` | ✅ **已開放** |
| W5 | 10-14 | `HW2/`、`hw-corpus/02-院級/` | ✅ **已開放** |
| W6 | 10-21 | `期中提案/` | ✅ **已開放** |
| W7 | 10-28 | `HW3/`、`hw-corpus/03-校級/` | ✅ **已開放** |
| W8 | 11-04 | `HW4/` | ✅ **已開放** |
| W10 | 11-18 | `HW6/` | ✅ **已開放** |
| W11 | 11-25 | `HW5/` | ✅ **已開放** |

> 標示「未開放」的項目，會在該週課堂上放出來。
> 現在點會是 404，**這是正常的，不是壞掉**。

---

## 目錄結構

```
fju-im-agent-hw/
├── HW1/ … HW6/        每份作業一個資料夾（起始檔、作答本、參考解答）
├── 期中提案/            11/11 期中提案的說明、說明卡、提案表與參考範例
└── hw-corpus/          全課程共用語料，依層級分三層
    ├── 01-系級/  02-院級/  03-校級/     原始 PDF
    ├── text/                          參考解析輸出
    └── SOURCES.md                     每份文件的來源與適用學年度
```

`hw-corpus/` 是全課程共用的語料。**各作業的 notebook 會自動取用，你不用手動下載。**

---

## 內容

### 作業

| 路徑 | 說明 | 開放 |
|---|---|:--:|
| `HW1/HW1-starter.ipynb` | HW1 起始 notebook（四個 TODO 程式挖空） | W3 |
| `HW1/HW1-作答本.docx` | **HW1 的文字作答一律寫在這裡**，見下方說明 | W3 |
| `HW2/HW2-starter.ipynb` | HW2 起始 notebook | W5 |
| `HW2/HW2-作答本.docx` | **HW2 的文字作答一律寫在這裡**，見下方說明 | W5 |
| `HW3/HW3-starter.ipynb` | HW3 起始 notebook（**會用到 Node／npm**） | W7 |
| `HW3/HW3-作答本.docx` | **HW3 的文字作答一律寫在這裡**，見下方說明 | W7 |
| `HW3/HW3-Inspector操作說明.pdf` | HW3 任務一的操作手冊，46 頁，照著做 | W7 |
| `HW4/HW4-starter.ipynb` | HW4 起始 notebook（**任務二需要 GPU**） | W8 |
| `HW4/HW4-作答本.docx` | **HW4 的文字作答一律寫在這裡**，見下方說明 | W8 |
| `HW4/HW4-1-完成範例.html` | **先看這份**：做完長什麼樣，成品全文與跑出來的結果（另有 `.md` 版） | W8 |
| `HW4/HW4-2-操作說明.html` | **再看這份**：任務一的操作步驟，照著做（另有 `.md` 版） | W8 |
| `HW5/HW5-starter.ipynb` | HW5 起始 notebook（**需要 GPU**） | W11 |
| `HW5/HW5-作答本.docx` | **HW5 的文字作答一律寫在這裡**，見下方說明 | W11 |
| `HW5/HW5-老師跑完的那一輪.ipynb` | **只讀，不要執行。**老師已經跑好的那一輪結果，HW5 有三題要對照它 | W11 |
| `HW5/HW5-軌跡-教師版.json` | 上一份的原始軌跡。想自己撈數字才需要，不下載也能寫完作業 | W11 |
| `HW6/HW6-作業說明.md` | HW6 作業說明（文獻報告與架構修訂，**不寫程式**） | W10 |
| `HW6/HW6-指定閱讀清單.md` | HW6 指定閱讀池十篇的書目與取得連結 | W10 |

> **HW4 的兩份 `.html` 在 GitHub 上點開會看到原始碼——下載後用瀏覽器開啟。**
> 不想下載的話，同內容的 `.md` 版在 GitHub 上可以直接讀。

### 期中提案（11/11 發表）

| 路徑 | 說明 | 開放 |
|---|---|:--:|
| `期中提案/期中提案說明.md` | **先讀這一份**。繳交項目、檢核重點、期限、當日流程 | W6 |
| `期中提案/六題型說明卡.md` | 期末專題的**六個推薦領域**，一組挑一個（亦可自訂，條件見說明） | W6 |
| `期中提案/期中提案表.docx` | **要填寫的提案表**，一組一份 | W6 |
| `期中提案/期中提案表-參考範例.html` | 上表填好的參考範例，示範每一節要寫到多具體 | W6 |

> **繳交到 TronClass，不是這個 repo。** 一組一份，死線 **11/09（週一）23:59**，
> 兩件：提案表 `期中提案_第N組.docx` ＋ 投影片 `期中提案_第N組.pptx` 與 `.pdf`。
>
> 參考範例是 `.html`，在 GitHub 上點開會看到原始碼——**下載後用瀏覽器開啟**。

### 語料

| 路徑 | 說明 | 開放 |
|---|---|:--:|
| `hw-corpus/01-系級/` | 資訊管理學系規章（原始 PDF） | W3 |
| `hw-corpus/02-院級/` | 管理學院規定 | W5 |
| `hw-corpus/03-校級/` | 校級法規（原始 PDF） | W7 |
| `hw-corpus/text/` | 參考解析輸出，依層級分三個子資料夾 | 同上 |
| `hw-corpus/SOURCES.md` | 每份文件的來源網址、頁數與適用學年度 | W3 起逐週補 |

---

## 作答本怎麼用（HW1 起適用）

**文字作答寫在 `.docx`，程式寫在 `.ipynb`。**

| 寫在哪 | 內容 |
|---|---|
| `HW1/HW1-作答本.docx` | 全部 16 處文字作答（名詞定義、觀察、失敗歸因、回望⋯⋯） |
| `HW1/HW1-starter.ipynb` | 四個 TODO 程式挖空，以及執行結果 |

繳交兩件：`HW1_學號_姓名.ipynb` 與 `HW1_學號_姓名.docx`。

> 程式檔裡看到「**→ 請寫在作答本第 N 題**」，就換到 Word 檔的那一題去寫。

---

## 在 Colab 開啟

在 Colab 選「GitHub」分頁貼上本 repo 網址，或直接開啟（**未開放的週次連結會是 404**）：

```
https://colab.research.google.com/github/eddieli002/fju-im-agent-hw/blob/main/HW1/HW1-starter.ipynb
https://colab.research.google.com/github/eddieli002/fju-im-agent-hw/blob/main/HW2/HW2-starter.ipynb
https://colab.research.google.com/github/eddieli002/fju-im-agent-hw/blob/main/HW3/HW3-starter.ipynb
https://colab.research.google.com/github/eddieli002/fju-im-agent-hw/blob/main/HW4/HW4-starter.ipynb
https://colab.research.google.com/github/eddieli002/fju-im-agent-hw/blob/main/HW5/HW5-starter.ipynb
```

開啟後請先**複製到雲端硬碟**，否則你的作答不會被保存。

**HW1 需要 GPU**：執行階段 → 變更執行階段類型 → T4 GPU。

**HW3 會用到 Node／npm**（Colab 已內建，不用自己裝）。第一格會花一兩分鐘下載套件，這是正常的。

**HW3 任務二需要 GPU**：執行階段 → 變更執行階段類型 → **T4 GPU**，
否則載入模型那一格會很慢或直接失敗。任務二不需要任何 API 金鑰。

**HW4 任務二需要 GPU**：前五格用預設的 CPU 就能跑，把檔案弄對（第 3 格全部通過）
之後再換 **T4 GPU** 跑第 6、7 格。**換執行階段會清掉上傳的檔案，要從第 1 格重跑。**
同樣不需要任何 API 金鑰。

**HW5 需要 GPU，且要下載一份 15.2 GB 的模型權重**，依網速約 9–15 分鐘，這是正常的。
**盡量一次做完**——Colab 關掉再開，權重要重新下載一次。

**HW6 不需要 Colab**，直接讀 `HW6/HW6-作業說明.md` 即可。

---

## 平台中立

本課程不指定 LLM 供應商。需要呼叫模型的作業會同時偵測
`OPENAI_API_KEY` 與 `GEMINI_API_KEY`，你設哪一把就用哪一把。

**HW1 完全不需要 API 金鑰**，只做檢索，不做生成。
