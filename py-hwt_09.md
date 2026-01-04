# 7 超越基础的函数使用

本章涵盖

+   使用 lambda 函数处理小任务

+   使用高阶函数

+   创建和使用装饰器

+   使用生成器获取数据

+   创建部分函数

你可能已经意识到，在每一个项目中，你花费在开发上的最大时间都用于编写函数。在第六章中，我们专注于编写和使用函数的基础知识。在覆盖了这些主题之后，你将能够编写用户友好的函数来满足你的工作需求。Python 知道函数在任何一个项目中的重要作用；因此，它有你可以利用的先进功能，以使函数更好地服务于你的工作。

在本章中，你将了解更高级的函数主题。你会发现相关概念可能听起来很高级，但实用技术并不难应用到你的日常编码工作中。

## 7.1 我如何使用 lambda 函数处理小任务？

当我们定义函数时，我们使用 def 关键字，然后给函数命名，这个名称作为函数的标识符。尽管这个术语并不常见，但我们可以将这些函数称为*命名函数*，因为它们有相关的标识符。

相比之下，在 Python 中，你可以定义另一种类型的函数，而不需要指定名称。这些函数被称为*匿名函数**.* 更正式地说，这些函数被称为*lambda 函数.* 当我们讨论使用自定义函数的高级排序（第 3.2 节）时，我们使用了一个将 lambda 函数设置为排序方法中的键参数的例子：

```
tasks.sort(key=lambda x: x['urgency'], reverse=True)
```

在本节中，你将了解使用 lambda 函数所需的一切：组成部分和最佳实践。

知识点 将匿名函数称为*lambda 函数*或*表达式*不仅存在于 Python 中，还存在于许多其他语言中，如 Java。这个名字来源于数学中的 lambda 演算。

### 7.1.1 创建 lambda 函数

你可能已经看到了一些 lambda 函数的例子，但还没有正式学习如何创建它们。首先，让我们回顾一下构成 lambda 函数的关键元素。

创建 lambda 函数不需要使用 def 关键字和提供标识符，就像我们为常规函数所做的那样。相反，我们使用 lambda 关键字来表示我们正在创建一个 lambda 函数。图 7.1 显示了 lambda 函数的组成部分。

![CH07_F01_Cui](img/CH07_F01_Cui.png)

图 7.1 创建由三个部分组成的 lambda 函数：lambda 关键字、参数和表达式

如图 7.1 所示，在 lambda 关键字之后，我们提供参数和一个使用参数产生值的单个表达式。别忘了你需要在参数后添加一个冒号。请注意，在 lambda 函数中，你可以使用零个参数。当 lambda 函数没有参数时，在指定表达式之前仍然需要冒号。

概念：*关键字*是 Python 为执行预定义操作而保留的特殊单词，例如 def 用于创建函数，class 用于创建类，以及 lambda 用于创建 lambda 函数。

与常规函数不同，常规函数可能返回一个对象，而 lambda 函数不返回任何内容。当它们返回时，你会得到一个语法错误：

```
lambda  x: return x * 2

# ERROR: SyntaxError: invalid syntax
```

SyntaxError 是预期的，因为 lambda 使用表达式而不是语句，而 return x * 2 是一种语句。

提示：表达式计算出一个单一值或对象，而语句执行一个特定的动作，但不计算为任何对象。

现在我们知道了如何创建一个 lambda 函数，是时候尝试一下了：

```
doubler = lambda x: x * 2
```

这个 lambda 函数将一个数字乘以 2。为了演示目的，我们将 lambda 函数赋值给变量 doubler，这使我们能够更详细地检查 lambda 函数。然而，如你将在下一节中看到的，将 lambda 函数赋值给变量并不是一个好的做法。当你检查 lambda 函数的类型时，你会发现它确实是一种函数：

```
print(type(doubler))
# output: <class 'function'>
```

Lambda 函数在本质上就是函数，因此我们可以像常规函数一样调用它们。当你调用一个 lambda 函数时，你发送所需的参数，就像你通常使用常规函数一样：

```
>>> doubler(5)
10

>>> doubler(8)
16
```

### 7.1.2 使用 lambda 函数执行一次性的小任务

在 7.1.1 节中，我提到你不应该将 lambda 函数赋值给变量。主要原因是一个 lambda 函数应该执行一个小任务，并且只使用一次。在本节中，我将讨论我所说的“小任务”是什么意思。

你可能会想知道小任务有什么样的用例。如果你回忆一下，你在 3.2.1 节中学习了如何使用自定义函数（列表 3.3）进行更复杂的排序。为了快速参考，代码将在下一个列表中展示。

列表 7.1 使用自定义函数排序列表

```
tasks = [
    {'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3},
    {'title': 'Homework', 'desc': 'Physics + Math', 'urgency': 5},
    {'title': 'Museum', 'desc': 'Egyptian things', 'urgency': 2}
]

def using_urgency_level(task):
    return task['urgency']

tasks.sort(key=using_urgency_level, reverse=True)
```

我们定义 using_urgency_level 函数，并将其设置为 sort 方法调用中的 key 参数。值得注意的是，这个 using_urgency_level 函数执行一个小任务来获取字典对象的价值。此外，这个函数只作为 sort 方法中的 key 参数使用一次。通过将单次使用的 lambda 函数部分作为 key 参数调用 sort，你不会创建额外的“噪音”（显式定义的函数），使你的代码更简洁。因此，这是一个使用 lambda 函数的完美场景：

```
tasks.sort(key=lambda x: x['urgency'], reverse=True)
```

这个 lambda 函数接受一个参数，代表列表对象中的每个字典对象，就像在 using_urgency_level 函数中一样。

提示：调用常规函数和 lambda 函数都是表达式，接受输入并生成输出。

### 7.1.3 使用 lambda 函数时避免陷阱

在学习 lambda 函数之后，你可能会认为它们是各种原因下的酷炫高级特性。名字——lambda！——很酷。lambda 函数简洁——一行代码。此外，许多 Python 初学者对 lambda 函数了解不深，他们认为如果使用这个高级特性，他们就不再是初学者了。如果你有任何这些想法，那么你可能会遇到以下陷阱之一。

将 lambda 赋值给变量

我已经提到过几次，我们不会将 lambda 函数赋值给变量。我们的理由（在上一个部分中暗示）是，我们只使用一次 lambda 函数。然而，从可读性的角度来看，将 lambda 函数赋值给变量似乎是一个好的实践，这样我们可以合理地命名变量，并让读者更多地了解 lambda 函数。考虑以下示例：

