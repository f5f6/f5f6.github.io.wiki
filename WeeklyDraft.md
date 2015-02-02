原始素材列表，编辑们每期会选出一些内容放入。


# 语言

[Issues2] [同事们关于FP语言讨论](http://f5f6.github.io/2015/01/25/ft-discussion/) - written by SAT

『了哥聊Scala』之如何使用SBT搭建开发工程  – written by Duff

[Getting Start With Sbt](http://aleung.github.io/blog/2014/12/26/getting-start-with-sbt/)
: sbt初学者的快速参考 【Leo】

[Ivy Introduction for Maven User](http://aleung.github.io/blog/2014/12/26/ivy-introduction-for-maven-user/)
: sbt 使用 Ivy 做依赖管理，这里从熟悉 Maven 的用户的角度简单描述一下 Ivy。【Leo】

# 架构

[计划]《程序员必读之软件架构(Software Architecture for Developers)》读书笔记， [codingthearchitecture.com/](http://codingthearchitecture.com/)网站作者 Simon Brown的书， 编码的架构师，一直是我的职业模板。 -- Calvin

# MQ

(针对D字头产品 及 S字头产品的MQ需求)

[计划] MQTT的入门介绍与资料整理 -- Bell Fan

[Dissecting message queues](http://www.bravenewgeek.com/dissecting-message-queues/)
：对ActiveMQ, RabbitMQ, Kafka, Nats, Redis的对比与介绍。 --Bell Fan

[Apache Kafka：下一代分布式消息系统](http://www.infoq.com/cn/articles/apache-kafka)
: 一个特立独行的MQ系统，名字就是卡夫卡， 变成甲壳虫的卡夫卡， 扩展性是它对ActiveMQ， RabbitMQ们骄傲的地方 -- Calvin 

[Kafka深度解析](http://www.jasongj.com/2015/01/02/Kafka%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90/) -- Calvin
   
[淘宝RocketMQ与Apache Kafka对比](https://github.com/alibaba/RocketMQ/wiki/rmq_vs_kafka), 淘宝将scala写的Kafka， 用java又写了一遍。 -- Calvin    
(对阿里的这个MQ的评论：其用Java对Kafka重新根据自己的需求做了再次实现，而对扩展功能并不开源其实是某种意义的剽窃 -- Duff, 放评论部分？)

[nats](http://nats.io/) Go写的消息语言，性能很高， 不过非持久化非事务化， -- Bell Fan

# ESB / API Management

(针对A字头产品)

[计划][Zato ESB](https://zato.io/docs/2.0/)
: Zato自称是Written by pragmatists for pragmatists的ESB(Enterprise Service Bus)。 感觉因为足够晚进场, 它的功能集，的确是我心目中ESB该有的功能集，打算用一片文章专门分析--Calvin

[Node-RED](http://nodered.org/)
: IBM的开源产品，立足于Node.js，自称是“用于连接物联网的可视化工具”, 它让开发人员可以使用一种基于浏览器的流程编辑器, 连接诸多设备、服务和API -- Wenzheng Zhu


## 大数据

(针对C字头产品)

[History of Apache Storm and lessons learned](http://nathanmarz.com/blog/history-of-apache-storm-and-lessons-learned.html)
: Storm作者nathanmarz的夫子自述 -- Calvin

[Getting start with Storm 中文版](http://ifeve.com/getting-started-with-stom-index/) 
: Storm是流式处理大数据的框架, 可处理物联网传感器上传的海量数据, [英文原版](http://it-ebooks.info/book/888/) -- Calvin

[Esper笔记](http://blog.csdn.net/luonanqin/article/category/1557469 ) ,相比四五百页的[官方文档](http://esper.codehaus.org/esper-5.1.0/doc/reference/en-US/html/index.html)，这十几篇笔记相当亲切。

# SOA

（针对S字头产品的模块化计划）

[计划] MicroService的一些文章 -- Calvin

[计划] 互联网公司的富客户端的服务化框架。 -- David?

系统集成模式之一:[标准化模式Normalizer](http://duffqiu.github.io/blog/2015/02/02/integration-pattern-normalizer/)以及[规范化数据流模式](http://duffqiu.github.io/blog/2015/02/02/integration-pattern-canonical-data-model/) – written by Duff

# (X)AAS

(针对S字头产品的(X)AAS 计划)

[Issues2][站在岸上看DEVOPS](http://calvin1978.blogcn.com/articles/devops.html) 
: 项目今年要试水(X)AAS，尝试运维自己的产品，便离不开这几年最热的单词—DEVOPS。 趁还在岸上，理解下DEVOPS。-- written by Calvin

[Issues2][The Twelve-Factor App](http://12factor.net/)
: 介绍了开发 SaaS 应用应该考虑的一些原则，构建轻量化、无依赖，适应于云部署的应用。 【Leo荐】

# Cloud

[计划] Openstack, Docker的一些文章，尤其是网络配置的。

[Virtualbox上修复centos7实例](http://duffqiu.github.io/blog/2015/02/02/fix-centos-virtualbox/) – written by Duff&Junjun

#开发工具

[计划][Jhipster](http://jhipster.github.io/), 对于重复编写领域对象的增删改查的管理应用，不胜其烦的业界一直做着两种努力，一是通过强基类和默认大于配置，使得代码尽量少， 比如RoR； 一就是生成代码。 两者并不互斥，JHipster就是两者最新的结合， 基于 Angular.js　＋Spring Boot的架构， 考虑写成文章。 -- Junxiong/Calvin

[Issues2][PlantUML 简介](http://www.slideshare.net/aleung/plantuml)，slides，需要翻墙访问。【Leo】

#开源硬件
[Arduino](http://neway6655.github.io/open-source%20hardware/2015/01/28/arduino-introduction.html):开源硬件Arduino简介。 -- Neway
# 未分类
[Astral](https://app.astralapp.com/dashboard)
: 当在 GitHub 里收藏（加星）了好多好多的项目后，要查找某个项目就不是那么容易的事情。Astral帮助你用自定义的tag来管理这些项目，还能快速浏览项目的README。 【Leo荐】

[ZenHub](https://www.zenhub.io/)
: ZenHub 提供的 Chrome 浏览器插件，为 GitHub 项目提供看板工具。ZenHub 插件还提供了其他一些便捷的小功能。 【Leo荐】

好像要购买才可以用 --duff

[Hazelcast Split Brain] (http://neway6655.github.io/hazelcast/2014/10/31/hazelcast-split-brain/), Hazelcast脑裂的产生过程及自动恢复分析。 -- Neway