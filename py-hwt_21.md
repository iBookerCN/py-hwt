# 附录 A.使用 IDLE 中的 REPL 学习 Python

## A.1 在你的计算机上安装 Python

在你可以在你的计算机上执行任何 Python 代码之前，你必须安装 Python。本节展示了如何在你的计算机上安装并运行 Python。如果你已经在你的计算机上安装了 Python，请跳过本节。

获取 Python 最直接的方式是从官方网站下载（[`www.python.org/downloads/`](https://www.python.org/downloads/)）。尽管 Python 有多种版本，但始终使用最新版本是个好主意，因为它拥有最新的应用程序编程接口（API）。对于这本书，所有代码都是使用版本 3.10 测试的。在大多数情况下，即使你使用的是 Python 的新版本，书中的代码也应该能运行；这本书涵盖了核心的 Python 特性，预计它们将是稳定的。

在你下载与你的计算机操作系统匹配的 Python 版本后，你可以按照提示在你的计算机上安装 Python。当你运行安装程序时，你应该看到类似于图 A.1（我在运行 macOS 笔记本电脑上安装 Python 时拍摄的截图）的窗口。

注意：如果你的项目需要不同的 Python 版本，你需要创建单独的虚拟环境，以便每个项目都有自己的 Python 解释器，而不是共享系统级别的 Python。第 14.1 节讨论了虚拟环境的创建。

![APPA_F01_Cui](img/APPA_F01_Cui.png)

图 A.1 运行 Python 安装程序。这个截图是在运行 macOS 的计算机上拍摄的，即使你使用 Windows 或 Linux，你也应该看到类似这样的窗口。

## A.2 使用 IDLE 进行 REPL

在图 A.1 中，安装程序对话框显示安装还包括集成开发和学习环境（IDLE）。当你运行 IDLE 时，默认情况下你应该看到 IDLE Shell；它提供了一个交互式的 Python 控制台，其中 REPL 发挥作用。REPL 是学习 Python 的最佳方式。在本节中，我简要回顾了如何使用 IDLE 进行 REPL。

要使用 REPL，你首先输入一些代码；Python 会读取并评估这些代码，然后打印出任何相关的输出。你可以重复这个过程以促进你的学习过程，形成一个循环（图 A.2）。

![APPA_F02_Cui](img/APPA_F02_Cui.png)

图 A.2 REPL 过程。你编写代码，Python 读取并评估。如果代码有任何相关的输出，Python 会打印出这些输出。

在控制台中，尝试输入以下代码行：

```
>>> print("Hello, World!")
Hello, World!
>>> sum(range(10))
45
```

你会看到，每次你在键盘上按下 Enter 或 Return 键后输入一行代码，Python 都会立即读取、评估并打印结果。请注意，>>>符号是*提示符*，之后你输入你的代码。没有提示符的行是输出。

除了单行代码外，你还可以输入涉及缩进的多个代码行，例如 for 循环。在你输入第一行后，Python 知道你还没有完成输入，你将移动到下一行。值得注意的是，IDLE 会为你创建适当的缩进。正如你所知，Python 使用缩进来表示不同级别代码之间的逻辑。在这里，在 for 循环的头部之后，它会自动创建一个四格缩进来表示下一个代码块是 for 循环的主体。图 A.3 显示了在 IDLE 中输入多行代码时的显示效果。

![APPA_F03_Cui](img/APPA_F03_Cui.png)

图 A.3 在 IDLE 中运行多行代码。多行代码将被一起评估。

当你完成多行代码后，你需要有一个额外的空行来告诉 Python 代码已经准备好评估。另一个需要注意的事项是，在 for 循环体内部，提示符变为...，这表示前一个头部的延续。

使用 REPL 作为学习方法的最大的优势是 Python 可以即时执行你的代码并给出反馈，这让你可以在不创建任何文件的情况下探索 Python 的各种特性。例如，你可以在控制台中输入以下代码来快速学习列表推导（第 5.2 节）是如何工作的：

```
>>> numbers = [-3, -2, -1, 0, 1, 2, 3]
>>> [x*x for x in numbers]
[9, 4, 1, 0, 1, 4, 9]
>>> {x: x*x for x in numbers}
{-3: 9, -2: 4, -1: 1, 0: 0, 1: 1, 2: 4, 3: 9}
>>> {x*x for x in numbers}
{0, 9, 4, 1}                   ❶
```

❶ 集合是无序的。你可能看到不同的结果。

作为另一个例子，你可以通过在 sorted 函数中包含 lambda 函数（第 7.1 节）来了解高级排序（第 3.2 节）是如何工作的。你按照数字的平方值进行排序，如下所示：

```
>>> sorted(numbers, key=lambda x: x*x)
[0, -1, 1, -2, 2, -3, 3]
```

IDLE 中另一个有用的特性是自动提示，这有助于你更高效地编码。例如，在控制台中输入 sorted 后，你会看到这个函数的帮助信息（图 A.4）。

![APPA_F04_Cui](img/APPA_F04_Cui.png)

图 A.4 IDLE 中的自动提示帮助信息

作为另一个例子，在你输入 n 并按下 Tab 键后，你会看到与 n 相关的变量列表（图 A.5）。

![APPA_F05_Cui](img/APPA_F05_Cui.png)

图 A.5 在按下 Tab 键后出现的与 n 相关的变量/函数列表

## A.3 在终端中使用 REPL

除了使用 IDLE，如果你在 macOS 电脑上工作，你还可以在终端程序中学习 Python。如果你在 Windows 上工作，你可以使用任何命令行工具，包括 Windows 附带的 cmd.exe。在这里，我使用 macOS 的终端来展示如何使用 REPL，但你也可以在 Windows 上做同样的事情。

在 Mac 电脑上，通过 Spotlight 搜索框（Command+Space）输入 terminal，如图 A.6 所示，这是启动终端应用的最简单方法。如果你使用 Windows，可以按 Win+R 打开运行对话框，并输入 cmd 来打开命令行工具。

![APPA_F06_Cui](img/APPA_F06_Cui.png)

图 A.6 在 Mac 上通过 Spotlight 搜索启动终端应用

在终端或命令行应用程序中，输入 python 并按 Return 或 Enter。请注意，Mac 电脑可能已通过系统安装了 Python 2 版本，在这种情况下，您应该通过输入 python3 而不是 python 来使用 Python 3。应该会启动一个交互式 Python 控制台，如图 A.7 所示。

![APPA_F07_Cui](img/APPA_F07_Cui.png)

图 A.7 在终端中启动交互式 Python 控制台

在控制台中，您可以执行我在 A.2 节中展示的相同操作。现在尝试计算前 10 个整数（0-9）的和：

```
>>> sum(range(10))
45
```

如果您完成了 REPL 并想退出 Python 控制台，请输入 quit() 以结束会话。

## A.4 在 Visual Studio Code 中使用 REPL

由微软开发的 Visual Studio Code (VSC) 是一个适用于通用目的的开源集成开发环境 (IDE)。通过安装适当的扩展，VSC 支持使用各种编程语言进行编码项目，例如 C、C#、Java 和 Python。在这里，我将向您展示如何设置 VSC 以进行 Python 开发。

您可以在 [`code.visualstudio.com/download`](https://code.visualstudio.com/download) 下载与您的计算机兼容的 VSC 版本。下载后，按照提示完成安装，您应该能够运行 VSC。为了在 Python 中获得最佳的编码体验，您想要通过 VSC 的扩展市场（图 A.8）安装 Python 扩展。Python 扩展提供了一系列功能，包括自动完成提示、语法高亮、Jupyter Notebook（附录 C 在线）和代码格式化，所有这些都可以提高您的工作效率。

![APPA_F07__Cui](img/APPA_F08_Cui.png)

图 A.8 在 VSC 中安装 Python 扩展。您在扩展市场中找到 Python 扩展，并通过单击安装按钮来安装扩展。

安装 VSC 和推荐扩展后，是时候用它来玩 REPL 了。（在 VSC 中进行 REPL 比在 IDLE 和终端中更容易。）为了跟踪您所编写的代码，在您选择的目录中创建一个文件，例如 repl_vsc.py。为了简单起见，假设这个文件有几行代码：

```
# the repl_vsc.py file
numbers = [2, 3, 5, 7]

numbers_sum = sum(numbers)

print(numbers_sum)
```

我最喜欢 VSC 的地方是您可以选择要运行的代码，然后按 Shift+Return（在 Windows 中为 Shift+Enter）将其提交到 Python 控制台，如图 A.9 所示。

![APPA_F08_Cui](img/APPA_F09_Cui.png)

图 A.9 使用 VSC 中的快捷键提交代码到 Python 控制台

您可以立即看到结果。如果您需要更改代码，请编辑文件中的代码并再次提交。