```
using_urgency_level = lambda x: x['urgency']

tasks.sort(key=using_urgency_level, reverse=True)
```

在这个例子中，我们使用 using_urgency_level 来指代 lambda 函数，并且它确实给我们提供了一些关于排序算法的信息。然而，避免将 lambda 函数赋值给变量的更重要原因是，如果函数出错，调试会更困难，正如下面的列表所示。

列表 7.2：使用 lambda 函数时的 KeyError

```
using_urgency_level0 = lambda x: x['urgency0']

tasks.sort(key=using_urgency_level0, reverse=True)
# ERROR:
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 1, in <lambda>
KeyError: 'urgency0'
```

对于直接比较，将相同的错误（使用错误的键访问值）应用于命名函数。以下列表显示了会发生什么。

列表 7.3：使用命名函数时的 KeyError

```
def using_urgency_level1(task):
    return task['urgency1']

tasks.sort(key=using_urgency_level1, reverse=True)
# ERROR:
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 2, in using_urgency_level1
KeyError: 'urgency1'
```

在列表 7.2 和 7.3 之间，我突出显示了最显著的区别，尽管两个代码片段都显示了相同的 KeyError。当我们使用命名函数时，错误信息清楚地显示了问题所在：在 using_urgency_level1 函数中。相比之下，当我们使用使用错误键的 lambda 函数时，错误信息只告诉我们<lambda>函数有问题。这样的错误信息不清楚你可以在哪里修复问题，尤其是如果你使用的是在其他地方定义的 lambda 函数。

可维护性：不要将 lambda 函数赋值给变量；如果出现问题，代码将难以调试。

使用更好的替代方案

我们理解 lambda 函数的目的是执行一个小任务。一个常见的使用场景是将 lambda 函数设置为函数的键参数，例如 sort、sorted 和 max。然而，在某些情况下，存在更好的替代方案。

假设我们有一个数字列表，我们想要创建一个新的列表对象，该对象根据这些数字的绝对值进行排序。你可能会有以下解决方案：

```
integers = [-4, 3, 7, 0, -6]

sorted(integers, key=lambda x: abs(x))
# output: [0, 3, -4, -6, 7]
```

在 lambda 函数中，我们使用内置的 abs 函数，该函数计算项的绝对值。一个更 Pythonic 的解决方案是直接将 abs 函数用作键参数：

```
sorted(integers, key=abs)
```

对于另一个例子，假设我们有一个包含元组的列表，每个元组记录一个学生在数学、科学和艺术中的分数，我们想要找出哪个元组对象的总分最高。考虑以下解决方案：

```
scores = [(93, 95, 94), (92, 95, 96), (94, 97, 91), (95, 97, 99)]

max(scores, key=lambda x: x[0] + x[1] + x[2])
# output: (95, 97, 99)
```

在这个 lambda 函数中，我们使用索引来检索三个分数中的每一个，并将它们相加得到总分。但我们知道内置的 sum 函数可以接受任何可迭代对象来生成其项的总和。因此，我们应该直接利用 sum 函数。作为旁注，你可以调用 max(scores)来得到相同的结果。在这里，我包括 key=sum 来明确说明如何选择最大项：

```
max(scores, key=sum)
```

可读性：优先使用内置函数或适用的替代方案，这些通常更简洁，而不是创建 lambda 函数。

### 7.1.4 讨论

Lambda 函数应该只执行一个小任务，用于一次性使用，例如在 sorted、max 和 min 等内置函数中作为 key 参数。值得注意的是，lambda 函数在第三方库中得到了广泛的应用，例如 pandas，一个流行的数据科学库。例如，在 pandas 中，我们可以使用 apply 函数从现有的 DataFrame 创建新的数据。apply 函数接受一个 key 参数，它指定了如何从现有数据创建新数据。因此，lambda 函数是一种通用的技术，你可以用它来指定数据提取或转换中的小任务。

### 7.1.5 挑战

高中生琳达正在学习 Python 来批量处理她的图片和视频文件。她知道 Python 函数有一个特殊的属性叫做 __name__。她尝试访问 lambda 函数和命名函数的这个属性。你认为这些值应该是什么？

提示：回到 7.2 和 7.3 列表中，看看错误信息对命名函数和 lambda 函数说了什么。

## 7.2 函数作为对象的意义是什么？

我们知道 Python 在核心上是面向对象编程（OOP）语言。从一般的角度来看，当我们谈论对象时，我们通常是指一个代表特定数据的实体。在前五章中，我们关注了与数据模型相关的各种主题，如 str、list、tuple、dict 和 set。这些类及其各自的实例是对象的例子。作为对象的一个重要含义是，我们可以通过将其发送到函数来操作代表的数据。以下代码片段显示我们可以使用 int 和 str 实例对象在函数中：

```
def add_three(number):
    return number + 3

add_three(7)                 ❶

def greeting_message(person):
    return f"Hello, {person}!"

greeting_message("Zoe")      ❷
```

❶ 在函数中使用 int 对象

❷ 在函数中使用 str 对象

特别地，在上一节中，我们提到我们可以将一个命名函数或 lambda 函数传递给 sort 方法：

```
tasks.sort(key=lambda x: x['urgency'], reverse=True)
```

能够将函数作为参数设置似乎意味着 lambda 函数，或者函数一般，代表了一些数据，就像其他数据模型如 int 和 str 一样。如果你再进一步思考，可能会想知道函数是否也是对象。确实，有句话是“在 Python 中，一切都是对象”：*Python 也将函数视为对象*。在本节中，我将介绍函数作为对象的最重要含义，并展示一些实际的应用案例。

### 7.2.1 在数据容器中存储函数

我们知道基本数据模型可以交织在一起，创造出巨大的可能性。特别是，我们可以使用数据容器来存储几乎任何类型的数据模型。你可以有一个包含 int、str、dict 和 set 的列表。在一个字典中，你可以将 int、str、list 和 dict 作为其值存储。在本节中，你将了解函数作为对象的第一个含义：与其他数据模型一起使用函数。具体来说，我们将看到我们如何利用在数据容器中存储函数的优势。

假设我们有一个应用程序编程接口（API），允许用户发送一个数字列表并指定所需的数据操作。为了简单起见，让我们说操作是计算平均值、最小值或最大值。API 函数看起来像这样：

```
def get_mean(data):
    return "mean of the data"

def get_min(data):
    return "min of the data"

def get_max(data):
    return "max of the data"

def process_data(data, action):
    if action == "mean":
        processed = get_mean(data)
    elif action == "min":
        processed = get_min(data)
    elif action == "max":
        processed = get_max(data)
    else:
        processed = "error in action"

    return processed
```

