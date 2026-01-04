# 6 定义用户友好函数

本章涵盖

+   为函数设置适当的默认参数

+   设置和使用函数的返回值

+   将类型提示应用于参数和返回值

+   定义具有可变数量位置参数和关键字参数的函数

+   为函数创建适当的文档字符串

在前几章中，你已经看到了几个函数的例子。总的来说，无论我们的应用是什么，我们都会定义一系列函数来执行各种操作，例如进行计算和格式化字符串。当你在一个团队环境中工作时，你经常需要定义允许团队成员重用你代码的函数。当你发布一个 Python 包时，该包应包括为用户定义的良好函数，就像标准 Python 库提供的内置函数一样。因此，定义用户友好函数是一项基本技能；即使你独自工作，你也不想函数难以使用。

当我说*用户友好函数*时，我指的是易于理解、具有适当的参数类型提示且便于调用的函数，可能使用默认参数。对于那些自解释的函数，用户可以找到所需的帮助信息，通常以文档字符串的形式提供。

在本章中，你将学习构建用户友好函数背后的关键技术。当我们第十四章构建自己的任务管理应用时，你会看到所有这些技术的应用，突出函数在任何一个项目中的重要性。

## 6.1 如何设置默认参数以简化函数调用？

根据具体要求，函数可以接受零个或多个参数。对于函数来说，调用参数较少的函数更容易；理想情况下，一个函数如果不需要任何参数，调用起来最简单。当一个函数有多个参数时，我们可以通过设置默认参数来减少函数调用所需的参数数量。

在函数中设置默认参数的最大优势是*便利性*。当默认参数正好是我们需要的时，我们不需要设置参数。此外，函数需要*灵活性*，这样我们仍然可以通过设置适用的参数来覆盖默认值。在本节中，你将学习如何设置默认参数。

### 6.1.1 使用默认参数调用函数

在函数中设置默认参数是一种常见的简化函数调用的技术，在标准 Python 库中很普遍。在本节中，让我们快速看一下一些用例，以获得使用默认参数调用函数的便利性的第一手经验。

尽管在前几章中我们没有明确讨论默认参数，但我们已经多次利用了这一特性。例如，在第 3.2 节中，我们讨论了如何在列表对象上使用排序方法，如下面的代码片段所示：

```
numbers = [4, 5, 7, 2]

numbers.sort()

assert numbers == [2, 4, 5, 7]
```

当我们想要按降序对数字列表进行排序时，我们通过设置 reverse 参数来调用 sort 方法：

```
numbers.sort(reverse=True)

assert numbers == [7, 5, 4, 2]
```

让我们检查一下 sort 方法的头部：sort(*, key=None, reverse=False)。你会注意到参数 key 和 reverse 有默认值：None 和 False。这些参数的默认值通常被称为 *默认参数*。

事实趣闻：sort 方法中的星号指示所有跟在星号后面的参数都应该使用它们的参数名来设置，例如 numbers.sort(reverse=True)。相比之下，numbers.sort(True) 是一个无效的调用。这种技术被称为 *设置关键字参数**。有关更多信息，请参阅第 6.4.1 节。

当 Python 的核心开发者定义 sort 方法时，他们知道当我们对一个列表对象进行排序时，在大多数情况下我们使用字典序或数值序，并且我们希望项目按升序排列，因此他们为 key 和 reverse 参数提供了 None 和 False 作为默认参数。当我们对一个列表对象使用 sort 时，我们通常使用 the_list.sort()，这被解释为 the_list.sort(key=None, reverse=False)，因为函数定义中设置了默认参数。

### 6.1.2 定义具有默认参数的函数

具有默认参数的函数不仅易于调用，而且灵活，支持多种使用场景。在本节中，你将学习定义具有默认参数的函数的一般过程。

当我们最初定义一个函数时，它通常通过接受一个或多个参数来执行一个特定的目的。假设在我们的任务管理应用程序中，当用户完成任务时，我们更新任务的状态。我们可以有一个以下函数：complete_task。请注意，这个函数应该被定义为实例方法（第 8.2 节）。在这里，我将其定义在 Task 类外部，以便于方便地调用它：

```
class Task:          ❶
    def __init__(self, title, description, urgency):
        self.title = title
        self.description = description
        self.urgency = urgency

def complete_task(task):
    task.status = "completed"
    print(f"{task.title}'s status: completed")

task = Task("Homework", "Physics and math", 5)
complete_task(task)
# output: Homework's status: completed
```

❶ 定义一个自定义类

窥视：在这里，我们使用自定义类而不是基于命名元组的模型。自定义类使我们能够改变实例对象的属性，这是我们不能使用命名元组模型（第 3.3 节）做到的。定义自定义类的内容在第八章中介绍。

当用户完成任务后，我们将其状态更新为“已完成”，这是该函数执行的一项操作。后来，我们意识到我们可能希望用户为任务添加一个完成备注——也就是说，我们需要扩展函数的功能。有了这个新增的功能，我们的函数已经演变为以下版本：

```
def complete_task(task, note):
    task.status = "completed"
    task.note = note
    print(f"{task.title}'s status: completed; note: {note}")
```

更新此函数后，我们对我们的决定感到满意，但我们认识到两个问题。首先，我们需要更新我们调用 complete_task(task) 的旧代码，因为它缺少一个参数。其次，在大多数其他地方，我们需要更新状态，而不必担心设置任何备注，如下所示：

```
# Use case 1
complete_task(task1, "")

# Use case 2
complete_task(task2, "")

# Use case 3
complete_task(task3, "")
```

如你所见，我们正在使用一个模式来使用函数，将空字符串作为笔记，这可能会让你想起 DRY（不要重复自己）原则：当你重复某事时，很可能你应该重构你的代码。在这种情况下，我们主要设置笔记为空字符串，这是在函数定义中设置默认参数的完美用法，处理大多数用例的自动参数设置：

```
def complete_task(task, note=""):
    task.status = "completed"
    task.note = note
    print(f"{task.title}'s status: completed; note: {note}")
```

使用更新后的功能，当我们不需要设置笔记时，我们可以简单地运行

```
complete_task(task)
```

除了省略参数的便利性之外，最重要的是更新函数不会破坏使用相同任务参数调用相同函数的旧代码。由于更新后的函数定义中的默认参数，你旧代码中的这个函数调用 complete_task(task) 会自动解释为 complete_task(task, "")。

可维护性 当你更新你的函数时，最好保持相同的调用签名，这样现有的代码仍然可以在没有任何更新的情况下工作。

为了提供一个系统性的概述，图 6.1 展示了通过使用默认参数将具有单一功能的函数演变到具有多个功能的函数的一般过程。在图中，我们定义了两个角色：应用程序编程接口（API）开发者，定义函数的人，以及 API 消费者，使用该函数构建应用程序的人。当然，根据团队的大小，这些角色可以由不同的人处理。然而，在较小的项目中，同一个人很可能同时扮演这两个角色。

![CH06_F01_Cui](img/CH06_F01_Cui.png)

图 6.1 创建具有默认参数的函数的一般过程示例。当 API 开发者从消费者那里收到反馈时，他们会添加所需的参数，以便消费者可以设置笔记。后来，消费者意识到将空字符串设置为笔记很繁琐，并要求开发者更改 API。开发者使用默认参数功能更新 API，消除了在空字符串是期望的参数时设置笔记参数的需要。

