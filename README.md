智慧火灾检测-室内场景火焰与烟雾目标检测数据集
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/23371d36d7914fc5a8fd551cc3641a7b.png)

数据集面向室内火灾预警、火焰定位和烟雾目标检测任务，包含真实室内环境中的火焰与烟雾图像，并提供边界框标注和标准训练、验证、测试划分。样本可用于消防视觉预警、监控视频分析和轻量化检测模型训练。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a491cbe215784479b3f1ea21f899b925.png)


图像总量：5,000张
训练集：3,500张
验证集：750张
测试集：750张
类别数量：2类
类别内容：Fire、Smoke
标注类型：目标检测边界框![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/60c354409ba1413d9fa6a8b2bdcd73e8.png)

数据体积：约200.55M![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6fee69514aad4eb481fc6327626821cf.png)

适用任务：火焰检测、烟雾检测、室内消防预警、监控视觉分析![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e4fa236f85844a8bb523f7a94332fb64.png)
# 室内场景火焰与烟雾目标检测数据集
## 数据集参数表
|项目|详情|
| ---- | ---- |
|数据集名称|室内场景火焰与烟雾目标检测数据集|
|图像总数量|5000张|
|训练集|3500张|
|验证集|750张|
|测试集|750张|
|类别总数|2类|
|类别标签|Fire（火焰）、Smoke（烟雾）|
|标注方式|目标检测边界框标注|
|数据大小|约200.55M|
|适用任务|火焰检测、烟雾检测、室内消防预警、监控视觉分析|

## yaml配置文件 data.yaml
```yaml
names:
  0: Fire
  1: Smoke
```

## YOLOv11n 训练代码 train.py
```python
from ultralytics import YOLO

if __name__ == '__main__':
    model = YOLO("yolo11n.pt")
    train_result = model.train(
        data="data.yaml",
        epochs=30,
        imgsz=640,
        batch=8,
        device=0,
        workers=0
    )
```

## 推理代码 predict.py
```python
from ultralytics import YOLO

model = YOLO("runs/detect/train/weights/best.pt")
results = model.predict(source="test.jpg", save=True)
```

## 关键词
室内火灾检测，火焰烟雾识别，消防预警，监控火情检测，YOLO目标检测

## 应用场景
1. 商场、仓库、机房室内智能消防监控，火情自动告警
2. 居家、地下室安防摄像头火焰烟雾识别预警
3. 轻量化嵌入式火情检测算法研发
4. 消防应急仿真实验、学术研究模型训练
5. 老旧楼宇视频消防智能巡检系统开发

