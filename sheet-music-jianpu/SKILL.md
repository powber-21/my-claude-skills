---
name: "sheet-music-jianpu"
description: "Use when the user wants a piano score cleaned up into a new PDF or annotated with 簡譜 (numbered notation) for both hands, from screenshots/images or an existing MuseScore PDF."
---

# 鋼琴譜整理與簡譜標註

回覆一律用繁體中文。使用者要求：音和寫法（符槓分組、連結線、升降記號）都不能錯。

## 使用者偏好（固定標準）
- 簡譜以 1 = C 標示，中央 C 為不加點的 1；上方加點高八度、下方加點低八度（可兩點）。原曲有調號（不是 C 大調）時，先問使用者要「1 = C」還是「首調」（例如 G 大調 1 = G）。
- 左右手都要標：右手數字放在高音譜下方（兩譜之間），左手數字放在低音譜下方。
- 和弦數字上下堆疊，最高音在最上面。
- 升降記號寫在數字前（♯4、♭7），同小節每個升降音都標出來。
- 被延音線連過去的音不重複標數字。
- 標題下方**不要**加「1 = C」或任何標法說明文字；不要保留原圖上的上傳者／水印名字（例如右上角人名），除非使用者要求。
- 有歌名就放標題；沒有就問。

## 0. 先判斷來源（決定走哪個流程）
- **MuseScore 等軟體匯出的向量 PDF** → 走「情況 B」，音高是從檔案座標算出來的，最準。
  判斷方法：`python3 -I -c "import pymupdf,sys; p=pymupdf.open(sys.argv[1]); print(sum(1 for pg in p for b in pg.get_text('rawdict')['blocks'] for l in b.get('lines',[]) for s in l['spans'] for c in s['chars'] if c['c']=='\ue0a4'))" 檔案.pdf`
  數字 > 0（有 SMuFL 黑色符頭字元）就是向量譜。字型名稱通常是 Leland / Bravura / Emmentaler。
- **截圖、照片、掃描 PDF（只有圖片）** → 走「情況 A」：重新打譜（LilyPond），再加簡譜。
- 使用者如果手上有 MuseScore 檔或它匯出的 PDF，可以建議他提供那個版本，結果最可靠。

## 1. 環境準備（每個新工作階段先做一次）
```bash
sudo apt-get update >/dev/null 2>&1; sudo apt-get install -y lilypond fonts-dejavu-core fonts-freefont-ttf poppler-utils >/dev/null 2>&1
pip install --break-system-packages -q pymupdf numpy scipy pillow
mkdir -p ~/sheet-tools
```
然後把下面「工具程式」裡的每個檔案**原封不動**寫進 `~/sheet-tools/`（用 Write 工具，檔名照標題）。這些程式都已經用實際譜例測試過，不要重寫或「改良」；真的遇到程式處理不了的情況，再在副本上修改，並在回覆裡說明改了什麼。

## 2. 情況 B：向量 PDF（保留原排版，只加數字）
1. 讀取檔案：使用者給的是電腦上的路徑時，先 `device_request_folder_access` 取得該資料夾權限，再 `device_stage_files` 讀進來。
2. 執行：
   ```bash
   python3 -I ~/sheet-tools/vector_pdf_jianpu.py 原檔.pdf 輸出.pdf --report notes.txt
   ```
   預設 1 = C。原曲不是 C 大調（有調號）時，先問使用者要「1 = C」還是「首調」（例如 G 大調 1 = G，用 `--tonic G`、`--tonic Bb`）。
3. **逐條處理 WARNING**：
   - `ottava`：有 8va/8vb 記號，記號範圍內的音要手動改八度，告訴使用者。
   - `ambiguous staff` / `cannot decide staff`：去看那個音實際屬於哪一手。
   - `touches both staves`：通常是跨兩行譜的符槓，或終止線，放大檢查輸出有沒有被切壞。
   - `no clean cut`：該處符號會被切到，一定要放大檢查。
   - `odd number of staves`：不是兩行一組的鋼琴譜，這個程式不適用，要另外處理。
4. **核對音高**：`notes.txt` 每小節列出左右手每個音（例如 `Bb3=b7,`，逗號代表下加點、撇號代表上加點、`(tie)` 代表被延音線連到、不標數字）。把原檔用 `pdftoppm -r 150` 轉成圖，每一行譜抽查幾個小節，對照 notes.txt 是否一致，特別是升降記號、兩譜之間加線上的音、和弦。
5. **核對版面**：`pdftoppm -r 110` 看整頁，再用 `-r 300 -x -y -W -H` 放大每一行兩譜之間的區域，確認：沒有殘留的小碎片、符槓／延音線／奏法記號沒有被切斷或跑到錯的那一手、小節線在數字帶中間是連續的、大括號完整、最後的終止線完整。
6. 存檔：存回使用者原本的資料夾，檔名加「_簡譜」（例如 `Shop_Theme_簡譜.pdf`），原檔不動；用 `device_commit_files`（stagedPath 要放在 /mnt/user-data/outputs/ 下）。沒有資料夾時用 SendUserFile 傳回。

已知限制（遇到要告訴使用者）：只支援「每個系統兩行譜」的鋼琴譜；8va 需手動；第 2 頁以後原檔頁首頁尾（頁碼等）不保留；圓滑線不影響標註（只有同音高的延音線才會跳過標數字）。

## 3. 情況 A：截圖／圖片（重新打譜）
1. **整理截圖**：按順序列出每張圖、每一行譜（system）的 y 範圍；截圖之間重複的小節只留一次。把每一行的 `[圖片路徑, y0, y1]` 記進 `crops.json`（之後比對用）。
2. **逐行辨識**：每一行先跑
   ```bash
   python3 -I ~/sheet-tools/staff_grid.py 圖.png /tmp/grid.png X0 Y0 X1 Y1 --scale 2 --clefs GF
   ```
   它會找出五條線並畫上音名格線（線上的音名靠左、間裡的音名縮排）；用 Read 看 grid 圖，對照格線讀出每個音。找不到線時用 `--lines 上行第一線y,下行第一線y --sp 線距` 指定。被浮水印擋住的地方：再放大＋提高對比（PIL ImageOps.autocontrast）看殘留筆畫，並用前後重複的樂句交叉確認；確實無法確定時，在回覆中列出是哪幾小節、怎麼推斷的。
3. **寫 score.ly**：從 `score_template.ly` 複製，填標題、拍號、速度、調號。記譜規則：
   - 一律用**絕對音高**（c' = 中央 C）。每小節一行並加 `% 小節號` 註解；**原譜每一行結尾加 `\break`**（比對時才能一行對一行）。
   - 臨時記號照實際音寫（fis、bes），同小節後面同音也寫 fis。
   - **符槓分組要和原譜一致**：自動分組不同時用 `[ ]` 指定，例如「八分休止＋單獨一個八分＋兩個連在一起的八分」寫 `r8 e'8 f'[ g']`。
   - 延音線 `~`、整小節休止 `R1`、附點、十六分音符照原譜。
   - 同一手有兩個節奏不同的聲部：主聲部留在原本的音符序列，第二聲部寫成 `<< { \voiceOne 主聲部 } \new Voice { \voiceTwo 第二聲部 } >> \oneVoice`；第二聲部每個音的數字用 `_` 加 `python3 -I ~/sheet-tools/ly_jianpu.py --one "f'"` 印出的 markup 直接掛在音符下。兩聲部節奏相同時直接寫成和弦 `<f' d''>`。
