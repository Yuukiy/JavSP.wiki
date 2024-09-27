为了改进部分无码、素人影片的封面裁剪效果，引入了图像识别来检测封面图中的人体/人脸，并据此选择封面的裁剪位置。

配置项中的`summarizer.cover.crop.engine`用来控制要使用的图像识别方法，可以设置为`null`或者`slimeface`。分别对应以下方法：
* null: 直接剪裁封面的右半侧
* slimeface: [slimeface](https://github.com/glyh/slimeface)，[libfacedetect](https://github.com/ShiqiYu/libfacedetection/tree/master)的wrapper。

### Default

如果只使用默认的剪裁方法，可以如下设置：
```yaml
      engine: null
```

### Slimeface

如果使用slimeface，可以如下设置：
```yaml
      engine: 
        name: slimeface
```