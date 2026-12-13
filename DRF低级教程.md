# 1. 预备知识

## 1.1 Python 环境与虚拟环境

在开始 Django 开发之前，需要先准备好 Python 开发环境。

实际开发中，建议为每个项目创建独立的 Python 虚拟环境，用于安装和管理项目所需的依赖包，减少不同项目之间的依赖冲突。

### 1.1.1 什么是虚拟环境？

**虚拟环境（Virtual Environment）** 是 Python 提供的一种独立的项目依赖管理环境，可以让不同项目使用各自的 Python 包。

例如：

- 项目 A 使用 Django 4.2。
- 项目 B 使用 Django 5.2。

如果两个项目共用同一套 Python 环境，安装或升级依赖时就可能产生冲突。

使用虚拟环境后，两个项目可以分别安装所需版本的 Django，互不影响。

注意：虚拟环境并不是一台真正的虚拟计算机，而是一个用于隔离 Python 包及相关环境配置的目录。

### 1.1.2 为什么需要使用虚拟环境？

主要有以下几个原因：

1. **避免依赖冲突：** 不同项目可以安装不同版本的 Django 和其他 Python 包。
2. **方便管理依赖：** 每个项目可以单独安装、升级和管理所需的依赖。
3. **便于迁移项目：** 可以通过 `requirements.txt` 记录依赖，方便在其他电脑或服务器上重新配置环境。
4. **保持全局环境整洁：** 不必把所有项目的依赖都安装到全局 Python 环境中。

对于正式项目或需要长期维护的项目，建议使用独立的虚拟环境。对于临时测试的小项目，也可以直接使用全局 Python 环境，但需要注意不同项目之间可能产生依赖冲突。

### 1.1.3 创建项目目录

以下以 Windows 系统、D 盘和 Django 项目为例。

首先，在 D 盘创建项目目录：

```
D:\DjangoProject\
```

或在 CMD（命令提示符）中执行：

```bash
# 创建项目目录
mkdir D:\DjangoProject
```

然后进入项目目录：

```bash
cd D:\DjangoProject
```

### 1.1.4 创建虚拟环境

确保电脑已经安装 Python，并且可以在终端中运行 `python` 命令。

在 CMD（命令提示符）中执行：

```bash
# 创建名为 .venv 的虚拟环境
python -m venv .venv
```

执行成功后，项目目录中会生成 `.venv` 文件夹。

如果电脑无法识别 `python` 命令，可以尝试使用：

```bash
py -m venv .venv
```

项目目录中将出现以下结构：

```
D:\DjangoProject\
└── .venv\    # 虚拟环境
```

### 1.1.5 激活虚拟环境

创建虚拟环境后，需要先激活它，之后通过 `python` 和 `pip` 执行的操作就会使用该虚拟环境。

在 CMD（命令提示符）中执行：

```bash
.venv\Scripts\activate.bat
```

也可以省略 `.bat` 后缀：

```bash
.venv\Scripts\activate
```

激活成功后，终端提示符前通常会出现 `(.venv)`，例如：

```bash
(.venv) D:\DjangoProject>
```

这表示当前终端已经启用该虚拟环境。

如果需要退出虚拟环境，可以执行：

```bash
deactivate
```

注意：虚拟环境通常需要在每个新打开的终端中重新激活。

如果使用 PowerShell，也可以执行：

```bash
.\.venv\Scripts\Activate.ps1
```

### 1.1.6 在虚拟环境中安装 Django 和 DRF

激活虚拟环境后，就可以在虚拟环境中安装 Django 和 Django REST framework（DRF）。

```bash
# 更新 pip
python -m pip install --upgrade pip

# 安装 Django
python -m pip install django

# 安装 Django REST framework（DRF）
python -m pip install djangorestframework
```

补充说明：

- `django`：Django 框架，用于开发 Web 后端。
- `djangorestframework`：DRF 框架，是基于 Django 扩展的 RESTful API 开发工具包。
- `pip`：Python 的包管理工具，用于安装和管理第三方 Python 包。

这里使用 `python -m pip`，可以更明确地调用当前 Python 环境对应的 pip，降低装错环境的风险。

检查 Django 是否安装成功：

```bash
python -m django --version
```

如果显示 Django 版本号，就说明安装成功。

## 1.2 创建 Django 项目

完成 Python 环境准备并安装 Django 和 DRF 后，就可以开始创建 Django 项目。

### 1.2.1 创建 Django 项目

确保当前终端已经激活虚拟环境，并且位于 `D:\DjangoProject` 目录中。

执行以下命令：

```bash
# 在当前目录创建 Django 项目配置
django-admin startproject config .
```

注意命令末尾的 `.`，表示直接在当前目录创建项目，而不是额外嵌套一层目录。

执行后，会生成以下结构：

```
D:\DjangoProject\
├── .venv\                 # Python 虚拟环境
├── config\                # Django 项目配置包
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── manage.py              # Django 项目管理入口
```

各文件的作用：

- `manage.py`：执行 Django 项目管理命令。
- `settings.py`：配置项目，例如数据库、应用、时区等。
- `urls.py`：配置项目主路由。
- `asgi.py`：ASGI 应用入口。
- `wsgi.py`：WSGI 应用入口。
- `__init__.py`：标记该目录为 Python 包。

### 1.2.2 注册 DRF

虽然已经安装了 DRF，但 Django 还需要在项目的 `settings.py` 中注册它。

找到 `INSTALLED_APPS` 配置项，添加 `rest_framework`：

```python
INSTALLED_APPS = [
    # Django 默认应用
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # 第三方应用
    'rest_framework',
]
```

这样，Django 就能识别并加载 DRF 提供的功能。

### 1.2.3 启动开发服务器

进入包含 `manage.py` 的目录，在终端中执行：

```bash
python manage.py runserver
```

默认情况下，开发服务器会运行在：

```
http://127.0.0.1:8000/
```

在浏览器中打开这个地址，如果看到 Django 的欢迎页面，就说明项目创建成功。

按 `Ctrl + C` 可以停止开发服务器。

注意：`runserver` 主要用于本地开发和调试，不建议直接用于正式生产环境。

## 1.3 Django 常用命令行

创建项目后，就可以使用 `manage.py` 执行各种管理命令。

以下是开发过程中常用的命令：

```bash
# 查看 Django 命令帮助
python manage.py help

# 启动开发服务器
python manage.py runserver

# 指定端口启动开发服务器
python manage.py runserver 8080

# 创建 Django 应用
python manage.py startapp app_name

# 根据模型变更生成迁移文件
python manage.py makemigrations

# 将迁移应用到数据库
python manage.py migrate

# 创建管理员账号
python manage.py createsuperuser

# 检查项目配置是否存在问题
python manage.py check

# 收集静态文件
python manage.py collectstatic
```

注意：执行 `manage.py` 命令时，需要确保当前终端位于包含 `manage.py` 的目录中。

## 1.4 创建 Django 应用

Django 项目创建完成后，通常还需要创建一个或多个 App，用来组织不同的业务功能。

例如，一个图书管理系统可以包含：

- `books`：图书管理。
- `users`：用户管理。
- `orders`：订单管理。

创建一个名为 `books` 的应用：

```bash
# 在包含 manage.py 的目录中执行
python manage.py startapp books
```

执行后，会生成类似以下结构：

```
books/
├── __init__.py
├── admin.py
├── apps.py
├── migrations/
│   └── __init__.py
├── models.py
├── tests.py
└── views.py
```

各文件的作用：

- `models.py`：定义数据库模型。
- `views.py`：编写视图逻辑。
- `admin.py`：配置 Django Admin 后台。
- `apps.py`：配置应用信息。
- `tests.py`：编写测试。
- `migrations/`：保存数据库迁移文件。
- `__init__.py`：标记该目录为 Python 包。

创建应用后，还需要在项目的 `settings.py` 中注册它：

```python
INSTALLED_APPS = [
    # Django 内置应用
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # 第三方应用
    'rest_framework',

    # 自己创建的应用
    'books',
]
```

这样，Django 才会将 `books` 作为项目中的已安装应用进行管理。

注意：通过 `startapp` 创建的应用默认没有 `urls.py`、`serializers.py`、`permissions.py` 等文件。这些文件需要根据项目实际需求自行创建。

## 1.5 Django 项目骨架一览

随着项目不断开发，可以根据实际需求在 App 中创建更多文件。

例如，一个使用 DRF 开发 API 的项目，可以采用以下结构：

```
DjangoProject/
├── .venv/                    # Python 虚拟环境
├── config/                   # 项目配置包
│   ├── __init__.py
│   ├── settings.py           # 全局配置
│   ├── urls.py               # 项目主路由
│   ├── asgi.py               # ASGI 应用入口
│   └── wsgi.py               # WSGI 应用入口
├── books/                    # 图书管理 App
│   ├── __init__.py
│   ├── admin.py              # Django Admin 后台配置
│   ├── apps.py               # App 配置
│   ├── models.py             # 数据库模型
│   ├── views.py              # 视图逻辑
│   ├── tests.py              # 测试代码
│   ├── urls.py               # App 子路由（需自行创建）
│   ├── serializers.py        # DRF 序列化器（需自行创建）
│   ├── authentications.py    # 自定义认证（按需创建）
│   ├── permissions.py        # 自定义权限（按需创建）
│   └── migrations/           # 数据库迁移文件
├── media/                    # 用户上传文件（按需创建）
├── manage.py                 # Django 项目管理入口
├── requirements.txt          # 项目依赖清单（后续生成）
└── .gitignore                # Git 忽略配置（按需创建）
```

补充说明：

- `config/`：项目配置包，通常与项目根目录名称不同。
- `books/`：项目中的一个 App，可以根据业务需求创建多个 App。
- `urls.py`：用于配置路由，将请求分发到对应的视图。
- `serializers.py`：用于定义 DRF 序列化器，处理数据与 Python 对象之间的转换。
- `authentications.py`：用于编写自定义认证类，实际项目中也常使用 `authentication.py`。
- `permissions.py`：用于编写自定义权限类，控制用户是否有权访问相关接口。
- `media/`：用于保存用户上传的图片、附件等文件。

注意：以上只是常见的项目组织方式，并不是 Django 强制规定的目录结构。可以根据项目规模和实际需求进行调整。

## 1.6 项目依赖管理

开发过程中，项目通常会安装多个第三方 Python 包，例如 Django、DRF、数据库驱动和其他功能插件。

为了方便记录和迁移项目依赖，可以使用 `requirements.txt` 文件。

### 1.6.1 导出项目依赖

当项目安装了 Django 和其他依赖后，可以执行：

```bash
python -m pip freeze > requirements.txt
```

这会将当前 Python 环境中通过 pip 安装的包及其版本写入 `requirements.txt`。

例如：

```
Django==5.2.16
djangorestframework==3.16.1
```

具体版本以实际安装结果为准。

注意：`pip freeze` 会记录当前环境中通过 pip 安装的所有包，因此应确保当前虚拟环境没有混入其他项目的依赖。

### 1.6.2 安装项目依赖

以后在另一台电脑上配置项目时，可以先创建并激活虚拟环境，然后在包含 `requirements.txt` 的目录中执行：

```bash
python -m pip install -r requirements.txt
```

即可根据依赖清单安装对应版本的 Python 包。

这样就不需要逐个手动安装项目依赖。

### 1.6.3 .gitignore 与虚拟环境

如果使用 Git 管理项目代码，通常不需要将虚拟环境上传到 GitHub。

因为 `.venv` 文件夹通常体积较大，而且与本地 Python 解释器、操作系统等环境有关。其他开发者可以根据 `requirements.txt` 重新创建虚拟环境并安装依赖。

因此，建议在项目根目录创建 `.gitignore` 文件，将不需要提交到 Git 的文件和目录添加进去：

```gitignore
# Python 缓存文件
__pycache__/
*.py[cod]

# Python 虚拟环境
.venv/
venv/

# 环境变量文件
.env

# Django 本地数据库
db.sqlite3

# 用户上传文件
media/

# VS Code 配置（根据实际需求决定是否忽略）
.vscode/
```

注意：

- `.venv/`：忽略虚拟环境目录。
- `__pycache__/`：忽略 Python 自动生成的缓存目录。
- `.env`：忽略可能包含数据库密码、密钥等敏感信息的环境变量文件。
- `db.sqlite3`：忽略本地 SQLite 数据库文件，是否忽略应根据项目需求决定。
- `media/`：忽略用户上传的文件，是否提交应根据项目需求决定。
- `.vscode/`：忽略 VS Code 项目配置，是否提交可以根据团队协作需求决定。

## 1.7 有关虚拟环境的终端指令总结

以下命令均以 Windows CMD（命令提示符）为例：

```bash
# 创建虚拟环境
python -m venv .venv

# 激活虚拟环境
.venv\Scripts\activate

# 退出虚拟环境
deactivate

# 升级 pip
python -m pip install --upgrade pip

# 安装 Django
python -m pip install django

# 安装 Django REST framework
python -m pip install djangorestframework

# 查看已安装的 Python 包
python -m pip list

# 导出当前环境的依赖清单
python -m pip freeze > requirements.txt

# 根据依赖清单安装项目依赖
python -m pip install -r requirements.txt
```

**本章小结：**

本章介绍了 Django 开发前的环境准备，以及 Django 项目的创建和基本组织结构。

建议养成以下开发习惯：

1. 进入项目目录。
2. 根据需要激活虚拟环境。
3. 安装项目所需依赖。
4. 创建或运行 Django 项目。
5. 使用 `requirements.txt` 管理项目依赖。

对于正式项目，建议始终使用独立虚拟环境；对于临时测试的小项目，也可以根据实际情况灵活选择。

# 2. settings.py
（略，不懂的问 AI ）

# 3. models.py
## 3.1 常用的字段

> ✅ 核心前提：自定义模型**必须继承 `models.Model`**

> 只有继承它，Django 才会识别这是数据库模型，自动生成数据表、提供ORM、支持Admin。不继承，就只是普通Python类，和数据库无关。

