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
1. 将驱动文件和自动化测试脚本放在同一个目录下即可，如果集成了jest库，则将驱动文件放在根目录即可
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

* **打开控制台，跳转到当前项目所在目录，输入命令node index.js 执行脚本即可**
* 该脚本中，首先引用了selenium-webdriver，创建Builder的实例，通过.forBrowser指定浏览器类型，如果没有相应的浏览器驱动，执行时会报错。.build()方法执行，打开浏览器。
* 由于js是异步编程，所以它通过promise实现异步操作的相应，但这样让代码比较不好理解，所以我们可以使用es6的async/await写法，避免很多的回调的编写
* 我们定义了一个async函数，在里面进行异步操作前，写上await关键字，代码会在这一行执行时等待，执行完才进行下一步操作。以后我们的用例，就可以写成这样一个个的方法。
* 上面的例子实现的功能是：打开浏览器，最大化，跳转到http://www.htmimi.com/index.aspx。

### 关于api的所有的例子，都放在根目录的index.js文件中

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

二、获取属性值
1. 获取浏览器属性

   a. 获取页面源代码 driver.getPageSource();

   b. 获取页面标题 driver.getTitle();

   c. 获取当前页面URL  driver.getCurrentUrl();

2. 获取元素属性

   这里的element，是通过findElements或者findElement获得的页面元素；

   a. 获取元素中没有隐藏的文字  element.getText();

   > 注：
     隐藏的文字指的是不在页面可视区域的文字，比如有一个div，里面的文字是“我是中国人”，但在可视区域的只有“我是”，那么getText只能取到“我是”两个字。

     > 假如element是\<div id=”app”\>\<span\>\<a\>哈哈\<\/a\>\<a\>我也是a\<\/a\>\<\/span\>\<\/div\>这样的结构，给这个div使用getText方法，也可以获得值，“哈哈 我也是a”

   b. 返回标签名称 element.getTagName();

   c. 获取服务器给这个element分配的不透明Id  element.getId();

      类似1d287ebf-c353-4f21-a1d9-ce035eba88ce

   d. 获取元素css值，必传参数，若不传返回空字符串 element.getCssValue(‘z-index’);

   e. 获取元素属性值，必传参数，若不传会报错 element.getAttribute(‘class’);

   f. 获取元素的宽高以及左上角的x，y坐标 element.getRect();

三、浏览器操作
1. 截图

driver.takeScreenShot(); 获取屏幕截图，返回图片的Base64格式。如果需要截取部分，使用gm等库操作即可。**具体例子参见index.js screenShot() 方法**

2. 浏览器最大化

driver.manage().window().maximize();

3. 浏览器最小化

driver.manage().window().minimize();

4. 前进 **具体例子见index.js  navigate()方法**

Driver.navigate().forward()

5. 后退

Driver.navigate().back()

6. 刷新页面

Driver.navigate().refresh()

7. 跳转到

Driver.navigate().to(‘http://www.baidu.com’);

四、表单操作
1. input 输入内容 element.sendKeys('要输入的内容');
**参见例子 index.js login()方法**
2. radio radio组件实际是多个type="radio"的 input，找到相应的标签，element.click()即可
3. select select组件的操作比较麻烦，selenium对此专门封装了一个类可以使用，具体参见文章 https://blog.csdn.net/huilan_same/article/details/52246012

我会着重讲一下ant框架下，Input、Select、Radio组件的操作:
* ant的表单，每一个表单项，被包裹在类名为.ant-form-item的div下，label的类名为'.col-1'，输入部分的类名为'.col-2'，所以通过 let items = driver.findElements(By.css('.col-2'))，我们可以拿到所有的表单项对应的dom的数组
* 假如第一个表单项是input，第二个是select，第三个是radio
* Input组件，其本质就是一个input框，我们找到第一个表单项中的input元素，给其写入值即可

`let couponNameEl = await items[0].findElement(By.css('input'));`

`await couponNameEl.sendKeys('超级无敌优惠券');`
* Select组件，ant是通过div自己实现的，所以无法使用selenium自带的select类。ant的Select由select框（.ant-select-selection的span）和select下拉项（.ant-select-dropdown-menu的ul）组成，框常在，但下拉项的DOM随着用户点击创建或者销毁。所以我们的操作应该是，先点击select框，然后等待下拉项的DOM产生（使用until方法），再找到对应的下拉项，点击（element.click()）即可。**代码见index.js formOperate()方法**
* Radio组件，选项列表的类名为.ant-radio-group，每一项包裹在label标签下，由于ant的封装，点击这个label即可选中

`let couponTypeEl = await items[2].findElements(By.css('.ant-radio-group label'));`

`await couponTypeEl[1].click();`
