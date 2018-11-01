# 第 11 章 -- 上線與維護

對於《上線與維護》佈署的規劃，我們可以使用 UML 的《元件圖》 (Component Diagram) 和佈署圖 (Deployment Diagram) 表達。

## 佈署圖 (Deployment Diagram)

UML 的佈署圖符號主要有下列圖示：

```puml
@startuml
actor actor
agent agent
artifact artifact
boundary boundary
card card
cloud cloud
component component
control control
database database
entity entity
file file
folder folder
frame frame
interface  interface
node node
package package
queue queue
stack stack
rectangle rectangle
storage storage
usecase usecase
@enduml
```

## 範例 : 沒有使用資料庫

```puml 
@startuml

cloud "網路"
actor "使用者"
interface HTTP

node "伺服器" {
  package "Node.js" {
    [Koa]
    folder BlogMVC [
      server.js -- 伺服器，MVC 中的 (C)
      model.js -- 負責資料存取 (M)
      view.js -- 負責畫面呈現 (V)
    ]
    Koa --> BlogMVC
  }
}

使用者 <-> 網路
網路 - HTTP
HTTP - 伺服器

@enduml
```

## 範例 -- 使用資料庫

```puml
@startuml

cloud "網路"
cloud "內部網路"
actor "使用者"
interface HTTP
database MongoDB
storage blog

node "網站伺服器" {

  package "Node.js" {
    [Koa]
    folder BlogMVC [
      server.js -- 伺服器，MVC 中的 (C)
      model.js -- 負責資料存取 (M)
      view.js -- 負責畫面呈現 (V)
    ]
    Koa --> BlogMVC
  }
}

node "資料庫伺服器" {
  database MongoDB {
  }
}

使用者 <-> 網路
網路 - HTTP
HTTP -- 網站伺服器
網站伺服器 <--> 內部網路
內部網路 <-> 資料庫伺服器
@enduml
```

## 佈署平台

IaaS : Linode, DigitalOcean, Vultr (虛擬私有主機)
PaaS : Google Cloud Platform, Azure, Amazon, Heroku
自建主機: 

## 佈署環境

Linux : 
Docker : 
Ngnix :
PM2 : 
Node.js : 
Npm : Koa, .... 

## 自動佈署

Jenkins : 
Husky : 


## 練習 -- blogMVC 系統佈署

1. 選定佈署平台
    * ex: Linode
2. 第一次佈署上去
    * 使用 git + pm2
3. 加上 SSL
    * 使用 nginx + Let's Encrypt
4. 學習使用 DevOps 的方法
    * CI -- 持續整合測試
    * githook -- 
    * husky --
    * 