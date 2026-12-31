# 香港格價易 PriceChecker HK

一搜即知邊間最平。

網站

https://pricechecker.ican.hk/

英文版

https://pricechecker.ican.hk/en/

## 方案說明

香港格價易是香港消費品格價搜尋網站，把同一貨品在不同零售商的價格、優惠及優惠每件單價並列比較，協助消費者購物前查清邊間最平。

網站資料每日更新，貨品、分類、品牌、商店及價格記錄互連，搜尋、篩選、排行榜及計價表共用同一資料庫，數字由程式即時計算。

## 網站用途

- 購物前查同一貨品各店價格

- 比較優惠每件單價及須買件數

- 按分類、品牌、商店及價格範圍找貨品

- 查最大差價、優惠及最低價貨品

- 用計價表統計全單在各店買齊總價及可省金額

## 功能清單

- 快速搜索格價 /find/ 功能，詳見下節

- 關鍵字搜尋及搜尋建議

- 三層貨品分類目錄

- 品牌目錄及品牌頁

- 九間零售商商店目錄及商店頁

- 貨品詳情逐店價格比較表

- 多選篩選，同維度多選、跨維度組合

- 最大差價榜、優惠榜、最低價榜

- 計價表全單總價及省錢統計

- 產品照片及分類佔位圖

- 中英文雙語網站

- 用戶評語先審後公開

## 使用方法

在首頁搜尋框輸入貨品名、品牌或編號，點按搜尋查看結果。

在產品卡或貨品詳情點按「加入計價表」，可加多件貨品及調整數量，打開計價表查看九間店各自買齊總價、缺貨、優惠實付總價及全單可省金額。

英文版點按「Add to list」加入清單，「Open list」打開 Price list。

## 主要網址

首頁

https://pricechecker.ican.hk/

英文版

https://pricechecker.ican.hk/en/

分類目錄

https://pricechecker.ican.hk/category/

品牌目錄

https://pricechecker.ican.hk/brand/

商店目錄

https://pricechecker.ican.hk/shop/

最大差價榜

https://pricechecker.ican.hk/biggest-gap/

優惠榜

https://pricechecker.ican.hk/offers/

最低價榜

https://pricechecker.ican.hk/lowest-price/

計價表

https://pricechecker.ican.hk/basket/

關於本站

https://pricechecker.ican.hk/about/

快速搜索格價

https://pricechecker.ican.hk/find/

## 快速搜索格價功能

網址格式

https://pricechecker.ican.hk/find/{keyword}

把 {keyword} 換成想查的貨品、品牌或編號，頁面即列出站內全部相關記錄。

例子

https://pricechecker.ican.hk/find/可樂

https://pricechecker.ican.hk/find/Bioderma

https://pricechecker.ican.hk/find/白米

展示方式為搜尋結果清單，逐項列出產品照片、品牌、產品名、編號、分類及資料日期，同一產品逐店列商店、價格、優惠原文及優惠每件單價連須買件數，最低價及優惠每件最低標示。

排序可由用戶選擇

- 相關程度

- 產品名

- 價格低至高

- 價格高至低

英文版網址格式

https://pricechecker.ican.hk/en/find/{keyword}

全站 sidebar 設有「Find 搜尋」按鈕，英文版為「Find search」，點按進入快速搜索入口。

find 頁廣告只用 picads，置於結果清單中間及頁面下方，不阻搜尋及結果閱讀。

實測例子，資料日期 2026-12-26

- /find/可樂貨品 13 件

- /find/可樂商店價格記錄 55 項

- /find/Bioderma 貨品 2 件

- /find/白米貨品 60 件

## 每日價格更新

每日上午香港時間 10:35 檢查一次價格資料，有新版本即下載驗證並更新網站價格、價格記錄及 sitemap，來源未更新不重複上載，更新失敗保留舊價格並記錄原因。

頁面顯示資料日期，價格以資料日期版本為準。

## 資料來源標示

資料來源為消費者委員會「格價資訊通」開放資料，價格及優惠以零售商公布為準，品牌及商店名稱屬其持有人所有。

產品照片只供識別貨品，版權屬原持有人所有，貨品詳情頁標示照片來源。

## 技術架構

- PHP 伺服器端程式產生頁面

- MySQL 資料庫儲存貨品、價格、商店、分類、品牌、價格記錄及評語

- 公開網址使用路徑 routing

- 每頁 canonical、og 標籤、og:image 及結構化資料

- 全站共用 sidebar、header 及 footer

- 圖片 lazy loading，JavaScript 延遲載入

- Google AdSense picads 廣告單位

## 部署及維護說明

網站部署於 Namecheap 主機，公開網址 pricechecker.ican.hk，英文版位於 /en/ 路徑。

維護工作包括每日價格更新檢查、產品照片補齊、搜尋及篩選功能核實、廣告位置檢查及 sitemap 更新。

本 repository 只存放方案及使用說明文件，伺服器設定及帳戶資料不存放於此。
