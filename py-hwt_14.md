# 10 对象的基础知识

本章涵盖

+   检查对象

+   展示一个对象的生命周期

+   复制一个对象

+   解决变量：LEGB 规则

+   理解对象的调用性

在 Python 中，对象无处不在，因为 Python 是一种设计上就是面向对象编程（OOP）的语言。我们在应用程序中不断与对象打交道。因此，了解使用对象的基本知识非常重要，尤其是自定义类的实例对象，因为它们是应用程序中最普遍的数据模型。例如，在一个函数中，我们期望用户可能发送不同类型的数据，我们可以通过相应地处理适用的数据类型来增加这种灵活性。作为另一个例子，当我们有一个工作副本需要更新，同时保持原始对象完整以便在需要撤销更新时使用时，复制一个对象是必要的。在本章中，我将介绍对象的基础知识。当然，本章并不旨在详尽无遗，因为 Python 中的一切都是对象，我无法涵盖对象使用的所有方面。另外，要注意的是，一些部分针对特定问题（例如第 10.4 节是关于在不同作用域中更改变量），但我会通过解决特定问题来涵盖更一般的话题（例如变量的查找顺序）。

## 10.1 我如何检查一个对象类型以改进代码的灵活性？

我们总是与各种对象打交道，例如函数、类和实例。让我们以自定义函数为例。我们的大部分编码工作都涉及编写函数：定义输入、执行操作和提供输出。函数的输入通常具有特定的类型要求；相应地，用户必须使用一种特定类型的数据来调用函数。考虑以下函数，它根据我们在任务管理应用程序中的任务紧急程度来过滤任务列表（任务参数）：

```
def filter_tasks(tasks, by_urgency):
    pass
```

我们的第一反应可能是 by_urgency 参数应该是一个整数，例如 4 和 5 作为可能的参数。因此，函数可能有以下实现：

```
def filter_tasks(tasks, by_urgency):
    filtered = [x for x in tasks if x.urgency == by_urgency]
    return filtered
```

提醒：使用此功能，您需要创建任务类（第八章）并创建一些实例作为任务参数。

在函数体中，我们使用列表推导来选择与 by_urgency 参数提供的紧急程度匹配的任务。然而，完全有可能有一个允许用户使用这种方式过滤具有多个紧急程度的任务的特性：filter_tasks([4, 5])。为此特性，函数应该有以下的实现：

```
def filter_tasks(tasks, by_urgency):
    filtered = [x for x in tasks if x.urgency in by_urgency]
    return filtered
```

而不是比较整数值，现在我们使用列表中的项来检查任务的紧急程度是否在提供的紧急程度值中。

为了适应这两种情况，我们应该有一个机制来检查 `by_urgency` 参数并相应地过滤任务。这种检查对象类型的方式是对象 *自省* 的一个例子——检查对象以找出其特征，例如类型、属性和方法。在本节中，我们将回顾对象自省的关键技术及其使用场景，主要关注提高代码的灵活性。以 `filter_tasks` 函数作为我们的工作对象，我们将编写一个可以接受不同类型输入的单个函数。

概念 *自省* 是在程序执行过程中检查对象的类型或属性，如属性的行为。

### 10.1.1 使用 `type` 检查对象类型

在 10.1 节的代码示例中，为了在 `filter_tasks` 函数中处理整数或列表作为参数的灵活性，我们需要检查参数的类型。在本节中，我们将看到我们可以使用哪些内置函数来检查对象类型。

你可能首先想到的函数是 `type`。对一个对象调用 `type` 返回其类型，你已经在几个地方看到过这种用法。以下代码片段展示了几个例子，作为快速复习：

```
print(type(4))
# output: <class 'int'>

print(type([4, 5]))
# output: <class 'list'>
```

如预期，数字 4 的类型是 `int`，而 `[4, 5]` 的类型是 `list`。我们知道如何获取一个对象类型的信息，所以接下来要问的问题是，我们如何将对象的类型与期望的类型进行比较。如果你过度思考比较的问题，可能得不到答案，答案是：将对象的类型与类进行比较：

```
assert (type(4) is int)

assert (type([4, 5]) is list)
```

问题：当你比较两个对象时，`==` 和 `is` 是否相同？

基于这些比较，我们现在可以更新 `filter_tasks` 函数以处理两种调用场景，如下一列表所示。请注意，我们通过假设 `by_urgency` 参数只有两种可能性：整数和列表来简化条件。

列表 10.1 比较对象类型与类

```
def filter_tasks(tasks, by_urgency):
    if type(by_urgency) is list:
        filtered = [x for x in tasks if x.urgency in by_urgency]
    else:
        filtered = [x for x in tasks if x.urgency == by_urgency]
    return filtered
```

如此列表所示，当 `by_urgency` 是一个列表时，我们检查列表中是否存在紧迫性，而当 `by_urgency` 是一个整数时，我们比较每个任务的紧迫级别与数字。

### 10.1.2 使用 `isinstance` 检查对象类型

另一个有用的自省函数是 `isinstance`，它检查一个对象是否是特定类的实例。正如你将在本节中看到的，`isinstance` 与 `type` 执行类似的工作，但它是检查对象类型的首选方法。

当你学习为函数创建适当的文档字符串（第 6.5 节）时，你使用了 `isinstance` 函数的帮助，但我没有扩展其用法的讨论。现在是我们正式学习我们可以使用 `isinstance` 做些什么的时候了：

```
assert isinstance(4, int)

assert isinstance([4, 5], list)
```

第一个参数是对象，第二个参数是特定的类。实际上，第二个参数也可以是类的元组，这允许你灵活地检查对象与多个类。观察这个特性：

```
passed_arg0 = [4, 5]
passed_arg1 = (4, 5)

assert isinstance(passed_arg0, (list, tuple))
assert isinstance(passed_arg1, (list, tuple))
```

如果你的函数接受列表或元组，例如，你可以在单个 `isinstance` 调用中组合测试，如前面的代码片段所示。请注意，这些类之间的关系相当于一个“或”评估：

```
assert isinstance([4, 5], list) or isinstance([4, 5], tuple)
```

使用 `isinstance` 函数，我们可以将 `filter_tasks` 函数更新为可以处理 `by_urgency` 作为整数或列表，如下所示。

列表 10.2 使用 `isinstance` 检查对象类型

```
def filter_tasks(tasks, by_urgency):
    if isinstance(by_urgency, list):
        filtered = [x for x in tasks if x.urgency in by_urgency]
    else:
        filtered = [x for x in tasks if x.urgency == by_urgency]
    return filtered
```

当你比较列表 10.1 和 10.2 时，你可能注意到 `type` 和 `isinstance` 都确定对象是否为特定类型。*但它们并不相同*。

当我们使用 `type` 来确定对象的类型时，我们正在进行一对一的比较：对象的类型与指定的类型。相比之下，`isinstance` 更灵活，它是一对多的比较；它不仅检查类，还检查其超类。也就是说，`isinstance` 考虑了类继承，而 `type` 则没有。听起来很复杂？这里有一个通用示例：

```
class User:
    pass

class Supervisor(User):
    pass

supervisor = Supervisor()

comparisons = [
    type(supervisor) is User,
    type(supervisor) is Supervisor,
    isinstance(supervisor, User),
    isinstance(supervisor, Supervisor)
]

print(comparisons)
# output: [False, True, True, True]
```