从消费者的角度来看，使用默认参数调用函数允许他们省略设置参数，这些参数将自动默认为预设值。从开发者的角度来看，当你简化定义函数的调用时，由于参数数量的减少，消费者犯错的几率更小。因此，你在两个方面提高了消费者的体验：

+   *你正在为现有函数提供额外的功能。* 函数具有更多的灵活性，具有多个功能。

+   *你正在确保使用旧调用签名的现有代码仍然有效。* 缺少的参数将使用默认值进行解释。

### 6.1.3 避免为可变参数设置默认参数的陷阱

在 6.1.2 节中，你学习了设置默认参数的理由以及使用默认参数的函数的演变过程。我们的例子涉及设置字符串类型的默认参数。如第三章所述，字符串是不可变的。另一类数据模型是可变的，如列表和字典。在本节中，你将学习为可变参数设置正确的默认参数。

正确的术语是：参数还是参数？

术语*参数*和*参数*似乎可以互换使用，以指代函数中使用的变量。然而，这里存在一个细微的区别。当我们定义函数时，我们将函数头部中指定的变量称为*参数*。当我们调用函数时，我们将使用的变量称为*参数*。换句话说，参数是函数定义中使用的变量。相比之下，参数是函数调用中使用的变量。

假设当我们完成任务时，我们可以选择性地将任务添加到我们跟踪的任务组中。我们可能有一个以下的工作版本作为起点：

```
def complete_task(task, grouped_tasks=[]):
    task.status = "completed"
    grouped_tasks.append(task.title)     ❶
    return grouped_tasks
```

❶ 仅使用标题以简化。

我们将一个空列表对象设置为 grouped_tasks 参数的默认参数。我们的意图是，如果我们通过省略 grouped_tasks 参数来调用此函数，将创建一个空列表对象。你可以在下一个列表中观察到结果。

列表 6.1 使用具有可变默认参数的函数

```
task0 = Task("Homework", "Physics and math", 5)
task1 = Task("Fishing", "Fishing at the lake", 3)

work_tasks = complete_task(task0)
play_tasks = complete_task(task1)

print("Work Tasks:", work_tasks)
print("Play Tasks:", play_tasks)

# output the following lines:
Work Tasks: ['Homework', 'Fishing']
Play Tasks: ['Homework', 'Fishing']
```

如列表 6.1 所示，对于每个调用 complete_task 函数且省略 grouped_tasks 的情况，我们希望有一个新的列表对象来保存完成的任务。然而，令人惊讶的是，这两个列表对象具有相同的项，尽管我们预计 work_tasks 和 play_tasks 分别应该是['Homework']和['Fishing']。如果你仔细观察这两个列表对象，你会发现它们是同一个对象：

```
assert work_tasks == play_tasks

assert work_tasks is play_tasks    ❶
```

❶ is 比较两个变量是否引用同一个对象。

这种现象的潜在原因是 Python 在定义函数时对其进行评估。评估有一个副作用：任何可变默认参数都是在评估期间创建的，并成为函数的一部分。在我们的例子中，当函数被评估时创建了一个列表对象。现在，这个特定的列表对象在每次调用函数且未提供 grouped_tasks 参数时用作 grouped_tasks 参数，如下一个列表中的代码所示。

列表 6.2 使用函数中定义的相同可变对象

```
def append_task(task, tasks=[]):
    tasks.append(task)
    print(f"Tasks: {tasks}; id: {id(tasks)}")   ❶

append_task.__defaults__                        ❷
# output: ([],)

id(append_task.__defaults__[0])
# output: 4356663616

append_task("Homework")
# output: Tasks: ['Homework']; id: 4356663616

append_task("Laundry")
# output: Tasks: ['Homework', 'Laundry']; id: 4356663616

append_task.__defaults__
# output: (['Homework', 'Laundry'],)
```

❶ 一个 id 函数返回内存地址，该地址唯一地标识一个对象。

❷ __defaults__ 检索与函数关联的默认对象。

在列表 6.2 中，我们使用内置的 id 函数来检查对象的内存地址。当我们处理相同的对象时，id 函数返回相同的内存地址。正如你所见，当我们调用函数而不指定 tasks 参数时，我们得到的是从函数定义中创建的相同对象。

CPython 和 id 函数

当你编写 Python 代码时，代码会在你的电脑（机器）上执行。值得注意的是，Python 代码本身并不直接与你的机器通信。相反，代码必须在执行之前被编译成字节码。Python 代码的编译有不同的实现方式。其中，最普遍的是 CPython，它是 Python 的原始实现，也是你可以从 Python 官方网站下载的实现。其他实现，如 Jython，将 Python 代码编译成 Java 字节码。

在 CPython 中，id 函数返回对象在该时刻的内存地址。因此，如果你在不同的代码中或在不同的机器上运行 id 函数，你应该预期内存地址会有所不同。相关地，其他 Python 实现可能为 id 函数使用不同的标识符。

如果我们不能将[]或 list()用作列表参数的默认值，我们可以使用什么？这难道意味着我们不能为可变参数设置默认值吗？答案是否定的。常见的做法是将 None 用作可变参数的默认参数。下一个列表显示了期望的模式。

列表 6.3 使用 None 作为可变参数的默认值

```
def complete_task(task, grouped_tasks=None):
    task.status = "completed"
    if grouped_tasks is None:      ❶
        grouped_tasks = []
    grouped_tasks.append(task.title)
    return grouped_tasks

complete_task.__defaults__
# output: (None,)
```

❶ 当我们比较一个对象与 None 时，使用 is 而不是==。

如你所见，该函数的默认参数是 None。在函数体中，我们检查 grouped_tasks 参数是否为 None，如果是，则创建一个新的列表对象。每次我们调用此函数而省略 grouped_tasks 参数时，该函数都会为我们创建一个新的列表对象，这正是我们期望的行为。

可维护性 当你在函数中为可变参数设置默认值时，将其设置为 None。

### 6.1.4 讨论

在函数定义中设置默认参数是 Python 标准库中广泛使用的一种模式。除了 sort 方法外，许多内置函数，如 sorted 和 print，也包括默认参数。有了默认参数，这些函数很容易调用；如果我们设置不同的参数，它们也保持了灵活性。你应该注意可变参数和不可变参数之间的区别。当你为可变参数设置错误的默认值时，你可能会在你的代码库中引入错误。

### 6.1.5 挑战

科里在大学里教授 Python 编程。他希望向他的学生展示默认参数是在函数定义时而不是在函数调用时被评估的。你能帮他想到另一种支持这一论点的办法吗？

提示 创建一个时间戳来检查函数定义和调用期间发生了什么。以下代码允许你检索时间戳：

```
from datetime import datetime
timestamp = datetime.today()
```

## 6.2 如何在函数调用中设置和使用返回值？

我们定义函数来执行特定的操作。要使用这些函数，我们需要通过传递适当的参数来调用它们，这些参数是函数的输入。当函数完成其操作后，它返回一个值，这是函数的输出。到目前为止，你应该知道函数在你应用程序中的重要性；因此，不仅需要处理输入的技能（如设置默认参数，在 6.1 节中介绍），还需要处理输出的技能。在本节中，我们将专注于研究如何设置返回值以及如何使用它。

