# 14 完成真实项目

本章节涵盖了

+   设置虚拟环境

+   构建数据模型

+   与本地数据库一起工作

+   构建一个 Web 应用

第二章至第十二章专注于单个技术，并对相关技术进行了大量交叉引用。例如，当我介绍内置数据类型（第二章至第五章）时，我们创建了函数来执行一些重复工作。当我讨论函数（第六章和第七章）和类（第八章和第九章）时，我们使用了内置数据类型。从任务管理应用的环境中的例子，你已经看到这些技术相互依赖以解决实际问题。在学习的意义上，解决这些孤立的问题很有趣。然而，学习这些单个技术的最终目的是将它们共同使用，以从头到尾完成一个真实的项目。

在本章中，我们将从头开始完成任务管理应用项目（1.4.3 节），创建虚拟环境（14.1 节），定义适当的数据模型（14.2 节），使用后端数据库（14.3 节），实现前端应用（14.4 节），并发布我们的包以供分发（附录 E 在线）。作为一个重要的注意事项，尽管我们将学习一些新技术，例如使用本地数据库，但我们将会专注于综合我们在第二章至第十二章中学到的技术。

## 14.1 我如何为我的项目使用虚拟环境？

如第一章（1.2 节）所述，我们在项目中有很多选择使用开源 Python 包。我们可以使用 Python 的包安装器 pip（参见附录 B 在线）安装第三方包，这是一个命令行工具，允许你通过一行命令安装和卸载 Python 包。

默认情况下，这些包是在系统级别安装的，这意味着所有你的项目都必须共享这些包。然而，不同的项目可能需要不同版本的包，如果共享的系统级包与项目所需版本不同，那么解决这些冲突并不容易。在本节中，我将向你展示如何通过使用虚拟环境来解决这个困境。

### 14.1.1 理解虚拟环境的原因

虚拟环境解决了不同项目需要多个版本的包的问题。什么是虚拟环境，它能做什么？本节将回答这些问题。

首先，我将详细说明包冲突问题。当你只有一个项目时，在包的使用方面没有问题。通常，你可能同时处理多个项目——这种情况可能会引入包管理问题。在一个项目中，你使用包 A 的版本 1.0；在另一个项目中，你需要包 A 的版本 1.5，因此你将包升级到版本 1.5。你可能已经陷入了两难。当你回到第一个项目时，你的代码可能会出错，因为很可能包 A 在版本 1.5 中删除了一些功能。

你当然可以将版本降级到 1.0 以便处理第一个项目，但当你想要处理第二个项目时，你必须再次运行升级。我不认为你想进行大量的来回降级和升级。

最佳解决方案是使用虚拟环境。*虚拟环境* 是隔离的工作目录，在其中你可以为项目安装所需的包。因为每个项目都有自己的虚拟环境，你可以在它们各自的工作目录中安装不同的包（或不同版本的包）。此外，在高级虚拟环境管理工具如 conda 中，你可以为每个虚拟环境拥有一个独特的 Python 版本，以及不同的包，这为你提供了更大的灵活性来管理不同项目的环境，如图 14.1 所示。

概念 A *虚拟环境* 是一个目录树，其中包含 Python 和第三方依赖，这些依赖与计算机上的安装（包括 Python 和第三方依赖）是隔离的。

![CH14_F01_Cui](img/CH14_F01_Cui.png)

图 14.1 为每个项目创建多个虚拟环境。在每个虚拟环境中，你可以拥有一个独特的 Python 版本和一组不同的第三方依赖。

图 14.1 展示了具有虚拟环境的三个项目。在虚拟环境中，你使用所需的 Python 版本和相应的第三方依赖。通过使用独立的虚拟环境，你不需要担心不同项目需要冲突的包版本，因为每个项目使用它自己的依赖。

可维护性 为每个项目创建一个独立的虚拟环境，以防止项目之间出现冲突的依赖。

### 14.1.2 为每个项目创建虚拟环境

14.1.1 节中描述的两难困境的根本原因是你因为是在系统级别安装的包，所以你在计算机上共享了这些包。如果你能为每个项目分别安装包会怎样？这正是虚拟环境的工作方式。

作为标准 Python 库的一部分，venv 模块提供了虚拟环境管理的核心功能。一些第三方工具，如 conda 和 virtualenv，可以管理 Python 中的虚拟环境。尽管它们的功能略有不同，但基本原理与内置的 venv 模块提供的类似。因此，我将使用 venv 模块来展示核心技术。

要创建一个虚拟环境，你需要打开一个命令行工具，例如 Mac 的 Terminal 或 Windows 的 cmd 工具。对于你的应用程序项目，你创建一个 taskier_app 目录，我在本章中会一直提到这个目录。导航到 taskier_app 目录（使用 cd 命令更改目录），并运行以下命令：

```
$ python3 -m venv taskier-env
```

如果你使用 Windows，你可能需要使用 python 而不是 python3，我之所以使用 python3 是因为我使用的是 Mac。该命令创建了一个名为 taskier-env 的虚拟环境，因为你正在使用这个环境来构建你的任务管理应用程序 taskier。你应该为与项目相关的环境命名，这样当你有多个环境时，你会知道哪个环境是为哪个项目准备的。也就是说，每个项目都将拥有自己的正确命名的虚拟环境，用于依赖管理，并且项目之间不会有依赖冲突。

可维护性：为项目服务的虚拟环境命名。

你会注意到目录中出现了一个名为 taskier-env 的文件夹。这个文件夹包含了创建虚拟环境所需的所有文件夹和文件。如果你好奇，bin 文件夹（仅限 macOS；在 Windows 上，你会看到一个名为 Scripts 或类似名称的文件夹）包含了环境所需的基本工具，包括指向 Python 解释器的链接、pip（第 14.1.3 节）和激活脚本（第 14.1.3 节）。

### 14.1.3 在虚拟环境中安装包

你明白虚拟环境是项目隔离的工作目录，并且安装此项目所需的任何包都不会影响其他项目，这是安全的。在本节中，我将向你展示如何在虚拟环境中安装包。

首先，为项目创建一个名为 taskier-env 的虚拟环境。要使用此环境，请运行以下命令：

```
# for Mac:
$ source taskier-env/bin/activate

# for Windows:
> taskier-env\Scripts\activate.bat
```