从第一次和第二次比较中，你可以看出，当你使用 `type` 时，获得类型信息是针对直接类特定的：Supervisor。相比之下，尽管 supervisor 是 Supervisor 类的实例，而不是 User 类，但 `isinstance` 也使用了 Supervisor 是 User 子类的信息，即使你检查实例与超类 User，它也会返回 True。

这种灵活性很重要，即使我们的函数使用 `isinstance` 检查特定类型，例如 User，如果我们通过发送 Supervisor（一个名为 user 的参数）的实例来调用该函数，它仍然有效，因为这样的实例通过了 `isinstance(user, User)` 检查。

可维护性 为了提高类型检查的稳健性，你应该在检查对象类型时使用 `isinstance`，因为这个函数不仅考虑对象的直接类，还考虑类的子类。

### 10.1.3 以通用方式检查对象类型

在列表 10.1 和 10.2 中，我们假设传递的 `by_urgency` 参数是整数或列表。但如果另一个用户尝试以 `filter_tasks(tasks, (4, 5))` 的方式调用 `filter_tasks` 函数，那么这就不太友好。也就是说，用户不是使用列表，而是使用元组对象来调用函数。正如你所看到的，为了使我们的函数更加灵活，仅检查参数类型与特定类型是相当受限的。在本节中，我们将看到如何更通用地获取对象类型信息。

我们知道在检查对象类型时，`isinstance` 优于 `type`。此外，我们可以在 `isinstance` 中指定多个类。因此，下一个列表显示了在 `filter_tasks` 函数中检查 `by_urgency` 对多个类的有效解决方案。

列表 10.3 使用 `isinstance` 检查对象类型与多个类

```
def filter_tasks(tasks, by_urgency):
    if isinstance(by_urgency, (list, tuple)):
        filtered = [x for x in tasks if x.urgency in by_urgency]
    else:
        filtered = [x for x in tasks if x.urgency == by_urgency]
    return filtered
```

如您所预期的那样，更新后的 filter_tasks 函数可以处理 list 和 tuple 作为 by_urgency 参数。但用户也可能希望用 set 对象调用此函数：filter_tasks(tasks, {4, 5})。当前的实现无法处理此调用。理论上，我们可以将 set 添加到 isinstance 函数调用中。问题是，还有许多其他类似列表的数据类型，例如 pandas 库中的 Series，也可以用于 by_urgency。因此，考虑到您还可以定义自定义类，不可能逐一列出所有这些类型。我们应该有一种机制来通用地检查对象的类型。

在标准库中，collections.abc 模块定义了几个 *抽象基类*（其中 abc 的名称由此而来），可以用来测试一个特定类是否具有属性或方法，这在编程中被称为 *接口*。

概念 在面向对象编程（OOP）中，*接口* 代表实体（如类或包）定义的属性、函数、方法、类以及其他适用组件，开发者可以使用它们。

与当前主题相关的是 Collection 抽象类，它需要三个关键的特殊方法：__contains__（检查项目是否存在：item in obj），__iter__（可转换为迭代器：iter(obj)），以及 __len__（检查项目数量：len(obj)）。list、tuple、set 以及许多其他类型的数据容器，包括 Series，都实现了这些方法，并且它们都是 Collection 的具体（而非抽象）类。因此，我们可以将 filter_tasks 函数更新为更通用的形式，以检查 by_urgency 参数的类型，如下所示。

列表 10.4 检查对象类型与抽象类

```
from collections.abc import Collection

def filter_tasks(tasks, by_urgency):
    if isinstance(by_urgency, Collection):
        filtered = [x for x in tasks if x.urgency in by_urgency]
    else:
        filtered = [x for x in tasks if x.urgency == by_urgency]
    return filtered
```

通过使用抽象 Collection 类，我们可以适应所有类似集合的数据类型，而无需识别用户可能发送的类的多样性，这有助于提高我们代码的灵活性。

如您从这些部分中看到的那样，我们通过使用 type 和 isinstance 检查参数类型，逐渐提高了我们函数的灵活性，使用一种类型、多个确定类型以及通用类型。图 10.1 提供了这些用法的视觉总结。

![CH10_F01_Cui](img/CH10_F01_Cui.png)

图 10.1 使用 type 和 isinstance 检查对象的类型信息。cls、cls0 和 cls1 指的是特定的类，而 abs_cls 指的是一个可能代表无限多个使用该接口的类的抽象类。

### 10.1.4 讨论

检查对象的类型是对象自省的一个基本方面。有太多其他自省技术无法全面涵盖。作为开发者，当您使用一个您不熟悉的库时，您不必在网上查找信息，而是可以运行 dir(obj)，这将返回对象的所有可用属性和方法。

collections.abc 模块还有许多其他的抽象基类。其中一个抽象类是 Sequence，list 是 Sequence 的具体类。另一个抽象类是 Iterable，它定义了 __iter__ 接口。

### 10.1.5 挑战

在列表 5.1 中，我们定义了以下函数来检查一个对象是否是可迭代的：

```
def is_iterable(obj):
    try:
        _ = iter(obj)
    except TypeError:
        print(type(obj), "is not an iterable")
    else:
        print(type(obj), "is an iterable")
```

我们提到 Iterable 是 collections.abc 模块中的一个抽象类。你能利用 Iterable 类重写 is_iterable 函数吗？

提示：如果一个对象是可迭代的，其类必须实现了 __iter__ 并具有 Iterable 类的相应接口。

## 10.2 实例对象的生存周期是什么？

当项目规模扩大时，你定义自己的自定义类。当你学习如何实现自定义类（第八章和第九章）时，你会遇到与自定义类实例创建相关的各种术语。理解这些实例的生存周期是一项基本技能，它使你，Python 开发者，能够正确地操作这些实例。

在本节中，我将通过具体示例回顾实例对象的关键事件。在这个过程中，你会看到描述基本编程概念的术语，这些术语是你与开发者有效沟通所必需的。其中一些术语在第八章中有介绍；我将在这里简要回顾它们，并将讨论置于对象的生存周期背景中。

### 10.2.1 实例化对象

实例对象的生存周期始于其创建，称为 *实例化**。本节回顾了实例化过程。

提醒：*实例化* 是创建特定类实例对象的过程。

对于一些内置数据类型，如 str 和 list，我们可以使用字面量来创建实例，例如 "Hello, World!" 用于 str 实例，[1, 2, 3] 用于 list 实例。除了用于创建内置数据类型的这些字面量之外，更普遍的情况是调用类的构造函数。考虑以下 Task 类（并注意我正在保持其实现尽可能简单，以便我可以专注于向您展示最相关的内容）：

```
class Task:
    def __new__(cls, *args):
        new_task = object.__new__(cls)
        print(f"__new__ is called, creating an instance at {id(new_task)}")
        return new_task

    def __init__(self, title):
        self.title = title
        print(f"__init__ is called, initializing an instance 
           ➥ at {id(self)}")
```

在 Task 类中，除了 __init__ 方法外，我们还实现了 __new__ 方法。请注意，我们通常不会实现 __new__，因为在这个方法中我们不需要担心太多。在这里，在 __new__ 和 __init__ 中，我们添加了两个 print 函数调用，这样我们就可以看到每个函数何时被调用。更重要的是，打印的消息将告诉我们实例的内存地址（使用 id 函数），这样我们就可以为了跟踪目的知道对象的身份。有了这个类，让我们看看当我们创建实例对象时会发生什么：

