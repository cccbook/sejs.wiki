# 第 7 章 -- 系統分析


## iPos 需求分析

1. 註冊/登入/登出
2. 設定商店資料: 商店名稱與產品項目
3. 下單: 可能由使用者或商店主輸入
4. 出貨確認: 商店主與使用者雙方之一確認即可
5. 商店報表: (當日/歷史/未出貨)
6. 客戶報表: (未取貨/下單紀錄)


## 使用個案圖

使用個案 -- 客戶

```puml
@startuml
客戶 --> (註冊)
客戶 --> (登入)
note bottom of 登入 : 必須支援\nFacebook\nGoogle\n登入
客戶 --> (登出)
客戶 --> (搜尋商店)
客戶 --> (下單)
客戶 --> (客戶報表)
note bottom of (客戶報表) : 未取貨 / 已取貨
@enduml
```

使用個案 - 店主

```puml
@startuml
店主 --> (註冊)
店主 --> (登入)
店主 --> (登出)
店主 --> (設定商店資料)
note bottom of (設定商店資料) : 商店名稱 + 商品項目
店主 --> (下單)
店主 --> (商店報表)
note bottom of (商店報表) : 未出貨/本日總表
@enduml
```

## 循序圖

個案：註冊/登入/登出 

使用者: 店主 + 客戶

```puml
@startuml
actor 使用者
使用者 -> UI: 請求註冊
UI -> POS: 請求註冊
POS --> UI: 註冊畫面
使用者 -> UI: 輸入《帳號》
UI -> POS: 檢查帳號
POS -> 資料庫: 檢查該帳號是否存在
資料庫 -> POS: 該帳號存在(是/否)
POS --> UI: 若該帳號已存在，提示修改訊息
使用者 -> UI: 輸入《密碼、基本資料》
UI -> POS: 註冊《帳號、密碼、基本資料》
POS -> 資料庫: 儲存該《帳號、密碼、基本資料》
資料庫 -> POS: 儲存成功/失敗
POS --> UI: 註冊成功(發認證信)\n註冊失敗(提示)
...
使用者 -> UI: 請求登入
UI -> POS: 請求登入
POS --> UI: 登入畫面
使用者 -> UI: 輸入帳號密碼
UI -> POS: 登入《帳號、密碼》
POS -> 資料庫: 查詢《帳號、密碼》
資料庫 --> POS : 傳回《帳號、密碼》
POS --> UI: 登入《成功/失敗》
...
使用者 -> UI: 請求登出
UI -> POS: 登出《使用者》
POS --> UI: 登出《成功/失敗》
@enduml
```

個案：設定商店資料

使用者 : 店主

```puml
@startuml
actor 店主
店主 -> UI: 請求設定商店資料
UI -> POS: 請求設定商店資料
POS -> 資料庫: 取得商店資料
資料庫 -> POS : 傳回商店資料
POS --> UI: 商店資料畫面
店主 --> UI: 編輯商店資料\n(包含店名和商品)\n然後按下儲存
UI --> POS: 儲存商店資料
POS -> 資料庫: 儲存商店資料
資料庫 --> POS : 儲存成功/失敗
POS -->  UI: 儲存成功/失敗
@enduml
```

個案：搜尋商店/下單

使用者 : 店主 + 客戶

```puml
@startuml
actor 使用者
使用者 -> UI: 請求瀏覽商店
UI -> POS : 請求瀏覽商店
POS -> 資料庫 : 取得商店資料
資料庫 -> POS : 商店資料列表
POS -> UI : 顯示商店資料列表
使用者 -> UI: 點選某商店
UI -> POS: 進入該商店
POS -> 資料庫: 取得該商店資料
資料庫 -> POS : 傳回商店資料
POS --> UI: 商店下單畫面
使用者 --> UI: 連續選取商品後下訂單
UI --> POS: 下訂單
POS -> 資料庫: 儲存訂單
資料庫 --> POS : 儲存成功/失敗
POS --> UI: 交易成功/失敗
@enduml
```

個案：連續選取商品後下訂單

使用者 : 店主 + 客戶