### 6.2.1 隐式或显式地返回值

在我们的例子中，我们使用了许多内置和自定义函数。有些函数返回一个值；而有些函数看起来没有返回值。在本节中，我将展示每个 Python 函数都返回一个值，尽管有时是隐式的。

内置的 sum 函数计算可迭代对象的求和值。不出所料，返回值是可迭代对象中项的总和：

```
numbers = list(range(5))

sum_numbers = sum(numbers)

print(f"Sum of {numbers} is {sum_numbers}")
# output: Sum of [0, 1, 2, 3, 4] is 10
```

在 3.2 节中，我们学习了如何使用 sort 方法对列表对象中的项进行排序。值得注意的是，sort 方法是在原地排序列表对象，这意味着 sort 会改变原始列表对象。相关地，如果你检查 sort 的返回值，你会发现它是 None：

```
primes = [5, 7, 2, 3, 11]

sort_return_value = primes.sort()

print(f"Return value of sort: {sort_return_value}")
# output: Return value of sort: None
```

通过这两个例子，我们应该意识到每个函数都返回一个值，并且我们应该清楚函数返回了什么：None 还是其他值。不要假设函数返回了什么，因为当你尝试链式调用方法时，你可能会犯愚蠢的错误。以下有问题的代码试图对 primes 列表进行排序，并将 13 添加到末尾：

```
primes.sort().append(13)
```

问题 你知道为什么这段代码无法运行吗？检查 sort 返回什么。

### 6.2.2 定义返回零个、一个或多个值的函数

要理解函数如何返回值，最好的方法是定义函数，以便你对它们的行为有细粒度的控制。一般来说，根据函数返回值的数量，有三种情况：零个、一个和多个。

返回零值

严格来说，我们不能定义不返回值的函数。正如 6.2.1 节中讨论的，每个函数都有一个返回值，无论是隐式还是显式。当我们定义一个不返回任何内容的函数时，它仍然会被评估为返回 None。考虑以下示例：

```
def append_task(task, grouped_tasks):
    grouped_tasks.append(task)

appended_no_return = append_task("Homework", [])

print(f"Appended: {appended_no_return}")
# output: Appended: None
```

如我们所见，函数定义中没有返回语句。但当我们检查返回值时，appended_no_return 的值是 None。这个结果与 6.2.1 节中的讨论一致。图 6.2 展示了定义不显式返回变量的函数的一般模式。

![CH06_F02_Cui](img/CH06_F02_Cui.png)

图 6.2 函数隐式返回。当一个函数没有返回语句时，它等同于返回 None 的函数。

问题 当函数有一个裸的返回语句时，它的返回值是什么？

返回一个值

返回值是函数最常见的形式。你应该知道，函数被定义为执行特定的操作。通常，我们期望从操作中有一个输出值，因为它消除了关于函数目的的歧义。因此，在大多数情况下，你应该让你的函数只返回一个值。

是时候快速回顾一下将函数的返回值分配给变量的过程了——这是调用函数最常见的形式。考虑以下场景：

```
def say_hello(person):
    hello = f"Hello, {person}!"
    return hello

greeting = say_hello("Rocky")
```

这个代码片段展示了常见的用法：调用函数 say_hello 并将它的返回值分配给变量 greeting。你知道幕后发生了什么吗？如果你知道，你可以跳到下一节；否则，请参阅图 6.3。

![CH06_F03_Cui](img/CH06_F03_Cui.png)

图 6.3 从函数调用创建变量的过程。当你定义一个函数时，该函数被保存到命名空间中。当你调用函数时，它会查找命名空间以定位函数，并使用提供的参数调用函数。当函数调用完成时，返回的值被发送回并分配给变量。当赋值完成时，新变量被加载到相同的命名空间中，以便以后可以查找使用。

概念 *命名空间* 是一组定义的变量集合，你可以从中查找和使用。你可以将其视为一个字典对象：标识符，如函数的名称，是键，它们对应的对象是值。第 10.2 节详细讨论了命名空间。

当你从函数调用中创建一个变量时，你正在使用一个赋值语句。赋值语句评估右侧的表达式；在我们的例子中，它是调用函数，该函数从当前命名空间中查找。在完成函数中定义的操作后，执行返回值并将其分配给 greeting 变量。

返回多个值

当你的函数执行复杂的操作时，这些操作可能会生成两个或更多的对象，并且你需要所有这些对象来进行后续处理。在这种情况下，你应该考虑将这些对象全部作为函数的输出返回。

如你可能所知，科学家报告实验中所有测量的平均值和标准差是标准的。假设你正在定义一个函数来帮助科学家完成这项工作。接下来的列表显示了可能的解决方案。

列表 6.4 从函数中返回多个值

```
from statistics import mean, stdev

def generate_stats(measures):
    measure_mean = mean(measures)
    measure_std = stdev(measures)
    return measure_mean, measure_std
```

generate_stats 函数同时返回平均值和标准差，这简化了你的代码库。一种非 Pythonic 的方法可能会使用两个单独的函数，如果每个函数只返回一个值：

```
def calculate_mean(measures):
    measure_mean = mean(measures)
    return measure_mean

def calculate_std(measures):
    measure_std = stdev(measures)
    return measure_std
```

显然，你并不总是想返回多个值。在列表 6.4 中，measure_mean 和 measure_std 值密切相关，它们构成了这些实验度量的统计报告；因此，这个列表是返回函数中两个值的有效例子。

与此相反，当你试图返回两个不相关的值时，你的函数可能由服务于不同目的的混合操作组成。以下代码片段是一个定义不良的函数的例子：

```
def process_data(measures):
    formatted_measures = [f"{x} mg/L" for x in measures]
    measure_mean = mean(measures)
    return formatted_measures, measure_mean
```

如你所见，在 process_data 函数中，返回的值不相关。因此，当其他人使用这个函数时，他们很难弄清楚这个函数调用会返回什么，因为这个函数服务于两个不同的目的：格式化度量值和计算度量值的平均值。一个更可读的方法是为每个目的定义单独的函数。更重要的是，这些函数应该以清楚地反映它们目的的方式命名：

```
def format_measures(measures):
    formatted_measures = [f"{x} mg/L" for x in measures]
    return formatted_measures

def calculate_mean(measures):
    measure_mean = mean(measures)
    return measure_mean
```

可维护性函数应服务于单一目的。当你认为通过合并服务于不同目的的函数来“重构”或“节省”代码行时，你正在使代码更难使用和阅读，这可能会让你和你的队友感到困惑。

### 6.2.3 使用函数调用返回的多个值

当一个函数返回 None 或任何其他单一值时，使用返回值是直接的。但有些情况下，一个函数可以返回多个值。在本节中，我们将讨论如何使用函数调用返回的多个值。

虽然我一直说我们可以定义一个返回多个值的函数，但实际上，在任何函数中我们只能返回一个对象。检查我们定义在列表 6.4 中的 generate_stats 函数的使用情况：

