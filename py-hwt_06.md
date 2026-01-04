# 5 可迭代对象和迭代

本章涵盖

+   理解可迭代对象和迭代器

+   使用可迭代对象创建常见数据容器

+   使用列表、字典和集合推导式进行实例化

+   提高 for 循环迭代

+   在 for 和 while 循环中使用 continue、break 和 else

前几章多次提到了可迭代对象，我们知道列表、元组以及许多其他内置数据类型都是可迭代的。但我们还没有明确地定义可迭代对象的概念。我们说这些数据类型是可迭代的，但并没有讨论为什么。在本章中，你将了解到它们是如何构成可迭代的。更重要的是，我们将探讨如何通过使用构造器和推导式从其他可迭代对象中创建最常见的数据模型，例如列表和字典。

对于 Python 或其他任何编程语言来说，执行重复性工作的一个基本机制是 for 循环迭代（或 while 循环，其中 for 循环更为常见）。在每次迭代中，相同的操作可以应用于可迭代对象的每个项目。我们可以通过应用内置函数，如 enumerate 和 zip，以及使用可选语句，包括 break 和 continue，来有多种方法提高 for 循环的性能。在本章中，你将了解这些主题。

## 5.1 我如何使用可迭代对象创建常见的数据容器？

可迭代对象不应该对你来说是陌生人。第二章回顾了处理字符串的基本技术，字符串是由字符组成的可迭代对象。第三章讨论了几个内置数据容器，包括列表、元组、集合和字典，所有这些都是由单个项目（或键值对）组成的可迭代对象。第四章考察了序列数据类型之间的共有方法，所有序列数据类型都是可迭代的。正如你所看到的，可迭代对象在 Python 中很普遍。

事实上，可迭代对象是许多内置数据结构构建的重要基础类型。考虑以下场景。在任务管理应用中，你有两个独立的数据来源，一个是任务 ID 号，另一个是任务标题。你需要创建一个包含 ID-标题对的字典对象：

```
id_numbers = [101, 102, 103]
titles = ["Laundry", "Homework", "Soccer"]

desired_output = {101: "Laundry", 102: "Homework", 103: "Soccer"}
```

为了创建所需输出，初学者可能会想到使用 for 循环：

```
desired_output = {}
for item_i in range(len(id_numbers)):
    desired_output[id_numbers[item_i]] = titles[item_i]
```

一个看似更高级的解决方案涉及字典推导式（第 5.2 节）和 zip 函数的使用：

```
desired_output = {key: value for key, value in zip(id_numbers, titles)}
```

然而，这些解决方案并不是最好的，因为它们没有利用到字典以及许多内置数据容器可以直接接受可迭代对象进行实例化的这一事实。本节首先回顾了什么是可迭代对象，然后继续讨论一个关键技术：通过使用可迭代对象来实例化常见内置数据容器。

实例、实例化、构造函数和构建

在面向对象编程（OOP）语言中，包括 Python，基本的数据模型是类，包括内置类如列表、字典和元组，以及我们在自己的项目中创建的自定义类。当我们创建属于类的对象，例如一个字典对象`num_dict = dict(one=1, two=2)`时，我们说我们创建了一个类的实例；因此，`num_dict`是`dict`类的一个实例。相关地，创建实例的过程被称为实例化*。*相同的实例化概念也适用于自定义类。

在实例化过程中，我们使用`dict`函数来创建字典对象，这种创建类实例的函数被称为构造函数*。*正如你可能看到或知道的，对于自定义类，构造函数是你定义的`__init__`函数。因为我们在实例化时使用构造函数，所以我们也可以将实例化称为构造。

注意：第八章更详细地介绍了实例化。

### 5.1.1 了解可迭代对象和迭代器

可迭代对象的使用不是一个孤立的主题；一个相关的关键概念是迭代器。*迭代器*是一种特殊的数据类型，我们可以通过称为*迭代*的过程从中检索其每个元素。可迭代对象和迭代器之间的关键联系是，在我们可以对它们执行任何迭代相关操作之前，所有可迭代对象都被转换为迭代器。

在底层，有两个函数在为我们做这件事：`iter`和`next`。图 5.1 显示了可迭代对象和迭代器如何通过三个步骤一起进行迭代：

1.  使用`iter`函数从一个可迭代对象中创建迭代器。迭代器被设计用来迭代可迭代对象的元素。

1.  使用`next`函数来渲染元素。在迭代器上调用`next`会检索下一个元素（如果有的话）。

1.  使用`StopIteration`异常来停止迭代。当没有更多元素可用时，调用`next`会导致`StopIteration`异常。

![CH05_F01_Cui](img/CH05_F01_Cui.png)

图 5.1 使用迭代器的迭代工作流程。迭代器通过使用`iter`函数从可迭代对象中创建。迭代器使用`next`函数来检索下一个项目（如果有的话）。当迭代器耗尽其项目时，会引发`StopIteration`异常。

为了说明迭代过程，考虑一个常见的可迭代对象，即列表对象，我们通过使用`iter`函数创建迭代器：

```
tasks = ["task0", "task1", "task2"]

tasks_iterator = iter(tasks)

tasks_iterator
# output: <list_iterator object at 0x000001F232ACEE50>   ❶
```

❶ 在你的计算机上，内存地址将不同。

我们从一个列表对象`tasks`开始，通过调用`iter`函数创建一个迭代器`list_iterator`。我们可以使用`next`函数逐个检索迭代器的项目：

```
next(tasks_iterator)
# output: 'task0'

next(tasks_iterator)
# output: 'task1'

next(tasks_iterator)
# output: 'task2'

next(tasks_iterator)
# ERROR: StopIteration
```

正如你所见，每次我们在迭代器上调用`next`时，我们都会检索下一个项目，直到我们耗尽迭代器的项目并遇到`StopIteration`异常。

本节关于使用 iter 和 next 的讨论提供了迭代工作原理的机制概述。在我们的代码中，我们很少需要自己创建迭代器。相反，Python 在幕后为我们做了繁重的工作。以 for 循环为例，这是使用可迭代对象和迭代器最常见的形式：

```
for task in tasks:
    print(task)

# output the following lines:
task0
task1
task2
```

我们在 for 循环中直接使用列表任务，无需担心创建迭代器，因为 Python 会自动处理。更重要的是，当列表迭代器耗尽时，for 循环会安全退出，因为异常已经被我们处理了。

### 5.1.2 检查可迭代性

为了更好地在我们的代码中使用可迭代对象，了解我们已覆盖的 str、list、tuple、dict 和 set 之外的数据类型是可迭代的至关重要。在本节中，你将了解如何确定特定对象是否是可迭代的。

从实际的角度来看，任何可以在 for 循环中使用的数据类型都是可迭代的。那么，确定一个对象的可迭代性的正式方法是什么呢？你可能从上一节推断出，如果一个对象可以通过 iter 函数转换为迭代器，那么它就是可迭代的。以下代码片段展示了对象（一个 int 对象与一个 list 对象）在可迭代性方面的不同行为：

```
iter(5)
# ERROR: TypeError: 'int' object is not iterable

iter([1, 2, 3])
# output: <list_iterator object at 0x000001F232A44700>
```

概念 可迭代性是指一个对象具有可迭代的特性，即它可以被转换为迭代器进行迭代。

除了检查对象的可迭代性之外，我们还应该了解除了 str、list、tuple、dict 和 set 之外，哪些常见数据类型是可迭代的。使用 iter 来确定可迭代性，我们可以得出下一列表中所示解决方案。第十二章将更详细地讨论 try...except...的工作方式。

列表 5.1 检查对象是否是可迭代的

```
def is_iterable(obj):
    try:
        _ = iter(obj)                          ❶
    except TypeError:
        print(type(obj), "is not an iterable")
    else:
        print(type(obj), "is an iterable")     ❷

is_iterable(5)
# output: <class 'int'> is not an iterable

is_iterable([1, 2, 3])
# output: <class 'list'> is an iterable
```

