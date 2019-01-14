# HARParser
负责解析har导出，只解析指定序列号的单个请求，基本用法:
``` csharp
   var har=new HARParser(@"d:/1.har"); 
   var cpDic=new Dictionary<string,string>(har.postParmas);
   cpDic["par1"]="222";
   har.repeat(har.getEnv(null),cpDic);
```
HARParser 依赖于 [EasyHttp](https://github.com/EasyHttp/EasyHttp/) 库进行重发，代码中对EasyHttp 代码进行修改，原库对cookies使用过于严谨，必须创建CookieContainer后不断加入新cookie，官方原生也是可以addextraheader进行cookie投设置，因此改造easyhttp 改造，在 HttpRequest.cs/SetupHeader 方法，修改成以下代码
``` csharp
    if(!PersistCookies || cookieContainer == null)
                cookieContainer = new CookieContainer();
```
* 构造函数兼容路径和har的json，解析后get方法的查询参数放到queryString，post方法的表单参数放到了postParmas，是kv都是字符的字典。
* getEnv方法会将har中的指定请求头（默认有一些常见头）生成新httpclient或者添加到你传入的httpclient(当然不是很建议你事先生成)
* repeat 方法支持get和post的重发，用传入的httpclient生成url（同har中的url），发送对应数据/你传入第二个参数构造query或者body
# Ini
ini的解析文件来自 [Enichan/Ini](https://github.com/Enichan/Ini)
# TimeInterval
负责定时执行某个任务,整个流程如下：
* 判断是否是开始前,如果是,检查是否有开始前委托,有则运行,等待X时间
* 开始后检查是否有主体运行前委托,有则运行,然后运行主体委托,结束后判断是否结束
* 未结束则等待X时间

以开始前运行情况为例,如下流程:
![图1](https://raw.githubusercontent.com/nowind/staticfile/master/pngWiki1.png)

委托原型为 int RunnerFunc(object a) 输入变量a是run函数的参数,返回值控制是否结束,负值则退出,0则使用原实例的等待时间,正数则使用这个等待时间,单位为毫秒.

# MultiTask
对标业务模型为多账号在同一时间并发请求,该类启动一个管理主TimeInterval,并为每个任务建一个TimeInterval,他们的开始时间都相同.主TimeInterval只具备管理作用,不会对执行你设置的各种委托,委托则交给各任务TimeInterval完成.

# AsyRichEdit
系统自带控件RichTextBox的代理类,方便在线程中操作日志输出到UI线程的RichTextBox内

# VerCodeBox
不仅仅是PictureBox 的代理类,主要实现验证码输出到PictureBox 或者 内存流

例子: HARParser VerCodeBox 验证码识别 联合
``` csharp
	var hc=har.genEnv();
	hc.StreamResponse=true;
	hc.Get(someurl);
	vcb.show(hc); //vcb is a VerCodeBox instance
	MemoryStream ms1=vcb.getImgMem();
	byte[] buffer= ms1.ToArray();
        VerCode.GetImageFromBuffer(buffer,(int)ms1.Length,Result)
```