在这个代码片段中，get_mean、get_min 和 get_max 代表执行相应计算的函数。正如你可能注意到的，process_data 的主体相当繁琐。相反，如果我们将函数作为字典对象中的值保存，我们将有一个更好的解决方案，如下面的列表所示。

列表 7.4 在字典对象中保存函数

```
actions = {"mean": get_mean, "min": get_min, "max": get_max}

def fallback_action(data):         ❶
    return "error in action"

def process_data(data, action):
    calculation = actions.get(action, fallback_action)
    processed = calculation(data)
    return processed
```

❶ 当未使用定义的任何操作时，将调用后备函数。

在列表 7.4 中，我们有 actions 字典，它保存了所有需要的操作。当用户指定一个操作时，我们可以查找字典对象以定位所需的函数。通过这样做，我们消除了使用 if...elif...else... 语句的多个分支。如果你有更多操作，通过在字典对象中保存函数，你可以显著提高可读性。

如果你有复杂的 if...elif...else... 语句结构，可读性代码的可读性较低。尽可能考虑其他替代方案。

### 7.2.2 将函数作为参数传递给高阶函数

使用函数作为对象时的第二个含义是，当我们调用其他函数时，我们可以将函数作为参数使用。当函数可以接受其他函数作为输入（参数）或返回一个函数作为输出时，我们称这些函数为 *高阶函数*——在函数之上的函数。在本节中，我们将重点关注一个著名的高阶函数 map，以说明如何将一个函数作为数据（参数）传递给另一个函数。

高阶函数

*高阶函数*接受函数作为参数或返回函数作为输出，如下面的图所示。请注意，如果一个函数接受一个或多个函数作为参数，它就是一个高阶函数，如果一个函数返回一个函数作为其输出，它也是一个高阶函数。如果一个函数同时做这两件事，它肯定是一个高阶函数。

![CH07_F01_UN01_Cui](img/CH07_F01_UN01_Cui.png)

高阶函数使用函数作为参数和/或返回函数。

*一阶函数*是高阶函数的对立面。值得注意的是，高阶函数的概念在许多现代语言中都很普遍，如 JavaScript、Kotlin 和 Swift。如果你需要使用其他语言，了解这个概念会对你有所帮助。

在第 5.1 节中，我简要提到了 map 函数，其调用签名是 map(func, iterable)，其中 func 是一个函数对象，通常称为映射函数。map 函数创建一个 map 迭代器，我已经向你展示了如何从 map 迭代器构建列表对象，如下所示：

```
numbers_str = ["1.23", "4.56", "7.89"]

numbers = list(map(float, numbers_str))

assert numbers == [1.23, 4.56, 7.89]
```

知识点：map 函数可以接受多个可迭代对象。当有多个可迭代对象时，每个可迭代对象的项目将根据可迭代对象的顺序发送到映射函数。map 函数最常见的使用案例是处理一个可迭代对象，所以如果你在 map 中使用多个可迭代对象，对于一些初学者来说可能会有些困惑。谨慎使用此功能。

值得注意的是，从编写 Python 代码的角度来看，如果你试图从 map 迭代器创建列表对象，最好使用列表推导式技术：

```
numbers_list = [float(x) for x in numbers_str]
```

使用高阶函数，然而，代表了函数式编程风格（正式称为函数式编程），与在 Python 中更为普遍的面向对象编程风格相对。在函数式编程风格中，我们专注于应用和组合函数。相比之下，在面向对象编程风格中，我们专注于与各种对象一起工作。由于列表推导式和生成器表达式（第 7.4 节），你可以用这两种技术替换大多数与 map 相关的用法，这些技术被认为更符合 Python 风格。因为 map 对象可以是一个迭代器，一个有效的用例是在涉及的操作复杂时，在 for 循环中实现它：

```
for number in map(float, numbers_str):
    # operation 1
    # operation 2
    # operation 3
    # operation 4
    ...
```

在这个例子中，for 循环包含了多个不适合放入列表推导式中的操作。在这种情况下，你应该利用 map 迭代器，它逐个渲染其项目，而无需你构建列表对象。

### 7.2.3 使用函数作为返回值

在前一节中，我们关注了如何通过将它们作为参数传递给高阶函数（如 map）来使用函数作为对象。在本节中，我们将关注使用函数作为对象的第三个含义。具体来说，我将向你展示如何创建一个返回函数的高阶函数。

我们使用 def 来表示我们正在创建一个函数。你可能不知道我们可以在另一个函数内部嵌入函数的定义，遵循以下一般格式：

```
def outside(x):
    def inside(y):
        pass
    pass
```

提示：我们使用 pass 语句来满足期望语句的语法要求。

假设我们想要创建一个高阶函数。使用这个新函数，我们可以创建增加预定义数字的递增函数。应用前面的语法，我们可以得出以下列表中的解决方案。

列表 7.5 创建一个返回函数的函数

```
def increment_maker(number):
    def increment(num0):
        return num0 + number

    return increment
```

可读性 在内部函数和外部函数的返回语句之间添加一个空行以提高可读性。作为一般规则，空格和空行是不同逻辑组件之间的自然分隔符。

如列表 7.5 所示，外部函数，称为**外部函数**，接受一个数字参数。在 increment_maker 函数内部，我们定义了一个**内部函数**：增量函数，它接受另一个数字（num0 参数）。与返回 None 或某种形式数据的首次函数不同，高阶函数 increment_maker 返回增量函数作为其输出。现在我们可以看到这个高阶函数是多么有用，因为它允许我们创建一系列的增量函数，如下一个列表所示。

列表 7.6 通过调用高阶函数创建函数

```
increment_one = increment_maker(1)
increment_three = increment_maker(3)
increment_five = increment_maker(5)
increment_ten = increment_maker(10)

increment_one(99), increment_three(88), increment_five(80), 
➥ increment_ten(100)
# output: (100, 91, 85, 110)
```

如列表 7.6 所示，我们可以通过指定所需的增量值方便地创建多个函数。当我们调用这些函数时，我们会得到预期的结果。

### 7.2.4 讨论

作为面向对象的语言，Python 允许我们通过将函数视为常规对象来使用它们，从而提供了额外的灵活性。您可能会想知道列表 7.5 和 7.6 中所示的示例是否过于简单而不实用，我完全同意。在这里，我使用这个简单的示例来提供一个概念证明。在 7.3 节中，我将讨论使用装饰器，这是一种基于创建高阶函数的实用技术。

### 7.2.5 挑战

