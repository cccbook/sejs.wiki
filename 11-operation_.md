# 第 11 章 -- 上線與維護
  
  
對於《上線與維護》佈署的規劃，我們可以使用 UML 的《元件圖》 (Component Diagram) 和佈署圖 (Deployment Diagram) 表達。
  
## 佈署圖 (Deployment Diagram)
  
  
UML 的佈署圖符號主要有下列圖示：
  

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae770.png?0.5410148616778945)  
  
## 範例 : 沒有使用資料庫
  
  

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae771.png?0.045634806144950524)  
  
## 範例 -- 使用資料庫

![](https://cccbook.github.io/sejs/docs/assets/a0be56e555c2db4f36bd3134c9daae772.png?0.4035560104671285)  

## 使用 ngrok 對外測試

* [怎麼將內網的 localhost 讓外面的人都看得到呢？用用 ngrok 吧！](https://tenten.co/blog/how-to-use-ngrok-to-connect-your-localhost/)

## 佈署平台
  
目前的佈署平台愈來愈趨向雲端化，自建主機很多時候並不划算，因為還要付機器費，電費，對外 IP費用等等。

用『雲端平台』架站大致上可以區分為 IaaS, PaaS 兩種，（SaaS 是用人家寫好的軟體，而不是自己架）。

IaaS : Linode, DigitalOcean, Vultr (虛擬私有主機)
PaaS : Google Cloud Platform, Azure, Amazon, Heroku （廠商提供 API 的雲端平台）
  
## 佈署環境
  
在佈署的時候，除了我們自己寫的程式，以及開發時使用的環境 （Node.js, Koa, MondoDB ...） 之外，我們經常還得使用一些其他的軟體。

例如我們可能會在 node.js 前擋一層 Nginx 或 Apache 這類的 Web Server，然後將靜態網頁服務交給這些 Web Server，並且利用 Nginx, Apache 進行反向代理，以及設定 SSL 認證程序等等。

假如我們希望佈署在很多台機器上，那麼使用 Docker + Docker Compose 會讓你的佈署動作輕鬆很多！

另外由於 Node.js 程式可能會當掉，我們可以使用 PM2 或 Forever 這樣的套件，讓程式在當掉之後自動重啟，讓程式能永久運行。
  
## 自動佈署
  
  
Jenkins : 
Husky : 

## 練習 -- blogMVC 系統佈署

1. 使用 ngrok 提供外網服務
2. 使用 pm2 進行永續服務
3. 選定佈署平台並開啟虛擬主機
    * ex: DigitalOcean
4. 第一次佈署上去
    * 使用 git + pm2
5. 加上 SSL
    * 使用 nginx + Let's Encrypt
6. 學習使用 DevOps 的方法
    * CI -- 持續整合測試
    * githook -- 
    * husky --
 
  