# 附录 C. 使用 Jupyter Notebook：一个基于网络的交互式 Python 编辑器

## C.1 Jupyter Notebook 背后的基本思想

您可能在使用 Read Evaluate Print Loop (REPL) 以促进您的 Python 学习过程中有一些亲身体验，可能使用的是与 Python 安装一起提供的 Python 编辑器 IDLE。然而，您还有其他几种编写 Python 代码的选择，包括 Jupyter Notebook，这是一个适合所有水平 Python 开发者的流行选项。在本节中，我将简要介绍 Jupyter Notebook 的工作原理，并讨论基于 Jupyter Notebook 的主要 Python 编辑器的变体。

Jupyter Notebook 是一个基于网络的交互式计算环境，它是作为 Jupyter 项目的一部分开发的。名称 *Jupyter* 来自于 Julia（另一种用于科学计算的编程语言）、Python 和 R 的组合，它们是科学和工程计算的主流编程语言。由于它是一个基于网络的应用程序，Jupyter Notebook 是跨平台的；它可以通过像 Chrome 或 Edge 这样的网络应用程序运行，而不会受到您计算机操作系统的任何限制。因此，Jupyter Notebook 在运行平台方面具有灵活性。

当您使用 IDLE 或命令行工具进行 REPL 时，您会受到几个因素的制约：

+   保存您的代码的方式并不明显。

+   输出仅限于文本，没有简单的方法来显示任何非文本输出，例如图像。

+   重新使用或修改之前输入的代码不方便。

REPL 同样令人着迷，因为您可以对代码获得实时反馈。因此，为了解决之前提到的问题同时保持 REPL 的即时反馈，Jupyter Notebook 使用单元格。每个单元格代表一个独立的空间，您可以输入尽可能多的代码。当您准备好时，您可以要求 Jupyter Notebook 仅评估当前单元格；结果显示在单元格下方，提供与 IDLE 中的 REPL 相同的实时体验。更重要的是，由于 Jupyter Notebook 使用基于网络的框架，它原生支持显示文本以外的内容；输出可以是图像甚至是视频。因此，Jupyter Notebook 提供即时结果并支持多媒体。

在您的笔记本中，您可以使用尽可能多的单元格，并且您可以根据项目的大小使用一个笔记本或多个笔记本文件。您还可以通过将其转换为 HTML 页面、演示文稿和其他格式来共享您的笔记本。因此，Jupyter Notebook 非常适合团队合作。

## C.2 安装 Jupyter Notebook 及其变体

在您开始使用 Jupyter Notebook 之前，最明显的第一步是在您的计算机上安装它。您还可以探索一些变体。本节描述了这些安装。由于您可以在互联网上找到大量关于安装每个变体的信息，因此我将保持本节简短。

另一个需要注意的重要事项是，尽管你可以在全局范围内安装这些包，使其适用于整个计算机，但最佳实践是在单独的虚拟环境中创建并工作（参见第 14.1 节）。在你电脑上安装 pip 后，你可以在命令行中运行以下代码：

```
pip install notebook
```

安装 Jupyter Notebook 后，运行以下代码以启动它：

```
jupyter notebook
```

运行此代码将在默认的网页浏览器中打开一个网页，你将看到类似于图 C.1 的内容，这表明你已成功安装了 Jupyter Notebook。网页显示了当前目录的文件树。

![APPC_F01_Cui](img/APPC_F01_Cui.png)

图 C.1 启动 Jupyter Notebook 时的登录网页

更好的变体是 JupyterLab，这是由 Project Jupyter 开发的新一代 Jupyter Notebook。与 Jupyter Notebook 相比，JupyterLab 为编辑和组织你的代码及其输出提供了更一致的用户体验。

你可以使用 pip 工具在你的电脑上安装 JupyterLab：

```
pip install jupyterlab
```

要启动 JupyterLab，请在命令行中运行以下代码：

```
jupyter-lab
```

将出现类似于图 C.2 的网页。

![APPC_F02_Cui](img/APPC_F02_Cui.png)

图 C.2 JupyterLab 网页的菜单选项和文件目录

Jupyter Notebook 的另一种变体是 Google Colab，这是一个免费的在线程序（提供付费升级选项），可在[`research.google.com/colaboratory/`](https://research.google.com/colaboratory/)找到。与前面的两种选项相比，Google Colab 无需配置，你几乎可以立即开始使用 Notebook。

除了这三个选项之外，许多集成开发环境（IDEs）支持运行 Notebook，包括 Visual Studio Code（VSC）和 PyCharm。尝试它们所有，看看你最喜欢哪一个。当我需要编辑笔记本时，我喜欢使用 JupyterLab 和 VSC，许多需要不断以各种形式评估代码及其输出的数据科学家也是如此，例如文本、数据表和图形。

## C.3 Jupyter Notebook 的基本操作

在本节中，我使用 JupyterLab 展示了一些你可以在笔记本中执行的一些常见操作。请注意，我并不打算提供所有功能的详尽列表。这里涵盖的操作是开始使用笔记本时最基本和最重要的。

在创建一个空白的笔记本后，通过点击+按钮添加一个单元格。在单元格中，输入任何你想要的代码，例如 print("Hello, World!")。完成代码后，不要点击运行按钮（三角形），而是按键盘快捷键 Shift+Return（Mac）或 Shift+Enter（Windows）来运行代码并创建一个新的单元格。字符串将出现在单元格下方。如果你想在运行单元格而不创建新单元格的情况下运行，请按快捷键 Command+Return（Mac）或 Ctrl+Enter（Windows）。

当你有多个单元格时，你可以通过点击每个单元格的边缘来选择它们并运行所有单元格。或者，你可以将光标放在单元格中，选择运行 > 运行所有选中单元格上方单元格。你还可以运行笔记本中的所有单元格。图 C.3 显示了单元格的运行选项。

![APPC_F03_Cui](img/APPC_F03_Cui.png)

图 C.3 JupyterLab 中的运行菜单

另外两个有用的快捷键是按 a 和 b，分别在前一个和后一个单元格中插入单元格。当你有多个单元格并且想在中间插入一个时，选择顶部单元格然后按 b 键在下面插入单元格。要删除单元格，选择单元格然后按 dd 键。默认情况下，新插入的单元格被称为代码单元格，在其中你预计会输入 Python 代码。

另一个重要的单元格类别是 Markdown 单元格。在 Markdown 单元格中，你可以编写 Markdown，它可以将文本转换为 HTML 元素。你可以在[`mng.bz/gRGn`](http://mng.bz/gRGn)找到关于 Markdown 的更详细说明。

Markdown 单元格之所以重要，是因为它们是你可以输入工作标题和笔记的地方。始终用适当的标题组织你的笔记本是个好主意，因为这些标题可以帮助你搜索和定位信息。如果其他用户阅读你的笔记本，这些 Markdown 单元格中的笔记可以提高可读性。
