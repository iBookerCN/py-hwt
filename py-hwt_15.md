# 11 处理文件

本章涵盖

+   文件的读写

+   处理表格数据文件

+   将数据保存为文件

+   管理计算机上的文件

+   访问文件元数据

文件对于任何计算机系统或应用程序都是至关重要的。我们使用文件来存储数据。我们通过使用文件与我们的队友共享数据。当我们从他人那里获取文件时，我们需要打开文件，读取其内容，处理数据，并将一些数据写入另一个文件或追加到同一文件中。这些操作与文件的内容有关。我们的应用程序可以使用数百种不同的 Python 对象，并且某些对象需要进行大量的计算或其他处理步骤，因此能够将这些对象保存为文件是非常理想的。当我们需要再次使用这些对象时，我们可以从文件中加载它们，这可以节省大量的处理时间。

文件在任何计算机系统中无处不在，我们的工作可能包括许多种文件操作，例如将文件移动到目的地、提取特定类型的文件，以及找出我们上周修改过的文件。充分了解以编程方式执行这些操作的知识使我们能够完成我们无法轻松手动完成的任务，并跟踪我们对文件所做的任何更改。在本章中，我们将涵盖与文件相关的重要主题——不仅从内容的角度进行读写，还包括常见的文件操作，如移动和复制文件。

## 11.1 如何使用上下文管理器读取和写入文件？

我们的项目可能涉及各种文件类型，例如表格数据、媒体和纯文本文件。当我们处理这些文件时，第一步是读取它们以处理包含的数据。虽然我们可以使用特殊软件来操作文件，但我们的项目通常需要我们以编程方式处理文件，尤其是在处理大量文件时。为了利用 pandas 等 Python 工具处理表格数据，我们也必须以编程方式读取文件。正如你可以想象的那样，以编程方式处理文件是通用数据处理的基本操作。在本节中，你将学习如何在 Python 中读取和写入文件。由于文本数据是最常见的格式，我们将使用文本文件作为示例。然而，这些一般技术也适用于其他文件格式，例如存储字节数据的二进制文件。

### 11.1.1 打开和关闭文件：上下文管理器

最基本的文件处理操作是打开和关闭文件。在本节中，我们将了解如何以两种方式打开和关闭文件：使用基本方法和使用上下文管理器（我们将在后面讨论）。

假设我们使用文本文件来存储我们的任务管理应用程序的数据。首先，我们可以创建一个名为 tasks.txt 的文本文件，其中包含以下数据：

```
1001,Homework,5
1002,Laundry,3
1003,Grocery,4
```

数据的每一行代表一个任务的信息：ID 号、标题和紧急程度。为了简单起见，我们有三行数据。我们可以使用内置的 open 函数打开此文件：

```
text_file = open("tasks.txt")

print(text_file)
# output: <_io.TextIOWrapper name='tasks.txt' mode='r' encoding='UTF-8'>
```

我们通过使用 print 函数检查 text_file 对象，并获取四条信息：

+   此对象是 _io.TextIOWrapper 类的实例，该类创建了一个提供对文件中底层文本数据的更高级别访问的缓冲文本流。这种对象也被称为 *流* 或 *文件对象**。

+   名称告诉你文件的名称。

+   模式指示文件是如何被读取的。'r' 表示读取模式，在这种模式下，我们只能读取文件。在读取模式下，你不能执行非读取操作，例如将数据写入文件。

+   编码指示文本文件是如何编码的。在大多数情况下，你不需要担心它，因为大多数数据都是使用 UTF-8 编码的（如果你听说过 ASCII 编码，它也具有与 ASCII 编码的向后兼容性），这是 Unicode 系统中最常见的编码形式。

使用创建的文件对象，我们可以读取数据。我们有不同的方式来读取数据（第 11.1.2 节），但最直接的方法是下一列表中显示的 read 方法。

列表 11.1 将数据作为字符串读取

```
text_data = text_file.read()

print(type(text_data))      ❶
# output: <class 'str'>

print(text_data)
# output the following lines:
1001,Homework,5
1002,Laundry,3
1003,Grocery,4
```

❶ 使用类型检查

读取方法将文件中的所有文本数据作为一个字符串读取，我们可以打印出这个字符串以确保它确实与文件中的文本匹配。我们可以对此字符串应用额外的处理步骤，例如将每一行分割以提取底层数据（第 2.3 节）。当我们完成处理时，我们可以使用 close 方法关闭文件。关闭文件后，我们可以通过访问 closed 属性来验证状态，它应该是 True：

```
text_file.close()

assert text_file.closed
```

当你完成文件操作后，你应该始终关闭文件。因为文件是计算机中的共享资源，如果你忘记关闭它们，你使用文件对象所做的任何更改可能会在实际文件中丢失。关闭文件后，所有对文件的更新都将保存，当其他进程访问文件时，它们将获得最新的数据。

为了防止我们因忘记关闭文件而丢失数据，我们可以使用 *上下文管理* 技术：with 语句，这是 Python 读取文件的方式，如下一列表所示。

列表 11.2 使用 with 打开文件

```
with open("tasks.txt") as file:     ❶
    print(f"file object: {file}")
    data = file.read()
    print(data)

# output the following lines:
file object: <_io.TextIOWrapper name='tasks.txt' mode='r' encoding='UTF-8'>
1001,Homework,5
1002,Laundry,3
1003,Grocery,4
```

❶ 使用 with 语句

使用 with 语句的语法是 with open("filepath") as file，这是头部，它创建文件对象并将其分配给变量 file。然后我们创建缩进来表示定义适用操作的主体。正如你在列表 11.2 中看到的，我们获得了与列表 11.1 相同的输出。使用 with 语句的最大优点是我们不再需要显式关闭文件。当 with 语句完成后，文件会自动关闭：

```
assert file.closed
```

文件自动关闭是由于使用了 with 语句，这被称为上下文管理技术。上下文管理器在 with 语句的头部建立与适用资源对象的连接，在主体中，你操作这个对象。当你完成主体并退出 with 语句时，上下文管理器会自动关闭与资源的连接。对于一个文件，管理器会释放文件对象。图 11.1 展示了上下文管理器是如何工作的，使用文件对象作为具体示例。

![CH11_F01_Cui](img/CH11_F01_Cui.png)

图 11.1 以文件管理为例的上下文管理器流程。with 语句由头部和主体组成。头部连接资源，主体使用资源。当你退出 with 语句时，上下文管理器会释放资源。

### 11.1.2 以不同方式从文件中读取数据

列表 11.1 显示了 read 方法，它获取整个文本数据。当文本文件很大时，加载所有数据可能需要相当长的时间，有时，计算机可能没有足够的内存来存储这么多数据。因此，我们必须根据具体用例使用其他方式来读取数据，正如我们将在本节中讨论的那样。

将行作为生成器读取

在 7.4 节中，你学习了生成器，它们是内存高效的数据提供者，因为它们在请求时逐个产生项目。文件对象代表数据流，我们可以将文件对象当作生成器使用，一次产生一行数据。

最常见的将文件作为生成器处理的方式是使用 for 循环逐行读取，这样我们就可以处理每一行数据，如下一个列表所示。为了给文件读取增添一些趣味，我包括了一些代码，将每一行转换为 Task 类的实例。

列表 11.3 以生成器读取文件

```
from collections import namedtuple

Task = namedtuple("Task", "task_id title urgency")           ❶

with open("tasks.txt") as file:
    for line in file:
        stripped_line = line.strip()                         ❷
        task_id, title, urgency = stripped_line.split(",")   ❸
        task = Task(task_id, title, urgency)
        print(f"{stripped_line}: {task}")

# output the following lines:
1001,Homework,5: Task(task_id='1001', title='Homework', urgency='5')
1002,Laundry,3: Task(task_id='1002', title='Laundry', urgency='3')
1003,Grocery,4: Task(task_id='1003', title='Grocery', urgency='4')
```

