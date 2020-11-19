**# # IOS - Shadowrocket (小火箭) 使用教程**

**## ### 简介**

 Shadowrocket是ios平台上较早出现的支持SSR协议的客户端，坊间称之为“小火箭”。

软件的界面直观，上手难度低。

整理此文档时的系统环境：

iPhone 7 plus （美版）128G / iPhone os12.4.1 (16G102)
Shadowrocket 2.1.61（1052）

此文档适用于：[NSFWCloud](https://nsfwcloud.com/auth/register?code=ym7L)

文档中的某些内容可能随软件版本迭代而失效。



**## ### 下载安装**

小火箭在中国大陆已被下架，请使用非国区账号在AppStore下载。

参考价格：2.99＄

NSFWCloud　vip2年付及以上免费提供账号下载。



**## ### 快速上手**



**## #### 添加服务器**

**### ###### **A.在无订阅链接的情况下：****

小火箭支持多种方式添加节点。

  ### **1） 扫码导入（推荐）**

如果你有节点的二维码，可直接点击小火箭左上角的扫码按钮，软件可自动识别并添加。


![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008203927665.png)


###   **2）复制节点连接导入**

节点链接通常以 ssr://  或者 vmess:// 这类的字符为开头，后面又跟着很多字符。我们直接
复制节点链接，打开小火箭，软件会自动侦测剪贴板内容并识别节点信息，弹窗询问是否保
存，点击确认即可。



###   **3）手动添加服务器信息**

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008204959582.png)
如图，根据自己掌握的节点信息，一次填写即可~



**## ## ###### B.有订阅链接的情况下（推荐）:**

请预先登陆机场官网，在官网首页的底部点击一键导入Shadowrocket按钮。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008205359242.png)



如果一键导入失效，请复制SSR或者V2Ray订阅链接。

打开Shadowrocket，点击右上角的 + 按钮

在新页面中，选择【类型】为Subscribe

在URL一栏中粘贴自己的订阅链接，备注一栏可随意填写。

Shadowrocket会从订阅服务器自行获取订阅信息并添加节点到本地。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008205824292.png)![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008205854321.png)![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008210028539.png)



**### **#### **启动服务******

在上面的步骤中，已完成基本设置。

此时点击【连通性测试】，在若干秒之后，节点的右侧会有数值显示。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008210257557.png)![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008210425912.png)


建议选择一个延迟较低的节点后打开右上角的开关进行连接。

（ps：此延迟与网速并无关系）

如果是第一次使用，则会提示需要添加VPN连接。

此时点击Allow后按照系统提示操作，验证密码或Touch ID。

之后会自动返回到Shadowrocket界面并启用服务。



**## ### 进阶使用**



**### #### 设置分流模式**

 【全局路由】选项建议设置为默认的 配置 以实现自动分流功能，不影响国内服务的连接。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008210840698.png)



**### #### 添加第三方分流规则**

点击软件底部的【配置】，再点击右上角 + ，将以下配置文件地址粘贴进去

（正常情况下软件能自行识别并导入）并点击【下载】。

Ihie1大佬提供的规则：

```
https://raw.githubusercontent.com/lhie1/Rules/master/Shadowrocket/Complete.conf
```

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008213307134.png)![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008213323475.png)
点击下载好的远程文件，选择【使用配置】。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008213414124.png)



**## #### 场景模式**

有时候我们会遇到这类情况：当路由器已经挂载了科学上网的环境，那么如何让小火箭在

该网络环境下的连接走直连？而当我们在其他不提供科学上网环境的情况下继续走小火箭

的代理呢？

这是，使用场景功能，即可轻松解决。

小火箭首页——点击全局路由——设置——场景——添加一个场景，其中SSID设置为已经

挂载科学上网的路由器WIFI名称，路由模式选择直连即可。



**## #### 按需求连接**

按需求连接，就是当你试图连接被屏蔽的网站时，小火箭会自行打开并运行。

如图，点击下方的【设置】，找到【按需求连接】打开开关即可。

![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008213655947.png)![](https://github.com/Mints777/image/blob/Mints777-patch-%E8%AF%B4%E6%98%8E/image-20201008213716405.png)




**## #### 关于分流规则**

貌似目前能使用的分流规则已经为数不多了

如果有知道其他适用于小火箭规则的朋友

咱个人是希望你能联系我，为之后看到该教程的萌新提供更为丰富的分流规则~

Ihie1大佬的github：https://github.com/lhie1/Rules/tree/master

https://raw.githubusercontent.com/w37fhy/QuantumultX/master/shadowrocket_diy.conf

https://raw.githubusercontent.com/lhie1/Rules/master/Shadowrocket/Complete.conf

去广告＋白名单：https://git.io/JfI1Z

去广告＋黑名单：https://git.io/JfIXs