4. **產生簡譜並排版**：
   ```bash
   python3 -I ~/sheet-tools/ly_jianpu.py score.ly      # 產生 jp.ily（調不是 C 時視使用者決定加 --tonic）
   lilypond -dno-point-and-click score.ly 2>&1 | grep -iE "warn|error"
   ```
   有任何 warning（特別是 barcheck 小節拍數錯誤）都要修正。
5. **逐行比對**（必做）：
   ```bash
   python3 -I ~/sheet-tools/compare_systems.py score.pdf crops.json 比對.pdf
   ```
   把比對 PDF 每一頁轉圖看過：上面原圖、紅線下新譜，逐行核對左右手的音高、節奏、符槓分組、延音線、升降記號、休止符。發現錯誤就改 score.ly 再重跑。可以把比對 PDF 一起給使用者。
6. **最終版面**：核對完成後，如果十六分音符段的數字擠在一起，可以拿掉 `\break` 讓 LilyPond 自動換行（音符不變），再重新排版一次並檢查。

## 4. 回覆使用者
- 一律用繁體中文。
- 說明：檔名、存在哪裡、有推斷或不確定的小節、程式提出的警告怎麼處理的。不要長篇描述流程。

## 5. 工具程式（寫入 ~/sheet-tools/，內容不要改）

