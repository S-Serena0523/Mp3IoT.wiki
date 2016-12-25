### 项目主题:
本项目是一个基于C/S架构的关于环境监测的安卓APP. 包括硬件与软件两大模块. 主要用来监测和收集实时环境参数(比如温度与地理坐标), 将实时数据显示在移动设备上, 并上传于云端. 实现了硬件接口和移动设备的通信和移动设备与云端数据的交互.

### 项目内容: 
* 采用谷歌android的USB accessory接口实时读取传感器数据
* 采用android的volley网络通信库发送异步请求至云端(aliyun ECS), 实时上传监测数据
* APP UI层实现了对历史监测记录的可视化展现及异常值的标注
* 基于springboot微框架开发了一组Restful API和App客户端交互
* Nginx实现请求的转发及负载, Tomcat作为server端容器处理请求

### 作品展示:

(https://github.com/S-Serena0523/Mp3IoTService/tree/master/images)

###Source code:

Server-side: [https://github.com/S-Serena0523/Mp3IoTService]()

Client-side: [https://github.com/S-Serena0523/Mp3IoT/Monitor]()