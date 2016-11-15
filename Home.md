KiteQ ![image](https://github.com/blackbeans/kiteq/blob/master/doc/logo.jpg)
=======

基于go+protobuff实现的多种持久化方案的mq框架

#### 简介
    * 基于zk/etcd维护发送方、订阅方、broker订阅发送关系、支持水平、垂直方面的扩展
    * 基于与topic以及第二级messageType订阅消息
    * 基于mysql、文件存储方式多重持久层消息存储
    * 保证可靠异步投递
    * 支持两阶段提交分布式事务
    * 自定义group内的Topic级别的流控措施，保护订阅方安全
    * kiteserver的流量保护
    * 客户端连接上报系统预热时间，根据预热时间逐步放量推送消息
    * Client Supported：Java、Go、CPP、PHP

#### 工程结构
    kiteq/
    ├── README.md
    ├── conf              配置信息
    ├── log               log4go的配置
    ├── build.sh          安装脚本
    ├── doc               文档
    ├── handler           KiteQ所需要的处理Handler
    ├── kiteq.go          KiteQ对外启动入口        
    └── server             KiteQ的Server端组装需要的组件

##### Client Supported：

[Go-Client](https://github.com/blackbeans/kiteq-client-go)

[Java-Client](https://github.com/blackbeans/kiteq-client-java)

[PHP-Client](https://github.com/blackbeans/kiteq-client-php)

[CPP-Client](https://github.com/quguangjie/kiteq-client-cpp)


#### Donate


![image](https://github.com/blackbeans/kiteq/blob/master/doc/qcode.png)


#### Contact us 

Mail: blackbeans.zc@gmail.com

QQ: 136448723

QQ Group: 139685004(Kiteq实战群)


