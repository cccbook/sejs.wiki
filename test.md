# 測試

從實作的觀點看，程式人在學會《程式設計》之後，第一個要學會的軟體工程技能，就是測試。

而學習測試的第一步，就是學習《單元測試》。

等到學會《單元測試》之後，我們才能跨入《整合測試、系統測試、涵蓋度測試、壓力測試》等等進階的測試領域。

現在就讓我們開始透過 node.js 學習《單元測試》這個主題！

## 使用 lodash

我們將從模仿 lodash 專案開始，透過 mocha 套件學習單元測試的方法。

首先，請讀者先看看 lodash 這個專案，這是一個很受歡迎的 JavaScript 函式庫。

* https://lodash.com/docs/

其中有個函數稱為 chunk，是一個用來把陣列分割成小塊的函數。

* https://lodash.com/docs/4.17.10#chunk

看懂這個專案後，請讀者寫個程式來使用這個專案，以下是一個使用 chunk 函數的範例。

* https://github.com/cccbook/sejs/blob/master/01-test/00-uselodash/main.js

```js
const _ = require('lodash')

console.log("_.chunk(['a', 'b', 'c', 'd'], 2)=", _.chunk(['a', 'b', 'c', 'd'], 2))
// => [['a', 'b'], ['c', 'd']]
 
console.log("_.chunk(['a', 'b', 'c', 'd'], 3)=", _.chunk(['a', 'b', 'c', 'd'], 3))
// => [['a', 'b', 'c'], ['d']]
```

如果我們沒安裝 lodash 就執行該程式，那麼會看到下列錯誤訊息

```
$ node main.js
internal/modules/cjs/loader.js:583
    throw err;
    ^

Error: Cannot find module 'lodash'
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:581:15)
    at Function.Module._load (internal/modules/cjs/loader.js:507:25)
    at Module.require (internal/modules/cjs/loader.js:637:17)
    at require (internal/modules/cjs/helpers.js:20:18)
    at Object.<anonymous> (D:\course\sejsbook\example\01-test\00-uselodash\main.js:1:73)
    at Module._compile (internal/modules/cjs/loader.js:689:30)
    at Object.Module._extensions..js (internal/modules/cjs/loader.js:700:10)
    at Module.load (internal/modules/cjs/loader.js:599:32)
    at tryModuleLoad (internal/modules/cjs/loader.js:538:12)
    at Function.Module._load (internal/modules/cjs/loader.js:530:3)
```

我們可以透過 npm i lodash 這個指令安裝該套件以解決這個問題。

```
$ npm i lodash
+ lodash@4.17.11
added 1 package in 8.364s
```

然後就可以再執行一次該程式。

```
$ node main.js
_.chunk(['a', 'b', 'c', 'd'], 2)= [ [ 'a', 'b' ], [ 'c', 'd' ] ]
_.chunk(['a', 'b', 'c', 'd'], 3)= [ [ 'a', 'b', 'c' ], [ 'd' ] ]
```

現在您應該會使用 lodash 的 chunk 函數了！

但是、這並不是我們這一章的重點，我們的重點是測試。

為了要能測試，我們必須先撰寫《待測函數》，而 lodash 裡的 chunk 函數，就是我們的第一個模仿對象！

換言之、我們要請讀者模仿 lodash ，並創建一套自己的 lodash，然後再這個模放過程當中，逐漸引入 Node.js 軟體工程的基礎工具，讓大家透過模仿學會《軟體測試》。

就我個人而言，模仿才是最快的學習方法！

## 模仿 lodash

為了示範這個模仿過程，我建立了下列專案，您可以快速地透過該專案學習到本書前三章的《TDD 測試、NPM 套件、GIT版本管理》等技能。

* https://github.com/cccbook/ccclodash

以下是我所撰寫的 chunk 函數

* https://github.com/cccbook/ccclodash/blob/master/lib/chunk.js

```
function chunk(array = [], n) {
  const clist = [];
  for (let i = 0; i < array.length; i += n) {
    clist.push(array.slice(i, i + n));
  }
  return clist;
}

module.exports = chunk;
```