在列表 7.4 中，我们将函数保存在字典对象中。除了这些函数之外，您是否理解创建 fallback_action 函数的理由？相关地，为什么我们使用 get 方法而不是下标表示法？

提示 您永远无法预测用户将如何调用您定义的函数。您如何处理 process_data([1, 2, 3], "maxx") 这样的可能调用？

## 7.3 我该如何使用装饰器检查函数的性能？

函数是任何应用程序的基本组成部分。您应用程序的性能，尤其是其响应性，在很大程度上取决于您的函数处理数据的速度有多快。因此，在开发过程中，我们通常希望记录函数的运行速度。使用一种简单的方法，我们可能会创建如下列表中所示解决方案。

列表 7.7 记录函数的性能

```
import random
import time

def example_func0():
 print("--- example_func0 starts")
 start_t = time.time()
    random_delay = random.randint(1, 5) * 0.1    ❶
    time.sleep(random_delay)                     ❶
 end_t = time.time()
 print(f"*** example_func0 ends; used time: {end_t - start_t:.2f} s")

def example_func1():
 print("--- example_func1 starts")
 start_t = time.time()
    random_delay = random.randint(6, 10) * 0.1   ❷
    time.sleep(random_delay)                     ❷
 end_t = time.time()
 print(f"*** example_func1 ends; used time: {end_t - start_t:.2f} s")
```

❶ 添加一个随机延迟（0.1-0.5 秒）来模拟实际操作

❷ 添加一个随机延迟（0.6-1 秒）来模拟实际操作

在列表 7.7 中，我们计算函数开始运行和结束时的时间差，以便我们知道它需要多长时间。当这个函数被调用时，我们可以观察其性能：

```
example_func0()
# output the following lines:
--- example_func0 starts
*** example_func0 ends; used time: 0.20 s

example_func1()
# output the following lines:
--- example_func1 starts
*** example_func1 ends; used time: 0.70 s
```

可读性 如果您预计会有许多具有相似单词的输出行，那么有一个有规律的缩进前缀是个好主意。这些前缀作为独特的视觉提示。

在你的应用程序中，你不会只有一个或两个需要观察的函数。很可能你需要监控数十个或数百个函数的性能。将 7.7 列表（粗体突出显示）中的相关代码行添加到所有这些函数中可能会很繁琐。如果你还记得 DRY（不要重复自己）原则，如果有显著的重复，我们几乎可以肯定需要重构我们的代码。在本节中，我将向你展示如何使用装饰器来解决这类问题：将共享操作应用于多个函数。

### 7.3.1 装饰函数以显示其性能

我已经提到过装饰器几次，但你可能不知道这个术语的含义。"装饰器"是提供额外功能给被装饰函数的函数。需要注意的是，装饰器不会改变被装饰函数的工作方式；因此，我们称这个过程为“装饰”。在本节中，我们将构建一个装饰器来跟踪函数的性能。

在介绍机制之前，我会先展示一些代码，然后再解释事情是如何工作的。现在，你可以快速浏览一下 logging_time 函数，并从下一列表中的@logging_time 行开始阅读代码。

列表 7.8 使用性能日志装饰器

```
import random
import time

def logging_time(func):
    def logger(*args, **kwargs):
        print(f"--- {func.__name__} starts")
        start_t = time.time()
        value_returned = func(*args, **kwargs)
        end_t = time.time()
        print(f"*** {func.__name__} ends; used time: {end_t - start_t:.2f} s")
        return value_returned

    return logger

@logging_time
def example_func2():
    random_delay = random.randint(3, 5) * 0.1
    time.sleep(random_delay)

example_func2()
# output the following two lines:
--- example_func2 starts
*** example_func2 ends; used time: 0.40 s
```

如列表 7.8 所示，当我们调用 example_func2 函数时，我们得到显示其性能的输出。然而，example_func2 的主体中并没有代码做这样的事情。那么是什么让 example_func2 输出其性能数据呢？

在 example_func2 上方使用@logging_time 产生的魔法效果。这种特殊语法与装饰有关；这意味着下面定义的函数将被装饰器函数 logging_time 装饰。我们可以将这个装饰器函数应用于我们喜欢的任何函数，就像这个例子一样：

```
@logging_time
def example_func3():
    pass

@logging_time
def example_func4():
    pass

@logging_time
def example_func5():
    pass
```

可维护性装饰器提取出可以被多个函数使用的共享实用功能。你只需要维护装饰器函数，而不是所有被装饰的函数。

我们已经看到，我们可以将装饰器函数应用于多个函数以执行共享功能。但我们还没有讨论构成装饰器的要素，这是下一节的主题。

### 7.3.2 解构装饰器函数

在 7.2 节中，我提到装饰器是一种高阶函数。如列表 7.8 所示，logging_time 函数是一个装饰器——一种闭包形式。（有关更多信息，请参阅以下侧边栏。）通过这个例子，我们将在本节中通过识别其关键元素来解构装饰器。

装饰器背后的：闭包

装饰器是一种闭包形式。从广义上讲，闭包在许多现代语言中代表了一种高级编程概念，包括 Kotlin、Swift 和当然还有 Python。闭包是一个在外部函数中创建并返回的内部函数。此外，它要求内部函数使用外部函数作用域中的变量（或变量），这种技术称为非局部变量绑定****。

正如你所注意到的，涉及了几个新的术语，包括作用域和非局部变量绑定。要完全解释这个概念可能需要整个章节，甚至更多。尽管如此，这个主题是一个重要的主题，可以帮助你理解相关的技术，特别是装饰器。因此，我提供了一个图来展示闭包的基本组成部分。请注意，你可以使用闭包的应用，例如装饰器，而不必完全理解闭包，所以如果你觉得这个概念不太明白，不必担心。

![CH07_F01_UN02_Cui](img/CH07_F01_UN02_Cui.png)

返回函数作为输出的高阶函数

在这个图中，请注意三个要点：在外部函数的主体中，我们创建了一个内部函数；内部函数使用属于外部函数的参数；外部函数将其返回的内部函数作为其输出。

当我们通过调用外部函数创建一个函数时，我们正在创建一个闭包。如果你检查闭包，你会发现它确实是外部函数中创建的内部函数，你也可以调用这个闭包：

```
>>> closure = outer(100)
>>> closure
<function outer.<locals>.inner at 0x7f89a812d5a0>
>>> closure()
105
```

检查闭包的更深入的方法还有很多。例如，我们可以检查闭包绑定了哪些变量：

```
>>> closure.__closure__[0].cell_contents
100
>>> closure.__closure__[1].cell_contents
5
```

