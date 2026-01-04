# 13 调试与测试

本章涵盖

+   阅读跟踪信息

+   交互式调试你的应用程序

+   测试函数

+   测试一个类

从零开始完成一个编程项目到生产就像建造一所房子。在你铺设地基、搭建框架和墙壁、完成屋顶并安装门窗之后，你会觉得房子的大部分已经完成。但是当你进行内部装修，如地板、灯光、家具和壁橱时，你会意识到它还远未完成。

你已经努力工作了三个月，感觉你已经完成了项目的 90%。然而，在你将其推入生产之前，你必须通过严格的调试和测试来确保其性能。如果最后估计的 10%再花费你三个月的时间——这与你最初 90%所需的时间相同——这并不会让我感到惊讶。调试和测试阶段类似于房屋的内部装修——它是如此重要，以至于你的应用程序没有它是无法运行的——而且你也不想听到客户在发布日后的抱怨。因此，让我们在应用程序仍然在我们手中的时候解决调试和测试任务。在本章中，你将学习可以应用于对应用程序进行严格最终润色的基本技术：调试和测试。

## 13.1 我如何通过跟踪信息发现问题？

当我们的代码由于异常而无法运行时，Python 不仅告诉我们关于异常的信息，还提供了有关异常发生位置的其他信息。假设我们在定义 Task 类时拼写了一个方法调用。当我们创建 Task 类的实例对象并调用实例方法 update_urgency 时，我们会遇到 AttributeError 异常。尝试在控制台中运行下一列表中的代码。

列表 13.1 运行某些代码时显示跟踪信息

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def _update_db(self):
        # update the record in the database
        print("update the database")

    def update_urgency(self, urgency):
        self.urgency = urgency
        self.update_db()        ❶

task = Task("Laundry", 3)
task.update_urgency(4)          ❷
# output the following error:
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 10, in update_urgency
AttributeError: 'Task' object has no attribute 'update_db'
```

❶ 不计算空行，行号为 10。

❷ 引发异常的代码行

注意：当你将代码提交到控制台时，空行会被删除，所以你会看到跟踪信息中的行号与文件中的行号不匹配。因为我们经常在控制台和文件中运行代码，所以在本节中，我将向你展示两种模式下的跟踪信息。

在大多数涉及异常的前置代码片段中，我只展示了异常的最后一行。在这里，我将展示异常的整个输出信息。除了异常行之外，输出还包括涉及的方法名称和行号等信息，所有这些都可以帮助我们定位错误问题。输出中的这些信息被称为*跟踪信息*。使用跟踪信息来定位问题是调试我们代码的第一步。在本节中，你将学习如何阅读跟踪信息以及如何使用它们来定位我们代码中的问题。

### 13.1.1 理解如何生成跟踪信息

回溯是对异常抛出过程的详细描述。在第十二章中，我们学习了如何读取回溯的最后一行，它包含异常的类型和描述。在这里，让我们回顾一下回溯是如何生成的，因为它是我们正确读取回溯并收集异常信息的基础。

在我们应用程序运行期间，事件会持续发生，例如创建实例、访问它们的属性和调用它们的方法。当某些事情没有按预期工作的时候，我们的应用程序可能会遇到异常并停止执行。尽管在列表 13.1 中，如 task.update_urgency(4) 这样的特定代码行似乎是我们应用程序终止的直接原因，但这行代码可能并不是要责备的对象；异常可能是由其他地方的底层操作引起的。因此，在没有回溯的情况下，我们必须了解一般的执行过程，以便知道异常是如何被抛出的。

让我们以列表 13.1 中的代码为例。图 13.1 是执行步骤的简单示意图。

![CH13_F01_Cui](img/CH13_F01_Cui.png)

图 13.1 列表 13.1 中代码的执行过程。第一步是定义 Task 类。第二步是创建类的实例。第三步是调用 update_urgency 方法。第四步是使用类中的方法定义。

列表 13.1 中的代码包含四个主要步骤：

+   定义 Task 类

+   创建 Task 的实例

+   调用 update_urgency 方法

+   使用类中 update_urgency 方法的定义

如列表 13.1 中注释所示，task.update_urgency(4) 导致异常，并不是因为调用该方法本身是错误的。在底层，方法定义中存在错误。正如你在列表 13.1 中可能注意到的，update_urgency 错误地调用了 update_db 而不是 _update_db，正如它应该做的。

这四个步骤代表了一个程序运行时执行序列的快照，这涉及到数千个连续的操作。从一般的角度来看，我们可以构建一个操作树（图 13.2）。每个框代表一个不同的操作。这样的操作可以被称为“调用”，这与回溯标题中的术语相对应：Traceback (most recent call last)。这些操作形成了“调用栈”，它跟踪应用程序执行的进展。

概念 一个 *调用栈* 跟踪从当前调用到完成执行所需的底层操作的执行顺序。这些连续的操作形成了调用栈。

![CH13_F02_Cui](img/CH13_F02_Cui.png)

图 13.2 构建回溯的示意图。回溯从最终导致异常的代码行开始，并跟随涉及的操作，直到到达直接抛出异常的代码行。

回溯建立在调用栈之上。它们从最终导致异常的代码行的调用开始，并记录该代码行调用的操作（或调用）。如果该操作没有引发异常，回溯将继续记录下一个操作，直到它们定位到引发异常的代码。图 13.2 显示了回溯的示意图。

### 13.1.2 在控制台中运行代码时的回溯分析

在 13.1.1 节中，我们检查了回溯是如何在幕后生成的。现在我们准备找出构成在控制台中运行代码生成的回溯的元素。

让我们继续查看列表 13.1 中显示的回溯信息。图 13.3 展示了在控制台中运行代码生成的回溯的基本元素。

![CH13_F03_Cui](img/CH13_F03_Cui.png)

图 13.3 突出了在控制台中生成的回溯的关键元素。每一行代表一个不同的操作，如图 13.2 所示。对于每一行，关键元素包括操作的源文件、行号和有问题的代码。最后一行显示了异常。

回溯中的每一行代表一个操作或调用。第一行是导致异常的代码行：task.update_urgency(4)。让我们仔细看看第二行，以检查关键元素。因为我们是在控制台中运行列表 13.1 中的代码，所以涉及操作的来源是 <stdin>，它代表标准输入：控制台。列表 13.1 中的第 10 行（在列表 13.1 中有注释；控制台提交代码时，行号计数不包括空行）是执行 update_urgency 方法时引发异常的行。具体来说，这一行是 self.update_db()，因为它无法工作，因为该类没有 update_db 实例方法；因此，引发了 AttributeError 异常，如最后一行所示。

### 13.1.3 在运行脚本时的回溯分析

在 13.1.2 节中，我们专注于分析在控制台中运行代码创建的回溯。从更一般的角度来看，我们通常通过使用命令行工具将代码作为脚本运行。在本节中，我们将看到回溯中更有趣的内容。

为了保持一致性，将列表 13.1 中的代码保存到一个名为 task_test.py 的脚本文件中。注意代码片段末尾的一个变化：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def _update_db(self):
        # update the record in the database
        print("update the database")

    def update_urgency(self, urgency):
        self.urgency = urgency
        self.update_db()

if __name__ == "__main__":
    task = Task("Laundry", 3)
    task.update_urgency(4)
```

