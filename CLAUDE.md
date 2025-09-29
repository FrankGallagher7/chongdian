# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个基于Spring Cloud Alibaba的微服务架构项目 - 若依微服务系统(RuoYi-Cloud) v3.6.3，采用前后端分离架构，主要服务于共享充电宝管理系统。

## 技术栈

- **后端**: Spring Boot 3.0.5, Spring Cloud 2022.0.2, Spring Cloud Alibaba 2022.0.0.0-RC2
- **前端**: Vue 3.3.9, Element Plus 2.4.3, Vite 5.0.4
- **Java版本**: Java 17
- **数据库**: MySQL
- **注册中心/配置中心**: Nacos (127.0.0.1:8848)
- **权限认证**: Redis
- **持久层**: MyBatis Plus 3.5.3.1
- **构建工具**: Maven

## 常用开发命令

### 后端开发

```bash
# 编译整个项目
mvn clean compile

# 打包整个项目
mvn clean package

# 运行单个微服务模块（以system模块为例）
cd share-modules/share-system
mvn spring-boot:run

# 跳过测试打包
mvn clean package -DskipTests

# 运行测试
mvn test

# 格式化代码
mvn spotless:apply
```

### 前端开发

```bash
# 进入前端目录
cd share-ui

# 安装依赖
npm install

# 开发环境运行
npm run dev

# 生产环境构建
npm run build:prod

# 测试环境构建
npm run build:stage

# 预览构建结果
npm run preview
```

## 微服务模块说明

| 模块名称 | 端口 | 说明 |
|---------|------|------|
| share-gateway | 8080 | 网关模块 |
| share-auth | 9200 | 认证中心 |
| share-system | 9201 | 系统模块（核心） |
| share-gen | 9202 | 代码生成 |
| share-job | 9203 | 定时任务 |
| share-file | 9300 | 文件服务 |
| share-monitor | 9100 | 监控中心 |

## 代码架构

### 包结构规范
```
src/main/java/com/share/[模块名]/
├── controller/    # 控制器层
├── service/       # 服务层接口
├── service/impl/  # 服务层实现
├── mapper/        # MyBatis Mapper
├── domain/        # 实体类
├── form/          # 表单对象
└── *Application.java  # 启动类
```

### 核心依赖模块
- **share-common-core**: 核心工具类、常量、基础实体
- **share-common-security**: 安全认证相关
- **share-common-redis**: Redis缓存封装
- **share-common-log**: 日志记录
- **share-common-datasource**: 多数据源支持

## 配置说明

### 配置文件
- 所有微服务使用 `bootstrap.yml` 作为配置文件
- 配置中心地址默认：192.168.70.100:8848（Nacos）
- 使用共享配置模式：application-${spring.profiles.active}.yml

### 数据库配置
- 数据库脚本位于 `sql/` 目录
- 主数据库：share-system.sql（系统核心表）
- 定时任务：quartz.sql

## 开发注意事项

### 代码生成器使用
1. 访问代码生成界面：系统工具 -> 代码生成
2. 导入需要生成的表
3. 配置生成参数（包名、模块名、业务名等）
4. 生成代码包含：后端Java代码 + 前端Vue代码

### API接口规范
- 统一返回格式：AjaxResult
- 分页查询返回：TableDataInfo
- 权限注解：@RequiresPermissions("system:user:list")
- 日志注解：@Log(title = "用户管理", businessType = BusinessType.INSERT)

### 权限控制
- 基于RBAC模型的权限控制
- 支持菜单权限、按钮权限、数据权限
- 权限标识格式："模块:功能:操作"，如 "system:user:add"

### 分布式事务
- 使用Seata处理分布式事务
- 相关配置在share-common-seata模块

## 前端开发规范

### 页面结构
```
src/
├── api/          # API接口定义
├── views/        # 页面组件
├── components/   # 公共组件
├── utils/        # 工具函数
├── router/       # 路由配置
└── store/        # 状态管理
```

### API接口调用
- 使用封装好的request.js进行HTTP请求
- 统一处理错误和权限验证
- 支持响应拦截和请求重试

## 部署相关

### 环境要求
- JDK 17+
- MySQL 5.7+
- Redis 6.0+
- Nacos 2.x
- Node.js 16+

### 启动顺序
1. 启动Nacos服务注册中心
2. 启动Redis缓存服务
3. 启动MySQL数据库
4. 启动微服务模块（建议按依赖顺序）
5. 启动前端应用

## 常见问题

### 服务注册失败
- 检查Nacos服务是否启动
- 确认bootstrap.yml中的Nacos地址配置正确
- 检查网络连通性

### 数据库连接问题
- 确认数据库配置在Nacos配置中心已正确配置
- 检查数据库连接池配置
- 验证数据库权限

### 前端构建失败
- 检查Node.js版本是否符合要求
- 删除node_modules重新安装依赖
- 检查网络代理设置