❶ 创建一个命名元组类

❷ 移除尾随的换行符

❸ 使用逗号分割字符串

如你所见，我们在 for 循环中将文件用作迭代器，它产生每一行。请注意，每一行都结束于一个“不可见”的换行符，你应该使用 strip 来移除它。我们使用 split 元素来创建 Task 类的实例。

问题：如果你不删除换行符会发生什么？

将行读取以形成列表

如果文件数据不是太多，我们可以使用 readlines 方法读取行以形成一个列表对象。因为列表对象是可变的，这将更容易更改数据并保存以供其他用途。

假设我们想要从文本文件 tasks.txt 中提取所有数据作为一个列表对象，并且我们想要给每一行添加行号。这是期望的输出：

```
desired_output = [
    '#1: 1001,Homework,5', 
    '#2: 1002,Laundry,3', 
    '#3: 1003,Grocery,4'
]
```

因为预期的输出是一个列表对象，我们可以利用 readlines 创建一个列表对象，这使我们能够由于其可变性来操作数据，如下一个列表所示。

列表 11.4 以列表形式读取行

```
with open("tasks.txt") as file:
    lines = file.readlines()
    updated_lines = [f"#{row}: {line.strip()}" for row, line 
    ➥ in enumerate(lines, start=1)]                            ❶

assert desired_output == updated_lines
```

❶ enumerate 创建一个计数器。

我们使用 enumerate 函数（第 5.3.1 节）为迭代创建一个计数器，除了项目之外。使用列表推导（第 5.2.1 节），我们创建了一个列表对象 updated_lines，它与期望的列表对象 desired_output 相匹配。

读取单行

在更罕见的情况下，我们可能只想读取单行。例如，我们可能只想读取文件的标题以找到 CSV 文件的列。（有关处理 CSV 文件的更多信息，请参阅第 11.2 节。）虽然我们可以读取所有行并检索第一项，但读取这么多数据可能会很耗时。相反，我们可以使用 readline 方法读取单行文本，这比读取所有行要节省时间。

值得注意的是，我们可以多次使用 readline。文件对象跟踪每次读取结束的位置（就像生成器一样，文件对象知道项目在顺序中的位置），下一次我们调用 readline 时，它将从上次离开的地方继续读取，如下面的列表所示。

列表 11.5 读取单行

```
with open("tasks.txt") as file:
    print(file.readline())
    print(file.readline())
    print(file.readline(5))
    print(file.readline(8))
    print(file.readline())

# output the following lines:
1001,Homework,5               ❶

1002,Laundry,3

1003,
Grocery,
4
```

❶ 由于换行符而打印以下空行

在列表 11.5 中注意以下三点：

+   readline 可选地接受一个大小参数，该参数读取该行中的字符数。例如，file.readline(5)读取 1003，而 file.readline(8)读取 Grocery,.

+   通过多次调用 readline 来获取单独的行。

+   行以换行符结束。当我们调用 readline 时，它会读取整行，包括换行符；因此，在打印消息中会有空行。

注意：与 readline 类似，read 和 readlines 都可以接受大小参数，该参数指定从文件中读取多少个字符。

### 11.1.3 以不同方式将数据写入文件

我们从文件中读取数据以处理存储的数据。当我们完成编辑或从另一个来源准备数据后，我们需要将数据写入文件以进行长期保存。本节以写入数据的使用场景为例进行描述。

将字符串数据写入新文件

在许多情况下，我们的数据已经准备好，并希望将其保存到新文件中。假设我们有以下数据：

```
data = """1001,Homework,5
1002,Laundry,3
1003,Grocery,4"""
```

要将此数据写入新文件，我们可以通过使用 with 语句创建一个文件对象。我们不是提前创建一个空文件，而是使用带有新文件路径的 open 函数，如以下列表所示，在指定路径创建新文件。

列表 11.6 写入新文件

```
with open("tasks_new.txt", "w") as file:    ❶
    print("File:", file)
    result = file.write(data)
    print("Writing result:", result)

# output the following lines:
File: <_io.TextIOWrapper name='tasks_new.txt' mode='w' encoding='UTF-8'>
Writing result: 45
```

❶ 指定写入模式

在 open 函数中，除了文件路径外，我们指定该文件对象的模式为"w"，这意味着它是写入模式，而不是默认的读取模式。从打印消息中我们可以看到文件对象确实具有'w'模式。要将字符串数据写入新文件，我们调用 write 方法。调用此方法返回已写入的字符数——在我们的例子中是 45。

对于写入操作，需要为文件对象指定"w"模式。如果你使用默认的读取模式打开文件，你将无法写入任何数据，如下例所示：

```
with open("tasks_new.txt") as file:    ❶
    print("File:", file)
    result = file.write(data)
    print("Writing result:", result)

# ERROR: io.UnsupportedOperation: not writable
```

❶ 默认是读取模式。

写入新文件中的行列表

我们已经看到，我们可以以行的形式将数据作为列表对象从文件中读取。不出所料，我们也可以将行列表写入文件。涉及的方法是 writelines。正如你在写入字符串数据时所做的，你需要以写入模式打开一个文件，如下一列表所示。

列表 11.7 向文件写入列表

```
list_data = [
    '1001,Homework,5', 
    '1002,Laundry,3', 
    '1003,Grocery,4'
]

with open("tasks_list_write.txt", "w") as file:
    file.writelines(list_data)                   ❶
```

❶ writelines 返回 None。

如果你打开 tasks_list_write.txt 文件，你会注意到数据可能看起来不正确：

```
with open("tasks_list_write.txt") as file:
    print(file.read())

# output: 1001,Homework,51002,Laundry,31003,Grocery,4
```

这种行为是预期的。writelines 按顺序写入数据，数据中的任何项都没有换行符，你不应该期望文件有多个行。因此，如果你想创建一个包含多行的文件，你需要给你的数据添加换行符，我将把这个任务留作挑战（第 11.1.5 节）。

到目前为止，我们已经看到了如何通过使用各种方法，包括 read、write、readline、readlines 和 writelines，以不同的方式读取和写入数据。为了帮助区分它们，图 11.2 展示了这些操作。

![CH11_F02_Cui](img/CH11_F02_Cui.png)

图 11.2 文件的关键读取和写入函数。当你有数据时，你可以使用 write 和 writelines 将数据写入文件。当你读取文件时，你可以通过调用 read、readline 和 readlines 来获取文本数据。这些函数有不同的用法。

如你可能注意到的（或者好奇的），读取和写入之间的操作几乎是对称的；唯一的例外是左侧没有 writeline。然而，不需要它。当你想要写入一行时，使用 write 方法。

将字符串数据追加到现有文件中

当你有新数据时，你想要将数据追加到现有文件中。假设你创建了一个新任务，其数据如下：

```
new_task = "1004,Museum,3"
```

你想要将此数据写入 tasks.txt 文件的末尾。而不是启用写入模式，你应该使用追加模式，如下一列表所示。

列表 11.8 向现有文件追加数据

```
with open("tasks.txt", "a") as file:
    file.write(f"\n{new_task}")      ❶
```

❶ 添加换行符

在 open 函数中指定"a"以追加模式打开文件；write 方法将数据添加到文件末尾。需要注意的是，new_task 前面有一个换行符（\n），这样你就可以将数据作为新行添加，而不是添加到文件的最后一行。

追加模式的底层机制是，当我们读取或写入时，我们使用光标来确定操作的位置。我已经提到，文件对象代表数据流，光标设置流中的位置。表 11.1 提供了有关模式和它们的光标位置的更多信息。