```
task = Task("Laundry")

# output the following lines:
__new__ is called, creating an instance at 140557771534976    ❶
__init__ is called, initializing an instance at 140557771534976

print("task memory address:", id(task))
# output: task memory address: 140557771534976
```

❶ 在你的计算机上期望不同的内存地址。

当我们调用 Task 构造函数时，首先调用 __new__ 方法，创建实例而不分配任何属性；在这个阶段，它是一个全新的对象，正如方法名所示。这一步的目的是在内存中为对象分配一个特定的槽位。这也是为什么我们可以获得实例的内存地址。

下一步是调用 __init__ 方法，其中新创建的实例完成属性分配以完成初始化过程。正如相同的内存地址所示，我们在 __new__、__init__ 和创建的任务变量中始终处理同一个对象。将这些观察结果综合起来，图 10.2 展示了实例化过程。

![CH10_F02_Cui](img/CH10_F02_Cui.png)

图 10.2 自定义类的实例化过程。在调用自定义类的构造函数之后，幕后，__new__ 和 __init__ 方法依次被调用，其中 __new__ 创建新对象，__init__ 完成初始化过程。最终，构建结果导致实例对象的创建。

### 10.2.2 在适用命名空间中保持活跃

你通过调用类构造函数来创建一个实例。接下来，你使用创建的实例。本节介绍了命名空间概念。你会发现创建的实例在适用命名空间中保持活跃，允许其被使用。

我们通过运行 task = Task("Laundry") 创建了 Task 类的实例对象，其中变量 task 代表实例对象。在代码的后续部分，我们可能想要检索任务的标题属性，如下所示：

```
title_output = f"Title: {task.title}"
```

当我们编写这一行代码时，我们隐含地假设任务变量指向我们定义的变量：Task 类的实例。然而，当 Python 尝试运行这一行代码时，它并不知道我们的假设；相反，它需要一个机制来定位任务变量，以便它可以创建 f-string。查找变量的机制涉及 *命名空间*，它跟踪已定义的变量。

概念作为一个字典，*命名空间* 跟踪其空间内已定义的变量。当你使用变量时，命名空间可以帮助定位变量的信息。

假设 Task 类在同一个 Python 文件中定义，并且创建了 task 实例，这形成了一个模块。在这个模块中，我们有一个 *全局命名空间* 跟踪所有变量，我们可以通过调用 globals 函数来检查这些变量：

```
print(globals())
# output the following data:
{'__name__': '__main__', '__doc__': None, '__package__': None, 
➥ '__loader__': <class '_frozen_importlib.BuiltinImporter'>, 
➥ '__spec__': None, '__annotations__': {}, '__builtins__': 
➥ <module 'builtins' (built-in)>, 'Task': <class '__main__.Task'>,
➥ 'task': <__main__.Task object at 0x7fd6280af280>}
```

你可以将命名空间想象成字典，其中活动变量是键，相应的值（对象）是值。前面的例子突出了两个变量：Task 类和 task 实例。在我们定义类并创建实例之后，这两个对象都进入命名空间，并且无论何时我们使用这些变量，都可以找到它们。作为一个快速参考，以下身份比较显示'Task'和'task'的值确实是类和实例对象：

```
assert Task is globals()["Task"]

assert task is globals()["task"]
```

在创建实例之后，我们可以使用它，因为它可以通过查找已注册创建实例的全局命名空间来解析。

### 10.2.3 跟踪引用计数

当一个对象在命名空间中处于活动状态时，Python 会跟踪有多少其他对象持有对该对象的引用，以进行内存管理。这个重要的事件在幕后发生，许多现代面向对象的语言都有类似的功能。在本节中，我们将讨论跟踪引用计数的机制。

计算机有固定数量的内存。当我们的应用程序运行时，我们创建对象，这些对象会消耗内存。我们添加的对象越多，我们的应用程序使用的内存就越多。如果我们继续创建对象，我们的计算机可能会耗尽内存，导致我们的应用程序崩溃，甚至可能冻结计算机。因此，我们的应用程序应该有一种机制，在我们不再使用对象时从内存中删除对象。"引用计数"就是这样一种机制。

理解对象和变量之间的区别

要理解引用计数是如何工作的，我们首先需要理解对象和变量之间的区别。当我们运行 task = Task("Laundry")时，会发生两件不同的事情：

+   创建一个实例对象，创建实际对象及其相关数据存储在内存中。

+   对象通过变量 task 进行引用，使用标签来引用内存中底层的对象。

值得注意的是，对象和标签之间的关系可能会改变。在 Python 这样的动态类型语言中，我们可以将不同的对象赋给相同的标签；与标签关联的对象仍然存在于内存中，但现在标签引用了新的对象（图 10.3）。

![CH10_F03_Cui](img/CH10_F03_Cui.png)

图 10.3 对象和变量之间的关系。在赋值语句中，内存中创建了一个 Task 类的实例对象，并且这个对象与 task 变量相关联。后来，我们将 str 对象赋值给 task 变量。这种重新赋值破坏了 task 与实际 Task("Laundry")对象之间的先前关联，并创建了 task 与 str 对象之间新的关联。

如图 10.3 所示，我们通过将 task 赋值给 Task 类的实例来创建一个名为 task 的变量，这样变量 task 就引用了 Task 实例对象。当我们将相同的变量 task 赋值给另一个 str 对象时，task 不再引用 Task 实例对象；相反，它引用了 str 对象。

增加和减少引用计数

现在我们理解了对象和变量之间的区别，并且我们知道变量在内存中代表对底层对象的引用。这种对对象的引用从初始赋值语句开始计为 1。本节展示了我们如何改变引用计数。

在我们尝试改变一个对象的引用计数之前，我们应该找到一种方法来跟踪引用计数。在 Python 中，我们可以使用 sys 模块中的 getrefcount 函数：

```
import sys

task = Task("Laundry")

assert sys.getrefcount(task) == 2
```

上述示例中有两个对 Task 实例对象的引用。等等，不应该只有一个引用——赋值中的 task 变量吗？这是一个很棒的问题。答案是，在 getrefcount 函数调用中使用变量会创建对对象的另一个引用，使得当前的引用计数为 2。更普遍地说，在函数中使用变量会增加底层对象的引用计数。

我们知道如何跟踪一个对象的引用计数，并且我们可以进行一些实验来操纵对象的计数。为了增加这个计数，一个常见的方法是将变量包含在数据容器中，例如字典或列表对象：

```
work = {"to_do": task}
assert sys.getrefcount(task) == 3

tasks = [task]
assert sys.getrefcount(task) == 4
```

在这两种情况下，使用 task 在字典和列表对象中都会增加引用计数 1。我们已经看到了引用计数的增加，现在是时候看看我们如何可以减少计数了。常见的方法是使用 del 语句：

```
del tasks

assert sys.getrefcount(task) == 3
```

在移除任务后，我们移除对实例对象的引用；因此，引用计数减少 1。我们也可以删除工作来减少引用计数 1，但总是做同样的事情会显得很无聊。而不是删除字典对象，我们可以通过用不同的值替换 task 来操作工作对象，在这种情况下，我们也移除了对 Task 实例的引用：