```python
from django.db import models # 从 django.db 导入 models 模块


class Publisher(models.Model): # 继承 models.Model
    # AutoField：自动递增的整数主键。
    # primary_key=True：将该字段设置为主键，用于唯一标识每条记录。
    # Django 默认会自动添加 id 主键字段，因此通常不需要手动定义。
    # id = models.AutoField(primary_key=True)

    # CharField：短字符串，必须设置 max_length。
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class Tag(models.Model):
    # CharField：存储标签名称。
    # verbose_name 选项，设置字段的显示名称，主要用于 Django Admin 后台和表单中，让字段名称更加直观。
    # 例如，这里将 name 字段显示为「标签名称」，而不是默认的 name。
    name = models.CharField(max_length=50, verbose_name='标签名称')

    def __str__(self):
        return self.name


class Book(models.Model):
    # CharField：短字符串，例如书名。
    title = models.CharField(max_length=100)

    # TextField：长文本，不需要设置 max_length。
    description = models.TextField(blank=True, null=True)

    # IntegerField：整数，例如库存数量。
    stock = models.IntegerField(default=0)

    # FloatField：浮点数，可能存在精度误差。
    score_float = models.FloatField(default=0.0)

    # DecimalField：精确十进制小数，适合存储价格。必须指定 max_digits 和 decimal_places
    # max_digits：数字总位数；decimal_places：小数位数。
    price = models.DecimalField(
        max_digits=8,
        decimal_places=2,
        default=0.00,
    )

    # BooleanField：布尔值，表示图书是否上架。不建议 null=True
    is_active = models.BooleanField(default=True)

    # DateField：日期；auto_now_add=True 表示创建时自动设置。
    create_date = models.DateField(auto_now_add=True)

    # DateTimeField：日期和时间；auto_now=True 表示每次保存时自动更新。
    update_time = models.DateTimeField(auto_now=True)

    # ForeignKey：多对一关系，多本图书可以属于同一家出版社。
    # CASCADE：删除出版社时，同时删除关联的图书。
    publisher = models.ForeignKey(
        Publisher,
        on_delete=models.CASCADE,
        related_name="books",
    )

    # ForeignKey：SET_NULL 表示删除出版社时，将关联字段设为 NULL。
    # null=True：允许数据库存储 NULL。
    publisher_set_null = models.ForeignKey(
        Publisher,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="books_set_null",
    )

    # ForeignKey：SET_DEFAULT 表示删除出版社时，使用预先设置的默认出版社。
    # default 必须是有效的出版社主键值，不能直接填写出版社名称。
    # 此处假设主键为 1 的出版社始终存在。
    publisher_set_default = models.ForeignKey(
        Publisher,
        on_delete=models.SET_DEFAULT,
        default=1,
        related_name="books_set_default",
    )

    # ManyToManyField：多对多关系，一本书可以有多个标签，
    # 一个标签也可以关联多本书。
    # 默认 symmetrical=True，即 “互为关系”，这种情况下（symmetrical≠False）不需要 related_name
    tags = models.ManyToManyField(Tag, blank=True)

    def __str__(self):
        return self.title

    class Meta:
        # 默认按照库存数量升序排列。
        ordering = ["stock"]
```
**切记：每一次创建或修改模型后，都需要执行数据库迁移**

```bash
# 根据模型变更生成迁移文件
python manage.py makemigrations

# 将迁移应用到数据库
python manage.py migrate
```

## 3.2 查询

### 3.2.1 正向查询和反向查询

一般来说，外Model查询内Model（正向查询），只需 `OuterModel.关联字段` 就能拿到实例；

而反之（反向查询）却不能直接查询，需先在字段内设置 `related_name` 选项，然后写成 `InnerModel.related_name.all()` 的样式才能达到目的。

常见于 `ForeignKey`，例如之前的：

```python
# models.py 

class Book(models.Model):

    publisher = models.ForeignKey(
            Publisher,
            on_delete=models.CASCADE,
            related_name="books",
        )
```
这里的 `Book` 是外Model，`Publisher` 是内Model。在视图中查询模型时：
```python
# views.py



# ======= 1. 外查内(正向查询)：Book → Publisher =======

book = Book.objects.get(id=1)

# 获取这本书所属的出版社
publisher = book.publisher # OuterModel.关联字段

print(publisher.name)



# ======= 2. 内查外(反向查询)：Publisher → Book =======

publisher = Publisher.objects.get(id=1)

# 获取该出版社的所有图书，别忘了加 ".all()"
books = publisher.books.all() # InnerModel.related_name.all()

for book in books:
    print(book.title)
```

### 3.2.2 自关联

`ForeignKey("self")` 是 Django ORM 的一种特殊写法，表示：**当前模型关联当前模型自身。**

也叫作**自关联（Self-referential relationship）**。

**自关联**常应用于评论回复（多对一）、用户关注（多对多）等场景。

例如：

```python
class Comment(models.Model):
    content = models.TextField()

    # 评论可以关联另一条评论
    parent = models.ForeignKey(
        "self",
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name="replies"
    )
```

**1. 实际用途**

例如有以下评论：

| ID | 内容     | parent_id |
| -- | ------ | --------- |
| 1  | 这篇文章不错 | NULL      |
| 2  | 确实写得很好 | 1         |
| 3  | 谢谢认可   | 1         |
| 4  | 我也觉得   | NULL      |

其中：

- ID 1：一级评论，没有父评论。
- ID 2：回复 ID 1。
- ID 3：也是回复 ID 1。
- ID 4：另一条一级评论。

**2. `related_name="replies"` 的作用**

它定义反向关联的名称。

因此，可以直接通过一级评论获取它的回复：

```python
comment = Comment.objects.get(id=1)

# 获取 ID 1 的所有回复
replies = comment.replies.all()
```

而：

```python
comment.parent
```

则可以获取当前评论所回复的父评论。

Django 的 `ManyToManyField` 同样支持自关联，写法也是 `"self"`。

### 3.2.3 多对多对称

另外要注意，在 `ManyToManyField` 中，当 symmetrical = True（默认）的时候，没有反向查询名字，两边都直接用同一个字段名查。因为关系是对等的：A 和 B 互相绑定，不分 “主、反”。

例如：

```python
from django.db import models


class Word(models.Model):
    text = models.CharField(max_length=50, blank=True, null=True)
    # symmetrical=True，默认，可省略
    # 不能写 related_name
    synonym = models.ManyToManyField("self", symmetrical=True, blank=True)
```
```python
w1 = Word.objects.create(text="甲")
w2 = Word.objects.create(text="乙")
w1.synonym.add(w2)
```
查询：
```python
w1.synonym.all()  # 拿到 [w2]
w2.synonym.all()  # 拿到 [w1] ✅ 直接同样写法！
```
👉 不管是 w1 还是 w2，都用 `.synonym`，没有别的反向名字。

## 3.3 `class Meta:` 模型的元配置
```python
class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=50)
    sort = models.IntegerField(default=0)

    class Meta:
        verbose_name = "图书"               # 模型在后台显示的单数名称
        verbose_name_plural = "图书管理"    # 模型在后台显示的复数名称

        ordering = ["-sort", "title"]       # 默认排序：sort 降序，sort 相同时按 title 升序

        unique_together = ["title", "author"]  # 联合唯一约束：title 和 author 的组合不能重复
```

## 3.4 `def __str__(self):` 模型实例的“脸”
可以把它理解成：模型里每个单独实例的“脸”，方便在 print()、Django Admin 后台等地方识别这个实例。
```python
# 通常返回一个能够代表当前实例的字段
# 必须返回字符串（str），不能直接返回整数等其他类型
def __str__(self):
    return self.某个字段
```

**补充：**

Dart：在类方法里直接写成员名，默认自动从当前对象 `this` 查找，`this.` 可以省略。

Python：**不会自动从当前对象查找成员**。
`def` 里面写名字，只会按 LEGB 顺序找普通变量（局部→外层闭包→全局→内置）；
这条查找链不包含实例对象、也不包含类命名空间。
想要访问当前对象身上的成员，必须显式写上 `self.`。

⚠️ 重要：`class` 包住 `def` 不算闭包，类命名空间不在 LEGB 查找链中。

示例：
```python
name = "全局"


class Demo:
    name = "类内"

    def test(self):
        print(name)  # 走LEGB，拿到全局的name
        print(self.name)  # ✅ 指定去当前实例找
```
你可以把 `self.` 理解成，给 Python 解释器加的导盲犬

## 3.5 下拉枚举选项

### 3.5.1 choices

作用：枚举选项，用于后台下拉选择
- `IntegerChoices`：数据库存数字，搭配 `IntegerField`
- `TextChoices`：数据库存字符串，搭配 `CharField`，必须写 `max_length`
```python
from django.db import models


# IntegerChoices：值是数字，适合用数字标记类型
class Status(models.IntegerChoices):
    # 等号左边：代码常量；
    # 等号右边：第一个值，存入数据库；第二个值，显示文字
    DRAFT = 0, "草稿"
    PUB = 1, "发布"
    RECYCLE = 2, "回收站"


# TextChoices：值是字符串，适合简短标识
class Type(models.TextChoices):
    N = "n", "普通"
    F = "f", "比喻"


class Article(models.Model):
    status = models.IntegerField(choices=Status.choices, default=Status.DRAFT)
    typ = models.CharField(max_length=1, choices=Type.choices, default=Type.N)
```

### 3.5.2 客户端提交

当模型字段设置了 `choices` 时，客户端通过 POST 请求提交数据，应该使用枚举中定义的实际值（value），而不是显示文字（label）。

例如，上面的 `Article` 模型：

```json
{
    "status": 1,
    "typ": "f"
}
```

其中：

- `status`：提交数字 `1`，对应 `Status.PUB`（发布）。
- `typ`：提交字符串 `"f"`，对应 `Type.F`（比喻）。

**注意：** 不要提交显示文字：

```json
{
    "status": "发布",
    "typ": "比喻"
}
```

因为 `"发布"` 和 `"比喻"` 是供后台或客户端显示的文字，并不是数据库实际存储的值。

如果使用 DRF 的 `ModelSerializer`，还会自动根据模型的 `choices` 对提交的值进行验证，不符合选项的值无法通过验证。

## 3.6 `@property` 只读属性
> 作用：把一个方法伪装成**属性**，调用的时候不用加括号 `()`；只做读取，一般不写保存逻辑。
> 它**不是数据库字段！不会在数据库生成列**，只是在代码层面动态计算出来的值。

示例，直接接在上面的模型里面：
```python
from django.db import models


class Sense(models.Model):
    word_text = models.CharField(max_length=100, blank=True, null=True)
    explanation = models.TextField(blank=True, null=True)

    # 只读属性，调用：obj.full_info  不是 obj.full_info()
    @property
    def full_info(self):
        if self.explanation:
            return f"{self.word_text}：{self.explanation}"
        return self.word_text

    def __str__(self):
        return self.full_info or "无内容"
```

## 3.7 Django 内置的用户模型

Django 内置了用户模型 `User`，用于管理网站用户的基本信息和账号功能，例如登录、密码验证和权限管理。

**常见字段：**

| 字段 | 作用 |
|---|---|
| `username` | 用户名 |
| `password` | 密码（数据库中存储的是哈希值，不是明文） |
| `is_active` | 账号是否启用 |
| `is_staff` | 是否可以登录 Django 管理后台 |
| `is_superuser` | 是否拥有超级用户权限 |
| `email` | 邮箱 |
| `first_name` | 名 |
| `last_name` | 姓 |

**常见操作：**

```python
# 查询并获取用户
user = User.objects.get(username="alice")

# 创建用户（自动处理密码哈希）
user = User.objects.create_user(
    username="alice",
    password="123456",
    email="alice@example.com",
)

# 检查账号是否启用
if not user.is_active:
    print("账号已禁用")
```

**注意：**

- 创建用户时，应该使用 `create_user()` 或 `set_password()` 设置密码，不要直接将明文密码赋给 `password` 字段。
- `is_staff` 表示是否具有登录 Django 管理后台的资格，不代表拥有全部管理权限。
- 如果项目需要额外的用户字段，例如头像、手机号，或者希望使用邮箱作为登录标识，可以考虑自定义用户模型。

# 4. admin.py

## 4.1 导入
```python
from django.contrib import admin  # 导入 admin 模块
from .models import 模型1, 模型2, 模型3 # 导入当前 app 中的模型
```

## 4.2 注册模型
```python
@admin.register(模型1) # 将模型注册到后台管理站点
class 模型1Admin(admin.ModelAdmin): # 继承 admin.ModelAdmin
    list_display = ["字段1", "字段2", "字段3"] # 显示
    search_fields = ["字段4", "字段5"] # 搜索
    list_filter = ["字段6", "字段7"] # 过滤，常填入设置了 choices 的字段

@admin.register(模型2)
class 模型2Admin(admin.ModelAdmin):
    list_display = ["字段1", "字段2"]
    search_fields = ["字段3"]
    list_filter = ["字段4"]
```

## 4.3 get_FOO_display()

在 Django 中，**如果模型字段使用了 `choices`**，Django 会自动提供一个 `get_FOO_display()` 方法，用来获取该字段对应的显示文字。

这里的 `FOO` 代表模型中的字段名称。

### 4.3.1 基本用法

以 `Article` 模型为例：

```python
from django.db import models


# IntegerChoices：值是数字
class Status(models.IntegerChoices):
    # 等号左边：代码常量；
    # 等号右边：第一个值，存入数据库；第二个值，显示文字
    DRAFT = 0, "草稿"
    PUB = 1, "发布"
    RECYCLE = 2, "回收站"


# TextChoices：值是字符串
class Type(models.TextChoices):
    N = "n", "普通"
    F = "f", "比喻"


class Article(models.Model):
    status = models.IntegerField(
        choices=Status.choices,
        default=Status.DRAFT
    )

    typ = models.CharField(
        max_length=1,
        choices=Type.choices,
        default=Type.N
    )
```

Django 会自动提供以下两个方法：

