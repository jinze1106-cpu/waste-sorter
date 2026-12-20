# 拍一下,分一分|垃圾分類小幫手

用手機拍下手上的東西,立刻知道該丟**一般垃圾、資源回收、廚餘**還是**特殊回收**。
純前端網頁,部署在 GitHub Pages,不需要伺服器。照片只在使用者裝置上辨識,不會上傳。

## 運作方式

1. 使用者按「拍照」(手機會直接開啟相機)或選擇相簿照片。
2. 瀏覽器用 TensorFlow.js + MobileNet 辨識物品。
3. `RULES` 把辨識結果對應到台灣的分類與處理提示。
4. 辨識不準時,使用者可直接改選分類,或用「常見物品速查」搜尋。

## 部署到 GitHub Pages

1. 在 GitHub 建立新 repository(例如 `waste-sorter`)。
2. 把本資料夾的所有檔案(含隱藏的 `.github`)推上 `main` 分支。
3. 到 **Settings → Pages**,**Source** 選 **GitHub Actions**。
4. 推送後約一分鐘,網址為 `https://<你的帳號>.github.io/waste-sorter/`。

```bash
git init -b main
git add .
git commit -m "init: waste sorter"
git remote add origin https://github.com/<你的帳號>/waste-sorter.git
git push -u origin main
```

## 檔案結構

```
index.html                    # 整個應用(HTML + CSS + JS)
.github/workflows/pages.yml   # 自動部署
README.md
```

## 自訂與擴充

- **改分類規則**:編輯 `index.html` 裡的 `RULES`(辨識標籤 → 分類)與 `GUIDE`(速查表)。
- **換成你縣市的規定**:各縣市(如台中市環保局)規定略有差異,請對照當地公告調整提示文字。
- **提高準確度**:MobileNet 只認得 ImageNet 的 1000 類,對台灣常見物品(手搖杯、便當盒等)有限。進階做法是用 [Teachable Machine](https://teachablemachine.withgoogle.com/) 拍攝自己的資料集訓練模型,再把模型改為載入 `@teachablemachine/image`。

## 注意

- 首次開啟需要網路下載模型(約數 MB),之後瀏覽器會快取。
- 辨識結果僅供參考,實際以所在地環境局公告為準。