如您所见，我们不再像在 13.1 列表中那样直接创建实例并调用方法，而是现在将相关的代码包含在一个条件语句中，该语句仅在特殊属性 `__name__` 等于 `"__main__"` 时运行。包含此语句是一种最佳实践，它允许您将文件作为脚本和模块运行。当您将文件作为脚本运行时，特殊属性 `__name__` 的值为 `"__main__"`，因此该语句评估为 True 并运行包含的操作。与此同时，当您将文件作为模块导入时，模块的名称是文件名，它不是 `"__main__"`，因此您无法意外地运行包含的代码。在接下来的部分中，我们将在脚本文件中包含 if 语句。

可维护性 在大多数情况下，当您的 Python 文件旨在同时作为脚本和模块执行时，如果您只想让这些操作作为脚本运行，则应将这些操作包含在 if 语句中（if `__name__` == `"__main__"`: # operations）。如果不这样做，当文件作为模块导入时，这些操作将被执行。

您可以在您的命令行工具中运行以下命令（列表 13.2），例如，如果您使用的是 Mac 电脑，则使用 Terminal 应用；如果您使用的是 Windows 电脑，则使用 cmd 工具。请注意，如果您不使用脚本的完整路径，则需要导航到当前目录。

列表 13.2 运行生成跟踪回溯的 Python 脚本

```
$ python3 task_test.py         ❶❷

Traceback (most recent call last):
  File "/full_path/task_test.py", line 17, in <module>
    task.update_urgency(4)
  File "/full_path/task_test.py", line 12, in update_urgency
    self.update_db()
AttributeError: 'Task' object has no attribute 'update_db'. Did you mean: 
➥ '_update_db'?
```

❶ `$` 表示命令行提示符。

❷ 我使用 python3，因为 macOS 默认使用 Python 2 版本。

与在控制台中执行代码生成的跟踪回溯相比，运行脚本生成的跟踪回溯包含更多信息。如列表 13.2 中所示，跟踪回溯还显示了该调用的确切操作。例如，在 `update_urgency` 方法中，代码 `self.update_db()` 引发了 `AttributeError` 异常。在控制台中运行代码和作为脚本文件运行时的跟踪回溯之间的差异，是因为 Python 在这两种运行模式下创建的调用堆栈不同。当代码在控制台中运行时，调用堆栈仅跟踪行，而当脚本执行时，它跟踪具体的操作。

### 13.1.4 聚焦于跟踪回溯中的最后一个调用

我们已经看到了一些由在 Python 控制台运行代码或从命令行执行脚本生成的跟踪回溯。您可能已经注意到了在跟踪回溯中查找问题的位置，本节将正式讨论这个话题。

按照设计，跟踪回溯以从上到下的线性方式显示调用堆栈。也就是说，最后的调用显示在底部，这直接导致了抛出的异常。因此，为了解决问题，我们应该关注最后的调用。在我们使用的例子中，AttributeError 异常告诉我们问题：AttributeError: 'Task' 对象没有属性 'update_db'。当我们以脚本的形式运行文件时生成的跟踪回溯（列表 13.2），错误信息甚至建议：“你是指：'_update_db'？”请注意，这些附加信息可能在早期的 Python 版本中不可用。