```python
obj.get_status_display()  # 获取 status 字段的显示文字
obj.get_typ_display()     # 获取 typ 字段的显示文字
```

注意：`obj` 代表一条 Article 模型记录。

假设数据库中有一条文章记录：

```python
article = Article.objects.first()
```

这条记录存储于数据库中的字段值为：

```python
article.status  # 0
article.typ     # "n"
```

如果使用 `get_FOO_display()`，则可获取该字段的显示文字：

```python
article.get_status_display()  # "草稿"
article.get_typ_display()     # "普通"
```

两者的区别：

| 获取方式                           | 返回结果   | 说明       |
| ------------------------------ | ------ | -------- |
| `article.status`               | `0`    | 数据库实际存储值 |
| `article.get_status_display()` | `"草稿"` | 对应的显示文字  |
| `article.typ`                  | `"n"`  | 数据库实际存储值 |
| `article.get_typ_display()`    | `"普通"` | 对应的显示文字  |

### 4.3.2 在 admin.py 中使用

例如，我们希望 Django Admin 后台文章列表显示中文状态和类型，而不是数字和字母。

可以这样写：

```python
from django.contrib import admin
from .models import Article


@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):

    list_display = [
        "id",
        "get_status_display", # ⚠️注意：不需要加()
        "get_typ_display", # ⚠️注意：不需要加()
    ]

```

还可以这样写：

```python
from django.contrib import admin
from .models import Article


@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):

    list_display = [
        "id",
        "status_display",
        "typ_display",
    ]

    @admin.display(description="文章状态") # 这是 Django Admin 提供的装饰器，用来自定义列的标题
    # 如果不写这个装饰器的话，列的标题默认显示为 Status display
    def status_display(self, obj):
        return obj.get_status_display()


    @admin.display(description="文章类型")
    # 如果不写这个装饰器的话，列的标题默认显示为 Typ display
    def typ_display(self, obj):
        return obj.get_typ_display()
```

### 4.3.3 不局限于 admin.py

它是 Django 模型实例自动提供的方法，并不是 Django Admin 专属功能。

因此，在视图函数、业务代码、Django Shell 等地方也可以使用：

```python
article = Article.objects.get(id=1)

print(article.get_status_display())
print(article.get_typ_display())
```

### 4.3.4 知识点总结

| 知识点                                 | 作用                   |
| ----------------------------------- | -------------------- |
| `obj.FOO`                 | 获取 choices 字段存储于数据库中的值 |
| `obj.get_FOO_display()`                 | 获取 choices 字段对应的显示文字 |
| `@admin.display(description="...")` | 自定义列的标题            |

注意： `get_FOO_display()` 是 Django 自动提供的，不需要自己在 `models.py` 中定义。只要字段设置了 `choices`，就可以使用。

# 5. views.py
视图常见的编写方式有两种：

- **FBV**（Function-Based View）：基于函数的视图。
- **CBV**（Class-Based View）：基于类的视图。

## 5.1 按需导入模型和序列化器
```python
from .models import 模型1, 模型2, 模型3 # 导入当前 app 中的模型
from .serializers import ( # 导入当前 app 中的序列化器
    模型1Serializer,
    模型2Serializer,
    模型3Serializer,
)
```

## 5.2 APIView
### 5.2.1 初识 APIView
```python
from rest_framework.views import APIView

class 类视图(APIView):
    def get(self, request):
        pass

    def post(self, request):
        pass

    def put(self, request):
        pass

    def patch(self, request):
        pass

    def delete(self, request):
        pass
```

收到 GET 请求时执行 `get()`；收到 POST 请求时执行 `post()`；收到 PUT 请求时执行 `put()`；收到 PATCH 请求时执行 `patch()`；收到 DELETE 请求时执行 `delete()`。

### 5.2.2 APIView 的 `Request` 对象和属性
- `request`：DRF 的 `APIView` 会把请求包装成 DRF 的 `Request` 对象，常用属性如下。

| 属性                     | 作用          | 示例                         |
| ---------------------- | ----------- | -------------------------- |
| `request.method`       | 获取请求方法      | `GET`、`POST`               |
| `request.data`         | 获取请求提交的数据   | `request.data.get('name')` |
| `request.query_params` | 获取 URL 查询参数 | `?name=Tom`                |
| `request.user`         | 当前认证用户      | `request.user`             |

```python
from rest_framework.views import APIView
from rest_framework.response import Response

class RequestInfoView(APIView):

    def get(self, request):
        # 1. request.method：获取请求方法
        # GET /api/request-info/?name=Tom
        method = request.method  # "GET"

        # 2. request.query_params：获取 URL 查询参数
        # 例如 ?name=Tom&age=18

        name = request.query_params.get("name", "未提供")
        age = request.query_params.get("age", "未提供")

        # 3. request.user：获取当前认证用户
        # 未认证时通常是 AnonymousUser
        user = str(request.user)

        return Response({
            "method": method,
            "query_params": {
                "name": name,
                "age": age,
            },
            "user": user,
        })

    def post(self, request):
        # 1. request.method：请求方法
        method = request.method  # "POST"

        # 2. request.data：请求体提交的数据
        # 例如 JSON：{"name": "Tom", "age": 18}
        name = request.data.get("name", "未提供")
        age = request.data.get("age", "未提供")

        # 3. request.user：当前认证用户
        user = str(request.user)

        return Response({
            "method": method,
            "data": {
                "name": name,
                "age": age,
            },
            "user": user,
        })
```
Python 的 .get() 方法通常有两个参数：
```python
字典.get("键名", "默认值")

# "键名"：要获取的字段名。
# "默认值"：如果这个键不存在，就返回这个默认值
# 如果没有写第二个参数（即"默认值"），且要获取的字段名不存在的话，则默认返回 None
```

### 5.2.3 `Response` 对象
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status

class TestView(APIView):

    def get(self, request):
        return Response(
            {'message': '获取成功'},
            status=status.HTTP_200_OK,
        )
```
`Response` 的第一个参数通常是返回的数据，`status` 参数设置真正的 HTTP 状态码。

常见状态码：

| 状态码常量                            | 数值  | 含义         |
| -------------------------------- | --- | ---------- |
| `HTTP_200_OK`                    | 200 | 请求成功       |
| `HTTP_201_CREATED`               | 201 | 创建成功       |
| `HTTP_204_NO_CONTENT`            | 204 | 操作成功，无响应内容 |
| `HTTP_400_BAD_REQUEST`           | 400 | 请求数据无效     |
| `HTTP_401_UNAUTHORIZED`          | 401 | 未通过身份认证    |
| `HTTP_403_FORBIDDEN`             | 403 | 不允许访问      |
| `HTTP_404_NOT_FOUND`             | 404 | 资源不存在      |
| `HTTP_405_METHOD_NOT_ALLOWED`    | 405 | 不支持该请求方法   |
| `HTTP_500_INTERNAL_SERVER_ERROR` | 500 | 服务器内部错误    |

实际开发中，推荐使用 `status.HTTP_...` 常量，而不是到处直接写数字。

## 5.3 ModelViewSet
### 5.3.1 初识 ModelViewSet
```python
from .models import 模型
from .serializers import 模型Serializer
from rest_framework.viewsets import ModelViewSet

class 模型ViewSet(ModelViewSet):
    # 1. 指定数据源
    queryset = 模型.objects.all()

    # 2. 指定序列化器
    serializer_class = 模型Serializer
```
结合当前 app 中的 `urls.py` 文件（后面会学到），可以自动生成一整套标准的 CRUD 路由，无须手写每一条 `path()`。

### 5.3.2 ModelViewSet 自动提供哪些功能？
| HTTP 方法  | 默认 action        | 功能     |
| -------- | ---------------- | ------ |
| `GET`    | `list`           | 获取数据列表 |
| `POST`   | `create`         | 创建数据   |
| `GET`    | `retrieve`       | 获取单条数据 |
| `PUT`    | `update`         | 整体更新   |
| `PATCH`  | `partial_update` | 部分更新   |
| `DELETE` | `destroy`        | 删除数据   |

假设学生 API 的基础路径是 `/api/students/`：
```python
from .models import Student
from .serializers import StudentSerializer
from rest_framework.viewsets import ModelViewSet

class StudentViewSet(ModelViewSet):
    # 1. 指定数据源
    queryset = Student.objects.all()

    # 2. 指定序列化器
    serializer_class = StudentSerializer
```

| 请求方法     | 请求地址               | 功能              |
| -------- | ------------------ | --------------- |
| `GET`    | `/api/students/`   | 查询全部学生          |
| `POST`   | `/api/students/`   | 创建学生            |
| `GET`    | `/api/students/1/` | 查询 ID 为 1 的学生   |
| `PUT`    | `/api/students/1/` | 整体更新 ID 为 1 的学生 |
| `PATCH`  | `/api/students/1/` | 部分更新 ID 为 1 的学生 |
| `DELETE` | `/api/students/1/` | 删除 ID 为 1 的学生   |

注意：这里的 `1` 是学生记录的主键，实际项目中会根据数据库数据变化。

### 5.3.3 重写 ModelViewSet 自带的 CRUD 逻辑
- 基本模板
```python
from rest_framework.viewsets import ModelViewSet
from rest_framework.response import Response
from .models import Student
from .serializers import StudentSerializer

class StudentViewSet(ModelViewSet):
    # ===== 基础配置 =====
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # ===== 一、重写 CRUD 方法 =====

    # GET：查询列表
    def list(self, request, *args, **kwargs):
        pass

    # POST：创建数据
    def create(self, request, *args, **kwargs):
        pass

    # GET：查询单条数据
    def retrieve(self, request, *args, **kwargs):
        pass

    # PUT：整体更新
    def update(self, request, *args, **kwargs):
        pass

    # PATCH：部分更新
    def partial_update(self, request, *args, **kwargs):
        pass

    # DELETE：删除数据
    def destroy(self, request, *args, **kwargs):
        pass

    # ===== 二、重写辅助方法 =====

    # 动态选择序列化器
    def get_serializer_class(self):
        return super().get_serializer_class()

    # 自定义创建逻辑
    def perform_create(self, serializer):
        serializer.save()
```
### 5.3.4 重写辅助方法之 `get_serializer_class()`
- 动态选择序列化器
假设你有两个序列化器（后面会学到）：
```python
# serializers.py

from rest_framework import serializers
from .models import Student


# 查询列表时使用：只返回姓名和年龄
class StudentListSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "age"]


# 创建或查询单条数据时使用：返回所有字段
class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = "__all__"
```
在 `views.py` 中：
```python
from rest_framework.viewsets import ModelViewSet
from .models import Student
from .serializers import StudentSerializer, StudentListSerializer


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # 根据当前操作，动态选择序列化器
    def get_serializer_class(self):
        if self.action == "list":
            return StudentListSerializer

        return StudentSerializer
```
### 5.3.5 重写辅助方法之 `perform_create()`
- 自定义创建逻辑
假设你的 `Student` 模型有一个 `created_by` 字段，用来记录是谁创建了这条学生记录。
```python
# models.py

from django.db import models
from django.conf import settings


class Student(models.Model):
    name = models.CharField(max_length=50)
    age = models.IntegerField()
    email = models.EmailField()

    # 记录创建者
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
    )
```
在 `views.py` 中：
```python
from rest_framework.viewsets import ModelViewSet
from .models import Student
from .serializers import StudentSerializer


class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # 自定义创建逻辑
    def perform_create(self, serializer):
        serializer.save(created_by=self.request.user)
```

## 5.4 模型管理器 `Model.objects.`
在 Django 中，`Model.objects.` 是一个非常重要的知识点。你可以把它理解为：通过 `objects` 管理器，对数据库中的模型数据进行查询、创建、修改和删除。
### 5.4.1 查询数据
```python
# 1. 查询全部学生，返回 QuerySet（查询集）
students = Student.objects.all()

# 2. 条件查询：查询年龄等于 18 的学生
students = Student.objects.filter(age=18)

# 3. 排除条件：查询年龄不等于 18 的学生
students = Student.objects.exclude(age=18)

# 4. 查询单条数据：必须且只能匹配一条记录，否则抛出异常
student = Student.objects.get(pk=1)

# 5. 获取第一条数据，没有数据则返回 None
student = Student.objects.filter(age=18).first()

# 6. 获取最后一条数据
student = Student.objects.filter(age=18).last()
```
### 5.4.2 条件查询：常见字段查找
```python
# 等于
Student.objects.filter(age__exact=18)

# 大于 / 大于等于
Student.objects.filter(age__gt=18)
Student.objects.filter(age__gte=18)

# 小于 / 小于等于
Student.objects.filter(age__lt=18)
Student.objects.filter(age__lte=18)

# 属于指定集合
Student.objects.filter(age__in=[18, 20, 22])

# 字符串包含（contains 区分大小写，具体取决于数据库）
Student.objects.filter(name__contains="张")

# 字符串包含（icontains 通常不区分大小写）
Student.objects.filter(name__icontains="zhang")

# 以指定内容开头 / 结尾
Student.objects.filter(name__startswith="张")
Student.objects.filter(name__endswith="三")

# 字段是否为 NULL
Student.objects.filter(email__isnull=True)
```
### 5.4.3 排序、去重、限制结果
```python
# 按年龄升序排列
Student.objects.order_by("age")

# 按年龄降序排列
Student.objects.order_by("-age")

# 先按年龄升序，再按姓名升序
Student.objects.order_by("age", "name")

# 查询所有不同的年龄值
Student.objects.values("age").distinct()

# 只取前 5 条记录
Student.objects.all()[:5]

# 取第 2 至第 5 条记录（切片右侧不包含）
Student.objects.all()[1:5]
```
### 5.4.4 创建数据
```python
# 方法一：create()，创建并保存，返回模型实例
student = Student.objects.create(
    name="张三",
    age=18,
    email="zhangsan@example.com",
)