❶ 使用下划线表示我们不使用返回结果

❷ 当没有 TypeError 异常时，else 子句会执行。

在列表 5.1 中，为了测试一个对象是否是可迭代的，我们尝试直接使用对象调用 iter 函数。当调用此函数成功时，对象是可迭代的；当调用失败时，对象不是可迭代的。使用 is_iterable 函数，我们可以对一系列内置对象进行测试，以确定哪些数据类型是可迭代的。表 5.1 显示了常见的内置可迭代对象。

表 5.1 常见内置可迭代对象及代码示例

| 数据类型 | 代码示例 | 迭代器类型 |
| --- | --- | --- |
| str | "Hello" | str_iterator |
| list | [1, 2, 3] | list_iterator |
| tuple | (1, 2, 3) | tuple_iterator |
| dict | {"one": 1, "two": 2} | dict_keyiterator¹ |
| set | {1, 2, 3} | set_iterator |
| range | range(3) | range_iterator |
| map | map(int, ["1", "2"]) | map |
| zip | zip([1, 2], [2, 3]) | zip |
| filter | filter(bool, [1, None]) | filter |
| enumerate | enumerate([1, 2, 3]) | enumerator |
| reversed | reversed("Hello") | reversed |

（¹ 当迭代字典时，默认是迭代其键。以下两个操作是等效的：for key in dict 和 for key in dict.keys()。你可以迭代字典对象的值和项。有关更多信息，请参阅第 5.3.7 节。）

在表 5.1 中，你会注意到一些我还没有介绍的数据类型，例如 map 和 zip。第 5.1.3 节讨论了这些可迭代类型中的一些。

### 5.1.3 使用可迭代对象创建内置数据容器

在第二章中，我们学习了集合数据类型，包括列表、集合、元组和字典，也称为数据容器。在简单场景中，当涉及少量元素时，我们可以使用各自的字面量形式来创建数据。

如列表 5.2 所示，我们创建了一些数据容器，而没有使用它们的构造函数。相反，我们使用其特殊的语法要求来指定数据，例如列表对象使用方括号，集合对象使用花括号。这种实例化方法被称为*使用字面量创建实例*。

列表 5.2 使用字面量进行实例化

```
list_obj = [1, 2, 3]

tuple_obj = (404, "Connection Error")

dict_obj = {"one": 1, "two": 2}

set_obj = {1, 2, 3}
```

然而，当我们需要创建具有许多元素的容器数据时，使用字面量就不那么方便了。值得注意的是，这些集合数据类型都有自己的构造函数，使用相应的类名，并且它们可以接受可迭代对象来创建新的集合对象。以下列表显示了如何实现。

列表 5.3 使用可迭代对象进行实例化

```
integers_list = list(range(10))             ❶
assert integers_list == [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

integers_tuple = tuple(integers_list)       ❷
assert integers_tuple == (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

dict_items = [("zero", 0), ("one", 1), ("two", 2)]
integers_dict = dict(dict_items)            ❸
assert integers_dict == {'zero': 0, 'one': 1, 'two': 2}

even_numbers = (-2, 4, 0, 2, 4, 2)
unique_evens = set(even_numbers)            ❹
assert unique_evens == {0, 2, 4, -2}
```

❶ 调用列表构造函数

❷ 调用元组构造函数

❸ 调用字典构造函数

❹ 调用集合构造函数

如列表 5.3 所示，列表、元组、字典和集合构造函数可以接受一个可迭代对象来创建相应的对象。从可迭代对象创建对象的技术在现实生活中的项目中经常使用，当我们处理许多种类的可迭代对象且涉及的数据相关时。因此，我们经常利用这一特性从现有的可迭代对象中创建新的数据。

问题 *字符串* 是字符的可迭代对象。假设我们有一个 str 对象：letters = "ABCDE"。从 letters 中创建字符列表 ["A", "B", "C", "D", "E"] 的最佳方法是什么？

假设我们的项目有一个字符串列表对象，每个字符串代表一个浮点数：numbers_str = ["1.23", "4.56", "7.89"]。为了进行下一步的计算，我们需要将字符串转换为浮点数。我们可以通过使用 map 来实现这种转换，它将一个函数应用于可迭代对象的每个项目，并创建一个 map 迭代器：

```
numbers_str = ["1.23", "4.56", "7.89"]

numbers_float = list(map(float, numbers_str))

assert numbers_float == [1.23, 4.56, 7.89]
```

在前面的代码示例中，map 函数将内置的 float 函数（确切地说，是 float 构造函数）应用于每个字符串，然后列表构造函数使用创建的 map 迭代器来创建一个浮点数列表对象。

瞧，map 函数是一个高阶函数，它接受一个函数作为参数。更多内容请参阅第 7.2 节。

与其他数据容器相比，dict 类型的构造器是特殊的，因为它要求可迭代对象中的每个元素都由两个元素组成，键和值以配对的方式存在。除了使用包含两个元素的元组列表外，从现有的可迭代对象创建 dict 对象的一种常见方法是通过使用 zip 函数将两个可迭代对象连接起来。这种情况与我之前提出的是一样的：如何从两个列表对象创建 dict 对象。以下是解决方案：

```
zipped_tasks = dict(zip(id_numbers, titles))

assert zipped_tasks == {101: "Laundry", 102: "Homework", 103: "Soccer"}
```

这个操作的魔力在于 zip 函数将 id_numbers 和 titles 并排连接，形成一个 zip 迭代器，该迭代器生成由每个可迭代对象中的一个项目组成的元素。图 5.2 显示了 zip 函数的工作方式。

![CH05_F02_Cui](img/CH05_F02_Cui.png)

图 5.2 zip 函数从多个可迭代对象创建迭代器。在示例中，我们使用了两个可迭代对象。zip 函数将每个可迭代对象在相应位置的项连接起来。请注意，在 zip 函数中使用的可迭代对象的顺序很重要，因为创建的元组按照可迭代对象的顺序存储项。

在图 5.2 中，示例使用两个可迭代对象来创建迭代器：一个生成两个元素元组的 zip 对象。这两个元素的元组是 dict 构造器所需要的，第一个元素成为键，第二个元素成为相应的值。在实际项目中，你通常会使用 zip 函数来创建 dict 对象。

这个 zip 和那个 zip

zip 函数将两个或多个可迭代对象连接起来，每个可迭代对象向 zip 迭代器的元素贡献一个项目。大多数时候，你在 zip 函数中使用两个可迭代对象，这模仿了你现实生活中的夹克拉链的动作。因此，如果你对 zip 函数的作用感到困惑，想想你的夹克拉链是如何工作的：将两排牙齿连接起来，这些牙齿交替排列以形成一对。

你可能知道 zipping 是一个文件压缩概念。在 Python 中，zipfile 模块提供了与 zip 和 unzip 文件相关的功能。

### 5.1.4 讨论

除了 Python 的标准库之外，可迭代对象在第三方库中也被大量使用。例如，NumPy 中的 ndarray 和 pandas 库中的 Series 可以接受可迭代对象进行实例化。如果你的工作涉及数据科学，你会发现将数据在不同类型的可迭代对象之间转换非常方便。

### 5.1.5 挑战

作为一名有抱负的金融分析师，Ava 正在学习 Python 以用于她的工作。她对连接多个可迭代对象的 zip 函数很着迷，她想知道 zip 如何与多个可迭代对象一起工作。你能帮她编写一些代码来尝试 zip 三个可迭代对象吗？通常，可迭代对象中的项目数量是不同的。你能找出如果你使用 zip 来连接不同数量的可迭代对象会发生什么吗？

