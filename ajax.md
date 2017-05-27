## 一、ajax是什么？
### 1、ajax介绍
- （1）asynchronouse javascript and xml：异步的javascript和xml。
- （2）是7种技术的综合，它包含了七个技术：javascript、xml、xstl、xhtml、dom、xmlhttprequest、css,ajax是一个粘合剂。
- （3）2005年提出，2006、2007年迅速发展。
- （4）是一个与服务器语言无关的技术，既可以使用在php，也可以使用在，javaee、.net、asp...网站，数据从服务端拿回来，是跑在客户端的。

### 2、为什么会如此流行，解决了很多其他技术无法解决的问题，如：
- （1）页面无刷新的动态数据交换
   - 传统的客户端和服务端响应方式缺点：
   - a、数据是整体提交。
   - b、整个页面有刷新。
   - c、用户体验不好。
   - d、占带宽。

- （2）局部刷新页面（验证用户名唯一）
   - 传统方式：一个请求对应一个响应，他们是同步机制。
   

- （3）界面的美观（增强用户体验）

- （4）对数据库的操作

- （5）可以返回简单的文本格式，也可以返回xml文件格式，json数据格式

- 补充知识：不用刷新整个页面便可与服务器通讯的方式：（无刷新数据交换技术有以下）
  - Flash。
  - Java applet。
  - 框架：如果使用一组框架构造了一个网页，可以只更新其中一个框架，而不必惊动整个页面。
  - 隐藏的iframe。
  - XMLHttpRequest，该对象是对JavaScript的一个扩展，可使网页与服务器进行通信，是创建Ajax应用的最佳选择，实际上通常把Ajax当成XMLHttpRequest对象（ajax引擎）的代名词。

### ajax原理图
- 1、谁在用ajax
  - google mail
  - google map
  - google calender
  - 各大银行网站的股票、基金、黄金实时更新
  - 各大门户网站（新浪、搜狐、网易、淘宝...）数据动态更新。

- 2、ajax典型的应用场景
  - （1）动态加载数据，按需取得数据。（树形菜单、联动菜单...）
  - （2）改善用户体验。（输入内容前提示、带进度条文件上传...）
  - （3）电子商务应用。（购物车、邮件订阅）
  - （4）访问第三方服务。（访问搜索服务、rss阅读器）
  - （5）数据的局部刷新。

## 二、ajax几个经典案例

### 1、无刷新验证用户名（get）

- 在用户注册时：

（1）传统的方法是把用户填写的所有信息都提交到服务器，如果用户名重复，就会出现异常。 

（2）如果使用ajax我们可以只提交用户名，确认用户名是否存在，再让用户点击注册。

（3）参考ajax原理图来做。（4条线）

- 使用get方式发出请求，如果提交的用户名不变化，浏览器将不会真的发请求，而是从缓存取数据，用户名没变化，就认为url没变化。
  - 解决方法：
  - 1、url后带一个总是变化的参数，比如当前时间。

  ` var url = "/ajax-study/registerProcess.php?mytime="+new Date()+"&username="+$("username").value;`

  - 2、在服务器回送结果的时候，禁用缓存。

 `// 这里两句话很重要，第一句话告诉浏览器返回的数据是xml格式
    header("Content-Type: text/xml;charset=utf-8");
    // 告诉浏览器不要缓存数据
    header("Cache-Control: no-cache");`

### 2、ajax的post方式请求
- 在前面代码修改一下
- url上不用再带数据，可以重新定义如：var data
- send（data）
- 还有一句话，这句话必须要：myXmlHttpRequest.setRequestHeader("Content-Type","application/x-www-form-urlencoded");
- 实际开发用post比较好。1、可以发送的数据比较大。 2、各种浏览器的乱码都被处理了。
- registerProcess.php关键代码：$username=$_POST['username'];

### 3、返回数据格式
- （1）ajax可以在php项目，java ee项目，.net项目使用，在服务器端的业务逻辑层使用何种服务器端语言都可以。
- （2）从服务器端接收数据的时候，那些数据必须以浏览器能够理解的格式来发送，服务器端的编程语言一般如一下3种格式返回数据：
  - Text(又称html格式)
  - XML
  - JSON

- （3）返回HTML格式
   - HTML由一些普通文本组成，如果服务器通过XMLHttpRequest发送HTML，文本将存储在responseText属性中。
   - 不必从responseText属性中读取数据，它已经是希望的格式，可以直接将它插入到页面中。
   - 插入HTML代码最简单的方法是更新这个元素的innierHTML属性。
   - 优点：（a）从服务器端发送的HTML代码在浏览器端不需要用javascript进行解析。 （b）html的可读性好。 （c）html代码块与innerHTML属性搭配，效率高。
   - 缺点：（a）若需要通过ajax更新一篇文档的多个部分，HTML不合适。 （b）innerHtml并非dom标准。

- （4）返回XML数据
  - 前面的案例是返回Text数据
  - `// 这里两句话很重要，第一句话告诉浏览器返回的数据是xml格式`
    `// header("Content-Type: text/xml;charset=utf-8");`
    `// // // 告诉浏览器不要缓存数据`
    `// header("Cache-Control: no-cache");`
  - 优点：（a）XML是一种通用的数据格式。 （b）不必把数据强加到已定义好的格式中，而是要为数据自定义合适的标记。 （c）利用DOM可以完全掌握文档。
  - 缺点：（a）如果文档来自于服务器，就必须得保证文档含有正确的首部信息，若文档类型不正确，那么responseXML的值将是空的。 （b）当浏览器接收到长的XML文件后，DOM解析可能会很复杂。

- （5）javascript的dom编程
  - xml dom
  - html dom
  - 浏览器：处理（）{ 对返回的xml数据处理[xml dom]，对html元素编程[html dom]。}

- （6）Json格式快速入门案例
   - json只是一种文本字符串。他被存储在responseText属性中。
   - 为了读取存储在responseText属性中的json数据，需要根据JavaScript的eval语句。函数eval会把一个字符串当做他的参数，然后这个字符串会被当作JavaScript代码来执行，因为json的字符串就是由JavaScript代码构成的，所以它本身是可执行的。
   - 