# 方法二：实例化对象，再调用 save() 保存
student = Student(
    name="李四",
    age=20,
    email="lisi@example.com",
)
student.save()
```
### 5.4.5 修改数据
```python
# 批量修改：将所有 18 岁学生的年龄改为 19
Student.objects.filter(age=18).update(age=19)

# 修改单个对象
student = Student.objects.get(pk=1)
student.age = 21
student.save()

# 只更新指定字段（适用于已修改的模型实例）
student.age = 22
student.save(update_fields=["age"])
```

### 5.4.6 获取或创建、获取或更新
```python
# 如果 email 对应的学生存在，就获取；否则创建
student, created = Student.objects.get_or_create(
    email="wangwu@example.com",
    defaults={
        "name": "王五",
        "age": 18,
    },
)

# created=True 表示新建；False 表示获取已有记录


# 如果 email 对应的学生存在，就更新；否则创建
student, created = Student.objects.update_or_create(
    email="wangwu@example.com",
    defaults={
        "name": "王五",
        "age": 20,
    },
)
```

### 5.4.7 删除数据
```python
# 删除符合条件的学生
Student.objects.filter(age__lt=18).delete()

# 删除单条记录
student = Student.objects.get(pk=1)
student.delete()

# 注意：以下操作会删除全部学生记录，请勿随意执行！
# Student.objects.all().delete()
```

### 5.4.8 跨表查询

Django ORM 使用双下划线 `__` 实现跨表查询，可以通过模型之间的关联关系，访问其他模型的字段。

例如：

```python
class Author(models.Model):
    name = models.CharField(max_length=50)


class Article(models.Model):
    title = models.CharField(max_length=100)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

**① 基本用法**

```python
# 查询作者姓名为张三的文章
Article.objects.filter(author__name="张三")
```

其中：
- `author`：Article 模型中的外键字段。
- `name`：Author 模型中的字段。
- `__`：连接两个字段，跨越模型关系。

**② 连续跨表查询**

```python
# 假设 Author 还有一个关联 Department 的外键
Article.objects.filter(author__department__name="研发部")
```

可以连续使用双下划线，跨越多个模型关系。

**③ 也可反向查询**

双下划线 `__` 不仅可以通过外键正向查询关联模型的字段，也可以通过 `related_name` 反向查询。

例如：

```python
class Author(models.Model):
    name = models.CharField(max_length=50)


class Article(models.Model):
    title = models.CharField(max_length=100)
    author = models.ForeignKey(
        Author,
        on_delete=models.CASCADE,
        related_name="articles"
    )

```
查询发表过 Django 相关文章的作者：

```python
Author.objects.filter(articles__title__icontains="Django")
```

其中：

- `articles`：`related_name` 设置的反向关联名称。
- `title`：Article 模型中的字段。
- `icontains`：不区分大小写的包含查询。


**④ 在 admin.py 中使用**

双下划线也可以用于 `search_fields`，实现跨表搜索。

```python
@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):

    search_fields = [
        "title",
        "author__name",  # 搜索关联作者的姓名
    ]
```

**知识点总结：**
- `author__name`：跨表访问关联模型的字段。
- `author__department__name`：连续跨越多个模型关系。
- `articles__title__icontains`：可反向查询。

### 5.4.9 批量操作
```python
# 批量创建：一次提交多个模型对象
Student.objects.bulk_create([
    Student(name="学生甲", age=18, email="a@example.com"),
    Student(name="学生乙", age=19, email="b@example.com"),
])

# 批量更新：先获取对象，再修改字段
students = list(Student.objects.filter(age=18))

for student in students:
    student.age = 19

# 将修改后的多个对象批量更新到数据库
Student.objects.bulk_update(students, ["age"])
```

### 5.4.10 统计与判断
```python
# 统计学生总数
total = Student.objects.count()

# 判断是否存在 18 岁的学生，返回 True 或 False
exists = Student.objects.filter(age=18).exists()
```

### 5.4.11 常见使用原则
```python
# filter()：返回 QuerySet，适合查多条或零条数据
students = Student.objects.filter(age__gte=18)

# get()：返回单个模型实例，要求恰好匹配一条记录
student = Student.objects.get(pk=1)

# create()：创建并保存，返回模型实例
student = Student.objects.create(
    name="赵六",
    age=20,
    email="zhaoliu@example.com",
)

# update()：批量更新，返回受影响的记录数
updated_count = Student.objects.filter(age=20).update(age=21)

# delete()：删除符合条件的记录，返回删除统计信息
# deleted_count, details = Student.objects.filter(age=100).delete()
```
### 5.4.12 总结
```python
# 常用指令

Model.objects.all()
Model.objects.all()[number1:number2]
Model.objects.filter()
Model.objects.exclude()
Model.objects.get()
Model.objects.filter()
Model.objects.filter().first()
Model.objects.filter().last()
Model.objects.order_by("字段名")
Model.objects.order_by("-字段名")
Model.objects.values("字段名").distinct()
Model.objects.create()
instance.save()
Model.objects.filter().update()
instance, created = Model.objects.get_or_create()
instance, created = Model.objects.update_or_create()
instance.delete()
Model.objects.count()
Model.objects.filter().exists()


# 细说查询条件

Model.objects.filter(字段名__exact=等于)
Model.objects.filter(字段名__gt=大于)
Model.objects.filter(字段名__gte=大于等于)
Model.objects.filter(字段名__lt=小于)
Model.objects.filter(字段名__lte=小于等于)
Model.objects.filter(字段名__in=[属于,指定,集合])
Model.objects.filter(字段名__contains="字符串包含，区别大小写")
Model.objects.filter(字段名__icontains="字符串包含，通常不区分大小写")
Model.objects.filter(字段名__startswith="以指定内容开头")
Model.objects.filter(字段名__endswith="以指定内容结尾")
Model.objects.filter(字段名__isnull=True) # 查询字段为 NULL 的
Model.objects.filter(模型1的字段名__模型2的字段名="可连续跨表查询、可反向查询")
```

## 5.5 FBV 装饰器
### 5.5.1 初识 @api_view([])
`@api_view([])` 是 Django REST Framework（DRF）提供的 FBV 装饰器，用于将普通 Django 函数视图转换为 DRF API 视图，并指定允许使用的 HTTP 请求方法。

最重要的是：方括号 `[]` 中填写允许的请求方法。

例如：

```python
@api_view(["GET"])
```

表示这个接口只允许使用 `GET` 请求。

### 5.5.2 基础语法
```python
from rest_framework.decorators import api_view
from rest_framework.response import Response


@api_view(["GET"])
def student_list(request):
    # 处理 GET 请求
    return Response({"message": "查询学生列表"})
```

逐行理解：

- `api_view`：从 DRF 导入函数视图装饰器。
- `@api_view(["GET"])`：规定接口只允许 GET 请求。
- `request`：DRF 封装后的请求对象。
- `Response()`：返回 API 响应数据，DRF 会根据内容协商等配置处理响应格式。

注意：`@api_view([])` 如果真的传入空列表，表示没有允许的 HTTP 请求方法，并不是允许所有方法。正常情况下，请求会被拒绝。因此，通常需要填写 `"GET"`、`"POST"` 等方法。

### 5.5.3 常见 HTTP 方法

| 写法                           | 用途     | 常见场景   |
| ---------------------------- | ------ | ------ |
| `@api_view(["GET"])`         | 查询数据   | 获取学生列表 |
| `@api_view(["POST"])`        | 提交数据   | 创建学生   |
| `@api_view(["PUT"])`         | 整体更新   | 替换学生信息 |
| `@api_view(["PATCH"])`       | 部分更新   | 修改学生年龄 |
| `@api_view(["DELETE"])`      | 删除数据   | 删除学生   |
| `@api_view(["GET", "POST"])` | 允许多种方法 | 查询和创建  |

HTTP 方法名一般使用大写字符串。

### 5.5.4 同一个接口允许 GET 和 POST

如果希望同一个函数既能查询学生，又能创建学生，可以这样写：

```python
# views.py

from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status

from .models import Student
from .serializers import StudentSerializer


# 同时允许 GET 和 POST
@api_view(["GET", "POST"])
def student_list(request):

    # GET：查询所有学生
    if request.method == "GET":
        students = Student.objects.all()
        serializer = StudentSerializer(students, many=True)

        return Response(serializer.data)

    # POST：创建学生
    elif request.method == "POST":
        serializer = StudentSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save()

        return Response(
            serializer.data,
            status=status.HTTP_201_CREATED,
        )
```
这里的：
```python
request.method
```
用于判断当前请求的方法。

虽然 `@api_view(["GET", "POST"])` 已经限制了请求方法，但在函数内部仍然可以使用 `request.method` 区分不同业务逻辑。

这里还有一个重要知识点：

```python
serializer = StudentSerializer(students, many=True)
```

因为 `students` 包含多条学生记录，所以要写 `many=True`。如果序列化的是单个学生对象，则通常不需要它。

### 5.5.5 与 `APIView`、`ModelViewSet` 的区别

| 特点        | `@api_view`      | `APIView`            | `ModelViewSet`  |
| --------- | ---------------- | -------------------- | --------------- |
| 视图形式      | FBV               | CBV                    | CBV               |
| HTTP 方法处理 | `request.method` | `get()`、`post()` 等方法 | 内置 CRUD actions |
| 代码灵活性     | 适合简单接口           | 适合自定义复杂逻辑            | 适合标准 CRUD       |
| 默认 CRUD   | 不提供              | 不提供                  | 提供              |

你可以这样记忆：

- `@api_view`：函数写接口。
- `APIView`：类写接口。
- `ModelViewSet`：快速构建标准增删改查接口。

## 5.6 额外业务功能
### 5.6.1 初识 @action()

`@action()` 是 Django REST Framework（DRF）中用于 给 `ViewSet` 或 `ModelViewSet` **添加**自定义 API 接口的装饰器。

你已经学过 `ModelViewSet` 的标准 CRUD 方法，例如 `list()`、`create()`、`retrieve()`。如果现在想增加一个不属于标准 CRUD 的功能，例如：

- 查询某个学生的成绩
- 给学生重置密码
- 批量审核学生
- 查询学生的个人资料

就可以使用 `@action()`。

一句话记忆：**标准 CRUD 用内置方法，额外业务功能用 `@action()`。**

### 5.6.2 基础语法
```python
from rest_framework.viewsets import ModelViewSet
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Student
from .serializers import StudentSerializer


class StudentViewSet(ModelViewSet):

    # 标准 CRUD 的基础配置
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # ==========================================
    # 自定义接口：查询所有成年学生
    # ==========================================

    @action(
        detail=False,                 # False：查询集合，不需要指定学生 ID
        methods=["get"],              # 只允许 GET 请求
        url_path="adult-students",    # 自定义 URL 路径
    )
    def get_adults(self, request):
        # 第一步：查询年龄大于或等于 18 岁的学生
        students = Student.objects.filter(age__gte=18)

        # 第二步：将多条学生记录转换为序列化数据
        serializer = self.get_serializer(students, many=True)

        # 第三步：返回 API 响应
        return Response(serializer.data)
```
假设原来 `StudentViewSet` 的基础路由是 `/api/students/`，只需要在这个基础路由后加上自定义的 `url_path`，即 `/api/students/adult-students/`，请求就会访问该 `@action()` ，并执行 `get_adults()` 方法。

## 5.7 过滤后端

### 5.7.1 初识 DjangoFilterBackend

`DjangoFilterBackend` 是 Django REST Framework（DRF）中常用的过滤后端，可以让用户通过 URL 查询参数筛选数据，而不需要自己手动编写大量的判断逻辑。

例如，你有一个学生列表接口：

```python
GET /api/students/
```

希望查询年龄大于等于 18 岁的学生，可以通过 URL 传递参数：

```python
GET /api/students/?age__gte=18
```

希望查询指定性别的学生：

```python
GET /api/students/?gender=男
```

这就是 `DjangoFilterBackend` 的主要用途：把 URL 中的查询参数转换成 Django ORM 的过滤条件。

### 5.7.2 安装与配置

#### 5.7.2.1 安装依赖
在 VS Code 的终端中执行：

```bash
python -m pip install django-filter
```

`django-filter` 是一个独立的第三方库，需要单独安装。
#### 5.7.2.2 注册应用
打开项目的 `settings.py`，在 `INSTALLED_APPS` 中添加：

```python
INSTALLED_APPS = [
    # Django 自带应用
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Django REST Framework
    "rest_framework",

    # Django 过滤库
    "django_filters",

    # 自己的应用
    "students",
]
```

注意：Python 包的安装名称是 `django-filter`，在 `INSTALLED_APPS` 中的注册名称是 `django_filters`。
#### 5.7.2.3 配置 DRF 的过滤后端
有两种配置方式。

- 方式一：全局配置

在 `settings.py` 中添加：

```python
REST_FRAMEWORK = {
    # 全局启用 DjangoFilterBackend
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
    ],
}
```

这样，所有使用 DRF 的视图默认都会启用这个过滤后端。

- 方式二：单个视图配置

```python
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework.viewsets import ModelViewSet

class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    # 只为当前视图启用过滤
    filter_backends = [DjangoFilterBackend]
```

如果你只想让部分接口支持过滤，建议先学习第二种方式，更容易理解过滤功能的作用范围。
### 5.7.3 `filterset_fields`

这是最适合初学者掌握的方式，可以快速指定哪些字段允许通过 URL 筛选。

#### 5.7.3.1 示例模型 `models.py`
假设你的学生模型如下：

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=50)
    age = models.IntegerField()
    gender = models.CharField(max_length=10)
    city = models.CharField(max_length=50)

    def __str__(self):
        return self.name
```

假设数据库中有以下学生：

| id | name | age | gender | city |
| -- | ---- | --- | ------ | ---- |
| 1  | 张三   | 18  | 男      | 北京   |
| 2  | 李四   | 20  | 男      | 上海   |
| 3  | 王五   | 19  | 男      | 广州   |
| 4  | 赵六   | 22  | 女      | 上海   |
| 5  | 七妹   | 16  | 女      | 香港   |
#### 5.7.3.2 编写视图 `views.py`
```python
from rest_framework.viewsets import ModelViewSet
from django_filters.rest_framework import DjangoFilterBackend

