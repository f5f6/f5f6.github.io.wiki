
# DevOps

为今年的XXXAsService 预热

- [关于DevOps你必须知道的11件事](http://www.infoq.com/cn/articles/11devops)
- [DevOps ≠ Chef/Puppet](http://www.infoq.com/cn/articles/devops-is-not-equal-chef-puppet)
- [DevOps的各个阶段](http://www.infoq.com/cn/articles/wide-range-devops)

# 技术雷达

[Thoughtworks技术雷达历年A-Z整理版](http://www.thoughtworks.com/radar/a-z)，thoughtworks的雷达升级了，不止是一期期的PDF，还可以在线上查看历年所有的item及其评价的变迁。

# 语言

[Nashorn——在JDK 8中融合Java与JavaScript之力](http://www.infoq.com/cn/articles/nashorn) JDK8的新JavaScript引擎据说是JDK6时的2-10倍，另外Avatar.js可以在Java里跑Node.js及其类库， 然后Node.js里又再调用Java的类库。 --Calvin

# MQ

[Dissecting message queues](http://www.bravenewgeek.com/dissecting-message-queues/)
：对ActiveMQ, RabbitMQ, Kafka, Nats, Redis的对比与介绍。 --Bell Fan

[Apache Kafka：下一代分布式消息系统](http://www.infoq.com/cn/articles/apache-kafka)
: 一个特立独行的MQ系统，名字就是卡夫卡， 变成甲壳虫的卡夫卡， 扩展性是它对ActiveMQ， RabbitMQ们骄傲的地方 -- Calvin    
[淘宝RocketMQ与Apache Kafka对比](https://github.com/alibaba/RocketMQ/wiki/rmq_vs_kafka), 淘宝将scala写的Kafka， 用java又写了一遍。 -- Calvin    
对阿里的这个MQ的评论：其用Java对Kafka重新根据自己的需求做了再次实现，而对扩展功能并不开源其实是某种意义的剽窃 -- Duff

[nats](http://nats.io/) Go写的消息语言，非持久化非事务化所以性能很高 -- Bell Fan

# ESB
#素材集合


[Zato ESB](https://zato.io/docs/2.0/)
: Zato自称是Written by pragmatists for pragmatists的ESB(Enterprise Service Bus)。 感觉因为足够晚进场, 它的功能集，的确是我心目中ESB该有的功能集， 不同于已没听什么人用的ServiceMix，也不同于类库级别的Apache Camel： [中文教程](http://www.infoq.com/cn/articles/zato)，[官方教程](https://zato.io/docs/2.0/tutorial/01.html) -- Calvin

#开发工具

[Jhipster](http://jhipster.github.io/), 对于重复编写领域对象的增删改查的管理应用，不胜其烦的业界一直做着两种努力，一是通过强基类和默认大于配置，使得代码尽量少， 比如RoR； 一就是生成代码，用户设定领域对象的属性，生成从前到后全套的管理功能。 两者并不互斥，JHipster就是两者最新的结合， 基于 Angular.js　＋Spring Boot的架构。 -- Junxiong/Calvin

#架构实例

[亿级用户下的新浪微博平台架构](http://mp.weixin.qq.com/s?__biz=MzA4ODAyOTI4Ng==&mid=201317014&idx=1&sn=51d985f13d2d22f7c49654ef7cda0167)
: 哇，新年第一分钟发送微博808298条......等等，也才1.3万TPS嘛 -- Calvin

# MicroService

MicroService的一些文章

## 大数据

[History of Apache Storm and lessons learned](http://nathanmarz.com/blog/history-of-apache-storm-and-lessons-learned.html)
: Storm作者nathanmarz的夫子自述 -- Calvin

## 未成熟素材
[InfluxDB](http://influxdb.com/), 用Go编写，Graphite的挑战者，等它成熟了再推介