```
measures = [5.6, 7.0, 5.7, 5.8, 4.3, 5.2]

measures_stats = generate_stats(measures)

print(type(measures_stats), measures_stats)          ❶
# output: <class 'tuple'> (5.6, 0.8786353054595518)
```

❶ 类型函数检查对象的数据类型。

从调用 generate_stats 返回的值是一个元组对象，尽管在函数定义中看起来我们返回了两个值。这两个值被打包到一个单一的元组对象中。换句话说，严格来说，当我们似乎在函数定义中返回多个值时，我们返回的是一个*单一变量*，它是一个包含这些值的元组对象。请注意，正如关于元组解包（第 4.4 节）所讨论的，创建元组对象时括号是可选的。

你可以将元组解包技术应用于使用函数返回的多个值，这是一种简洁、Pythonic 的方式来访问返回的元组对象的各个单独项，如下一列表所示。

列表 6.5 解包返回的元组对象

```
m_mean, m_std = generate_stats(measures)

print(f"Mean: {m_mean}; SD: {m_std}")
# output: Mean: 5.6; SD: 0.8786353054595518
```

问题 如果你想只使用从 generate_stats 函数调用中返回的均值，你应该怎么做？

### 6.2.4 讨论

你的函数应该只服务于单一目的，因此只返回一个值是首选的输出形式。虽然你可以从函数中返回尽可能多的值，但返回过多的值并不是一个好主意，因为这会让函数的用户难以弄清楚每个值代表什么。作为一个经验法则，最好让你的函数只返回一个值。在某些情况下，使用两个到四个值是可以的，但使用五个或更多可能意味着你的函数有问题，比如服务于多个目的。

### 6.2.5 挑战

Zoe 继续工作在她的以位置为中心的应用程序（第 3.1.4 节）。她定义了多个函数，这些函数返回一个地点的纬度和经度：

```
def locate_me():
    # look up the user's current location
    return latitude0, longitude0

def locate_home():
    # look up the user's home location
    return latitude1, longitude1

def locate_work():
    # look up the user's work location
    return latitude2, longitude2
```

当你看到返回值的模式重复时，你会意识到她应该重构她的代码。你能给她什么建议来使这些函数返回一个值？

提示 命名元组（第 3.3 节）是一种轻量级的数据模型，你可以用它来存储数据。

## 6.3 如何使用类型提示编写可理解的函数？

当我们定义函数时，Python 不需要我们指定参数和返回值的类型。在大多数情况下，我们的函数只接受特定的数据类型。考虑以下列表 6.4 中的函数：

```
def generate_stats(measures):
    pass
```

如果用户不知道他们需要使用什么类型的数据，他们可能会这样调用函数：

```
generate_stats({"measure0": 7.9, "measure1": 6.8, "measure2": 7.0})
```

这个函数调用不起作用，因为该函数假设参数 measures 是一个列表或元组对象。因此，为了减少其他人使用我们的函数不正确的情况，我们应该考虑在我们的函数定义中使用类型提示。适当的*类型提示*告诉用户我们的函数需要哪些类型的参数以及我们的函数返回什么值，使我们的函数更易于理解。在下一节中，你将学习如何编写具有类型提示的用户友好函数。

### 6.3.1 为变量提供类型提示

在第 1-5 章中，你学习了关于常见数据模型如 str、list、tuple 和 dict 的内容。当我们定义特定类型的变量时，我们创建它而不必担心指定数据类型。但我们可以指明变量的数据类型，这是为函数应用类型提示的基础。在本节中，我们将回顾为变量提供类型提示的基本技能。以下是一个创建 int 变量简单示例：

```
number = 1

print(type(number))
# output: <class 'int'>
```

知识点 The built-in type function allows us to inspect an object’s type.

如预期的那样，变量 number 的数据类型为 int。如果我们决定将这个变量赋值为不同的值，例如一个字符串，我们可以这样做：

```
number = "one"

print(type(number))
# output: <class 'str'>
```

在代码片段中，我们将一个字符串字面量赋值给变量 number，使其数据类型变为 str。换句话说，我们正在使用同一个变量 number，但通过简单的重新赋值，其数据类型已从 int 转换为 str。使用编程术语，我们说 Python 是*动态类型化的*——变量的类型可以在创建后改变。

相比之下，一些其他编程语言不允许你在定义变量后更改其类型；这些语言是*静态类型的。* Swift，推荐用于开发 iPhone 应用和其他苹果相关系统的语言，是一种静态类型语言。在 Swift 中，我们不能将字符串值重新分配给最初定义为整数的变量。当一个变量具有特定类型时，你不能使用不同类型的值进行重新分配，如下一个列表所示。

列表 6.6 Swift 中静态类型的一个示例

```
var number = 1

number = "one"
error: cannot assign value of type 'String' to type 'Int'
```

尽管 Python 是一种动态类型语言，但我们可以在 Python 中为创建的变量提供类型提示。这个功能被称为*类型提示*，它是在 Python 3.6 中添加的。要提供类型提示，你在变量名后使用分号，然后指定变量的类型。以下是一些示例：

```
number: int = 3

name: str = "John"

primes: list = [1, 2, 3]
```

重要的是要知道类型提示并不会使 Python 成为静态类型语言，并且它不会强制变量的类型。（如果你想知道使用类型提示的目的，请参阅下一节。）你仍然可以将不同类型的值分配给使用类型提示创建的变量，并且可以无问题地运行以下两行代码：

```
numbers: tuple = (1, 2, 3)

numbers = [1, 2, 3]
```

### 6.3.2 在函数定义中使用类型提示

在 6.3.1 节中，你学习了如何为单个变量提供类型提示。在本节中，我们将把这个技术应用到函数定义中，以了解使用类型提示定义函数的好处。

在函数定义中使用类型提示与用它来创建变量没有区别，除了一个方面：为返回值提供提示。我们将通过下一个列表中的示例（6.4 列表中定义的 generate_stats 函数的修改版本）来了解函数类型提示是如何工作的。

列表 6.7 在函数中使用类型提示

```
from statistics import mean, stdev

def generate_stats(measures: list) -> tuple:
    measure_mean = mean(measures)
    measure_std = stdev(measures)
    return measure_mean, measure_std
```

向函数参数添加类型提示与创建变量相同，并且这两种用法都采用 param: data_type 的形式。向返回值添加类型提示不同，因为在函数头部，我们没有为返回值提供一个明确的变量。相反，我们使用-> data_type 来表示返回值的类型。在函数定义中使用类型提示有两个主要原因：

+   *类型提示清楚地告诉用户函数需要哪些参数以及它返回什么。* 例如，如果你调用 help(generate_stats)，你将能够看到函数的签名并正确使用它：

    ```
    >>> help(generate_stats)
    Help on function generatate_stats in module __main__:

    generate_stats(measures: list) -> tuple
    ```

+   *类型提示通过允许你在编码时检查正确的类型来提高编码效率。* 如果你使用控制台或纯文本编辑器，这个优势可能并不明显，因为主要的 Python 集成开发环境（IDEs）要么原生提供，要么通过安装插件（也称为扩展）提供实时代码分析。

假设你定义了一个接受整数的函数，并且通过使用类型提示来指定这个要求。图 6.4 显示了代码分析如何产生有意义的弹出菜单，这有助于你确保代码质量。

