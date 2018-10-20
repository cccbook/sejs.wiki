# 第 7 章 -- 系統分析

在開發一個軟體的過程當中，不管採用何種模式，通常還是會有《分析、設計、實作、上線》等階段。

這些階段在理想的《瀑布模式》上是不會回頭的，一路實施下去。

但是在《螺旋或敏捷》之類的模式下，則通常採用《小循環的方式》，每個小循環各自有自己的《分析、設計、實作、上線》階段。

《系統分析》是專案一開始就要進行的事項，通常可以進一步細分為下列子項目：

1. 可行性分析：確認專案目標以及可行性。
2. 需求分析：探詢並列出專案需求。
3. 系統分析：將需求規格化，讓設計人員可以掌握需求，不會誤解。這樣才能進一步進行《系統設計》。

> 進階閱讀： [維基百科:需求分析](https://zh.wikipedia.org/wiki/%E9%9C%80%E6%B1%82%E5%88%86%E6%9E%90)

## 需求分析

在早期、需求分析的重要性經常被低估，但是後來發現當《需求分析》有誤，其代價會比《後面的階段出錯》嚴重很多。

假如程式設計階段的錯誤代價為 1 ，那麼個階段出錯的代價很可能類似下列狀況：

1. 程式設計錯誤： 1
2. 系統設計錯誤： 10
3. 需求分析錯誤： 100

所以、很多經驗豐富的專案領導人會知道，探索需求是整個專案最重要，但是經常也是最難的一件事情。

《需求分析》要做的事情列舉如下：

1. 確認所有持有關鍵資訊的人
2. 從關鍵人物獲得可用的資訊
3. 把這些資訊轉化為清晰的和完整的形式
4. 考慮專案與解法是否可行
5. 考慮是否能在規定的時間裡完成
6. 考慮價格上是否負擔得起
7. 考慮是否合法或符合道德

但是這些事情的困難度往往被低估，分析的時候經常會遭遇以下困難或疑點：

1. 顧客方面的問題：
  * 顧客一開始所提出的需求，往往不完全、太樂觀或過分受到老系統的影響；
  * 顧客不明白他自己需要什麼
  * 顧客不願將他們的需要固定在一系列寫在紙上的條例中
  * 在價格和時間確定後，顧客堅持要求新的需要
  * 分析者與顧客的通訊太緩慢
  * 顧客不參加回顧或無法參加回顧
  * 顧客缺乏技術上的知識
  * 顧客缺乏對軟體開發的知識
2. 軟體開發者方面的問題：
  * 軟體工程師與他們的顧客往往使用不同的詞彙，結果開發出來的軟體不符合顧客需求。
  * 軟體開發者希望《系統功能簡單一致，或者可以重用現有的程式碼》，但顧客卻希望《能符合現有流程或習慣》。
  * 軟體開發整不希望開發時經常修改規格，或者被客戶打擾而無法專注開發。

由於這兩方難以直接溝通，因此《系統分析師》就成了一個重要的角色！

在職場上，有時這個角色會分屬在不同職稱的人身上，像是《產品經理》、《專案主管》兩者，都可能在某整程度上扮演了《系統分析師的角色！

目前《系統分析設計》方法，通常是搭配《物件導向技術》的，物件導向分析方法中最廣為人知的是 UML 統一塑模語言 (Unified Modeling Language)。

但是在《物件導向分析技術》興起之前，《結構化分析技術》曾經是主流，讓我們先介紹一下《結構化分析技術》。

## 結構化分析與設計

結構化分析是因應《結構化程式設計》而誕生的《系統分析設計》方式，由於當時的程式語言沒有《物件》概念，程式的主角只有《函數》，而函數處理輸出入時則會用到《資料》。

還記得 Niklaus Wirth 這位圖靈獎級的程式語言大師曾經說過：

>  Algorithms + Data Structures = Programs

這句話反映了《結構化程式設計》時代的背景技術，演算法 Algorithms 代表的就是函數，而資料結構 Data Structures 代表的就是資料，這兩者的組合就形成了程式。

結構化分析時代的大師 Tom DeMarco 的分析方法就根據這樣的背景技術，設計了一系列的圖形與表格：

1. 系統關係圖
2. 資料流程圖
3. 資料字典
4. 程式規格

《系統關係圖》表達了最上層的《程序與資料》之互動關係，以下是一個範例：

![](https://cccbook.github.io/sejs/docs/img/ContextDiagram.jpg)

《資料流程圖》是 Tom DeMarco 方法的關鍵，表達了《資料+函數》所形成的流動關係：

![](https://cccbook.github.io/sejs/docs/img/StructuralAnalysis.jpg)

《資料字典》則描述了資料表格的欄位定義與用途，是資料專屬的描述方法：

![](https://cccbook.github.io/sejs/docs/img/DataDictionary.png)

(上圖來源: https://dataedo.com/kb/data-glossary/what-is-data-dictionary)

《程式規格》則描述了函數的輸入與輸出，以及函數應該達到的功能等等，是程式專屬的描述方法，這類描述其實就是 TDD/BDD 規格的口語化。其實差不多就是先前 jsdoc 當中所使用到的規格式說明：

```js
/**
 * Creates an array of elements split into groups the length of `size`.
 * If `array` can't be split evenly, the final chunk will be the remaining
 * elements.
 *
 * @memberof _
 * @since 0.1.0
 * @category Array
 * @param {Array} array The array to process.
 * @param {number} [size=1] The length of each chunk
 * @returns {Array} Returns the new array of chunks.
 * @example
 *
 * _.chunk(['a', 'b', 'c', 'd'], 2)
 * // => [['a', 'b'], ['c', 'd']]
 *
 * _.chunk(['a', 'b', 'c', 'd'], 3)
 * // => [['a', 'b', 'c'], ['d']]
 */
```

透過這些方式，逐漸描述出整個系統的結構，這就是所謂的《結構化分析設計方法》！

當然、這樣的方法是建構在《需求已經確定》的前提上，才能進行的規劃。

為了確定需求，我們必須要先有明確的主題，在這本書的後半部當中，我們將以 WebPos 這個《網路銷售時點系統》 (Point of Sale, POS) 作為案例，就像先前我們採用《模仿 lodash》來說明前幾章的主題一樣，示範系統分析的過程是如何進行的，讓我們先描述一下 WebPos 的需求。

## UML 統一塑模語言

我們將採用 UML 這樣的《物件導向分析繪圖法》，搭配 [PlantUML](http://plantuml.com/) 這套工具進行 WebPos 的系統分析與設計，以下是 PlantUML 工具的網址，您可以看看其中的圖形，會對 UML 有一些基礎的概念。

* http://plantuml.com/

UML 的圖形很多，以下是一些常用的圖形，這些圖形可以用作不同階段的規畫依據。

1. 使用個案圖 -- 分析階段
2. 類別圖 -- 設計階段
3. 循序圖 -- 設計階段
4. 活動圖 -- 設計階段
5. 狀態圖 -- 設計階段
6. 組件圖 -- 佈署階段
7. 佈署圖 -- 佈署階段

以下我們先分別看看這些圖形的範例，以便有個基本概念。

## 使用個案圖

《使用個案圖》是系統分析時期的重點，雖然和物件導向技術沒有密切關係，但是卻能表達使用者與系統的互動關係，可以說是最上層的分析圖。

* http://plantuml.com/use-case-diagram


```puml
@startuml
User << Human >>
:Main Database: as MySql << Application >>
(Start) << One Shot >>
(Use the application) as (Use) << Main >>

User -> (Start)
User --> (Use)

MySql --> (Use)

@enduml
```


## 類別圖

《類別圖》表達的就是物件導向的 class 與 object 的結構，包含《類別名稱、屬性與函數》：

http://plantuml.com/class-diagram

《類別圖》也表達類別之間的《繼承與使用關係》，以下是一個類別圖的案例。

```puml
@startuml
Object <|-- ArrayList

Object : equals()
ArrayList : Object[] elementData
ArrayList : size()

class Dummy {
  String data
  void methods()
}

class Flight {
   flightNumber : Integer
   departureTime : Date
}
@enduml
```

## 循序圖

《循序圖》表達的是《物件之間訊息傳遞的故事》，可以將《使用個案》進一步精細化與明確化，而且對找出物件間的動作 (也就是成員函數) ，以及確認動作的順序關係有所幫助。

http://plantuml.com/sequence-diagram

```puml
@startuml
participant User

User -> A: DoWork
activate A

A -> B: << createRequest >>
activate B

B -> C: DoWork
activate C
C --> B: WorkDone
destroy C

B --> A: RequestCreated
deactivate B

A -> User: Done
deactivate A

@enduml
```

## 活動圖 (Activity Diagram)

UML 裡的《活動圖》其實就是《流程圖》，《活動圖》表達的就是《演算法》，而 PlantUML 裡的文字寫法其實就可以直接拿來當演算法表示，更棒的是 PlantUML 會直接幫你畫出《像流程圖一樣的活動圖》。

* http://plantuml.com/activity-diagram-beta

迴圈

```puml
@startuml

start

while (data available?)
  :read data;
  :generate diagrams;
endwhile

stop

@enduml
```

並行處理

```puml
@startuml

start

if (multiprocessor?) then (yes)
  fork
	:Treatment 1;
  fork again
	:Treatment 2;
  end fork
else (monoproc)
  :Treatment 1;
  :Treatment 2;
endif

@enduml
```

## 狀態圖 (State Diagram)

如果要特別關注狀態轉換，可以繪製狀態圖

* http://plantuml.com/state-diagram


```puml
@startuml
hide empty description
[*] --> State1
State1 --> [*]
State1 : this is a string
State1 : this is another string

State1 -> State2
State2 --> [*]
@enduml

合成状态
一个状态也可能是合成的，必须使用关键字state和花括号来定义合成状态。

@startuml
scale 350 width
[*] --> NotShooting

state NotShooting {
  [*] --> Idle
  Idle --> Configuring : EvConfig
  Configuring --> Idle : EvConfig
}

state Configuring {
  [*] --> NewValueSelection
  NewValueSelection --> NewValuePreview : EvNewValue
  NewValuePreview --> NewValueSelection : EvNewValueRejected
  NewValuePreview --> NewValueSelection : EvNewValueSaved
  
  state NewValuePreview {
	 State1 -> State2
  }
  
}
@enduml
```

## 分析案例：WebPos 網路銷售時點系統

WebPos 是一個《網路銷售時點系統》，結合了 《銷售時點系統POS》與《網路購物》兩種特色。

1. WebPos 具有《店主》與《客戶》兩種《使用者》。
  * 使用者的《身分類別》可能是《店主》或《客戶》
2. WebPos 具有《註冊/登入/登出》功能。
  * 使用者《註冊》完《帳號，密碼、身分類別》，成功後才能進行《登入》
  * 一開始先不需要支援《Facebook、Google 登入》，第二版之後才考慮
3. 《店主》登入後可以設定《商店資料》，包含《商店名稱，產品項目與價格》
4. 《客戶》不需登入就可以《搜尋商店》 (搜尋的顯示結果可呈現為 1. 商店列表 2. 商店地圖)
5. 《店主》與《客戶》都可以《下訂單》
  * 店主下訂單比較像 POS 系統的用法
  * 客戶下訂單則比較像《網路購物》的作法
6. 檢視報表
  * 店主可以檢視《商店報表》，以瞭解《當日/歷史/未取貨》等報表資訊。
  * 客戶可以檢視《客戶報表》，以瞭解自己的《已取貨/未取貨》紀錄。


## WebPos 的需求分析

上面的描述完成之後，我們就得開始想辦法《物件導向化》，而《物件導向化》的第一步，是判斷《有哪些物件？》，第二步則是判斷《物件裡會有哪些屬性或方法？》

問題是、要怎麼做呢？我們可以遵循以下三個步驟逐步進行：

1. 從描述中抽出《名詞》，這些名詞很可能會是《物件》
2. 從描述中抽出《動詞》，這些動詞很可能會是《方法》
3. 從描述中抽出《形容詞或名詞》，這些《形容詞或名詞》很可能會是《屬性或欄位》

於是我們從 WebPos 的需求描述中，抽取出下列結果。

* 名詞： WebPos / 使用者 / 店主 / 客戶 / 帳號 / 密碼 / 身分類別 / 商店資料 / 商店名稱 / 產品項目 / 產品價格 / POS 系統 / 商店報表 / 訂購報表 / 當日 / 歷史 / 未出貨 / 未取貨 / 商店列表 / 商店地圖 / 報表 / 訂單
* 動詞： 註冊 / 登入 / 登出 / 設定商店資料 / 搜尋商店 / 網路購物 / 下訂單

我們可以稍微歸類一下，看看這些名詞與動詞之間的關係，應該就可以看出下列《物件、方法與屬性》


物件      | 屬性                 | 方法 
----------|---------------------|------------------------------------------
使用者    | 帳號 / 密碼 / 身分類別:(客戶/店主)  | 註冊 / 登入 / 登出 / 下訂單 / 搜尋商店 / 設定商店資料
商店      | 名稱 / 店主             |  設定商店資料
產品      | 項目 / 價格            |
訂單      | 可取貨 / 已取貨         |  下訂單
商店報表  |                        | 檢視
客戶報表  |                        | 檢視
商店地圖  |                        | 檢視
商店列表  |                        | 檢視 / 搜尋

當我們進一步仔細想的時候，可能會發現某些遺漏，我們得想辦法補上這些遺漏的點！

例如要在地圖上顯示商店，那《商店資料》就得有《商店的位置》(例如經緯度座標、地址等等)，另外還應該有《電話、聯絡方式等等》，以方便顧客聯絡。

還有產品除了《項目 (品名) / 價格》之外，是否還有《附加選項》，例如《珍珠奶茶》要熱的還是溫的，《漢堡》需不需要《加蛋》之類的事情。

既然要搜尋商店，那應該就會有搜尋介面，搜尋條件等等。

另外《商店報表、客戶報表、商店列表》各自應該顯示那些欄位？ (商店是否要分類、要的話就應該有《商店類別》欄位，如果不分類，是否要用關鍵字搜尋，商店是否要能設定關鍵字，還是直接以產品為關鍵字 ....)

商店地圖應該顯示甚麼資訊，應該採用 Google Map 嗎等等問題？

一個店主只能經營一家商店嗎？還是可以很多家？ 這樣是否應該在《個人專區》裏顯示他經營的商店列表。

只有店主可以有《個人專區》嗎？那如果一家店有很多店員，那麼店員該如何使用系統呢？是否應該有《店員》這樣的用戶類型？還是在商店裡記錄店員名單，或者由店主指定開放存取權給店員就好了。

店主可以扮演客戶角色，去購買別家商店的產品嗎？

客戶也可以經營商店，成為店主嗎？ 這樣是否應該允許客戶創建商店。(這樣使用者還需要區分身分類別嗎？)

訂單是否還有《訂單成立》之類的屬性，是否應該用《訂單狀態》欄位來表示目前的訂單狀態才對！

於是我們增加了以下用 + 標示的欄位！

物件      | 屬性                 | 方法 
----------|---------------------|------------------------------------------
使用者    | 帳號 / 密碼 / 身分類別:(客戶/店主)  | 註冊 / 登入 / 登出 / 下訂單 / +訂購介面 / 搜尋商店 / +新增商店 / 設定商店資料
商店      | 名稱 / 店主 / +座標 / +地址 / +電話 / +備註 / +店員清單  |  設定商店資料
產品      | 項目 / 價格 / +附加項目與價錢 /  |
訂單      | +狀態 [+訂單成立 / +可取貨 / 已取貨] +訂購時間 |  下訂單
商店報表  |                        | 檢視
客戶報表  |                        | 檢視
商店地圖  |                        | 檢視
商店列表  |                        | 檢視 / 搜尋


## WebPos 的使用個案圖

使用個案 -- 客戶

```puml
@startuml
left to right direction
客戶 --> (註冊)
客戶 --> (登入)
note right of 登入 : 第一版不支援\nFacebook\nGoogle\n登入
客戶 --> (登出)
客戶 --> (搜尋商店)
(搜尋商店) .> (顯示商店列表) : include
客戶 --> (下訂單)
客戶 --> (客戶報表)
@enduml
```

使用個案 - 店主

```puml
@startuml
left to right direction
店主 --> (註冊)
店主 --> (登入)
店主 --> (登出)
店主 --> (新增商店)
店主 --> (設定商店資料)
note right of (設定商店資料) : 商店名稱 + 商品項目
店主 --> (下單)
店主 --> (檢視商店報表)
note right of (檢視商店報表) : 未生產\n可取貨\n 已取貨
@enduml
```

## 介面分析設計

根據上述的分析，我們可以設計 iPos 的重要畫面

介面設計可以採用各種工具與方法。

舉例而言，假如你曾經看過類似的介面，直接借來使用也可以，這招叫做《懶人設計法》，換句話說就是可以偷就偷。

採用這種方法，我們從 github 借用了《註冊畫面》如下：

![iPos 註冊畫面](https://cccbook.github.io/sejs/docs/img/signup.png)

登入畫面

![iPos 登入畫面](https://cccbook.github.io/sejs/docs/img/signin.png)


而對於比較特殊，沒辦法找到類似畫面的介面，我們就得自行設計，但並不一定要一開始就設計得很好很像，只要能傳達畫面內容就大概可以了。

例如您可以使用 ppt 或 slide 這類的《簡報軟體》來設計畫面，或用《手繪素描畫面》，當然也可以用更專業的工具，像是 AxureRP 或 Visual Studio 來設計畫面。

或者直接用 HTML + CSS 設計也可以，或者採用所視既所得的網頁編輯工具也行，總之是合用就好了。

iPos 的《訂購介面》就是一個比較特殊的畫面，我找不到類似的案例，所以只好自己設計。

在此、我直接用 markdown 語法設計出畫面的樣子：


品項選單▼    附加選單▼    數量選單▼  小計_

品名 | 單價 | 附加   | 加價 | 數量 | 小計
-----|-----|-------|------|------|--------
綠茶 | 20  | 加鮮奶 | 10   |  3   | 90
珍珠奶茶 | 35  |    |      |  1   | 30

    總價: 120    【送出】  【放棄】

說明：以上畫面中，符號: ▼ 代表選單, _ 代表輸入欄位, 【...】 代表按鈕

報表的畫面也無法直接借用別的系統，不過我們可以用 markdown 很快地呈現出大概的樣子。

訂單摘要 | 價格 | 狀態 | 結帳者 | 訂購時間
--------|------|------|--------|-------
綠茶 3 .| 120  | 已取貨 | 小雅  | 3:45
紅茶 3 .| 60   | 可取貨 |       | 3:47
.....   | .... | .... |  ...   | ....


> 進階閱讀：[如何设计出易用的 UX — 对话式设计](http://blog.xdite.net/posts/2018/10/07/design-by-conversation)


## 練習


### 練習 1 -- 使用 PlantUML

1. 安裝 PlantUML
  * http://plantuml.com/
2. 安裝 VsCode 的 Markdown Preview Enhanced 插件
  * Markdown Preview Enhanced 對 Markdown 按 Ctrl-K-V 可以預覽
  * Markdown Preview Enhanced 支援很多功能，請參考：https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/
  * 單獨的 PlantUML 的副檔名必須要是 puml 才能正確顯示。(預覽用 Alt-D)

特別推薦：雖然一直在用，但仔細一看才發現Markdown Preview Enhanced 這個 vscode 插件功能是如此強大，根本神器阿！
* 支援 markdown, plantUML, laTex
* 還支援 Code Chunk, ER-Diagram, Matplotlib, tikz(畫電路圖) ...
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/code-chunk
* 支援幻燈片
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/presentation
* 支援寫電子書，用 pandoc 輸出
  * https://shd101wyy.github.io/markdown-preview-enhanced/#/zh-tw/ebook


### 練習 2 -- iChat 系統分析

0. 請設計一個聊天系統 iChat
1. 請寫出 iChat 的使用個案，並畫出使用個案圖。
2. 請根據 usecase 繪出 iChat 的循序圖 ...
3. 請寫出或繪出 iChat 的類別圖 (有幾個類別，分別有哪些函數)
4. 請設計出 iChat 的使用者介面，搭配 usecase 與 sequence diagram. 