表 11.1 文件模式

| 模式¹ | read | write | create | truncate | 光标位置 |
| --- | --- | --- | --- | --- | --- |
| 模式¹ | read | write | create | truncate | 光标位置 |
| w |  | * | * | * | 开始 |
| a |  | * | * |  | 结束 |
| r+ | * | * |  |  | 开始 |
| w+ | * | * | * | * | 开始 |
| a+ | * | * | * |  | 结束 |
| x |  |  | * |  | 开始 |

(¹读取：读取数据；写入：写入新数据；创建：创建新文件；截断：调整文件大小；光标位置：操作开始时。)

当我们为文件设置模式"a"时，光标位于文件末尾，因此新添加的文本被附加到末尾。对于最常用的"r"和"w"模式，光标位于开始处，因此相应的读取和写入操作从开始处开始。

### 11.1.4 讨论

在读写文件时使用 with 语句是 Python 的方式。with 语句设计得更多的是用于上下文管理，而不是用于处理文件。更广泛地说，当我们处理共享资源，如数据库连接时，我们会使用上下文管理器。正如第 14.3 节所讨论的，当你与 SQLite 数据库一起工作时，你可以通过上下文管理下的连接执行数据库操作，如下所示：

```
import sqlite3

with con = sqlite3.connect("database.sqlite"):
    # do your operations here
    pass
```

### 11.1.5 挑战

在 Leo 作为电气工程师的日常工作中，他经常需要使用 Python 将数据写入文件。有一天，他尝试将列表对象写入一个新文件，就像我们在列表 11.7 中所做的那样。但他发现文件只有一行，而不是多行，每行代表列表对象的一个项。他如何更改列表对象，以便文件有多个行？

提示：你可以将换行符添加到每个项目。

## 11.2 我如何处理表格数据文件？

许多人使用 Microsoft Excel 来处理数据文件，这些数据被称为*电子表格*。更普遍地，电子表格被称为*表格数据*，它包括行和列。公司的销售数据可以保存为表格数据。学校可以记录考试成绩为表格数据。研究项目收集的数据可以存储为表格数据。正如你所看到的，表格数据具有通用性，因此处理表格数据是数据处理的基本技能。从一般的角度来看，你可以将表格数据转换为 CSV（逗号分隔值）文件，以促进不同系统之间的数据交换。本节重点介绍处理 CSV 文件——表格数据文件的代表性格式。

### 11.2.1 使用 csv reader 读取 CSV 文件

像往常一样，我们通过读取数据开始我们的数据处理工作。对于前端应用，我们需要在显示数据之前读取数据。假设我们的任务管理应用使用 CSV 文件来存储任务相关数据：文件 tasks.txt（第 11.1 节）。为了在我们的应用中显示这些任务，我们需要知道如何读取 CSV 文件，正如我们将在本节中讨论的。

虽然我在 11.1 节中没有指定，但 tasks.txt 文件是一个 CSV 文件。因此，我们已经学会了如何读取 CSV 文件。但是，我们必须自己拆分字符串来获取存储的数据，这在处理 CSV 文件时是一个常见的操作。不出所料，Python 的标准库为此提供了一个内置的解决方案：csv 模块，它允许我们直接使用 csv_reader 读取数据，如下面的列表所示。

列表 11.9 使用 csv 模块读取 CSV 文件

```
import csv                       ❶

with open("tasks.txt", newline="") as file:
    csv_reader = csv.reader(file)
    for row in csv_reader:
        print(row)

# output the following lines:    ❷
['1001', 'Homework', '5']
['1002', 'Laundry', '3']
['1003', 'Grocery', '4']
```

❶ 导入模块

❷ 如果你在 11.1 节中添加数据，你可能会看到另一行。