### vector_pdf_jianpu.py
```python
#!/usr/bin/env python3
"""
Add 簡譜 (numbered notation) to a piano score PDF exported by MuseScore (vector PDF, Leland/Bravura SMuFL font).

usage:  python3 -I vector_pdf_jianpu.py IN.pdf OUT.pdf [--tonic C] [--report notes.txt]

* Reads every notehead / staff line / ledger line / accidental / tie directly from the PDF geometry,
  computes the exact pitch (no image recognition), and writes numbers:
    - right hand (upper staff of each system) in a band opened between the two staves
    - left hand (lower staff) below the bass staff
  Chords are stacked, highest note on top. Notes reached by a tie are not labelled.
  Octave dots: middle C (C4) = plain 1, dots above = higher octaves, dots below = lower octaves.
* The original engraving is kept: each system is split along a stepped path that never cuts a symbol,
  the bass staff is moved down, barlines are reconnected and the brace is redrawn.
* --tonic X : which pitch is "1" (default C).  Octave dots are counted from the tonic in octave 4.
* --report  : writes a per-measure text listing (pitch names + jianpu) to verify against the score.

Requirements: pip install pymupdf numpy scipy ; a font with digits (TeX Gyre Termes / FreeSerif / DejaVu Serif)
and a font with ♯ ♭ (DejaVu Sans / FreeSerif / Noto). Install with: apt-get install -y fonts-dejavu-core fonts-freefont-ttf
Prints WARNING lines for anything it could not handle automatically - read them.
"""
import sys, json, argparse, subprocess, collections
import pymupdf as fitz
import numpy as np
from scipy import ndimage

ap = argparse.ArgumentParser()
ap.add_argument('src'); ap.add_argument('out')
ap.add_argument('--tonic', default='C')
ap.add_argument('--report', default=None)
args = ap.parse_args()

def warn(*a): print('WARNING:', *a)

# ------------------------------------------------------------------ fonts
def find_font(cands, need_char=None):
    for path in cands:
        try:
            f = fitz.Font(fontfile=path)
            if need_char is None or f.has_glyph(ord(need_char)):
                return f
        except Exception:
            pass
    q = ':charset=%x' % ord(need_char) if need_char else ''
    try:
        out = subprocess.run(['fc-list', q, 'file'], capture_output=True, text=True).stdout.split('\n')
        for line in out:
            p = line.split(':')[0].strip()
            if p.endswith(('.ttf', '.otf')):
                f = fitz.Font(fontfile=p)
                if need_char is None or f.has_glyph(ord(need_char)): return f
    except Exception:
        pass
    return None

fontN = find_font(['/usr/share/texmf/fonts/opentype/public/tex-gyre/texgyretermes-regular.otf',
                   '/usr/share/fonts/opentype/tex-gyre/texgyretermes-regular.otf',
                   '/usr/share/fonts/truetype/freefont/FreeSerif.ttf',
                   '/usr/share/fonts/truetype/dejavu/DejaVuSerif.ttf'], '1') or fitz.Font('tiro')
fontS = find_font(['/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf',
                   '/usr/share/fonts/truetype/freefont/FreeSerif.ttf'], '♯')
if fontS is None: sys.exit('No font with ♯ found: apt-get install -y fonts-dejavu-core')

# ------------------------------------------------------------------ SMuFL code points
HEADS = {0xE0A4, 0xE0A3, 0xE0A2, 0xE0A0, 0xE0A1, 0xE0A5, 0xE0A6, 0xE0A7, 0xE0FA, 0xE0FB}   # black, half, whole, breve...
ACC = {0xE260: -1, 0xE261: 0, 0xE262: 1, 0xE263: 2, 0xE264: -2}    # flat natural sharp double-sharp double-flat
# clef -> diatonic index of the bottom staff line (C0 = 0, so C4 = 28, E4 = 30, G2 = 18)
CLEFS = {0xE050: 30, 0xE07A: 30, 0xE052: 23, 0xE053: 37, 0xE062: 18, 0xE07C: 18, 0xE064: 11, 0xE05C: 24, 0xE07B: 24}
BRACE = 0xE000
ART_ABOVE = {0xE4A0, 0xE4A2, 0xE4A4, 0xE4A6, 0xE4A8, 0xE4AC, 0xE4C0}   # placed above a note -> belongs to note below
ART_BELOW = {0xE4A1, 0xE4A3, 0xE4A5, 0xE4A7, 0xE4A9, 0xE4AD, 0xE4C1}
OTTAVA = {0xE510, 0xE511, 0xE512, 0xE513, 0xE514, 0xE515, 0xE516, 0xE517, 0xE518, 0xE519}

LET = 'CDEFGAB'
TONIC = LET.index(args.tonic[0].upper())
TONIC_ALT = 1 if args.tonic[1:] in ('#', 'is', '♯') else -1 if args.tonic[1:] in ('b', 'es', '♭') else 0
MAJOR = [0, 2, 4, 5, 7, 9, 11]

src = fitz.open(args.src)

# ================================================================== analysis per page
def analyse_page(pno):
    pg = src[pno]
    W_, H_ = pg.rect.width, pg.rect.height
    drawings = pg.get_drawings()
    # ---- staff lines: horizontal lines whose total length on that y is long
    ys = collections.defaultdict(list)
    for d in drawings:
        for it in d['items']:
            if it[0] == 'l' and abs(it[1].y - it[2].y) < 0.01 and abs(it[1].x - it[2].x) > 20:
                ys[round(it[1].y, 2)].append((min(it[1].x, it[2].x), max(it[1].x, it[2].x)))
            if it[0] == 're' and it[1].height < 1.2 and it[1].width > 20:
                ys[round((it[1].y0 + it[1].y1) / 2, 2)].append((it[1].x0, it[1].x1))
    ylist = sorted(y for y in ys if sum(b - a for a, b in ys[y]) > W_ * 0.35)
    staves = []
    i = 0
    while i + 4 < len(ylist):
        g = ylist[i:i + 5]; gaps = np.diff(g)
        if gaps.max() - gaps.min() < 0.3 and gaps.mean() < 15:
            segs = sorted(ys[g[0]]); x0 = min(a for a, b in segs); x1 = max(b for a, b in segs)
            staves.append(dict(lines=list(g), sp=float(gaps.mean()), x0=x0, x1=x1)); i += 5
        else:
            i += 1
    if not staves: return None
    if len(staves) % 2: sys.exit('page %d: odd number of staves (%d) - not a two-staff piano score; handle manually' % (pno + 1, len(staves)))
    nsys = len(staves) // 2
    # ---- glyphs
    G = []
    for b in pg.get_text('rawdict')['blocks']:
        for l in b.get('lines', []):
            for s in l['spans']:
                for c in s['chars']:
                    u = ord(c['c'])
                    if 0xE000 <= u <= 0xF8FF:
                        bb = c['bbox']; G.append(dict(u=u, x0=bb[0], x1=bb[2], y0=bb[1], y1=bb[3], ox=c['origin'][0], oy=c['origin'][1], font=s['font'], size=s['size']))
    if any(g['u'] in OTTAVA for g in G): warn('page %d: ottava (8va/8vb) sign found - affected notes must be shifted by an octave by hand' % (pno + 1))
    # ---- ledger lines (short horizontal lines)
    LED = []
    for d in drawings:
        for it in d['items']:
            if it[0] == 'l' and abs(it[1].y - it[2].y) < 0.01 and 4 < abs(it[1].x - it[2].x) < 16:
                LED.append(((it[1].x + it[2].x) / 2, it[1].y))
            if it[0] == 're' and it[1].height < 1.2 and 4 < it[1].width < 16:
                LED.append(((it[1].x0 + it[1].x1) / 2, (it[1].y0 + it[1].y1) / 2))
    # ---- vertical lines (barlines, stems)
    VL = []
    for d in drawings:
        for it in d['items']:
            if it[0] == 'l' and abs(it[1].x - it[2].x) < 0.01 and abs(it[1].y - it[2].y) > 3:
                VL.append((it[1].x, min(it[1].y, it[2].y), max(it[1].y, it[2].y), d.get('width') or 0.6))
        r = d['rect']
        if d.get('fill') is not None and r.width < 4.5 and r.height > 10 and len(d['items']) <= 2:
            VL.append(((r.x0 + r.x1) / 2, r.y0, r.y1, r.width))
    def dedupe(xs, tol=1.2):
        out = []
        for x in sorted(xs):
            if not out or x - out[-1] > tol: out.append(x)
        return out
    for s_i, s in enumerate(staves):
        # MuseScore draws staff lines one measure at a time: segment ends = barlines
        segs = sorted(ys[s['lines'][0]])
        bounds = dedupe([a for a, b in segs] + [b for a, b in segs])
        if len(segs) < 2:
            # fallback: vertical lines that run through the gap between the two staves of the system
            T_, B_ = staves[s_i - s_i % 2], staves[s_i - s_i % 2 + 1]
            bounds = dedupe([x for x, a, b, w in VL if a <= T_['lines'][4] + 0.5 and b >= B_['lines'][0] - 0.5] + [s['x0'], s['x1']])
        s['bars'] = bounds
    # ---- clefs (incl. mid-staff clef changes) and key signatures per staff
    def staff_by_y(y):
        return min(range(len(staves)), key=lambda i: abs(y - (staves[i]['lines'][0] + staves[i]['lines'][4]) / 2))
    for s in staves: s['clefs'] = []
    for g in G:
        if g['u'] in CLEFS:
            si = staff_by_y(g['oy']); staves[si]['clefs'].append((g['x0'], CLEFS[g['u']]))
    for i, s in enumerate(staves):
        s['clefs'].sort()
        if not s['clefs']:
            warn('page %d staff %d: no clef glyph found, assuming %s' % (pno + 1, i, 'treble' if i % 2 == 0 else 'bass'))
            s['clefs'] = [(0, 30 if i % 2 == 0 else 18)]
        if len(s['clefs']) > 1: print('note: page %d staff %d has a clef change at x=%s' % (pno + 1, i, [round(c[0]) for c in s['clefs'][1:]]))
    # ---- noteheads -> staff (gap notes decided by which ledger lines exist)
    def need(si, y):
        s = staves[si]; sp = s['sp']; top = s['lines'][0]; bot = s['lines'][4]
        if top - sp * 0.75 <= y <= bot + sp * 0.75: return []
        out = []; k = 1
        if y < top:
            while top - k * sp >= y - 0.6: out.append(top - k * sp); k += 1
        else:
            while bot + k * sp <= y + 0.6: out.append(bot + k * sp); k += 1
        return out
    def staff_of(x, y):
        near = staff_by_y(y); sysi = near - near % 2
        good = []
        for si in (sysi, sysi + 1):
            n = need(si, y)
            if all(any(abs(lx - x) < 8 and abs(ly - yy) < 0.8 for lx, ly in LED) for yy in n):
                good.append((len(n), si))
        if not good:
            warn('page %d: cannot decide staff for note at x=%.1f y=%.1f, using nearest' % (pno + 1, x, y)); return near
        good.sort()
        if len(good) > 1 and good[0][0] == good[1][0] and good[0][0] > 0:
            warn('page %d: ambiguous staff for note at x=%.1f y=%.1f' % (pno + 1, x, y))
        return good[0][1]
    heads = [g for g in G if g['u'] in HEADS]
    notes = []
    for h in heads:
        x = (h['x0'] + h['x1']) / 2; y = h['oy']
        si = staff_of(x, y); s = staves[si]
        base = [c for c in s['clefs'] if c[0] < x][-1][1] if any(c[0] < x for c in s['clefs']) else s['clefs'][0][1]
        step = round((s['lines'][4] - y) / (s['sp'] / 2))
        if abs((s['lines'][4] - y) / (s['sp'] / 2) - step) > 0.3:
            warn('page %d: notehead at x=%.1f y=%.1f is between positions' % (pno + 1, x, y))
        di = base + step
        meas = max(0, sum(1 for b in s['bars'] if b < x) - 1)
        notes.append(dict(si=si, x=x, x0=h['x0'], x1=h['x1'], y=y, di=di, meas=meas, acc=None, tied=False, small=h['size'] < 15))
    # ---- accidentals: attached to a notehead on their right, otherwise key signature
    keyev = collections.defaultdict(list)    # staff -> [(x, {letter: alt})]
    unattached = []
    for g in G:
        if g['u'] not in ACC: continue
        cand = [n for n in notes if abs(n['y'] - g['oy']) < 1.3 and 0 < n['x0'] - g['x1'] < 16]
        if cand:
            n = min(cand, key=lambda n: n['x0'] - g['x1'])
            if n['acc'] is None: n['acc'] = ACC[g['u']]
        else:
            unattached.append(g)
    unattached.sort(key=lambda g: g['x0'])
    clusters = []
    for g in unattached:
        si = staff_by_y(g['oy'])
        if clusters and clusters[-1][0] == si and g['x0'] - clusters[-1][2] < 9: clusters[-1][1].append(g); clusters[-1][2] = g['x1']
        else: clusters.append([si, [g], g['x1']])
    for si, gs, _ in clusters:
        s = staves[si]; km = {}
        base = [c for c in s['clefs'] if c[0] < gs[0]['x0']]
        base = base[-1][1] if base else s['clefs'][0][1]
        for g in gs:
            step = round((s['lines'][4] - g['oy']) / (s['sp'] / 2)); km[(base + step) % 7] = ACC[g['u']]
        keyev[si].append((gs[0]['x0'], km))
    for si, s in enumerate(staves):
        s['keys'] = sorted(keyev.get(si, []), key=lambda t: t[0])
    # ---- ties (curves). Slurs (different pitch) are ignored.
    curves = []
    for d in drawings:
        if any(it[0] == 'c' for it in d['items']):
            r = d['rect']
            if r.width > 3 and r.height < 12: curves.append((r.x0, r.y0, r.x1, r.y1))
    for (x0, y0, x1, y1) in curves:
        cy = (y0 + y1) / 2
        end = [n for n in notes if -3 < n['x0'] - x1 < 9 and abs(n['y'] - cy) < 9]
        sta = [n for n in notes if -9 < x0 - n['x1'] < 3 and abs(n['y'] - cy) < 9]
        pair = None
        for e in end:
            for s_ in sta:
                if e['di'] == s_['di'] and e['si'] == s_['si'] and s_['x'] < e['x']:
                    if pair is None or abs(e['y'] - cy) + abs(s_['y'] - cy) < pair[2]: pair = (s_, e, abs(e['y'] - cy) + abs(s_['y'] - cy))
        if pair:
            pair[1]['tied'] = True; pair[1]['tiesrc'] = pair[0]
        elif end and not sta:
            # tie continuing from previous system: curve starts near the staff start
            e = min(end, key=lambda n: abs(n['y'] - cy))
            if x0 < staves[e['si']]['x0'] + 30 and e['x'] - x1 < 9:
                firstx = min(n['x'] for n in notes if n['si'] == e['si'])
                if e['x'] - firstx < 25: e['tied'] = True; e['tiedprev'] = True
    # ---- effective alteration: key signature + accidental carry within the measure (same staff, same octave)
    for si, s in enumerate(staves):
        ns = sorted([n for n in notes if n['si'] == si], key=lambda n: n['x'])
        cur = {}; curm = -1
        for n in ns:
            if n['meas'] != curm: cur = {}; curm = n['meas']
            km = {}
            for kx, kmap in s['keys']:
                if kx < n['x']: km = kmap if kmap else {}
            if n['acc'] is not None: cur[n['di']] = n['acc']
            n['alt'] = cur.get(n['di'], km.get(n['di'] % 7, 0))
        for n in ns:
            if n.get('tiesrc') is not None: n['alt'] = n['tiesrc']['alt']
    return dict(pg=pg, W=W_, H=H_, staves=staves, notes=notes, glyphs=G, drawings=drawings, nsys=nsys, VL=VL)

pages = [analyse_page(i) for i in range(len(src))]
pages = [p for p in pages if p]
if not pages: sys.exit('no staves found - is this a vector PDF? (image PDFs need the screenshot workflow)')

# ================================================================== jianpu label
def jianpu(n):
    """returns (digit, alteration relative to the major scale of the tonic, octave dots: + above / - below)"""
    di, alt = n['di'], n['alt']
    letter, octave = di % 7, di // 7
    actual = octave * 12 + MAJOR[letter] + alt
    deg = (letter - TONIC) % 7
    oct_rel = (di - (4 * 7 + TONIC)) // 7                      # tonic of octave 4 = plain digit
    expected = (4 + oct_rel) * 12 + MAJOR[TONIC] + TONIC_ALT + MAJOR[deg]
    return str(deg + 1), actual - expected, oct_rel

# ================================================================== layout per page
FS = 8.2; CELL = 10.6; PAD = 4.0; GAP_SYS = 14
out = fitz.open()

def draw_label(pg, x, ytop, num, alt, octv):
    w = fontN.text_length(num, FS); cap = FS * 0.66
    base = ytop + (CELL + cap) / 2
    tw = fitz.TextWriter(pg.rect)
    tw.append((x - w / 2, base), num, font=fontN, fontsize=FS)
    if alt:
        sym = {1: '♯', -1: '♭', 2: '\U0001D12A', -2: '\U0001D12B', 0: '♮'}.get(alt, '?')
        if not fontS.has_glyph(ord(sym[0])): sym = {2: '♯♯', -2: '♭♭'}.get(alt, sym)
        aw = fontS.text_length(sym, FS * 0.62)
        tw.append((x - w / 2 - aw - 0.15, base - FS * 0.28), sym, font=fontS, fontsize=FS * 0.62)
    tw.write_text(pg)
    for i in range(abs(octv)):
        cy = base - cap - 1.55 - i * 1.75 if octv > 0 else base + 1.55 + i * 1.75
        pg.draw_circle(fitz.Point(x, cy), 0.62, color=None, fill=(0, 0, 0))

def draw_brace(pg, x0, x1, y0, y1):
    h = y1 - y0; w = max(x1 - x0, 4.0); xm = x0; m = (y0 + y1) / 2
    p = pg.new_shape()
    p.draw_bezier((xm + w * 0.95, y0), (xm - w * 0.15, y0 + h * 0.08), (xm + w * 0.55, m - h * 0.12), (xm - w * 0.1, m))
    p.draw_bezier((xm - w * 0.1, m), (xm + w * 0.55, m + h * 0.12), (xm - w * 0.15, y1 - h * 0.08), (xm + w * 0.95, y1))
    p.draw_bezier((xm + w * 0.95, y1), (xm + w * 0.25, y1 - h * 0.09), (xm + w * 1.15, m + h * 0.1), (xm - w * 0.1, m))
    p.draw_bezier((xm - w * 0.1, m), (xm + w * 1.15, m - h * 0.1), (xm + w * 0.25, y0 + h * 0.09), (xm + w * 0.95, y0))
    p.finish(color=None, fill=(0, 0, 0), closePath=True); p.commit()

opage = None; cursor = 0; report = []; mcount = 0
for P_i, P in enumerate(pages):
    pg, st, notes, G, nsys = P['pg'], P['staves'], P['notes'], P['glyphs'], P['nsys']
    W_, H_ = P['W'], P['H']
    Z = 6.0
    pix = pg.get_pixmap(matrix=fitz.Matrix(Z, Z), colorspace=fitz.csGRAY)
    arr = np.frombuffer(pix.samples, dtype=np.uint8).reshape(pix.height, pix.width)
    ink = arr < 248; ink0 = ink.copy()
    HP, WP = ink.shape
    # mask staff lines (keep pixels where something crosses the line)
    for s in st:
        for y in s['lines']:
            r0, r1 = int((y - 0.45) * Z), int((y + 0.45) * Z) + 1
            c0, c1 = max(int(s['x0'] * Z) - 2, 0), min(int(s['x1'] * Z) + 3, WP)
            keep = ink0[max(r0 - 2, 0), c0:c1] | ink0[min(r1 + 1, HP - 1), c0:c1]
            for rr in range(r0, r1): ink[rr, c0:c1] &= keep
    # braces / system start: everything left of the first barline of each system
    braces = {}
    for k in range(nsys):
        T, B = st[2 * k], st[2 * k + 1]
        bg = [g for g in G if g['u'] == BRACE and g['x1'] <= T['x0'] + 2 and T['lines'][0] - 30 < (g['y0'] + g['y1']) / 2 < B['lines'][4] + 30]
        xl = min(T['x0'], B['x0']) - 0.6
        braces[k] = (min(g['x0'] for g in bg), max(g['x1'] for g in bg)) if bg else (xl - 6.5, xl - 1.5)
        ink[int((T['lines'][0] - 25) * Z):int((B['lines'][4] + 25) * Z), :int((xl + 1.0) * Z)] = False
    # mask barlines (spanning)
    for s in st:
        top, bot = s['lines'][0], s['lines'][4]
        for x, a, b, w in P['VL']:
            if any(abs(x - bx) < 4.5 for bx in s['bars']) and b - a > s['sp'] * 3 and a <= s['lines'][4] and b >= s['lines'][0] and \
               (any(abs(x - bx) < 0.8 for bx in s['bars']) or b - a > s['sp'] * 8):
                ww = w / 2 + 0.35
                ink[max(int(a * Z) - 1, 0):int(b * Z) + 2, max(int((x - ww) * Z), 0):int((x + ww) * Z) + 1] = False
    lab, nl = ndimage.label(ink, structure=np.ones((3, 3)))
    sl = ndimage.find_objects(lab)
    marks = []
    for g in G:
        if g['font'].startswith('LelandText') or 0xE520 <= g['u'] <= 0xE54F:   # dynamics -> upper staff
            marks.append(((g['x0'] + g['x1']) / 2, g['oy'] - 2, 'T'))
        elif g['u'] in ART_ABOVE: marks.append(((g['x0'] + g['x1']) / 2, g['oy'], 'below'))
        elif g['u'] in ART_BELOW: marks.append(((g['x0'] + g['x1']) / 2, g['oy'], 'above'))
    systems = []
    for k in range(nsys):
        T, B = st[2 * k], st[2 * k + 1]
        tbot, btop = T['lines'][4], B['lines'][0]
        tb = np.full(WP, tbot * Z); bt = np.full(WP, btop * Z)
        gy0, gy1 = int((tbot - 1) * Z), int((btop + 1) * Z)
        ids = np.unique(lab[gy0:gy1, :]); ids = ids[ids > 0]
        sides = {}; loose = []
        for i in ids:
            ys_, xs_ = sl[i - 1]
            top_, bot_ = ys_.start / Z, ys_.stop / Z
            t = top_ <= T['lines'][4] + 0.3 and bot_ >= T['lines'][0] - 0.3
            b = top_ <= B['lines'][4] + 0.3 and bot_ >= B['lines'][0] - 0.3
            if t and b:
                warn('page %d system %d: a symbol at x=%.1f touches both staves (cross-staff beam?) - it is left uncut, check the result' % (P_i + 1, k + 1, xs_.start / Z)); continue
            if t or b: sides[i] = t; continue
            hit = [n for n in notes if n['si'] in (2 * k, 2 * k + 1) and 0 <= int(n['y'] * Z) < HP and lab[int(n['y'] * Z), int(n['x'] * Z)] == i]
            mh = [w for (mx, my, w) in marks if ys_.start / Z - 1.5 <= my <= ys_.stop / Z + 1.5 and xs_.start / Z - 1 <= mx <= xs_.stop / Z + 1]
            if hit: sides[i] = hit[0]['si'] == 2 * k
            elif mh: sides[i] = mh[0] in ('T', 'above')
            else: loose.append(i)
        for i in list(loose):          # ledger lines -> staff of the nearest notehead
            ys_, xs_ = sl[i - 1]
            h_, w_ = (ys_.stop - ys_.start) / Z, (xs_.stop - xs_.start) / Z
            if h_ < 1.6 and 4 < w_ < 16:
                cx = (xs_.start + xs_.stop) / 2 / Z; cy = (ys_.start + ys_.stop) / 2 / Z
                cand = [n for n in notes if n['si'] in (2 * k, 2 * k + 1) and abs(n['x'] - cx) < 7]
                if cand:
                    n = min(cand, key=lambda n: abs(n['y'] - cy)); sides[i] = n['si'] == 2 * k; loose.remove(i)
        for i in loose:                # anything else -> side of the nearest classified symbol
            ys_, xs_ = sl[i - 1]; best = None
            for j, sd in sides.items():
                yj, xj = sl[j - 1]
                dx_ = max(xj.start - xs_.stop, xs_.start - xj.stop, 0); dy_ = max(yj.start - ys_.stop, ys_.start - yj.stop, 0)
                dd = (dx_ ** 2 + dy_ ** 2) ** 0.5
                if best is None or dd < best[0]: best = (dd, sd)
            sides[i] = best[1] if best else abs((ys_.start + ys_.stop) / 2 / Z - tbot) < abs((ys_.start + ys_.stop) / 2 / Z - btop)
        for i, t in sides.items():
            ys_, xs_ = sl[i - 1]
            sub = lab[ys_, xs_] == i
            for j in range(sub.shape[1]):
                w = np.where(sub[:, j])[0]
                if not len(w): continue
                c = xs_.start + j
                if t: tb[c] = max(tb[c], ys_.start + w.max() + 1)
                else: bt[c] = min(bt[c], ys_.start + w.min())
        tb = ndimage.maximum_filter1d(tb, 5) / Z + 0.6
        bt = ndimage.minimum_filter1d(bt, 5) / Z - 0.6
        bad = np.where(tb >= bt)[0]
        if len(bad):
            warn('page %d system %d: no clean cut at x=%s - symbols there will be clipped; inspect' % (P_i + 1, k + 1, sorted(set(np.round(bad / Z)))[:10]))
            for c in bad: tb[c] = bt[c] = (tb[c] + bt[c]) / 2
        strips = []; lo, hi, x0 = -1e9, 1e9, 0.0
        for c in range(WP):
            nlo, nhi = max(lo, tb[c]), min(hi, bt[c])
            if nlo > nhi: strips.append((x0, c / Z, (lo + hi) / 2)); x0 = c / Z; nlo, nhi = tb[c], bt[c]
            lo, hi = nlo, nhi
        strips.append((x0, W_, (lo + hi) / 2))
        systems.append(dict(strips=strips, maxtb=float(tb.max()), minbt=float(bt.min())))

    def free_interval(y0, y1):
        y0 = max(y0, 0); y1 = min(y1, H_)
        rows = ink[int(y0 * Z):int(y1 * Z), :].any(axis=1)
        outv = []; s_ = None
        for i, r in enumerate(rows):
            if not r and s_ is None: s_ = i
            if r and s_ is not None: outv.append((y0 + s_ / Z, y0 + i / Z)); s_ = None
        if s_ is not None: outv.append((y0 + s_ / Z, y1))
        if not outv: return (y1, y1)
        return max(outv, key=lambda t: t[1] - t[0])
    tops, bots = [], []
    for k in range(nsys):
        if k == 0:
            a, b = free_interval(st[0]['lines'][0] - 90, st[0]['lines'][0] - 1); tops.append(b - 1)
        else:
            a, b = free_interval(st[2 * k - 1]['lines'][4] + 1, st[2 * k]['lines'][0] - 1); bots.append(a + 1); tops.append(b - 1)
    a, b = free_interval(st[-1]['lines'][4] + 1, H_ - 1); bots.append(a + 1)

    # ---- labels grouped into chords
    G_ = collections.defaultdict(list)
    for n in sorted(notes, key=lambda n: n['x']):
        if n['tied']: continue
        g = next((g for g in G_[n['si']] if abs(g['x'] - n['x']) < 1.6), None)
        if g is None: g = dict(x=n['x'], ns=[]); G_[n['si']].append(g)
        g['ns'].append(n)
    for si in G_:
        for g in G_[si]: g['ns'].sort(key=lambda n: -(n['di'] * 3 + n['alt']))

    # ---- report
    for k in range(nsys):
        for m in range(len(st[2 * k]['bars']) - 1):
            mcount += 1
            for hand, si in (('RH', 2 * k), ('LH', 2 * k + 1)):
                ns = sorted([n for n in notes if n['si'] == si and n['meas'] == m], key=lambda n: (round(n['x']), -n['di']))
                items = []
                for n in ns:
                    nm = LET[n['di'] % 7] + {1: '#', -1: 'b', 2: '##', -2: 'bb'}.get(n['alt'], '') + str(n['di'] // 7)
                    num, a, o = jianpu(n)
                    jp = {1: '#', -1: 'b', 2: '##', -2: 'bb'}.get(a, '') + num + ("'" * o if o > 0 else ',' * -o)
                    items.append('%s=%s%s' % (nm, jp, '(tie)' if n['tied'] else ''))
                report.append('m%-3d %s  %s' % (mcount, hand, ' '.join(items)))

    # ---- compose output pages
    if opage is None:
        opage = out.new_page(width=W_, height=H_)
        hb = tops[0]
        opage.show_pdf_page(fitz.Rect(0, 0, W_, hb), src, pg.number, clip=fitz.Rect(0, 0, W_, hb))
        cursor = hb
    for k, S in enumerate(systems):
        T, B = st[2 * k], st[2 * k + 1]
        tbot, btop = T['lines'][4], B['lines'][0]
        rh_rows = max([len(g['ns']) for g in G_.get(2 * k, [])] or [1])
        lh_rows = max([len(g['ns']) for g in G_.get(2 * k + 1, [])] or [1])
        delta = (S['maxtb'] - S['minbt']) + rh_rows * CELL + 2 * PAD
        top, bot = tops[k], bots[k]
        sys_h = (bot - top) + delta + lh_rows * CELL + PAD
        if cursor + sys_h > H_ - 36:
            opage = out.new_page(width=W_, height=H_); cursor = 36
        off = cursor - top
        bx0, bx1 = braces[k]
        xl = bx1 + 0.4
        for (xa, xb, ys_) in S['strips']:
            xa2, xb2 = max(xa, xl) - 0.15, xb + 0.15
            if xb2 <= xl: continue
            opage.show_pdf_page(fitz.Rect(xa2, top + off, xb2, ys_ + off), src, pg.number, clip=fitz.Rect(xa2, top, xb2, ys_))
            opage.show_pdf_page(fitz.Rect(xa2, ys_ + off + delta, xb2, bot + off + delta), src, pg.number, clip=fitz.Rect(xa2, ys_, xb2, bot))
        # reconnect every vertical line that crosses the cut between the staves (barlines, system start line)
        for x, a, b, w in P['VL']:
            if a <= tbot + 1 and b >= btop - 1 and a >= T['lines'][0] - 2 and b <= B['lines'][4] + 2 and x >= xl - 0.5:
                ycut = next((y for xa, xb, y in S['strips'] if xa <= x < xb), S['strips'][-1][2])
                opage.draw_rect(fitz.Rect(x - w / 2, ycut + off - 0.3, x + w / 2, ycut + off + delta + 0.3), color=None, fill=(0, 0, 0), width=0)
        draw_brace(opage, bx0, bx1, T['lines'][0] + off, B['lines'][4] + off + delta)
        row_top = S['maxtb'] + off + PAD
        for g in G_.get(2 * k, []):
            for i, n in enumerate(g['ns']): draw_label(opage, g['x'], row_top + i * CELL, *jianpu(n))
        lh_top = bot + off + delta
        for g in G_.get(2 * k + 1, []):
            for i, n in enumerate(g['ns']): draw_label(opage, g['x'], lh_top + PAD * 0.3 + i * CELL, *jianpu(n))
        cursor += sys_h + GAP_SYS

out.save(args.out, garbage=4, deflate=True)
print('saved', args.out, 'pages:', len(out), 'measures:', mcount, 'notes:', sum(len(p['notes']) for p in pages))
if args.report:
    open(args.report, 'w', encoding='utf8').write('\n'.join(report) + '\n')
    print('report:', args.report)
```

