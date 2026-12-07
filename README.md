# my-claude-skills

我自己做的 Claude Skills。每個資料夾是一個獨立的 skill。

*A collection of my Claude skills. Each folder is one skill.*

## Skills 一覽

| Skill | 說明 |
|---|---|
| [sheet-music-jianpu](sheet-music-jianpu/) | 把鋼琴譜整理成新的 PDF，左右手都標上簡譜（數字譜）。支援截圖或 MuseScore 匯出的 PDF。 |

## 安裝方式

### Claude（網頁版／桌面版）

1. 按這個頁面上方綠色的「Code」→「Download ZIP」，下載後解壓縮。
2. 把想用的 skill 資料夾（例如 `sheet-music-jianpu`）**單獨**壓成 ZIP。ZIP 最上層要是這個資料夾，不能直接是 SKILL.md。
3. 到 Claude 的 **Customize > Skills**，按「+」→「Create skill」→「Upload a skill」，上傳這個 ZIP。

> 需要開啟「程式碼執行與檔案建立」功能。

### Claude Code

```bash
git clone https://github.com/powber-21/my-claude-skills.git
cp -r my-claude-skills/sheet-music-jianpu ~/.claude/skills/
```

---

## sheet-music-jianpu：鋼琴譜加簡譜

**功能**

- **MuseScore 匯出的向量 PDF**：保留原本的排版，直接從檔案座標算出每個音高，在兩行譜之間加上右手簡譜，低音譜下方加上左手簡譜。
- **截圖、照片、掃描檔**：用 LilyPond 重新打譜後加上簡譜，並產生「原圖 vs 新譜」的逐行比對 PDF，方便檢查。
- 簡譜規則：1 = C（中央 C 為不加點的 1），上下加點表示八度；和弦數字上下堆疊；升降記號寫在數字前；延音線連過去的音不重複標。原曲有調號時，可選「1 = C」或「首調」。

**使用方式**：上傳樂譜截圖或 MuseScore 匯出的 PDF，然後對 Claude 說例如「幫這份鋼琴譜加上左右手的簡譜」。Claude 第一次執行時會自動安裝 LilyPond、PyMuPDF 等工具。

**限制**

- 向量 PDF 流程只支援「每個系統兩行譜」的鋼琴譜。
- 8va / 8vb 記號範圍內的音需要手動調整八度（程式會提出警告）。
- 截圖如果被浮水印擋住，部分小節可能需要推斷，Claude 會在回覆中列出。