```puml
@startuml
actor 使用者
group 訂單畫面
  loop 反覆選取商品後下單
    alt 新增商品
      使用者 -> UI: 點選商品後按新增
      UI -> 使用者: 更新購物清單
    else 送出訂單
      使用者 -> UI: 送出訂單
      UI -> 使用者: 下單成功/失敗
      UI -> 使用者: 新訂單畫面
    else 放棄訂單
      使用者 -> UI: 放棄訂單
      UI -> 使用者: 確認後顯示\n清空的訂單畫面
    else 回上層
      使用者 -> UI: 回上層
      UI -> 使用者: 顯示上層畫面
      note left: 離開訂單畫面
    end
  end
end

@enduml
```

個案：商店報表

使用者 : 店主 + 客戶

```puml
@startuml
actor 使用者
使用者 -> UI: 請求檢視報表
UI -> POS: 請求檢視報表
POS -> UI: 報表類型\n(商店本日/商店未出貨)\n(客戶未取貨/已取貨)
使用者 -> UI: 選取報表類型
UI -> POS: 選取報表類型
POS -> 資料庫: 查詢報表資料
資料庫 -> POS : 傳回報表資料
POS --> UI: 顯示報表
@enduml
```

## 介面分析設計

搭配 usecase 與 sequence diagram，設計 iPos 的重要畫面

懶人設計法

可以偷就偷，註冊畫面差不多像這樣！

![iPos 註冊畫面](../img/signup.png)

登入畫面

![iPos 登入畫面](../img/signin.png)

POS 訂購畫面

直接用 markdown 設計


品項選單▼    附加選單▼    數量選單▼  小計_

品名 | 單價 | 附加   | 加價 | 數量 | 小計
-----|-----|-------|------|------|--------
綠茶 | 20  | 加鮮奶 | 10   |  3   | 90
珍珠奶茶 | 35  |    |      |  1   | 30

    總價: 120    【送出】  【放棄】


1. 本介面使用 markdown 設計
  * 符號: ▼ 代表選單, _ 代表輸入欄位, 【...】
 代表按鈕
  * 也可以加上 html 語法直接設計，只是在 github 上無法很好的呈現該設計。
  * 例如 :按鈕 <button>送出</button> 選擇框 <select><option>綠茶</option><option>紅茶</option></select>
2. 或者也可以使用 plantuml 設計 -- http://plantuml.com/salt 
3. 也可以用 ppt 或 slide 設計
4. 當然也可以用更專業的工具，像是 AxureRP 或 Visual Studio ...

## 今日報表


訂單摘要 | 價格 | 狀態 | 結帳者 | 訂購時間
--------|------|------|--------|-------
綠茶 3 .| 120  | 已結帳 | 小雅  | 3:45
紅茶 3 .| 60   | 未結帳 |       | 3:47
.....   | .... | .... |  ...   | ....


## 參考

* [如何设计出易用的 UX — 对话式设计](http://blog.xdite.net/posts/2018/10/07/design-by-conversation)




## 練習


### 練習 1 -- 使用 PlantUML

1. 安裝 PlantUML
2. 安裝 VsCode 的 Markdown Extension 

### 練習 3 -- iChat 系統分析

0. 請設計一個聊天系統 iChat
1. 請寫出 iChat 的使用個案，並畫出使用個案圖。
2. 請根據 usecase 繪出 iChat 的循序圖 ...
3. 請寫出或繪出 iChat 的類別圖 (有幾個類別，分別有哪些函數)
4. 請設計出 iChat 的使用者介面，搭配 usecase 與 sequence diagram. 




## PlantUML

學習 PlantUML 並安裝 VsCode 的插件

* http://plantuml.com/

## VsCode

Markdown Preview Enhanced 對 Markdown 按 Ctrl-K-V 可以預覽

Markdown Preview Enhanced 支援很多功能，請參考：

* https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/

PlantUML 的副檔名必須要是 puml 才能正確顯示。(預覽用 Alt-D)

雖然一直在用，但仔細一看才發現這個 vscode 插件功能是如此強大，根本神器阿！

* 支援 markdown, plantUML, laTex
* 還支援 Code Chunk, ER-Diagram, Matplotlib, tikz(畫電路圖) ...
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/code-chunk
* 支援幻燈片
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/presentation
* 寫電子書，用 pandoc 輸出
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/ebook