from .models import Student
from .serializers import StudentSerializer


class StudentViewSet(ModelViewSet):
    # 设置基础查询集
    queryset = Student.objects.all()

    # 指定序列化器
    serializer_class = StudentSerializer

    # 启用 DjangoFilterBackend
    filter_backends = [DjangoFilterBackend]

    # 指定允许过滤的字段
    filterset_fields = ["name", "age", "gender", "city"]
```

重点理解这两行：

```python
filter_backends = [DjangoFilterBackend]
filterset_fields = ["name", "age", "gender", "city"]
```

- `filter_backends`：指定使用什么过滤后端。
- `filterset_fields`：指定允许用户通过查询参数筛选哪些模型字段。
#### 5.7.3.3 实际请求示例
假设路由已经注册为 `/api/students/`。

- 示例 1：按性别过滤

`GET /api/students/?gender=男`

返回张三、李四、王五。因为三人的 gender 都是“男”。

- 示例 2：按城市过滤

`GET /api/students/?city=上海`

返回李四、赵六。

- 示例 3：组合过滤

`GET /api/students/?gender=女&city=香港`

返回同时满足两个条件的学生，即七妹。

注意：多个查询参数默认是 AND（并且）关系。 也就是说，数据必须同时满足所有过滤条件。
### 5.7.4 进阶用法：支持大于、小于等条件

`filterset_fields` 的简单列表写法主要提供字段的精确匹配。如果需要年龄大于等于某个值，或者小于某个值，就可以使用字典写法指定过滤查找类型。

```python
class StudentViewSet(ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    filter_backends = [DjangoFilterBackend]

    # 为每个字段指定允许使用的过滤方式
    filterset_fields = {
        "name": ["exact", "icontains"],
        "age": ["exact", "gt", "gte", "lt", "lte"],
        "gender": ["exact"],
        "city": ["exact", "icontains"],
    }
```

常见的查找类型：

| 查找类型        | 含义            | URL 示例               |
| ----------- | ------------- | -------------------- |
| `exact`     | 精确匹配          | `?age=18`            |
| `gt`        | 大于            | `?age__gt=18`        |
| `gte`       | 大于等于          | `?age__gte=18`       |
| `lt`        | 小于            | `?age__lt=18`        |
| `lte`       | 小于等于          | `?age__lte=18`       |
| `icontains` | 包含指定文本，不区分大小写 | `?name__icontains=张` |

这里的 `__` 是 Django ORM 的双下划线查找语法。

例如：

```python
GET /api/students/?age__gte=18
```

相当于：

```python
Student.objects.filter(age__gte=18)
```

会筛选出年龄大于或等于 18 岁的学生。

再比如：

```python
GET /api/students/?name__icontains=张
```

相当于：

```python
Student.objects.filter(name__icontains="张")
```

会筛选名字中包含“张”的学生。

注意： 这里的 `filterset_fields` 字典是在声明允许使用的过滤方法，不是让你直接填写过滤值。具体值由请求 URL 传入。

## 5.8 数据解析器【选学】

### 5.8.1 什么是数据解析器

在 Django REST Framework（DRF）中，数据解析器（Parser）用于解析客户端发送的请求数据，将请求体（Request Body）中的原始数据转换为 Python 可以处理的数据。

例如，Flutter 客户端向 Django 后端发送 POST 请求时，可能使用不同的数据格式：

- JSON：`application/json`
- 文件上传：`multipart/form-data`
- 普通表单：`application/x-www-form-urlencoded`

**DRF 内置了默认的数据解析器，会根据客户端请求头中的 `Content-Type` 自动选择合适的解析器。**

常见的解析器：

| 解析器 | 作用 | 对应 Content-Type |
|---|---|---|
| `JSONParser` | 解析 JSON 数据 | `application/json` |
| `MultiPartParser` | 解析表单数据和文件上传 | `multipart/form-data` |
| `FormParser` | 解析普通表单数据 | `application/x-www-form-urlencoded` |

对于 Flutter + DRF 前后端分离项目，主要使用前两种即可，`FormParser` 一般不需要特别关注。

### 5.8.2 默认解析器

DRF 默认已经配置好了以下解析器：

```python
REST_FRAMEWORK = {

    "DEFAULT_PARSER_CLASSES": [
        "rest_framework.parsers.JSONParser",
        "rest_framework.parsers.FormParser",
        "rest_framework.parsers.MultiPartParser",
    ],

}
```

**注意：以上是 DRF 内置的默认配置，不需要自己在 `settings.py` 中重复编写。**

因此，通常不需要在 `APIView` 或 `ModelViewSet` 中额外配置 `parser_classes`，DRF 就能自动处理客户端提交的 JSON 数据和文件上传请求。

例如：

```python
def post(self, request):

    # 获取客户端提交的数据
    username = request.data.get("username")

    # 获取客户端上传的文件
    avatar = request.FILES.get("avatar")
```

### 5.8.3 限制解析器

一般情况下不需要配置解析器。

但如果某个接口只允许接收特定格式的数据，可以使用 `parser_classes` 限制允许使用的解析器。

例如：某个接口只允许接收 JSON 数据，不允许客户端使用 `multipart/form-data` 上传文件。

**CBV（APIView）示例：**

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.parsers import JSONParser


class UserView(APIView):

    # 当前接口只允许接收 JSON 数据
    parser_classes = [JSONParser]

    def post(self, request):

        username = request.data.get("username")

        return Response({
            "username": username
        })
```

**FBV（函数视图）示例：**

```python
from rest_framework.decorators import api_view, parser_classes
from rest_framework.parsers import JSONParser
from rest_framework.response import Response


@api_view(["POST"])
@parser_classes([JSONParser])
def user_create(request):

    username = request.data.get("username")

    return Response({
        "username": username
    })
```

如果客户端使用不允许的请求格式，例如向上面的接口发送 `multipart/form-data`，DRF 会返回 `415 Unsupported Media Type`（不支持的媒体类型）。

### 5.8.4 学习总结

关于数据解析器，只需要记住以下几点：

1. Parser（数据解析器）负责将客户端发送的数据转换为 Python 数据。
2. DRF 内置默认解析器，会根据请求头 `Content-Type` 自动选择合适的解析器。
3. `request.data` 用于获取解析后的请求数据。
4. `request.FILES` 用于获取上传的文件。
5. 一般不需要手动配置 `parser_classes`，只有需要限制接口允许接收的数据格式时才需要配置。

# 6. urls.py
## 6.1 `urls.py` 是什么？

`urls.py` 是 Django 项目中用于配置 URL 路由的文件，主要负责将用户请求的 URL 分配给对应的视图函数或视图类。

你可以把 Django 网站理解成一家医院：

- `urls.py`：挂号处，根据需求安排去哪个科室。
- `views.py`：医生，负责处理具体业务。
- `models.py`：数据库模型，负责定义数据结构。
- `serializers.py`：DRF 序列化器，负责数据转换与校验。

例如，用户访问：

```python
http://127.0.0.1:8000/api/students/
```

Django 会根据 URL 路由配置，找到对应的视图，执行查询学生数据、序列化数据等操作，最后返回响应。

## 6.2 项目主路由与 App 路由
Django 项目通常将路由分为**项目主路由**和 **App 路由**。

- **项目主路由**：负责引入各个 App 的路由，并设置统一的 URL 前缀。
- **App 路由**：负责配置当前 App 的具体接口，包括普通视图、类视图和 DRF 的 ViewSet 接口。
## 6.3 项目主路由

一个典型的 Django 项目主路由文件如下：

```python
# 项目主路由：项目/config/urls.py

from django.contrib import admin
from django.urls import path, include # 导入路由配置函数

urlpatterns = [ # Django 默认识别的路由列表
    # Django 后台管理
    path("admin/", admin.site.urls), # 将 /admin/ 分配给后台管理系统

    # 学生列表页面
    path("api/", include("students.urls")), # 把 students 应用的 urls.py 中的路由挂载到 /api/ 前缀下
]
```
> include() 函数挂载路由前缀

## 6.4 App 路由

### 6.4.1 基本结构

一个典型的 App 路由文件如下：

```python
# 项目/App/urls.py

# 1. 导入 path，用于定义 URL 路由规则
from django.urls import path

# 2. 导入当前 App 的 views.py
from . import views


# 3. urlpatterns 路由列表
urlpatterns = [
    # 1. 普通 FBV：直接传入函数
    # --------------------------------------------------------
    # 当用户访问 /api/students/，Django 会调用 views.student_list
    path("students", views.student_list, name="student-list"),


    # 2. 动态参数：从 URL 中获取整数 id
    # --------------------------------------------------------
    # <int:id> 表示从 URL 中获取一个整数，并传递给视图
    # 例如访问 /api/students/1/，id 的值就是 1
    path("students/<int:id>/", views.student_detail, name="student-detail"),

    # 3. CBV：使用 .as_view() 转换为可调用的视图
    # --------------------------------------------------------
    # 假设 views.py 中定义了 LoginView 类
    path("login/", views.LoginView.as_view(), name="login"),

]
```

**补充知识点：**

- `name`：路由名称，用于反向解析 URL。
- `<int:id>`：接收整数类型的**动态参数**，传递给视图函数的 `id` 参数。
- 注意：视图函数必须接收同名参数 id
- 注意：`views.student_list` 、`views.student_detail` 后面没有括号。

正确：

```python
path("students/", views.student_list)
```

错误：

```python
path("students/", views.student_list())
```

因为路由需要保存视图函数本身，等到请求到来时再调用，而不是在配置路由时提前执行函数。

### 6.4.2 DRF 路由器

如果项目使用 `ModelViewSet` 或 `ViewSet`，通常使用 `DefaultRouter` **自动生成**路由，不必为每个 CRUD 操作手动写一个 `path()`。

```python
# ============================================================
# 使用 DRF Router 配置 ViewSet
# ============================================================

# 1. 导入 DRF 路由器
from rest_framework.routers import DefaultRouter

# 2. 导入当前 App 中的视图集
from .views import BookViewSet, OtherViewSet

# 3. 创建路由器对象
router = DefaultRouter()

# 4. 注册视图集
# "books", "others" 是 URL 前缀，末尾不需要加斜杠 /
# BookViewSet, OtherViewSet 是负责处理请求的视图集
# basename 是生成路由名称时使用的基础名称
router.register("books", BookViewSet, basename="book")
router.register("others", OtherViewSet, basename="other")

# 5. 将路由器自动生成的路由加入 urlpatterns
# *router.urls 表示把 router.urls 中的路由逐项展开
urlpatterns = [
    *router.urls,
]
```
`*router.urls` 自动生成的路由
```
+---- GET     /api/books/      获取图书列表
|
+---- POST    /api/books/      创建图书
|
+---- GET     /api/books/1/    获取图书详情
|
+---- PUT     /api/books/1/    完整更新图书
|
+---- PATCH   /api/books/1/    部分更新图书
|
+---- DELETE  /api/books/1/    删除图书
```

如果项目已经有普通路由，可以直接混合使用：

```python
urlpatterns = [
    # 普通 FBV
    path("bulletin-board/", views.bulletin_board, name="bulletin-board"),

    # 普通 CBV
    path("login/", views.LoginView.as_view(), name="login"),

    # DRF Router 自动生成的路由
    *router.urls,
]
```
### 6.4.3 App 路由核心格式总结

```python
from django.urls import path
from . import views
from rest_framework.routers import DefaultRouter
from .views import 视图集

router = DefaultRouter()
router.register("路由地址", 视图集, basename="基础路由名称")

urlpatterns = [
path("路由地址/", views.视图函数, name="路由名称"),
path("路由地址/动态参数/", views.视图函数, name="路由名称"),
path("路由地址/", views.视图类.as_view(), name="路由名称"),
*router.urls,
]
```

# 7. serializers.py

## 7.1 什么是 Serializer（序列化器）？

在 Django REST Framework（DRF）中，序列化器可以将 Django 模型对象或查询集转换为适合 API 输出的数据。"序列化" ≈ "json化"。

例如，数据库中有一本图书：

```python
# 数据库中的 Book 模型对象
book.title = "Python 入门"
book.price = 299
```

经过序列化器处理后，可以输出类似以下 JSON 数据：

```json
{
    "title": "Python 入门",
    "price": "299.00"
}
```

注意：`DecimalField` 默认通常以字符串形式输出十进制数值。

**记忆小窍门：**

```text
JSON 格式数据 <————> 序列化器 <————> Django 模型对象


序列化：json <———— 模型对象
反序列化：json ————> 模型对象
```

严格来说，`ModelSerializer` 负责将模型对象转换为基本数据类型，之后由 DRF 的 Renderer 将数据渲染为 JSON 等格式。

```text
数据库中的模型对象
        |
        v
ModelSerializer 将模型数据转换为基本数据类型
        |
        v
DRF 将数据渲染为 JSON 格式
        |
        v
返回客户端
```

## 7.2 准备 Django 模型

在学习序列化器前，先准备一个图书模型。

文件：`models.py`

```python
from django.db import models


class Book(models.Model):
    # 图书名称，最多 100 个字符
    title = models.CharField(max_length=100)

    # 图书价格：最多 8 位数字，其中 2 位小数
    price = models.DecimalField(max_digits=8, decimal_places=2)

    # 图书库存：非负整数，默认值为 0
    stock = models.PositiveIntegerField(default=0)

    def __str__(self):
        # 在 Django Admin 后台等位置显示图书名称
        return self.title
```

创建模型后，需要执行数据库迁移：

```bash
# 根据模型变更生成迁移文件
python manage.py makemigrations

# 将迁移应用到数据库
python manage.py migrate
```

## 7.3 ModelSerializer（模型序列化器）

`ModelSerializer` 是 DRF 提供的序列化器类，可以根据 Django 模型自动生成字段，减少重复代码。

文件：`serializers.py`

```python
from rest_framework import serializers
from .models import Book


class BookSerializer(serializers.ModelSerializer):

    # 序列化器的元配置
    class Meta:
        # 指定当前序列化器对应的 Django 模型
        model = Book

        # 输出和输入全部字段（虽简洁，但不推荐）
        # fields = "__all__"

        # 明确指定需要输出和输入的字段
        fields = ["id", "title", "price", "stock"]

        # 将 id 设置为只读字段，只输出，不接收客户端写入
        read_only_fields = ["id"]
```

后端返回：

```json
{
    "id": 1,
    "title": "Python 入门",
    "price": "39.90",
    "stock": 100
}
```

实际开发中，建议明确列出 `fields`，这样可以控制 API 输出和输入的内容，避免模型新增字段后意外暴露不需要的数据。

**另外要注意：** 在 DRF 中，如果客户端提交了一个不在序列化器 `fields` 中的字段，默认情况下，DRF 会忽略这个字段，不会报错，也不会将它保存到数据库。

例如：

```python
# serializers.py

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ["title", "price"]
```

客户端提交：

```json
{
    "title": "Python 入门",
    "author": "张三",
    "price": "39.90"
}
```

这里的 `author` 不在 `fields` 中。

执行：

```python
serializer = BookSerializer(data=request.data)

print(serializer.is_valid())  # True
print(serializer.validated_data)
```

结果：

```json
{
    "title": "Python 入门",
    "price": "39.90"
}
```

可以看到：

- `title`：正常接收。
- `author`：被忽略，不会进入 `validated_data`。
- `price`：正常接收。

补充：

如果你希望客户端提交了未定义的字段时直接报错，需要自己增加额外的检查逻辑，DRF 默认不会因为多余字段而判定验证失败。


## 7.4 序列化

### 7.4.1 序列化单个模型对象

```python
# 查询一本图书
book = Book.objects.get(id=1)

# 将模型对象转换为序列化后的数据
serializer = BookSerializer(book)

# 获取序列化后的数据
print(serializer.data)
```

输出内容类似：

```json
{
    "id": 1,
    "title": "Python 入门",
    "price": "299.00",
    "stock": 10
}
```

### 7.4.2 序列化多个模型对象

如果需要输出多本图书，使用 `many=True`。

```python
# 查询所有图书
books = Book.objects.all()

# many=True 表示传入的是多个模型对象
serializer = BookSerializer(books, many=True)

# 获取所有图书的序列化数据
print(serializer.data)
```

此时，`serializer.data` 返回的是包含多本图书数据的列表。

### 7.4.3 默认返回的 JSON

默认情况下，DRF 的 `ModelSerializer` 会根据模型字段名称，自动生成对应的 JSON 键名。

例如，有一个 `Book` 模型：

```python
# models.py

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=50)
    price = models.DecimalField(max_digits=6, decimal_places=2)
```

创建序列化器：

```python
# serializers.py

from rest_framework import serializers
from .models import Book

class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = "__all__"  # 返回模型的所有字段
```

默认返回的 JSON：

```json
{
    "id": 1,
    "title": "Python 入门",
    "author": "张三",
    "price": "39.90"
}
```

可以看到，JSON 的键名默认与模型字段名称一致。

### 7.4.4 修改 JSON 键名

如果希望返回给客户端的 JSON 使用其他键名，可以在序列化器中使用 `source` 参数。

`source` 用于指定当前序列化器字段对应的模型字段，而序列化器字段名称则决定最终 JSON 中的键名。

基本语法：

```python
自定义键名 = serializers.字段类型(source="模型字段名称")
```

例如：

```python
# serializers.py

class BookSerializer(serializers.ModelSerializer):

    book_name = serializers.CharField(source="title")
    writer = serializers.CharField(source="author")

    class Meta:
        model = Book
        fields = ["id", "book_name", "writer", "price"]
        read_only_fields = ["id"]
```

返回的 JSON：

```json
{
    "id": 1,
    "book_name": "Python 入门",
    "writer": "张三",
    "price": "39.90"
}
```

这里：

- `book_name`：自定义的 JSON 键名。
- `source="title"`：指定它对应模型中的 `title` 字段。
- `writer`：自定义的 JSON 键名。
- `source="author"`：指定它对应模型中的 `author` 字段。

注意：

`source` 不会修改数据库中的字段名称，只会改变序列化器字段与模型字段之间的对应关系。

**补充：**

`source` 同样会影响反序列化。当客户端提交 JSON 数据时，必须使用序列化器中定义的字段名称（自定义键名），而不是 `source` 指向的模型字段名称。

例如，上面的序列化器：

```python
book_name = serializers.CharField(source="title")
writer = serializers.CharField(source="author")
```

客户端应该提交：

```json
{
    "book_name": "Python 入门",
    "writer": "张三"
}
```

而不是：

```json
{
    "title": "Python 入门",
    "author": "张三"
}
```

DRF 会自动通过 `source` 将客户端提交的自定义键名映射到对应的模型字段。

也就是说：

- 客户端提交 `book_name`，DRF 将其映射到模型的 `title` 字段。
- 客户端提交 `writer`，DRF 将其映射到模型的 `author` 字段。

**记住：** 自定义序列化器字段名称后，客户端提交 JSON 时也要使用自定义后的字段名称。

### 7.4.5 添加嵌套结构

除了修改 JSON 键名，还可以使用 `source` 访问外键关联对象的字段，从而生成嵌套结构。

例如，有两个模型：

```python
# models.py

class Author(models.Model):
    name = models.CharField(max_length=50)


class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
```

希望返回的 JSON 中，图书的作者不再只是一个 ID，而是包含作者的详细信息。

可以这样编写序列化器：

```python
# serializers.py

class BookSerializer(serializers.ModelSerializer):

    # 通过外键访问作者的 name 字段
    # 格式：source="外键字段.关联字段"
    author_name = serializers.CharField(source="author.name")

    class Meta:
        model = Book
        fields = ["id", "title", "author_name"]
```

返回的 JSON：

```json
{
    "id": 1,
    "title": "Python 入门",
    "author_name": "张三"
}
```

还可以进一步使用 `source` 访问多层外键关联字段。

例如：

```python
# 访问：图书 -> 作者 -> 所属出版社 -> 出版社名称

publisher_name = serializers.CharField(
    source="author.publisher.name"
)
```

如果希望返回真正的嵌套 JSON 对象，而不是简单地把关联字段放在同一层，可以使用嵌套序列化器：

```python
# serializers.py

class AuthorSerializer(serializers.ModelSerializer):

    class Meta:
        model = Author
        fields = ["id", "name"]


class BookSerializer(serializers.ModelSerializer):

    # 将作者信息嵌套到 author 键中
    author = AuthorSerializer(read_only=True)

    class Meta:
        model = Book
        fields = ["id", "title", "author"]
```

返回的 JSON：

```json
{
    "id": 1,
    "title": "Python 入门",
    "author": {
        "id": 1,
        "name": "张三"
    }
}
```


## 7.5 反序列化

### 7.5.1 基本用法

将 Json 数据反序列化为 Django 模型对象

```python
# 示例：将客户端提交的 JSON 数据保存到数据库

from rest_framework import serializers
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from django.db import models


# ==================== models.py ====================

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=50)


# ==================== serializers.py ====================

class BookSerializer(serializers.ModelSerializer):

    class Meta:
        model = Book
        fields = "__all__"


# ==================== views.py ====================

class BookCreateView(APIView):

    def post(self, request):

        # 1. 接收客户端提交的 JSON 数据
        serializer = BookSerializer(data=request.data)

        # 2. 验证数据
        if serializer.is_valid():

            # 3. 反序列化并保存到数据库
            # 自动调用 create() 方法，创建 Book 模型对象
            serializer.save()

            # 4. 返回序列化后的数据
            return Response(
                serializer.data,
                status=status.HTTP_201_CREATED
            )

        # 验证失败，返回错误信息
        return Response(
            serializer.errors,
            status=status.HTTP_400_BAD_REQUEST
        )
```

核心知识点：

- `BookSerializer(data=request.data)`：将客户端提交的数据交给序列化器。
- `serializer.is_valid()`：验证提交的数据。
- `serializer.save()`：将验证后的数据转换为模型对象并保存到数据库。
- `serializer.data`：获取序列化后的数据。
- `serializer.save()` 根据是否传入已有模型对象，自动选择创建（`create()`）或更新（`update()`）操作。

### 7.5.2 额外参数
`serializer.save()` 可以传入额外参数

```python
# 方式一：不传参数，直接保存客户端提交的数据
serializer.save()

# 方式二：传入额外参数
serializer.save(author="张三")
```

传入的参数会合并到序列化器验证后的数据中，并在保存时使用。

例如，客户端只提交书名，作者由后端指定：

```python
# 客户端提交：
# {"title": "Python 入门"}

serializer = BookSerializer(data=request.data)

if serializer.is_valid():
    # 后端指定 author，不需要客户端提交
    serializer.save(author="张三")
```

注意： `serializer.save(author="张三")` 中传入的参数会覆盖客户端提交的同名字段。对于 `ModelSerializer`，最终会通过 `create()` 或 `update()` 保存数据。

### 7.5.3 自动查询关联对象

假如客户端通过 POST 请求提交了如下 JSON 数据：

```json
{
    "title": "Python 入门教程",
    "author_id": 3
}
```

其中 `author_id` 是一个外键 ID，而我们希望 DRF 根据这个 ID 自动查询对应的作者对象，并将其关联到图书模型，可以使用 `serializers.PrimaryKeyRelatedField`。

示例代码：

```python
# models.py

class Author(models.Model):
    name = models.CharField(max_length=50)


class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)


# serializers.py

class BookSerializer(serializers.ModelSerializer):

    # 接收 author_id，自动查询对应的 Author 对象
    author_id = serializers.PrimaryKeyRelatedField(
        queryset=Author.objects.all(),
        source="author"
    )

    class Meta:
        model = Book
        fields = ["id", "title", "author_id"]
```

参数说明：

- `queryset`：指定允许关联的对象范围，同时用于根据 ID 查询对象。
- `source`：指定当前序列化器字段对应的模型字段。

注意：

- DRF 会自动根据 `author_id` 查询对应的 `Author` 对象，无须手动使用 `objects.get()`。
- 如果传入的 ID 不存在，DRF 会返回验证错误。

## 7.6 在 views.py 中使用序列化器

### 7.6.1 FBV 中使用序列化器

使用 `@api_view` 装饰器，将普通 Python 函数转换为 DRF API 视图。

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from .models import Book
from .serializers import BookSerializer


@api_view(["GET"])
def book_list(request):
    books = Book.objects.all()
    serializer = BookSerializer(books, many=True)
    return Response(serializer.data)
```

特点：

- 使用函数定义视图。
- 需要手动查询数据、调用序列化器和返回响应。
- 适合简单、灵活的 API 接口。

### 7.6.2 APIView 中使用序列化器

使用 `APIView` 编写类视图，通过 `get()`、`post()` 等方法处理不同的 HTTP 请求。

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from .models import Book
from .serializers import BookSerializer


class BookListView(APIView):

    def get(self, request):
        books = Book.objects.all()
        serializer = BookSerializer(books, many=True)
        return Response(serializer.data)
```

特点：

- 使用类定义视图。
- 不同请求方法可以写在不同的方法中。
- 查询数据、调用序列化器、返回响应，通常仍然需要自己编写。

例如，后续可以增加 `post()` 方法，实现创建图书的功能。

### 7.6.3 ModelViewSet 中使用序列化器

如果使用 `ModelViewSet`，DRF 可以自动提供常见的增删改查操作。

```python
from rest_framework.viewsets import ModelViewSet
from .models import Book
from .serializers import BookSerializer


class BookViewSet(ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

只需要配置 `queryset` 和 `serializer_class`，DRF 就可以根据路由和 HTTP 请求，执行相应的操作。

默认包含以下操作：

| HTTP 方法 | 操作   | 默认行为               |
| ------- | ---- | ------------------ |
| GET     | 查询列表 | `list()`           |
| GET     | 查询单条 | `retrieve()`       |
| POST    | 创建   | `create()`         |
| PUT     | 完整更新 | `update()`         |
| PATCH   | 部分更新 | `partial_update()` |
| DELETE  | 删除   | `destroy()`        |

这里的 `BookSerializer` 负责数据的序列化和反序列化，而 `ModelViewSet` 帮你组织常见的 CRUD 逻辑。

注意：`ModelViewSet` 还需要通过路由注册才能生成对应的 URL，例如：

```python
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register("books", BookViewSet, basename="book")

urlpatterns = router.urls
```

# 8. authentications.py 和 permissions.py

## 8.1 Authentication（身份认证）

**Authentication 的作用是识别当前请求来自谁。**

例如，用户登录成功后，服务器发给客户端一个 JWT Token。客户端之后访问需要登录的 API 时，在请求头中携带这个 Token，DRF 就可以验证 Token 并识别用户身份。

### 8.1.1 常见认证方式

| 认证方式 | 说明 |
|---|---|
| `SessionAuthentication` | 使用 Django Session 识别用户 |
| `JWTAuthentication` | 使用 JWT Token 认证用户身份 |

### 8.1.2 Authentication、Permission 与 APIException 的关系

可以把它们理解为请求处理过程中的三个不同职责。

```text
客户端发送请求
        |
        v
Authentication --> 你是谁？
识别用户身份
        |
        v
Permission --> 你有权做什么？
检查是否允许访问
        |
        v
执行视图中的业务逻辑
        |
        +---- 遇到 API 异常 APIException
        |          |
        |          v
        |     DRF 转换为错误响应
        |
        v
返回正常响应
```

例如：

- Token 无效：身份认证可能失败。
- 用户没有修改权限：权限检查可能拒绝访问。
- 图书不存在：视图可以抛出 `NotFound`。
- 图书库存不足：业务逻辑可以抛出自定义异常。

## 8.2 JWTAuthentication

`JWTAuthentication` 是 `djangorestframework-simplejwt` 提供的 JWT 认证类。

JWT 是 JSON Web Token 的缩写，常用于 Web API 的用户身份认证。

### 8.2.1 第一步：安装依赖

在终端执行：

```bash
python -m pip install djangorestframework-simplejwt
```

### 8.2.2 第二步：配置认证方式

DRF 可以在 `settings.py` 中全局配置认证方式，也可以在视图中通过 `authentication_classes` 属性单独配置。**我推荐优先使用全局配置。**

**方式一：全局配置（`settings.py`）**

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
}
```

全局配置后，默认使用 JWT 认证的视图不需要重复声明。

**方式二：视图单独配置**

在 `APIView` 或 `ModelViewSet` 中：

```python
# CBV 用属性配置

from rest_framework.views import APIView
from rest_framework_simplejwt.authentication import JWTAuthentication


class BookView(APIView):
    authentication_classes = [JWTAuthentication]
```

在函数视图中：

```python
# FBV 用装饰器配置

from rest_framework.decorators import (
    api_view,
    authentication_classes,
)
from rest_framework_simplejwt.authentication import JWTAuthentication


@api_view(["GET"])
@authentication_classes([JWTAuthentication])
def book_list(request):
    pass
```

**注意：**

- `DEFAULT_AUTHENTICATION_CLASSES`：配置全局默认认证方式。
- 属性配置、装饰器配置的优先级高于全局默认配置。

### 8.2.3 第三步：客户端携带 Token

客户端请求 API 时，在 HTTP 请求头中加入：

```http
Authorization: Bearer 你的JWT_TOKEN
```

其中：

- `Authorization`：HTTP 请求头名称。
- `Bearer`：表示使用 Bearer Token 认证方案。
- `你的JWT_TOKEN`：登录成功后获得的 Token。

### 8.2.4 第四步：在视图中获取用户

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response


@api_view(["GET"])
@permission_classes([IsAuthenticated])
def my_profile(request):
    # 获取当前通过认证的用户
    user = request.user

    # 返回当前用户的信息
    return Response({
        "username": user.username,
    })
```

这里的 `IsAuthenticated` 表示只有已认证用户才能访问。

如果请求没有有效的认证信息，DRF 会根据认证方式和请求情况返回相应的认证错误响应。

### 8.2.5 `access_token`

#### 8.2.5.1 什么是 `access_token` ？

- 身份凭证： 用于证明请求对应的用户身份。
- 无需每次提交密码： 登录后，后续请求只需携带 Token。
- 具有有效期： 过期后不能继续正常使用。
- 需要妥善保管： Token 泄露后，其他人可能在其有效期内冒充用户发起请求。

#### 8.2.5.2 设置 `access_token` 过期时间

```python
# settings.py

from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(days=7), # 设置7天后过期
}
```
#### 8.2.5.3 登录成功后，传回 `access_token`

```python
# views.py