注意：如果命令在你的命令行工具中不起作用，请参阅官方 Python 网站的此页面以获取进一步说明：[`docs.python.org/3/library/venv.html`](https://docs.python.org/3/library/venv.html)。

该命令 *激活* 虚拟环境，允许你在虚拟环境中安装包。你会看到命令行有一个虚拟环境名称作为前缀（taskier-env），这表示环境已激活并准备好安装包。

最常见的 Python 软件包安装工具是 pip；您可以在附录 B 在线找到有关如何使用 pip 的详细说明。简而言之，您将为任务管理应用程序安装 streamlit 库，该库将为项目提供构建前端作为网络应用程序的工具。我选择这个库是因为使用它很容易构建网络应用程序，这使您能够专注于内容而不是网络元素布局。此命令安装 streamlit（在本书编写时为版本 1.10.0）：

```
$ pip install streamlit==1.10.0
```

为了最佳的可重复性，我建议您安装相同的版本。然而，您的网络应用程序仍然可以使用最新的 streamlit 版本运行。

### 14.1.4 在 Visual Studio Code 中使用虚拟环境

对于这个项目，你将使用 Visual Studio Code (VSC) 作为你的编码工具，因为它是一个具有强大扩展能力的开源集成开发环境 (IDE)。（有关安装说明，请参阅附录 A 在线内容。）在本节中，我将向你展示如何在 VSC 中使用虚拟环境。

在 VSC 中打开项目目录（taskier_app）；按 Cmd+Shift+P（Mac）或 Ctrl+Shift+P（Windows）以显示命令菜单；并输入 **Python: Select Interpreter**，这将显示可用的虚拟环境列表。您应该能够在列表中看到虚拟环境 taskier-env。选择 'taskier-env': venv 选项（图 14.2）。

注意：您需要通过选择 VSC 中的文件 > 打开文件夹来打开项目目录（taskier_app）。否则，您可能看不到列表中的环境。

![CH14_F02_Cui](img/CH14_F02_Cui.png)

图 14.2 在正确的虚拟环境中选择合适的解释器。请注意，您可能看不到计算机上的其他选项；此图显示了我在计算机上可用的虚拟环境的完整列表。

为了验证您确实正在使用此环境，在父目录（taskier_app）中创建一个文件（例如，test_env.py）。当您打开此文件时，您应该在 VSC 窗口的底部看到状态栏，如图 14.3 所示。

![CH14_F03_Cui](img/CH14_F03_Cui.png)

图 14.3 显示在 VSC 中运行 Python 的状态栏，包括 Python 版本、虚拟环境和环境的创建工具（venv）。

请注意，尽管您的项目将使用 Python 3.10.4 完成，但它应该与早期版本（Python 3.8 及以后版本）兼容，因为我所涵盖的技术是 Python 的稳定核心功能。

### 14.1.5 讨论

venv 模块提供了创建虚拟环境的基本功能，并且使用方便，因为它包含在标准 Python 库中。然而，该模块有一个缺点：默认情况下，它使用系统范围内的 Python。如果你想为你的项目使用特定的 Python 版本，你应该使用其他虚拟环境管理工具，例如 conda。使用 conda，你可以享受到与 venv 相同的安装环境特定包的所有好处。此外，你可以在虚拟环境中拥有独立的 Python 安装，这为你提供了在项目配置方面（就 Python 版本和第三方包而言）更大的灵活性。

使用 conda 进行虚拟环境管理

要为你的项目拥有一个独立的 Python 解释器，你可以使用 conda 来管理虚拟环境。你可以在其官方网站上找到安装说明：[`conda.io`](https://conda.io)。安装 conda 后，你可以使用它在你喜欢的命令行工具中创建虚拟环境。

对于你的项目，你拥有 Python 3.10.4 和 streamlit 1.10.0 的依赖。你可以使用以下命令来创建所需的虚拟环境：

```
conda create -n taskier-env python=3.10.4 streamlit=1.10.0
```

（请注意，如果你在用 venv 创建虚拟环境后运行以下代码，你可能会看到两个具有相同名称但不同文件路径的虚拟环境。）运行此命令后，你可以通过运行 conda activate taskier-env 来激活此环境，然后在这个虚拟环境中工作。要在 VSC 中设置环境，请显示 Python 解释器列表，并选择 taskier-env 环境中的那个。

### 14.1.6 挑战

杰瑞在一家房地产公司担任数据科学家。他知道为他的项目拥有独立的虚拟环境是个好主意。作为一个练习，他如何创建一个名为 python-env 的虚拟环境？在这个环境中，他需要安装 pandas 库。安装后，他还想配置 VSC 使用这个环境。

提示：遵循本节中涵盖的说明。

## 14.2 如何为我的项目构建数据模型？

任何应用程序的核心都是数据，尽管数据有多种形式，如文本和图像。无论数据的形式如何，当我们构建应用程序时，我们通常定义自定义类来表示数据作为属性。我们通过自定义类内的函数或方法准备和处理数据。这些数据和相关的操作统称为应用程序的 *数据模型*。在本节中，我们将回顾我们在任务管理应用程序中使用的数据模型。

### 14.2.1 识别业务需求

数据模型应该服务于我们项目的业务需求。为了正确构建数据模型，我们首先必须确定任务管理应用的功能。该应用是一个演示项目，所以我会包括足够的功能作为骨干来展示 Python 的基本技术。请注意，我不想使应用过于复杂，这会使我们难以专注于学习这些基本技术。

在我们的应用中，用户可以创建一个新的任务，查看任务列表，编辑任务，以及删除任务。如果用户能够根据特定标准对任务进行排序和筛选，那将非常有帮助。图 14.4 总结了这些功能。

![CH14_F04_Cui](img/CH14_F04_Cui.png)

图 14.4 任务管理应用的关键功能。在应用中，用户可以创建新的任务；查看、排序和筛选任务；查看任务的详细信息；以及删除任务。

如图 14.4 所示，每个任务都有一些属性：标题（title）、描述（desc）、紧急程度（urgency）和状态（status）。当你构建具有更多功能的真实应用时，你需要以这种方式设计应用的用户界面（前端），以便确定你是否拥有所有需要的功能以及这些功能如何交互。对于我们的任务管理应用，我会保持界面简单，专注于编码部分而不是应用界面设计。

查看我们将构建一个网络应用作为我们的应用前端。由于 streamlit 框架帮助我们布局网络应用的元素（如文本显示和输入框），我们将使用它作为我们的工具。

### 14.2.2 创建辅助类和函数

在分析任务类（第 14.2.3 节）的代码之前，我想在本节中介绍所需的辅助类和函数。我们将创建一个名为 taskier.py 的文件来存储任务类。在这个文件的头部，我们正在导入必要的依赖项如下（并且请注意，当讨论相关代码时，我会介绍这些模块的使用）：

```
import csv
import re
import sqlite3
from enum import IntEnum, Enum
from pathlib import Path
from random import choice
from string import ascii_lowercase
```

一个任务有三个可能的状态：创建、进行中和完成。我们将使用枚举来表示这些状态：

```
class TaskStatus(IntEnum):
    CREATED = 0
    ONGOING = 1
    COMPLETED = 2

    @classmethod
    def formatted_options(cls):
        return [x.name.title() for x in cls]
```

在第 9.1 节中，我们通过子类化 Enum 类学习了枚举。在这里，我们子类化 IntEnum 类，它类似于 Enum 类，但有一个额外的优点：我们可以对状态进行排序，因为它们的原始值是整数。在这个枚举类中，我们定义了一个类方法（第 8.2 节），它创建了一个字符串列表，用于在我们的网络应用中（第 14.4 节）使用。

在第 11.2 节中，我们学习了如何使用 csv 模块处理表格数据。为了展示相关技术，我将使用 CSV 文件作为数据源，尽管 CSV 文件通常不是首选的数据库；作为正式的数据库选择，我将在第 14.3 节中展示如何使用 SQLite。为了在 Web 应用中包含这两种选项，我们可以使用枚举类：

```
class TaskierDBOption(Enum):
    DB_CSV = "tasks.csv"
    DB_SQLITE = "tasks.sqlite"

app_db = TaskierDBOption.DB_CSV.value
```

我们创建了一个全局变量 app_db 来跟踪数据库选项。现在我们将其默认设置为 CSV 文件选项。在 Web 应用程序中，为了演示目的，我们让用户选择数据库选项，并使用下一列表中的函数来更新数据库选择。

列表 14.1 设置应用程序的数据库选项

```
def set_db_option(option):
    global app_db
    app_db = option
    db_path = Path(option)
    if not db_path.exists():      ❶
        Task.load_seed_data()
    elif app_db == TaskierDBOption.DB_SQLITE.value:
        Task.con = sqlite3.connect(app_db)
```

❶ 检查路径是否存在

由于我们正在更改全局作用域中的变量，我们需要在更改它之前使用 global 关键字（第 10.4 节）。如果文件不存在于该路径，我们将创建数据文件并加载一些用于演示的种子数据，使用 Task 的 load_seed_data 方法（第 14.2.3 节）。尽管我将在第 14.3 节中更多地讨论 SQLite 数据库，但列表 14.1 包含一行代码（Task.con = sqlite3.connect(app_db)），当数据库选项为 SQLite 时，它将创建到数据库的连接。

从异常处理的角度来看，我们将创建自己的异常类，允许我们引发自定义异常。如第 12.5 节所述，我们的异常类是 Exception 类的子类：

```
class TaskierError(Exception):
    pass
```

由于我们可以在使用此类时提供自定义错误消息，因此我们不需要实现任何方法；我们将使用 pass 语句来满足语法要求。请注意，如果我们想提供更具体的异常，我们可以从 TaskierError 类创建子类。

### 14.2.3 创建 Task 类以满足这些需求

我们已经确定了应用程序的核心功能，并准备好实现 Task 类以满足我们的业务需求。在本节中，我们将构建 Task 类。为了便于教学，我将直接分析代码，并侧重于单个方法。

创建和保存任务

在我们的应用程序中，每个任务都被建模为 Task 类的一个实例。我们创建实例对象来建模任务。在本节中，我将向您展示创建并保存实例对象到文件的代码。

初始化方法允许我们为实例对象定义自定义属性（第 8.1 节）。我们重写 __init__ 方法来配置实例化。在定义中，我们为每个参数使用类型提示（第 6.3 节）。我们还通过使用 Google 风格（第 6.5.1 节）为该方法提供文档字符串：

```
class Task:
    def __init__(self, task_id: str, title: str, desc: str, urgency: 
    ➥ int, status=TaskStatus.CREATED, completion_note=""):
        """Initialize the instance object of the Task class

        Args:
            task_id (str): The randomly generated string as the identifier
            title (str): The title
            desc (str): The description
            urgency (int): The urgency level, 1 - 5
            status (_type_, optional): The status. Defaults to 
            ➥ TaskStatus.CREATED.
            completion_note (str, optional): The note when a task is 
            ➥ completed. Defaults to "".
        """
        self.task_id = task_id
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self.status = TaskStatus(status)
        self.completion_note = completion_note
```

我们使用表单来收集标题、描述和紧急程度，然后使用这些信息来创建 Task 类的实例。正如您在以下代码片段中可以看到的，task_from_form_entry 是一个类方法，因为我们不需要访问或操作每个实例的数据。相反，此方法访问类的构造函数：

```
@classmethod
def task_from_form_entry(cls, title: str, desc: str, urgency: int):
    """Create a task from the form's entry

    Args:
        title (str): The task's title
        desc (str): The task's description
        urgency (int): The task's urgency level (1 - 5)

    Returns:
        Task: an instance of the Task class
    """
    task_id = cls.random_string()
    task = cls(task_id, title, desc, urgency)
    return task
```

注意，我本可以指定类方法的返回类型为 Self，它指的是类，但它在 Python 3.11 之前不可用。为了与早期 Python 版本兼容，我省略了返回类型的类型提示。

在这个类方法中，我们调用 random_string 方法来获取一个随机字符串作为新任务的 ID 号。因为随机字符串的生成可以是其他目的的实用函数，所以我们将其实现为静态方法，因为它不使用类或实例相关的属性：

```
@staticmethod
def random_string(length=8):
    """Create a random ASCII string using the specified length

    Args:
        length (int, optional): The desired length for the random 
        ➥ string. Defaults to 8.

    Returns:
        str: The random string
    """
    return "".join(choice(ascii_lowercase) for _ in range(length))
```

在这种方法中，我们使用小写 ASCII 字符集（从 string 模块导入）作为我们的源，使用 random 模块中的 choice 函数随机选择八个字符，并使用 join 方法（第 2.3 节）将这些字符连接起来。当我们创建实例后，我们需要将其保存到数据库中，可以使用 save_to_db 方法，如下所示。

列表 14.2 将记录保存到数据库

```
def save_to_db(self):
    """Save the record to the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        with open(app_db, "a", newline="") as file:
            csv_writer = csv.writer(file)
            db_record = self._formatted_db_record()
            csv_writer.writerow(db_record)
    else:
        # operations when the database is the SQLite3
        pass

def _formatted_db_record(self):
    db_record = (self.task_id, self.title, self.desc, self.urgency, 
    ➥ self.status.value, self.completion_note)
    return db_record
```

我们使用 with 语句（第 11.1 节）以追加模式打开 CSV 文件。使用 CSV writer，我们可以将一行数据写入 CSV 文件。正如你可能注意到的，我们调用受保护的方法 _formatted_db_record 来获取我们打算写入文件的记录。下划线前缀表示该方法是非公开的（第 8.3.1 节）。

从数据源读取任务

当我们在数据库中有多个任务时，是时候读取和显示任务了。为了从数据库中加载任务，我们创建 load_tasks 方法，如下一列表所示。

列表 14.3 从数据库加载任务

```
@classmethod
def load_tasks(cls, statuses: list[TaskStatus]=None, urgencies: 
➥ list[int]=None, content: str=""):
    """Load tasks matching specific criteria

    Args:
        statuses (list[TaskStatus], optional): Filter tasks with 
        ➥ the specified statuses.
            Defaults to None, meaning no requirements on statuses
        urgencies (list[int], optional): Filter tasks with the 
        ➥ specified urgencies.
            Defaults to None, meaning no requirements on urgencies
        content (str, optional): Filter tasks with the specified 
        ➥ content (title, desc, or note).
            Defaults to "".

    Returns:
        list[Task]: The list of tasks that match the criteria
    """
    tasks = list()
    if app_db == TaskierDBOption.DB_CSV.value:
        with open(app_db, newline="") as file:
            reader = csv.reader(file)
            for row in reader:
                task_id, title, desc, urgency_str, status_str, note = row
                urgency = int(urgency_str)
                status = TaskStatus(int(status_str))
                if statuses and (status not in statuses):
                    continue
                if urgencies and (urgency not in urgencies):
                    continue
                if content and all([note.find(content) < 0, 
               ➥ desc.find(content) < 0, title.find(content) < 0]):    ❶
                    continue
                task = cls(task_id, title, desc, urgency, status, note)
                tasks.append(task)
    else:
        # using the SQLite as the data source
        pass
    return tasks
```

❶ 使用 find 搜索子字符串

注意：类型提示使用 list[TaskStatus]在 Python 3.9 及以后版本中可用。如果你遇到与此使用相关的异常，很可能是你正在使用较旧的 Python 版本。

在列表 14.3 中，我想强调以下技术：

+   从文件创建的 CSV reader 可以用作生成器（第 11.2 节），其中每个项目代表一行数据。

+   我们使用元组解包（第 4.4 节）依次获取六个数据元素。这些元素都是字符串形式。

+   我们通过使用 int 和 TaskStatus 构造函数分别获取所需的 urgency 和 status 属性。请注意，我们本可以使用 try...except...语句来获取数据，但我们确信数据完整性，因此转换应该可以工作。当我们处理外部数据时，我们应该使用异常处理技术。

+   当我们搜索子字符串时，我们更喜欢使用 find，因为它不会引发异常，与 index 方法（第 4.3.2 节）不同。

+   与子字符串搜索相关，内置的 all 函数如果列表中的所有项都被评估为 True，则返回 True。整个行意味着如果函数调用指定了 content 参数，并且我们在 note、desc 或 title 中找不到任何匹配项，我们将通过触发 continue 语句跳过当前行。

+   因为我们的应用程序允许用户选择符合特定标准（包括状态、紧急程度和内容，即标题、描述和完成备注）的任务，我们希望定义一个 load_tasks 方法，它可以加载不仅所有任务，还可以是任务的一个子集。如果 statuses 参数不为 None，并且当前行的状态不在 statuses 中，我们可以通过调用 continue 语句跳过当前行。同样的逻辑适用于 urgencies 和 content 参数。

更新数据源中的任务

当用户对任务进行更改时，我们需要更新数据库中的记录。为此，我们使用 update_in_db 方法，如下所示。

列表 14.4 在数据库中更新记录

```
def update_in_db(self):
    """Update the record in the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        updated_record = f"{','.join(map(str,
        ➥ self._formatted_db_record()))}\n"
        with open(app_db, "r+") as file:
            saved_records = file.read()
            pattern = re.compile(rf"{self.task_id}.+?\n")    ❶
            if re.search(pattern, saved_records):
                updated_records = re.sub(pattern, 
                ➥ updated_record, saved_records)
                file.seek(0)
                file.truncate()
                file.write(updated_records)
            else:
                raise TaskierError("The task appears to be 
                ➥ removed already!")
    else:
        # using the SQLite as the data source
        pass
```

❶ 编译正则表达式模式

在这个方法中，我想向你展示正则表达式的实用性。本质上，我们从 CSV 文件中读取所有文本数据。模式是搜索以任务 ID 数字开头并以换行符结尾的字符串。替换是我们通过调用 _formatted_db_record 方法获得的更新记录。请注意，因为我们正在将文本数据写入文件，所以我们需要使用 map 函数（第 7.2.2 节）将格式化记录的数据转换为字符串。

从性能的角度来看，我们可以直接替换更新记录，而无需搜索其存在。但由于我们应用程序的设计（第 14.4.3 节），用户可能正在尝试更新一个已经被删除的任务。为了满足这一需求，当记录不存在时，我们抛出一个异常。

尽管我们没有机会在 11.1 节中讨论 seek 和 truncate 方法，但它们很容易理解。本质上，我们调用 seek(0)将文件流的指针移动到开始位置，并调用 truncate 来删除所有文本数据。当文件为空时，我们可以将 updated_records 写入文件。

从数据源中删除任务

如果用户想要删除一个任务，他们可以这样做。我们可以定义 delete_from_db 方法来满足这一需求，如下所示。

列表 14.5 从数据库中删除记录

```
def delete_from_db(self):
    """Delete the record from the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        with open(app_db, "r+") as file:
            lines = file.readlines()
            for line in lines:
                if line.startswith(self.task_id):
                    lines.remove(line)
                    break
            file.seek(0)
            file.truncate()
            file.writelines(lines)
    else:
        # using the SQLite as the data source
        pass
```

在这个方法中，我们调用 readlines（第 11.1 节）以列表对象的形式获取文本数据。我们使用这个方法是因为列表对象是可变的（第 3.1 节），允许我们删除一个任务。对于每一行，我们检查它是否以任务 ID 数字开头，当我们找到它时，我们调用 break 语句立即退出 for 循环。在 lines 对象更新后，我们可以通过调用 writelines 方法将其写回文件。

我们定义了一个名为 load_seed_data 的方法，用于加载一些任务，以便应用程序可以显示一些数据。在这个方法中，我们创建了三个任务，并通过调用 save_to_db 方法将它们保存到数据库中：

```
@classmethod
def load_seed_data(cls):
    """Load seeding data for the web app
    """
    task0 = cls.task_from_form_entry("Laundry", "Wash clothes", 3)
    task1 = cls.task_from_form_entry("Homework", "Math and physics", 5)
    task2 = cls.task_from_form_entry("Museum", "Egypt things", 4)
    for task in [task0, task1, task2]:
        task.save_to_db()
```

最后但同样重要的是，我们定义了字符串表示方法 __str__ 和 __repr__（第 8.4 节）：

```
def __str__(self) -> str:
    stars = "\u2605" * self.urgency
    return f"{self.title} ({self.desc}) {stars}"

def __repr__(self) -> str:
    return f"{self.__class__.__name__}({self.task_id!r}, 
    ➥ {self.title!r}, {self.desc!r}, {self.urgency}, 
    ➥ {self.status}, {self.completion_note!r})"
```

备注 `_str_` 用于信息目的，而 `_repr_` 用于编码开发目的，如果您想知道这两种方法之间的区别。

### 14.2.4 讨论

我们的数据模型应该满足我们的业务需求。在实现我们的数据模型之前，确定应用程序的功能非常重要。尽管我展示了代码的最终版本，但到达这个版本花费了我相当多的时间和多次代码迭代。当您在处理任何项目时，请对自己有耐心。

PEEK 任务类为我们将在 14.4 节中构建的 Web 应用程序提供服务。

### 14.2.5 挑战

当凯西在学习这本书时，她编写了所有代码来学习这本书涵盖的所有主题。当她处理任务类时，她认为用户可能会尝试删除已从数据库中删除的任务。她如何更新 delete_from_db 方法，使其在记录不存在时引发异常？

提示 您可以在执行所需操作之前检查记录是否已被定位。

## 14.3 如何将 SQLite 用作我的应用程序数据库？

数据库为您的应用程序存储数据。根据您应用程序的性质，例如数据量和处理需求，您有多种数据库选择——例如 Microsoft SQL、Oracle、MySQL 和 PostgreSQL。这些选项通常用于企业级应用程序，设置基础设施和维护其性能需要时间和资源。与这些企业数据库解决方案不同，SQLite 是一种轻量级数据库，几乎不需要在您的计算机上进行设置，因为它直接使用您的计算机磁盘作为存储机制。在本节中，我将向您展示如何使用 SQLite 作为我们应用程序的数据库。

### 14.3.1 创建数据库

创建 SQLite 数据库几乎是瞬时的，只需要调用几个函数。具体来说，我们将使用内置的 sqlite3 模块，它位于标准 Python 库中。此模块提供了创建和操作 SQLite 数据库所需的所有应用程序编程接口 (API)。我们将从创建数据库开始。

因为数据库被任务类的所有实例共享，所以我们将数据库连接定义为类属性。通过这个连接，我们将执行所有数据库相关操作，如数据查询和更新。我们不直接在物理级别上工作在数据库上，因为我们希望其他进程在必要时可以使用数据库。因此，我们建立连接，就像创建文件对象一样工作，而不是直接操作文件：

```
class Task:
    con: sqlite3.Connection
```

要创建数据库，我们定义 create_sqlite_database 方法：

```
@classmethod
def create_sqlite_database(cls):
    """Create the SQLite database
    """
    with sqlite3.connect(TaskierDBOption.DB_SQLITE.value) as con:
        cls.con = con                                              ❶
        cursor = con.cursor()
        cursor.execute("CREATE TABLE task (task_id text, title text, 
        ➥ desc text, urgency integer, status integer, completion_note text);")
```

❶ 将其保存为类变量

在此方法中，我们执行两个操作：

+   *通过调用* connect *函数，我们正在建立与指定路径数据库的连接。*值得注意的是，如果路径上不存在数据库，此函数调用也会创建数据库。我们使用 with 语句，它创建一个上下文管理器来自动提交执行。

+   *我们正在向数据库添加一个新的表，* task *。请注意，此代码仅在不存在数据库时运行。命令是 CREATE TABLE table_name (field0_name field0_type, field1_name field1_type, ...)。你可能还会注意到，我们创建了一个游标来运行该语句——这是 SQLite 和 SQL 数据库中的一般标准操作。

我们打算在用户设置数据库选项时调用这个 create_sqlite_database 方法，因此我们需要更新列表 14.1 中的 set_db_option 函数，如下所示：

```
def set_db_option(option):
    global app_db
    app_db = option
    db_path = Path(option)
    if not db_path.exists():
 if app_db == TaskierDBOption.DB_SQLITE.value:
 Task.create_sqlite_database()
        Task.load_seed_data()
    elif app_db == TaskierDBOption.DB_SQLITE.value:
        Task.con = sqlite3.connect(app_db)
```

我将添加的代码加粗了，这是一个简单的调用 create_sqlite_database 方法，当数据库不存在时。作为对 elif 部分的补充说明，当 SQLite 数据库存在且数据库选择为 SQLite 时，我们建立与数据库的连接。在我们跳入代码以使用 SQLite 数据库执行数据操作之前，快速看一下图 14.5，它描述了最常见的操作。

![CH14_F05_Cui](img/CH14_F05_Cui.png)

图 14.5 使用 SQLite 数据库的常见操作：查询、插入、更新和删除。查询从数据库中检索记录，插入将新记录保存到数据库中，更新更新现有记录，删除删除现有记录。

如图 14.5 所示，当我们使用 SQLite 数据库（或任何数据库）时，我们执行四个常见的操作：查询（从数据库中检索记录）、插入（将新记录保存到数据库中）、更新（更新现有记录）和删除（从数据库中删除记录）。以下各节将分别介绍这四个操作。

### 14.3.2 从数据库中检索记录

为了在我们的应用程序中显示数据，我们需要从数据库中检索记录。我们看到了如何使用 csv 模块从 CSV 文件中读取数据（第 14.2.3 节）。这里，我将向您展示如何使用 SQLite 数据库检索数据。

我们已经定义了 load_tasks 方法（列表 14.3）来获取任务数据。现在我们将更新此方法，使其能够与 SQLite 数据库一起工作（列表 14.6）。请注意，我只展示了与从 SQLite 数据库读取数据相关的代码，省略了使用 CSV 文件的代码。

列表 14.6 从 SQLite 数据库加载数据

```
@classmethod
def load_tasks(cls, statuses: list[TaskStatus]=None, 
➥ urgencies: list[int]=None, content: str=""):
    """The docstring as before
    """
    tasks = list()
    if app_db == TaskierDBOption.DB_CSV.value:
        # csv-related code from listing 14.3
        pass
    else:
        with cls.con as con:
            if statuses is None:
                statuses = tuple(map(int, TaskStatus))
            else:
                statuses = tuple(statuses) * 2
            if urgencies is None:
                urgencies = tuple(range(1, 6))
            else:
                urgencies = tuple(urgencies) * 2
            sql_stmt = f"SELECT * FROM task WHERE status in {statuses} 
            ➥ and urgency in {urgencies}"
            if content:
                sql_stmt += f" and ((completion_note LIKE '%{content}%') 
                ➥ or (desc LIKE '%{content}%') or (title LIKE 
                ➥ '%{content}%'))"
            cursor = con.cursor()
            cursor.execute(sql_stmt)
            tasks_tuple = cursor.fetchall()
            tasks = [Task(*x) for x in tasks_tuple]
    return tasks
```

注意以下关于此代码的要点：

+   因为我想创建一个 SQL 语句来处理两种情况——所有任务（不使用过滤条件）和任务子集（使用过滤条件）——所以我通过运行 statuses = tuple(map(int, TaskStatus))列出当 statuses 参数为 None 时的所有状态。

+   相似的逻辑也适用于 urgencies 参数。当用户想要检索所有任务时，我们要求记录的紧急程度字段在 1-5 的范围内，这是紧急程度可能的范围。

+   需要理解的一个复杂部分是，当状态和紧急程度不为 None 时，我使用 tuple(statuses) * 2 和 tuple(urgencies) * 2。我这样做是为了满足 SQL 语句语法要求，当用户只选择一个状态或紧急程度的项目时。具体来说，如果用户从输入中指定一个紧急程度级别，例如 2，那么我们将有一个只有一个元素的元组对象 (2,)。直接使用这个元组对象在 sql_stmt 中是无效的，因此我们复制元组对象中的项目，将 (2,) 改为 (2,2)，这是一个有效的 SQL 语句。

+   LIKE 操作是 SQL 语法，用于获取与指定子串匹配的记录。只有当内容参数被设置时，我们才更新 sql_stmt。内容部分如果字符串包含任何字符，则评估为 True。

+   fetchall 函数根据执行的 SQL 语句检索所有记录作为一个列表对象。每条记录以 (task_id, title, desc, urgency, status, completion_note) 的形式作为元组对象返回。使用列表推导，我们将这些元组对象转换为 Task 实例对象。

+   在将元组对象转换为实例的过程中，我们使用星号操作，该操作解包元组对象并将项目发送到构造函数。

### 14.3.3 将记录保存到数据库

当我们创建了记录后，我们需要将它们保存到数据库中。我们可以逐个保存记录，也可以一次性保存所有记录。在本节中，我将展示这两种技术。

列表 14.2 定义了 CSV 文件作为数据源的 save_to_db 方法。我们将更新此方法以使其与 SQLite 数据库兼容（列表 14.7）。

列表 14.7 保存记录到 SQLite 数据库

```
def save_to_db(self):
    """Save the record to the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        # operations when the database is the CSV file
        pass
    else:
        with self.con as con:
            cursor = con.cursor()
            sql_stmt = f"INSERT INTO task VALUES (?, ?, ?, ?, ?, ?);"
            cursor.execute(sql_stmt, self._formatted_db_record())
```

将记录保存到 SQLite 数据库的语法是 INSERT INTO table VALUES (?, ?, ...)。问号代表占位符，占位符的数量（在我们的例子中是六个）应与记录中的项目数量相匹配，这些项目是通过调用 _formatted_db_record 获得的。请注意，您可以在不使用占位符的情况下执行语句，就像我们在列表 14.6 中所做的那样。如果您使用占位符，您将这些值指定为 execute 函数调用中的第二个参数。

另一点需要注意的是，我们调用 self.con 来获取数据库的连接。尽管我们将 con 定义为类属性，但当我们访问实例的 con 属性时，它使用类属性作为后备。

如果我们想在单个 SQL 语句中保存多条记录，我们应该怎么做？这个功能是支持的。我们不是调用 execute，而是调用 executemany 函数。在函数调用中，第二个参数是记录列表。虽然我们不会在 Task 类（实例方法 save_to_db 对于演示目的已经足够）中实现它，但下一个列表显示了如何将多条记录保存到 SQLite 数据库中。

列表 14.8 将多条记录保存到 SQLite 数据库

```
task0 = Task.task_from_form_entry("Laundry", "Wash clothes", 3)
task1 = Task.task_from_form_entry("Homework", "Math and physics", 5)
task2 = Task.task_from_form_entry("Museum", "Egypt things", 4)

with Task.con as con:
    cursor = con.cursor()
    tasks = [task0, task1, task2]
    formatted_records = [task._formatted_db_record() for task in tasks]
    sql_stmt = f"INSERT INTO task VALUES (?, ?, ?, ?, ?, ?);"
    cursor.executemany(sql_stmt, formatted_records)
```

### 14.3.4 在数据库中更新记录

我们的任务管理应用允许用户编辑任务。编辑任务后，我们需要更新数据库中的记录。本节展示了如何在 SQLite 数据库中更新记录。

update_in_db 方法负责更新记录。以下代码更新了该方法，以包含 SQLite 数据库部分的代码：

```
def update_in_db(self):
    """Update the record in the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        # operations when the database is the CSV file
        pass
    else:
        with self.con as con:
            cursor = con.cursor()
            count_sql = f"SELECT COUNT(*) FROM task WHERE 
            ➥ task_id = {self.task_id!r}"
            row_count = cursor.execute(count_sql).fetchone()[0]     ❶
            if row_count > 0:
                sql_stmt = f"UPDATE task SET task_id = ?, title = ?, 
                ➥ desc = ?, urgency = ?, status = ?, completion_note = ? 
                ➥ WHERE task_id = {self.task_id!r}"
                cursor.execute(sql_stmt, self._formatted_db_record())
            else:
                raise TaskierError("The task appears to be 
                ➥ removed already!")
```

❶ 计算现有记录数

注意，我们首先检查与任务 ID 号匹配的记录数，这个数字应该是 1——因此，大于 0。如果记录已被删除，我们将抛出一个异常来指示这一点，就像我们在 14.4 列表中实现此方法时使用 CSV 文件作为数据源时所做的那样。

在 SQLite 数据库中更新记录的语法是 UPDATE table SET field0_name = ?, field1_name = ?, ... WHERE condition。在这个语法中，我们不应该省略 WHERE 子句，它用于过滤记录；如果我们省略了它，我们可能会意外地更新所有记录。再次强调，我们仍在使用占位符为 execute 函数调用。在子句中，我们使用 !r 作为转换指定 task_id，它将任务 ID 以单引号 ('example_id') 的形式输出，而不是 example_id。

### 14.3.5 从数据库中删除记录

我们的任务管理应用允许用户删除任务。当任务被删除时，我们需要从数据库中删除记录。在本节中，我将展示如何解决这个问题。

delete_from_db 方法负责删除一条记录。以下代码更新了该方法，以包含 SQLite 数据库部分的代码：

```
def delete_from_db(self):
    """Delete the record from the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        # operations when the database is the CSV file
        pass
    else:
        with self.con as con:
            cursor = con.cursor()
            cursor.execute(f"DELETE FROM task WHERE task_id = 
            ➥ {self.task_id!r}")
```

在 SQLite 数据库中删除记录的语法是 DELETE FROM table WHERE condition。需要注意的是，我们仍然使用 !r 为任务的 ID 号创建一个单引号内的字符串。

### 14.3.6 讨论

由于 SQLite 是一个配置简单的轻量级数据库，我们可以在原型化我们的应用程序时使用它。当我们将应用程序迁移到生产环境时，我们可以通过使用更大的数据库（如 Oracle 和 MySQL）来升级它。尽管我专注于文本和整数作为数据类型，这满足了我们的业务需求，但 SQLite 有局限性。一方面，它不支持所有数据类型，例如日期和布尔值。作为解决方案，我们可以使用格式为 MMDDYYHHMMSS 的字符串，这是自参考日期以来的秒数，以及用于 false 和 true 的整数 0 和 1。

### 14.3.7 挑战

我们已经看到，我们可以使用 CSV 文件和 SQLite 作为我们的数据库选项。你能编写一个装饰器来记录调用方法所需的时间吗？你可以通过使用 CSV 文件或 SQLite 数据库进行数据相关操作来比较哪个更快。

提示第 7.3 节讨论了创建装饰器。

## 14.4 如何构建网络应用程序作为前端？

网络应用程序是许多编程项目的热门选择。它们最重要的好处是跨平台兼容性。它们可以在任何网络浏览器上运行，这意味着你可以在任何电脑、任何智能手机，甚至任何支持网络浏览器的电视上访问该应用程序。此外，由于网络应用程序在浏览器上运行，因此客户端无需安装和配置，所有网络应用程序的功能都作为网页元素加载。

如你所知，网络应用程序为任何业务提供了最有吸引力的出口。在本节中，我将展示如何使用 streamlit，一个用于网络开发的第三方 Python 框架，来构建网络应用程序。请注意，这个框架提供了一系列功能，我不会提供使用此框架的全面教程。相反，我将专注于以网络应用程序的形式实现我们的任务管理应用程序的功能。

### 14.4.1 理解 streamlit 的基本功能

要使用 streamlit 创建网络应用程序，你应该对这个框架有一个很好的理解。在本节中，我将介绍这个框架的基本知识。

在我们的虚拟环境中（taskier-env；第 14.1 节）安装 streamlit 之后，除了在我们的 Python 文件中使用该框架之外，streamlit 的安装还包括使用基于命令行的功能——也就是说，我们可以使用命令行工具作为接口来调用与操作使用 streamlit 构建的网络应用程序相关的操作。最重要的命令是 streamlit run taskier_app.py。正如其名称所示，此命令使用 taskier_app.py 作为源文件，在默认网络浏览器中启动一个网络应用程序。

Streamlit 的第一个基本功能是将 Python 脚本文件转换为网络应用程序。这就是为什么 streamlit 是 Python 开发者流行的网络框架选择的主要原因。如果你知道 Python，你可以使用 streamlit 来构建网络应用程序。

Streamlit 的另一个基本功能是自动布局网页元素，如按钮和文本输入框。这个框架提供了一些常见的网页元素（小部件）。图 14.6 展示了框架中实现的可用小部件。请注意，这些小部件可能在 streamlit 框架的最新版本中有所变化。

![CH14_F06_Cui](img/CH14_F06_Cui.png)

图 14.6 streamlit 框架中的可用小部件。六个类别是可点击的（按钮）、单选或复选、数值数据、文本数据、多媒体和日期和时间。

我不会讨论如何使用小部件，因为它们的使用很简单；此外，您可以在 [`streamlit.io/`](https://streamlit.io/) 找到说明。我将在 14.4.2 节中展示一些截图。您会看到，当您在脚本中使用这些小部件时，您需要指定小部件类型以及必要的配置，例如按钮上显示的文本，将元素布局的繁重工作留给框架。

Streamlit 框架的另一个显著特点是，当输入有任何变化时（例如，用户选择了单选小部件的选项），整个脚本将线性地（从上到下）重新加载。这个特性是这个框架执行模型的核心。一些初学者可能会感到沮丧，因为他们的使用 Web 应用的经验告诉他们，当点击单选小部件的选项时，页面不会自动重新加载。尽管在某些用例中这可能是一个缺点，但我们有一个解决方案来解决这个问题：会话状态（第 14.4.3 节）。

### 14.4.2 理解应用程序的界面

在我向您展示创建 Web 应用程序的代码之前，您需要看到应用程序的外观。本节展示了应用程序的界面。

第一页显示任务列表（图 14.7）。左侧是一个侧边栏，包括菜单选项，如显示任务和选择数据库选项。右侧是主要内容区域。在这种情况下，内容是任务列表。您可以使用侧边栏选择如何排序和过滤任务列表。为了清晰起见，我们仅在显示任务列表时显示排序/过滤菜单。

![CH14_F07_Cui](img/CH14_F07_Cui.png)

图 14.7 显示任务列表的界面。主界面包括一个侧边栏，显示菜单信息。主要内容区域显示任务列表。

对于列表中的每个任务，您都可以点击“查看详情”按钮来显示任务的详细信息（图 14.8）。在左侧，我们添加了一些小部件，允许用户删除任务。在右侧，我们在主要内容区域显示任务的详细信息，其中包括一个“更新任务”按钮，用于将更新后的任务保存到数据库中。

![CH14_F08_Cui](img/CH14_F08_Cui.png)

图 14.8 显示任务详细信息的界面。在侧边栏中，我们显示一些小部件，允许用户删除任务。在主要内容区域，我们显示任务的详细信息。

如果用户在侧边栏中点击“新建任务”按钮，他们将被引导到一个表单，在那里他们可以创建任务（图 14.9）。在主要内容区域，我们显示一个表单，收集创建新任务所需的数据。用户点击“保存任务”将记录保存到数据库中。

![CH14_F09_Cui](img/CH14_F09_Cui.png)

图 14.9 创建新任务的界面。输入数据后，用户可以点击“保存任务”按钮将其保存到数据库中。

### 14.4.3 使用会话状态跟踪用户活动

为了便于讨论 streamlit，我将用户通过网页浏览器访问网络应用称为一个“会话”，通常在现代浏览器中以标签页的形式出现。当标签页处于活动状态且未刷新时，我们可以使用会话状态来跟踪用户的活动，这些活动以键值对的形式存储。本节展示了我们需要为我们的应用跟踪哪些数据。

我们将创建 taskier_app.py 文件作为我们网络应用的脚本，本节中讨论的所有代码都将放入此文件，除非另有说明。在文件顶部，我们导入依赖项。当这些依赖项在代码的上下文中变得相关时，我们将讨论这些依赖项；现在，我们将专注于 streamlit。按照惯例，我们通常使用 st 作为 streamlit 的别名，这使得引用框架更加容易。我们调用 st.session_state 来检索会话数据，例如：

```
import copy
import streamlit as st
from taskier import Task, TaskierDBOption, set_db_option, 
➥ TaskStatus, TaskierError
from taskier_app_helper import TaskierMenuOption, TaskierFilterKey

session = st.session_state

sidebar = st.sidebar
status_options = TaskStatus.formatted_options()
menu_key = "selected_menu_option"
working_task_key = "working_task"
sorting_params_key = "sorting_params"
sorting_orders = ["Ascending", "Descending"]
sorting_keys = {"Title": "title", "Description": "desc", "Urgency": 
➥ "urgency", "Status": "status", "Note": "completion_note"}
```

除了依赖项之外，此代码还包括我们在应用中经常引用的变量，所有这些变量都与设置侧边栏或会话状态有关。

在会话中，我们想要跟踪的第一个项目是选定的菜单选项。我们希望显示三个主要页面（第 14.4.2 节）：任务列表、任务详情以及创建新任务的表单。由于会话状态以键值对的形式存储数据，对于这个项目，我们将键命名为 selected_menu_option，它保存了这三个菜单选项中的一个，这些选项在 taskier_app_helper.py 文件中实现为一个枚举类：

```
from enum import Enum

class TaskierMenuOption(Enum):
    SHOW_TASKS = "Show Tasks"
    NEW_TASK = "New Task"
    SHOW_TASK_DETAIL = "Show Task Detail"

class TaskierFilterKey(Enum):
    SORTING_KEY = "sorting_key"
    SORTING_ORDER = "sorting_order"
    SELECTED_STATUSES = "selected_statuses"
    SELECTED_URGENCIES = "selected_urgencies"
    SELECTED_CONTENT = "selected_content"
```

你可能会注意到我们在辅助文件中定义了 TaskierFilterKey 类。这个类与我们正在会话状态中跟踪的第二个项目相关：用户如何选择对任务列表进行排序和过滤。例如，用户只能查看紧急程度为 3 的任务。这些排序和过滤参数通过会话状态中的 key sorting_params 以字典对象的形式保存。

注意：我们可以使用两个字典对象分别跟踪排序和过滤参数。但许多网络应用，包括我们的应用，都有相同的过滤和排序用户界面。对我们来说，使用一个字典对象来跟踪由单个用户界面生成的这些参数会更简洁。除非我明确说明，否则我将排序和过滤参数互换使用。

当用户想要查看任务详情时，我们需要跟踪用户正在查看哪个任务。在会话状态中，我们使用 working_task 键来存储这个任务，它是一个 Task 类的实例。由于我们需要在会话中的多个函数中更新多个键值对，因此在 taskier_app.py 文件中定义一个用于此任务的函数是个好主意：

```
def update_session_tracking(key, value):
    session[key] = value
```

我们可以使用 update_session_tracking 函数来更新对应键的值。值得注意的是，每当用户输入发生变化时，streamlit 都会从头到尾运行整个脚本。因此，我们只想在会话没有这些键时将键设置为它们的初始值。如果这些键已经设置，我们不想覆盖它们现有的值，这些值用于跟踪用户的活动。以下代码片段显示了如何设置初始会话状态：

```
def init_session():
    if menu_key not in session:
        update_session_tracking(menu_key, 
        ➥ TaskierMenuOption.SHOW_TASKS.value)
        update_session_tracking(working_task_key, None)
        update_session_tracking(sorting_params_key, {x.value: None for x 
        ➥ in TaskierFilterKey})
```

由于我们使用 streamlit 将文件作为脚本运行，因此将 if __name__ == "__main__" 放在文件末尾是一个好习惯，以防我们想将此文件作为模块使用，如以下列表所示。

列表 14.9 调用创建网络应用程序的函数

```
if __name__ == "__main__":
 init_session()         ❶
    setup_sidebar()
    if session[menu_key] == TaskierMenuOption.SHOW_TASKS.value:
        show_tasks()
    elif session[menu_key] == TaskierMenuOption.NEW_TASK.value:
        show_new_task_entry()
    elif session[menu_key] == TaskierMenuOption.SHOW_TASK_DETAIL.value:
        show_task_detail()
    else:
        st.write("No matching menu")
```

❶ 启动会话

如列表 14.9 所注解，我们调用 init_session 函数，该函数设置可以跟踪用户活动的会话状态。我们接下来调用的函数是 setup_sidebar，这在 14.4.4 节中讨论过。

### 14.4.4 设置侧边栏

我们通常使用侧边栏来显示菜单或可选配置设置。在本节中，我将展示如何为我们的应用程序设置侧边栏。我们通过调用 setup_sidebar 函数来配置侧边栏，如下一列表所示。

列表 14.10 设置侧边栏

```
def setup_sidebar():
    sidebar.button("Show Tasks", on_click=update_session_tracking, 
    ➥ args=(menu_key, TaskierMenuOption.SHOW_TASKS.value))          ❶

    sidebar.button("New Task", on_click=update_session_tracking, 
    ➥ args=(menu_key, TaskierMenuOption.NEW_TASK.value))

    selected_db = sidebar.radio("Choose Database Option", [x.value for x 
    ➥ in TaskierDBOption])                                          ❷
    set_db_option(selected_db)

    sidebar.button("Load Data to Database", on_click=Task.load_seed_data)

    sidebar.markdown("___")                                          ❸

    if session[menu_key] == TaskierMenuOption.SHOW_TASKS.value:
        setup_filters()
    elif session[menu_key] == TaskierMenuOption.SHOW_TASK_DETAIL.value:
        setup_deletion()
```

❶ 添加一个按钮

❷ 添加一个单选按钮

❸ 添加一个分隔符

概念 Markdown 是一种轻量级标记语言，用于创建格式化文本。在这些示例中，我们使用三个下划线 ___, 它们转换为一个分隔小部件，用于在部分之间形成视觉分隔。

列表 14.10 是我们第一次向我们的网络应用程序添加小部件。一般来说，我们按照以下语法添加小部件：st.widget_name(widget_label, value_or_options, key=widget_id, on_click=on_click_if_applicable, args=args_if_any)。对于侧边栏，我们可以使用 sidebar.widget_name。以按钮和单选按钮小部件为例，图 14.10 展示了相关代码的结构。

![CH14_F10_Cui](img/CH14_F10_Cui.png)

图 14.10 解构在 streamlit 中添加按钮和单选按钮的代码。调用 st.button 在网页上添加一个按钮，并返回一个布尔值，表示按钮的点击状态。调用 st.radio 在网页上添加一个单选按钮，并返回一个整数，表示所选选项的索引。每个函数都包括额外的参数，用于配置小部件。

当我们添加一个小部件，如单选按钮（图 14.10）时，我们可以选择使用函数调用的返回值。例如，st.radio 添加单选按钮，当用户选择一个选项时，我们可以从该函数调用中获取索引。在我们的情况下，我们使用这个索引通过调用 set_db_option 函数（列表 14.1）来知道哪个数据库选项被选中。当数据库选项被选中时，我们将在幕后配置数据库，例如通过创建 SQLite 数据库并添加任务表。与此小部件相关，为了帮助您从学习角度与该应用程序交互，我添加了一个“将数据加载到数据库”按钮，以便向数据库添加更多数据。

当用户选择显示任务时，我们通过调用 setup_filters 函数来显示排序和过滤选项。如果您想知道是否需要将此函数设为私有（我们正在为开发者编写脚本，而不是为其他用户），不使用下划线前缀来命名函数是可以的，否则这会降低可读性：

```
def setup_filters():
    filter_params = session[sorting_params_key]
    with sidebar.expander("Sort and Filter", expanded=True):
        filter_params[TaskierFilterKey.SORTING_KEY.value] = 
        ➥ st.selectbox("Sorted by", sorting_keys)
        filter_params[TaskierFilterKey.SORTING_ORDER.value] = 
        ➥ st.radio("Sorting order", sorting_orders)
        filter_params[TaskierFilterKey.SELECTED_STATUSES.value] = 
        ➥ st.multiselect("Show tasks with status (defaults to all)", 
        ➥ options=status_options)
        filter_params[TaskierFilterKey.SELECTED_URGENCIES.value] = 
        ➥ st.multiselect("Show tasks with urgency level (defaults to all)", 
        ➥ options=range(1, 6))
        filter_params[TaskierFilterKey.SELECTED_CONTENT.value] = 
        ➥ st.text_input("Show tasks with the content (defaults to all)")
```

由于排序和过滤参数属于同一概念类别，我使用了一个名为“Sort and Filter”的展开小部件。在展开小部件中，我们定义了五个小部件：一个选择框用于选择用于排序的任务属性（标题、描述、紧急程度、状态或完成备注）；一个单选按钮用于确定排序顺序（降序或升序）；一个多选框用于指定选定的状态；另一个多选框用于指定选定的紧急程度级别；以及一个文本输入用于过滤具有指定内容的任务。图 14.11 显示了如何通过指定这些参数来选择任务的一个子集。

![CH14_F11_Cui](img/CH14_F11_Cui.png)

图 14.11 使用“Sort and Filter”小部件选择任务的一个子集。用户指定排序和过滤参数后，根据这些标准检索任务，并在主要内容区域显示。

当用户在主要内容区域查看任务的详细信息时，我们通过调用 setup_deletion 函数在侧边栏中显示删除选项：

```
def setup_deletion():
    task = session[working_task_key]
    text_title = sidebar.text_input("Enter task title to delete", 
    ➥ key="existing_delete")
    submitted = sidebar.button("Delete Task")
    if submitted:
        if text_title == task.title:
            task.delete_from_db()
            sidebar.success("Your task has been deleted.")
        else:
            sidebar.error("You must enter the exact text for the 
            ➥ title to delete.")
```

在此函数中，我们通过访问会话的 working_task 键来检索任务。为了防止用户意外删除任务，我们要求他们在从数据库中删除任务之前输入任务的标题。新功能调用成功和错误函数，这些函数对于提供对用户执行的操作的实时正面和负面反馈非常有用（图 14.12）。

![CH14_F12_Cui](img/CH14_F12_Cui.png)

图 14.12 网页应用程序中的成功和错误反馈。我们调用 st.success 来提供正面反馈，调用 st.error 来提供负面反馈。

### 14.4.5 显示任务

在任务管理应用中，显示用户可以工作的可用任务列表是有用的。因此，显示任务的页面非常重要。本节展示了如何使用 streamlit 实现此功能。在列表 14.9 中，我们调用了 show_tasks 函数来配置显示任务的 Web 元素。下一个列表展示了 show_tasks 函数的实现。

列表 14.11 在 Web 应用中显示任务

```
def show_tasks():
    filter_params = session[sorting_params_key]
    if filter_params[TaskierFilterKey.SORTING_KEY.value] is not None:
        reading_params = get_reading_params(filter_params)
        tasks = Task.load_tasks(**reading_params)
        sorting_key = sorting_keys[filter_params[
        ➥ TaskierFilterKey.SORTING_KEY.value]]
        should_reverse = filter_params[
        ➥ TaskierFilterKey.SORTING_ORDER.value] == sorting_orders[1]
        tasks.sort(key=lambda x: getattr(x, sorting_key), 
        ➥ reverse=should_reverse)
    else:
        tasks = Task.load_tasks()                      ❶

    for task in tasks:
        col1, col2 = st.columns([3, 1])                ❷
        col1.write(str(task))
        col2.button("View Detail", key=task.task_id, 
        ➥ on_click=wants_task_detail, args=(task,))
        st.write(f"Status: {task.status.name.title()}")
        st.markdown("___")                             ❸
```

❶ 获取数据

❷ 创建两列作为网格以实现更清晰的显示

❸ 显示数据

此代码有两部分。第一部分检索数据，包括使用和不使用排序和过滤参数的情况，第二部分通过使用小部件显示数据。

列表 14.11 的第一部分涉及两个步骤：

1.  *通过调用 get_reading_params 函数从用户输入中获取过滤参数。* 我们将在本节的后面讨论这个函数。

1.  *根据提供的排序参数对任务进行排序。* 由于我们使用列表（第 3.1 节），一个可变对象来存储任务，我们可以通过使用排序方法（第 3.2 节）对任务进行排序。因为排序键可能会改变，例如从标题到降序，如果我们需要为每个键参数创建不同的 lambda 函数，比如 lambda x: x.title 来按标题排序和 lambda x: x.urgency 来按紧急程度排序，那么这可能会变得繁琐。因此，我们采用了一种通用方法来动态检索相应的属性：lambda x: getattr(x, sorting_key)。

列表 14.11 的第二部分使用适用的小部件来显示任务。在这里，我使用了一个新的小部件，称为 columns，这是一个用于组织目的的不可见小部件。具体来说，调用 st.columns([3, 1])创建了两列，宽度比为 3:1，这个调用的返回值是一个表示这两列的元组。通过元组解包，我们获得了它们的引用，分别命名为 col1 和 col2，我们可以向这些列添加小部件。其中一个小部件是查看详情按钮，当它被点击时，我们将在主要内容区域显示任务的详情，如第 14.4.6 节所述。以下是 get_reading_params 函数的工作方式：

```
def get_reading_params(filter_params):
    reading_params = dict.fromkeys(["statuses", "urgencies", "content"])
    if selected_statuses := filter_params[
    ➥ TaskierFilterKey.SELECTED_STATUSES.value]:
        reading_params["statuses"] = [status_options.index(x) for x 
        ➥ in selected_statuses]
    if selected_urgencies := filter_params[
    ➥ TaskierFilterKey.SELECTED_URGENCIES.value]:
        reading_params["urgencies"] = selected_urgencies
    if selected_content := filter_params[
    ➥ TaskierFilterKey.SELECTED_CONTENT.value]:
        reading_params["content"] = selected_content
    return reading_params
```

如图 14.11 所示，用户可以配置三个过滤参数：状态、紧急程度和内容。在这个代码片段中，除了我们之前没有见过的**赋值表达式**之外，一切都应该很简单。这种技术使用:=符号（昵称“海象操作符”），它在 Python 3.8 中被引入。例如，代码 selected_statuses := filter_params[TaskierFilterKey.SELECTED_STATUSES.value]意味着我们正在尝试检索 filter_params 字典中 selected_statuses 键的值，并将其分配给名为 selected_statuses 的变量。如果这个值不是 None，我们将运行 if 语句内的代码。通常，赋值是一个语句，所以我们不能在需要子句为表达式的 if 语句中使用它。正如你所看到的，赋值表达式做两件事：分配一个值并评估它。

提醒：表达式求值得到一个对象，而语句执行一个动作而不返回值。请参阅第 2.1.3 节，以详细了解表达式和语句之间的差异。

### 14.4.6 显示任务详情

任务列表为每个任务提供整体信息。我们可以显示有关任务的更详细信息。本节展示了如何满足这一需求。

对于查看详情按钮，我们使用 wants_task_detail 函数设置 on_click 参数，并使用(args 参数)(task,)。如果用户点击此按钮，我们将调用 wants_task_detail(task)：

```
def wants_task_detail(task: Task):
    update_session_tracking(working_task_key, task)
    update_session_tracking(menu_key, 
    ➥ TaskierMenuOption.SHOW_TASK_DETAIL.value)
```

这个函数调用做了两件事：

+   它将关联到查看详情按钮的任务设置为当前工作任务。

+   它更改选定的菜单以显示任务的详情。通过更改菜单，当 Web 应用程序重新加载时，我们通过调用 show_task_detail 函数来显示任务详情页面，如下一列表所示。

列表 14.12 显示任务详情

```
def show_task_detail():
    task = session[working_task_key]
    form = st.form("existing_task_form", clear_on_submit=False)

    form.title("Task Detail")

    task.title = form.text_input("The title", value=task.title, 
    ➥ key="existing_task_title")

    task.desc = form.text_input("The description", value=task.desc, 
    ➥ key="existing_task_desc")

    task.urgency = form.slider("The urgency level", min_value=1, 
    ➥ max_value=5, value=task.urgency)

    status = form.selectbox("The status", index=task.status, 
    ➥ options=status_options, key="existing_task_status")
    task.status = TaskStatus(status_options.index(status))

    task.completion_note = form.text_input("The completion note", 
    ➥ value=task.completion_note, key="existing_task_note")

    submitted = form.form_submit_button("Update Task")
    if submitted:
        try:
            task.update_in_db()
        except TaskierError:
            form.error("Couldn't update the task as it's maybe 
            ➥ deleted already.")
        else:
            session[working_task_key] = task
            form.success("Your Task Was Updated!")
```

在列表 14.12 中注意以下三点：

+   我们正在使用表单小部件来组合单个小部件，例如滑块和文本输入。表单小部件可以记住其包含小部件的用户输入，这样当网页重新加载时，它会显示用户的输入。

+   当我们完成更新后，我们调用 form_submit_button，它将提交按钮添加到表单中，并使用返回值，当按钮被点击时返回 True。

+   当我们提交这个表单以更新数据库中的记录时，我们使用 try...except...else...语句（第 12.3 和 12.4 节）。我们在这里使用异常处理，因为用户可能已经通过侧边栏上的删除选项删除了任务，或者可能已经使用另一个标签页删除了任务。

请注意，在实际的 Web 应用程序中，你可能不希望以这种方式设计你的界面。如果用户已删除项目，你应该引导他们到一个不显示已删除项目的页面。我提供这个示例纯粹是为了演示目的，以展示如何在项目中使用异常处理。

### 14.4.7 创建新任务

在任务管理应用中，我们允许用户创建一个新任务。本节展示了如何在我们的 Web 应用中实现此功能。为此功能，我们定义了 show_new_task_entry 函数，如下面的列表所示。

列表 14.13 在 Web 应用中创建新任务

```
def show_new_task_entry():
    with st.form("new_task_form", clear_on_submit=True):
        st.title("New Task")

        title = st.text_input("The title", key="new_task_title")

        desc = st.text_input("The description", key="new_task_desc")

        urgency = st.slider("The urgency level", min_value=1, max_value=5)

        submitted = st.form_submit_button("Save Task")
        if submitted:
            task = Task.task_from_form_entry(title, desc, urgency)
            task.save_to_db()
            st.success("Your Task Was Saved!")
```

正如我们在任务详情页中所做的那样，我们使用表单小部件进行新任务输入。与列表 14.12 的不同之处在于，我们使用 with 语句为表单创建上下文管理器（第 11.1 节）。在 with 语句中，当我们调用 st.text_input 创建文本输入框时，由于上下文管理器，streamlit 知道该框应放置在表单内。相比之下，在列表 14.12 中没有使用上下文管理器时，我们明确调用 form.text_input 将文本输入框添加到表单中。这两种方法——使用和不使用上下文管理器——都是可接受的。

### 14.4.8 组织你的项目

我们已经看到了我们如何单独实现我们的功能。从可维护性的角度来看，组织你的项目以便团队成员更容易阅读和定位相关功能是至关重要的。在本节中，我将展示使用 streamlit 开发 Web 应用的最佳实践来组织你的项目。因为最终产品是一个 Web 应用，所以我首先关注负责创建 Web 应用的脚本文件 taskier_app.py，它负责创建 Web 应用。

通常，此脚本由三个组件组成：依赖项、全局变量和配置界面的函数。对于我们的 Web 应用，脚本使用 Task 类作为其核心数据模型。尽管脚本文件是我们应用中使用 Task 类的唯一地方，但我们不希望将类放在脚本文件中，原因如下：

+   我们使脚本文件难以阅读以了解 Web 应用是如何构建的，因为 Task 类在代码中占据了相当大的空间，而且它并没有对 Web 应用界面做出贡献。

+   使用此类进行其他目的，例如构建桌面应用，将非常不便。因此，使用单独的文件来实现我们的数据模型至关重要。

当我们在应用中使用数据模型时，我们将其作为依赖项导入。对于脚本文件，我们将依赖项放置在文件顶部，如下面的代码片段所示。依赖项不仅服务于脚本中的代码，还提供了代码读者（如队友）想要了解的重要信息，例如脚本使用了哪些库和包：

```
import streamlit as st
from taskier import Task, TaskierDBOption, set_db_option, 
➥ TaskStatus, TaskierError
from taskier_app_helper import TaskierMenuOption, TaskierFilterKey
```

如您可能注意到的，我们将 TaskierMenuOption 和 TaskierFilterKey 类保存在不同的文件（taskier_app_helper.py）中，以便 taskier_app.py 文件只包含构建 Web 界面的代码。

在明确依赖项的组织结构后，我们可以分析脚本文件组件的组织结构。图 14.13 提供了图形分析。

![CH14_F13_Cui](img/CH14_F13_Cui.png)

图 14.13 taskier_app.py 文件的组织。该文件有三个组件：依赖项、全局变量和界面配置。

对于配置界面的代码，我已经根据其预期用途组织了函数。相关函数被分组在一起。会话跟踪的代码位于顶部，因为它是跟踪用户活动的驱动力。中间是配置主要内容区域的函数。最后是设置侧边栏的函数。

### 14.4.9 运行应用程序

我们已经完成了代码并很好地组织了它。现在是时候运行应用程序并尝试一下了。（请注意，当您进行应用程序开发时，您应该在浏览器中运行应用程序，以便您可以看到代码的实时性能。）要运行应用程序，请在命令行工具中输入 streamlit 命令：

```
$ streamlit run taskier_app.py
```

确保在导航到保存 taskier_app.py 文件的目录后运行命令*之后*；否则，您需要指定脚本的完整路径。您应该在默认浏览器中看到一个新标签页，其中运行着我们的应用程序。

### 14.4.10 讨论

熟悉像 streamlit 这样的框架需要一些时间。本节不是关于使用此框架的技术细节。相反，通过构建这个网络应用程序，包括其界面及其支持的数据模型，您可以看到书中涵盖的技术是如何贡献于实际项目的。在本节的末尾，我向您展示了如何组织项目。尽管这个应用程序是一个玩具项目，但以可读性和可维护的方式组织代码仍然很重要。

注意：streamlit 框架背后的公司允许您在 GitHub 上公开托管应用程序代码时免费发布您的网络应用程序。您可以在[`share.streamlit.io/`](https://share.streamlit.io/)找到有关共享应用程序的信息。

### 14.4.11 挑战

我们定义的一个全局变量是 sorting_keys，它是一个字典对象：{"标题": "title", "描述": "desc", "紧急性": "urgency", "状态": "status", "备注": "completion_note"}。我们在创建 selectbox 小部件时使用此对象：st.selectbox("Sorted by", sorting_keys)。在这个调用中，我们使用字典对象作为小部件的选项。为什么我们可以使用字典对象而不是列表对象，例如 list(sorting_keys.keys())？

提示：我们可以将任何可迭代对象发送到 selectbox 作为选项。字典对象是可迭代的，默认情况下使用其键作为迭代器的元素。

## 摘要

+   您应该为每个项目创建一个虚拟环境，形成一个隔离的环境来管理项目的依赖项，避免项目之间的依赖项要求。

+   venv 模块是管理虚拟环境的内置解决方案。

+   一些第三方工具，如 conda，允许您为每个虚拟环境拥有一个独立的 Python 解释器，如果您的项目使用不同的 Python 版本，这可以提供更多的灵活性。

+   数据模型应该满足你项目的业务需求。因此，在编写实现数据模型的代码之前，你应该确定你的需求。

+   你的代码文件应该是可读的。对于一个类，你应该为每个你定义的方法编写文档字符串。

+   SQLite 是一个轻量级数据库，无需预先配置。你可以在所有主流操作系统上创建 SQLite 数据库，包括智能手机等便携式设备的操作系统。

+   与 CSV 文件相比，SQLite 数据库是一个更正式的数据库选择。我使用 CSV 文件作为教程的数据源，但对于真实项目，你应该始终考虑使用正式的数据库。

+   Web 应用是展示你项目的绝佳选择，因为它们是平台无关的。Python 支持多个 Web 框架，包括 streamlit，所有 Python 开发者都可以使用这些框架轻松构建 Web 应用。

+   尽管你为这本书创建的项目很小，但你应该组织你的文件及其内部代码。这对于提高可读性和可维护性至关重要。