```
work["to_do"] = "nothing"

assert sys.getrefcount(task) == 2
```

你可以看到 Python 是如何响应和即时地跟踪引用计数的。但引用计数最终会怎样呢？让我们继续探索实例对象的生命周期。

### 10.2.4 对象的销毁

10.2.3 节讨论了 Python 如何跟踪引用计数。关键是当一个对象的引用计数达到零时，Python 会销毁该对象，以便它占用的内存可以被系统释放以供使用。在本节中，我们将更详细地探讨销毁过程。

与构建过程一样，销毁过程通常通过 Python 中的自动引用计数来处理。为了更深入地了解销毁过程，我们可以覆盖 __del__，与对象销毁相关的特殊方法，如下面的列表所示。

列表 10.5 在类中覆盖 __del__

```
class Task:
    def __init__(self, title):
        print(f"__init__ is called, initializing an instance 
        ➥ at {id(self)}")
        self.title = title

    def __del__(self):
        print(f"__del__ is called, destructing an instance at {id(self)}")
```

使用这个更新的 Task 类，让我们编写一些代码来回顾初始化和全局命名空间过程：

```
task = Task("Homework")
# output: __init__ is called, initializing an instance at 140557504542416

assert "task" in globals()
```

为了手动将引用计数设置为 0 以触发销毁过程，我们可以使用 del 语句：

```
del task
# output: __del__ is called, destructing an instance at 140557504542416

assert "task" not in globals()
```

如您所见，对 task 调用 del 会调用 __del__ 特殊方法。通过交叉检查内存地址，我们确实移除了我们创建的相同实例。值得注意的是，在销毁后，“task”也从命名空间中移除，我们不能再访问 task 变量。如果您坚持尝试，您将看到错误：

```
title_output = f"Title: {task.title}"

# ERROR: NameError: name 'task' is not defined. Did you mean: 'Task'?
```

### 10.2.5 讨论

本节讨论了对象生命周期中的主要事件，以自定义类的实例对象为例。将所有关键点综合起来，图 10.4 展示了对象生命周期的整体图景。

![CH10_F04_Cui](img/CH10_F04_Cui.png)

图 10.4 对象生命周期中的关键事件。对象从构造开始，在适用的命名空间中变得活跃。在其使用过程中，Python 跟踪其引用计数。当没有对象引用时，Python 销毁它，使其占用的内存再次可用。

与 Python 一起工作的好处是这些事件在很大程度上是自动的；Python 在幕后做繁重的工作。除非您正在构建内存密集型应用程序，否则您不需要担心这些底层事件。尽管如此，这些概念是面向对象编程的基础，如果您也在学习另一种面向对象编程语言，这些知识可以加速您的学习过程。

我还没有提到的一个关键模块是 gc，其名称代表 *垃圾回收**。此模块具有处理内存管理的先进算法，同时与引用计数机制一起工作。当发生循环引用时，引用计数无法销毁对象，例如。这种问题场景发生在两个或更多对象相互引用，并且它们的引用计数永远不会达到 0。感兴趣的读者可以探索 gc 模块，以了解这类问题（循环引用）是如何处理的。

### 10.2.6 挑战

作为一名 Python 初学者，詹姆斯特别感兴趣的是自定义类实例的引用计数是如何工作的。他有一个问题。假设他创建了一个实例变量，例如 task = Task("Homework")，并且他知道底层对象的引用计数为 1——task 变量。在函数中使用 task 变量是否会增加其引用计数？请编写一些代码来告诉他会发生什么。

提示：您可以在函数中包含 getrefcount 来检查参数的引用计数。

## 10.3 我如何复制一个对象？

当我们与一个对象一起工作时，我们可以修改其属性，但我们也可能想要保留其原始属性，以防我们需要取消修改。这种需求在许多应用中很常见。在我们的任务管理应用中，一个功能允许用户编辑现有的任务。在用户进行一些更改后，他们可以保存更新或取消编辑。在这个用例中，我们创建原始任务的副本，以便我们有新的副本来跟踪更新，并将原始副本作为备份。在本节中，你将学习正确复制对象的方法。

### 10.3.1 创建（浅）拷贝

在 Python 中，copy 模块为对象提供了与复制相关的功能。本节展示了如何进行复制。更确切地说，它讨论了创建浅拷贝而不是深拷贝；第 10.3.2 节区分了这两个过程。

假设我们已经为我们的应用创建了一个名为 Task 的以下类。为了简单起见，该类只实现了 __init__ 和 __repr__：

```
class Task:
    def __init__(self, title, desc):
        self.title = title
        self.desc = desc

    def __repr__(self):
        return f"Task({self.title!r}, {self.desc!r})"

    def save_data(self):
        # update the database
        pass
```

在应用中，用户可以查看任务列表，并且如果他们想的话可以编辑特定的任务。例如，他们可能想要编辑以下实例的 Task：

```
task = Task("Homework", "Math and physics")
```

如果用户对编辑满意，则更新后的任务将被保存，如果用户取消编辑，则原始任务中的所有内容都将保持不变。因为 Task 类的实例有一个字典表示，创建副本的一个简单解决方案可能使用字典对象作为原始实例的“非正式”副本：

```
task_dict = task.__dict__

task_dict_copied = task_dict.copy()

print(task_dict_copied)
# output: {'title': 'Homework', 'desc': 'Math and physics'}
```

如此例所示，我们使用 __dict__ 获取字典表示。对于这个字典对象，我们可以使用它的实例方法 copy 来创建一个副本。当用户编辑任务时，我们使用字典对象来跟踪更改。然而，这个解决方案有一个复杂因素：在字典对象更新后，我们必须将其还原为 Task 的实例，以便我们可以使用 Task 类实现的其他功能。否则，我们无法对字典对象做很多事情，因为我们无法访问与任务相关的功能，如 save_data。

我们可以直接使用 copy 模块中可用的功能来复制实例的字典表示，而不是复制其字典表示。以下代码片段显示了一个更好的解决方案，它创建了一个真正的实例副本：

```
from copy import copy

task_copied = copy(task)

print(task_copied)
# output: Task('Homework', 'Math and physics')
```

事实趣闻：函数 copy 与模块 copy 具有相同的名称。这个例子并不是唯一一个函数与它的模块具有相同名称的情况。例如，datetime 模块有一个名为 datetime 的函数，所以你有时会看到 from datetime import datetime。

我们从 copy 模块中导入 copy 函数，并将实例 task 发送到 copy 函数。打印输出显示，复制的变量 task_copied 与 task 具有相同的数据，并确认它是原始任务的副本。使用这个复制的任务，在用户进行编辑后，我们运行 task_copied.save_data()来更新我们的数据库。

### 10.3.2 注意浅拷贝的潜在问题

在 10.3.1 节的开始，我提到有两种复制方式：浅复制和深复制。复制函数正在创建一个浅复制。但浅复制和深复制是什么？在本节中，我将展示这些类型复制的区别，并讨论可能由浅复制引起的问题。

对于我们的任务管理应用程序，假设我们可以为每个任务有标签。为了满足这个需求，我们的 Task 类可能看起来像这样：