逸事：显示“你是指”异常消息是 Python 中的一个新功能。根据你的 Python 版本和使用的 Python 编辑器，你可能看不到它。

这个建议正是我们应该采取的。我们前往更新紧急性方法的定义，如跟踪回溯的最后调用所示（使用行号快速定位代码），并将 update_db 替换为 _update_db。注意使用下划线前缀的差异。在做出这个更改后，我们可以再次运行脚本：

```
$ python3 task_test.py
# output: update the database
```

如预期的那样，我们没有看到 AttributeError 异常。现在脚本运行正常。

### 13.1.5 讨论

在本节中，我通过一个简单的例子来展示跟踪回溯的结构以及如何阅读它来修复我们代码中的简单问题。一般来说，最后的调用与可能需要我们修复的问题相关。然而，当你的项目使用多个依赖项时，你很可能会看到更复杂的跟踪回溯。我敢打赌，你会发现跟踪回溯中的最后调用不是你的代码！当这种情况发生时，你必须通过追踪到更早的调用来向上阅读跟踪回溯，在那里你会找到你编写的代码。这个调用更有可能是你想要解决的问题的根源。

### 13.1.6 挑战

乔是一个初级软件开发人员。作为他工作的一部分，他被分配去调试公司开发的提高工作效率软件的问题。作为他学习经验的一部分，他正在玩跟踪回溯。在列表 13.1 中，跟踪回溯包括两个调用。为了找点乐子，他如何通过添加和使用一些更多的方法来更新 Task 类，从而生成包含两个以上调用的跟踪回溯？

提示：你可以添加一个或两个方法，其中一个包含会引发异常的代码错误。将这些方法用于其他方法中，以创建多个顺序调用。

## 13.2 如何交互式地调试我的程序？

在开发阶段识别错误总是一个好主意，这样你就不必在产品交付后处理客户的投诉。你可能喜欢在每一部分（几乎）完成后都调试程序。但我建议你逐步调试你的应用程序，这样可以最大限度地减少错误的可能性。虽然你可以通过异常检查回溯来解决问题，但这并不总是足够让你仔细检查每个涉及的运算，因为异常会立即崩溃你的应用程序。

另一种重要的调试技术是 *交互式调试器*，它允许你在应用程序运行时实时检查它。在本节中，你将了解内置调试器的关键特性。图 13.4 展示了交互式调试程序的一般方面。我将在本节中介绍这些方面。

![CH13_F04_Cui](img/CH13_F04_Cui.png)

图 13.4 Python 中程序调试的一般方面。对于一个程序，我们在调试的地方添加断点。当执行遇到断点时，它会激活交互式调试器。然后我们可以执行各种调试任务，例如逐行运行代码。

如第六章和第七章所述，我们知道函数对于应用程序至关重要。它们也构成了自定义类（第八章）的大部分内容。编写无错误的函数是任何程序员的重大目标，因此本节使用函数作为示例来展示交互式调试过程。

### 13.2.1 使用断点激活调试器

在大多数情况下，我们不需要花费太多时间就能找到有问题的位置，因为当我们的应用程序由于异常而崩溃时，生成的回溯信息可以告诉我们异常的位置。当我们知道问题位置后，我们可以通过添加 *断点* 来激活调试器，开始我们的干预。

概念 *断点* 是你请求应用程序停止执行以进行调试的点。

作为标准 Python 库的一部分，pdb 模块提供了通过交互式调试器进行调试的基本功能。要激活此调试器，你可以调用其 set_trace 函数：

```
def create_task():
    import pdb; pdb.set_trace()    ❶

create_task()
# output the following lines:
--Return--
> <stdin>(2)create_task()->None
(Pdb)
```

❶ 添加断点

在 create_task 函数中，你导入 pdb 模块并调用 set_trace 来插入断点。（请注意，你本可以将导入语句移到函数外部；将导入语句放在 set_trace 之前只是一个惯例。）当你调用此函数时，你会注意到调试器被激活；你的 Python 控制台提示符从默认的 >>> 变成了 (Pdb)，这表明 Python 已进入调试模式。

虽然你可以通过调用 import pdb; pdb.set_trace() 来激活调试器，但我在这里展示它是为了让你理解这一行代码的含义。你可能已经在一些旧项目中见过这种用法。然而，一种更干净的方法是使用 Python 3.7 中添加的功能。你可以直接调用内置的 breakpoint 函数，如下所示（如果你打开了调试器，你可以通过按 q 来终止它）：

```
def create_task():
    breakpoint()

create_task()
```

从输出中，你应该能看到断点函数通过激活调试器实现了相同的效果；它是一个底层调用 set_trace 的便利函数。值得注意的是，调试模式是交互式的，并且提供了许多选项来帮助你调试函数，正如下一节所讨论的。

### 13.2.2 逐行运行代码

当我们执行一个操作，比如函数调用时，操作通过执行其整个主体瞬间发生。如果成功，我们得到返回值（或隐式地得到 None）。如果失败，我们可能会得到一个异常或我们预料之外的价值。在两种情况下，操作的速度太快，我们无法确切知道函数中发生了什么。如果我们能够逐行运行代码，我们就可以更好地理解操作中的每一步，从而提高我们解决可能出现的错误的机会。在本节中，我将向你展示如何逐行运行代码。同样重要的是，你将看到一些调试器的关键选项。