基本结构：生成闭包的函数

如果我们省略 logging_time 函数的实现细节，我们可以得到以下基本结构：

```
def logging_time_backbone(func):
    def logger(*args, **kwargs):
        # covering the body's details later
        pass

    return logger
```

如果你记得，这个结构代表了一个高阶函数，它接受一个函数作为输入，并返回一个函数作为输出。本质上，装饰器处理一个函数，我们称这个过程为*装饰*。但是，幕后发生了什么？为了说明底层机制，我将首先展示这个代码片段：

```
def before_deco():
    pass

after_deco = logging_time(before_deco)

after_deco()
# output the following lines:
--- before_deco starts:
*** before_deco ends; used time: 0.00 s
```

观察到调用 after_deco 函数会产生与之前使用@logging_time 装饰的其他函数相同的性能相关输出，这很有趣。如果你退一步，你会看到 after_deco 函数是通过调用装饰器函数 logging_time 并将 before_deco 函数传递给它来创建的。因此，正如你可能已经猜到的，装饰是一个通过将现有函数发送到装饰器来创建闭包的过程。图 7.2 展示了这个过程。

![CH07_F02_Cui](img/CH07_F02_Cui.png)

图 7.2 应用装饰器是创建装饰器函数的闭包的过程。装饰器函数是一个高阶函数，它接受一个函数（待装饰的函数）并返回一个函数（装饰后的函数，一个闭包）。请注意，我们可以在赋值语句中使用相同的变量名。Python 解释器会首先评估右侧，并将评估后的值赋给左侧。因为名称相同，旧变量的值会被新值替换。

内部函数中的 *args 和 **kwargs

在 6.4 节中，你学习了 *args 和 **kwargs 的概念，并看到了如何使用它们分别允许用户传递任意数量的位置参数和关键字参数。在内部函数中使用 *args 和 **kwargs 的理由是相同的：你希望装饰器与所有函数兼容，无论它们的调用签名如何。

为了说明使用 *args 和 **kwargs 的必要性，考虑一个不使用它们的装饰器，看看我们可能会遇到的问题。为了简单起见，装饰器 monitor 在函数被调用时报告：

```
def monitor(func):
    def monitored():
        print(f"*** {func.__name__} is called")
        func()

    return monitored
```

如果我们为不带任何参数的函数使用这个装饰器，一切都会顺利：

```
@monitor
def example0():
    pass

example0()
# output: *** example0 is called
```

然而，如果我们为接受一个或多个参数的函数使用这个装饰器，我们将会遇到一个 TypeError：

```
@monitor
def example1(param0):
    pass

example1("a string")
# ERROR: TypeError: monitor.<locals>.monitored() takes 0 positional 
➥ arguments but 1 was given
```

错误信息告诉我们问题所在。在装饰器函数 monitor 的第四行中，我们通过使用 func() 调用装饰后的函数，但没有指定任何参数！但是装饰后的 example1 函数期望一个位置参数。正如你可以想象的那样，这种不兼容性显著限制了装饰器的使用范围。因此，为了最大限度地提高装饰器的灵活性，在内部函数中包含 *args 和 **kwargs 是至关重要的，因为创建的内部函数将是装饰后的函数，使用 *args 和 **kwargs 使得内部函数与任何调用签名兼容。

可维护性 在装饰器的内部函数中使用 *args 和 **kwargs 可以提供最大的灵活性给装饰器。

内部函数中的返回语句

6.2 节提到，每个 Python 函数要么隐式返回 None，要么显式返回一个返回值。因此，当我们定义内部函数时，我们不应该忘记添加返回语句。具体来说，返回值应该是通过调用装饰后的函数获得的值。

在相关的问题上，注意返回语句的位置。正如你所知，任何位于返回语句下面的代码都无法执行，因为返回意味着当前执行已完成，我们将控制权交回给调用者，执行是从那里开始的。因此，当我们想在调用装饰函数后应用操作时，我们使用一个临时变量来存储返回值。在额外的操作之后，我们返回这个变量。这正是我们在列表 7.8 中的 logging_time 函数所做的事情。图 7.3 展示了对比。

![CH07_F03_Cui](img/CH07_F03_Cui.png)

图 7.3 将返回语句放置在内部函数的末尾。首先，我们不应该忘记添加返回语句。否则，我们正在改变装饰函数的行为，因为预期的返回值在内部函数中消失了。其次，我们应该将返回值放置在内部函数的末尾，而不是中间的某个位置。

### 7.3.3 包装以传递装饰函数的元数据

到目前为止，我已经介绍了装饰器的核心特性和如何创建一个 logging_time 装饰器来通过装饰监控任何函数的性能。但是，装饰过程可能会使装饰函数丢失其元数据，例如其文档字符串。在本节中，我们将看到如何保留装饰函数的元数据。在你跳入解决方案之前，检查以下代码在装饰后可能出现的潜在问题：

```
def say_hi(person):
    """Greet someone"""
    print(f"Hi, {person}")

@logging_time
def say_hello(person):
    """Greet someone"""
    print(f"Hello, {person}")

print(say_hi.__doc__, say_hi.__name__, sep="; ")
# output: Greet someone; say_hi

print(say_hello.__doc__, say_hello.__name__, sep="; ")
# output: None; logger
```

如此代码所示，未经装饰，我们通过访问其 __doc__ 属性检索了 say_hi 函数的文档字符串。相比之下，经过装饰后，我们丢失了 say_hello 的文档字符串。以类似的方式，装饰改变了函数的名称（可以通过 __name__ 属性访问）。这些函数属性，包括 __doc__ 和 __name__（称为其元数据），会受到装饰过程的影响。为什么？在继续之前，给自己几秒钟时间思考一下。

提示 装饰器将原始函数转换为闭包，这是一个由装饰器创建的内部函数。

当我们定义一个没有装饰器的函数时，标识符（函数名）代表定义的函数及其相关操作。相比之下，当我们用装饰器定义一个函数时，装饰函数不仅仅是一个函数，它看起来是这样的。相反，内部函数是由装饰器函数创建并返回的，这被称为 *闭包**。因此，访问 say_hello 的 __doc__ 属性等同于访问 logging_time 的内部函数，logger 的 __doc__ 属性。为了证明这一点，我们可以通过向内部函数添加一些文档字符串来进行实验：