提示：两个可迭代对象在 zip 之后形成两个元素的元组。当一个可迭代对象比其他可迭代对象短时，当它的元素首先被用完时，较短的可迭代对象就没有东西可以贡献了。

## 5.2 列表、字典和集合推导式是什么？

如果你问一个中级 Python 程序员哪个特性是最 Pythonic 的，你可能会得到答案*列表推导式*，这是一种创建列表对象的简洁方法。以下代码片段展示了列表推导式看起来是什么样子：

```
numbers = [1, 2, 3, 4]
squares = [x * x for x in numbers]

assert squares == [1, 4, 9, 16]
```

如你所见，列表推导式看起来不像字面量，因为它没有直接列出项，但它也不像构造函数方法，因为它没有调用 list。列表推导式是 Python 的一个常用特性。*Pythonic*意味着它简洁且易于阅读（当然，前提是你了解这项技术）。除了列表推导式之外，还有字典和集合推导式可用于创建字典和集合对象。在下一节中，你将了解这些推导技术以及你应该避免的一些陷阱。

### 5.2.1 使用列表推导式从可迭代对象创建列表

我们使用不同类型的可迭代对象来存储各种数据。在项目中，我们通常需要将这些数据转换为列表对象。在本节中，你将学习如何使用列表推导式将可迭代对象转换为列表对象。假设在我们的任务管理应用程序中，我们有一个 Task 类实例对象的列表，如下所示。

列表 5.4 创建自定义类实例的列表

```
from collections import namedtuple

Task = namedtuple("Task", "title, description, urgency")    ❶

tasks = [
    Task("Homework", "Physics and math", 5),
    Task("Laundry", "Wash clothes", 3),
    Task("Museum", "Egypt exhibit", 4)
]
```

❶ 使用命名元组的自定义类

提示：*命名元组*是一种轻量级的数据模型，用于存储数据并支持点表示法。有关更多详细信息，请参阅第 3.3 节。

在我们的应用程序中，我们需要一个列表对象来获取这些任务的全部标题。一个不了解列表推导式的初学者可能会提出以下解决方案：

```
task_titles = []
for task in tasks:
    task_titles.append(task.title)

assert task_titles == ['Homework', 'Laundry', 'Museum']
```

我们使用 for 循环遍历 tasks 中的项并检索它们的 title 属性，然后将它们追加到 task_titles 列表对象中。这个解决方案是可行的，但不是最有效或最 Pythonic 的方法。更好的方法是使用列表推导式：[expression for item in iterable]，其中 expression 是对可迭代对象中每个项进行特定操作的表达式。表达式被评估后成为创建的列表中的项。以下代码片段展示了如何使用列表推导式提取任务的标题：

```
titles = [task.title for task in tasks]

assert titles == ['Homework', 'Laundry', 'Museum']
```

如此例所示，通过使用列表推导式，我们创建了一个包含所需数据的列表对象。该示例突出了使用列表推导式最显著的优点：*简洁性*。你不需要使用 for 循环，操作可以放在一行代码中。尽管一些初学者可能会觉得这项技术令人困惑，但当你对 Python 更加熟练时，你会发现列表推导式不仅简洁，而且易于阅读。

列表推导式或 map

我们使用列表推导式从一个现有的可迭代对象创建一个列表对象。值得注意的是，我们可以通过使用列表构造函数和 map 函数一起使用来创建相同的列表对象。例如，要获取标题列表，我们可以使用以下替代方案：

```
def get_title(task):
    return task.title

titles = list(map(get_titles, tasks))
```

如第 7.1 节所述，我们还可以使用 lambda 函数来消除创建 get_title 函数的需要：titles = list(map(lambda x: x.title, tasks))。

如您所见，使用列表和映射创建列表对象通常比列表推导式更冗长；因此，它通常可读性较差。我建议您使用列表推导式而不是映射方法。尽管如此，有些人更喜欢映射方法，因为它代表了一种称为 *函数式编程* 的编码风格。这种风格侧重于编写和使用函数，而不是像面向对象语言那样关注对象。

### 5.2.2 使用字典推导式从可迭代对象创建字典

dict 是 Python 中另一种关键的数据容器类型。与列表对象一样，我们可以通过使用推导式创建字典对象：字典推导式。在本节中，我将快速介绍字典推导式，因为它与列表推导式在语法上只有细微的差别。原理相同，提供了一种从现有可迭代对象创建字典对象的简洁方法。

由于字典由键值对组成，字典推导式包括两个由冒号分隔的表达式，如 {expr_key: expr_value for item in iterable}，其中 expr_key 计算为键，expr_value 计算为相应的值。另一个语法上的区别是，在字典推导式中使用花括号，而在列表推导式中使用方括号。

使用与我们的起点相同的列表对象任务，假设我们的应用程序需要一个字典对象，其中标题是键，描述是值。以下代码展示了我们如何通过使用循环和字典推导式来满足这一需求，以提供易于阅读的逐项比较：

```
title_dict0 = {}
for task in tasks:
    title_dict0[task.title] = task.description

title_dict1 = {task.title: task.description for task in tasks}

assert title_dict0 == title_dict1
```

与非 Pythonic 的 for 方法相比，字典推导式更加简洁。对于经验丰富的 Python 用户来说，它也更容易阅读，因为通过阅读它，您可以知道标题成为键，描述成为值。这种清晰度是推导式作为 Python 中创建数据容器简洁技术的另一个优点。

### 5.2.3 使用集合推导式从可迭代对象创建集合

在第 3.5 节中，我们了解到当关注成员测试时，集合对象是完美的数据模型。因此，我们经常需要将其他可迭代对象转换为集合对象。我们可以通过集合推导式实现这种转换，{expression for item in iterable}，其中表达式计算为集合的项。在本节中，您将了解集合推导式。

提示：由于底层实现使用哈希表，集合对象中的项查找需要恒定的时间，这种现象称为 *O(1) 时间复杂度*。

集合推导式使用花括号而不是方括号。在所有三种推导技术中，你可能注意到所使用的符号与它们的字面形式相同：[]用于列表，{:}用于字典，{}用于集合。因此，如果你对推导的符号感到困惑，想想它们的字面形式。

以下代码片段展示了与 for 循环方法相比，集合推导式创建集合对象时的简洁性。我们使用 task.title 来获取每个任务的标题，这些标题将添加到创建的集合对象中：

```
title_set0 = set()      ❶
for task in tasks:
    title_set0.add(task.title)

title_set1 = {task.title for task in tasks}

assert title_set0 == title_set1 == {'Homework', 'Laundry', 'Museum'}
```

❶ 创建一个空集合需要一个集合构造函数，因为空集合没有字面形式。

需要注意的一件事是，类似于集合构造函数（例如：set([1, 1, 2, 2, 3, 3]) = {1, 2, 3}），集合推导式会自动为你删除重复项，因为集合对象只存储唯一项，这是由于底层哈希实现的结果。也就是说，具有相同值（因此具有相同的哈希值；记住哈希函数的一致性）的对象在集合对象中只能有一个副本，如下例所示：

```
numbers = [-3, -2, -1, 0, 1, 2, 3]

squares = {x*x for x in numbers}

assert squares == {0, 9, 4, 1}    ❶
```

❶ 集合对象中的项是无序的。

### 5.2.4 应用过滤条件

当我们遍历可迭代对象时，有时在执行操作之前需要评估项是否满足特定标准。在本节中，你将看到如何将过滤条件应用于推导技术。

假设对于 tasks 列表，我们只想生成紧急程度大于 3 的任务的标题列表。在这种情况下，我们应该通过使用 if 语句来过滤可迭代对象。一个对列表推导式一无所知的初学者可以使用常规的 for 循环来得出以下解决方案：

```
filtered_titles0 = []
for task in tasks:
    if task.urgency > 3:
        filtered_titles0.append(task.title)

assert filtered_titles0 == ['Homework', 'Museum']
```

