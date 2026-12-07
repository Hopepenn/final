# 大學生的選課自由度分析：以海大生科系大一為例

> 第一階段成果：115 學年度第一學期。下學期比較尚未完成。

## About Me

我是海洋大學測量及空間資訊學系大一學生，希望利用 Python 分析大學生選課時遇到的限制，了解資料分析如何應用於校園生活。

## My Question

海大生科系大一學生在必修課程的時間限制下，體育、系選修、博雅及外語課程的選課自由度有何差異？

## My Dataset

資料來自海大課程查詢及體育課表，由我整理成 Excel 檔案 `course大一上.xlsx`。每列視為一筆開課紀錄，欄位包含課程名稱、星期、起始節次、結束節次及備註，體育另有大一優先欄位。

| 工作表 | 類別 | 原始筆數 |
|---|---|---:|
| Required | 必修 | 10 |
| PE | 體育 | 97 |
| Elective | 系選修 | 1 |
| Liberal | 博雅 | 106 |
| foreign language | 外語 | 23 |

體育排除進修部、馬祖校區、特殊班及限女生共 12 筆，建立不涉及特殊資格的一般日間部比較情境。黃色優先標記不等同選課資格，因此不以此排除其他班別。其他類別暫以原始紀錄分析，尚未驗證所有先修及資格限制。

## Python Tools

使用 Google Colab、Pandas、Python 條件判斷、自訂函式及 Matplotlib。時間自由度定義為不與必修衝堂的紀錄數除以納入分析的紀錄數，再乘以 100%。這不是實際選課成功率。

## Results

| 類別 | 納入分析 | 不衝堂 | 時間自由度 |
|---|---:|---:|---:|
| 體育 | 85 | 31 | 36.47% |
| 系選修 | 1 | 1 | 100.00% |
| 博雅 | 106 | 40 | 37.74% |
| 外語 | 23 | 12 | 52.17% |
| 合計 | 215 | 84 | 39.07% |

### Figure 1 — 篩選前後課程數量

![Course options](images/options.png)

博雅原有 106 筆，排除必修衝堂後剩 40 筆；體育由 85 筆降至 31 筆。外語則剩 12 筆。

### Figure 2 — 時間自由度比較

![Timetable freedom](images/freedom.png)

外語的時間自由度高於體育及博雅。系選修雖為 100%，但只有一筆資料，不能因此認定其選擇空間最大。整體共有 84 筆不衝堂紀錄，占 39.07%。各候選課程彼此仍可能衝堂，不能理解為可以同時修讀 84 門課。

## Code I Can Explain

以下為本階段分析使用的程式範例，需在 Colab 上傳 Excel 後執行並自行理解。

### 1. 讀取 Excel

```python
import pandas as pd
sheets = pd.read_excel('course大一上.xlsx', sheet_name=None)
required = sheets['Required']
```

將所有工作表讀成 DataFrame，並取出必修課表。

### 2. 判斷衝堂

```python
def check_conflict(course):
    for _, r in required.iterrows():
        if course['星期'] == r['星期']:
            if (course['起始節次'] <= r['結束節次'] and
                course['結束節次'] >= r['起始節次']):
                return True
    return False
```

星期相同且節次區間重疊時回傳 True，否則回傳 False。

### 3. 統計與繪圖

```python
import matplotlib.pyplot as plt
rows = []
for name in ['PE', 'Elective', 'Liberal', 'foreign language']:
    df = sheets[name].copy()
    if name == 'PE':
        df = df[~df['備註'].isin(['進修部', '馬祖校區', '特殊班', '限女生'])].copy()
    df['衝堂'] = df.apply(check_conflict, axis=1)
    rows.append([name, len(df), (~df['衝堂']).sum()])
summary = pd.DataFrame(rows, columns=['Category', 'Total', 'Available']).set_index('Category')
summary['Freedom'] = summary['Available'] / summary['Total'] * 100
summary[['Total', 'Available']].plot.bar(rot=0)
plt.show()
summary['Freedom'].plot.bar(rot=0)
plt.ylabel('Timetable freedom (%)')
plt.show()
```

逐類統計原始分析數量與不衝堂數量，再計算百分比並繪製長條圖。

## How I Used GenAI

我使用 ChatGPT 討論如何將方格課表轉成 Excel 資料表，以及如何利用 Pandas 讀取工作表。第一階段的分析程式、結果與 README 草稿由 AI 協助產生，後續需自行在 Colab 執行、核對並理解程式。

## What I Learned

目前已練習將課表整理為結構化資料並上傳至 Colab。後續將練習衝堂判斷、統計與圖表製作，並比較上下學期的差異。正式心得待自行完成分析後補充。

## Notebook

待完成 Colab Notebook 後補上連結。

## Project Demo Video

待錄製 MP4 操作示範後補上連結。

## Limitations and Next Steps

- 以 Excel 中的必修紀錄為基準，人工智慧概論的必修身分及課表完整性仍需核對。
- 不考慮抽籤、名額、個人修課紀錄及候選課程彼此衝堂。
- 體育特殊資格的排除是本階段分析假設，並非校方完整選課規則。
- 下學期資料尚未納入，不能判斷哪個學期自由度較高。