當我們撰寫好這樣一個函數之後，一般學生的作法會是寫個主程式來測試它，像是這樣：

* https://github.com/cccbook/ccclodash/blob/master/example/chunkEx.js

```js
const chunk = require('../lib/chunk')

console.log("chunk(['a', 'b', 'c', 'd'], 2)=", chunk(['a', 'b', 'c', 'd'], 2))
// => [['a', 'b'], ['c', 'd']]

console.log("chunk(['a', 'b', 'c', 'd'], 3)=", chunk(['a', 'b', 'c', 'd'], 3))
// => [['a', 'b', 'c'], ['d']]
```

然後透過執行後檢視的方式，看看結果是否正確：

```
PS D:\course\sejsbook\project\ccclodash\example> node chunkEx.js
chunk(['a', 'b', 'c', 'd'], 2)= [ [ 'a', 'b' ], [ 'c', 'd' ] ]
chunk(['a', 'b', 'c', 'd'], 3)= [ [ 'a', 'b', 'c' ], [ 'd' ] ]
```

但是這樣的方式並不那麼正規，也不容易系統化，因為我們得一個一個去檢查結果是否正確，非常耗費眼力。

在 node.js 裏，較正統的做法是採用 mocha 之類的測試框架進行測試。

以下是我寫的 mocha 測試範例：

```js
const assert = require('assert')
const chunk = require('../lib/chunk')

describe('chunk', function () {
  it("_.chunk(['a', 'b', 'c', 'd'], 2) equalTo [ [ 'a', 'b' ], [ 'c', 'd' ] ]", function () {
    assert.deepStrictEqual(chunk(['a', 'b', 'c', 'd'], 2), [ [ 'a', 'b' ], [ 'c', 'd' ] ])
  })
  it("_.chunk(['a', 'b', 'c', 'd'], 3) equalTo [ [ 'a', 'b', 'c' ], [ 'd' ] ]", function () {
    assert.deepStrictEqual(chunk(['a', 'b', 'c', 'd'], 3), [ [ 'a', 'b', 'c' ], [ 'd' ] ])
  })
  it("_.chunk(['a', 'b', 'c', 'd'], 3) notEqualTo [ [ 'a', 'b'], ['c' , 'd' ] ]", function () {
    assert.notDeepStrictEqual(chunk(['a', 'b', 'c', 'd'], 3), [ [ 'a', 'b' ], ['c', 'd'] ])
  })
})
```

我們可以透過 mocha 套件測試它，以下是我的測試過程。

```
PS D:\course\sejsbook\project\ccclodash> mocha test/chunkTest.js


  chunk
    √ _.chunk(['a', 'b', 'c', 'd'], 2) equalTo [ [ 'a', 'b' ], [ 'c', 'd' ] ]
    √ _.chunk(['a', 'b', 'c', 'd'], 3) equalTo [ [ 'a', 'b', 'c' ], [ 'd' ] ]
    √ _.chunk(['a', 'b', 'c', 'd'], 3) notEqualTo [ [ 'a', 'b'], ['c' , 'd' ] ]


  3 passing (74ms)
```

要使用 mocha 測試之前，請先用 npm install mocha --global 這樣的指令，將 mocha 安裝在全域的系統資料夾當中，才能直接在命令列裏使用 mocha test/chunkTest.js 這樣的指令進行測試。

如果您還不瞭解 mocha 到底是甚麼，請參考其官網：

* https://mochajs.org/

裡面有像這樣的簡單範例，您可以試著寫下後進行測試，通常就會懂了！

```js
var assert = require('assert');
describe('Array', function() {
  describe('#indexOf()', function() {
    it('should return -1 when the value is not present', function() {
      assert.equal([1,2,3].indexOf(4), -1);
    });
  });
});
```

現在、您應該已經知道單元測試該怎麼做了，輪到你了！

## 習題

1. 請從 lodash 中挑出一個函數實作 (不可以是 chunk)，然後用 mocha 撰寫測試程式，直到測試通過為止！