在 for 循环中，我们检查每个迭代的任务紧急程度，并且只有当任务通过测试时才将其添加到列表中。但 Python 风格的解决方案是将 if 语句集成到列表推导式中：[expression for item in iterable if condition]。具体来说，我们将 if 语句添加到 iterable 之后以过滤适用元素：

```
filtered_titles1 = [task.title for task in tasks if task.urgency > 3]

assert filtered_titles0 == filtered_titles1
```

虽然相关的代码在这里没有展示，但 if 语句也可以在创建字典和集合对象时用于过滤不需要的项。如果你感兴趣，可以尝试这个功能。

### 5.2.5 使用嵌套 for 循环

当我们遇到嵌套数据时，我们可能需要从嵌套结构的每一层中提取所有元素。列表对象 tasks 代表一层数据，例如，每个元素是另一层数据，因为每个任务都有自己的存储数据。在本节中，你将学习如何使用嵌套 for 循环来提取嵌套数据的内部项。

我们将从非 Python 风格的方法开始，作为直接比较。当你使用 for 循环进行迭代时，你可能知道你可以在另一个 for 循环中嵌入一个 for 循环，如下所示：

```
flattened_items0 = []
for task in tasks:
    for item in task:
        flattened_items0.append(item)

assert flattened_items0 == ['Homework', 'Physics and math', 5, 
➥ 'Laundry', 'Wash clothes', 3, 'Museum', 'Egypt exhibit', 4]
```

这种嵌套 for 循环的操作是有效的，因为 tasks 是一个包含 Task 实例的列表，每个 Task 实例都是一个命名元组——也是一种可迭代对象。列表推导式也支持相同的操作。也就是说，你可以在列表推导式中使用嵌套 for 循环。观察这个特性：

```
flattened_items1 = [item for task in tasks for item in task]

assert flattened_items0 == flattened_items1
```

在这段代码中，第一个 for 循环从列表对象 tasks 中提取每个任务，第二个 for 循环提取任务对象的每个项。这种语法可能会让一些初学者感到困惑，因为有两个 for 循环。我的建议是，他们应该像处理常规嵌套 for 循环一样阅读代码。第一个 for 指的是外层循环，第二个 for 指的是内层循环：[expression for iterable in iterables for item in iterable]。

从理论上讲，你可以有任意多的嵌套 for 循环。然而，从可读性的角度来看，我不建议使用超过两层 for 循环的推导式，正如我之前讨论的那样。

可读性 不要使用超过两层 for 循环。具有三层或更多 for 循环的列表推导式很难阅读。

### 5.2.6 讨论部分

第 5.2 节讨论了如何使用列表、字典和集合推导式作为创建列表、字典和集合对象的简洁方法。图 5.3 总结了这些技术。

你应该清楚何时应该使用推导式。也就是说，当你从一个可迭代对象开始，并希望创建列表、字典或集合类的实例时，这种情况可能是使用推导式的最佳时机。你知道我为什么说“可能”吗？有一些例外。

![CH05_F03_Cui](img/CH05_F03_Cui.png)

图 5.3 列表、字典和集合推导式的一般形式。每个推导式都涉及迭代一个可迭代对象，使用不同的语法进行推导，并创建相应的实例对象。

首先，如果你不需要操作可迭代对象中的项，你应该考虑直接使用它们的构造函数。你从一个列表对象开始，numbers = [1, 1, 2, 3]，并希望创建一个集合对象，例如。虽然这样做并没有错，但你不应该使用集合推导式：{x for x in numbers}。相反，你应该使用集合构造函数，因为它直接接受一个可迭代对象并创建一个集合对象：set(numbers)。

其次，当推导式需要复杂的表达式或深层嵌套的循环时，使用传统的 for 循环方法会更好。假设你有以下推导式：

```
styles = ['long-sleeve', 'v-neck']
colors = ['white', 'black']
sizes = ['L', 'S']

options = [' '.join([style, color, size]) for style in styles 
➥ for color in colors for size in sizes]
```

你不能说这段代码不可读，但你应该尽力使你的代码对大多数读者来说都是可读的。这里有一个替代方案：

```
options = []
for style in styles:
    for color in colors:
        for size in sizes:
            option = ' '.join([style, color, size])
            options.append(option)
```

与前面的解决方案相比，这个解决方案需要更多的代码行，但它清楚地展示了多层 for 循环，这使得代码更容易阅读和理解。

### 5.2.7 挑战

卢卡斯正在学习 Python，以便在物理学领域进行研究生研究。他已经意识到列表、字典和集合使用方括号和花括号。他想知道表达式（表达式 for 项 in 可迭代对象）能做什么。因为这个表达式使用了括号，而括号用于创建元组，所以这种方法是元组推导吗？尝试运行它，并告诉卢卡斯他将得到什么。

提示：如果这个过程是元组推导，我早就已经覆盖了。你可以使用 type 函数检查对象的性质。第 7.4 节涵盖了创建的对象。

## 5.3 我该如何使用内置函数改进 for 循环迭代？

在我们的项目中，大多数数据都期望以有组织的形式呈现。例如，在一个讨论论坛中，我们需要将帖子以标题在左侧、作者在右侧的形式排列。为了以清晰格式打印收据，我们需要逐个列出项目及其相应的价格。正如你所想象的，可以说每个项目都使用结构化信息，存储这种信息的普遍需求证明了 Python 中实现具有不同特性的各种可迭代对象的必要性。

对于结构化信息——帖子、有序项或项目中任何适用的数据——大多数情况下，数据是同质的，我们通常应用相同的操作。当你尝试将相同的操作应用于可迭代对象时，最好使用 for 循环，其形式如下（你应该熟悉它）：

```
for item in iterable:
    # the same operation goes here
```

了解这种基本形式是解决迭代相关问题的良好开端。但 Python 还有更多特性可以使 for 循环工作得更好。在本节中，你将学习 Python 对这些适用用例的实现。我会先展示一个非 Python 风格的解决方案作为起点，然后我会探索 Python 风格的解决方案。最后，我将简要解释这些函数和技术。

### 5.3.1 使用 enumerate 枚举项

许多可迭代对象是序列数据，例如列表和元组。每个项都有一个相应的索引——它在序列数据中的位置。我们经常想使用项的位置信息以及项本身的数据。在本节中，我解决这个需求，这被称为*枚举**。

假设我们的任务管理应用程序有一个 Task 类的实例对象列表。为了简单起见，Task 类是通过使用命名元组实现的，如下所示。

列表 5.5 创建自定义类实例的列表

```
from collections import namedtuple

Task = namedtuple("Task", "title description urgency")
tasks = [
    Task("Homework", "Physics and math", 5),
    Task("Laundry", "Wash clothes", 3),
    Task("Museum", "Egypt exhibit", 4)
]
```

用例是我们想以编号列表的形式显示这些任务：

```
Task 1: task1_title task1_description task1_urgency
Task 2: task2_title task2_description task2_urgency
Task 3: task3_title task3_description task3_urgency
```

如果你考虑一个解决方案，你可能会注意到唯一缺失的信息是每个任务的计数器——即任务在任务列表中的索引。因此，你可能会有以下解决方案：

```
for task_i in range(len(tasks)):
    task = tasks[task_i]
    task_counter = task_i + 1
    print(f"Task {task_counter}: {task.title:<10} 
    ➥ {task.description:<18} {task.urgency}")

# output the following lines:
Task 1: Homework   Physics and math   5
Task 2: Laundry    Wash clothes       3
Task 3: Museum     Egypt exhibit      4
```

可读性 在 f-string（在第 2.1.4 节中介绍），我们应用格式说明符，例如代码中使用的文本对齐，来格式化插值字符串。这种结构对齐提供了更好的字符串输出可读性。