### staff_grid.py
```python
#!/usr/bin/env python3
"""
Help read pitches from a screenshot of a piano score: finds the staff lines inside a crop, enlarges it and draws
a coloured grid on every line/space (also ledger positions) with the pitch name written at the left edge.

usage: python3 -I staff_grid.py IMAGE OUT.png X0 Y0 X1 Y1 [--scale 3] [--clefs GF]
   X0..Y1 : crop box in the source image (one system = treble + bass staff)
   --clefs: clef of each detected staff from top to bottom, G=treble F=bass (default GF)
Prints the detected line positions. If fewer than 5 lines per staff are found (watermarks, faint scans)
pass --lines "y1,y2,..." with the top line of each staff and --sp spacing to force the grid.
"""
import sys, argparse
import numpy as np
from PIL import Image, ImageDraw, ImageFont

ap = argparse.ArgumentParser()
ap.add_argument('img'); ap.add_argument('out')
ap.add_argument('box', nargs=4, type=int)
ap.add_argument('--scale', type=float, default=3)
ap.add_argument('--clefs', default='GF')
ap.add_argument('--lines', default=None, help='top line y of each staff (source pixels), comma separated')
ap.add_argument('--sp', type=float, default=None, help='line spacing in source pixels (with --lines)')
a = ap.parse_args()
X0, Y0, X1, Y1 = a.box
im = Image.open(a.img).convert('RGB')
g = np.array(im.convert('L')).astype(float)

if a.lines:
    tops = [float(v) for v in a.lines.split(',')]; sp = a.sp
    staves = [[t + i * sp for i in range(5)] for t in tops]
else:
    # rows where a long horizontal run of dark pixels exists (measured in a band left of most notes, but whole width works too)
    reg = g[Y0:Y1, X0:X1] < 185
    def longest(r):
        best = cur = 0
        for v in r:
            cur = cur + 1 if v else 0
            if cur > best: best = cur
        return best
    # a staff line = a row containing a long unbroken dark run (notes/watermarks interrupt other rows)
    runs = [longest(r) for r in reg]
    thr = 0.18 * (X1 - X0)
    rows = [Y0 + i for i, L in enumerate(runs) if L > thr]
    lines = []
    for r in rows:
        if lines and r - lines[-1][-1] <= 1: lines[-1].append(r)
        else: lines.append([r])
    lines = [sum(l) / len(l) for l in lines]
    # group into staves of 5 equally spaced lines
    staves = []; i = 0
    while i + 4 < len(lines):
        d = np.diff(lines[i:i + 5])
        if d.max() - d.min() <= max(2, 0.25 * d.mean()): staves.append(lines[i:i + 5]); i += 5
        else: i += 1
    if not staves:
        sys.exit('no staff found; lines detected at %s - use --lines/--sp' % [round(v, 1) for v in lines])
print('staves (source y of the 5 lines):')
for s in staves: print('  ', [round(v, 1) for v in s], 'spacing %.2f' % np.diff(s).mean())

S = a.scale
c = im.crop((X0, Y0, X1, Y1)).resize((int((X1 - X0) * S), int((Y1 - Y0) * S)), Image.LANCZOS)
d = ImageDraw.Draw(c, 'RGBA')
try: font = ImageFont.truetype('/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf', max(10, int(S * 4)))
except Exception: font = ImageFont.load_default()
NAMES = 'CDEFGAB'
BOTTOM = {'G': 30, 'F': 18}            # diatonic index of bottom line: E4 / G2  (C4 = 28)
cols = [(255, 0, 0, 120), (0, 90, 255, 120)]
for k, s in enumerate(staves):
    clef = a.clefs[k] if k < len(a.clefs) else 'G'
    sp = np.diff(s).mean(); bottom = s[4]
    for step in range(-6, 15):                     # 3 ledger lines below .. 3 above
        y = bottom - step * sp / 2
        if not (Y0 <= y <= Y1): continue
        yy = (y - Y0) * S
        di = BOTTOM[clef] + step
        name = NAMES[di % 7] + str(di // 7)
        online = step % 2 == 0
        inside = 0 <= step <= 8
        col = cols[k % 2] if inside else (0, 150, 0, 110)
        if online: d.line([(0, yy), (c.width, yy)], fill=col, width=1)      # lines (and ledger-line positions)
        # names: lines on the left edge, spaces slightly indented, so both can be read
        d.text((2 if online else 2 + font.size * 1.6, yy - font.size / 2), name, fill=col[:3] + (255,), font=font)
c.save(a.out)
print('saved', a.out)
```