假设在我们的任务管理应用程序中，我们获得了包含任务信息的文本数据，并且我们想要将此数据转换为 Task 类的实例对象。为了教程的目的，让我们在其中一个函数中添加一个断点，并将代码保存在一个名为 task_debug.py 的脚本文件中，如下所示。虽然你在控制台中提交代码时可以进行调试，但实际项目更像是运行脚本，所以我们将在这里使用脚本进行调试。

列表 13.3 创建包含断点的函数（task_debug.py）

```
from collections import namedtuple
Task = namedtuple("Task", "title urgency")                ❶

def obtain_text_data(want_bad):
    text = "Laundry,3#" if want_bad else "Laundry,3"
    return text

def create_task(inject_bug: bool):
    breakpoint()                                          ❷
    task_text = obtain_text_data(inject_bug)              ❸
    title, urgency_text = task_text.split(",")
    urgency = int(urgency_text)
    task = Task(title, urgency)
    return task

if __name__ == "__main__":
    create_task(inject_bug=False)
```

❶ 创建一个命名元组类

❷ 添加断点

❸ 这是第 10 行。

create_task 函数通过调用 obtain_text_data 并处理文本数据来创建任务。为了让我们能够模拟函数调用失败的情况，我们有一个布尔参数，在需要时引入错误。有了这个设置，我们可以继续调试脚本，而不期望出现错误（inject_bug=False）。启动命令行工具并导航到当前目录，然后运行以下命令来执行脚本：

```
$ python3 task_debug.py
> /full_path/task_debug.py(10)create_task()
-> task_text = obtain_text_data(inject_bug)
(Pdb)
```

你应该能看到我们处于调试模式，提示符为 (Pdb)。数字（10）告诉我们行号，并且当前执行在 create_task 函数中停止。它还显示了将要执行的下一行，即调用 obtain_text_data 函数。

要执行此行，我们可以按 n，代表 *下一个*。你会看到我们完成了当前行的运行，显示了下一行代码：

```
> /full_path/task_debug.py(11)create_task()
-> title, urgency_text = task_text.split(",")
(Pdb)
```

如果我们要执行下一行，可以按 Return 键（在 Mac 上）或 Enter 键（在 Windows 计算机上），这将重复上一个命令：n。执行移动到下一行：

```
> /full_path/task_debug.py(12)create_task()
-> urgency = int(urgency_text)
(Pdb)
```

如您所预期，如果我们继续按 Enter 或 Return 键，整个脚本将无任何问题地完成。但这并不有趣，对吧？让我们看看一些其他调试选项。

有时，您可能想查看其他行以获得函数的更大视图。为此，您可以按 l 键（小写 L），因为 l 代表列表命令：

```
(Pdb) l
  7 
  8     def create_task(inject_bug: bool):
  9         breakpoint()
 10         task_text = obtain_text_data(inject_bug)
 11         title, urgency_text = task_text.split(",")
 12  ->     urgency = int(urgency_text)
 13         task = Task(title, urgency)
 14         return task
 15 
 16     if __name__ == "__main__":
 17         create_task(inject_bug=False)
(Pdb)
```

这种信息以两种方式有帮助：它显示了围绕当前行的所有行，行号清晰标注；并且使用箭头指示当前行。

### 13.2.3 步进到另一个函数

在 13.2.2 节中的调试中，第一行代码调用另一个函数：task_text = obtain_text_data(inject_bug)。您可能会注意到我们立即获得了返回值。尽管这里不是这种情况，被调用的函数可能会出错，我们可能想放大被调用的函数以查看其操作。我们可以通过按 q 键退出当前的调试会话，然后在命令行工具中再次运行脚本：

```
$ python3 task_debug.py
> /full_path/task_debug.py(10)create_task()
-> task_text = obtain_text_data(inject_bug)
(Pdb)
```

而不是按 n 键执行下一行，我们想按 s 键，它代表*步进；*我们要求执行下一个步骤。在这种情况下，下一个步骤是调用 obtain_text_data 函数：

```
(Pdb) s
--Call--
> /full_path/task_debug.py(4)obtain_text_data()
-> def obtain_text_data(want_bad):
```

如您所见，我们放大了函数调用，而不是直接获取其返回值。如果我们继续按 s 或 Return 键，我们将查看整个函数：

```
Pdb) s
> /full_path/task_debug.py(5)obtain_text_data()
-> text = "Laundry,3#" if want_bad else "Laundry,3"
(Pdb) s
> /full_path/task_debug.py(6)obtain_text_data()
-> return text
(Pdb) s
--Return--
> /full_path/task_debug.py(6)obtain_text_data()->'Laundry,3'
-> return text
```

最后一个操作显示了调用函数的返回值：'Laundry,3'。如果我们继续按 s 键，我们将回到原始函数，create_task：

```
(Pdb) s
> /full_path/task_debug.py(11)create_task()
-> title, urgency_text = task_text.split(",")
```