```
class Task:
    def __init__(self, title, desc, tags = None):
        self.title = title
        self.desc = desc
        self.tags = [] if tags is None else tags    ❶

    def __repr__(self):
        return f"Task({self.title!r}, {self.desc!r}, {self.tags})"

    def save_data(self):
        pass
```

❶ 三元赋值

概念 A *三元表达式* 根据逻辑条件进行评估，其格式为 value_when_true if condition else value_when_false。当你使用三元表达式来赋值时，这个过程被称为三元赋值。

使用这个更新的类，让我们创建一个实例，并在下一个列表中使用复制函数来制作一个副本。

列表 10.6 创建现有任务的副本

```
task = Task("Homework", "Math and physics", ["school", "urgent"])

task_copied = copy(task)

print(task_copied)
# output: Task('Homework', 'Math and physics', ['school', 'urgent'])
```

在应用程序中，用户开始更新任务。具体来说，用户给任务添加了另一个标签：

```
task_copied.tags.append("red")

print(task_copied)
# output: Task('Homework', 'Math and physics', ['school', 'urgent', 'red'])
```

如你所见，我们能够更新复制任务的标签。但用户决定取消这次编辑。在这种情况下，我们仍然使用原始任务的数据。因为我们没有修改原始任务，它的数据应该保持不变：

```
print(task)
# output: Task('Homework', 'Math and physics', ['school', 'urgent', 'red'])
```

我们确信原始任务有标签：['school', 'urgent']，但它为什么改变了？具体来说，它被更改为与复制任务中的列表对象匹配。这种情况不太可能是巧合，你应该怀疑。看起来 task 和 task_copied 对于标签有相同的列表对象。这个假设很容易测试：

```
assert task.tags is task_copied.tags

assert id(task.tags) == id(task_copied.tags) 
```

使用 is 或 == 检查相等性

当我在 Python 中比较两个对象时，你可能注意到有时我使用 is，而有时我使用 ==。is 比较两个对象是否是同一个对象，因此它也被称为 *身份测试*。相比之下，== 比较两个对象是否有相同的值。因为它们用于不同的比较（身份与值），所以它们应该以不同的方式使用。例如，在比较对象与 None 的常见用例中，你应该使用 is，尽管你可能见过人们使用 ==。None 是一个单例对象，这意味着只有一个对象在应用程序中持有 None。每次你使用 None 时，它都是从内存中访问的相同对象。因此，与 None 对象的比较应该使用 is，因为这种比较应该是一个身份测试。相同的身份测试旨在用于比较 task.tags 和 task_copied.tags。

另一方面，如果我们想比较两个列表对象的内存地址，我们应该使用 ==。每次我们调用对象的 id 函数时，它都会创建一个 int 对象来表示对象的内存地址。因此，调用 id 两次会创建两个不同的 int 对象，而我们只比较这两个 int 对象是否有相同的值。

如前例所示，两种等价比较（身份和内存地址）支持我们的假设，即 task_copied 的 tags 列表对象与 task 的相同。为什么会这样呢？这种意外的列表对象共享突出了浅拷贝和深拷贝之间的区别。在浅拷贝中，我们只复制最外层数据容器。在副本之间，我们共享包含的可变对象，如 tags 的列表对象。相比之下，在深拷贝中，我们不仅复制最外层容器，还递归地复制内部对象。两种类型的拷贝都让包含的不可变对象（如字符串和元组）保持不变，因为它们无论如何都无法操作这些对象。图 10.5 显示了深拷贝和浅拷贝之间的区别。

![CH10_F05_Cui](img/CH10_F05_Cui.png)

图 10.5 浅拷贝和深拷贝的区别。在浅拷贝中，最外层数据容器（或任何非容器对象，如字符串）及其不可变包含对象被复制，但不包括内部可变对象，如列表。相比之下，在深拷贝中，最外层容器及其所有内部对象都有独立的副本。灰色框表示内存中的对象。

在图 10.5 中，我们使用一个包含字符串"hello"和列表[3, 4, 5]的列表对象。当我们进行浅拷贝时，我们只复制最外层的列表对象。内部列表对象[3, 4, 5]和不可变的字符串对象"hello"在浅拷贝及其原始列表之间是共享的。相比之下，当我们进行深拷贝时，最外层容器及其可变项，即内部列表对象，为每个对象分别复制。

由于两种类型的副本处理内部可变对象的方式不同，如果你只进行浅拷贝，你可能会意外地覆盖原始对象中的数据。因此，如果你想创建两个独立的对象的真正副本，你应该创建一个深拷贝，如下一节所示。

### 10.3.3 创建深拷贝

既然我们已经知道了浅拷贝和深拷贝之间的区别，我们可以回顾一下我们应用程序的任务编辑功能。对于这个功能，我们希望原始任务和复制的任务是独立的，不共享任何内部可变对象——在我们的例子中是 tags 属性——这样我们就可以自由地更新可变属性 tags，而不会影响原始任务。基于浅拷贝和深拷贝之间的区别，这个功能要求我们创建一个深拷贝。

除了 copy 函数外，copy 模块还有一个 deepcopy 函数。该函数专门设计用来创建对象的深拷贝：

```
from copy import deepcopy

task = Task("Homework", "Math and physics", ["school", "urgent"])

task_deepcopied = deepcopy(task)

print(task_deepcopied)
# output: Task('Homework', 'Math and physics', ['school', 'urgent'])
```

在此代码中，我们使用 deepcopy 函数创建原始任务的副本。在这个阶段，我们不应该期望浅拷贝和深拷贝之间有差异，因为我们还没有操作内部可变对象。接下来，是时候看看深拷贝的有用性了：

```
task_deepcopied.tags.append("red")

print(task_deepcopied)
# output: Task('Homework', 'Math and physics', ['school', 'urgent', 'red'])

print(task)
# output: Task('Homework', 'Math and physics', ['school', 'urgent'])
```

在这个代码片段中，我们更新了深拷贝任务标签属性的数据库。值得注意的是，这个更改存在于 task_deepcopied 中，而不在 task 中——这是预期的行为，因为深拷贝会为每个内部对象创建一个独立的副本，包括可变列表对象 tags。

### 10.3.4 讨论

浅拷贝和深拷贝在复制内部可变对象时的行为不同，通常以数据容器形式存在，如列表、字典和集合。浅拷贝不会为这些内部数据容器创建副本，如果您不关心共享的内部对象，这可以节省内存。相比之下，当您期望创建具有独立数据的副本时，例如在编辑任务并希望保留其原始数据时，您应该使用深拷贝。

### 10.3.5 挑战

在示例中，我们使用 copy 模块中的 copy 和 deepcopy 函数。调用这些函数分别创建浅拷贝和深拷贝。值得注意的是，您可以在自定义类中覆盖两个特殊方法 __copy__ 和 __deepcopy__，当您使用 copy 和 deepcopy 函数时，这些方法将被触发。在覆盖 __copy__ 的情况下，假设我们更改了复制的任务的标题：“作业”->“复制的：作业”。我们还希望副本具有独特的 tags 属性副本，使其类似于深拷贝。你能实现这个功能吗？

提示：复制实例应该是实例特定的，所以 __copy__ 应该是一个实例方法。在方法体中，你应该返回一个带有更新任务标题和新的 tags 列表对象的新实例。

## 10.4 如何访问和更改不同作用域中的变量？

