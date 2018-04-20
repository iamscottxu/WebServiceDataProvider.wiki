如果要连接到WebService，首先需要创建 Connection 类的实例，这个类在 Scottxu.WebServiceDataProvider 命名空间中，该类的构造方法具有以下四个重载：

````C#
public Connection(string url, bool useDefaultCredentials);
public Connection(string url, string userName, string password);
public Connection(string url, string userName, string password, string domain);
public Connection(string connectionString);
````

参数说明：
* **url** 要连接的WebService的地址，如： “http://www.example.com/Test.asmx”  
* **useDefaultCredentials** 此站点是否使用默认身份认证，默认为true，如果为false将不会尝试使用Windows身份认证
* **userName** 连接使用的用户名，格式为“用户名”或者“用户名@域”，如格式果为后者，传入domain参数
* **password** 连接使用的密码
* **domain** 要连接的域
* **connectionString** 连接使用的连接字符串，为Json格式

***

* **上一节：[简介](https://github.com/iamscottxu/WebServiceDataProvider/wiki/简介)**
* **下一节：[获取WebService的简介、方法、方法说明和参数](https://github.com/iamscottxu/WebServiceDataProvider/wiki/获取WebService的简介、方法、方法说明和参数)**