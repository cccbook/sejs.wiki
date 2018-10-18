# 第 8 章 -- 系統設計

## 找出類別

根據分析階段的描述，用下列方法抽出《類別、方法、屬性》

1. 抽出描述中適當的《名詞》作為類別
2. 抽出描述中適當的《動詞》作為方法
3. 抽出描述中適當的《名詞或形容詞》作為屬性

## 類別圖

```puml
@startuml
class User {
  String name
  String email
  String password

  +int login()
  +int logout()
  +int signup()
}

class Shop {
  String name
  String owner
  Product items[]

  +int save()
  +int load()
}

class Server {
  +User user
  +Shop shop

  {method} login(user, password)
  {method} logout(user)
  {method} signup(user, email, password)
}

class View {
  html login()
  html signup()
  html order()
}
@enduml
```

## 演算法

請列出較複雜的關鍵演算法，並用 PDL 寫出這些算法。 

(PDL : Program Description Language)

PDL 基本上就是寫出來的演算法 ...

## Activity Diagram

UML 裡的演算法通常以 Activity Diagram 表示，可以用 plantUML 寫和畫。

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

## State Diagram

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

## 練習 1 -- iChat 設計

1. 請畫出 iChat 的系統架構圖，並說明這樣配置的原因。
2. 請選擇你所需要的存儲搭配，設計 iChat 的資料存儲架構 (例如 Redis + MongoDB) ...(並說明你採用這種搭配的理由)
3. 請設計出資料庫的結構 (包含表格、欄位、索引建、快取內容 ....)。
4. 請寫出你所使用到的《設計模式》，並說明為何採用這樣的模式！
5. 請設計出 iChat 的關鍵演算法。