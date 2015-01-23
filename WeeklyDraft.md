原始素材列表，编辑们每期会选出一些内容放入。

# DevOps for (x)aas

为今年的(XXX)AsService 预热, 聚合成一篇文章，会加上自己的分析。-- calvin

- [关于DevOps你必须知道的11件事](http://www.infoq.com/cn/articles/11devops)
- [DevOps ≠ Chef/Puppet](http://www.infoq.com/cn/articles/devops-is-not-equal-chef-puppet)
- [DevOps的各个阶段](http://www.infoq.com/cn/articles/wide-range-devops)

# 语言

『了哥聊Scala』之如何使用SBT搭建开发工程  – written by Duff

[Getting Start With Sbt](http://aleung.github.io/blog/2014/12/26/getting-start-with-sbt/)
: sbt初学者的快速参考 【Leo】

[Ivy Introduction for Maven User](http://aleung.github.io/blog/2014/12/26/ivy-introduction-for-maven-user/)
: sbt 使用 Ivy 做依赖管理，这里从熟悉 Maven 的用户的角度简单描述一下 Ivy。【Leo】

# MQ

[Dissecting message queues](http://www.bravenewgeek.com/dissecting-message-queues/)
：对ActiveMQ, RabbitMQ, Kafka, Nats, Redis的对比与介绍。 --Bell Fan

[Apache Kafka：下一代分布式消息系统](http://www.infoq.com/cn/articles/apache-kafka)
: 一个特立独行的MQ系统，名字就是卡夫卡， 变成甲壳虫的卡夫卡， 扩展性是它对ActiveMQ， RabbitMQ们骄傲的地方 -- Calvin    
[淘宝RocketMQ与Apache Kafka对比](https://github.com/alibaba/RocketMQ/wiki/rmq_vs_kafka), 淘宝将scala写的Kafka， 用java又写了一遍。 -- Calvin    
对阿里的这个MQ的评论：其用Java对Kafka重新根据自己的需求做了再次实现，而对扩展功能并不开源其实是某种意义的剽窃 -- Duff

[nats](http://nats.io/) Go写的消息语言，非持久化非事务化，性能很高 -- Bell Fan

# ESB/API Management

[Zato ESB](https://zato.io/docs/2.0/)
: Zato自称是Written by pragmatists for pragmatists的ESB(Enterprise Service Bus)。 感觉因为足够晚进场, 它的功能集，的确是我心目中ESB该有的功能集， 不同于已没听什么人用的ServiceMix，也不同于类库级别的Apache Camel： [中文教程](http://www.infoq.com/cn/articles/zato)，[官方教程](https://zato.io/docs/2.0/tutorial/01.html) 打算专门写一篇日志，分析ESB该有什么功能集--Calvin

[Node-RED](http://nodered.org/)
: IBM的开源产品，立足于Node.js，自称是“用于连接物联网的可视化工具”, 它让开发人员可以使用一种基于浏览器的流程编辑器, 连接诸多设备、服务和API -- Wenzheng Zhu

#开发工具

[Jhipster](http://jhipster.github.io/), 对于重复编写领域对象的增删改查的管理应用，不胜其烦的业界一直做着两种努力，一是通过强基类和默认大于配置，使得代码尽量少， 比如RoR； 一就是生成代码。 两者并不互斥，JHipster就是两者最新的结合， 基于 Angular.js　＋Spring Boot的架构。 -- Junxiong/Calvin

[PlantUML 简介](http://www.slideshare.net/aleung/plantuml)，slides，需要翻墙访问。【Leo】

#架构实例

[亿级用户下的新浪微博平台架构](http://mp.weixin.qq.com/s?__biz=MzA4ODAyOTI4Ng==&mid=201317014&idx=1&sn=51d985f13d2d22f7c49654ef7cda0167)
: 一眼看去都是DIY开发的系统，有空再看看有什么值得学习的地方 -- Calvin

# MicroService

MicroService的一些文章

## 大数据

[History of Apache Storm and lessons learned](http://nathanmarz.com/blog/history-of-apache-storm-and-lessons-learned.html)
: Storm作者nathanmarz的夫子自述 -- Calvin

[Getting start with Storm 中文版](http://ifeve.com/getting-started-with-stom-index/) 
: Storm是流式处理大数据的框架, 可处理物联网传感器上传的海量数据, [英文原版](http://it-ebooks.info/book/888/) -- Calvin


# 未分类

[The Twelve-Factor App](http://12factor.net/)
: 介绍了开发 SaaS 应用应该考虑的一些原则，构建轻量化、无依赖，适应于云部署的应用。 【Leo荐】

[Astral](https://app.astralapp.com/dashboard)
: 当在 GitHub 里收藏（加星）了好多好多的项目后，要查找某个项目就不是那么容易的事情。Astral帮助你用自定义的tag来管理这些项目，还能快速浏览项目的README。 【Leo荐】

[ZenHub](https://www.zenhub.io/)
: ZenHub 提供的 Chrome 浏览器插件，为 GitHub 项目提供看板工具。ZenHub 插件还提供了其他一些便捷的小功能。 【Leo荐】

好像要购买才可以用 --duff