![CH06_F04_Cui](img/CH06_F04_Cui.png)

图 6.4 在 Python 编辑器 PyCharm 中显示了具有类型提示的函数的弹出菜单。当你调用函数时，弹出菜单会显示参数及其相应的类型。当你用错误的类型调用函数时，弹出菜单会显示不兼容的类型。

### 6.3.3 将高级类型提示技能应用于函数定义

在 6.3.2 节中，你学习了如何在函数定义中使用类型提示的语法。然而，在几种情况下，你会发现基本用法是不够的。在本节中，你将了解类型提示的一些高级用法：

+   具有默认值的参数

+   自定义类

+   容器对象

+   多种数据类型

使用具有默认值的参数

我已经介绍了如何在函数定义中为参数设置默认值。当这个特性与类型提示结合使用时，我们只需要知道序列的顺序：类型提示首先，然后是默认值。以下代码片段显示了一个示例：

```
def calculate_product(a: int, b: int, multiplier: int = 1) -> int:
    c = a * b * multiplier
    return c
```

参数乘数对于 int 类型具有默认值 1。请注意，在指定参数的默认值和类型时使用的空格是必要的，因为它们有助于提高代码的可读性。具体来说，应该在类型和等号前后留有空格。

可读性：在许多地方，空格和空行是必要的，通过为不同的组件创建视觉分隔符来提高代码的可读性。

与自定义类一起工作

当我们的项目增长时，我们引入新的类来管理数据。这些类是新的类型，我们可以像使用内置数据类型 int、tuple 和 dict 一样使用它们。以下列表显示了如何通过使用类型提示将自定义类包含在函数定义中。

列表 6.8 在自定义类中使用类型提示

```
from collections import namedtuple

Task = namedtuple("Task", "title description urgency")

class User:
    pass       ❶

def assign_task(pending_task: Task, user: User):
    pass
```

❶ 使用 pass 语句作为占位符

事实：pass 语句用于满足代码的语法要求。作为一个占位符，pass 语句不执行任何操作。在类定义的主体中，我们需要编写代码来实现类。然而，在这种情况下，我们可以使用 pass 来验证类定义。

如列表 6.8 所示，我们定义了两个类：Task（使用命名元组技术）和 User（使用典型的类定义）。当这些类被定义后，我们可以立即使用它们。Python 知道这些类是类型，并且它们可以被用来指示函数定义中参数的类型。

与容器对象一起工作

我们了解到，一些内置数据类型，如列表和元组，是容器，因为它们可以包含其他对象。当涉及到这些容器的类型提示时，您可能会注意到，为容器本身提供类型并不总是足够有意义的。假设我们有一个用于完成多个任务的函数，如下所示。

列表 6.9 使用容器类型的类型提示

```
def complete_tasks(tasks: list):
    for task in tasks:
        pass
```

函数定义显示 tasks 参数是一个列表对象，但它没有指定列表中包含的对象类型。因此，人们可能会使用包含 str 对象的列表或包含 Task 对象的列表：

```
complete_tasks(["Laundry", "Museum"])

complete_tasks([Task("Laundry", "Wash clothes", 5), 
➥ Task("Museum", "Egyptian exhibit", 4)])
```

当您向函数添加特定操作时，您可以使 str 或 Tasks 对象兼容，但为 tasks 参数提供具体性更符合用户友好性。它是 str 对象的列表还是 Task 对象的列表？下一列表显示了函数的修改版本。

列表 6.10 使用特定内容类型的容器类型提示

```
def complete_tasks_hinted(tasks: list[Task]):
    for task in tasks:
        pass
```

事实：Python 近期版本中的类型提示功能正在演变。如果您不使用 Python 的最新版本，某些功能可能不可用。

除了列表之外，您还可以使用一对括号跟在列表后面来包含包含对象的预期数据类型。在我们的例子中，我们期望列表对象包含 Task 对象，而不是 str 对象。通过这种改变，您会注意到，当您使用不兼容的数据类型的列表对象时，IDE 会给出警告，如图 6.5 所示。

![CH06_F05_Cui](img/CH06_F05_Cui.png)

图 6.5 当容器包含不兼容数据类型的对象时显示警告。截图来自 Python IDE PyCharm。由于 IDE 的实时代码分析，在您指定与类型提示不符的参数后，IDE 会显示警告弹出菜单。

除了列表之外，最常见的容器数据类型是 dict、tuple 和 set。表 6.1 总结了各自包含对象的类型提示。

表 6.1 常见内置容器对象的类型提示

| 容器类型 | 代码示例 | 说明 |
| --- | --- | --- |
| list | list[str] | 包含 str 对象的列表 |
| list[int] | 包含 int 对象的列表 |
| tuple | tuple[float, int] | 包含 float 对象和 int 对象的元组 |
| tuple[float, ...] | 包含多个 float 对象的元组 |
| dict | dict[int, str] | 使用 int 对象作为键和 str 对象作为值的字典 |
| dict[int, list[int]] | 使用 int 对象作为键和 int 对象列表作为值的字典 |
| set | set[int] | int 对象的集合 |
| set[str] | 包含 str 对象的集合 |

接受多种数据类型

函数可以接受特定参数的不同数据类型。在列表 6.6 中，generate_stats 函数的 measures 参数是一个数字列表。但如果我们使用数字元组，这个函数的工作方式也将相同。在这种情况下，我们应该使用类型提示来指示参数可以是多种类型，如下一列表所示。

列表 6.11 指定多个类型

```
from statistics import mean, stdev

def generate_stats(measures: list[float] | tuple[float, ...]) 
➥  -> tuple[float, float]:
    measure_mean = mean(measures)
    measure_std = stdev(measures)
    return measure_mean, measure_std
```

要为参数指定多个类型，我们使用竖线 | 来分隔类型。值得注意的是，如果你有超过两种类型，你可以使用多个竖线：

```
para0: int | float | str | list
```

### 6.3.4 讨论

Python 在早期并不支持类型注解，但逐渐配备了类型注解功能。Python 标准库的一个主要补充是用于高级类型注解的 typing 模块。你在这章中学到的知识将使你准备好学习 typing 模块中的任何新内容。为了给你一个先发优势，以下代码展示了如何使用 typing 模块使类型注解更清晰，因为它包括更高级别的类型信息（如 Sequence，它可以捕获任何序列数据类型）：

```
from statistics import mean, stdev
from typing import Sequence

def generate_stats(measures: Sequence[float]) -> tuple[float, float]:
    measure_mean = mean(measures)
    measure_std = stdev(measures)
    return measure_mean, measure_std
```

### 6.3.5 挑战

安德鲁正在构建一个用于处理财务数据的 Python 包。他在包中使用类型注解来简化用户的使用。当函数的参数是一个 int 列表或一个 str 列表时，他该如何编写类型注解？

提示：竖线表示 *或*，它不必位于类型注解之间。换句话说，它可以在类型注解中使用，例如 set[int | str]。

## 6.4 如何使用 *args 和 **kwargs 增加函数的灵活性？

当我们定义函数时，我们希望它们解决特定问题。为了调用这些函数，我们发送适用的参数，以便它们可以执行所需的操作。到目前为止，我们定义的所有函数都接受预设数量的参数，但有时所需的用例需要超过预设数量的参数。考虑内置的 print 函数的头部：