### ly_jianpu.py
```python
#!/usr/bin/env python3
"""
Generate 簡譜 lyrics (jp.ily) from a LilyPond file written in ABSOLUTE pitch, variables `right` and `left`.

usage: python3 -I ly_jianpu.py score.ly [--tonic C]
Writes jp.ily next to score.ly defining \\rightJP and \\leftJP (used with \\lyricsto, see template).
Rules: middle C (c') = plain 1; one dot per octave above/below; accidentals printed before the digit;
notes reached by a tie (previous token ends with ~) are skipped - LilyPond's \\lyricsto skips them too,
so syllables and notes stay aligned. Supported tokens: c d e f g a b + is/es/isis/eses + ' or , + duration
+ optional [ ] ( ) ~ \\( \\) and articulation suffixes like -. -- -> .  Chords <c e g> become stacked numbers.
"""
import re, sys, argparse, os
ap = argparse.ArgumentParser(); ap.add_argument('ly', nargs='?'); ap.add_argument('--tonic', default='c')
ap.add_argument('--one', default=None, help="print the markup for one note/chord, e.g. --one \"f' d''\" (for a second voice)")
a = ap.parse_args()
src = open(a.ly, encoding='utf8').read() if a.ly else ''
LET = 'cdefgab'; MAJOR = [0, 2, 4, 5, 7, 9, 11]
T = LET.index(a.tonic[0].lower()); TALT = {'is': 1, 'es': -1, '#': 1, 'b': -1}.get(a.tonic[1:], 0)
ALT = {'': 0, 'is': 1, 'es': -1, 'isis': 2, 'eses': -2, 's': -1}

def body(name):
    m = re.search(r'^' + name + r'\s*=\s*\{', src, re.M)
    if not m: sys.exit('variable %s = { ... } not found' % name)
    i = m.end(); depth = 1
    while depth:
        if src[i] == '{': depth += 1
        elif src[i] == '}': depth -= 1
        i += 1
    return src[m.end():i - 1]

def strip_comments(t):
    t = re.sub(r'%\{.*?%\}', ' ', t, flags=re.S)
    return re.sub(r'%[^\n]*', ' ', t)

DOT = '\\draw-circle #0.28 #0 ##t'
def markup_one(letter, alt, octs):
    di = octs * 7 + LET.index(letter)                       # c' -> octs=1 -> treat c' as octave 4
    deg = (LET.index(letter) - T) % 7
    oct_rel = (di - (7 + T)) // 7
    actual = (3 + octs) * 12 + MAJOR[LET.index(letter)] + alt
    expected = (4 + oct_rel) * 12 + MAJOR[T] + TALT + MAJOR[deg]
    acc = actual - expected
    num = '"%d"' % (deg + 1)
    if acc:
        sym = {1: '\\sharp', -1: '\\flat', 2: '\\doublesharp', -2: '\\doubleflat', 0: '\\natural'}[acc]
        num = '\\concat { \\raise #0.9 \\fontsize #-4 %s %s }' % (sym, num)
    return num, oct_rel

def markup(notes):
    """notes: list of (letter, alt, octs) highest first -> one markup (stacked if chord)"""
    cells = []
    for letter, alt, octs in notes:
        num, d = markup_one(letter, alt, octs)
        if d == 0: cells.append('\\center-align %s' % num); continue
        dots = '\\override #\'(baseline-skip . 0.75) \\center-column { %s }' % ' '.join([DOT] * abs(d))
        pos = '\\raise #2.35' if d > 0 else '\\lower #%s' % (0.75 if abs(d) == 1 else 1.5)
        cells.append('\\combine \\center-align %s %s \\center-align %s' % (num, pos, dots))
    if len(cells) == 1: return '\\markup ' + cells[0]
    return '\\markup \\override #\'(baseline-skip . 3.4) \\center-column { %s }' % ' '.join('{ %s }' % c for c in cells)

NOTE = re.compile(r"^([a-g])(isis|eses|is|es|s)?([',]*)(\d+\.*)?(\S*)$")
def drop_new_voices(t):
    """remove `\\new Voice ... { ... }` blocks: a second voice is not part of the main voice the lyrics follow"""
    while True:
        m = re.search(r'\\new\s+Voice[^{]*\{', t)
        if not m: return t
        i = m.end(); depth = 1
        while depth:
            if t[i] == '{': depth += 1
            elif t[i] == '}': depth -= 1
            i += 1
        t = t[:m.start()] + ' ' + t[i:]

def lyrics(name):
    t = drop_new_voices(strip_comments(body(name)))
    for pat in (r'\\clef\s+("[^"]*"|\S+)', r'\\key\s+\S+\s+\\\w+', r'\\time\s+\S+', r'\\tempo[^\n]*',
                r'\\bar\s+"[^"]*"', r'\\(override|set|once)[^\n]*', r'\\ottava\s+#-?\d+', r'\\change\s+Staff\s*=\s*"?\w+"?',
                r'\\\w+'):
        t = re.sub(pat, ' ', t)
    t = re.sub(r'"[^"]*"', ' ', t)
    t = t.replace('<<', ' ').replace('>>', ' ').replace('\\\\', ' ')
    t = t.replace('<', ' < ').replace('>', ' > ').replace('~', '~ ')
    toks = t.split()
    out = []; tied = set(); i = 0; prev_tied = set()
    while i < len(toks):
        tk = toks[i]
        if tk == '<':                                   # chord
            j = i + 1; ch = []
            while toks[j] != '>':
                m = NOTE.match(toks[j])
                if m: ch.append((m.group(1), ALT[m.group(2) or ''], m.group(3).count("'") - m.group(3).count(',')))
                j += 1
            rest = toks[j + 1] if j + 1 < len(toks) else ''
            is_tie = j + 2 < len(toks) and toks[j + 2] == '~' or rest.endswith('~')
            key = frozenset(ch)
            if key != prev_tied:
                out.append(markup(sorted(ch, key=lambda n: -(n[2] * 7 + LET.index(n[0]) + n[1] * 0.1))))
            prev_tied = key if is_tie else set()
            i = j + 2 if (j + 1 < len(toks) and re.match(r'^\d+\.*\S*$', toks[j + 1])) else j + 1
            continue
        m = NOTE.match(tk)
        if m and tk not in ('s',):
            n = (m.group(1), ALT[m.group(2) or ''], m.group(3).count("'") - m.group(3).count(','))
            nxt = toks[i + 1] if i + 1 < len(toks) else ''
            is_tie = nxt == '~' or tk.endswith('~')
            if frozenset([n]) != prev_tied: out.append(markup([n]))
            prev_tied = frozenset([n]) if is_tie else set()
        elif tk == '~':
            pass
        elif re.match(r'^[rRs]\d*', tk):
            prev_tied = set()
        i += 1
    return out

if a.one:
    ns = []
    for tk in a.one.split():
        m = NOTE.match(tk); ns.append((m.group(1), ALT[m.group(2) or ''], m.group(3).count("'") - m.group(3).count(',')))
    print(markup(sorted(ns, key=lambda n: -(n[2] * 7 + LET.index(n[0])))).replace('\\markup ', '\\markup { ', 1) + ' }')
    sys.exit()
r, l = lyrics('right'), lyrics('left')
dst = os.path.join(os.path.dirname(os.path.abspath(a.ly)), 'jp.ily')
open(dst, 'w', encoding='utf8').write('rightJP = \\lyricmode {\n' + '\n'.join(r) + '\n}\nleftJP = \\lyricmode {\n' + '\n'.join(l) + '\n}\n')
print('wrote', dst, 'right:', len(r), 'syllables, left:', len(l))
```

