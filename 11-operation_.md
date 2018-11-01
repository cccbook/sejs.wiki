# 第 11 章 -- 上線與維護
  
  
對於《上線與維護》佈署的規劃，我們可以使用 UML 的《元件圖》 (Component Diagram) 和佈署圖 (Deployment Diagram) 表達。
  
## 佈署圖 (Deployment Diagram)
  
  
UML 的佈署圖符號主要有下列圖示：
  

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae770.png?0.5410148616778945)  
  
## 範例 : 沒有使用資料庫
  
  

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae771.png?0.045634806144950524)  
  
## 範例 -- 使用資料庫
  
  

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae772.png?0.4035560104671285)  
  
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
  