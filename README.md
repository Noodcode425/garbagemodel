# 物品辨識網頁

這個專案是一個使用 Teachable Machine 訓練的圖像分類模型來辨識物品的網頁應用程式。

## 功能

- 使用電腦攝像頭實時拍攝並辨識物品
- 上傳圖片文件進行辨識
- 支援 10 種物品類別：垃圾、鞋子、塑膠、紙張、金屬、玻璃、衣服、紙板、生物、電池
- 顯示辨識結果的詳細描述，包括物品可能包含的材料和處理建議
- 如果信心度不高，顯示其他可能結果

## 如何使用

1. 確保您有現代的網頁瀏覽器（支援 WebRTC 和 TensorFlow.js）
2. 啟動本地網頁服務器
3. 在瀏覽器中打開 `index.html`

### 啟動本地服務器

#### 使用 Python（推薦）
```bash
python3 -m http.server 8000
```

#### 使用 Node.js（如果安裝了 http-server）
```bash
npx http-server
```

然後在瀏覽器中訪問 `http://localhost:8000`

## 模型說明

模型使用 Teachable Machine 訓練，基於 MobileNetV2 架構，輸入圖像大小為 224x224 像素。

## 技術棧

- HTML5
- CSS3
- JavaScript (ES6+)
- TensorFlow.js
- Teachable Machine Image API