```
print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)
```

表面上看，print 函数似乎接受五个参数，其中最后四个有默认值。然而，你可能已经注意到，我们可以通过使用 print 来打印任意数量的对象，正如下一个列表所示。

列表 6.12 使用内置的 print 函数

```
word = "Hello"
numbers = [1, 2, 3]
prime_number = 11

print(word, numbers, prime_number)
# outprint: Hello [1, 2, 3] 11
```

print 可以接受多个对象的原因是在对象参数之前使用了 *，这意味着一个可变数量的（零个或更多）位置参数。这种参数指定技术通常表示为 *args。使用 *args 使得 print 函数足够灵活，可以接受任意数量的对象。值得注意的是，还有另一种与指定可变数量的 *关键字* 参数密切相关的技术，表示为 **kwargs。在下一节中，你将学习如何使用 *args 和 **kwargs 定义具有良好灵活性的函数。此外，我们还将介绍有关参数类别的关键概念。

### 6.4.1 了解位置参数和关键字参数

你可能已经注意到，当我们调用函数时，在括号中，我们有时直接使用参数，有时使用在指定参数之前的前缀标识符。我们对这两种类型的参数有不同的术语。

当参数有相关标识符时，它们是**关键字参数**，这些标识符在函数体中用于引用这些参数。当参数没有相关标识符时，它们是**位置参数**。换句话说，Python 根据函数定义中的顺序，根据参数的位置处理这些参数。为了理解关键字参数和位置参数的区别，考虑一个简单的函数：

```
def multiply_numbers(a, b):
    return a * b
```

对于一个典型的函数，如 multiply_numbers，我们可以将参数设置为位置参数或关键字参数。图 6.6 展示了调用此函数时使用两个参数的几种方法。

![CH06_F06_Cui](img/CH06_F06_Cui.png)

图 6.6 展示了在函数调用中使用位置参数和关键字参数。如果参数前面有标识符，它们是关键字参数。如果参数没有标识符，它们是位置参数。

从图 6.6 中展示的各种示例中，我们可以总结出以下关于使用位置参数和关键字参数的关键点：

+   **当你使用位置参数时，这些参数的顺序很重要**。参数将与函数头部的原始参数匹配。

+   **当你使用关键字参数时，这些参数的顺序不重要**。参数将根据提供的关键字/标识符使用。

+   **当你同时使用位置参数和关键字参数时，必须将位置参数放在任何关键字参数之前**。否则，你会引发语法错误。

现在你已经了解了位置参数和关键字参数的区别，我们准备讨论定义可变数量的位置参数和关键字参数。

仅位置参数和仅关键字参数

图 6.6 显示，在调用函数时，参数可以设置为位置参数或关键字参数。也就是说，当你用参数调用函数时，Python 会遵循特定的顺序来确定参数与函数定义中的对应关系。如果参数是关键字参数，Python 将它们与定义中的相应参数匹配。如果参数是位置参数，Python 将根据它们的位置处理它们。一般来说，我们不限制参数（无论是位置参数还是关键字参数）的设置方式。

有两种更高级的方式来指定参数的设置方式：**仅位置参数**只能按位置设置，而**仅关键字参数**只能用标识符设置。如果你还记得，sort 方法有如下头部：sort(*, key=None, reverse=False)。星号*表示所有其后的参数都应该仅作为仅关键字参数设置。

通过强化仅关键字参数，你迫使读者使用关键字参数，这样他们就能确切知道正在设置哪些参数。如果你想某些参数只能作为关键字参数设置，可以使用这个特性。

对于仅限位置参数，看看 sum 函数：sum(iterable, /, start=0)。/ 指定它之前的参数应仅作为位置参数设置。这个特性可能很有用，但在你的代码中，你很少需要设置只能作为位置参数使用的参数。

### 6.4.2 接受可变数量的位置参数

在 print 函数（列表 6.12）中，*objects 允许我们打印任意数量的对象，这提高了其灵活性。在本节中，你将学习如何定义一个接受可变数量位置参数的函数。

为了便于讨论，我将从一个简单的函数开始，其目的是将任意数量的对象转换为它们对应的字符串表示。显然，我们不知道会有多少对象被发送到函数调用中。因此，我们希望这个函数具有灵活性，就像 print 函数一样。下面的代码片段显示了该函数：

```
def stringify(*items):
    print(f"got {items} in {type(items)}")
    return [str(item) for item in items]
```

使用 *args 作为元组

在函数的头部，我们使用 *items 来表示该函数可以接受任意数量的位置参数。本质上，你使用星号 (*) 符号来在参数名前。既然我们知道这个函数头，用户可以用任意数量的位置参数调用它，那么下一个问题是如何在函数体中使用这些位置参数。

因为我们在代码中包含了一行打印参数的代码，print(f"got {items} in {type(items)}"), 我们可以调用 stringify 来检查 items 的内容：

```
>>> stringify(1, "two", None)
got (1, 'two', None) in <class 'tuple'>
['1', 'two', 'None']                      ❶
```

❶ 函数的返回值将在控制台打印。

从输出中，我们知道所有位置参数都被打包到一个名为 items 的元组对象中。因此，我们可以对 items 应用任何元组相关技术。在示例中，我们使用列表推导技术迭代 items 对象。

将 *args 作为最后一个位置参数

当你期望用户调用一个接受除了 *args 之外的其他指定位置参数的函数时，你应该将 *args 放在末尾。考虑对 stringify 函数的修改版本：

```
def stringify_a(item0, *items):
    print(item0, items)
```

当我们调用 stringify_a 时，Python 会知道相应地解析位置参数。第一个参数传递给 item0，其余参数传递给 items：

```
>>> stringify_a(0)
0; ()
>>> stringify_a(0, 1)
0; (1,)
```

显然，stringify_a 函数是有效的。现在看看一个无效的修改：

```
def stringify_b(*items, item0):
    print(item0, items)
```

当我们用位置参数调用 stringify_b 时，Python 无法确定哪个参数对应哪个参数。items 表示任意数量的位置参数，Python 也不知道在哪里停止，就像这个例子一样：

```
stringify_b(0, 1)
# ERROR: TypeError: stringify_b() missing 1 required keyword-only argument: 
➥ 'item0'
```

当我们只用位置参数调用 stringify_b 时，我们会遇到 TypeError，错误信息告诉我们我们缺少关键字参数 item0。因此，如果我们把 items 设置为关键字参数，我们就可以使用 stringify_b：

```
>>> stringify_b(0, item0=1)
1 (0,)
```

虽然函数调用是有效的，但我们的初衷是定义一个只能用位置参数调用的函数。基于这个假设，我们应该记住将*args 放在位置参数列表的末尾。

### 6.4.3 接受任意数量的关键字参数

在 6.4.2 节中，我们学习了如何创建一个可以接受任意数量位置参数的函数。作为对比，我们可以定义一个可以接受任意数量关键字参数的函数。按照惯例，我们使用**kwargs**来表示关键字参数的可变性。在本节中，你将了解**kwargs**。

为了便于讨论，我将从一个涉及**kwargs**的简单函数开始。以该函数为例，以下是使用**kwargs**的关键点：