您可能会注意到命令 n（下一个）和 s（步进）很相似，因为这两个命令在大多数情况下都可以执行下一行。区别在于步进允许您进入另一个函数调用，正如您所看到的。图 13.5 显示了 n 和 s 之间的区别。

![CH13_F05_Cui](img/CH13_F05_Cui.png)

图 13.5 调试中 next 和 step 命令的区别。next 命令执行整个行；step 命令试图执行下一行，但在下一个可能的机会停止。在示例中，step 调用另一个函数。

在图 13.5 中，尽管步进命令试图执行下一行，但它会在下一个可能的机会停止。在这种情况下，这个机会是调用 obtain_text_data 函数。

### 13.2.4 检查相关变量

我们可以看到正在执行的内容，但我们还没有采取任何主动措施。有时，函数调用可能无法正常工作，因为它没有正确的参数。即使参数可能是正确的类型，但很可能值是不兼容的，因此我们想要检查函数内部的变量值。在本节中，我们将学习如何在函数中检查变量。我们可以将脚本（task_debug.py）的最后一行更改为 create_task(inject_bug=True)，然后可以从命令行运行脚本：

```
> /full_path/task_debug.py(10)create_task()
-> task_text = obtain_text_data(inject_bug)
(Pdb) n
> /full_path/task_debug.py(11)create_task()
-> title, urgency_text = task_text.split(",")
(Pdb) n
> /full_path/task_debug.py(12)create_task()
-> urgency = int(urgency_text)
```

假设我们知道下一行将引发 AttributeError 异常。我们可以检查相关的变量以查看此异常的潜在原因：

```
(Pdb) p urgency_text
'3#'
```

如前述代码片段所示，我们可以使用命令 p 检索变量的值。如果我们想显示多个变量，我们可以按顺序列出它们，用逗号作为分隔符：

```
(Pdb) p urgency_text, task_text
('3#', 'Laundry,3#')
```

列出我们想要检查的所有变量可能会很繁琐。我们可以利用允许我们在调试器中直接调用函数的功能。在这里，我们可以调用 locals 函数，它显示局部命名空间（第 10.4 节）：

```
(Pdb) locals()
{'inject_bug': True, 'task_text': 'Laundry,3#', 'title': 
➥ 'Laundry', 'urgency_text': '3#'}
```

我们可以观察函数局部作用域中的所有变量，从而全面了解函数的状态。

### 13.2.5 讨论