该解决方案使用任务的长度创建一个范围对象。请注意，当你只向范围构造函数发送一个参数（len(tasks)，即 3）时，它被解析为停止参数；因此，范围对象包含索引 0、1 和 2。

虽然这个解决方案适用于该用例，但一个更 Pythonic 的解决方案利用 enumerate 函数，它检索项目并为每个项目生成一个计数器：

```
for task_i, task in enumerate(tasks, start=1):
    print(f"Task {task_i}: {task.title:<10} 
    ➥ {task.description:<18} {task.urgency}")
```

enumerate 函数接受一个可迭代对象并创建一个 enumerate 类型的迭代器（表 5.1）。这个迭代器每次渲染一个元组对象：（item_counter，item），即项目的计数器和来自原始可迭代对象的项目。默认情况下，计数器与每个项目的索引匹配，因此第一个项目的计数器为 0。值得注意的是，enumerate 函数接受一个可选参数 start，允许你设置第一个项目的数字。在我们的例子中，我们希望从 1 开始计数，因此在 enumerate 函数中设置 start=1。

提醒 我们还使用了元组解包（第 4.4 节）。enumerate 迭代器中的每个项目都是一个元组对象。一对一解包创建了两个变量，task_i 和 task，以同时访问计数器和项目。

### 5.3.2 使用 reversed 反转项目

在本节中，我们以相同的可迭代对象开始：5.3.1 节中的列表对象 tasks。这次，我们希望在保持原始数据用于其他目的的同时，以相反的顺序显示任务。当你看到这个需求时，你可能想到从最后一个到第一个获取项目。这种想法可能会让你想到以下解决方案：

```
for task_i in range(len(tasks)):
    task = tasks[-(task_i + 1)]
    print(f"Task: {task}")

# output the following lines:
Task: Task(title='Museum', description='Egypt exhibit', urgency=4)
Task: Task(title='Laundry', description='Wash clothes', urgency=3)
Task: Task(title='Homework', description='Physics and math', urgency=5)
```

这个解决方案通过使用任务的长度创建一个范围对象。这个解决方案的一个特别之处在于使用负索引（第 4.2 节）以原始列表对象的相反顺序检索项目。因为负索引从最后一个项目的-1 开始，我们必须在取反索引之前将 task_i 加 1。正如你可以告诉的，从正索引中找出所需的负索引并不简单。在这个用例中，一个 Pythonic 的解决方案利用 reversed 函数，如下所示：

```
for task in reversed(tasks):
    print(f"Task: {task}")
```

reversed 函数接受一个序列数据对象并返回一个反转对象。值得注意的是，反转对象是一个迭代器，它以原始列表对象的相反顺序渲染项目。与非 Pythonic 解决方案相比，该解决方案不需要处理任何索引。相反，我们使用 task 直接访问由 reversed 迭代器渲染的项目。这种无需任何索引转换的直接访问既干净又易于阅读。

### 5.3.3 使用 zip 对齐可迭代对象

当我们有多组迭代器来保存相同对象的单独信息时，我们希望执行需要所有迭代器信息的操作。在这种情况下，我们需要以某种方式连接这些迭代器。在本节中，您将了解如何使用 `zip` 函数连接迭代器。

这个用例的描述可能有些令人困惑。我将通过提供一个具体的例子来详细说明。除了任务列表对象之外，我们的应用程序还有两个列表对象——日期（任务到期时），以及位置（任务应该执行的地方）：

```
dates = ["May 5, 2022", "May 9, 2022", "May 11, 2022"]

locations = ["School", "Home", "Downtown"]
```

我们希望向用户展示以下信息：每个任务的标题、其到期日期以及任务的位置。当您看到这个需求时，您可能会认为这些迭代器包含相同项的不同方面。您可能会观察到，这些迭代器之间的一个一致元素是给定索引处的信息与同一任务相关。因此，您可能会想出以下解决方案：

```
for task_i in range(len(tasks)):
    task = tasks[task_i]
    date = dates[task_i]
    location = locations[task_i]
    print(f"{task.title}: by {date} at {location}")

# output the following lines:
Homework: by May 5, 2022 at School
Laundry: by May 9, 2022 at Home
Museum: by May 11, 2022 at Downtown
```

因为我们知道索引是一致的元素，允许我们在这些迭代器中引用相同的任务，所以我们创建一个范围对象来获取索引。然而，如果您还记得，第 5.1.3 节讨论了如何使用 `zip` 来在创建字典对象时连接两个迭代器。正如那里提到的，`zip` 对象是一个迭代器，它渲染由对齐迭代器聚合的元组对象。以下是一个使用 `zip` 函数的解决方案：

```
for task, date, location in zip(tasks, dates, locations):
    print(f"{task.title}: by {date} at {location}")
```

`zip` 函数接受多个迭代器（在我们的例子中，是三个），并将它们并排排列。作为一个迭代器，从这个函数调用创建的 `zip` 对象会渲染一个元组对象，该对象由迭代器提供的三个项组成。值得注意的是，与 `enumerate` 对象一样，您可以使用一对一的元组解包来同时创建任务、日期和位置，这显著提高了您代码的简洁性和可读性。（您会习惯这个功能，并发现它相当易于阅读。）

也可能相关的迭代器会有不同数量的项。默认情况下，`zip` 函数在最少项的迭代器耗尽后停止压缩。但如果你想让压缩与最多项的迭代器匹配，你可能想使用 `zip_longest` 函数，该函数在 `itertools` 模块中可用（见以下侧边栏）。

压缩不同数量项的迭代器

为了展示 `zip` 的工作原理，我仅使用了相同长度的迭代器。如果迭代器有不同的数量项会发生什么？

默认情况下，`zip`函数在包含最少元素的迭代对象耗尽时停止打包。例如，如果你运行`zip(range(3), range(4))`，你只会得到三个元组对象。有时，我们希望确保迭代对象具有相同数量的元素。为了强制这种一致性，Python 3.10 引入了可选参数`strict`，当设置为`True`时，指定迭代对象具有相同数量的元素。请注意，`strict`默认设置为`False`，因此使用旧版本`zip`函数的先前用法仍然有效。在不影响使用旧版本创建的代码的情况下发布新的软件版本被称为*向后兼容性*。

对于某些用例，我们希望将`zip`操作进行到包含最多元素的迭代对象耗尽为止。在这些情况下，我们应该考虑使用`zip_longest`函数，该函数存在于标准 Python 库中的`itertools`模块中。以下代码片段展示了它的用法。正如你所看到的，当较短的迭代对象耗尽时，Python 使用`None`作为填充项与较长的迭代对象的剩余元素进行打包：

```
>>> from itertools import zip_longest
>>> list(zip_longest(range(3), range(4), range(5)))
[(0, 0, 0), (1, 1, 1), (2, 2, 2), (None, 3, 3), (None, None, 4)]
```

### 5.3.4 使用链式连接多个可迭代对象

在`zip`函数中，在将各自的元素进行打包之前，可迭代对象是并排对齐的。但可能存在多个你想要以这种方式连接的可迭代对象，以便你可以按顺序检索它们的元素。也就是说，你希望连续使用这些可迭代对象而不是同时使用。在本节中，你将探索这个特性，它被称为*可迭代对象的链式连接**。假设除了`tasks`列表对象外，你还有一个保存你刚刚完成的任务的列表对象：

```
completed_tasks = [
    Task("Toaster", "Clean the toaster", 2),
    Task("Camera", "Export photos", 4),
    Task("Floor", "Mop the floor", 3)
]
```

用例是你想显示所有已完成和待完成的任务标题。当你看到这个用例时，你可能会创建一个列表对象来连接`tasks`和`completed_tasks`，从而得到以下解决方案：

```
all_tasks = tasks + completed_tasks
for task in all_tasks:
    print(task.title)

# output the following lines:
Homework
Laundry
Museum
Toaster
Camera
Floor
```

