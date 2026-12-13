<p><h1 align="center">20.基于ssm的蛋糕商城管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于 SSM 的蛋糕商城管理系统，前端 JSP + jQuery + Bootstrap，后端 SpringMVC + Spring + MyBatis，角色分为用户与管理员。管理员在后台维护商品、类目、推荐位、订单与客户；用户浏览精选推荐和分类商品，加入购物车后填写收货信息并在线支付，支持订单状态跟踪与继续支付。

### 访问与账号

- 首页地址：http://localhost:8080/index/index
- 用户登录：http://localhost:8080/index/login?flag=-1
  - 用户：1 / 密码：1
- 管理员登录：http://localhost:8080/admin/login.jsp
  - 管理员：1 / 密码：1

### 技术实现

- 前端：JSP、jQuery、Bootstrap
- 后端：SpringMVC、Spring、MyBatis
- 核心代码模块：IndexController、UserController、AdminController；Service/DAO 包含 GoodsService、ItemsDao、OrdersDao、TypesDao、TopsDao、UsersDao、AdminsDao；工具类 UploadUtil、SafeUtil、PageUtil。

### 主要功能

#### 管理员：

- 订单管理：订单列表、全部订单、未付款/已付款/配送中/已完成筛选、发货、删除
- 客户管理：客户添加、列表、修改、删除、充值密码
- 商品管理：商品列表、全部商品、条幅/热销/新品推荐、添加、修改、删除、图片上传
- 类目管理：按名称搜索、类目列表、修改、删除、添加

#### 用户：

- 基本功能：登录、注册、退出、个人信息修改、密码修改
- 核心功能：首页今日精选推荐、商品分类、热销与新品展示、加入购物车、提交订单、填写收货信息、在线支付
- 订单管理：我的订单列表、订单详情、继续支付

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>


## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)