# 附录 E. 准备您的包以供公开分发

## E.1 选择 PyPI 作为分发目标

Python 流行的一个主要原因是它拥有庞大的工具库，用于各种专业领域，包括数据科学和机器学习。这些工具中的大多数都是由常规 Python 开发者贡献的。最常见的方式是将代码打包成包并上传到 Python 包索引（PyPI；[`pypi.org`](https://pypi.org/))。上传后，世界上任何使用 pip 工具（附录 B 在线）的 Python 用户都可以轻松下载您的包。在本附录中，我将向您展示如何使用我们构建的任务管理应用程序发布包（第十四章）。

## E.2 准备文件

在我们可以发布我们的包之前，我们应该以所需的格式组织目录。使用我们的任务管理应用程序，我们应该有一个如下所示的目录：

```
taskier_app/
├──howtotaskier/
│  ├──__init__.py
│  ├──taskier_app_helper.py
│  ├──taskier_app.py
│  ├──taskier.py
├──README.md
├──setup.py
```

README.md 文件包含有关包的信息，例如安装和使用说明。.md 扩展名代表 Markdown 语言，可以将纯文本转换为格式化文本。为了简单起见，假设 README.md 文件具有以下内容：

```
**We can use the taskier app to manage our daily tasks.**

## License
MIT License
```

在我们发布包之后，您会看到网页已经格式化了文本（图 E.1）。

![APPE_F01_Cui](img/APPE_F01_Cui.png)

图 E.1 将 Markdown 转换为格式化内容

您可能会注意到我们包括了有关包的许可信息，以便用户了解条款。在大多数情况下，您使用其中一个许可来开源您的包，使用户能够自由使用该包。

setup.py 文件包含设置包以供发布的代码。请注意，有不同方式为发布准备您的包。一种常见的方式是使用内置的 setuptools 模块。我们在 setup.py 文件中有以下代码：

```
import setuptools

with open("README.md") as file:
    read_me_description = file.read()

setuptools.setup(
    name="unique_package_name",
    version="0.1",
    author="Your Name",
    author_email="your_email_address",
    description="This is a task management app.",
    long_description=read_me_description,
    long_description_content_type="text/markdown",
    url="https://github.com/ycui1/python_how_to",
    packages=setuptools.find_packages(),
    install_requires = ["streamlit"],
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires='>=3.10',
)
```

在文件中，我们调用设置方法。参数应该是直截了当的。以下列表突出显示了一些参数：

+   名称参数是您的包在 PyPI 上的唯一标识符。将您的 PyPI 用户名附加到包名是一种约定，以确保唯一性。

+   long_description 参数通常使用 README.md 文件的内容设置。为了正确格式化内容，我们在 long_description_content_type 参数中指定内容使用 markdown 语言。

+   setuptools.find_packages() 调用检索我们将要发布的目录中的包。正如我将在本列表的最后一项中讨论的那样，__init__.py 文件将文件夹标记为 Python 包。

+   由于我们的应用程序依赖于 streamlit，我们在 install_requires 参数中指定了它。

+   Python 正在不断发展，因此我们通过设置 python_requires 参数来确保我们的包具有正确的 Python 版本。

+   我们在 howtotaskier 文件夹中创建了一个名为 __init__.py 的空文件。此文件将常规目录转换为 Python 包。

## E.3 注册 TestPyPI 账户

官方 PyPI 指的是通过[`pypi.org`](https://pypi.org/)网站管理的包。值得注意的是，该网站的测试实例允许您在不干扰官方索引的情况下测试您的包发布。为了练习，您将在这个测试实例上工作。

您需要通过访问[`test.pypi.org/account/register/`](https://test.pypi.org/account/register/)来为测试实例（与[`pypi.org`](https://pypi.org/)上的账户分开）注册一个账户。当您拥有 TestPyPI 账户后，我建议您创建一个应用程序编程接口（API）令牌，您可以使用它来上传您的包。这个过程比输入您的用户名和密码来上传更安全。

要设置 API 令牌，请转到账户设置，并在 API 令牌部分点击添加 API 令牌。您可以指定令牌的作用域：对所有项目或特定项目。在创建令牌后，将其保存到您可以稍后检索的地方非常重要；出于安全原因，您无法重新创建或恢复令牌。

## E.4 安装、存档和上传工具

为了发布我们的包，我们需要三个工具：setuptools、wheel 和 twine。您已经看到了我们如何使用 setuptools，这是一个内置模块，无需额外安装。对于这些工具，在 taskier-env 环境（第 14.1 节）中，在命令行工具中运行以下命令：

```
python3 -m pip install --upgrade setuptools wheel twine
```

此命令安装或更新必要的工具（如果您已经安装了这些工具）。第 E.5 节展示了如何使用这些工具。

## E.5 分发您的包

包分发的第一步是存档包。使用命令行工具，导航到项目的根目录（在本例中是 taskier_app 文件夹）。然后运行以下命令：

```
python3 setup.py sdist bdist_wheel
```

此命令使用 wheel 工具与 setuptools 一起存档包，使其准备好上传到 PyPI。运行命令后，您将看到创建了额外的文件，您应该看到以下类似的内容：

```
taskier_app/
├──build/
│  ├── a bunch of files
├──dist/
│   ├── howtotaskier-ycui1-0.1.tar.gz
│   ├── howtotaskier-ycui1-0.1-py3-none-any.whl
├──howtotaskier/
│  ├──__init__.py
│  ├──taskier_app_helper.py
│  ├──taskier_app.py
│  ├──taskier.py
├──howtotaskier.egg-info/
│  ├── a bunch of files
├──README.md
├──setup.py
```

这些新目录和文件是存档您的包所需的文档。特别是，dist 文件夹中的两个文件是您将要上传以供公开分发的文件。

包分发的第二步是上传包。要上传，使用 twine 工具运行以下命令：

```
python3 -m twine upload --repository testpypi dist/*
```

此命令将 dist 文件夹中的归档包文件上传到 PyPI 网站的测试实例。你将被提示输入用户名和密码。如 E.3 节所述，最好使用 API 令牌。为此，输入 __token__ 作为用户名。密码方面，从你保存令牌的地方复制并粘贴你的令牌。出于安全考虑，令牌或密码是隐藏的。然后按电脑上的 Return（Mac）或 Enter（Windows）键完成上传。如果一切顺利，命令行工具应该会告诉你包已上传，你可以在 [`test.pypi.org/project/howtotaskier/`](https://test.pypi.org/project/howtotaskier/) 查看项目。

## E.6 测试你的包

现在包已上传，你知道它对全世界都是可见的！你可以尝试使用 pip 工具（附录 B 在线）如下安装包：

```
pip install -i https://test.pypi.org/simple/ howtotaskier
```

提醒：你可以为测试创建一个单独的环境，这样就不会弄乱当前项目。

安装后，请在 Python 控制台中尝试以下代码：

```
from howtotaskier.taskier import Task

task = Task.task_from_form_entry("Laundry", "Wash clothes", 3)

print(task)
# output: Laundry (Wash clothes) ***
```

如所示，你能够使用包中的 Task 类！