这个解决方案是可行的，但它涉及到创建一个中间列表对象。尽管当列表对象不大时通常不会出现这个问题，但如果必须处理多个大型列表对象，内存使用可能会引起关注。因此，一个更 Pythonic 的解决方案涉及使用`chain`函数：

```
from itertools import chain

for task in chain(tasks, completed_tasks):
    print(task.title)
```

与`zip_longest`函数类似，`chain`函数也存在于`itertools`模块中。`chain`函数接受多个可迭代对象以创建一个迭代器，该迭代器聚合这些迭代对象的所有元素。因此，`zip`和`chain`函数都可以接受多个可迭代对象并以不同的方式将它们连接起来。图 5.4 显示了它们之间的差异。

![CH05_F04_Cui](img/CH05_F04_Cui.png)

图 5.4 `zip`和`chain`函数都接受多个可迭代对象。`zip`函数在每个索引处将迭代对象并排连接，而`chain`函数则按顺序连接迭代对象。`zip`迭代器生成包含来自每个迭代对象的元素的元组对象。`chain`迭代器按顺序生成来自每个迭代对象的元素。该图使用两个迭代对象作为示例，并且这两个函数可以接受超过两个迭代对象。

换句话说，多个可迭代对象的迭代是通过链式迭代器处理的，这不会增加非 Pythonic 解决方案中创建中间列表对象所强加的内存开销。

### 5.3.5 使用 `filter` 过滤可迭代对象

可迭代对象由多个项组成。然而，在某些情况下，我们只想处理满足我们需求的项的子集。在本节中，你将学习如何使用 `filter` 函数过滤可迭代对象。

假设我们想要显示紧急程度等级大于 3 的任务的详细信息。正如在第 5.2.4 节中的理解技术所示，我们可以在 for 循环中应用过滤条件：

```
for task in tasks:
    if task.urgency > 3:
        print(task)

# output the following lines:
Task(title='Homework', description='Physics and math', urgency=5)
Task(title='Museum', description='Egypt exhibit', urgency=4)
```

我应该说的是，这个解决方案是完美的，如果你想出了它，我会很高兴。但稍微好一点的方法（无论是否是 Pythonic，由你决定；参见第 5.3.6 节），是使用 `filter` 函数：

```
for task in filter(lambda x: x.urgency > 3, tasks):
    print(task)
```

`filter` 函数接受一个应用于可迭代对象项的函数。每个项都会被该函数评估：如果为 True，则保留该项，如果为 False，则排除该项。在我们的例子中，我们使用了一个 lambda 函数，其中 x 指的是可迭代对象中的一个项。尽管我们在第 3.2 节讨论排序列表时看到了 lambda 函数，但它们在第 7.1 节中进行了详细讨论。现在，你可以将 lambda 视为一个返回表达式的值的常规函数——在我们的例子中，就是任务的紧急程度是否大于 3。

### 5.3.6 讨论部分

当你使用 `reversed` 时，你会创建一个具有与可迭代对象相同项但顺序相反的迭代器。你不应该将 `reversed` 与原地反转列表对象的 `reverse` 方法混淆。原地更改意味着此方法会更改原始列表对象并返回 None。因此，以下代码将无法运行！同样的区别也适用于 `sorted` 和 `sort`。前者创建一个排序后的列表对象，并且与 for 循环兼容。后者返回 None，与 for 循环不兼容：

```
tasks = ["task1", "task2", "task3"]
for task in tasks.reverse():
    pass
```

从 Python 3.10 开始，`zip` 函数有一个可选的严格参数。将严格设置为 True 要求可迭代对象的长度必须相同；否则，`zip` 函数会在最短的可迭代对象耗尽时停止。正如你在第 6.1 节中看到的，将默认值设置给参数允许用户在函数调用时省略该参数。最显著的影响是，在旧代码库中，任何对 `zip` 函数的调用，例如 `zip(list0, list1)`，即使你更新了 Python 到版本 3.10 仍然有效。该函数将被解释为 `zip(list0, list1, strict=False)`，这不需要可迭代对象具有相同数量的元素，就像 Python 3.10 之前的旧 `zip` 函数一样。这种出色的设计支持向后兼容性。

可维护性 当你向现有代码库引入新功能时，最好有向后兼容性，这样你就不需要回去修复使用旧功能的代码。

对于更高级的迭代工具，请查看 itertools 模块，它提供了各种迭代相关功能，你可以探索——不仅仅是 zip_ longest 和 chain。例如，range 对象是一个可迭代对象，它返回整数而不是小数。值得注意的是，itertools 有一个 count 函数，它创建一个迭代器来生成均匀间隔的值，包括小数。

对于 filter 函数，有些人更喜欢将其视为 Pythonic 实现。但我觉得使用 filter 函数并没有比使用 if 语句有显著改进。对我来说，使用 if 语句更明确，因为它使关键逻辑操作（条件评估）作为一个单独的代码行突出显示。是否使用 filter 或 if 语句取决于你。

### 5.3.7 挑战

在 3.4 节中，你学习了可以使用 keys()、values()和 items()来访问字典的键、值或键值对。你知道它们是否都是可迭代的吗？如果你需要迭代键值对，最好的方法是什么？

提示：items 函数返回键值对作为元组对象，你可以使用元组解包从每个元组对象中检索键和值。

## 5.4 在 for 和 while 循环中使用可选语句

到目前为止，我已经讨论了如何使用 for 循环通过遍历可迭代对象来完成重复工作。除了 for 循环之外，我们经常使用另一个重要的控制流——while 循环，来执行重复工作。如果你不熟悉 while 循环，请看下面的示例。本质上，你在 while 关键字之后指定一个条件，并在每次迭代中评估该条件。当条件为 True 时，执行主体中的代码；在示例中，当 n 为 1 和 2 时执行。当条件为 False 时，退出 while 循环；在示例中，while 循环完成后 n 变为 3：

```
n = 1
while n < 3:
    print(f"n's value: {n}")
    n += 1

print(f"n's value after while loop: {n}")

# output the following lines:
n's value: 1
n's value: 2
n's value after while loop: 3
```

这些控制流在迭代过程中执行主体中的代码。但你不总是希望对所有元素完成迭代。假设我们有一周要完成的任务列表，如下一列表所示，我们想要优先处理紧急任务，因此我们需要找到第一个紧急级别为 5 的任务。

列表 5.6 通过创建列表查找紧急任务

```
from collections import namedtuple

Task = namedtuple("Task", "title, description, urgency")  ❶

tasks = [
    Task("Toaster", "Clean the toaster", 2),
    Task("Camera", "Export photos", 4),
    Task("Homework", "Physics and math", 5),
    Task("Floor", "Mop the floor", 3),
    Task("Internet", "Upgrade plan", 5),
    Task("Laundry", "Wash clothes", 3),
    Task("Museum", "Egypt exhibit", 4),
    Task("Utility", "Pay bills", 5)
]    
```

❶ Task 是通过使用命名元组创建的类。

如果我们尝试用 for 循环来满足这个需求，我们可能会得到以下解决方案：

```
first_urgent_task0 = None
counter, task in enumerate(tasks, 1):
    print(f"---checking task {counter}: {task.title}")
    if (task.urgency == 5) and (first_urgent_task0 is None):   ❶
        first_urgent_task0 = task

print(f"***first urgent task: {first_urgent_task0}")

# output the following lines:
---checking task 1: Toaster
---checking task 2: Camera
---checking task 3: Homework
---checking task 4: Floor
---checking task 5: Internet
---checking task 6: Laundry
---checking task 7: Museum
---checking task 8: Utility
***first urgent task: Task("Homework", "Physics and math", 5)
```

❶ 当任务紧急且 first_urgent_task0 未设置时设置值