追踪回溯（第 13.1 节）在您的应用程序停止执行后提供了一个快照，并且导致异常的所有事情都是瞬间发生的。这种静态信息不会给您提供逐个检查每个操作的机会；一切发生得太快了。相比之下，本节中涵盖的调试器是按需的。您决定应用程序何时可以继续执行下一行，这给您时间仔细研究每一行以识别错误的可能原因。更重要的是，调试器是交互式的，您可以选择除了 n、l、s 和 p 之外的其他选项。您可以在官方 Python 网站上了解更多关于交互式调试器的信息：[`docs.python.org/3/library/pdb.html`](https://docs.python.org/3/library/pdb.html)。

### 13.2.6 挑战

戴伦是 Python 的积极学习者，他想知道几乎所有技术的细节。当他学习调试时，他想知道在函数调用期间局部命名空间中发生了什么。对于 13.2.4 中讨论的示例，他不想在运行几行代码后调用 locals 来检索局部作用域中的变量，而是希望在启动调试器后调用 locals。您预计变量列表在函数调用过程中会如何变化？

提示：命名空间是动态的。在执行创建新变量后，它会在命名空间中注册。

## 13.3 我如何自动测试我的函数？

在完成你程序的函数性和通过回溯或交互式调试移除明显的错误之后，你感觉你的应用程序几乎可以交付了。但你还想做一件事：彻底测试你的程序。测试是一个广泛的概念，可以以多种方式体现。当你从你的应用程序中移除任何错误时，你就是在进行测试。当你调用一些函数以确保它们在你的应用程序中按预期工作，你也是在测试。然而，这些例子是手动测试。

虽然在处理较小项目时手动测试是可以接受的，但如果你的项目范围很大，可能会非常累；每次你修改代码，你可能都必须遍历每个相关的功能，以确保它不会因为更改而损坏。正如你可以想象的那样，手动测试可能是一个耗时的因素，会延迟你的进度。幸运的是，你可以为你的应用程序开发自动测试。具体来说，你可以编写测试代码来测试应用程序的代码库。每次你修改代码库时，你都可以运行测试代码，这样可以节省大量时间。在本节中，我将向你展示一些实现自动测试的重要技术，特别关注函数。

可维护性测试是确保你的代码库可维护性的重要工具。第 13.3 节和第 13.4 节仅提供了介绍性信息。如果你的工作分配主要是关于测试，你应该查看有关测试的教育材料，例如 Roy Osherove 的《单元测试的艺术：C#示例》（Manning，2019 年）。

### 13.3.1 理解测试函数的基础

我们知道函数对我们应用程序至关重要。如果我们能确保每个函数都按预期工作，我们的应用程序就会很强大。本节展示了测试函数的关键要素。

让我们从简单的函数开始，当我们有更复杂的函数要测试时，我们可以在其基础上构建。假设我们的任务管理应用程序有一个以下函数，用于从字符串创建一个任务，作为 Task 类的实例对象。我们将该函数保存在 task_func.py 文件中，以便我们可以在测试中使用它，如下所示。

列表 13.4 定义要测试的函数（task_func.py）

```
class Task:                               ❶
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

def create_task(text):
    title, urgency_text = text.split(",")
    urgency = int(urgency_text)
    task = Task(title, urgency)
    return task
```

❶ 创建一个自定义类

对于我们项目中的特定功能（尽管我们可以使用不同的实现细节），我们通常期望对于给定的输入，函数应该返回确定的输出。无论我们如何更改 create_task 的实现细节，例如，我们应该期望以下内容为真：

```
assert create_task("Laundry,3").__dict__ == Task("Laundry", 3).__dict__
```

在这里，我们使用 assert 语句来验证我们函数的确定性。在这种情况下，我们期望这两个实例的字典表示相同。请注意，自定义类的实例默认情况下并不相等，但它们的字典表示可以作为相等性的代理进行比较。从一般的角度来看，这种特定输入产生特定输出的*确定性*是测试函数的基础。图 13.6 阐述了测试函数是如何工作的。

![CH13_F06_Cui](img/CH13_F06_Cui.png)

图 13.6 测试函数的一般过程。在测试函数中，我们使用特定的输入来调用函数，并将产生的输出与预期输出进行比较。

### 13.3.2 为测试函数创建 TestCase 子类

现在我们知道了测试函数的基础，我们就可以利用 unittest 模块（Python 标准库的一部分）来实现自动测试。此模块为我们提供了自动测试程序的重要功能。具体来说，模块的 TestCase 类允许我们测试我们的函数，如下面的列表所示。

列表 13.5 使用 TestCase 测试函数（test_task_func.py）

```
from task_func import Task, create_task         ❶
import unittest                                 ❷

class TestTaskCreation(unittest.TestCase):      ❸
    def test_create_task(self):
        task_text = "Laundry,3"
        created_task = create_task(task_text)   ❹
        self.assertEqual(created_task.__dict__, 
        ➥ Task("Laundry", 3).__dict__)

if __name__ == "__main__":
    unittest.main()
```

❶ 从脚本文件中导入类和函数

❷ 导入模块

❸ 继承 TestCase 类

❹ 调用要测试的函数

注意 如果你在导入类和函数时遇到问题，你可能需要在你的 Python 集成开发环境（IDE）中打开该章节的文件夹。

在列表 13.5 中，我们通过继承 TestCase 类创建了 TestTaskCreation 类。以 Test 开头命名我们的测试类是一种约定。在类的主体中，我们定义了一个实例方法，该方法被指定用于测试 create_task 函数。使用 test_ 前缀命名这个方法很重要，这样当我们运行测试时，Python 就知道应该调用这个方法。图 13.7 展示了测试类与我们要测试的函数之间的关系。

可读性 命名测试类时，以 Test 开头，并跟随着你的类要测试的具体功能。它的方法应该以 test_ 前缀命名，这样 Python 才会在测试期间运行这些方法。

![CH13_F07_Cui](img/CH13_F07_Cui.png)

图 13.7 创建一个测试类来测试一组函数。测试函数应该以 test_ 作为前缀，后跟它要测试的函数名称。类应该以 Test 作为前缀，并且是 TestCase 的子类。

test_create_task 方法使用特定的输入调用待测试的函数(create_task)，并将返回值与预期输出进行比较。比较是通过调用 assertEqual 完成的，该函数断言两个 Task 类的实例在值上相等。如果这个断言为真，我们就有信心我们的函数按预期工作。在最后一行，我们调用 unittest.main()，这将运行 TestTaskCreation 类中定义的所有测试。有了这个设置，我们就准备好在命令行工具中测试我们的函数了：

```
$ python3 test_task_func.py
# output the following lines:
.
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

目前，我们有一个测试用例的单元：test_create_task。但我们可以定义多个测试用例。

概念一个*测试用例*是测试的一个单独单元，它检查在提供特定输入集时产生的特定响应。

假设我们还有一个从字典对象创建 Task 类实例的函数。我们将此函数添加到 task_func.py 文件中，如下所示：

```
def create_task_from_dict(task_data):
    title = task_data["title"]
    urgency = task_data["urgency"]
    task = Task(title, urgency)
    return task
```

这个函数应该是直接的：它从字典对象中检索所需值并创建实例对象。我们可以更新我们的测试类来测试这个函数，如以下列表所示。

列表 13.6 测试多个函数（test_task_func.py）

```
from task_func import Task, create_task, create_task_from_dict
import unittest

class TestTaskCreation(unittest.TestCase):
    def test_create_task(self):
        task_text = "Laundry,3"
        created_task = create_task(task_text)
        self.assertEqual(created_task.__dict__, 
        ➥ Task("Laundry", 3).__dict__)

    def test_create_task_from_dict(self):
        task_data = {"title": "Laundry", "urgency": 3}
        created_task = create_task_from_dict(task_data)
        self.assertEqual(created_task.__dict__, 
        ➥ Task("Laundry", 3).__dict__)

if __name__ == "__main__":
 unittest.main()
```

与 test_create_task 类似，我们定义了一个以 test_ 开头的方法。在这个新增的方法中，我们确保函数能够与我们所使用的特殊情况兼容。我们可以再次运行测试：

```
$ python3 test_task_func.py
# output the following lines:
..
----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK
```

如您所见，我们在测试类中定义了两个方法，因此 Python 为我们运行了两个测试，并且两个都通过了。顺便说一下，您可能注意到第一行中的两个点；点的数量表示运行了测试的数量。

### 13.3.3 设置测试

我们已经看到我们的测试类可以一起测试两个函数。值得注意的是，这两个函数有共同点：它们都创建 Task 类的实例。当我们测试它们时，我们也创建一个 Task 类的实例，以便我们可以进行比较。如果您还记得（第 2.1.4 节），重复是可能需要重构的信号。在本节中，我们设置了测试，这可以提取测试函数中的共同点。

可维护性始终关注可能的重构机会，例如代码重复。重构可以提高代码库的可维护性。

TestClass 有一个 setUp 方法，我们可以重写它。这个方法在运行任何测试之前被调用，因此我们可以利用这个机会执行测试方法共享的操作。（请注意，这些操作取决于我们为测试设置的数据。）请参见下一列表中的示例。

列表 13.7 重写 setUp 方法（test_task_func.py）

```
from task_func import Task, create_task, create_task_from_dict
import unittest

class TestTaskCreation(unittest.TestCase):
    def setUp(self):
        task_to_compare = Task("Laundry", 3)
        self.task_dict = task_to_compare.__dict__

    def test_create_task(self):
        task_text = "Laundry,3"
        created_task = create_task(task_text)
 self.assertEqual(created_task.__dict__, self.task_dict)

    def test_create_task_from_dict(self):
        task_data = {"title": "Laundry", "urgency": 3}
        created_task = create_task_from_dict(task_data)
 self.assertEqual(created_task.__dict__, self.task_dict)

if __name__ == "__main__":
 unittest.main()
```

如列表 13.7 所示，我们通过添加一个属性来更新类。具体来说，我们正在定义 task_dict，它包含我们的测试方法将用于相等性比较的字典对象。在测试方法中，我们可以直接引用实例属性 task_dict；我们不需要为比较创建重复的实例对象。如果我们再次运行测试脚本文件，我们将看到相同的结果。

知识点：你可能已经注意到，unittest 模块中的方法使用小驼峰命名约定（例如 setUp 和 assertEqual），而不是蛇形命名法（例如 set_up 和 assert_equal）。这些方法的命名是为了保留历史原因；它们是从基于 Java 的工具中改编而来的，这些工具使用驼峰命名法。

### 13.3.4 讨论

在测试类的方 法中，我们只使用 assertEqual 来测试期望输出和生成输出之间的相等性。但还有其他方便的方法来断言生成的输出满足期望输出的要求。例如，assertIn(a, b) 检查 a 是否在 b 中，而 assertTrue(a) 检查 a 是否为 True。这些方法使用起来很简单，你应该熟悉它们。你可以在 unittest 模块的官方文档中找到这些方法（[`docs.python.org/3/library/unittest.html`](https://docs.python.org/3/library/unittest.html)）。

### 13.3.5 挑战

亚伦正在为天气预报构建软件，并且他正在学习在他的项目中运行一些单元测试。当他跟随本节内容，其中我们定义了两个函数并使用 TestTaskCreation 类测试它们时，他被要求编写另一个函数及其相应的测试方法。假设该函数从一个元组对象 ("Laundry", 3) 创建 Task 类的实例。你能提供一个解决方案吗？

提示：你可能把这个函数命名为 create_task_from_tuple，在其中你可以使用元组解包（第 4.4 节）来获取标题和紧急程度以进行实例化。

## 13.4 如何自动测试一个类？

尽管函数对我们应用程序至关重要，但自定义类是我们应用程序的基石，因为它们是将必要的数据和功能捆绑成一个连贯实体的数据模型。通常，我们不需要担心测试自定义类的属性，因为这些属性应该以简单的方式定义。因此，测试一个类主要关于测试其方法，正如本节所讨论的。

### 13.4.1 为测试一个类创建 TestCase 子类

方法是函数，它们被称为 *方法* 是因为它们是在类内部定义的。因此，测试一个类的方 法归结为测试这些函数，这在第 13.3 节中得到了广泛的讨论。正如你将在本节中看到的那样，我们仍然会为测试一个类创建一个 TestCase 子类。示例使用类方法，但相同的测试原则也适用于实例和静态方法。

在 13.3 节中，我们处理了两个函数：create_task 和 create_task_from_dict。正如你可能意识到的，我们可以将它们转换为自定义方法。因为这两个方法使用构造函数来创建 Task 类的实例，所以它们是类方法的完美用例，如下一个列表所示。

列表 13.8 创建用于测试的类（task_class.py）

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    @classmethod
    def task_from_text(cls, text_data):
        title, urgency_text = text_data.split(",")
        urgency = int(urgency_text)
        task = cls(title, urgency)
        return task

    @classmethod
    def task_from_dict(cls, task_data):
        title = task_data["title"]
        urgency = task_data["urgency"]
        task = cls(title, urgency)
        return task
```

在列表 13.8 中，Task 类有 task_from_text 和 task_from_dict 类方法，它们分别从 create_task 和 create_task_from_dict 函数转换而来。

提示：类方法使用 cls 作为其第一个参数，它指的是类。参见 8.2 节。

为了测试这个类，我们将创建一个名为 TestTask 的类，它是 TestCase 类的子类，在其中我们定义了两个方法，分别对应两个类方法。将代码保存在下一个列表中，文件名为 test_task_class.py。

列表 13.9 创建用于测试类的类（test_task_class.py）

```
from task_class import Task
import unittest

class TestTask(unittest.TestCase):
    def setUp(self):                           ❶
        task_to_compare = Task("Laundry", 3)
        self.task_dict = task_to_compare.__dict__

    def test_create_task_from_text(self):
        task_text = "Laundry,3"
        created_task = Task.task_from_text(task_text)
        self.assertEqual(created_task.__dict__, self.task_dict)

    def test_create_task_from_dict(self):
        task_data = {"title": "Laundry", "urgency": 3}
        created_task = Task.task_from_dict(task_data)
        self.assertEqual(created_task.__dict__, self.task_dict)

if __name__ == "__main__":
    unittest.main()
```

❶ 设置测试

正如我们在 TestCreationTask 类中所做的那样，我们在 TestTask 类中定义了以 test_ 开头名称的测试方法，这样当我们运行脚本时，所有这些测试方法都会自动运行。观察以下代码片段的效果：

```
$ python3 test_task_class.py
..
----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK
```

如预期，运行了两个测试，并且它们都没有问题。

### 13.4.2 对测试失败的反应

测试的目的是确保我们正在测试的单元按预期工作。正如你可以想象的那样，所有测试的成功从未得到保证。当某些测试失败时，我们需要知道如何对这些失败做出反应。考虑向列表 13.8 中的 Task 类添加以下函数：

```
def formatted_display(self):
    displayed_text = f"{self.title} ({self.urgency})"
    return displayed_text
```

这个实例方法为任务创建一个格式化的显示。为了测试这个实例方法，我们可以在 TestTask 类中添加以下测试方法（列表 13.9）：

```
def test_formatted_display(self):
    task = Task("Laundry", 3)
    displayed_text = task.formatted_display()
    self.assertEqual(displayed_text, "Laundry(3)")
```

正如你可能注意到的，为了模拟测试失败，我在 assertEqual 调用中故意省略了任务标题和紧急程度之间的空格。如果我们运行测试，我们应该期望失败：

```
$ python3 test_task_class.py
..F
======================================================================
FAIL: test_formatted_display (__main__.TestTask)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/full_path/test_task_class.py", line 22, in test_formatted_display
    self.assertEqual(displayed_text, "Laundry(3)")
AssertionError: 'Laundry (3)' != 'Laundry(3)'
- Laundry (3)
?        -
+ Laundry(3)

----------------------------------------------------------------------
Ran 3 tests in 0.001s

FAILED (failures=1)
```

我们没有看到代表三个成功测试的三个点，而是看到了 ..F。F 表示测试失败，失败的详细描述告诉我们测试失败的原因：由于这两个字符串之间的 AssertionError。这个错误消息应该给我们足够的信息来解决该问题。我们可以在字符串 'Laundry(3)' 中添加一个空格，使比较相等。

### 13.4.3 讨论

测试应该是软件开发中的一个基本步骤，以确保产品的质量。在开发过程中，你应该专注于在尽可能小的范围内消除错误。也就是说，每当完成一个功能（即使是微小的功能）时，你应该进行一些手动测试。你不应该想“我现在先进行开发，不做任何手动测试。”在处理问题时，这样做更容易。尽管自动测试可能很强大，但在解决任何出现的问题之前，你可能需要刷新你的记忆。

### 13.4.4 挑战

在我们的测试类中，一个失败的测试不一定是一个 AssertionError。也可能我们的代码本身存在问题。你能更新 formatted\_display 方法，使其抛出异常，并在测试期间查看发生了什么吗？

提示：引发异常的最简单方法是手动进行，例如使用 raise TypeError。

## 摘要

+   跟踪信息提供了显示异常如何被抛出的详细信息。这些详细信息代表了一系列操作或调用。

+   当您尝试从跟踪信息中解决问题时，应该关注跟踪信息中异常被抛出的最后一个调用。

+   为了仔细检查某些代码的执行情况，您可以设置断点，这会激活调试器。pdb 模块专门设计用于交互式调试。

+   使用交互式调试器，您可以逐行移动执行线（使用 n 命令），这样我们就可以知道哪个行是问题的来源。

+   当您想要进入另一个操作，例如调用一个函数时，应该使用 s 命令而不是 n 命令，s 命令会立即执行整行。

+   unittest 模块提供了自动测试的功能。它包含 TestCase 类，您可以通过创建子类来定义自己的测试用例。

+   在创建测试方法时，您应该遵守命名规则。它应该以 test_ 开头，类应该以 Test 开头。

+   测试函数的基础是函数预期操作的确定性。当您提供一些定义好的输入时，函数应该生成输出，没有任何歧义。

+   在大多数情况下，您可以使用 assertEqual 来评估测试结果。您还可以在 TestCase 类中使用其他方法。

+   测试一个类实际上是在测试其方法，您可以将用于测试函数的相同技术应用到测试方法上。