第 10.2 节介绍了命名空间的概念。当我们在一个 Python 模块（一个.py 文件）中定义一个类，例如 Task 时，该类被注册在全局命名空间中，其形式为一个字典：标识符是键，相应的对象是值。假设在我们的任务管理应用程序中，我们有一个名为 task.py 的模块。这个文件包含了下一列表中显示的代码。

列表 10.7 尝试更改全局变量

```
db_filename = "N/A"

def set_database(db_name):
    db_filename = db_name

set_database("tasks.sqlite")

print(db_filename)
# output: "N/A"
```

在列表 10.7 中，我们有变量 db_filename，它是我们任务管理应用程序的文件路径。通过调用 set_database，我们将 db_name 设置为 db_filename。然而，在打印输出中，db_filename 的值为“N/A”。这个结果是不预期的，因为我们认为我们已经更改了它。发生了什么？

在本节中，我将向您展示如何在这种情况下访问和更改变量。更普遍地说，这类问题涉及在不同作用域中操作变量，特别强调涉及两个关键字：global 和 nonlocal 的情况。通过这些示例，您将学习如何访问通过应用 LEGB 规则解析的变量。

### 10.4.1 访问任何变量：名称查找的 LEGB 规则

作用域和命名空间密切相关。*作用域*形成了命名空间的边界，而*命名空间*构成了作用域的内容。以 Python 模块为例，图 10.6 展示了命名空间和作用域之间的关系。

![CH10_F06_Cui](img/CH10_F06_Cui.png)

图 10.6 全局命名空间和全局作用域之间的关系。在一个模块中，全局命名空间以字典的形式跟踪所有变量，以及函数和类。全局命名空间位于全局作用域中，它定义了边界。

如图 10.6 所示，命名空间跟踪所有对象，每个对象在模块中都有自己的标识符。因此，我们可以将命名空间视为一个容器，其内部空间填充着不同的对象。作用域是容器的整个封装结构，定义了模块的边界。

从 Python 的角度解释代码时，当 Python 遇到一个变量，它试图解析该变量，这意味着它需要找到变量引用的对象。第 10.2.2 节提到，Python 在关联的作用域的命名空间中查找变量。存在不同级别的作用域，称为 LEGB 规则。

概念 *LEGB 规则* 指定了 Python 中解析变量的顺序，从局部（L），到封装（E），全局（G），再到内置（B）。

缩写词*LEGB*代表按规模递增的顺序的*局部、封装、全局*和*内置*作用域。一个模块形成一个全局作用域。在全局作用域之上，内置作用域包含所有内置函数和类的命名空间。在模块中，你可以定义一个类或一个函数，每个都形成一个局部作用域。

知识点听起来将模块的作用域称为全局可能有些奇怪。但如果你回想起模块内的函数创建了一个局部作用域，那么当作用域大于局部作用域时，将其称为全局作用域也就不足为奇了。这种逻辑可能有助于你记住这种区别。

但封装作用域又是如何呢？在我第 7.3 节介绍装饰器时，我在另一个函数内部嵌套了一个函数。对于内部函数，外部函数的局部作用域被称为*封装作用域*。图 10.7 展示了通过查找特定作用域来解析变量/函数（通常称为名称）的方式。

![CH10_F07_Cui](img/CH10_F07_Cui.png)

图 10.7 变量解析的示例。像 int 和 print 这样的函数是内置函数，它们通过查找内置作用域来解析。变量 number 和函数 outer_fun 在全局作用域中解析。变量 x 在 inner_fun 中使用，它在封装作用域中解析。number_str 和 x_str 在局部作用域中解析。

LEGB 规则按照顺序应用于变量解析。如图 10.8 所示，对于变量（或一般名称，或作为标识符的名称，它可以指代函数、列表甚至类），Python 首先搜索其局部作用域。如果名称被解析，则使用相应的值。如果没有，Python 继续搜索封装作用域。如果名称被解析，则使用该值——然后按顺序搜索全局和内置作用域。如果在 Python 检查了所有这些作用域之后，名称仍然无法解析，则会引发 NameError。

![CH10_F08_Cui](img/CH10_F08_Cui.png)

图 10.8 解析变量的通用过程：LEGB 规则。当 Python 遇到变量时，它会通过按顺序查找局部、封装（如果适用）、全局和内置作用域来尝试解析它。如果变量被解析，Python 使用该值；否则，它会引发 NameError。

### 10.4.2 在局部作用域中更改全局变量

在本节的开始，我提出了一个问题，即我们未能通过调用 set_database 函数来更改变量 db_filename。在 10.4.1 节中，您了解到 db_filename 代表一个全局变量，而 set_database 函数形成一个局部作用域。因此，这个问题被概括为在局部作用域中更改全局变量，这是本节的主题。

在我向您展示解决方案之前，请关注列表 10.7 中的代码的一部分。请注意，我正在调用 print 函数来向您展示函数局部作用域中可用的内容：

```
db_filename = "N/A"

def set_database(db_name):
    db_filename = db_name
    print(list(locals()))
```

对于第一个赋值语句（db_filename = "N/A"），我们在全局作用域中创建了一个名为 db_filename 的变量。然后，在接下来的几行中定义了 set_database 函数。如果我们检查全局命名空间，我们期望它包含 db_filename 和 set_database：

```
print(list(globals()))
# output: ['__name__', '__doc__', '__package__', '__loader__', '__spec__',
➥ '__annotations__', '__builtins__', 'db_filename', 'set_database']
```

在 set_database 函数的主体中，需要我们特别注意的代码是 db_filename = db_name，其目的是更新全局变量 db_filename。但列表 10.7 中的打印输出显示，它不起作用。

在我们找到解释之前，让我们观察另一件事。您可能已经注意到，我还包括了一行额外的代码：print(list(locals()))，它生成了 set_database 函数局部作用域中注册的对象。当我们调用这个函数时，我们应该能够观察到局部命名空间的内容：

```
set_database("tasks.sqlite")
# output: ['db_name', 'db_filename']
```

set_database 函数的局部命名空间有两个变量：db_name 和 db_filename。当 Python 执行 db_filename = db_name 这一行代码时，LEGB 规则如何分别解决 db_filename 和 db_name？

变量 db_name 只存在于局部作用域中，并且它被解析为我们用于函数调用的参数。对于 db_filename，局部和全局作用域都有一个具有该名称的变量，但根据 LEGB 规则，局部作用域中的那个被使用。由于局部作用域中的那个没有注册的值，Python 将此行代码解释为创建新变量的赋值语句，而不是更新现有的全局变量。

现在我们知道了发生了什么，理解解决方案就更容易了：使用全局关键字来表示一个特定的变量是全局的而不是局部的，如下面的列表所示。

列表 10.8 成功改变全局变量

```
db_filename = "N/A"

def set_database(db_name):
    global db_filename
    db_filename = db_name
    print(list(locals()))

set_database("tasks.sqlite")
# output: ['db_name']

print(db_filename)
# output: tasks.sqlite
```

在 set_database 函数的主体中，在赋值之前，我们表示 db_filename 是全局的，这样局部作用域就不会再次注册这个名称。接下来，我们执行赋值。Python 知道它正在更新全局作用域中的 db_filename。我们可以通过打印 db_filename 来观察更新的值（tasks.sqlite），它不再有初始值 "N/A"。

