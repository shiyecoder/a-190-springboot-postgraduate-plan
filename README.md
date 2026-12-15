# 基于SpringBoot+Vue的考研资料分享与备考计划管理系统

**项目编号** `A-190`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-190，基于SpringBoot+Vue的考研资料分享与备考计划管理系统」。具体材料以回复为准。

## 项目简介

本系统是一个面向考研学生的一体化备考管理平台，采用前后端分离架构（SpringBoot + Vue3），整合考研题库、资料分享、备考计划、打卡统计等核心功能，实现资料-计划-刷题的全流程闭环管理。

后端由 ExamSubjectController、ExamWrongController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员（admin）**　系统管理、数据维护、题库管理、资料审核。
- **用户/考生（user）**　资料浏览下载、在线答题、备考计划、打卡签到。

#### 核心功能

**模块10：数据统计（管理员首页仪表盘）**

- **图表1**　用户注册趋势图（近7天/30天新增用户折线图）。
- **图表2**　题库题型分布饼图（选择/判断/填空/简答数量占比）。
- **图表3**　各科目题目数量柱状图。
- **图表4**　资料分类统计柱状图。
- **图表5**　用户活跃度统计（近7天每日签到人数折线图）。
- **图表6**　考试成绩分布图（分数段人数统计）。
- **图表7**　备考计划完成率统计（已完成/进行中/未开始占比）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　分类名称 / 分类描述 / 排序 / 状态 / 创建时间 / 更新时间。
- **展示列**　公告标题 / 公告内容 / 状态：0-草稿，1-已发布 / 创建时间 / 更新时间。
- **展示列**　科目ID / 题型：1-选择题，2-判断题，3-填空题，4-简答题 / 题目内容 / 选项A / 选项B / 选项C / 选项D / 正确答案。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　菜单名称 / 父菜单ID（0为顶级） / 路由地址 / 组件路径 / 菜单图标 / 排序 / 是否可见：0-隐藏，1-显示 / 状态：0-禁用，1-启用。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

- **文件存储**　D盘项目同名目录。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![管理员端资料管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/01.jpg)
[![用户端资料浏览页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/02.jpg)

[![自定义组卷页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/03.jpg)
[![在线答题页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/04.jpg)

[![创建备考计划页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/05.jpg)
[![我的计划列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/06.jpg)

[![打卡签到页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/07.jpg)
[![管理员数据统计仪表盘](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-190/08.jpg)

图片来自项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-190」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