from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework.permissions import AllowAny
from rest_framework import status
from django.contrib.auth import authenticate
from rest_framework_simplejwt.tokens import RefreshToken

class LoginView(APIView):
    permission_classes = [AllowAny]

    def post(self, request):
        username = request.data.get("username")
        password = request.data.get("password")
        

        user = authenticate(username=username, password=password)
        if not user:
            return Response(
                {"error": "用户名或密码错误"}, status=status.HTTP_401_UNAUTHORIZED
            )

        if not user.is_active:
            return Response({"error": "账号已被封禁，请联系管理员"}, status=403)

        # 将拿到的 user 对象传入 RefreshToken.for_user(user) 生成 token
        token = RefreshToken.for_user(user)
        access_token = str(token.access_token)

        return Response(
            {
                "access_token": access_token, 
                "username": username,
            }
        )

        
```
登录成功后，客户端会收到类似这样的数据：

```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "username": "test"
}
```
#### 8.2.5.4 客户端存储 `access_token` 
客户端将 `access_token` 存储于设备上，下次发起 API 请求时，在请求头加入：

```http
Authorization: Bearer access_token
```

## 8.3 自定义认证类

`JWTAuthentication` 是 DRF Simple JWT 提供的认证类。自定义认证时，可以继承 `JWTAuthentication`，重写 `authenticate()` 方法，扩展原有认证逻辑。

**示例：继承 JWTAuthentication**

```python
# authentications.py