```
def logging_time_doc(func):
    def logger(*args, **kwargs):
        """Log the time"""
        print(f"--- {func.__name__} starts")
        start_t = time.time()
        value_returned = func(*args, **kwargs)
        end_t = time.time()
        print(f"*** {func.__name__} ends; used time: 
        ➥ {end_t - start_t:.2f} s")
        return value_returned

    return logger

@logging_time_doc
def example_doc():
    """Example function"""
    pass

print(example_doc.__doc__)
# output: Log the time
```

输出支持我们的预测，因为的确是装饰器内部函数的文档字符串。如果我们使用这个装饰器为多个函数，所有被装饰的函数都将具有相同的文档字符串和与内部函数匹配的名称！我们不能这样做事。幸运的是，Python 提供了一个解决方案：我们可以使用 functools 模块中的 wraps 装饰器，它负责为被装饰的函数保持正确的元数据。观察下一个列表中的这个效果。

列表 7.9 包装被装饰的函数

```
import functools

def logging_time_wraps(func):
 @functools.wraps(func)
    def logger(*args, **kwargs):
        """Log the time"""
        print(f"--- {func.__name__} starts")
        start_t = time.time()
        value_returned = func(*args, **kwargs)
        end_t = time.time()
        print(f"*** {func.__name__} ends; used time: 
        ➥ {end_t - start_t:.2f} s")
        return value_returned

    return logger

@logging_time_wraps
def example_wraps():
    """Example function"""
    pass

print(example_wraps.__doc__, example_wraps.__name__, sep="; ")
# output: Example function; example_wraps
```

我们使用 wraps 装饰器（列表 7.9 中的粗体）来装饰内部函数 logger。值得注意的是，这个装饰器与您所学的不同；它除了装饰 logger 函数外，还接受被装饰的函数（func）作为参数。换句话说，wraps 装饰器使用 func 和 logger 作为其参数。这个特性是有效的，因为装饰器本质上是一等函数，并且它们可以接受尽可能多的函数作为参数来使用。更普遍地说，这个特性——接受参数的装饰器——更为高级，通常我们不需要使用它。但我在本节结束时确实想挑战一下您！

可维护性 不要忘记使用 wraps 装饰器来保持被装饰函数的元数据，特别是它的文档字符串和名称。

### 7.3.4 讨论

本节的主题可能代表了我迄今为止所覆盖的最难的主题之一。尽管如此，在学习完材料后，你应该感到自豪；我们克服了一些复杂的概念，并创建了一个有用的日志装饰器。你应该知道闭包的构成以及为什么装饰器是闭包技术的应用。在最佳实践方面，当你定义装饰器时，使用 wraps 装饰器来传递被装饰函数的元数据是很重要的。

### 7.3.5 挑战

Mike 是一位使用 Python 作为工作语言的网页开发者。他的工作需要他定义一些可以接受参数的装饰器。作为一个最佳实践，你能帮助他编写一个装饰器函数——比如说，命名为 logging_time_app 的装饰器函数——接受一个参数吗？这个装饰器执行与 logging_time 装饰器相同的任务。参数是一个字符串，用来表示应用程序的名称，它作为 print 函数中所有输出字符串的前缀。当我们使用装饰器时，我们希望达到以下效果：

```
@logging_time_app("Task Tracker")
def example_app():
    pass

example_app()
# output the following lines:
Task Tracker --- example_app starts
Task Tracker *** example_app ends; used time: 0.00 s
```

提示 1 当在 @decorator(param) 中使用参数时，我们首先用 param 调用高阶函数装饰器，然后它返回另一个装饰器，可能称为 true_decorator。接下来，true_decorator 被应用于待装饰的函数，就像我们使用了 @true_decorator 一样。

提示 2 当两个高阶函数都是装饰器时，不要害怕在另一个高阶函数内部创建一个高阶函数！

## 7.4 我该如何使用生成器函数作为内存高效的数据提供者？

任何应用程序的核心是数据。随着数据科学和机器学习的出现，许多用户已经使用 Python 处理了大量的数据——数 GB 或更多。当你处理这种规模的数据时，将所有数据加载到内存中可能需要几分钟甚至几个小时。当涉及多个数据处理步骤时，每个步骤都可能需要很长时间，如果任何步骤出错，代码就难以调试。除了处理过程中的延长等待时间外，可能最大的限制是某些计算机没有足够的内存来处理如此多的数据。

为了说明，考虑一个涉及大量数据的一个简单示例。（请注意，我本可以使用更大的数字，但这个例子可能不容易在普通计算机上运行，所以我使用了适度的较大数字。）假设我们需要计算从 1 到 1,000,000 生成的完全平方数的和。使用典型方法，我们创建一个列表对象来保存这些数字，然后计算它们的和：

```
upper_limit = 1_000_000

squares_list = [x*x for x in range(1, upper_limit + 1)]    ❶

sum_list = sum(squares_list)
```

❶ 停止索引没有被使用。将其更正为 1。

问题 你能编写一个由 logging_time 装饰的函数来查看运行此求和操作的时间成本吗？

如果你运行代码，你会注意到获取结果需要相当长的时间。并且请注意，该对象消耗了相当大的内存：

```
print(squares_list.__sizeof__())

# output: 8448712     ❶
```

❶ 由于不同的存储机制，不同的计算机可能会产生不同的结果。

在本节中，你将学习如何使用生成器函数以内存高效的方式提供所需的数据。

### 7.4.1 创建一个生成器以产生完全平方数

作为一种特殊的迭代器，生成器是由生成器函数创建的。因为生成器是一个迭代器，它可以逐个渲染其项目。生成器之所以特殊，是因为它不存储其项目，而是在需要时检索和渲染其项目。这一特性意味着它是一个内存高效的渲染迭代器。在本节中，我们将重点关注生成器。

首先，让我们用新技术解决这个问题：使用生成器来计算完全平方数的和。下一列表中的代码展示了解决方案。

列表 7.10 创建一个生成器以计算完全平方数的和

```
def perfect_squares(limit):
    n = 1
    while n <= limit:
        yield n * n
        n += 1

squares_gen = perfect_squares(upper_limit)

sum_gen = sum(squares_gen)

assert sum_gen == sum_list == 333333833333500000
```

perfect_squares 函数是一个生成器函数。通过使用 upper_limit 调用此函数，我们创建了一个名为 squares_gen 的生成器。这个生成器渲染完全平方数：1²、2²、3²、4²、... 直到 1,000,000²。正如预期的那样，从生成器获得的这些完全平方数的和与从列表对象 squares_list 获得的结果相同。

这个生成器之所以能工作，是因为它位于生成器函数的主体中。最显著的特征是`yield`关键字，这是生成器函数的标志。每当操作执行到`yield`行时，它就会提供`n * n`这个项目。生成器最酷的地方在于它能够*记住下一个应该产生的项目*。图 7.4 展示了生成器是如何工作的。