```
def create_report(name, **grades):
    print(f"got {grades} in {type(grades)}")
    report_items = [f"***** Report Begin for {name} *****"]
    for subject, grade in grades.items():
        report_items.append(f"### {subject}: {grade}")
    report_items.append(f"***** Report End for {name} *****")
    print("\n".join(report_items))
```

将**kwargs**作为字典使用

我们知道，可变数量的位置参数被打包成一个元组对象。以类似的方式，可变数量的关键字参数被打包成一个单一的对象：字典。让我们通过调用 create_report 函数来验证这一点：

```
create_report("John", math=100, phys=98, bio=95)
# output the following lines:
got {'math': 100, 'phys': 98, 'bio': 95} in <class 'dict'>
***** Report Begin for John *****
### math: 100
### phys: 98
### bio: 95
***** Report End for John *****
```

从打印输出中，你可以轻松地看到这些关键字参数形成了一个字典对象。使用这个字典对象，我们可以使用相关的字典方法。在这个例子中，我们通过使用 items 迭代所有键值对。

将**kwargs**作为最后一个参数

当你在函数中使用**kwargs**时，你应该记住语法规则，即**kwargs**应该放在所有其他参数之后。与此规则相关，位置参数应该放在所有关键字参数之前。图 6.7 显示了这些参数的一般顺序。

![CH06_F07_Cui](img/CH06_F07_Cui.png)

图 6.7 函数定义中位置参数和关键字参数的放置顺序。一般来说，位置参数应该始终在关键字参数之前。*args 应该是最后一个位置参数，**kwargs 应该是最后一个关键字参数。

### 6.4.4 讨论

虽然使用*args 和**kwargs**有助于提高定义的函数的灵活性，但对于函数的用户来说，它对适用参数的说明不够明确。因此，我们不应该滥用这个特性。只有在你无法知道函数期望接受多少位置参数或关键字参数时，才应考虑使用*args 和**kwargs**。一般来说，在函数定义中使用显式命名的位置参数和关键字参数是首选的，因为这些参数名称清楚地表明了参数的预期行为。

### 6.4.5 挑战

让我们继续讲述关于柯里（Cory）的故事，他在大学里教授 Python 编程。学生们知道，一个带有**kwargs**的函数可以接受任意数量的关键字参数，如下面的例子所示：

```
def example(**kwargs):
    pass
```

为了测试学生对调用函数的知识，他创建了一个调用前面示例函数的方法列表：

```
example(a=1, b=2)

example(1, 2)

example(2a=1, 2b=2)

example()
```

如果你是一名学生，你会知道哪些技术是有效的，哪些不是吗？是什么使得一些调用无效？

提示 关键字参数使用标识符。Python 对标识符有特定的规则。例如，它们不能以数字开头。

## 6.5 如何为函数编写合适的文档字符串？

当我们遇到一个新函数时，通常会查阅其文档以了解如何使用它。例如，你可以使用内置的 isinstance 函数来检查一个对象是否属于特定类型。但你不知道如何调用这个函数。除了在网上查找信息外，还有没有其他方法来获取相关信息？答案是肯定的——借助内置的 help 函数，如下所示。

列表 6.13 使用 help 获取文档字符串

```
>>> help(isinstance)
Help on built-in function isinstance in module builtins:

isinstance(obj, class_or_tuple, /)
Return whether an object is an instance of a class or 
➥  of a subclass thereof.

A tuple, as in ``isinstance(x, (A, B, ...))``, may be given as the 
➥  target to check against. This is equivalent to 
➥  ``isinstance(x, A) or isinstance(x, B) or ...`` etc.
```

如列表 6.13 所示，我们使用 help 函数检索 isinstance 函数的文档字符串。尽管这种技术不太为人所知，但你也可以通过访问其特殊属性 __doc__ 来检索一个函数的文档字符串：

```
>>> print(isinstance.__doc__)
Return whether an object is an instance of a class or 
➥  of a subclass thereof.

A tuple, as in ``isinstance(x, (A, B, ...))``, may be given as the 
➥  target to check against. This is equivalent to 
➥  ``isinstance(x, A) or isinstance(x, B) or ...`` etc.
```

如果你不知道，Python 使用*docstrings*来指代函数、类或模块的文档，以解释这些事物的功能。在我们的例子中，我们正在查看 isinstance 函数的文档字符串，它提供了如何使用 isinstance 的具体说明。更重要的是，你可以通过在 Python 控制台中简单地调用 help 来方便地访问文档字符串，而不依赖于任何外部资源。在本节中，你将学习如何为函数编写合适的文档字符串。

概念 *docstring* 是一个字符串，它以这种方式记录模块、类、函数或方法，使用户知道如何正确使用它们。

### 6.5.1 检查函数文档字符串的基本结构

函数的文档字符串位于函数头部下方的一个多行字符串。按照惯例，我们使用三引号来包围字符串。只要它们匹配，你可以使用双引号或单引号来形成三引号。在本节中，我们将回顾函数文档字符串的基本结构。

对于这个多行字符串，作为最佳实践，需要包含三个关键元素：函数的摘要、参数和返回值。如果你的函数可以抛出一个或多个异常，你希望指定它们，作为第四个元素。图 6.8 显示了函数文档字符串的构建元素。

![CH06_F08_Cui](img/CH06_F08_Cui.png)

图 6.8 Google 风格的函数文档字符串。需要包含三个元素：摘要、参数和返回值。如果函数抛出任何异常，也需要指定。

值得注意的是，Python 程序员在文档字符串风格上还没有达成共识。图 6.8 中显示的文档字符串被称为 Google 风格，因为它是由 Google 官方推荐的。不同的 Python 用户和 IDE 已经采用了多种风格。作为最常用的 Python IDE 之一，PyCharm 将所谓的*reStructuredText (reST)*风格作为文档字符串的默认选项；图 6.9 显示了示例。

![CH06_F09_Cui](img/CH06_F09_Cui.png)

图 6.9 PyCharm 使用的 reST 风格的函数文档字符串。关键元素与其他风格的文档字符串相同：摘要、参数、返回值和异常（如有）。

虽然 Python 程序员通常在函数文档字符串应包含哪些元素上达成一致，但每个程序员都有权选择一个首选风格或遵循公司的约定。在本节中，我们将坚持使用 reST 风格。在下一节中，我们将讨论定义每个元素的适当方法。

可维护性 在项目中坚持特定的文档字符串风格很重要。文档的一致性对于可读性和可维护性都是必不可少的。

### 6.5.2 将函数的动作指定为摘要

函数文档字符串的第一个元素是函数的摘要。摘要应该是简洁的，如果可能的话，只占用一行。它提供了函数执行动作的高级描述。

例如，在列表 6.13 中，我们看到了内置的 isinstance 函数的文档字符串。其摘要清楚地指出了函数的动作：返回一个对象是否是某个类或其子类的实例。我们在创建自己的摘要时应该使用相同的理念。值得注意的是，对于一些简单的函数，可能只需要一行作为文档字符串。在这种情况下，摘要构成了整个文档字符串。以下简单的函数代表了这种情况：

```
def doubler(a):
    """Return the number multiplied by 2"""
    return a * 2
```