from rest_framework_simplejwt.authentication import JWTAuthentication
from rest_framework.exceptions import AuthenticationFailed


class CustomJWTAuthentication(JWTAuthentication):
    def authenticate(self, request):
        # 执行原有 JWT 认证
        result = super().authenticate(request)

        # 没有提供认证凭据
        if result is None:
            return None

        # 获取用户和已验证的 JWT
        user, validated_token = result

        # 检查用户是否填写邮箱
        if not user.email:
            raise AuthenticationFailed("请先填写邮箱")

        # 返回认证结果
        return (user, validated_token)
```

在视图中使用：

```python
authentication_classes = [CustomJWTAuthentication]
```

**重点理解：**

> `JWTAuthentication.authenticate(request)` 认证成功时，返回 `(user, validated_token)`。

## 8.4 两个 authenticate() 的区别

### 8.4.1 Django 的 `authenticate()`: 验证用户名和密码

常见于登录视图 `views.py`

```python
from django.contrib.auth import authenticate

user = authenticate(
    request,
    username=username,
    password=password,
)
```

- 作用：验证用户提交的用户名和密码是否正确。
- 验证成功：返回用户对象 `user`。
- 验证失败：返回 `None`。

### 8.4.2 DRF 的 `JWTAuthentication.authenticate()`: 验证 JWT

常见于 API 请求的认证流程

```python
result = super().authenticate(request)
```

- 作用：从请求头中获取 JWT，并验证令牌。
- 验证成功：通常返回 `(user, validated_token)`。
- 没有提供认证凭据：通常返回 `None`。
- 令牌无效：可能抛出认证异常。

### 8.4.3 Django 的登录流程示例

```python
from django.contrib.auth import authenticate, login

class LoginView(APIView):

    def post(self, request):
        username = request.data.get("username")
        password = request.data.get("password")
        
        user = authenticate(
            request,
            username=username,
            password=password,
        )

        if user is not None:
            login(request, user)
            # 登录成功
        else:
            # 用户名或密码错误
            pass
```

这里的 `authenticate()` 验证账号密码，`login()` 则将用户登录状态保存到 Django Session 中。这个示例是 Django Session 登录方式，不是 JWT 登录方式。

### 8.4.4 记住这张表

| 方法                                   | 所属             | 验证什么      | 成功返回                      |
| ------------------------------------ | -------------- | --------- | ------------------------- |
| `django.contrib.auth.authenticate()` | Django         | 用户名、密码等凭据 | `user`                    |
| `JWTAuthentication.authenticate()`   | DRF Simple JWT | 请求中的 JWT  | `(user, validated_token)` |

最重要的区别：

Django 的 `authenticate()` 常见于登录视图；`JWTAuthentication` 的 `authenticate()` 常见于自定义认证方法。

两者名称相同，但所属模块、参数、返回值和使用场景都不同。

## 8.5 DRF 内置权限

**Permission 的作用是判断当前请求是否有权执行某项操作。**

例如：

- 游客只能查看公开内容。
- 登录用户可以查看自己的个人资料。
- 管理员可以管理公告。
- 只有对象的所有者才能修改自己的数据。

DRF 内置了一些常用权限类。

| 权限类 | 作用 |
|---|---|
| `AllowAny` | 任何人都可以访问，包括未登录用户 |
| `IsAuthenticated` | 只有已认证用户可以访问 |
| `IsAdminUser` | 通常要求用户的 `is_staff=True` |
| `IsAuthenticatedOrReadOnly` | 已认证用户可以进行允许的操作；未认证用户只能执行安全方法 |

## 8.6 配置权限

DRF 配置权限主要有以下几种方式：

1. 使用 FBV 装饰器。
2. 使用 `APIView` 类属性。
3. 使用 `ViewSet` 类属性。
4. 在 `settings.py` 中配置全局默认权限。

### 8.6.1 方式一：FBV 装饰器

适用于使用 `@api_view` 编写的函数视图（FBV）。

```python
# views.py
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response


@api_view(["GET"])
@permission_classes([IsAuthenticated])
def private_api(request):
    # 只有通过权限检查的用户才能执行到这里
    return Response({
        "message": "你已经通过身份认证",
    })
```

### 8.6.2 方式二：APIView 类属性

适用于继承 `APIView` 的类视图（CBV）。

```python
# views.py
from rest_framework.views import APIView
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response


class PrivateAPIView(APIView):

    # 配置当前视图的权限类
    permission_classes = [IsAuthenticated]

    def get(self, request):
        return Response({
            "message": "你已经通过权限检查",
        })
```

说明：

- `permission_classes` 是一个列表。
- 可以配置一个或多个权限类。
- 同一个视图配置多个权限类时，默认关系是「且」（AND）。

例如：

```python
permission_classes = [
    IsAuthenticated,
    IsAdminUser,
]
```

这表示用户既要通过身份认证，又要满足管理员权限。

### 8.6.3 方式三：ViewSet 类属性

适用于 DRF 的 `ViewSet`、`ModelViewSet` 等视图集。

```python
# views.py
from rest_framework.viewsets import ModelViewSet
from rest_framework.permissions import IsAuthenticated

from .models import Book
from .serializers import BookSerializer


class BookViewSet(ModelViewSet):

    # 指定查询的数据
    queryset = Book.objects.all()

    # 指定序列化器
    serializer_class = BookSerializer

    # 配置当前 ViewSet 的权限
    permission_classes = [IsAuthenticated]
```

这里的权限配置方式与 `APIView` 相同。

如果使用 `DefaultRouter` 注册这个 ViewSet，路由对应的各个操作都会使用这项权限配置，除非你另外覆盖相关行为或权限设置。

### 8.6.4 方式四：在 settings.py 中配置全局默认权限

如果希望整个 DRF 项目默认使用相同的权限规则，可以在项目的 `settings.py` 中配置。

```python
# settings.py