![CH07_F04_Cui](img/CH07_F04_Cui.png)

图 7.4 创建和使用生成器的流程。调用生成器函数创建一个生成器。当我们使用生成器时，它通过 while 循环遍历其适用的项目。每次遇到`yield`关键字时，它都会通过在幕后调用`next`来产生一个项目，如图中的灰色框所示。当条件`(n <= limit)`不再满足时，while 循环结束，就没有更多机会遇到`yield`关键字，因此迭代结束。

如图 7.4 所示，生成器在核心上是一个迭代器，因此使用生成器涉及到调用`next`函数。每次调用`squares_gen.next()`都会重新启动生成器的执行，从上次停止的地方开始：最后一个`yield`执行之后的行。由于`yield`语句是 while 循环的一部分，循环会持续运行，并且每个循环都会遇到一次`yield`项。当循环结束时，所有项目都会被产生，生成器耗尽，迭代完成。

提示：当你手动在迭代器上调用`next`时，你会遇到`StopIteration`异常。

作为一个重要的概念，`yield`与`return`不同，`return`会终止当前执行并将控制权交回调用者。相比之下，`yield`会暂停当前执行并将控制权暂时交回调用者。当请求时，它继续执行。这种情况就像在双车道路上开车。当需要时，你可以让其他车辆先行，让行后，你就可以回到原来的车道。

### 7.4.2 使用生成器提高内存效率

在前面的章节中，你学习了如何从一个生成器函数创建生成器。但我们为什么要费心使用生成器呢？在本节中，我们将找到答案。

生成器最重要的特性是当需要时才会渲染一个项目。与这个特性相关的一个计算机编程概念叫做*惰性求值**，其中特定的操作或变量只有在需要时才会被评估。在生成器的术语中，它们最初不会创建所有项目。相反，生成器只有在被调用时才会创建下一个项目。

惰性求值

惰性求值以各种形式存在于不同的编程语言中，例如 Kotlin 和 Swift。一个对象可能有一个包含大量数据的属性，但这个属性并不是必需的。当我们创建这样的对象时，在可以使用对象之前，准备这个属性可能需要很长时间。相反，我们可以使这个属性“惰性”评估，这意味着我们将没有那个属性来创建对象。第一次调用时，我们将准备这个属性。

由于它们在请求时才生成项目，生成器是内存高效的。相比之下，我们已经看到，从 1 到 1 百万的完全平方数的列表对象消耗了超过 8 MB（从 8,448,712 字节转换而来）。现在，是时候观察一个生成器，它能够生成相同数量的数据，需要多少内存了：

```
squares_gen = perfect_squares(upper_limit)

print(squares_gen.__sizeof__())
# output: 88                    ❶
```

❶ 你的电脑可能显示不同的值。

生成器的大小仅为 88 字节，大约是列表对象的 0.001%。它之所以如此小，是因为它只需要知道它的当前状态；当它需要下一个项目时，它可以从当前状态开始并创建下一个项目。相比之下，列表对象在使用项目之前需要预先加载所有项目。

### 7.4.3 在适用的情况下使用生成器表达式

我们已经看到了生成器是多么有用。但在使用它之前，我们需要创建一个生成器函数，这可能会很繁琐。在本节中，你将学习一种创建生成器的替代方法：使用称为*生成器表达式*的过程中的表达式。

当你在 5.2 节中学习到列表推导时，我提到没有元组推导，否则可以使用以下语法：（expression for x in iterable）。实际上，这个表达式是生成器表达式的语法。现在让我们将 perfect_squares 函数重写为生成器表达式：

```
>>> squares_gen_exp = (x * x for x in range(1, upper_limit))
>>> squares_gen_exp
<generator object <genexpr> at 0x7f89a8111f50>
```

生成器表达式不是在生成器函数中使用 yield 关键字，而是直接使用表达式来表示应该渲染的数据。从语法角度来看，你必须注意使用括号；否则，如果你不小心使用了方括号，你将产生一个列表。为了表明生成器是一个迭代器，你可以使用 next 函数逐个检索生成器中的项目：

```
>>> next(squares_gen_exp)
1
>>> next(squares_gen_exp)
4
>>> next(squares_gen_exp)
9
```

让我们计算生成器表达式的总和：

```
>>> sum_gen_exp = sum(squares_gen_exp)
>>> sum_gen_exp
333332833333499986
```

它正在工作！但是等等——为什么与之前我们计算出的总和相比，这个总和少了 14？

问题：在使用 squares_gen_exp 之前我们做了什么？

如我之前所述，生成器通过记住其状态来懒加载其项。第一次 next 调用检索 1，第二次 next 调用检索 4，第三次 next 调用检索 9。当我们调用 sum(squares_gen_exp) 时，生成器仍然记住其状态，因此它开始渲染下一个项，即 16。正如你应该注意到的，求和结果的差异是由于无法使用前三个已经被手动调用 next 三次消耗掉的项。

从语法角度来看，我们可以直接使用生成器表达式调用 sum 函数，这消除了创建中间变量的需要。当生成器很简单时，这是首选的方法：

```
>>> sum(x*x for x in range(4))
14
```

请注意，在这个表达式中，我们省略了生成器表达式的括号，因为如果它被用于另一对括号内，则是可选的。

### 7.4.4 讨论

在底层，生成器的实现涉及使用 yield 关键字。除了生成器之外，一种高级技术，协程，也使用 yield，这些协程被称为**基于生成器的协程**。然而，这些协程正在从 Python 中逐步淘汰，你可能在仅使用较旧版本的 Python 的遗留项目中看到这种技术。所以，如果你不太了解基于生成器的协程，请不要担心。

### 7.4.5 挑战

詹姆斯在数学系为本科生教授入门级 Python 编程。为了使用一个熟悉的概念，他想到了斐波那契数列——一个数列，其值是前两个数的和，如 0, 1, 1, 2, 3, 5, 8, 13。他挑战他的学生编写一个具有上限的生成器函数，以生成一个生成器，直到达到指定的限制时渲染斐波那契数。

提示：你可以自己定义前两个数字，然后通过使用定义值[n+2] = value[n] + value[n+1]来构建公式。

## 7.5 我如何创建部分函数以简化常规函数调用？

函数并不是与应用程序的其他组件隔离的。相反，它们通过接收输入并返回处理后的输出与其他实体进行交互。为了增加函数的灵活性，我们经常在函数中定义多个参数，以便它可以处理不同形式的输入，从而为不同的场景推导出所需的结果。