### compare_systems.py
```python
#!/usr/bin/env python3
"""
Side-by-side check of a re-engraved score against the original screenshots, one system per page:
original crop on top, red line, new engraving below.  Output: one PDF to look through (and to give the user).

usage: python3 -I compare_systems.py NEW.pdf crops.json OUT.pdf
crops.json = [["/path/img1.png", y0, y1], ["/path/img1.png", y1, y2], ["/path/img2.png", 0, 210], ...]
             one entry per ORIGINAL system, in order (full image width is used; drop duplicated systems
             when screenshots overlap).
The new score must have the SAME line breaks as the original (\\break after each original system)
while you verify; the script splits the rendered pages into systems by blank rows and pairs them in order.
"""
import sys, json, subprocess, tempfile, glob, os
import numpy as np
from PIL import Image, ImageDraw

new_pdf, crops_json, out_pdf = sys.argv[1:4]
crops = json.load(open(crops_json))
tmp = tempfile.mkdtemp()
subprocess.run(['pdftoppm', '-r', '150', '-png', new_pdf, os.path.join(tmp, 'p')], check=True)
systems = []
for f in sorted(glob.glob(os.path.join(tmp, 'p-*.png'))):
    im = Image.open(f).convert('L'); a = np.array(im)
    rows = (a < 200).sum(axis=1) > 3
    segs = []; s = None
    for i, r in enumerate(rows):
        if r and s is None: s = i
        if not r and s is not None: segs.append([s, i]); s = None
    merged = []
    for sg in segs:                                  # merge pieces of one system (staves, lyrics, numbers)
        if merged and sg[0] - merged[-1][1] < 45: merged[-1][1] = sg[1]
        else: merged.append(sg)
    for y0, y1 in merged:
        if y1 - y0 > 150: systems.append(Image.open(f).convert('RGB').crop((0, max(y0 - 5, 0), im.width, y1 + 5)))
print('systems found in new score:', len(systems), ' original systems given:', len(crops))
if len(systems) != len(crops): print('WARNING: counts differ - check \\break positions / title block detection')
pages = []
for i, (img, a_, b_) in enumerate(crops):
    o = Image.open(img).convert('RGB'); o = o.crop((0, a_, o.width, b_))
    m = systems[i] if i < len(systems) else Image.new('RGB', (10, 10), 'white')
    W = max(m.width, 1240)
    o = o.resize((W, int(o.height * W / o.width)), Image.LANCZOS)
    c = Image.new('RGB', (W, o.height + m.height + 40), 'white')
    c.paste(o, (0, 0)); c.paste(m, (0, o.height + 20))
    d = ImageDraw.Draw(c); d.line([(0, o.height + 10), (W, o.height + 10)], fill=(255, 0, 0), width=3)
    d.text((5, o.height + 12), 'system %d' % (i + 1), fill=(255, 0, 0))
    pages.append(c)
pages[0].save(out_pdf, save_all=True, append_images=pages[1:], resolution=150)
print('saved', out_pdf)
```

