为了改进部分无码、素人影片的封面裁剪效果，引入了图像识别来检测封面图中的人体/人脸，并据此选择封面的裁剪位置。

配置项中的`ai_engine`用来控制要使用的图像识别方法，可以设置为`baidu`, `cnn`或者`hog`（目前开发完成的只有`baidu`）。分别对应以下方法：
* `baidu`: 百度AI开放平台的人体分析方案
* `cnn`: [face_recognition](https://github.com/ageitgey/face_recognition)的cnn方法
* `hog`: [face_recognition](https://github.com/ageitgey/face_recognition)的hog方法

之前实现的OpenCV方案，由于默认数据集的识别效果不好，而且素人、无码影片封面普遍存在水印、马赛克、图片角度不正等情况，进一步导致识别准确度降低，因此计划弃用

## 如何使用百度AI开放平台进行进行人体分析

**注意：**
* **百度AI开放平台要求用户完成实名认证。通常百度会赠送一定免费配额，但可能根据使用量而产生费用**

  （目前配额是10000次，有效期一年，具体以百度为准）
* **此外，百度AI开放平台可能记录相关服务的日志等。请确认你启用百度相关的服务前已知悉并接受百度的服务条款、审查规定以及其他相关要求**
* **本项目不提供对百度所提供的服务的任何担保，仅提供以学习为目的的软件功能。与百度AI开放平台相关的功能默认关闭，需要由用户自行开启**

1. 申请百度AI开放平台的账号
可以参考 [百度经验](https://jingyan.baidu.com/article/39810a23cbd6a5f737fda625.html)
2. 创建`人体分析`应用
3. 将配置文件中的`ai_engine`设置为`baidu`
4. 将应用的`AppID`, `API Key`和`Secret Key`分别填入配置文件中对应的条目
![BaiduAiPlatform](https://raw.githubusercontent.com/Yuukiy/JavSP/master/image/baidu_aip.png)

注：为了避免重复请求，软件会在本地缓存已经识别过的图片的AI分析结果，结果保存在`JavSP.exe`所在目录下的`data`文件夹内，缓存文件名为`baidu_aip.cache.json`。最好不要删除此文件，否则会导致所有图片都需要重新发到百度服务器进行分析。

如果你有保存多个配置的需求（例如有码影片和无码影片使用不同的整理规则），也建议只保留一个`JavSP.exe`，通过命令行参数来指定不同的配置文件，这样的话缓存结果是共用的。

## 效果预览
公开Wiki不宜放裸露的图片，因此选取了一些不同类型的正常图片作为效果演示

以下为带有调试标记的效果图，实际运行中会根据红框线裁剪成poster海报，不会带有调试标记

* 单人

  [[img/yuukiy-1_poster.jpg]]

* 竖版

  [[img/yuukiy-2_poster.jpg]]

* 带动作

  [[img/yuukiy-3_poster.jpg]]

* 多人

  [[img/FC2-2689543_poster.jpg]]

* 非常规封面

  [[img/hyouka_poster.jpg]]