提醒：enumerate 函数为可迭代对象创建一个计数器。

正如您所看到的，for 循环在完成所需工作之前会遍历整个列表对象。如果您查看列表，您会注意到您正在寻找的任务位于开头；如果您在 for 循环中必须等待迭代完成，直到列表对象耗尽，那么这将非常低效。为什么不在找到所需任务后退出 for 循环呢？幸运的是，您可以使用两个可选语句：break 和 continue 来更改默认的迭代行为。除了这两个语句之外，Python 还有一个独特功能，允许您在 for 和 while 循环中使用 else 语句。

在本节中，我回顾了这些语句的工作原理。更重要的是，我使用实际示例向您展示这些语句如何提高您 for 和 while 循环的可读性和效率。

### 5.4.1 使用 break 语句退出循环

在前面的用例中，我们需要在遍历整个可迭代对象之前退出 for 循环。我们通过 break 语句实现这一功能，它停止迭代并立即使执行退出循环。在本节中，您将学习如何使用 break 语句。首先，快速回顾一个简单的示例，从技术角度建立对 break 如何工作的基本理解：

```
for number in range(5):
    print(f"Number: {number}")
    if number == 2:
        print("Breaking at 2")
        break

# output the following lines:
Number: 0
Number: 1
Number: 2
Breaking at 2
```

您可以看到，当数字为 2 时，for 循环停止运行，这反映了 break 的作用，立即退出 for 循环。如果您想知道，break 语句在 while 循环中也是以相同的方式工作的：

```
number = 0
while number < 100:
    if number == 2:
        print("Breaking at 2")
        break
    else:
        number += 1
        print(f"Number: {number}")

# output the following lines:
Number: 1
Number: 2
Breaking at 2
```

将这两个示例结合起来，您应该观察到一般的用法模式：我们在 if 语句中放置 break 语句以检查特定条件。在迭代过程中，条件的评估可能会改变，当它评估为 True 时，break 语句以这种方式执行，使得循环立即终止。我已经在各种场合使用过 for 循环。为了给您不同的体验，图 5.5 描述了 break 在 while 循环中的工作原理。

![CH05_F05_Cui](img/CH05_F05_Cui.png)

图 5.5 在 while 循环中 break 语句的工作原理。while 循环头部的条件在每次迭代中都会被评估。当条件为 True 时，执行将移动到 while 循环的主体。在某个点上，我们放置一个 if 语句，在其中使用 break。当这个条件评估为 True 时，break 语句执行并结束 while 循环。如果条件为 False，它将回到 while 循环的头部并再次评估条件，以确定 while 循环是结束还是继续。

现在您已经了解了 break 的工作原理，下一步是解决之前介绍的实际用例。因为您只需要找到第一个紧急任务，检索所有紧急任务需要更长的时间，因为整个列表都在迭代。一个更好的解决方案是使用 break 语句，如下一个列表所示。

列表 5.7 通过使用 break 查找紧急任务

```
first_urgent_task1 = None     ❶

for task in tasks:
    if task.urgency == 5:
        first_urgent_task1 = task
        break

assert first_urgent_task0 == first_urgent_task1
```

❶ 设置初始值

如列表 5.7 所示，for 循环遍历任务并检查每个任务的紧急程度。当它找到一个紧急任务时，迭代立即结束，因为我们已经获得了所需的信息；任何额外的操作都是浪费时间。

可维护性 你想要给 first_urgent_task1 赋予一个初始值，我将它设置为 None。如果你不设置初始值，first_urgent_task1 被设置的唯一地方是在 if 语句的体内。很可能没有紧急任务，在这种情况下，first_urgent_task1 从未设置。尝试访问从未设置的变量会导致你的应用程序崩溃。

### 5.4.2 使用 continue 语句跳过迭代

当我们与可迭代对象一起工作时，我们可能只需要对满足特定标准的某些元素应用操作。你已经了解到你可以过滤可迭代对象（第 5.3.5 节）。但你也可以跳过不符合标准的元素的操作，这可以使代码更易读。在本节中，你将学习如何使用 continue 跳过特定元素的迭代。

与 break 一样，continue 语句通过跳过当前迭代并移动到下一个迭代来改变默认的迭代行为。以下是一个简单的 for 循环，展示了 continue 的作用：

```
for number in range(5):
    if number < 3:
        continue
    print(f"Number: {number}")

# output the following lines:
Number: 3
Number: 4
```

对于前三次迭代，即 0、1 和 2，if 条件评估为 True；continue 语句执行，代码移动到下一个迭代，我们没有得到任何打印输出。直到数字变为 3，continue 语句才不执行，迭代继续到 print 函数调用。图 5.6 展示了 continue 的一般工作方式。

![CH05_F06_Cui](img/CH05_F06_Cui.png)

图 5.6 如何在 for 循环中使用 continue 语句。当迭代器生成一个项目时，for 循环体内的代码执行。在循环体中，if 语句中的条件被评估。当条件为 True 时，continue 语句执行并跳到下一个迭代。当条件为 False 时，for 循环体的执行移动到其他操作，直到执行移动到下一个迭代。当迭代器耗尽其项目并且 for 循环结束时，迭代停止。

考虑一个更实际的例子。假设我们需要对那些紧急任务应用一系列功能。如果不使用 continue 语句，我们可能会有以下实现来演示。请注意，下一列表中的代码无法运行，因为我们没有定义 do_something 方法。

列表 5.8 当满足条件时对项目应用多个操作

```
for task in tasks:
    if task.urgency > 4:
        result0 = task.do_something0()
        result1 = task.do_something1()
        if (result0 >= 0) and (result1 == "Hello"):
            task.do_something2()
            task.do_something3()
            task.do_something4()
```

在这个例子中，我们只对紧急任务应用函数。换句话说，我们不需要对紧急程度等于或低于 4 的任务应用任何函数。因此，在这种情况下，你可以考虑使用 continue 作为替代实现，如下列表所示。

列表 5.9 当满足条件时跳过迭代

```
for task in tasks:
    if task.urgency <= 4:
        continue
    result0 = task.do_something0()
    result1 = task.do_something1()
    if (result0 < 0) or (result1 != "Hello"):
        continue
    task.do_something2()
    task.do_something3()
    task.do_something4()
```

如果你比较列表 5.8 和 5.9 中的实现，你会发现主要区别在于两个地方使用了相反的评估条件。你可能想知道这两个实现有什么不同。从性能角度来看，它们没有区别，但可读性可能不同。当你需要对满足特定标准的项目执行一系列操作时，通常使用与 continue 语句（图 5.7）一起使用的互补评估条件会更易于阅读。

![CH05_F07_Cui](img/CH05_F07_Cui.png)

图 5.7 使用 continue 语句减少缩进层。如果没有 continue，for 循环需要两层缩进。相比之下，当使用相反的评估条件时，相同的 for 循环只需要一层缩进。

如图 5.7 所示，使用 continue 语句，我们可以减少所需的缩进级别。因此，我们的代码可读性更好，因为我们去除了深层嵌套的代码。比较列表 5.7 和 5.8。

### 5.4.3 在 for 和 while 循环中使用 else 语句

我们知道我们可以将 else 语句与 if 语句一起使用。本质上，if...else...语句通过检查条件来创建一个逻辑分支。当条件评估为真时，if 语句内的操作执行；否则，else 语句内的操作执行。值得注意的是，这两个语句的操作是互斥的，意味着只能运行其中一个。

在大多数编程语言中，else 语句仅存在于 if...else...语句中。Python 在这方面很特别；它允许我们在 for 和 while 循环中使用 else 语句。请注意，将 else 语句添加到 for 或 while 循环中并不是常见的做法，这可能会让许多 Python 程序员，尤其是初学者感到困惑。尽管你可能会谨慎地在 for 或 while 循环中使用 else 语句，但了解并使用这些特性在期望的使用场景中是有帮助的。在本节中，你将探索这些使用场景。