请注意，你只有在尝试在局部作用域中更改全局变量时才使用 global 关键字。如果你使用全局变量而不进行任何赋值或更新，你不需要使用 global，因为它将通过访问全局作用域来解决。

### 10.4.3 改变封闭变量

在第 10.4.2 节中，你学习了如何在局部作用域中使用 global 来改变全局变量。另一个关键字 nonlocal 用于改变局部作用域中的封闭变量。nonlocal 的使用频率低于 global，因为全局作用域无处不在，但封闭作用域仅存在于有嵌套函数的函数中。因此，我将简要介绍在本节中改变封闭变量的方法。为了帮助解释这个特性，我将使用以下列表中的简单代码示例。

列表 10.9 改变非局部变量

```
def change_text(using_nonlocal: bool):
    text = "N/A"
    def inner_fun0():
        text = "No nonlocal"

    def inner_fun1():
        nonlocal text
        text = "Using nonlocal"

    inner_fun1() if using_nonlocal else inner_fun0()
    return text

change_text(using_nonlocal=False)
# output: 'N/A'

change_text(using_nonlocal=True)
# output: 'Using nonlocal'
```

在 change_text 函数中，我们定义了一个局部变量 text。这两个内部函数形成它们自己的局部作用域；对于它们来说，change_text 函数的作用域是封闭作用域。这两个函数在是否通过使用 nonlocal 关键字将 text 声明为非局部变量方面有所不同。当你使用 nonlocal 关键字时，你是在告诉 Python 使用封闭作用域中的变量 text。

从打印输出中，我们可以看到调用内部函数 inner_fun1 成功地改变了非局部变量 text。然而，调用 inner_fun0 对非局部变量 text 没有影响，因为 Python 将 text = "No nonlocal" 解释为常规的赋值语句，而不是更新非局部变量。

### 10.4.4 讨论

第 10.4 节涵盖了 Python 如何通过遵循 LEGB 顺序（Local -> Enclosing -> Global -> Built-in）来解析变量、函数和类。当你编写涉及多个作用域的代码时，请记住哪些作用域预期解析特定的变量。由于 LEGB 顺序的复杂性，如果你需要在局部作用域中更新全局变量，请记住使用 global 关键字。不要犯愚蠢的错误，以为可以通过调用函数来更新，就像我们在列表 10.7 中尝试的那样。

### 10.4.5 挑战

约翰有 Swift 的编程背景，Swift 是用于创建 macOS 和 iOS 应用的语言。在 Swift 中，if...else... 语句可以形成一个独立于全局作用域的作用域。他如何在 Python 中找出 if...else... 语句是否有其局部作用域？

提示：创建一个全局变量，并在 if...else... 语句中尝试更改它。如果存在局部作用域，如果你不使用 global 关键字，你将无法更改其值。

## 10.5 什么是可调用性，它意味着什么？

作为一种面向对象的语言，Python 将其构建块（如包、模块、类、函数和数据）组织为不同类型的对象。因此，理解对象的特点对于编写更好的 Python 代码至关重要。在第 3.1 节中，当我们讨论在列表和元组之间进行选择时，我们讨论了可哈希性和可变性，分别指的是对象被哈希和修改的能力。

除了可哈希性和可变性之外，对象的一个关键特性是 *可调用性*——一个对象是否可以被调用。与大多数现代语言一样，我们在 Python 中通过使用一对括号（调用运算符）来调用对象。因此，如果一个对象可以用调用运算符使用，我们就说它是可调用的；如果一个对象不能用调用运算符使用，它就不是可调用的。实际上，Python 有一个内置函数，callable，可以检查对象的可调用性。我们知道我们可以调用一个函数，并且我们应该期望它是可调用的，如下所示：

```
def doubler(x):
    return 2 * x

assert callable(doubler)
```

可调用性的概念似乎很简单，但可调用性是 Python 中几个关键特性的底层机制。本节回顾了对象可调用性的重要实际含义。

### 10.5.1 区分类和函数

我们可以调用一个类，例如 Task("Homework", "Math and physics")，来创建 Task 类的实例对象。我们也可以调用一个函数，例如 print("Hello, World!")，来执行一个定义的操作。因此，类和函数都是可调用的，相同的可调用性可能会使得区分类和函数变得困难。你可能经常听到人们说 Python 有很多有用的内置函数，比如 list、range 和 sum，但并非所有这些都是函数。可调用的第一个含义涉及到类和函数之间的细微差别。

“可调用”这个概念意味着一个可以被调用的对象。当一个函数期望一个可调用对象，例如 sorted 函数的 key 参数时，你可以传递一个函数或一个类。如果你有一个实现了 __call__ 的自定义类，你也可以使用该类的实例作为可调用对象！

这些“函数”中的许多并不是函数。相反，它们是类，例如 bool、int 和 dict，与 callable 和 hash 这样的函数不同。它们之所以难以区分的主要原因是它们共享的可调用性，但从语义角度来看，这种差异是明显的。当我们调用这些类时，我们得到的是该类的实例对象，例如调用 bool 得到一个 bool 对象，调用 dict 返回一个 dict 对象。

逸事：这些内置类的名称都是小写，这与自定义类的驼峰命名法相反。将这些内置类型命名为小写是出于历史原因：在 Python 的早期版本中就是这样命名的。

相比之下，真实函数并不直接与任何底层类相关联。因此，通过调用这些函数，我们不会得到同名实例对象。例如，我们不会期望通过调用 sum 得到一个 sum 对象，或者通过调用 hash 得到一个 hash 对象。相反，我们可以通过调用 range 得到一个 range 对象，或者通过调用 slice 得到一个切片对象。

### 10.5.2 重新审视高阶函数映射

Python 函数式编程的一个表现是*高阶函数**：接受其他函数作为参数或返回函数作为输出的函数。第 7.2 节介绍了一个高阶函数 map，但它真的是一个函数吗？你的直觉可能会告诉你它是。然而，直觉可能会出错。我们将在本节中重新审视 map。

检查一个对象的最简单方法是用 print 函数调用它。我们期望一个自定义或内置函数是一个函数：

```
def do_something():
    pass

print(do_something)
# output: <function do_something at 0x7fe8180f30a0>

print(sum)
# output: <built-in function sum>
```

如果 map 确实是一个函数，我们应该期望一个打印的消息告诉我们它是一个内置函数，例如 sum。让我们看看这是否是事实：

```
print(map)
# output: <class 'map'>
```

与你想象的可能不同，map 不是一个函数。相反，它是一个类：map 类。与 map 是一个类的事实一致，调用 map 创建了一个 map 对象，就像内置类 list 和 dict 一样：

```
print(map(int, ["1", "2.0", "3"]))
# output: <map object at 0x7fe8180df700>
```

认为 map 是一个函数的误解可能源于这样的假设，即类通常使用非函数对象进行实例构造。然而，不要忘记，Python 的所有函数都是对象。因此，map 类在构造时接受函数作为参数是特殊的。

### 10.5.3 使用可调用对象作为键参数

几个 Python 函数包括一个名为 key 的参数，当函数执行排序（如 sorted）或比较（如 max）时使用。在第 3.2 节中，列表的 sort 方法使用了一个函数作为 key；我们可能有一个假设，即我们只能为 key 参数使用函数。但正如本节所讨论的，任何可调用对象都可以作为 key 参数。

