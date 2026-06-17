# 基于Spring Boot的高校食堂学生在线点餐系统

> **毕业设计项目** — 高校食堂在线点餐平台，支持学生点餐、商家管理、系统后台管理三大角色，集成支付宝支付、积分兑换、订单评价等功能。

---

## 一、项目简介

本系统是一个面向高校食堂场景的在线点餐平台，基于 **Spring Boot** 构建后端服务，前端采用 **Vue.js + Ant Design Vue** 实现管理界面。系统涵盖从菜品浏览、下单、支付到评价的完整业务流程，并包含公告管理、积分兑换、用户管理、数据统计等辅助功能。

### 系统角色

| 角色 | 功能概述 |
|------|----------|
| **学生/用户** | 浏览菜品、下单、支付、订单评价、积分兑换、收货地址管理 |
| **商家** | 菜品管理、订单审核、员工管理、会员管理、评价查看 |
| **系统管理员** | 用户管理、角色权限、菜单配置、部门字典、系统监控、定时任务、数据统计 |

---

## 二、技术架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        前端层 (Frontend)                      │
│  Vue 2.6 + Ant Design Vue + Vue Router + Vuex + Axios       │
│  Webpack 3 + Less + ECharts + ApexCharts                     │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP/REST + JWT Token
┌──────────────────────────▼──────────────────────────────────┐
│                      后端层 (Backend)                         │
│                 Spring Boot 2.1.0 + Apache Shiro              │
│  ┌──────────┬──────────┬───────────┬──────────────────────┐ │
│  │ Controller│  Service │   Mapper   │  Common (Utils/…)    │ │
│  └──────────┴──────────┴───────────┴──────────────────────┘ │
└──────────┬───────────────────────┬──────────────────────────┘
           │                       │
    ┌──────▼──────┐         ┌──────▼──────┐
    │   MySQL 8   │         │   Redis     │
    │  (持久化)    │         │  (缓存/Token)│
    └─────────────┘         └─────────────┘