事实小贴士：官方 Python 文档建议将换行符指定为 ""，以确保跨平台一致性。更多信息请参阅 [`docs.python.org/3/library/csv.html`](https://docs.python.org/3/library/csv.html)。

如列表 11.9 所示，我们通过调用带有文件对象的 reader 函数来创建 csv_reader。创建的 csv_reader 是一个迭代器，因此我们可以使用 for 循环遍历读取器。每个项目是一个由逗号分隔的值组成的列表对象——这与我们在列表 11.5 中获得的结果相同。但我们并没有重新发明轮子；我们使用了内置的 csv 模块！

提示：不要重新发明轮子。始终使用可用的解决方案，尤其是标准库提供的解决方案。

值得注意的是，我们知道列表构造函数可以接受一个可迭代对象来创建一个列表对象。因此，我们可以调用列表构造函数来检索所有行作为列表对象：

```
with open("tasks.txt", newline="") as file:
    csv_reader = csv.reader(file)
    tasks_rows = list(csv_reader)
    print(tasks_rows)

# output the following line:
[['1001', 'Homework', '5'], ['1002', 'Laundry', '3'], 
➥ ['1003', 'Grocery', '4']]
```

### 11.2.2 读取带有标题的 CSV 文件

在 tasks.txt 文件中，我们只有三个数据字段：ID 编号、标题和紧急程度。当你的文件有很多字段时，很难知道哪个字段保存了什么数据。因此，为了防止任何歧义，许多 CSV 文件使用标题来标记每个字段。在本节中，你将学习如何使用带有标题的 CSV 文件。假设我们向 tasks.txt 文件添加字段名，该文件包含以下数据：

```
task_id,title,urgency
1001,Homework,5
1002,Laundry,3
1003,Grocery,4
```

如你所见，第一行定义了映射到后续行中每个值的三个字段。当你有一个带有标题的 CSV 文件时，最佳做法是将每一行读取为字典对象，其中标题的字段名成为键，如下面的列表所示。

列表 11.10 使用 csv_reader 读取带有标题的 CSV 文件

```
with open("tasks.txt", newline="") as file:
    csv_reader = csv.reader(file)
    fields = next(csv_reader)                ❶
    print("Field:", fields)
    for row in csv_reader:
        task_dict = dict(zip(fields, row))   ❷
        print(task_dict)

# output the following lines:
Field: ['task_id', 'title', 'urgency']
{'task_id': '1001', 'title': 'Homework', 'urgency': '5'}
{'task_id': '1002', 'title': 'Laundry', 'urgency': '3'}
{'task_id': '1003', 'title': 'Grocery', 'urgency': '4'}
```

❶ 获取下一个项目

❷ 创建一个字典对象

作为对之前介绍的一些技术的复习，以下是列表 11.10 的要点：

+   因为 csv_reader 是一个迭代器（第 5.1 节），我们可以调用 next 函数来获取第一行数据。

+   当我们消费迭代器的第一个项目时，迭代会继续到第二个项目。在 for 循环中，csv_reader 从第二行开始产生项目。

+   字典构造函数接受一个可迭代对象，其中每个元素有两个项目。我们使用 zip 函数通过连接字段和行来创建一个 zip 对象。输出显示我们获得了三个与 CSV 文件中的数据相对应的字典对象。

如你所注意到的，单独读取第一行并构建所需数据并不直观。但是，带标题的 CSV 文件如此常见，必须存在一个更简单的解决方案。确实，csv 模块提供了一个额外的 reader——DictReader，它专门针对这个需求，如下所示。

列表 11.11 使用 DictReader 读取带标题的 CSV 文件

```
with open("tasks.txt", newline="") as file:
    csv_reader = csv.DictReader(file)
    for row in csv_reader:
        print(row)

# output the following lines:
{'task_id': '1001', 'title': 'Homework', 'urgency': '5'}
{'task_id': '1002', 'title': 'Laundry', 'urgency': '3'}
{'task_id': '1003', 'title': 'Grocery', 'urgency': '4'}
```

而不是调用 reader 函数，我们调用 DictReader 构造函数来创建一个 DictReader 对象，该对象以第一行作为键。正如你所看到的，列表 11.11 中的解决方案比列表 11.10 中的解决方案要简洁得多，这突出了如果你使用正确的技术，Python 代码的简洁性。作为学习过程中的一个旁注，如果你在日常工作中遇到常见问题，那么 Python 可能已经有了针对这些问题的解决方案，你只需要找到它们！根据我的经验，你可以在 Google 上用“Python + 你手头的任务”这个短语开始搜索。例如，如果你想用 Python 读取 PDF 文件，你可以搜索“Python read pdf files”。通常，搜索结果的前几页应该足以你找到潜在解决方案。

问题：由于 csv_reader 是一个迭代器，你如何检索所有数据作为一个由这些字典对象组成的列表？

### 11.2.3 向 CSV 文件写入数据

在我们处理完数据后，是时候将数据保存回 CSV 文件了。reader 和 DictReader 有对应的 writer：writer 和 DictWriter。正如你所想象的，writer 写入一个列表对象，而 DictWriter 写入一个字典对象。本节将展示如何进行。因为 writer 很简单，所以本节很短。

假设我们想要将行 1004,Museum,3 添加到 CSV 文件中。使用 writer，我们需要将这个字符串转换为列表对象：

```
new_task = "1004,Museum,3"

with open("tasks.txt", "a", newline="") as file:
    file.write("\n")
    csv_writer = csv.writer(file)
    csv_writer.writerow(new_task.split(","))     ❶
```

❶ 使用 split 创建一个用于写入的列表

就像向常规文本文件写入数据一样，如果我们知道数据的最后一行不以换行符结束，我们应该添加一个换行符：file.write("\n")。

提示：文件模式应该是“a”——追加模式。如果你使用“w”，所有现有数据将被删除。

有时，数据以字典对象的形式进行处理。假设我们想要将以下数据保存到一个新的 CSV 文件中：

```
tasks = [
    {'task_id': '1001', 'title': 'Homework', 'urgency': '5'},
    {'task_id': '1002', 'title': 'Laundry', 'urgency': '3'},
    {'task_id': '1003', 'title': 'Grocery', 'urgency': '4'}
]
```

数据是一个由多个字典对象组成的列表。在这种情况下，我们应该使用 DictWriter，如下所示。

列表 11.12 使用 DictWriter 向 CSV 写入数据

```
fields = ['task_id', 'title', 'urgency']

with open("tasks_dict.txt", "w", newline="") as file:
    csv_writer = csv.DictWriter(file, fieldnames=fields)
    csv_writer.writeheader()       ❶
    csv_writer.writerows(tasks)    ❷
```

❶ 写入标题

❷ 写入多行

列表 11.12 中有三件事值得注意：

+   当我们创建 DictWriter 的实例时，我们需要通过设置 fieldnames 参数来指定字段名。

+   我们调用 writeheader 方法来写入标题。

+   因为我们有一个列表对象作为 dict 对象，我们可以通过调用 writerows 方法来写入整个数据集，而不是调用 writerow 方法，后者只写入一行。

到目前为止，我已经介绍了如何使用 CSV 文件读取和写入数据。你可能已经意识到，读取和写入数据涉及对称操作：读取器与写入器，以及 DictReader 与 DictWriter。图 11.3 提供了这些操作的视觉总结。如果你使用列表，你应该选择读取器和写入器。如果你使用字典，你应该选择 DictReader 和 DictWriter。另一个需要考虑的因素是 CSV 文件是否使用标题；如果使用，DictReader 和 DictWriter 的操作会更简单。

![CH11_F03_Cui](img/CH11_F03_Cui.png)

图 11.3 展示了使用 csv 模块的读取和写入操作。读取操作涉及读取器和 DictReader，前者将每一行读取为列表，后者将每一行读取为字典。写入操作涉及写入器和 DictWriter，前者将列表写入一行，后者将字典写入一行。

### 11.2.4 讨论

表格数据可以转换为 CSV 格式。使用内置的 csv 模块，我们可以方便地处理 CSV 数据，包括读取和写入数据。我们需要熟悉这些双向操作。值得注意的是，如果我们需要对 CSV 数据进行数值运算，我们需要探索第三方库，如 pandas，以获取高级处理功能。这些包可以通过简单的函数调用读取 CSV 文件。例如，我们可以调用 pandas.read_csv("filepath.csv")来从 CSV 文件创建一个 DataFrame（表格数据模型），这样我们就可以使用这个 DataFrame 进行各种操作。

### 11.2.5 挑战

利奥使用 CSV 文件存储他电气工程工作中的一些实验结果。在一个项目中，他使用 DictWriter 调用 writerows 方法来写入一个由多个 dict 对象组成的列表对象，如列表 11.12 所示。他如何使用这个方法与常规 CSV 写入器一起写入多个列表对象？

提示：你需要将你的数据组织成一个列表对象，其中每个项目代表一行数据：

```
tasks = [
    ['1001', 'Homework', '5'],
    ['1002', 'Laundry', '3'],
    ['1003', 'Grocery', '4']
]
```

## 11.3 如何使用序列化将数据保存为文件？

在我们程序的执行过程中，我们的代码会生成数百个对象。当数据科学家准备数据时，他们会执行多个处理步骤并创建大量数据。一些数据很大——几百兆字节甚至几吉字节——重新运行代码生成数据可能需要很长时间。将数据永久存储在计算机上的文件形式会更好。

在 11.2 节中，我们学习了如何将表格数据写入文件。但我们的数据可以以其他形式存在，例如 dict、list、tuple，以及类和函数。因此，我们应该有一个更通用的机制来保存数据。在本节中，你将了解序列化，它允许我们保存各种形式的 Python 数据。

### 11.3.1 使用序列化对象进行数据保存

术语 *pickle* 和 *pickling* 来自于使用醋、盐水或类似溶液保存食物的过程。在 Python 中，*pickling* 指的是将对象转换为二进制格式以进行数据保存的过程。当正常程序停止时，数据可能会丢失，这可能是我们不希望的。有些数据需要处理过多的时间，我们希望保存数据以便以后方便地检索。在本节中，我们将了解如何使用内置的 pickle 模块来保存数据。

概念 *Pickling* 是从现有对象创建二进制格式以进行数据保存的过程。

我们可以在 Python 中几乎保存任何对象。假设我们使用不同的数据形式在我们的任务管理应用程序中存储任务信息。让我们看看我们如何可以 pickling 这些对象：

```
import pickle      ❶

task_tuple = (1001, "Homework", 5)
task_dict = {'task_id': '1002', 'title': 'Laundry', 'urgency': 3}

with open("task_tuple_saved.pickle", "wb") as file:
    pickle.dump(task_tuple, file)

with open("task_dict_saved.pickle", "wb") as file:
    pickle.dump(task_dict, file)
```

❶ 导入模块

在这个代码片段中，我们创建了一个元组和一个字典对象以进行 pickling。我想强调两个关键点。

+   *dump 函数* *将数据保存到文件中*。当我们与文件一起工作时，我们使用 open 函数创建一个文件对象，以便我们与相关文件建立连接。

+   *当我们打开文件时，我们应该使用* "wb" *模式*。这种模式意味着我们正在进行写入操作，并且文件应该是二进制格式。相比之下，当我们处理文本文件时，我们不需要担心指定模式，因为我们使用默认模式："t" 代表 "text"。

运行代码后，你的当前目录中有两个新文件：task_tuple_saved .pickle 和 task_dict_saved.pickle。如果你想要用文本编辑器打开它们，你将看不到任何有意义的内容。同样，当你尝试用文本编辑器打开一个图片时，你会看到一些可读内容与无意义的文本混合，这是因为二进制格式。你如何使用 pickle 文件中保存的数据？下一节将解释。

### 11.3.2 通过 unpickling 恢复数据

我们通过一个称为 pickling 的过程将对象保存为文件以进行保存。稍后，当我们再次需要数据时，我们从 pickle 文件中检索数据——与 pickling 相反的过程，称为 *unpickling*。在本节中，你将学习如何通过 unpickling 来恢复数据。

当我们讨论 JavaScript 对象表示法 (JSON) 数据序列化（第 9.3 节）时，我们使用了 dump 来创建 JSON 文件，它与 pickling 的 dump 函数具有相同的调用签名。当我们读取 JSON 文件时，我们使用了 load 函数。正如你所期望的，unpickling 也使用 load：

```
with open("task_tuple_saved.pickle", "rb") as file:
    task_tuple_loaded = pickle.load(file)

with open("task_dict_saved.pickle", "rb") as file:
    task_dict_loaded = pickle.load(file)
```

Unpickling 需要我们以读取模式打开文件。记住，pickle 文件是二进制的，因此我们需要使用 "rb" 作为打开模式。与返回 None 的 dump 函数不同，我们期望通过在文件对象上调用 load 函数来获取数据。因此，我们将返回值赋给一个变量。

为了检查数据保存的保真度，我们可以将 unpickled 数据与原始对象进行比较。恢复的对象与原始对象相等。这种保真度很重要，因为我们确信在 pickling 后可以重新创建原始数据：

```
assert task_tuple == task_tuple_loaded
assert task_dict == task_dict_loaded
```

我们是否也可以序列化自定义类的实例对象？答案是肯定的。考虑以下示例：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

task = Task("Laundry", 3)

with open("task_class_saved.pickle", "wb") as file:
    pickle.dump(task, file)

with open("task_class_saved.pickle", "rb") as file:
    task_class_loaded = pickle.load(file)

assert task.__dict__ == task_class_loaded.__dict__
assert task is not task_class_loaded
```

在此代码片段中，我们序列化和反序列化 Task 类的实例对象，原始对象和序列化/反序列化对象具有相同的属性，这通过它们字典表示形式的比较得到揭示。值得注意的是，它们不是同一个对象，如通过身份比较（is not）所示。

虽然我们可以序列化自定义类的实例，但我们应特别注意它们。原因是对于内置类，当你反序列化这些对象时，Python 知道如何反序列化它们，因为它们的类型是已知的。相比之下，如果你在反序列化时没有定义它们，Python 可能不知道你的自定义类。也就是说，如果你反序列化一个实例对象（在我们的例子中，是 Task 类的实例），当命名空间中没有 Task 类时，你会遇到错误。考虑以下示例：

```
del Task     ❶

with open("task_class_saved.pickle", "rb") as file:
    task_class_loaded = pickle.load(file)

# ERROR: AttributeError: Can't get attribute 'Task' on <module '__main__' 
➥ (built-in)>
```

❶ 从全局命名空间中删除 Task

为了模拟在实例的类未定义时反序列化实例的情况，我们通过运行 del Task 来从全局命名空间中删除 Task 类。之后，我们无法获取自定义实例，因为它找不到 Task 类来进行实例化。

可维护性 当你反序列化自定义类的实例时，请确保你在相应的命名空间中已定义了该类。

当你学习关于 JSON 数据转换时，你了解到 dump 和 load 用于操作 JSON 文件，而 dumps 和 loads 用于处理 JSON 字符串。序列化有对应的同名函数：dump 和 load 用于 pickle 文件，而 dumps 和 loads 用于二进制形式的 pickle 字符串（称为字节；参见列表 11.13），如图 11.4 所示。

![CH11_F04_Cui](img/CH11_F04_Cui.png)

图 11.4 以字符串和文件形式展示的序列化和反序列化。在序列化中，你调用 dumps 来创建二进制字符串，调用 dump 来创建二进制文件。在反序列化中，你调用 loads 从二进制字符串创建对象，调用 load 从二进制文件创建对象。

之前示例主要关注 pickle 文件，你将在下一节看到一些与 pickle 相关的二进制字符串的示例。

### 11.3.3 序列化的利弊权衡

我们已经看到了序列化和反序列化在数据保存方面的作用。了解序列化的优缺点很重要。本节回顾了序列化最重要的方面，这将帮助我们确定序列化是否是我们项目中数据保存的正确选择。

与大多数对象兼容

作为另一种常见的存储和数据交换机制，JSON 与内置数据类型兼容，但除非我们提供特定的 JSON 序列化指令，例如通过在调用 dump 或 dumps 时设置默认参数（第 9.3 节），否则它不适用于自定义类。此外，JSON 无法原生处理所有对象，例如函数。相比之下，序列化与许多更多类型的对象直接兼容。为了了解序列化的灵活性，请观察下一个列表中保存简单函数的示例。

列表 11.13 序列化函数到字节

```
def doubler(x):
    return x * 2

doubler_pickle = pickle.dumps(doubler)
print(doubler_pickle)

# output: b'\x80\x04\x95\x18\x00\x00\x00\x00\x00\x00\x00\x8c\x08
➥ __main__\x94\x8c\x07doubler\x94\x93\x94.'
```

如此代码所示，我们将函数 doubler 序列化为字节数据，它看起来像字符串，但以 b 开头表示它是一个字节对象。我们可以反序列化这个字节对象来重建函数，它应该与 doubler 执行相同的任务：

```
doubler_loaded = pickle.loads(doubler_pickle)

assert doubler_loaded(5) == doubler(5)
```

我们已经看到，序列化与自定义类兼容，无需任何特定指令（参见列表 11.14），这与需要特殊指令进行编码实例的 JSON 序列化不同（第 9.3 节）。但是，序列化并不是与 Python 中的每个对象都兼容。例如，我们不能序列化一个模块：

```
import os

os_dumped = pickle.dumps(os)

# ERROR: TypeError: cannot pickle 'module' object 
```

此外，我们也不能将文件对象和数据库连接进行序列化，因为它们以动态方式使用资源，而序列化无法处理这种动态性。除了这些限制，序列化与大多数类型的对象兼容，作为一种灵活的数据保存机制。

数据安全

当我们处理任何数据时，我们可能首先没有考虑到的因素是数据安全。当我们获取文件时，我们应该考虑它们是否安全。同样的原则也适用于序列化文件；我们应该对序列化数据的安全性保持谨慎。

由于序列化允许我们保存几乎任何对象，黑客有机会在对象中嵌入恶意代码。在第 11.3.1 节和 11.3.2 节中，我们已经看到了序列化如何与内置数据类型（如元组和字典）一起工作。对于这些内置数据类型，你无法做太多。然而，如果有人创建了一个自定义类，他们可以定义自定义行为，这些行为可以黑客化序列化系统。考虑以下示例：

```
import os

class MaliciousTask:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def __reduce__(self):
        print("__reduce__ is called")
        return os.system, ('touch hacking.txt',)    ❶
```

❶ 创建一个单元素元组

在这个代码片段中，有人定义了一个名为 MaliciousTask 的类。这个类实现了与序列化过程相关的特殊方法 __reduce__。如果运行返回值，会在你的计算机上创建 hacking.txt 文件。这个文件是空的，但它可以被编程包含会损害你的计算机系统的恶意代码！

如果你没有注意到这个恶意源代码，并试图反序列化这个类的实例，你的计算机可能会因为调用 __reduce__ 时添加的文件而变得脆弱。下一个列表显示了这种效果。

列表 11.14 序列化自定义类的实例

```
malicious_task = MaliciousTask("Set fire", 5)

with open("test_malicious.pickle", "wb") as file:
    pickle.dump(malicious_task, file)

# output: __reduce__ is called
```

注意，我包括了输出"__reduce__ 被调用"，以显示 __reduce__ 在 pickle 过程中是涉及的。创建可能恶意文件的命令是 pickle 文件的一部分。当你反 pickle 这类文件时，会出现以下问题：

```
with open("test_malicious.pickle", "rb") as file:
    pickle.load(file)
```

反 pickle 文件后，如果你检查你的目录，你会看到文件 hacking.txt 偷偷出现！真正的恶意代码不会留下如此明显的痕迹。因此，当你尝试 pickle 和 unpickle 对象时，你应该小心。一般来说，只 pickle 来自可信来源的对象，例如内置的，你自己创建的类，或者信誉良好的第三方包。

存储大小和速度

另一个优点是，与基于文本的存储（如 CSV 格式）相比，pickle 的存储空间更小，读写速度更快。我多次提到，pandas 是 Python 数据科学中最常用的包之一。它的核心数据模型被称为 DataFrame，它是一种表格数据结构。您可以将 DataFrame 对象保存为 CSV 文件或 pickle 文件。一般来说，使用 pickle 文件读写数据比使用 CSV 文件快得多，并且对于存储相同数量的数据，pickle 文件通常比 CSV 文件小。

### 11.3.4 讨论

Pickle 是一种方便的存储机制，与大多数 Python 对象兼容，包括自定义类。当然，使用 pickle 有优点也有缺点。一般来说，如果你从事与数据相关的项目，pickle 可以是一个很好的选择，因为它比 CSV 文件提供了更快的读写速度。作为提醒，请小心处理来自不可信来源的 pickle 数据的安全漏洞。

### 11.3.5 挑战

作为一家医院的网络安全分析师，Roger 评估了 Python 中 pickle 技术的安全性。他尝试将 MaliciousTask 类的实例（如列表 11.14 中所示）进行 pickle，向当前工作目录添加一个文件（hacking.txt）。他如何修改这个类，使其在 pickle 过程中删除 hacking.txt 文件？

提示：我们使用 touch hacking.txt 命令创建了这个文件。我们可以使用 rm hacking.txt 命令删除这个文件。别忘了放置这个命令的位置。

## 11.4 如何管理计算机上的文件？

无论你在做什么项目，你不可避免地会处理文件。毕竟，文件是存储组织化信息的最灵活的容器。在前面的章节中，你学习了从文件中读取数据以及将数据写入文件。但你还没有学习如何完全操作文件（不关心内容，而是文件本身），以及如何操作目录，例如通过移动和复制文件。

考虑以下使用场景。假设你正在进行一项科学实验，其中每个参与者完成一个反应时间测试。这个测试包括多个试验，测试运行后，软件会生成几个文件。因为我们用多个受试者进行实验，数据目录中有以下文件：

```
subject_123.config
subject_123.dat
subject_123.txt
subject_124.config
subject_124.dat
subject_124.txt
subject_125.config
subject_125.dat
subject_125.txt
```

我们关注特定类型的文件。具体来说，当我们完成数据收集后，我们如何提取仅包含这些数据文件（.dat）并将它们移动到新目录中？我们还想删除文本文件（.txt），因为我们不需要它们。

在本节中，我们将解决这些需求并介绍常见的文件处理技术。请注意，Python 是一种通用语言，在文件处理方面，可能会有多种解决方案，涉及不同的库，如 os 和 pathlib。我将专注于可通用的解决方案。

### 11.4.1 创建目录和文件

为了跟随整个章节，你将首先学习如何创建一个新的目录和一系列模拟文件。当你处理文件路径或目录路径时，如果你一直在使用 os 模块，我建议你使用 pathlib 模块；这是一个更紧凑的模块，专门用于处理路径。使用 pathlib，你可以轻松地创建一个新目录：

```
from pathlib import Path

data_folder = Path("data")
data_folder.mkdir()         ❶
```

❶ 创建目录

pathlib 的核心数据模型是 Path，这是一个用于路径相关操作的类。例如，要使用 Path 对象创建目录，可以调用 mkdir 方法，这将在你的当前目录中创建数据文件夹。你可以通过调用 exists 来程序化地检查其存在性：

```
assert data_folder.exists()
```

当你准备好文件夹后，你可以创建一些模拟文件，你将在本节后面的内容中使用这些文件进行操作：

```
subject_ids = [123, 124, 125]
extensions = ["config", "dat", "txt"]

for subject_id in subject_ids:
    for extension in extensions:
        filename = f"subject_{subject_id}.{extension}"
        filepath = data_folder / filename                ❶
        with open(filepath, "w") as file:
            file.write(f"It's the file {filename}.")
```

❶ 创建文件路径

目前，你应该知道如何通过在 with 语句中使用 open 函数创建一个包含数据的文件（第 11.1 节）。需要注意的是，你通过使用操作目录 _path / 文件名来构造文件路径。你可能知道 Windows 和 macOS 使用不同的符号（反斜杠与正斜杠）来分隔目录中的层级：data\subject_123.dat 与 data/subject_123.dat。当你使用目录 _path / 文件名创建文件路径时，这个操作是操作系统无关的，这意味着相同的代码可以在这些平台上的任何一个上运行。如果你随意创建路径——比如说，data\subject_123.dat——你的代码可能在不同的系统上无法运行。这种跨平台兼容性是使用 pathlib 而不是 os 模块（其中你可能需要使用原始字符串作为路径）的另一个优点，因为 os 模块是平台相关的。

### 11.4.2 获取特定类型文件的列表

下一步是检索目录中的所有.dat 文件，以便我们可以对这些文件进行评分数据处理。为了检索特定类型的所有文件，我们在目录路径上调用 glob 方法，并指定一个文件名模式。所有匹配此模式的文件都可以找到，如下一个列表所示。

列表 11.15 检索相同类型的文件

```
data_folder = Path("data")

data_files = data_folder.glob("*.dat")
print("Data files:", data_files)                            ❶

for data_file in data_files:
    print(f"Processing file: {data_file}")
    # applicable data processing steps here

# output the following lines:
Data files: <generator object Path.glob at 0x100b5c040>     ❷

Processing file: data/subject_124.dat
Processing file: data/subject_125.dat
Processing file: data/subject_123.dat
```

❶ 创建生成器对象

❷ 在你的计算机上预期不同的内存地址。

我们指定模式为*.dat，定位具有.dat 扩展名的文件。值得注意的是，匹配此模式的文件列表形成一个生成器，我们可以在 for 循环中使用它。从打印消息中，我们看到我们确实获得了所有.dat 文件。一个潜在的缺点是列表没有排序，这可能会使查看哪些文件已被处理变得困难。作为一个改进，我们可以对生成器进行排序以更好地组织文件：

```
data_files = data_folder.glob("*.dat")      ❶

for data_file in sorted(data_files):        ❷
    print(f"Processing file: {data_file}")
    # applicable data processing steps here

# output the following lines:
Processing file: data/subject_123.dat
Processing file: data/subject_124.dat
Processing file: data/subject_125.dat
```

❶ 重新创建生成器

❷ 对生成器进行排序以创建列表

提醒生成器是可消耗的。当你耗尽生成器中的项目时，你必须重新创建生成器，以便它产生其项目。

### 11.4.3 将文件移动到不同的文件夹

为了在科学实验中组织我们项目的数据，我们可以将参与者的数据放在他们自己的文件夹中。例如，对于 ID 号为 123 的参与者，我们希望所有他们的数据都位于 subject_123 文件夹中。在本节中，你将了解如何移动文件以满足这一需求。

当我们移动文件时，我们的想法是“重命名”文件的路径。也就是说，如果你将文件 data/subject_123.dat 重命名为 subjects/subject_123/subject_123.dat，它将从 data 文件夹移动到 subject_123 文件夹。利用这个知识，我们可以在列表 11.16 中找到解决方案。请注意，我们使用了 mkdir 方法，它允许我们在某些中间级别不存在的情况下创建多级目录。在下一个列表中，我们将 mkdir 调用中的 parents 参数设置为 True；它根据需要创建路径中缺失的任何中间级别。

列表 11.16 将文件移动到目标文件夹

```
subject_ids = [123, 124, 125]
data_folder = Path("data")

for subject_id in subject_ids:
    subject_folder = Path(f"subjects/subject_{subject_id}")
    subject_folder.mkdir(parents=True, exist_ok=True)          ❶

    for subject_file in data_folder.glob(f"*{subject_id}*"):
        filename = subject_file.name                           ❷
        target_path = subject_folder / filename                ❸
        _ = subject_file.rename(target_path)
        print(f"Moving {filename} to {target_path}")

# output the following lines:
Moving subject_123.config to subjects/subject_123/subject_123.config
Moving subject_123.dat to subjects/subject_123/subject_123.dat
Moving subject_123.txt to subjects/subject_123/subject_123.txt
Moving subject_124.config to subjects/subject_124/subject_124.config
Moving subject_124.dat to subjects/subject_124/subject_124.dat
Moving subject_124.txt to subjects/subject_124/subject_124.txt
Moving subject_125.dat to subjects/subject_125/subject_125.dat
Moving subject_125.config to subjects/subject_125/subject_125.config
Moving subject_125.txt to subjects/subject_125/subject_125.txt
```

❶ 创建主题文件夹

❷ 获取文件名

❸ 构建目标路径

运行此代码后，我们应该看到当前目录中有一个新的文件夹 subjects，其中包含每个主题的三个文件夹。移动文件通常需要四个步骤（图 11.5）：确定你要移动的文件，检索文件名，构建新的文件名，并使用新的文件名重命名文件。

![CH11_F05_Cui](img/CH11_F05_Cui.png)

图 11.5 移动文件的一般过程。本质上，你将文件从原始路径重命名为目标路径。

### 11.4.4 将文件复制到不同的文件夹

复制文件使我们能够保留原始文件并拥有第二个副本。假设我们不是将文件从 data 文件夹移动到 subjects 文件夹，而是复制数据。（您需要重新创建初始数据文件才能继续。）在这里，我介绍了 shutil 模块，它提供了一个高级应用程序编程接口（API）来操作文件。

此模块具有 copy 方法，其调用签名是 copy(src, dst)，其中 src 表示源文件，dst 表示目标路径。使用此方法，我们可以将文件复制到每个受试者的文件夹中，如下一列表所示。

列表 11.17 复制文件到目标文件夹

```
import shutil

shutil.rmtree("subjects")                                     ❶

subject_ids = [123, 124, 125]
data_folder = Path("data")

for subject_id in subject_ids:
    subject_folder = Path(f"subjects/subject_{subject_id}")
    subject_folder.mkdir(parents=True, exist_ok=True)

    for subject_file in data_folder.glob(f"*{subject_id}*"):
        filename = subject_file.name
        target_path = subject_folder / filename
        _ = shutil.copy(subject_file, target_path)            ❷
        print(f"Copying {filename} to {target_path}") 

# output the following lines:
Copying subject_123.config to subjects/subject_123/subject_123.config
Copying subject_123.dat to subjects/subject_123/subject_123.dat
Copying subject_123.txt to subjects/subject_123/subject_123.txt
Copying subject_124.config to subjects/subject_124/subject_124.config
Copying subject_124.dat to subjects/subject_124/subject_124.dat
Copying subject_124.txt to subjects/subject_124/subject_124.txt
Copying subject_125.dat to subjects/subject_125/subject_125.dat
Copying subject_125.config to subjects/subject_125/subject_125.config
Copying subject_125.txt to subjects/subject_125/subject_125.txt
```

❶ 删除文件夹及其内容

❷ 当您不使用函数的返回值时，请使用下划线。

如列表 11.17 所示，我们使用 rmtree 函数删除文件夹及其内容，因为 rmtree 不关心目录的空旷。相比之下，如果我们使用 Path.rmdir 删除一个非空目录，我们可能会遇到问题。观察这个特性：

```
Path("subjects").rmdir()
# ERROR: OSError: [Errno 66] Directory not empty: 'subjects'
```

在列表 11.16 中，我们移动了文件。复制文件涉及相同的程序：识别文件，获取文件名，构建目标路径，并使用 shutil 模块的 copy 函数。

### 11.4.5 删除特定类型的文件

在 11.4 节的开头，我提到一个业务需求是删除 data 文件夹中的.txt 文件——特别是可能包含受试者隐私数据的单个数据文件——并且我们必须出于安全考虑删除原始文件。从一般的角度来看，我们需要删除特定类型的文件，正如我们将在本节中讨论的那样。

Path 类提供了 unlink 方法来删除文件。要使用此功能，我们需要获取 Path 对象的实例并在它们上调用 unlink：

```
data_folder = Path("data")

for file in data_folder.glob("*.txt"):
    before = file.exists()
    file.unlink()
    after = file.exists()
    print(f"Deleting {file}, existing? {before} -> {after}")

# output the following lines:
Deleting data/subject_123.txt, existing? True -> False
Deleting data/subject_124.txt, existing? True -> False
Deleting data/subject_125.txt, existing? True -> False
```

为了证明删除是有效的，我们在删除前后检查文件的存在。如您所见，每个文件在删除前都存在，在删除后就不见了。

### 11.4.6 讨论

当我们操作文件时，我们可以手动执行操作，但我们可能会失去对文件所做操作的跟踪。虽然我们可以写下每个操作，但记录所有操作既繁琐又麻烦。因此，为了使文件操作更具可重复性和可追踪性，我们应该编写代码来操作文件。

### 11.4.7 挑战

Cassi 使用 Python 管理她的电脑上的文件。她学到的一个教训是，当她将文件复制到不同的文件夹时，她不应该覆盖任何文件。也就是说，目标文件夹可能已经包含了她之前移动的相同文件。此外，这些文件可能已经被处理并包含新数据。她如何更新列表 11.17 中的代码，以便只有当这些文件在目标文件夹中不存在时才复制文件？

提示：您可以在 Path 实例对象上调用 exists 来确定文件是否存在。

## 11.5 如何检索文件元数据？

在 11.4 节中，你学习了如何在计算机上操作文件。对于移动和复制操作，我们通过访问 Path 对象的 name 属性来检索文件名。除了文件名外，文件还有可能在特定用例中很重要的元数据。我们需要检索文件的目录来构建另一个路径以访问同一目录中的另一个文件，例如。

假设我们继续处理 11.4 节中的实验数据。在数据文件夹中，我们需要处理那些数据文件（.dat）。但我们必须为每个受试者获取额外的配置文件（.config）。我们可以使用 glob 获取 .dat 文件的列表。但我们如何轻松地找到每个受试者的对应 .config 文件？本节将解答此问题以及其他与访问文件元数据相关的操作。

### 11.5.1 检索文件名相关信息

当我说“文件名相关信息”时，我指的是目录、文件名和文件扩展名。这些信息是 Path 类的属性。让我们通过一些代码示例来了解它们。

对于这个问题，我们从数据文件开始：subjects/subject_123/subject_123.dat。我们如何检索 subjects/subject_123/subject_123.config？这两个文件具有相同的目录和文件名，但具有不同的文件扩展名。观察这些特征，我们可以提出以下列表中所示的解决方案。

列表 11.18 检索文件名信息

```
from pathlib import Path

subjects_folder = Path("subjects")

for dat_path in subjects_folder.glob("**/*.dat"):                       ❶

    subject_dir = dat_path.parent                                       ❷

    filename = dat_path.stem                                            ❸

    config_path = subject_dir / f"{filename}.config"

    print(f"{subject_dir} & {filename} -> {config_path}")

    dat_exists = dat_path.exists()
    config_exists = config_path.exists()

    with open(dat_path) as dat_file, open(config_path) as config_file:  ❹
        print(f"Process {filename}: dat? {dat_exists}, config? 
        ➥ {config_exists}\n")
        # process the subject's data

# output the following lines:
subjects/subject_125 & subject_125 -> subjects/subject_125/subject_125.config
Process subject_125: dat? True, config? True

subjects/subject_124 & subject_124 -> subjects/subject_124/subject_124.config
Process subject_124: dat? True, config? True

subjects/subject_123 & subject_123 -> subjects/subject_123/subject_123.config
Process subject_123: dat? True, config? True
```

❶ 检索所有数据文件

❷ 检索文件目录

❸ 检索文件名

❹ 打开两个文件

在列表 11.18 中，从打印信息中，我们看到我们通过访问 .dat 和 .config 文件来处理每个受试者的数据。以下四点值得关注：

+   因为 subjects_folder 中有文件夹，当你尝试访问这些子目录中的文件时，模式涉及 **/，这意味着文件位于子目录中**。

+   对于每个 Path 实例，我们可以访问其 parent 属性，它返回路径的目录。

+   对于每个 Path 实例，我们可以访问其 stem 属性，它返回路径中不带扩展名的文件名。

+   在 with 语句中，我们可以同时打开两个文件，创建两个可以同时处理的文件对象。

您可以通过访问 name（列表 11.17）来检索整个文件名，包括扩展名，也可以通过访问 suffix 来仅检索扩展名，如下所示（请注意，扩展名包括点符号）：

```
dat_path = Path("subjects/subject/subject_123.dat")

assert dat_path.suffix == ".dat"
```

图 11.6 展示了哪些属性对应于文件名数据。

![CH11_F06_Cui](img/CH11_F06_Cui.png)

图 11.6 使用 Path 类的实例检索文件名相关数据。您可以访问其父目录（目录）、名称（包括扩展名的文件名）、主体（不带扩展名的文件名）和后缀（文件扩展名）。

### 11.5.2 检索文件的大小和时间信息

当你在电脑上使用文件资源管理器应用时，你可以看到除了名称之外的一些列，例如文件大小和文件最后更新的时间。这些元数据在特定场景中可能很有用。本节讨论了这些场景中的几个。

对于实验数据，如果数据记录正确，每个受试者的数据文件通常具有稳定的大小。因此，在不打开文件检查内容的情况下，我们可以检查文件的大小，以快速确定数据完整性，然后再应用任何处理程序。下面列出的函数解决了这个需求。

列表 11.19 创建一个筛选文件大小的函数

```
def process_data_using_size_cutoff(min_size, max_size):
    data_folder = Path("data")
    for dat_path in data_folder.glob("*.dat"):
        filename = dat_path.name
        size = dat_path.stat().st_size    ❶
        if min_size < size < max_size:    ❷
            print(f"{filename}, Good; {size},  within 
            ➥ [{min_size}, {max_size}]")
        else:
            print(f"{filename}, Bad; {size}, outside 
            ➥ [{min_size}, {max_size}]")
```

❶ 获取文件大小

❷ 连接比较

在这个代码片段中，我们调用 stat() 来获取文件的状态相关数据，其中 st_size 是以字节为单位的大小信息。使用这个函数，我们可以测试几个截止值的变体，以确定数据完整性：

```
process_data_using_size_cutoff(20, 40)
# output the following lines:
subject_124.dat, Good; 30,  within [20, 40]
subject_125.dat, Good; 30,  within [20, 40]
subject_123.dat, Good; 30,  within [20, 40]

process_data_using_size_cutoff(40, 60)
# output the following lines:
subject_124.dat, Bad; 30, outside [40, 60]
subject_125.dat, Bad; 30, outside [40, 60]
subject_123.dat, Bad; 30, outside [40, 60]
```

如您所见，当我们要求范围在 20-40 之间时，所有文件都是好的，因为它们的大小都是 30。如果我们定义大小窗口为 40-60，所有文件都是坏的。

有时，我们根据文件的内容修改时间来筛选文件。要检索时间相关的元数据，我们可以在 Path 实例上调用 stat 方法：

```
import time

subject_dat_path = Path("data/subject_123.dat")

modified_time = subject_dat_path.stat().st_mtime                           ❶

readable_time = time.ctime(modified_time)                                  ❷

print(f"Modification time: {modified_time} -> {readable_time}")

# output: Modification time: 1652123144.9999998 -> Mon May  9 14:05:44 2022❸
```

❶ 内容修改时间

❷ 转换为可读时间

❷ 预期不同的值。

在这个代码中，我们访问属性 st_mtime，这是文件内容修改的时间（不是文件名更改或其他元数据）。这个值代表自纪元以来的秒数：1970 年 1 月 1 日 00:00:00（UTC）。我们可以使用 time 模块中的 ctime 函数将这个值转换为可读的时间戳。

### 11.5.3 讨论

本节重点介绍了文件的目录、文件名、扩展名、大小和时间相关的元数据。请注意，然而，文件的元数据包含许多其他信息，例如文件的权限模式，尽管你的项目可能只需要本节中涵盖的元数据。当你考虑访问文件的元数据时，你应该知道你可以在 Path 类的实例上调用 stat 方法。

### 11.5.4 挑战

阿尔伯特是一名化学专业的硕士研究生。他喜欢使用 Python 以编程方式管理他的电脑。他如何编写一个函数来选择过去 24 小时内修改过的目录文件？

提示：使用 time 模块，你可以调用 time 来获取自纪元以来的秒数。你可以将文件的内容修改时间与这个值进行比较以进行 24 小时调整。记住，你需要计算 24 小时内的秒数。

## 概述

+   当你对文件执行读写操作时，使用 with 语句，它会自动关闭文件，使用上下文管理器。

+   默认打开模式是 "r"（读取）。执行任何写入操作都需要你使用 "w"（写入）或 "a"（追加），后者将数据追加到文件的末尾。

+   内置的 csv 模块专门用于读取和写入 CSV 数据。尽管这个主题不是本书的重点，如果你需要进行数值计算和数据处理，考虑使用第三方库，如 pandas。

+   当 CSV 文件有标题时，优先使用 csv.DictReader，它处理标题，而不是其他常见的数据读取器 csv.reader。

+   作为 csv.reader 和 csv.DictReader 的对应物，csv.writer 和 csv.DictWriter 用于创建 CSV 文件。后者在处理标题方面做得更好。

+   Pickling 是一种将 Python 对象存储为二进制数据的内置机制。与 JSON 相比，Pickling 更灵活，因为它支持更多的数据类型，包括函数。

+   在 Pickling 的数据安全性方面要谨慎。不要从可能不可信的来源中 Pickling 或 Unpickling 任何数据。

+   与使用 CSV 文件作为表格数据的存储机制不同，你可以使用 Pickling 来减小数据大小并提高读写速度。

+   内置的 pathlib 模块为它的 Path 类提供了各种方法和属性。你应该熟悉使用 pathlib 来执行文件管理，例如创建目录和移动文件。

+   一个文件不仅仅包含其内容，还包含其名称、目录、修改时间以及其他可能包含所需信息的元数据。你应该知道如何通过 Path 类检索这些数据。
