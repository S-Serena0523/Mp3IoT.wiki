### 项目主题:
本项目是一个基于C/S架构的关于实时环境监测的安卓APP.主要针对极地环境中的用户们在可能没有网络的情况下依旧能够获取实时环境参数，了解当下气候状况。该APP包括硬件与软件两大模块. 主要用来监测和收集实时环境参数(比如温度与地理坐标), 将实时数据显示在移动设备上, 并上传于云端. 实现了硬件接口和移动设备的通信和移动设备与云端数据的交互.

### 项目内容: 
* 采用谷歌android的USB accessory接口实时读取传感器数据
* 采用android的volley网络通信库发送异步请求至云端(aliyun ECS), 实时上传监测数据
* APP UI层实现了对历史监测记录的可视化展现及异常值的标注
* 基于springboot微框架开发了一组Restful API和App客户端交互
* Nginx实现请求的转发及负载, Tomcat作为server端容器处理请求

### 作品展示:

- 作品实体展示照片

![作品实体展示照片](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image1.png)

- 数据流向图

![数据流向图](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image4.PNG)

- 服务端整体架构图

![服务端整体架构图](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/service_architecture.png)

- MySQL数据存储字段

![MySQL数据存储字段](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image14.png)

- 安卓APP图标展示

![安卓APP图标展示](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image19.png)

- 安卓APP的UI展示

![安卓APP的UI展示](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image20.png)

- 实时数据展示

![实时数据展示](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image21.png)

- 实时环境数据上传至云端数据库（阿里云）

![实时环境数据上传至云端数据库（阿里云）](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image22.png)

- 实时数据曲线图展示 (起始时间)

![实时数据曲线图展示 (起始时间)](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image25.png)

- 实时数据曲线图展示 (时间在增长)

![实时数据曲线图展示 (时间在增长)](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image24.png)

- 实时数据曲线图展示 (时间继续延长)

![实时数据曲线图展示 (时间继续延长)](https://raw.githubusercontent.com/S-Serena0523/Mp3IoTService/master/images/image23.png)

### 源码:


[Server-side](https://github.com/S-Serena0523/Mp3IoTService)

[Client-side](https://github.com/S-Serena0523/Mp3IoTMonitor)