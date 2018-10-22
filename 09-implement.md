# 第 9 章 -- 實作 (網誌簡易版 BlogMVC)

## BlogMVC 網誌系統

但是、上述範例太陽春了，我們需要更完整的系統來展示 Server 端系統測試，因此我們將 [koa 官方的 Blog 範例](https://github.com/koajs/examples/tree/master/blog) 修改之後，成為《BlogMVC 簡易網誌系統》並進行測試，您可以在下列網址看到 BlogMVC 專案完整的程式碼：

* https://github.com/cccbook/sejs/tree/master/project/blogMvc

讓我們先展示一下該系統地執行結果，首先是執行畫面：

![](https://github.com/cccbook/sejs/blob/master/docs/img/blogList0.png)

當我們按下《創建新貼文》連結後，會進入以下畫面：

![](https://github.com/cccbook/sejs/blob/master/docs/img/blogCreate.png)

接著填寫標題內容後送出，會回到執行畫面，然後顯示有一筆貼文：

![](https://github.com/cccbook/sejs/blob/master/docs/img/blogList1.png)

當我們點進該貼文之後，會顯示貼文內容：

![](https://github.com/cccbook/sejs/blob/master/docs/img/blogGet0.png)


## MVC 模式

BlogMVC 專案採用 MVC (Model-View-Controller) 模式，

* Model : model.js
  * 資料的存取
* View : view.js
  * 畫面的顯示
* Controller : Server.js
  * 伺服器主程式，採用 koa ，負責調用 model 與 view 

Server.js 的原始碼如下：

* https://github.com/cccbook/sejs/tree/master/project/blogMvc/server.js

```js
const V = require('./view')
const M = require('./model')
const logger = require('koa-logger')
const router = require('koa-router')()
const koaBody = require('koa-body')

const Koa = require('koa')
const server = module.exports = new Koa()

server.use(logger())
server.use(koaBody())

router.get('/', list)
  .get('/post/new', add)
  .get('/post/:id', show)
  .post('/post', create)

server.use(router.routes())

async function list (ctx) {
  const posts = M.list()
  ctx.body = await V.list(posts)
}

async function add (ctx) {
  ctx.body = await V.new()
}

async function show (ctx) {
  const id = ctx.params.id
  const post = M.get(id)
  if (!post) ctx.throw(404, 'invalid post id')
  ctx.body = await V.show(post)
}

async function create (ctx) {
  const post = ctx.request.body
  M.add(post)
  ctx.redirect('/')
}

if (!module.parent) {
  server.listen(3000)
  console.log('Server run at http://localhost:3000')
}

```

而負責資料存取的 model 模組之原始碼如下：

```js
const M = module.exports = {}

const posts = []

M.add = function (post) {
  const id = posts.push(post) - 1
  post.created_at = new Date()
  post.id = id
}

M.get = function (id) {
  return posts[id]
}

M.list = function () {
  return posts
}

```

負責呈現畫面的 view 模組之原始碼如下：

```js
var V = module.exports = {}

V.layout = function (title, content) {
  return `
  <html>
  <head>
    <title>${title}</title>
    <style>
      body {
        padding: 80px;
        font: 16px Helvetica, Arial;
      }
  
      h1 {
        font-size: 2em;
      }
  
      h2 {
        font-size: 1.2em;
      }
  
      #posts {
        margin: 0;
        padding: 0;
      }
  
      #posts li {
        margin: 40px 0;
        padding: 0;
        padding-bottom: 20px;
        border-bottom: 1px solid #eee;
        list-style: none;
      }
  
      #posts li:last-child {
        border-bottom: none;
      }
  
      textarea {
        width: 500px;
        height: 300px;
      }
  
      input[type=text],
      textarea {
        border: 1px solid #eee;
        border-top-color: #ddd;
        border-left-color: #ddd;
        border-radius: 2px;
        padding: 15px;
        font-size: .8em;
      }
  
      input[type=text] {
        width: 500px;
      }
    </style>
  </head>
  <body>
    <section id="content">
      ${content}
    </section>
  </body>
  </html>
  `
}

V.list = function (posts) {
  let list = []
  for (let post of posts) {
    list.push(`
    <li>
      <h2>${post.title}</h2>
      <p><a href="/post/${post.id}">讀取貼文</a></p>
    </li>
    `)
  }
  let content = `
  <h1>貼文列表</h1>
  <p>您總共有 <strong>${posts.length}</strong> 則貼文!</p>
  <p><a href="/post/new">創建新貼文</a></p>
  <ul id="posts">
    ${list.join('\n')}
  </ul>
  `
  return V.layout('貼文列表', content)
}

V.new = function () {
  return V.layout('新增貼文', `
  <h1>新增貼文</h1>
  <p>創建一則新貼文</p>
  <form action="/post" method="post">
    <p><input type="text" placeholder="Title" name="title"></p>
    <p><textarea placeholder="Contents" name="body"></textarea></p>
    <p><input type="submit" value="Create"></p>
  </form>
  `)
}

V.show = function (post) {
  return V.layout(post.title, `
    <h1>${post.title}</h1>
    <p>${post.body}</p>
  `)
}

```

## 再論軟體開發模式

理想的軟體工程實施方式，應該是按著《分析 => 設計 => 實作 => 佈署》的步驟進行，雖然也可以採用迭代循環，分成很多個螺旋，但每個螺旋裡都會有《分析 => 設計 => 實作 => 佈署》等步驟。

不過、真正要實施的時候，常常都很難按照《分析 => 設計 => 實作 => 佈署》的步驟依次進行。

真正的系統開發的順序經常會是《交互穿插》的，我們可能先進行簡單的分析，然後開立設計規格，之後實作幾個函數，接著撰寫測試程式，測試過了之後又繼續分析 ...

也可能先寫個程式範例、從該範例得到一些技術經驗之後，之後擴大一點，然後撰寫測試程式，等到最後再來繪製設計圖，然後才知道整個系統應該長甚麼樣。

而這樣的過程，就很難區分《分析 => 設計 => 實作 => 佈署》等階段，因為各個階段經常是混合再一起，一天之內可能既要《修改程式》、又要作《分析、設計》，甚至還要《佈署很多次》。

因此在敏捷開發方法當中，就乾脆不區分這些階段，甚至也不區分職務，每個人都要負責《寫程式、測試、分析、設計、佈署》等等工作。

## UML 建模

上述程式雖然已經建構完成了，但是在完成之後再透過對該程式進行分析，除了可以讓程式的結構更清楚，也可以趁機複習《系統分析與設計》的那些能力。

在此我們將採用 UML 的方式，對 BlogMVC 進行分析設計，以便學習 《UML 建模、繪圖與表達》的能力。

首先繪製類別圖：

```puml
@startuml
class Server extends Koa {
  View   V
  Model  M

  +String list(ctx)   \t// GET /
  +String add(ctx)    \t// GET /post/new
  +String create(ctx) \t// POST /post
  +String show(ctx)   \t// GET /post/:id
}

class View {
  +String layout(title, content)
  +String list(posts)
  +String new()
  +String show(post)
}

class Model {
  +Post[] posts

  +{method} add(post)
  +Post get(id)
  +Post[] list()
}

class Post {
  +String title
  +String content
}


Server *-- Model : contains >
Server *-- View : contains >
Model "1"*--"many" Post : contains >
@enduml

```

先前的循序圖是個測試案例，但沒有以物件的角度描述，現在既然類別圖都出來了，就可以使用《類別與函數》來描述。

```puml
@startuml
使用者 -> Browser : 進入本網站
Browser -> Server : GET /
Server <-> Model : posts = M.list()
Server <-> View : html = V.list(posts)
Server -> Browser  : html
Browser -> 使用者 : 貼文列表
...
使用者 -> Browser : 點選《建立新貼文》
Browser -> Server : POST /post/ body=post
Server -> Model : M.add(post)
Server -> Browser : redirect /
Browser -> 使用者 : 回到 / 顯示《貼文列表》
...
使用者 -> Browser : 從貼文列表點選第 id 筆貼文
Browser -> Server : GET /post/id
Server <-> Model : post = M.get(id)
Server -> View : html = V.show(post)
Browser <- Server : html
使用者 <- Browser : 顯示第 id 筆貼文
@enduml
```

UML 的使用個案圖，和 Scrum 中的 User Story 用途類似，只是表達方法不同，我們在此都做一遍。

User Story

1. 使用者可以檢視全部貼文列表
2. 使用者可以新增一筆貼文
  * 貼文按照新增時間由舊到新列出
3. 使用者可以檢視單一貼文內容
  * 包含標題 title 與內容 content

以下是使用者個案圖：

```puml
@startuml
left to right direction
使用者 --> (檢視貼文列表)
note right of (檢視貼文列表)
 貼文按照新增時間由舊到新列出
end note

使用者 --> (新增貼文)

使用者 --> (檢視貼文內容)
note right of (檢視貼文內容)
 包含標題 title 與內容 content
end note


@enduml
```

## 結語

以上是BlogMVC 網誌系統的案例，應該能完整的展現《server 為主的網站系統》的《分析、設計、實作》的過程。


## 練習 1 -- AJAX 專案的建立與測試

1. 請學會使用 puppeteer
  * https://github.com/GoogleChrome/puppeteer
2. 請閱讀 helloAjax 的原始碼並執行之
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/01-puppeteer
3. 請用 mocha + puppeteer 測試 helloAjax
  * mocha test.js
4. 請閱讀 blogAjax 的原始碼並執行之
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/03-blogAjax
5. 請用 mocha + puppeteer 測試 blogAjax
  * mocha test.js

附加

1. 請學會使用 browserify
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/10-browserify
2. 請學會使用 gulp
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/11-gulp
3. 請學會使用 webpack
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/12-webpack
4. 請學會使用 babel
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/12-es6/
5. 請學會使用 rollup
  * https://github.com/cccnqu/se107a/tree/master/example/06-browser/12-es6/03-rollup/



## 練習 3 -- iChat 程式設計

1. 請用 TDD/BDD 的方式，先寫出測試案例！
2. 分配函數模組給成員，撰寫程式碼
3. 反覆上述過程，直到第一版完成。(可以修正設計)