使用类而不是函数作为 sorted 的键参数的最简单场景是使用内置的 str 类。假设我们想要对一个扑克牌列表进行排序。如果没有设置键参数，由于无法比较整数和字符串，排序将失败：

```
cards = [10, 1, "J", "A"]

print(sorted(cards))
# ERROR: TypeError: '<' not supported between instances of 'str' and 'int'

print(sorted(cards, key=str))
# output: [1, 10, 'A', 'J']
```

因为使用了字符串作为键，所以可以进行排序，但顺序不正确：A 应该大于 J。让我们通过创建一个名为 PokerOrder 的类来解决这个问题，如下一列表所示。

列表 10.10 创建用于排序扑克牌的自定义类

```
class PokerOrder(int):
    def __new__(cls, x):
        numbers_mapping = {'J': 11, 'Q': 12, 'K': 13, 'A': 14}
        casted_number = numbers_mapping.get(x, x)
        return super().__new__(PokerOrder, casted_number)
```

提示：当我们尝试从一个字典对象中检索值时，如果键不存在，get 方法可以包含一个回退值。

在 PokerOrder 类中，我们重写了 `__new__` 方法，这样我们就可以在构造 PokerOrder 的实例时（PokerOrder 是 int 的子类）修改默认行为。值得注意的是，如第 8.1 节所述，`super()` 创建了一个代理对象，它引用了超类 int，该超类期望接收一个数字（在我们的实现中是 casted_number）来构造一个实例。具体来说，如果牌在 2 到 10 之间，我们使用这个数字。如果牌是 J、Q、K 或 A，我们将其转换为相应的整数，这样类就可以将非数字牌映射到正确的数值。现在让我们对它们进行排序：

```
print(sorted(cards, key=PokerOrder))
# output: [1, 10, 'J', 'A']
```

### 10.5.4 将装饰器作为类创建

在第 7.3 节中，你学习了如何创建装饰器，装饰器是高阶函数，它修改被装饰的函数而不影响被装饰函数的预期操作。幕后，装饰过程将待装饰的函数发送到装饰器。也就是说，装饰过程本质上调用了一个高阶函数。因为类也是可调用的，这个特性允许我们以自定义类的形式创建装饰器，如本节所示。为了刷新你的记忆，以下代码片段显示了如何创建一个可以记录函数执行时间的装饰器：

```
import time

def logging_time(func):
    def logger(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"Calling {func.__name__}: {time.time() - start:.5f}")
        return result

    return logger
```

请注意，我只为装饰器使用了最基本元素。如果你对装饰器不熟悉，请参考第 7.3 节以获取创建装饰器的最佳实践。要将此函数转换为类，请记住类构造函数期望接收一个函数作为其参数。我们可能有以下解决方案：

```
import time

class TimeLogger:
    def __init__(self, func):
        def logger(*args, **kwargs):
            start = time.time()
            result = func(*args, **kwargs)
            print(f"Calling {func.__name__}: {time.time() - start:.5f}")
            return result
        self._logger = logger

    def __call__(self, *args, **kwargs):
        return self._logger(*args, **kwargs)
```

注意这个代码片段中的两点：

+   受保护的属性 `_logger` 用于内部存储创建的内部函数，正如我们所知，装饰过程正在创建一个闭包，这是一个内部函数。

+   我们重写了 __call__ 特殊方法，当尝试调用类的实例时会被调用。也就是说，当我们调用装饰过的函数时，我们应该调用闭包，即 _logger 属性。请注意，通过在自定义类中实现 __call__，我们使类的实例可调用。因此，如图 10.9 所示，我们应该知道除了函数和类之外，实现了 __call__ 的类的实例对象也是可调用的，就像 TimeLogger 类的情况一样。

![CH10_F09_Cui](img/CH10_F09_Cui.png)

图 10.9 三种可调用对象及其调用后的预期结果。你调用函数以获取它们的返回值。你调用类以获取实例对象。你调用一个可调用实例以获取 __call__ 方法的返回结果。

使用这个类，我们可以用相同的语法来装饰一个函数：

```
@TimeLogger
def calculate_sum(n):
    return sum(range(n))

result = calculate_sum(100_000)
# output: Calling calculate_sum: 0.00181
```

然而，请注意，装饰过的函数不再是一个函数。相反，它变成了 TimeLogger 类的一个实例对象：

```
print(calculate_sum)

# output: <__main__.TimeLogger object at 0x7fe8180de710>
```

默认情况下，我们不能调用一个实例对象。例如，我们不能写 [1, 2, 3]() 或 "Hello, World!"()。为了使这个实例对象表现得像一个函数，我们重写了 __call__ 特殊方法，它返回 _logger 属性——一个函数，因此是可调用的。换句话说，我们将实例对象的调用操作传递给它的函数属性 (_logger)，使这个实例对象可调用。

### 10.5.5 讨论

本节重点介绍 Python 对象的可调用性——它们被调用操作符 () 调用的能力。本质上，类和函数都是可调用的，这创造了大量的交叉可能性，例如作为键参数和使用自定义类创建装饰器。特别是在后一种情况下，你可以实现接受参数的复杂装饰器。使用类使得提供这种灵活性变得更容易，因为你可以向实例对象添加其他属性。

### 10.5.6 挑战

Ruby 在她的项目中创建 TimeLogger 类作为装饰器来记录函数的性能。如第 7.3 节所述，实现装饰器的一个最佳实践是使用 functools 模块中的 wraps 装饰器。她应该如何在 TimeLogger 类中使用 wraps？

提示：在我们定义内部函数之前，我们包装了装饰过的函数。

## 摘要

+   我们可以使用内置的 type 函数来检查对象的类型。在程序运行时获取类型信息使我们能够编写灵活的代码。

+   isinstance 函数可以检查一个对象是否是某个类或类元组的实例。isinstance 比 type 更灵活，因为它如果检查的类有一个超类，也会给出有效结果。

+   collections.abc 模块允许我们检查对象的通用类型，以便对实现相同接口的多个类应用相同的操作。

+   类的实例对象会经历以下过程：实例化 -> 在命名空间中激活 -> 跟踪引用计数（与其在命名空间中的激活同时发生）-> 销毁。

+   当你复制一个对象时，默认的复制行为是仅复制最外层数据容器，这被称为浅拷贝。

+   当你需要复制包含的可变对象的独立副本时，你应该创建一个深拷贝，这样你就可以在不影响原始对象的情况下操作内部的可变对象。

+   内置的 copy 模块旨在以标准方式复制对象。但如果你想要为你的类定义自定义的复制行为，你可以覆盖 __copy__ 和 __deepcopy__ 方法。

+   当 Python 需要解析一个变量或名称时，它使用 LEGB 规则（局部 -> 封闭 -> 全局 -> 内置）来找到使用名称的值。

+   当你想要在局部作用域中更改一个变量，且该变量最初定义的位置不同时，你需要使用全局或非局部关键字，前者用于全局定义的变量，后者用于封装作用域中的变量，它仅存在于嵌套函数中。

+   类和函数都可以原生调用。尽管它们具有相同的可调用性，但你仍需要了解类和函数之间的区别，尤其是在内置函数方面。由于可调用性的共享，你可以在某些常见场景中使用类和函数，例如将它们用作键参数或创建装饰器。
