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
* getEnv方法