```

### 2.2 技术栈明细

#### 后端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| **Java** | 1.8 | 开发语言 |
| **Spring Boot** | 2.1.0 | 应用框架 |
| **MyBatis-Plus** | 3.1.1 | ORM / DAO层 |
| **dynamic-datasource** | 2.5.4 | 动态多数据源 |
| **Apache Shiro** | 1.4.0 | 权限管理框架 |
| **JWT (java-jwt)** | 3.4.1 | 无状态身份认证 |
| **MySQL** | 8.0.22 | 关系型数据库 |
| **Redis** | Windows版3.x | 缓存与Token存储 |
| **Jedis** | — | Redis Java客户端 |
| **Quartz** | — | 定时任务调度 |
| **WebSocket** | — | 实时消息推送 |
| **Spring Mail** | — | 邮件发送服务 |
| **Thymeleaf** | — | 邮件模板引擎 |
| **Alipay SDK** | 3.1.0 | 支付宝支付集成 |
| **weixin-java-miniapp** | 4.0.0 | 微信小程序SDK |
| **Hutool** | 5.8.20 | Java工具类库 |
| **Fastjson** | 1.2.59 | JSON解析 |
| **Lombok** | — | 简化POJO代码 |
| **Guava** | 23.0 | Google工具库 |
| **ExcelKit** | 2.0.7 | Excel导入导出 |
| **ip2region** | 1.7.2 | IP归属地解析 |
| **P6Spy** | 3.8.1 | SQL日志打印 |
| **Aviator** | 5.2.4 | 表达式计算引擎 |
| **Maven** | — | 项目构建管理 |

#### 前端技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| **Vue.js** | 2.6.10 | 前端MVVM框架 |
| **Vue Router** | 3.0.1 | 前端路由（动态路由） |
| **Vuex** | 3.0.1 | 全局状态管理 |
| **Ant Design Vue** | 1.5.2 | UI组件库 |
| **Axios** | 0.18.0 | HTTP请求库 |
| **ECharts** | 4.5.0 | 数据可视化图表 |
| **ApexCharts** | 3.53.0 | 高级图表组件 |
| **Webpack** | 3.6.0 | 模块打包构建 |
| **Less** | 3.7.1 | CSS预处理器 |
| **ESLint** | 4.15.0 | 代码规范检查 |
| **CryptoJS** | 3.1.9 | 前端加密 |
| **date-fns** | 1.29.0 | 日期处理 |
| **vuedraggable** | 2.16.0 | 拖拽排序 |

---

## 三、项目结构

```
系统源代码/
├── backend/                          # 后端 Spring Boot 项目
│   ├── pom.xml                       # Maven 依赖配置
│   └── src/main/java/cc/mrbird/febs/
│       ├── FebsApplication.java      # Spring Boot 启动类
│       ├── common/                   # 通用模块
│       │   ├── annotation/           # 自定义注解 (@Log, @Limit, @Excel, @IsCron)
│       │   ├── aspect/               # AOP切面 (日志、限流)
│       │   ├── authentication/       # Shiro + JWT 认证配置
│       │   ├── config/               # 各类配置 (MyBatis, Redis, WebSocket, 支付宝)
│       │   ├── controller/           # 基础控制器
│       │   ├── converter/            # 类型转换器
│       │   ├── domain/               # 通用领域对象 (树、路由、响应)
│       │   ├── exception/            # 自定义异常
│       │   ├── function/             # 函数式接口
│       │   ├── generator/            # MyBatis 代码生成器
│       │   ├── handler/              # 全局异常处理
│       │   ├── properties/           # 配置属性类
│       │   ├── runner/               # 启动缓存初始化
│       │   ├── service/              # 通用服务 (Redis、缓存)
│       │   ├── task/                 # 定时任务
│       │   ├── utils/                # 工具类 (IP、加密、文件、树)
│       │   └── validator/            # 校验器
│       ├── cos/                      # 点餐业务模块
│       │   ├── controller/           # 业务控制器 (14个)
│       │   ├── dao/                  # 数据访问层 Mapper (13个)
│       │   ├── entity/               # 实体类 (13个)
│       │   └── service/              # 业务服务层 + 实现
│       └── system/                   # 系统管理模块
│           ├── controller/           # 系统控制器 (用户、角色、菜单、部门、字典、日志)
│           ├── dao/                  # 系统 Mapper (11个)
│           ├── domain/               # 系统实体类
│           ├── manager/              # 用户管理器
│           └── service/              # 系统服务层 + 实现
├── frontend/                         # 前端 Vue 项目
│   ├── package.json                  # npm 依赖配置
│   ├── build/                        # Webpack 构建配置
│   ├── config/                       # 环境配置 (dev/prod/test)
│   └── src/
│       ├── main.js                   # Vue 入口文件
│       ├── FEBS.vue                  # 根组件
│       ├── router/                   # 路由配置 (动态路由, 导航守卫)
│       ├── store/                    # Vuex 状态管理
│       │   └── modules/
│       │       ├── account.js        # 用户/权限模块
│       │       └── setting.js        # 系统设置模块
│       ├── components/               # 公共组件
│       │   ├── checkbox/             # 复选框组件
│       │   ├── datetime/             # 日期选择器
│       │   ├── exception/            # 异常页面
│       │   ├── menu/                 # 菜单组件 (侧边栏、右键菜单)
│       │   ├── setting/              # 设置面板
│       │   └── tool/                 # 工具组件 (抽屉)
│       ├── utils/                    # 工具函数
│       │   ├── request.js            # Axios 封装 (统一请求/响应拦截)
│       │   ├── localstorage.js       # 本地存储封装
│       │   ├── permissionDirect.js   # 权限指令
│       │   └── ...
│       └── views/                    # 页面视图
│           ├── login/                # 登录/注册页
│           ├── home/                 # 首页
│           ├── manage/               # 管理员端页面
│           │   ├── dishes/           # 菜品管理
│           │   ├── order/            # 订单管理
│           │   ├── merchant/         # 商家管理
│           │   ├── user/             # 用户管理
│           │   ├── staff/            # 员工管理
│           │   ├── member/           # 会员管理
│           │   ├── material/         # 物品管理
│           │   ├── exchange/         # 兑换管理
│           │   ├── evaluate/         # 评价管理
│           │   ├── bulletin/         # 公告管理
│           │   ├── address/          # 地址管理
│           │   └── rules/            # 规则管理
│           ├── merchant/             # 商家端页面
│           ├── user/                 # 用户端页面
│           ├── service/              # 服务页面 (订单、支付)
│           ├── system/               # 系统管理页面
│           │   ├── user/             # 系统用户
│           │   ├── role/             # 角色管理
│           │   ├── menu/             # 菜单管理
│           │   ├── dept/             # 部门管理
│           │   └── dict/             # 字典管理
│           ├── monitor/              # 系统监控页面
│           │   ├── RedisInfo.vue     # Redis监控
│           │   ├── SystemInfo.vue    # 系统信息
│           │   ├── TomcatInfo.vue    # Tomcat信息
│           │   ├── JvmInfo.vue       # JVM信息
│           │   ├── Online.vue        # 在线用户
│           │   └── Httptrace.vue     # HTTP追踪
│           ├── statistics/           # 数据统计页面
│           ├── quartz/               # 定时任务管理
│           └── personal/             # 个人中心
├── sql/
│   └── urban_community_cafeteria_cos.sql  # 数据库完整建表与初始数据脚本
├── db/                               # 上传文件存储目录 (图片等)
└── Redis/                            # Redis Windows版运行文件
```

---

## 四、数据库设计

### 核心业务表 (14张)

| 表名 | 说明 | 主要业务 |
|------|------|----------|
| `user_info` | 用户信息表 | 学生/用户注册登录 |
| `merchant_info` | 商家信息表 | 食堂档口/商家数据 |
| `merchant_member_info` | 商家会员表 | 商家与用户关联 |
| `dishes_info` | 菜品信息表 | 菜品管理、价格、营养成分 |
| `order_info` | 订单信息表 | 点餐订单核心数据 |
| `order_item_info` | 订单明细表 | 订单中菜品项 |
| `evaluate_info` | 评价信息表 | 订单评价与评分 |
| `material_info` | 物品信息表 | 积分兑换物品 |
| `exchange_info` | 兑换记录表 | 积分兑换流水 |
| `address_info` | 收货地址表 | 用户配送地址 |
| `bulletin_info` | 公告信息表 | 系统公告发布 |
| `staff_info` | 员工信息表 | 商家员工管理 |
| `member_info` | 会员信息表 | 会员等级信息 |

### 系统管理表 (10张)

| 表名 | 说明 |
|------|------|
| `t_user` | 系统用户 (管理员/后台用户) |
| `t_role` | 角色表 |
| `t_role_menu` | 角色-菜单权限关联 |
| `t_user_role` | 用户-角色关联 |
| `t_menu` | 菜单/权限表 (支持多级) |
| `t_dept` | 部门表 (树形结构) |
| `t_dict` | 数据字典 |
| `t_log` | 操作日志 |
| `t_login_log` | 登录日志 |
| `t_user_config` | 用户配置 |

### Quartz定时任务表 (10张)

`qrtz_job_details`、`qrtz_triggers`、`qrtz_cron_triggers` 等标准Quartz持久化表。

---

## 五、核心设计说明

### 5.1 认证与授权

- 采用 **Apache Shiro + JWT** 实现无状态认证
- 所有请求经过 `JWTFilter` 过滤器，验证Token有效性
- `ShiroRealm` 负责权限授权，从数据库加载用户角色和权限信息
- Token有效期默认 **3600秒** (1小时)，存储在Redis中
- 后端免认证接口通过配置文件 `febs.shiro.anonUrl` 指定

### 5.2 动态路由

- 前端路由由后端菜单接口动态生成 (`GET /menu/{username}`)
- 用户登录后根据角色拉取菜单树，前端动态注册路由
- 路由组件支持懒加载 (`import()` 动态导入)

### 5.3 权限控制粒度

- **菜单级**: 不同角色看到不同菜单
- **按钮级**: 通过 `v-permission` 指令控制页面按钮显隐
- **接口级**: Shiro注解 `@RequiresPermissions` 控制后端接口访问

### 5.4 支付流程

- 集成 **支付宝SDK**，支持扫码支付
- 支付回调通过 `PayController` 处理订单状态更新

### 5.5 数据库架构

- 使用 `dynamic-datasource` 支持多数据源（当前配置了primary主数据源）
- MyBatis-Plus 提供代码生成器，快速生成 CRUD 代码
- P6Spy 用于开发环境 SQL 日志输出

---

## 六、环境配置与运行

### 6.1 环境要求

| 组件 | 版本要求 |
|------|----------|
| JDK | 1.8+ |
| Maven | 3.x |
| MySQL | 8.0+ |
| Redis | 3.x+ (Windows版已内置) |
| Node.js | 6.0+ |
| npm | 3.0+ |

### 6.2 数据库初始化

1. 创建数据库: `urban_community_cafeteria_cos`
2. 执行 `sql/urban_community_cafeteria_cos.sql` 脚本
3. 修改 `backend/src/main/resources/application.yml` 中的数据库连接信息

### 6.3 启动Redis

进入 `Redis/` 目录，运行:

```bash
redis-server.exe redis.windows.conf
```

### 6.4 启动后端

```bash
cd backend
mvn clean install
mvn spring-boot:run
# 或者直接运行 FebsApplication.java 的 main 方法
```

后端默认端口: **9527**

### 6.5 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端开发服务器默认端口: **8080**

### 6.6 默认账号

- **管理员**: 用户名 `mrbird`，密码在 `t_user` 表中查看（加密存储）
- 数据库初始化脚本中包含测试用户数据

---

## 七、项目特点

1. **前后端分离**: 后端只提供RESTful API，前端独立构建部署
2. **无状态认证**: JWT Token + Redis 实现跨服务认证
3. **动态权限**: 菜单/按钮/接口三级权限控制，前端路由动态加载
4. **多角色支持**: 学生、商家、管理员三套独立界面
5. **代码生成器**: MyBatis-Plus Generator 快速生成CRUD代码
6. **系统监控**: 集成Redis监控、JVM信息、HTTP追踪等运维功能
7. **支付集成**: 内置支付宝扫码支付流程
8. **积分体系**: 评价返积分、积分兑换物品的完整闭环

---

## 八、系统展示

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)

> **注意**: 本项目为毕业设计作品，仅供学习参考。
