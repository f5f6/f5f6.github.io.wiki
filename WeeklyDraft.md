原始素材列表，编辑们每期会选出一些内容放入。


# 语言

[同事们关于FP语言讨论](http://f5f6.github.io/2015/01/25/ft-discussion/) - written by SAT

[Scala中FP和Imperative的简要对比](http://duffqiu.github.io/blog/2015/02/05/fp-or-imperative-with-scala/) -- Duff

[Sublime入门以及搭建scala开发环境](http://duffqiu.github.io/blog/2015/02/25/sublime-startup/) -- Duff

『了哥聊Scala』之 [Scala2.11版本新特性](http://duffqiu.github.io/blog/2015/03/02/scala211-overview/)  – written by Duff

『了哥聊Scala』之[如何将scala作为script语言来作为调用](http://duffqiu.github.io/blog/2015/03/03/scala-script/) -- 就像我们java代码中调用javacript那样 – written by Duff

- SBT入门

   - 『了哥聊Scala』之[如何使用SBT搭建开发工程](http://duffqiu.github.io/blog/2015/02/10/sbt-for-new-user/) : 一步一步搭建一个SBT的工程  – written by Duff

   - 『了哥聊Scala』之[SBT和Jenkins集成](http://duffqiu.github.io/blog/2015/02/23/integrate-sbt-project-jenkins/) : 一步一步构建自动构建环境 – written by Duff

   - [Getting Start With Sbt](http://aleung.github.io/blog/2014/12/26/getting-start-with-sbt/)
: sbt初学者的快速参考(英文) 【Leo】

   - [Ivy Introduction for Maven User](http://aleung.github.io/blog/2014/12/26/ivy-introduction-for-maven-user/)
: sbt 使用 Ivy 做依赖管理，这里从熟悉 Maven 的用户的角度简单描述一下 Ivy。【Leo】

[函数式编程与大数据](http://www.zhihu.com/question/27630156/answer/37488883)：函数式语言，必须在内存消耗和性能消耗两者之间徘徊，而普通的命令式语言就并不会有这种问题。准确而言，现代编程几乎都是由函数式语言奠定的基础，所有命令式语言的高级功能，比如Java的反射，泛型，Java8的Lambda方程，Ruby的宏，全部都是函数式语言的馈赠。所以你想，当在你心目中，这个世界上最牛逼的东西居然内存和效率都拼不过比它挫的语言模式时，函数式的程序员能不恼怒吗？这恼怒带来了两点：1. 死不认账。函数式程序员绝对不会承认它们的语言效率或内存占用比命令式语言糟糕；2. 拼命改进，最终又为计算机科学做出了无数贡献。 【Leo荐】

[Scala 复杂吗？学习困难吗？](http://www.zhihu.com/question/27332932/answer/36205274) 【Leo荐】

如何学好Scala？请给出一条科学的时间线 [1](http://www.zhihu.com/question/26707124/answer/36404470)/[2](http://www.zhihu.com/question/26707124/answer/36476090) 从命令式编程到函数式编程的转变很大，一开始你不需要非常认真的去学一门函数式语言，只要了解它就好了。知道这一派的风格，慢慢喜欢上这样一个程序世界的分支。最重要的，是用函数式语言写程序的人总会感受到乐趣（fun），所以学习函数式语言是非常值得的——虽然刚开始必定会有很多困难，但非常值得。【Leo荐】

# 架构
[gRPC：Google开源的基于HTTP/2和ProtoBuf的通用RPC框架](http://www.infoq.com/cn/news/2015/03/grpc-google-http2-protobuf) Google的姗姗来迟的RPC框架  --Calvin荐


# MQ

(针对D字头产品 及 S字头产品的MQ需求)

[Dissecting message queues](http://www.bravenewgeek.com/dissecting-message-queues/)
：对ActiveMQ, RabbitMQ, Kafka, Nats, Redis的对比与介绍。 --Bell Fan

[Apache Kafka：下一代分布式消息系统](http://www.infoq.com/cn/articles/apache-kafka)
: 一个特立独行的MQ系统，名字就是卡夫卡， 变成甲壳虫的卡夫卡， 扩展性是它对ActiveMQ， RabbitMQ们骄傲的地方 -- Calvin 

[Kafka深度解析](http://www.jasongj.com/2015/01/02/Kafka%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90/) -- Calvin
   
[淘宝RocketMQ与Apache Kafka对比](https://github.com/alibaba/RocketMQ/wiki/rmq_vs_kafka), 淘宝将scala写的Kafka， 用java又写了一遍。 -- Calvin    
(对阿里的这个MQ的评论：其用Java对Kafka重新根据自己的需求做了再次实现，而对扩展功能并不开源其实是某种意义的剽窃 -- Duff, 放评论部分？)


[NSQ：分布式的实时消息平台](http://www.infoq.com/cn/news/2015/02/nsq-distributed-message-platform)

# ESB / API Management

(针对A字头产品)



## 大数据

(针对C字头产品)

[History of Apache Storm and lessons learned](http://nathanmarz.com/blog/history-of-apache-storm-and-lessons-learned.html)
: Storm作者nathanmarz的夫子自述 -- Calvin

[Getting start with Storm 中文版](http://ifeve.com/getting-started-with-stom-index/) 
: Storm是流式处理大数据的框架, 可处理物联网传感器上传的海量数据, [英文原版](http://it-ebooks.info/book/888/) -- Calvin

[Esper笔记](http://blog.csdn.net/luonanqin/article/category/1557469 ) ,相比四五百页的[官方文档](http://esper.codehaus.org/esper-5.1.0/doc/reference/en-US/html/index.html)，这十几篇笔记相当亲切。



# SOA

（针对S字头产品的模块化计划）

系统集成模式之一:[标准化模式Normalizer](http://duffqiu.github.io/blog/2015/02/02/integration-pattern-normalizer/)以及[规范化数据流模式](http://duffqiu.github.io/blog/2015/02/02/integration-pattern-canonical-data-model/) – written by Duff

# (X)AAS

(针对S字头产品的(X)AAS 计划)



# Cloud
[etcd](https://github.com/coreos/etcd)， coreos提供的类似zookeeper的k/v配置数据存储与发现。个人认为比zookeeper简单，并且提供的api是restful的，不像zookeeper那么晦涩难懂

# 数据库

[MongoDB 3.0 發布](http://www.infoq.com/cn/news/2015/02/mongodb-3-will-release)，新的數據存儲引擎，據說有7-10倍的写操作性能、降低了80%的存储占用空间、降低了高达95%操作开销 --Calvin薦

[AerospikeDB与Redis性能比较](http://www.infoq.com/cn/news/2015/02/aerospikedb-redis-aws-nosql) Aerospike的功能集真的很不錯，就是用的人不多 -- Calvin薦

#开发工具


[Emmet](http://docs.emmet.io/): 号称神级的前端开发工具插件，支持多种编辑器如Eclipse, Notpad++, Sublime... 【Duff荐】

# 未分类

A useful stack on android ([I](http://saulmm.github.io/2015/02/02/A%20useful%20stack%20on%20android%20%231,%20architecture/), [II](http://saulmm.github.io/a-useful-stack-on-android-2-user-interface/)) 
: 以一个demo应用为例，介绍 Android 应用开发中与界面交互相关的技术。 【Leo荐】

[ZenHub](https://www.zenhub.io/)
: ZenHub 提供的 Chrome 浏览器插件，为 GitHub 项目提供看板工具。ZenHub 插件还提供了其他一些便捷的小功能。 【Leo荐】

[Waffle](https://waffle.io/)
: 也是一个将GitHub项目的issue以看板方式管理的工具，跟ZenHub做成Chrome插件的形式不同，Waffle是一个web app。 【Leo荐】

[Linux下通过http/https代理使用SSH](http://duffqiu.github.io/blog/2015/02/26/ssh-proxy-in-linux/) -- Duff

[Practise of Using Graphite](http://neway6655.github.io/graphite/2015/03/24/graphite-usage.html)
: 从一个使用者的角度，记录项目中采用Graphtie收集业务数据时遇到的问题及解决办法 【Neway】

[SSL Revisit](https://slides.com/homerhuang/ssl)
: 严肃的网站必须上HTTPS。掌握了这些SSL知识点，今后配证书再也不用靠猜了！【Homer】

[WebLogic](http://slides.com/homerhuang/weblogic-misc)
: 呃……谈到WebLogic总是有一种淡淡的忧伤。【Homer】

[CoreOS安装指南](http://duffqiu.github.io/blog/2015/03/29/install-coreos/)
： 教你一步一步安装CoreOS   – written by Duff