### 6.5.3 记录参数和返回值

在为函数提供摘要之后，创建函数文档字符串的下一步是记录函数使用的每个参数。在 reST 风格中，每个参数以`:param`开头，不同的参数作为单独的行列出。对于每个参数，我们需要提供以下信息：

+   *参数名称*—它应该与函数头中使用的完全一致。

+   *参数类型*—你期望参数是什么类型的数据？请指定它。

+   *描述*—根据参数的直观性，提供有用的描述以帮助用户理解该参数是什么，或者如果其目的不明确，为什么需要它。

+   *默认值*（可选）—如果参数有一个默认值，请指定它。值得注意的是，如果你选择特定值作为默认值的原因不明确，你需要提供简要的说明。

你可以在以下列表中看到这些指南的实际应用。

列表 6.14 简单函数的文档字符串示例

```
def quotient(dividend, divisor, taking_int=False):
    """
    Calculate the product of two numbers with a base factor.

 :param dividend: int | float, the dividend in the division
 :param divisor: int | float, the divisor in the division
 :param taking_int: bool, whether only taking the integer part of 
  ➥ the quotient; default: False, which calculates the 
  ➥  precise quotient of the two numbers

    :return: float | int, the quotient of the dividend and divisor
    """
    result = dividend / divisor
    if taking_int:
        result = int(result)
    return result
```

列表 6.14 中的示例提供了三个参数所需的文档字符串，包括参数名称、类型和说明。此外，由于 taking_int 有一个默认值，它也在文档字符串中提到。当一个参数的文档字符串超过一行时，请记住在第二行和后续行中插入一些缩进，以便清楚地划分不同的参数。

从可读性的角度来看，我们为函数本身（quotient）和所有参数（被除数、除数和 taking_int）使用有意义的名称。在使用函数定义时，使用有意义的名称是关键，因为这些名称可以提供关于函数的直观信息。如果它们命名得当，用户可能甚至不需要检查文档字符串就能理解函数。

可读性 为了最佳的可读性，一切都应该有意义的命名。使用长名称是可以的，因为自动补全是常见 IDE 的一个功能。在你写下前几个字母之后，你可以选择所需的名字。

换句话说，你在定义函数时的目标是使其易于用户理解和使用，最大限度地减少他们必须参考函数的文档字符串的可能性。请记住，文档字符串应该是你函数的备用信息源。

对于函数的返回值，文档字符串使用 :return 来指示返回值的类型和说明。说明应该是简洁且易于理解的。

### 6.5.4 指定可能抛出的任何异常

当你的函数可能抛出任何异常时，你应该在文档字符串中指定它们，这样当用户阅读文档字符串时，他们就会知道可能遇到的异常，并可以避免或处理它们。

让我们考虑 quotient 函数，它包括除法操作被除数 / 除数。我们知道如果除数为 0，除法是未定义的，我们可以看到如果我们尝试将一个数字除以 0 会发生什么：

```
1 / 0
# ERROR: ZeroDivisionError: division by zero
```

因此，我们应该在文档字符串中指定这样的异常，如以下列表所示。

列表 6.15 在文档字符串中指定可能的异常

```
def quotient(dividend, divisor, taking_int=False):
    """
    Calculate the product of two numbers with a base factor.

    :param dividend: int | float, the dividend in the division
    :param divisor: int | float, the divisor in the division
    :param taking_int: bool, whether only taking the integer part of 
    ➥  the quotient; default: False, which calculates the 
    ➥  precise quotient of the two numbers

    :return: float | int, the quotient of the dividend and divisor

 :raises: ZeroDivisionError, when the divisor is 0
 """
    if divisor == 0:
        raise ZeroDivisionError("division by zero")    ❶
    result = dividend / divisor
    if taking_int:
        result = int(result)
    return result
```

❶ 明确抛出 ZeroDivisionError 异常

在列表 6.15 中，我们明确检查除数是否为 0，并在其为 0 时抛出 ZeroDivisionError 异常。请注意，即使我们没有明确抛出这个异常，当我们调用类似 quotient(1, 0) 这样的操作时，Python 也会在适用的情况下抛出 ZeroDivisionError 异常。在这里，我明确抛出这个异常，因为我想要展示一个由函数抛出的异常应该如何在文档字符串中进行记录。

相关地，当我们创建自己的 Python 模块时，我们经常需要自己定义自定义异常，以便在创建的函数中明确抛出这些自定义异常。我在第 12.5 节中介绍了自定义异常。

### 6.5.5 讨论

创建函数的文档字符串有不同的风格。关键是始终如一地坚持特定的风格。如果你在一个团队中工作，使用团队商定的风格。如果你只为自己的函数/模块编写代码，采用你最习惯的风格。请记住，代码的一致性是任何项目持续可维护性的关键。

### 6.5.6 挑战

杰瑞过去通常使用 reST 风格为其文档字符串，如列表 6.15 所示。他现在加入了一家使用 Google 风格对所有文档进行编写的公司。作为一个最佳实践，如果他使用 Google 风格重写列表 6.15 中的文档字符串，那么文档字符串会是什么样子？

提示图 6.8 展示了一个使用 Google 风格的文档字符串。

## 摘要

+   你应该考虑为大多数调用中值相同的参数设置默认值。当使用默认值时，用户不再需要设置它们，这使得使用较少参数的函数调用更容易阅读。

+   当你为可变参数设置默认值时，例如列表，不要使用构造函数 list()，因为函数是在定义时进行评估的，包括默认参数。使用构造函数会导致不同的函数调用操作相同的可变对象，并产生不期望的副作用。为了避免这种陷阱，你应该使用 None 作为可变参数的默认值。

+   每个 Python 函数都有一个返回值——要么是显式返回的值，要么是隐式返回的 None。

+   一个函数可以返回多个值，这些值形成一个单一的元组对象。你可以在函数调用之后使用元组解包技术来检索单个项。这样，读者可以更清楚地了解你将如何使用返回值。

+   虽然 Python 是一种动态类型语言，但我们可以使用类型提示来为函数的参数和返回值提供有用的类型信息。当你将类型提示纳入函数定义中时，你会使你的函数更易于阅读，使用户更容易理解你的函数。更重要的是，现代 IDE 可以利用函数的类型提示，并在使用不兼容类型的对象作为参数时提供实时警告。

+   当我们调用函数时，我们通常会传递所需的参数。当参数使用标识符时，它们被称为关键字参数。相比之下，没有标识符且基于其位置解析的参数是位置参数。位置参数应始终放在关键字参数之前。

+   大多数情况下，最好定义一个固定数量的位置参数和关键字参数。然而，在某些情况下，有必要定义接受可变数量位置参数和/或关键字参数的函数，这些参数分别表示为 *args 和 **kwargs。

+   如果你的函数要公开使用，你需要提供文档，称为文档字符串。函数的文档字符串应包括函数的摘要、所有参数、返回值以及可能的异常（如果有）。

+   开发者会使用不同的风格来编写文档字符串。当你为你的函数编写文档字符串时，务必采用一种特定的文档字符串风格，并保持一致地使用。当你一致地应用文档字符串，这将使你更容易开发和维护你的代码（你只需要熟悉一种风格），同时也会让读者更容易理解。
