Welcome to the selenium-with-nodejs wiki!

## 搭建开发环境
1. 安装node.js
2. npm init 根据提示创建一个node.js项目
3. npm install selenium-webdriver –g 安装selenium-webdriver
4. 在项目中创建一个js文件，比如index.js，在里面写自动化测试脚本即可

## 安装和使用浏览器驱动
Selenium是一个中间层，它接收用户的操作指令，然后再通过浏览器的底层指令，告诉浏览器我们要做什么操作。所以就需要相应浏览器驱动的支持，浏览器驱动在windows环境中是.exe文件。

http://chromedriver.storage.googleapis.com/index.html chrome 浏览器驱动的下载地址，根据自己当前浏览器版本，选择合适的驱动文件下载使用

使用方法：
1. 将驱动文件和自动化测试脚本放在同一个目录下即可
2. 配置系统环境变量
3. 通过代码指定驱动路径

## 第一个selenium脚本
`var { Builder, By } = require('selenium-webdriver'); `

`var driver = new Builder()`
`.forBrowser('chrome')`
`.build();`

`async function example() {`
   
`    // 最大化屏幕`
   
`    await driver.manage().window().maximize();`
   
`    await driver.get('http://www.htmimi.com/index.aspx');`

`}`

`example();`

* 该脚本中，首先引用了selenium-webdriver，创建Builder的实例，通过.forBrowser指定浏览器类型，如果没有相应的浏览器驱动，执行时会报错。.build()方法执行，打开浏览器。
* 由于js是异步编程，所以它通过promise实现异步操作的相应，但这样让代码比较不好理解，所以我们可以使用es6的async/await写法，避免很多的回调的编写
* 我们定义了一个async函数，在里面进行异步操作前，写上await关键字，代码会在这一行执行时等待，执行完才进行下一步操作。以后我们的用例，就可以写成这样一个个的方法。
* 上面的例子实现的功能是：打开浏览器，最大化，跳转到http://www.htmimi.com/index.aspx。

## 常用API
一、 元素定位
1. 查找单个元素，使用findElement(元素位置)，返回一个webElement
2. 查找多个元素，使用findElements(元素位置)，返回一个webElement的list

通过浏览器的By对象中的方法，获得元素位置。
具体有以下几个方法：
1. By.className(class) 通过类名获得元素位置
2. By.id(id) 通过id名获得元素位置
3. By.css(css selector) 通过css选择器获得元素位置，推荐使用
4. By.name(name value) 通过标签中名为name的attribute属性值来获得元素位置
5. By.linkText(text) 通过页面上超链接里的文本获得元素位置，比如<a>新闻</a>里的新闻
6. By.partialLinkText(text) 与linkText一样，但不用完全匹配，只用包含即可
7. By.js(script, var_args) 通过js脚本获得元素位置，script的执行结果必须是一个元素或者元素列表，var_args是需要传进脚本的参数
8. By.xpath(xpath) 通过xpath获得元素位置

示例如下：

`async function elementLocation() {`

   `// 最大化屏幕`

   `await driver.manage().window().maximize();`
   
   `await driver.get('http://www.htmimi.com/index.aspx');`
   
   `// By.className() 获取类名是nav的所有元素，返回一个webElement的list`

   `let dom1 = await driver.findElements(By.className('nav'));`
   
   `// By.id() 返回id为app的元素`

   `let dom2 = await driver.findElement(By.id('app'));`
   
   `// By.css() 返回类名为head-right的元素下，所有的a标签子元素`

   `let dom3 = await driver.findElements(By.css('.head-right > a'));`
   
   `// By.name() 返回标签中name属性值为tab1的第一个元素`

   `let dom4 = await driver.findElement(By.name('tab1'));`
   
   `// By.linkText() 返回超链接中文本为"首页"的元素`

   `let dom5 = await driver.findElement(By.linkText('首页'));`
   
   `// By.partialLinkText() 返回超链接文本中包含“我们”的所有元素`

   `let dom6 = await driver.findElements(By.partialLinkText('我们'));`
   
   `// By.js 返回js脚本获取的元素 获取id为app的元素`

   `let dom7 = await driver.findElement(By.js('document.getElementById("app")'));`
   
   `// By.xpath 通过xpath定位元素 获取类名为text-primary的span元素`

   `let dom8 = await driver.findElements(By.xpath('//span[@class="text-primary"]'))`

`}`


