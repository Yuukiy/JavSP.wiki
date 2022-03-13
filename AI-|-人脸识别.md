为了改进部分无码、素人影片的封面裁剪效果，引入了图像识别来检测封面图中的人体/人脸，并据此选择封面的裁剪位置。

预计支持以下人脸检测方法：
* 百度AI开放平台的人体分析方案
* face recognition的cnn方法
* face recognition的hog方法

## 如何使用百度AI开放平台进行进行人体分析

**注意：**
* **百度AI开放平台要求用户完成实名认证。通常百度会赠送一定免费配额，但可能根据使用量而产生费用。**
* **此外，百度AI开放平台可能记录相关服务的日志等。请确认你启用百度相关的服务前已知悉并接受百度的服务条款、审查规定以及其他相关要求。**
* **本项目不提供对百度所提供的服务的任何担保，仅提供以学习为目的的软件功能。与百度AI开放平台相关的功能默认关闭，需要由用户自行开启。**

1. 申请百度AI开放平台的账号
可以参考 https://jingyan.baidu.com/article/39810a23cbd6a5f737fda625.html 
2. 创建人体识别的应用
3. 将应用的`AppID`, `API Key`和`Secret Key`分别填入配置文件中对应的条目
![BaiduAiPlatform](https://raw.githubusercontent.com/Yuukiy/JavSP/master/image/baidu_aip.png)
