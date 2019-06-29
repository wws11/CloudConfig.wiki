花时间学习了一下SpringCloud的配置中心，官网地址：

https://cloud.spring.io/spring-cloud-config/multi/multi__spring_cloud_config_server.html

对于分布式的配置我不做过多的解释，总结来说就是哪个系统需要什么配置就去提供配置的服务端去读取配置而不需要本地再进行配置，这样的技术就很多，Apollo，XDiamond，Qconf，Disconf比如我们公司用的是Disconf，SpringCloudConfigServer也是这样类似的一个项目。

我自己学习时通过github作为他的服务器，你也可以选择其他的。

实现如下：

1.配置源建立
首先在github上建立一个空的初始仓库,获取SSH协议的地址，如下面这样![](https://img-blog.csdnimg.cn/20190619171135586.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NDEwNjIw,size_16,color_FFFFFF,t_70)
将项目克隆到本地，并且在本地创建文件推上去，文件如上面的application.yml

内容如下：
`    
spring:
  profiles:
    active:
    - dev
---
spring:
  profiles: dev     #开发环境
  application: 
    name: microservicecloud-config-gysoft-dev
---
spring:
  profiles: test   #测试环境
  application: 
    name: microservicecloud-config-gysoft-test
#  请保存为UTF-8格式`