假设你使用 Python 进行数据科学工作。你有一个以下函数来使用指定的数据集进行统计分析：

```
def run_stats_model(dataset, model, output_path):
    # process the dataset
    # apply the model
    # save the stats to the output path
    calculated_stats = 123              ❶
    return calculated_stats
```

❶ 使代码运行的标称值

这个函数如此重要且通用，以至于你在多个项目中都会使用它。在你的每个项目中，你使用相同的模型并将输出到不同的数据集上的相同文件夹。以下代码片段可能会揭示你在项目之间可能正在做的事情：

```
# Project A
run_stats_model(dataset_a1, "model_a", "project_a/stats/")
run_stats_model(dataset_a2, "model_a", "project_a/stats/")
run_stats_model(dataset_a3, "model_a", "project_a/stats/")
run_stats_model(dataset_a4, "model_a", "project_a/stats/")
```

如你所意识到的那样，这里有一个重复模式，因为相同的参数被用于多个函数调用。你的第一个反应可能是将默认参数应用到 run_stats_model 函数上。然而，这个解决方案并不理想，因为你可能仍然需要为其他项目指定这些参数：

```
# Project B
run_stats_model(dataset_b1, "model_b", "project_b/stats/")
run_stats_model(dataset_b2, "model_b", "project_b/stats/")
run_stats_model(dataset_b3, "model_b", "project_b/stats/")
run_stats_model(dataset_b4, "model_b", "project_b/stats/")

# Project C
run_stats_model(dataset_c1, "model_c", "project_c/stats/")
run_stats_model(dataset_c2, "model_c", "project_c/stats/")
run_stats_model(dataset_c3, "model_c", "project_c/stats/")
run_stats_model(dataset_c4, "model_c", "project_c/stats/")
```

在下一节中，你将了解一种名为部分函数的新技术，我们将看到如何使用部分函数在项目内部共享参数时简化函数调用。

### 7.5.1 “本地化”共享函数以简化函数调用

对于这个业务需求，我们在每个项目中使用相同的模型和输出路径来调用 run_stats_model 函数。由于 run_stats_model 在多个项目中共享，因此在每个项目中使用此函数是局部的。因此，我们可以将这种需求操作化为一个本地化问题。本节讨论了一个使用我们现有知识的工作解决方案。

由于每个项目使用相同的模型和输出路径，我们可以为每个项目创建共享函数的变体版本。例如，在 Project A 文件顶部，我们可能创建一个如下所示的函数：

```
def run_stats_model_a(dataset):
    model_stats = run_stats_model(dataset, "model_a", "project_a/stats/")
    return model_stats
```

可读性 尽管我可以写 return run_stats_models(dataset, "model_a", "project_a/stats/"), 我仍然想使用一个中间变量来表示函数调用的确切返回值。一般来说，返回一个明确定义的变量而不是直接从另一个函数调用返回东西是一个好主意。

run_stats_model_a 函数相当直接。它提供了一个便利的函数调用，该调用被 run_stats_models 函数包装。使用这个局部函数，所有对 run_stats_models 的原始调用都变成了以下形式：

```
# Project A
run_stats_model_a(dataset_a1)
run_stats_model_a(dataset_a2)
run_stats_model_a(dataset_a3)
run_stats_model_a(dataset_a4)
```

### 7.5.2 创建局部函数以定位函数

前一节定义了一个常规函数来定位共享函数。它是有效的。但它重写了轮子，因为 Python 已经为我们实现了这样的功能。更 Pythonic 的解决方案是使用 partial 函数来定位共享函数：

```
from functools import partial

run_stats_model_a = partial(run_stats_model, model="model_a", output_path="project_a/stats/")

run_stats_model_a("dataset_a")
# output: 123
```

partial 函数存在于 functools 模块中，该模块是 Python 标准库中包含一系列高级函数相关工具的模块。在 partial 函数中，我们指定共享函数以及我们想要设置的任何附加参数——在这种情况下，特定于项目的模型和输出路径。

提醒：我们之前使用 wraps 来在装饰期间保持函数的元数据。wraps 函数也在 functools 模块中。

创建的函数 run_stats_model_a 被称为*部分*函数。当我们调用它时，我们不再需要指定共享参数，这些参数已经被处理好了。使用 partial 函数技术，我们可以为每个项目创建单独的部分函数，并且它们可以显著简化调用签名，使代码更易读。

### 7.5.3 讨论

整个这一节（7.5）内容简短。我通过一个简单的例子向你展示一个有用的技巧：偏函数。当你积累代码库时，你会发现你经常需要在多个位置使用一些函数。在这种情况下，你可以从现有函数创建偏函数。这些偏函数在某个位置冻结共享参数，你可以省略这些参数以提高代码的清晰度。

### 7.5.4 挑战

偏函数是从其他函数创建的。你如何找出偏函数是从哪个函数创建的？

提示：与普通函数相比，偏函数有额外的属性。你可以通过调用 dir(partial_function_created)来检查其属性。检查列表以查看哪个属性是相关的。

## 摘要

+   Lambda 函数旨在执行一次性的小任务，这意味着你不会将 lambda 函数赋值给变量。

+   虽然 lambda 函数很方便，但不要重新发明轮子。在适用的情况下，使用内置函数来完成相同的工作，而不需要定义 lambda 函数，例如使用内置的 int 而不是 lambda x: int(x)。

+   函数在 Python 中是一等公民，因为它们是其他对象。你可以对对象执行的所有操作也可以应用于函数。

+   高阶函数接受函数作为输入和/或返回函数作为输出。一些值得注意的内置高阶函数包括 sorted、map 和 filter。

+   使用装饰器，我们可以将额外的功能应用于其他函数，而无需更改被装饰函数的原始功能。

+   虽然本章没有正式介绍，但闭包是一个重要的编程概念。它们是高阶函数创建并返回的内联函数，并且它们还绑定高阶函数定义的变量。装饰器是闭包技术的一种应用。

+   我们可以从生成器函数创建生成器，它使用 yield 关键字产生一个项目并暂时放弃控制。当再次调用时，它会记住其状态，并通过渲染下一个适用的项目或完成迭代来继续执行。

+   与其他迭代器相比，生成器更节省内存，因为它们不需要在开始迭代之前加载所有元素，而传统的迭代器（如列表和元组）必须在迭代之前加载所有元素。

+   我们使用偏函数来冻结共享函数的一些参数，以便我们有一个专门为项目服务的本地化版本的功能。偏函数消除了指定冻结参数的需要，这使得你的代码更简洁。
