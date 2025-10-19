# 医学电子商务平台

这是一个基于Django框架开发的医学电子商务平台项目。

## 项目特性

- 基于Django 4.2.7开发
- 支持中文界面
- 使用SQLite数据库（开发环境）
- 包含静态文件和媒体文件管理

## 快速开始

### 环境要求

- Python 3.8+
- Django 4.2.7

### 安装依赖

```bash
pip install -r requirements.txt
```

### 数据库迁移

```bash
python manage.py migrate
```

### 创建超级用户

```bash
python manage.py createsuperuser
```

### 启动开发服务器

```bash
python manage.py runserver
```

访问 http://127.0.0.1:8000/admin/ 进入管理员界面

## 项目结构

```
medical_ecommerce/
├── manage.py          # Django项目管理脚本
├── medical_ecommerce/  # 项目主目录
│   ├── __init__.py
│   ├── settings.py     # 项目设置
│   ├── urls.py         # URL路由配置
│   └── wsgi.py         # WSGI应用配置
├── requirements.txt    # Python依赖包
└── README.md          # 项目说明文档
```

## 下一步开发计划

1. 创建商品管理应用
2. 实现用户认证系统
3. 开发购物车功能
4. 集成支付接口
5. 添加搜索和筛选功能

## 许可证

MIT License