在 for 循环中使用 else

当你将 else 语句添加到 for 循环中时，它形成以下结构：

```
for item in iterable:
    # some operations
else:
    # some other operations
```

与 if...else...语句中 if 和 else 执行之间的互斥性不同，else 语句不会形成与 for 循环部分（或迭代部分）相反的分支。执行规则是 else 语句在迭代完成后只运行一次，但如果迭代因 break 语句而终止，则跳过 else 语句。下一列表中的代码显示了这一规则。

列表 5.10 for...else 语句的工作原理

```
def show_for_else_rule(breaking_number):
    for number in range(2):
        print(f"Iteration: {number}")
        if number == breaking_number:
            print(f"Break: {number}; Skip the else statement")
            break
    else:
        print("Running the else statement")
    print("Outside the for...else...")

show_for_else_rule(1)
# output the following lines
Iteration: 0
Iteration: 1
Break: 1; Skip the else statement
Outside the for...else...

show_for_else_rule(3)
# output the following lines
Iteration: 0
Iteration: 1
Running the else statement
Outside the for...else...
```

如您所见，决定是否跳过 else 语句的因素是 break 语句是否执行。简而言之：执行 break -> 跳过 else，没有执行 break -> 执行 else。因此，如果迭代不涉及 break 语句，则不需要添加 else 语句，因为它无论如何都会执行。换句话说，for...else...语句的有效用例之一是你需要在迭代部分包含一个 break 语句。

考虑一个实际用例。假设我们有一个任务列表，我们想要定位具有所需紧急水平的第一个任务。我们可能有一个使用 for...else...语句的解决方案，如下面的列表所示。

列表 5.11 for...else 语句的实际示例

```
def locate_task(urgency_level):
    for task in tasks:
        if task.urgency == urgency_level:
            working_task = task
            break
    else:
        working_task = None
    print(f"Working Task: {working_task}")

locate_task(1)
# output: Working Task: None

locate_task(4)
# output: Working Task: Task(title='Camera', 
➥ description='Export photos', urgency=4)
```

在列表 5.11 中，我们看到当迭代找到一个具有所需紧急水平的任务时，它会以跳过 else 语句的方式退出循环。然而，当所有迭代完成而没有触发 break 语句时，例如当所需的紧急水平为 1 时，else 语句被执行，并且我们得到任务为 None 的打印输出。

在 while 循环中使用 else

当您将 else 语句添加到 while 循环中时，它形成以下结构：

```
while the_condition:
    # some operations
else:
    # some other operations
```

与 for...else...语句一样，while...else...语句具有相同的执行规则：执行 break -> 跳过 else，没有执行 break -> 执行 else。图 5.8 显示了 for 和 while 循环的规则。

![CH05_F08_Cui](img/CH05_F08_Cui.png)

图 5.8 for 和 while 循环中 else 的工作方式。在迭代循环中，如果执行了 break 语句，则迭代立即结束，else 语句被跳过。如果没有执行 break 语句而正常结束循环，则执行 else 语句。

作为实际示例，假设我们希望在每次会话中完成一系列任务的同时休息。为了使我们的工作在会话中有效，我们设置一个休息阈值，即已完成任务的总体紧急水平的总和。下面的列表显示了使用 while...else...语句的可能实现。

列表 5.12 while...else 语句的实际示例

```
def complete_tasks_with_break(resting_threshold):
    completed_urgency_levels = 0
    while tasks:                             ❶
        if completed_urgency_levels > resting_threshold:
            print("Coffee break now!")
            break
        next_task = tasks.pop()              ❷
        print(f"Completed: {next_task}")
        completed_urgency_levels += next_task.urgency
    else:
        print("Party! Completed all the tasks.")

tasks = [
    Task("Toaster", "Clean the toaster", 2),
    Task("Camera", "Export photos", 4),
    Task("Homework", "Physics and math", 5),
    Task("Floor", "Mop the floor", 3),
    Task("Internet", "Upgrade plan", 5)
]

complete_tasks_with_break(7)
# output the following lines:
Completed: Task(title='Internet', description='Upgrade plan', urgency=5)
Completed: Task(title='Floor', description='Mop the floor', urgency=3)
Coffee break now!

complete_tasks_with_break(6)
# output the following lines:
Completed: Task(title='Homework', description='Physics and math', urgency=5)
Completed: Task(title='Camera', description='Export photos', urgency=4)
Coffee break now!

complete_tasks_with_break(5)
# output the following lines:
Completed: Task(title='Toaster', description='Clean the toaster', urgency=2)
Party! Completed all the tasks.
```

❶ 如果一个列表非空，则其评估结果为 True。

❷ pop 从列表对象中移除并返回最后一个元素。

可读性 当您检查数据容器或序列对象（如 str、list 或 dict）的空状态时，您最好使用对象本身，例如 if tasks 和 while tasks。在这些情况下，如果 tasks 有任何项，它将被评估为 True。相比之下，一种非 Pythonic 或可读性较差的方法是检查这些对象的长度，例如 if len(tasks) > 0。

complete_tasks_with_break 函数的前两次调用涉及运行 break 语句，以便跳过 else 语句。相比之下，第三次调用在未运行 break 语句的情况下完成迭代，因此 else 语句被执行。

### 5.4.4 讨论

你应该清楚何时使用 for 循环和何时使用 while 循环进行迭代。当你一开始就有可迭代对象，且迭代次数取决于可迭代对象可以渲染的项目数量时，使用 for 循环。相比之下，当你不确定将运行多少次迭代时，使用 while 循环，因为 while 循环会持续检查特定标准以确定何时结束。

避免在 for 循环和 while 循环中使用 else 语句，因为这种做法对大多数人来说都不熟悉，因此会令许多程序员感到困惑。我不建议在你的代码库中使用这个特性。我仅展示了这个技术，以防你看到其他程序员使用它。

可维护性 避免在 for 循环和 while 循环中使用 else 语句，这可能会造成混淆。

### 5.4.5 挑战

列表 5.7 将 first_urgent_task1 变量的初始值设置为 None。正如所述，设置此初始值很重要，因为如果你处理的是一组不同的任务，无法保证一定能找到紧急任务。假设你没有设置初始值，并使用一个不包含任何紧急任务的待办事项列表。看看当你尝试访问 first_urgent_task1 变量时会发生什么。

提示 如果一个变量没有被赋值，Python 没有办法确定你所说的那个变量是什么意思。

## 摘要

+   可迭代对象可以通过 iter 函数转换为迭代器。迭代器是数据对象，可以通过使用 next 函数逐个渲染它们的元素。

+   常见的数据容器，如列表、字典、集合和元组，可以通过各自的构造函数接受可迭代对象来创建它们各自的实例对象。因此，每当你有任何类型的可迭代对象时，如果你需要从现有可迭代对象创建数据容器，首先考虑使用这些构造函数。

+   列表、字典和集合推导式是创建列表、字典和集合对象的简洁方式，分别对应。它们消除了使用常规 for 循环进行实例化的需要。然而，如果你不操作这些项，你很可能可以直接使用构造函数进行实例化。

+   我们使用 for 循环在可迭代对象上执行迭代，它们是应用相同操作到存储在可迭代对象中的项目组的基本方式。为了使 for 循环更有效，你需要记住操作现有可迭代对象的高级方法，例如 enumerate、reversed、zip、chain 和 filter。在这些函数中，chain 是 itertools 模块的一部分，该模块具有额外的迭代高级操作。

+   for 循环和 while 循环都可以包含三个可选语句：break、continue 和 else。break 立即退出循环，continue 跳过当前迭代，而 else 在迭代循环中没有 break 语句时执行。你需要知道这些语句的正确用法。