REST_FRAMEWORK = {
    # 全局默认权限配置
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

这样，默认情况下，DRF API 视图会要求用户通过身份认证。

如果希望 API 默认允许所有人访问，可以改成：

```python
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.AllowAny",
    ],
}
```

注意：

- 全局权限只影响 DRF 相关视图，不会自动保护普通 Django 视图。
- 如果某个视图单独设置了 `permission_classes`，就会使用该视图指定的权限类，而不是把它与全局默认权限列表自动合并。换句话说，该视图指定的权限类的优先级高于全局默认权限。
- 如果没有配置全局权限，DRF 默认通常使用 `AllowAny`。

### 8.6.5 四种方式对比

| 配置方式 | 使用位置 | 示例 |
|---|---|---|
| 装饰器 | FBV | `@permission_classes([IsAuthenticated])` |
| 类属性 | `APIView` | `permission_classes = [IsAuthenticated]` |
| 类属性 | `ViewSet` / `ModelViewSet` | `permission_classes = [IsAuthenticated]` |
| 全局配置 | `settings.py` | `DEFAULT_PERMISSION_CLASSES` |

## 8.7 自定义权限类

当 DRF 自带的权限类无法满足需求时，可以继承 `BasePermission`，编写自己的权限规则。

例如：

```python
# permissions.py

from rest_framework.permissions import BasePermission, SAFE_METHODS

class MyPermission(BasePermission):
    """
    已认证普通用户只可读，管理员可以增删改，未认证用户无权限。
    """

    # 覆盖原来的 has_permission 方法
    def has_permission(self, request, view):
        # 未认证用户直接拒绝
        if not request.user or not request.user.is_authenticated:
            return False

        # 安全方法(GET/HEAD/OPTIONS) → 已认证用户可以读
        if request.method in SAFE_METHODS:
            return True

        # 非安全方法 → 只有管理员可以操作
        return request.user.is_staff

        # 返回一个布尔值，True 表示放行（有权限），False 表示拦截（无权限）
```

在视图中使用：

```python
@permission_classes([MyPermission])
```
或：
```python
permission_classes = [MyPermission]
```

### BasePermission 的两个重要方法

| 方法 | 作用 |
|---|---|
| `has_permission(self, request, view)` | 检查请求是否有权进入视图 |
| `has_object_permission(self, request, view, obj)` | 检查请求是否有权操作某个具体对象 |

例如，如果你希望只有图书的创建者才能修改该图书，可以在对象权限中检查创建者身份。

```python
from rest_framework.permissions import BasePermission, SAFE_METHODS


class IsBookOwnerOrReadOnly(BasePermission):

    def has_object_permission(self, request, view, obj):
        # 任何人都可以执行安全方法
        if request.method in SAFE_METHODS:
            return True

        # 其他操作只允许图书的创建者执行
        return obj.owner == request.user
```

注意：示例假设 `Book` 模型具有 `owner` 字段。使用对象权限时，视图还必须正确获取对象并触发对象权限检查；仅定义这个方法，并不意味着所有列表数据都会自动逐条检查。

## 8.8 SAFE_METHODS（安全 HTTP 方法）

`SAFE_METHODS` 是 DRF 在 `rest_framework.permissions` 中提供的常量。

它包含三个 HTTP 方法：

```python
from rest_framework.permissions import SAFE_METHODS

print(SAFE_METHODS)

# ('GET', 'HEAD', 'OPTIONS')
```

它们的含义如下：

| 方法 | 作用 |
|---|---|
| `GET` | 获取资源 |
| `HEAD` | 获取响应头，通常不返回响应正文 |
| `OPTIONS` | 查询接口支持的通信选项等信息 |

这些方法在 HTTP 语义上属于安全方法，通常用于读取信息，而不是请求修改服务器资源。

在权限判断中，经常写成：

```python
if request.method in SAFE_METHODS:
    return True
```

这表示：如果请求方法是 `GET`、`HEAD` 或 `OPTIONS`，就允许通过当前这条权限检查。

## 8.9 APIException

`APIException` 是 DRF 异常体系的基础类，适合在 API 代码中抛出能够转换为 HTTP 响应的异常。

例如，用户请求某项资源时，如果不符合业务规则，可以抛出相应异常，让 DRF 处理并生成错误响应。

### 8.9.1 自定义 APIException

如果项目有特定的业务错误，可以创建自己的异常类。

```python
from rest_framework.exceptions import APIException


class BookOutOfStock(APIException):
    # 自定义 HTTP 状态码
    status_code = 400

    # 默认错误提示
    default_detail = "图书库存不足"

    # 默认错误代码
    default_code = "book_out_of_stock"

    # 一般设置 status_code 和 default_detail 就够用了
    # default_detail 还可以是字典格式，例如：
    # default_detail = {"code": 666, "message": "设备不存在"}
```

视图中使用时：

```python
raise BookOutOfStock()
```

也可以传入具体的错误提示：

```python
raise BookOutOfStock("当前图书库存不足，无法购买")
```

### 8.9.2 Flutter 客户端如何获取异常信息

当 Django REST Framework 视图抛出 `APIException` 时，DRF 会将异常转换成 HTTP 响应。

例如：

```python
raise BookOutOfStock("当前图书库存不足，无法购买")
```

客户端收到的响应体大致如下：

```json
{
    "detail": "当前图书库存不足，无法购买"
}
```

HTTP 状态码为 `400`。

**Flutter 客户端提取错误信息：**

使用 `http` 和 `dart:convert` 处理响应：

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

final response = await http.post(
  Uri.parse('http://127.0.0.1:8000/api/books/'),
);

if (response.statusCode >= 400) {
  final data = jsonDecode(response.body);
  final error = data['detail'] ?? '请求失败';

  print(error);
}
```

输出：

```text
当前图书库存不足，无法购买
```

**注意：**

- `response.statusCode`：HTTP 状态码，例如 `400`。
- `response.body`：服务端返回的响应内容。
- `jsonDecode(response.body)`：将 JSON 字符串转换为 Dart 对象。
- `data['detail']`：提取 DRF 返回的异常提示。

# 9. 常用导入模块一览表

```python
# models.py
from django.db import models


# admin.py
from django.contrib import admin


# views.py
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.viewsets import ModelViewSet
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework.parsers import (
    JSONParser,
    MultiPartParser,
    FormParser
)
from rest_framework.decorators import (
    api_view,
    action,
    parser_classes,
    authentication_classes,
    permission_classes,
)
from rest_framework.permissions import (
    AllowAny,
    IsAuthenticated,
    IsAdminUser,
    IsAuthenticatedOrReadOnly,
)


# views.py - 登录视图
from django.contrib.auth import authenticate
from rest_framework_simplejwt.tokens import RefreshToken


# serializers.py
from rest_framework import serializers


# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter


# settings.py
from datetime import timedelta


# Auth
from rest_framework_simplejwt.authentication import JWTAuthentication
from rest_framework.permissions import BasePermission, SAFE_METHODS
from rest_framework.exceptions import AuthenticationFailed, APIException
```

# 10. 生产环境部署【选学】

## 10.1 为什么需要生产环境部署？

在开发 Django 项目时，我们通常使用：

```bash
python manage.py runserver
```

但是，`runserver` 是 Django 自带的开发服务器，主要用于本地开发和调试，并不适合生产环境。

生产环境通常需要更稳定的 Web 服务器和应用服务器，以便更好地处理多个用户同时访问的情况。

常见部署组合：

- Django：负责处理业务逻辑、数据库操作、API 请求等。
- Waitress：负责运行 Django 应用，接收并发请求。
- Nginx：负责接收外部 HTTP 请求、反向代理、提供静态文件。

基本工作流程：

```
                  客户端
                     |
                     v
                  Nginx
                     |
          +----------+----------+
          |                     |
          v                     v
      静态文件              Waitress
      CSS / JS                  |
                                v
                             Django
                                |
                                v
                              MySQL
```

与直接使用 `runserver` 相比，这种部署方式更适合正式运行的后端。

需要注意：使用 Waitress 和 Nginx 不代表并发能力一定达到某个固定数值，实际性能还取决于 CPU、内存、数据库、代码效率和服务器配置。

## 10.2 修改 settings.py

部署生产环境之前，需要检查 Django 项目的 `settings.py`。

### 10.2.1 DEBUG

`DEBUG` 用于控制 Django 是否开启调试模式。

```python
# 开发环境
DEBUG = True

# 生产环境
DEBUG = False
```

生产环境必须关闭调试模式，避免向用户暴露错误详情、项目路径等敏感信息。

### 10.2.2 ALLOWED_HOSTS

`ALLOWED_HOSTS` 用于指定允许访问 Django 项目的域名或 IP 地址。

```python
ALLOWED_HOSTS = [
    "localhost",
    "127.0.0.1",
    "你的云服务器公网 IP",
    "你的域名",     # 如果没买域名的话，可以不写
]
```

### 10.2.3 STATIC_URL 和 STATIC_ROOT

Django 项目中的静态文件包括：

- CSS：网页样式文件。
- JavaScript：网页交互文件。
- 图片：网页使用的图片。
- 字体：网页使用的字体文件。

例如，Django Admin 自带 CSS、JavaScript 和图片等静态文件。

配置：

```python
# 静态文件 URL 前缀
STATIC_URL = "/static/"

# 静态文件收集目录
STATIC_ROOT = BASE_DIR / "staticfiles"
```

两个配置的作用不同：

| 配置          | 作用                           |
| ----------- | ---------------------------- |
| STATIC_URL  | 指定浏览器访问静态文件时使用的 URL 前缀       |
| STATIC_ROOT | 指定 collectstatic 收集静态文件的目标目录 |

例如：

```
项目目录/
    manage.py
    staticfiles/
        admin/
            css/
            js/
            img/
```

这里的 `staticfiles` 就是 `STATIC_ROOT` 指定的目录。

注意：`STATIC_URL` 可以使用 Django 的默认值，但建议显式配置为 `/static/`，便于理解和维护。

### 10.2.4 CSRF_TRUSTED_ORIGINS

`CSRF_TRUSTED_ORIGINS` 用于指定可信任的来源地址。

当用户通过浏览器向 Django 提交 POST 等请求时，Django 会进行 CSRF 来源检查。

例如：

```python
CSRF_TRUSTED_ORIGINS = [
    "http://你的云服务器公网 IP",
    "http://你的域名",     # 如果没买域名的话，可以不写
]
```

注意：

- 必须包含协议，例如 `http://` 或 `https://`。
- 不要在这里填写 URL 路径。
- 如果使用了非默认端口，也需要填写端口。
- 如果网站使用 HTTPS，也应该配置对应的 HTTPS 来源。

## 10.3 收集静态文件 collectstatic

生产环境中，通常由 Nginx 直接提供静态文件，而不是让 Django 处理这些请求。

因此，需要先将项目中的静态文件统一收集到 `STATIC_ROOT` 指定的目录。

执行：

```bash
python manage.py collectstatic
```

执行后，Django 会自动收集：

- Django Admin 自带的静态文件。
- 已安装应用中的静态文件。
- 项目中符合配置要求的静态文件。

例如：

```
项目目录/
    manage.py
    staticfiles/
        admin/
            css/
            js/
            img/
```

以后如果修改了静态文件，需要重新执行：

```bash
python manage.py collectstatic
```

这样 Nginx 就可以从 `staticfiles` 目录读取静态资源。

## 10.4 使用 Waitress 运行 Django

### 10.4.1 Waitress 简介

Waitress 是一个使用 Python 编写的 WSGI 应用服务器，可以用于运行 Django 项目。

WSGI 是 Python Web 应用与 Web 服务器之间的一种通信规范。

简单来说：

- Django 提供 Web 应用。
- Waitress 根据 WSGI 规范运行 Django。
- Nginx 将用户请求转发给 Waitress。

Waitress 支持多线程，可以同时处理多个请求。

### 10.4.2 安装 Waitress

在 Django 项目的虚拟环境中执行：

```bash
python -m pip install waitress
```

### 10.4.3 启动 Waitress

进入 Django 项目目录，执行：

```bash
waitress-serve --host=127.0.0.1 --port=8001 --threads=4 项目配置包名称.wsgi:application
```

参数说明：

| 参数                             | 作用                    |
| ------------------------------ | --------------------- |
| `--host`                       | 指定监听地址                |
| `--port`                       | 指定监听端口                |
| `--threads`                    | 指定工作线程数量              |
| `项目名称.wsgi:application` | 指定 Django 项目的 WSGI 应用 |

其中：

- `127.0.0.1` 表示只允许本机访问。
- `8001` 表示 Waitress 使用的端口。
- `4` 表示使用 4 个工作线程。

启动成功后，Waitress 就会开始运行 Django 项目。

可以通过以下地址测试：

```
http://127.0.0.1:8001/
```

注意：这里直接访问 Waitress 是为了测试。正式对外访问时，通常通过 Nginx 转发请求。

### 10.4.4 停止 Waitress

在运行 Waitress 的命令行窗口中按下：

```bash
Ctrl + C
```

即可停止服务器。

## 10.5 使用 Nginx 部署

### 10.5.1 Nginx 简介

Nginx 是一个高性能的 Web 服务器，也可以作为反向代理服务器使用。

在 Django 部署中，Nginx 主要负责：

- 接收用户的 HTTP 请求。
- 将动态请求转发给 Waitress。
- 直接提供 CSS、JavaScript、图片等静态文件。

为什么不让 Waitress 直接处理所有请求？

因为 Nginx 更适合处理静态资源和大量客户端连接，可以减少 Waitress 的工作负担。

### 10.5.2 下载与安装 Nginx

Nginx 可以从官方网站下载 Windows 版本

下载 Stable version（稳定版本）的 Windows 压缩包

下载完成后，将压缩包解压到指定目录，例如：

```
D:\nginx\
```

解压后，主要文件结构如下：

```
nginx/
├── conf/          # 配置文件目录
│   └── nginx.conf # Nginx 主配置文件
├── html/          # 默认网页文件目录
├── logs/          # 日志目录
└── nginx.exe      # Nginx 主程序
```

Nginx 不需要像普通软件一样执行安装向导，解压后即可使用。

后续可以通过命令行启动 Nginx，并修改 `conf/nginx.conf` 配置文件。

### 10.5.3 Nginx 常用命令

进入 Nginx 安装目录，启动 Nginx：

```bash
start nginx
```

重新加载配置文件：

```bash
nginx -s reload
```

停止 Nginx：

```bash
nginx -s quit
```

强制停止 Nginx：

```bash
nginx -s stop
```

常用命令说明：

| 命令                | 作用       |
| ----------------- | -------- |
| `start nginx`     | 启动 Nginx |
| `nginx -s reload` | 重新加载配置   |
| `nginx -s quit`   | 优雅停止     |
| `nginx -s stop`   | 快速停止     |

修改配置文件后，通常使用 `nginx -s reload` 使配置生效。

### 10.5.4 Nginx 配置文件

Nginx 的主要配置文件是：

```
nginx/conf/nginx.conf
```

打开后，可以找到：

```
http {
    server {
        listen       80;
        server_name  localhost;
    }
}
```

### 10.5.5 配置反向代理

例如：

```
server {
    listen 端口;

    server_name 你的云服务器公网 IP;

    # 将动态请求转发给 Waitress
    location / {
        proxy_pass http://127.0.0.1:8001;

    }
}
```

这里：

```
proxy_pass http://127.0.0.1:8001;
```

表示将匹配到的请求转发给本机 8001 端口上的 Waitress。

例如，用户访问：

```
http://你的云服务器公网 IP:端口/api/books/
```

Nginx 就会将请求转发给：

```
http://127.0.0.1:8001/api/books/
```

最终由 Django 处理请求。

**注意： Nginx 监听的端口号禁止与 Waitress 监听的端口号一致，否则会起冲突！**

### 10.5.6 配置静态文件

在 `server` 中增加：

```
location /static/ {
    alias D:/实际路径/;
}
```

这里的路径需要替换成自己项目实际的 `staticfiles` 目录。

例如：

```
D:/Projects/book_store/staticfiles/
```

注意：

- `location /static/` 必须与 Django 的 `STATIC_URL` 对应。
- `alias` 指向 `STATIC_ROOT` 对应的实际目录。
- Windows 路径建议使用正斜杠 `/`。
- `alias` 指向的目录应当已经通过 `collectstatic` 收集了静态文件。

### 10.5.7 完整 Nginx 配置示例

```
server {
    # Nginx 监听 80 端口
    listen 80;

    # 服务器公网 IP 或域名
    server_name xxx.xx.xx.xxx;

    # 处理静态文件
    location /static/ {
        alias D:/Projects/book_store/staticfiles/;
    }

    # 处理动态请求
    location / {
        proxy_pass http://127.0.0.1:8001;
    }
}
```

修改配置后，可以先检查配置文件：

```bash
nginx -t
```

如果显示配置测试成功，再执行：

```bash
nginx -s reload
```

## 10.6 完整部署流程示例

实际部署时，可以按照以下顺序操作：

1. 修改 Django 配置

   设置 `DEBUG = False`，配置 `ALLOWED_HOSTS`、`STATIC_URL`、`STATIC_ROOT` 和 `CSRF_TRUSTED_ORIGINS`。
2. 收集静态文件
   ```bash
   python manage.py collectstatic
   ```
3. 安装并启动 Waitress
   ```bash
   python -m pip install waitress
   ```
   ```bash
   waitress-serve --host=127.0.0.1 --port=8001 --threads=4 book_store.wsgi:application
   ```
4. 配置并启动 Nginx

   配置反向代理和静态文件目录，然后执行：
   ```bash
   nginx -t
   start nginx
   ```
5. 客户端发送请求

## 10.7 性能的提升

相比 Django 自带的 `runserver` 开发服务器，使用 Nginx + Waitress 部署后，能够更高效地处理并发请求，承受更多用户同时访问，例如几百个用户同时访问的场景。

实际能够承受的用户数量取决于服务器配置、代码效率、数据库性能以及用户访问频率等因素。