### score_template.ly
```lilypond
\version "2.24.0"
\include "jp.ily"          % generated by ly_jianpu.py - delete this line and the two \new Lyrics lines for a score without 簡譜

#(set-default-paper-size "a4")

\header {
  title = "TITLE"           % song title; leave out composer/arranger unless the user wants them
  tagline = ##f
}

\paper {
  top-margin = 15\mm
  bottom-margin = 15\mm
  left-margin = 16\mm
  right-margin = 16\mm
  system-system-spacing.basic-distance = #16
  ragged-last-bottom = ##t
}

global = {
  \key c \major
  \numericTimeSignature
  \time 4/4
  \tempo 4 = 66
}

% ABSOLUTE pitch: c' = middle C, c'' one octave up, c = one octave down, c, = two octaves down.
% One line per measure, comment with the measure number. Write accidentals as the sound (fis, bes);
% inside a measure a repeated altered note is still written fis (LilyPond decides what to print).
% Beams: let auto-beaming work, force the original grouping with [ ] where it differs,
%        e.g. rest + single flagged eighth + two beamed eighths:  r8 e'8 f'[ g']
right = {
  \global
  \clef treble
  % 1
  r2 e'8 g' c'' e'' |
  % 2
  e''4. f''8 d''2 |
  \bar "|."
}

left = {
  \global
  \clef bass
  % 1
  R1 |
  % 2
  f,8 c f4 g,8 d g4 |
  \bar "|."
}

\score {
  \new PianoStaff \with { instrumentName = "Piano" } <<
    \new Staff = "right" \new Voice = "rh" \right
    \new Lyrics \with {
      \override LyricText.font-size = #0
      \override LyricSpace.minimum-distance = #1.1
      \override VerticalAxisGroup.nonstaff-relatedstaff-spacing.padding = #1.2
    } \lyricsto "rh" \rightJP
    \new Staff = "left" \new Voice = "lh" \left
    \new Lyrics \with {
      \override LyricText.font-size = #0
      \override LyricSpace.minimum-distance = #1.1
    } \lyricsto "lh" \leftJP
  >>
  \layout {
    indent = 14\mm
    \context { \Score \override BarNumber.font-size = #-1 }
  }
}
```
