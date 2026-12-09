# ciidien-audio-sixian

[客語認證詞彙](https://stellarator-studio.github.io/ciidien/)網站使用的四縣腔音檔。

## 來源與授權

音檔來源：客家委員會「客語能力認證詞彙及音檔」（115 年度）下載專區，依[政府資料開放授權條款第 1 版](https://data.gov.tw/license)使用（[資料集 176002](https://data.gov.tw/dataset/176002)）。

原始音檔每個檔依序念約十個詞。本 repo 把它切成每個讀音、每個例句各一個檔，並轉成單聲道 24 kHz、48 kbit/s 的 MP3。切點由程式依停頓和詞表自動對齊，少數可能切錯；發現切錯請開 issue。

## 檔案

只放最新年度。換年度時整個換掉，不保留舊年度的音檔與歷史。

- `115/<級別>/<編號>-w<i>.mp3`：第 i 個讀音（從 0 起算）。
- `115/<級別>/<編號>-e<i>.mp3`：第 i 個例句（從 0 起算）。
- `115/<級別>/<編號>-e<i>-<n>.mp3`：同一個例句為其他次方言再念的第 n 遍（1 = 六堆或美濃）。
- 級別：0 基礎級、1 初級、2 中級、3 中高級、4 高級。編號同客委會詞表，例如 `1-4`。
- `clips.tsv`：每個原始合併音檔切出哪些檔、各從幾秒切到幾秒。由主 repo [ciidien](https://github.com/stellarator-studio/ciidien) 的 `data/audio/115-clips.tsv` 和 `scripts/audio-cut.py` 產生。

網址：`https://stellarator-studio.github.io/ciidien-audio-sixian/115/0/1-4-w0.mp3`
