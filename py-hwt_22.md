# 附录 B. 使用 pip 管理 Python 包

## B.1 在您的计算机上安装 pip

Python 的流行主要归功于其庞大的各种领域工具集，包括数据科学、机器学习、Web 开发等。当我提到“工具”时，我指的是模块、包、库和框架，这些我在第一章中进行了区分。要使用这些工具，您必须将它们下载到您的计算机上。安装这些工具最广泛采用的方式是 pip——官方的 Python 包管理工具。

为了集中管理 Python 包，Python 基金会创建了 Python 包索引（PyPI；[`pypi.org/`](https://pypi.org/)），这是一个 Python 软件的仓库。需要注意的是，PyPI 中的包与您作为多个模块容器创建的包是不同的概念。相反，它是一个泛指，指的是要一起安装的软件包。要使用 PyPI 安装包，您需要在您的计算机上安装 pip。本节将向您展示如何进行操作。

在您尝试在您的计算机上安装 pip 之前，您可以检查它是否已经安装，因为它可能在安装 Python 的过程中已经安装：

```
macOS:
python3 -m pip --version

Windows:
py -m pip --version
```

如果您的计算机有 pip，运行该命令应该会显示其版本。如果该行无法运行，您可以运行以下行从互联网上获取 pip：

```
macOS:
python3 -m ensurepip --default-pip

Windows:
py -m ensurepip --default-pip
```

请注意，根据您的操作系统，如果前面的代码对您不起作用，您可能需要在网上搜索以找到正确的命令。安装完成后，您可以运行命令来检查其版本。如果您仍然遇到问题，请参阅 Python 的网站以获取额外的说明（[`mng.bz/aPaY`](http://mng.bz/aPaY)）。

## B.2 安装和更新单个包

当您在您的计算机上安装了 pip，您可以使用它来安装您能想到的几乎每一个 Python 包，因为 PyPI 是 Python 软件的中央仓库，大多数 Python 开发者都在这里公开分享他们的项目。本节将展示如何安装和更新包。

提醒 在您继续之前，请确保您想要为安装包创建虚拟环境（第 14.1 节）。

在本书中，我多次提到了 pandas 库，这是一个流行的数据科学 Python 包。您可以通过以下代码在您的计算机或虚拟环境中安装 pandas，如果您选择这样做的话：

```
pip install pandas
```

此命令将在您的计算机上安装 pandas 的最新版本。pandas 有多个版本，因此您的某些项目可能需要特定版本。要安装特定版本，您可以如下指定：

```
pip install pandas==1.4.0
```

您应该能够看到安装的进度，这通常需要几分钟。为了快速检查已安装的包，运行命令 pip show pandas，您将看到如下类似的内容：

```
Name: pandas
Version: 1.4.0
Summary: Powerful data structures for data analysis, time series, 
➥ and statistics
Home-page: https://pandas.pydata.org
Author: The Pandas Development Team
Author-email: pandas-dev@python.org
License: BSD-3-Clause
Location: the_location_on_your_computer
Requires: numpy, pytz, python-dateutil
Required-by: streamlit, altair          ❶
```

❶ 需要 pandas 的包

为了利用最新包的功能，你可能想使用以下命令更新你的包：

```
pip install pandas --upgrade
```

## B.3 安装多个包

逐个安装多个包可能不方便，所以使用一行命令安装多个包会很好。在本节中，我将展示如何安装多个包。

假设你想要安装 pandas 和 seaborn，这两个是许多数据科学家使用的包（后者用于数据可视化）。在命令行中，你可以输入以下代码：

```
pip install pandas seaborn
```

此命令安装了包及其相应的依赖项。如果你想安装更多包，你可以列出所有包。对于每个包，你可以指定版本如下：

```
pip install pandas==1.4.0 seaborn==0.11.2
```

如你所猜，安装更多包仍然可能不方便。假设你的队友正在做一个依赖于数十个包的项目，而你想要重现他们的工作。更复杂的是，这些包需要特定的版本。你能在命令行中输入以下文本吗？

```
pip install altair==4.2.0 anyio==3.5.0 appnope==0.1.2 
➥ argon2-cffi==21.3.0 argon2-cffi-bindings==21.2.0 
➥ asttokens==2.0.5 attrs==21.4.0 Babel==2.10.1 
➥ backcall==0.2.0 beautifulsoup4==4.10.0 bleach==4.1.0 
➥ blinker==1.4 cachetools==5.0.0 certifi==2020.6.20 
➥ cffi==1.15.0 charset-normalizer==2.0.12 click==8.0.4 
➥ cycler==0.11.0
```

（请注意，此代码是我项目依赖的一部分；完整的列表要长得多。）使用 pip 工具是更好的方法。运行以下命令：

```
pip freeze > requirements.txt
```

此命令在当前目录中创建一个名为 requirements.txt 的文本文件。如果你打开此文件，你会看到它列出了所有依赖项，如下（请注意，由于空间考虑，我只展示了文件的一部分）：

```
altair==4.2.0
anyio==3.5.0
appnope==0.1.2
argon2-cffi==21.3.0
argon2-cffi-bindings==21.2.0
asttokens==2.0.5
attrs==21.4.0
Babel==2.10.1
backcall==0.2.0
beautifulsoup4==4.10.0
bleach==4.1.0
blinker==1.4
cachetools==5.0.0
certifi==2020.6.20
cffi==1.15.0
charset-normalizer==2.0.12
click==8.0.4
cycler==0.11.0
```

可维护性 它是一个惯例，将文件命名为 requirements.txt。

如果你从队友那里得到了这样的需求文件，你可以运行以下代码，它会安装文件中指定的所有依赖项：

```
pip install -r requirements.txt
```

更重要的是，安装的包使用相同的版本，因此你可以重现你队友的项目。命令 -r 表示你想要使用一个指定依赖项的文本文件——在这个例子中，是 requirements.txt 文件。

## B.4 卸载包

由于包是必要的代码文件，它们不占用太多内存，因此你很少需要卸载包来腾出空间。但了解你有选项删除一个或多个包是很好的。要删除特定的包，使用以下命令：

```
pip uninstall pandas
```

在卸载过程中，你会被询问是否继续卸载。如果你确定想要在不被提示的情况下卸载包，可以添加 -y 命令：

```
pip uninstall -y pandas
```

在 B.3 节中，你学习了如何使用 requirements.txt 安装多个包。你也可以用这个文件进行卸载。也就是说，你指定要删除的所有依赖项在文件中，并运行以下命令：

```
pip uninstall -r requirements.txt
```

在卸载时，你会被提示确认是否删除它们。以类似的方式，如果你想跳过确认问题，可以添加 -y 命令：

```
pip uninstall -y -r requirements.txt
```

提示 确保你确实想要使用 -y 命令跳过确认来删除包。
