# API设计概述
Growler开源项目的API采用RESTful风格，严格遵守RESTful风格实现。

# RESTful介绍
Representational State Transfer，简称REST，是Roy Fielding博士在2000年他的博士论文中提出来的一种软件架构风格。  
REST比较重要的点是**资源**和**状态转换**。
* **资源**，就是网络上的一个实体，或者说是网络上的一个具体信息。它可以是一段文本、一张图片、一首歌曲、一种服务，总之就是一个具体的实在。
* **"状态转换"**，则是把对应的HTTP协议里面，四个表示操作方式的动词分别对应四种基本操作：

  * GET，用来浏览(browse)资源
  * POST，用来新建(create)资源
  * PUT，用来更新(update)资源
  * DELETE，用来删除(delete)资源

  不常用动词：
  * PATCH（UPDATE）：在服务器更新资源（客户端提供改变的属性）。
  * HEAD：获取资源的元数据。
  * OPTIONS：获取信息，关于资源的哪些属性是客户端可以改变的。
![](https://github.com/little-sparkle/growler/blob/gh-pages/doc/static/images/restful.png)
