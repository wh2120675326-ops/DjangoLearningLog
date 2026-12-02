# Learning Log

根据提供的 Django_Playlist 视频画面及同目录课程 HTML 模板复现，采用视频最后一段的 Bootstrap 页面。没有增加视频之外的页面或功能。

## 运行

本目录已建立 `.venv` 并完成 SQLite 数据库迁移。

```sh
source .venv/bin/activate
python manage.py runserver 8001
```

打开 http://127.0.0.1:8001/ 。首页可注册账号，注册后自动登录，再通过 Topics 添加主题和学习条目。

重新安装环境时：

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8001
```

如需使用视频中的 Django 管理后台，先自行创建管理员：

```sh
python manage.py createsuperuser
```

管理后台路径：`/admin/`。未预设账号、密码或演示数据。

## 视频内容对应

- 01–05：项目 `learning_log`、应用 `MainApp`、SQLite、Topic/Entry 模型、后台注册、首页。
- 06：模型显示名称、Entry 字符串预览、`testcode.py` ORM 查询练习。
- 07–09：模板继承、主题列表、主题详情和条目显示。
- 10–12：TopicForm、EntryForm、新增主题、新增条目、编辑条目。
- 13–15：`users` 应用、Django 身份认证路由、登录、退出、注册及注册后自动登录。
- 16–18：登录限制、主题归属、主题列表按用户筛选、越权访问返回 404。
- 19：Bootstrap 4 导航、首页 jumbotron、主题列表、条目卡片、登录表单。

`base.html`、`index.html`、`topics.html`、`topic.html`、`login.html` 使用视频目录上一级附带的课程模板，保留原文案、类名和布局。新增、编辑及注册模板保留视频中的普通表单，没有自行改为 Bootstrap 表单。

## 版本与复现边界

- 视频终端显示 Python 3.11.3、Django 4.2.3；本机环境使用 Python 3.13 和 Django 4.2.30，Bootstrap 插件使用视频中的 django-bootstrap4 23.2。因此这不是运行环境逐字节一致的副本。
- Django 的项目及迁移文件由本机工具生成，数据库从最终模型生成初始迁移，没有模拟视频中每次中间迁移的历史。
- 后期课程模板中的主题列表使用 `topics`，视图传入同名变量；前期视频曾使用 `all_topics`。
- `testcode.py` 按视频查询 `id=1` 的主题；空数据库运行该练习会报 Topic.DoesNotExist，应先通过页面或后台建立该主题。
- Bootstrap 样式及脚本按视频通过插件默认 CDN 加载，浏览器需要联网。
- 本次依据视频抽帧、画面文字识别及关键代码画面核对；没有完成全程音频转录，不能声称已逐字核对所有口述内容。

## 已完成验证

Django 系统检查、迁移一致性检查、依赖检查通过。另在临时测试数据库验证了注册与自动登录、主题新增和筛选、条目新增和编辑、越权访问 404、退出及重新登录；首页和登录页已在浏览器中检查显示效果。测试数据没有写入项目数据库。
