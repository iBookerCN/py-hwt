# 附录 F.挑战的解决方案

第一章

没有挑战开始使用 Python。你 *赢了*！

第二章

第 2.1 节

我们从以下字典对象开始：

```
product = {"name": "Vacuum", "price": 130.675}
```

以下是为产生所需输出提供的解决方案：

```
product_tag = f"{product['name']}: {{{product['price']:.2f}}}"

assert product_tag == "Vacuum: {130.68}"
```

通常，我们使用花括号来插值变量，因此要使它们表示花括号符号本身而不是插值，你需要使用 {{ 来表示花括号符号本身。因此，{{{var_name} 被解释为一个左花括号加上来自 var_name 的插值字符串。

第 2.2 节

当我们使用 input 函数收集用户输入时，我们得到的是字符串。当我们期望数值时，我们需要将它们转换为相应的数值。我们可以有以下代码：

```
x = input("What's today's temperature in your area?")
x_num = float(x)                                                 ❶
if x_num < 10:
    x_output = f"You entered {x_num:.1f} degrees. It's cold!"    ❷
elif 10 <= x_num < 25:
    x_output = f"You entered {x_num:.1f} degrees. It's cool!"
else:
    x_output = f"You entered {x_num:.1f} degrees. It's hot!"

print(x_output)
```

❶ 将字符串转换为浮点数

❷ .1f 是浮点格式说明符。

如果你多次查看 x_output 的创建方式，你可能注意到一个重复的模式：唯一的不同之处在于描述天气的形容词。因此，更好的解决方案是

```
x = input("What's today's temperature in your area?")
x_num = float(x)
if x_num < 10:
    x_whether = "cold"
elif 10 <= x_num < 25:
    x_whether = "cool"
else:
    x_whether = "hot"

x_output = f"You entered {x_num:.1f} degrees. It's {x_whether}!"
print(x_output)
```

第 2.3 节

参数 maxsplit 指定当你使用 split 或 rsplit 时最大分割次数。当你忽略此参数时，两种方法都将使用分隔符的所有出现。或者，如果你设置此参数大于出现次数，你期望两种方法的结果相同，如下所示：

```
fruits = "apple,orange,pineapple,cherry,watermelon"
assert fruits.split(",") == fruits.split(",", 10) == 
➥ fruits.rsplit(",") == fruits.rsplit(",", 10) == 
➥ ['apple', 'orange', 'pineapple', 'cherry', 'watermelon']
```

然而，如果你使用一个小于最大可用分割次数的数字，你期望 split 和 rsplit 产生不同的结果：

```
assert fruits.split(",", 3) == ['apple', 'orange', 'pineapple', 
➥ 'cherry,watermelon']

assert fruits.rsplit(",", 3) == ['apple,orange', 'pineapple', 
➥ 'cherry', 'watermelon']
```

第 2.4 节

假设你想要拆分以下字符串：

```
data_to_split = "abc_,abc__,abc,,__abc_,_abc"
```

如你所见，分隔符是 _ 和 , 的可变混合。为了拆分此类字符串数据，我们可以使用以下模式：[,_]+，这意味着字符串中可以有多个匹配的 _ 或 , 出现。应用此模式，我们可以创建所需的拆分：

```
import re
pattern = r"[,_]+"                           ❶
splitted = re.split(pattern, data_to_split)
print(splitted)
# output: ['abc', 'abc', 'abc', 'abc', 'abc']
```

❶ 使用原始字符串进行模式创建

第 2.5 节

当我们处理多行文本时，我们可以使用 \n 来标识行的结束。因此，为了在不拆分行的情况下提取所需的记录，我们可以尝试以下模式，指定记录以换行符结束：

```
text_data = """101, Homework; Complete physics and math
some random nonsense
102, Laundry; Wash all the clothes today
54, random; record
103, Museum; All about Egypt
1234, random; record
Another random record"""

import re
pattern = r"(\d{3}), (\w+); (.+)\n"
splitted = re.findall(pattern, text_data)
print(splitted)

# output: [('101', 'Homework', 'Complete physics and math'), ('102', 
➥ 'Laundry', 'Wash all the clothes today'), ('103', 'Museum', 
➥ 'All about Egypt'), ('234', 'random', 'record')]
```

似乎一切正常，但有一个例外：我们还包含了错误的记录 ('234', 'random', 'record')。如果我们将此记录与我们的模式进行比较，匹配它并不令人惊讶，因为我们对三位标识符之前的内容没有任何限制。以下是一个更精确的构建模式的方法：

```
pattern = r"(?<!\d)(\d{3}), (\w+); (.+)\n"
splitted = re.findall(pattern, text_data)
print(splitted)

# output: [('101', 'Homework', 'Complete physics and math'), ('102',
➥ 'Laundry', 'Wash all the clothes today'), ('103', 'Museum', 
➥ 'All about Egypt')]
```

部分模式 (?<!\d) 被称为 *负向后视断言**，这意味着它只匹配没有数字在其前面的三位数字文本。请注意，此示例展示了正则表达式的高级用法。你可以在官方 Python 网站上找到更多信息：[`docs.python.org/3/library/re.html`](https://docs.python.org/3/library/re.html)。

第三章

第 3.1 节

当您需要保存一系列位置，例如一个人的旅行历史时，您希望使用列表作为数据模型，因为您预计用户可能会更改他们访问过的地方（例如添加新的地方）。

一个位置有一个特定的坐标，您不希望它改变。因此，您希望使用元组来保存坐标数据：

```
(latitude, longitude)
```

第 3.2 节

下面是我们想要根据描述长度进行排序的列表：

```
tasks = [
    {'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3},
    {'title': 'Homework', 'desc': 'Physics + Math', 'urgency': 5},
    {'title': 'Museum', 'desc': 'Egyptian things', 'urgency': 2}
]
```

我们知道我们需要将一个函数设置到关键字参数中，并且该函数应该按照以下方式计算任务描述的长度：

```
def using_by_desc_len(task):
    return len(task["desc"])

tasks.sort(key=using_by_desc_len, reverse=True)
print(tasks)

# output: [{'title': 'Museum', 'desc': 'Egyptian things', 'urgency': 
➥ 2}, {'title': 'Homework', 'desc': 'Physics + Math', 'urgency': 
➥ 5}, {'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3}]
```

我们定义了一个名为 using_by_desc_len 的函数，该函数返回任务的描述长度。作为提醒，此函数将作为键参数，它必须接受恰好一个参数。由于挑战要求如果描述更长，则任务具有更高的排名，因此必须将 reverse 参数设置为 True。如果您已经了解 lambda 函数（第 7.1 节），则可以使用以下代码进行排序：

```
tasks.sort(key=lambda x:len(x["desc"]), reverse=True)
```

第 3.3 节

由于命名元组是一个元组对象，我们不能更改它，因为它是不可变的。如果我们坚持这样做，我们将遇到 AttributeError：

```
from collections import namedtuple

Task = namedtuple("Task", "title desc urgency")
task = Task(title='Laundry', desc='Wash clothes', urgency=3)

task.urgency = 4
# ERROR: AttributeError: can't set attribute
```

但命名元组提供了一种名为 _replace 方法的解决方案：

```
task._replace(urgency=4)
# output: Task(title='Laundry', desc='Wash clothes', urgency=4)
```

请注意，此方法创建了一个新的元组对象，它具有更改后的值，而不是对原始对象进行原地更改。

第 3.4 节

假设我们有一个名为 numbers 的字典对象：

```
numbers = {"one": 1, "two": 2, "three": 3}
numbers_key = numbers.keys()
id_key = id(numbers_key)
print(id_key)

# output 140660045849520      ❶
```

❶ 在您的计算机上预期不同的值。

在此代码片段中，我们通过使用 keys 方法获取键，该方法是一个字典视图对象。内置的 id 函数可以获取此视图对象的内存地址。我们将通过添加新的键值对来更改字典对象：

```
numbers["four"] = 4
```

在此更改之后，我们可以看到 keys 在 numbers_key 对象中自动更新，并且内存地址保持不变，因为更新操作是针对同一个对象的：

```
print(numbers_key)
# output: dict_keys(['one', 'two', 'three', 'four'])

print(id_key)
# output: 140660045849520
```

第 3.5 节

字典对象中的键必须是可哈希的，因为哈希值将被底层哈希表用作存储机制。当您有具有相同哈希值的键时，将应用*最近查看规则*：稍后设置的键的值成为该键的值。在我们的例子中，整数 1 和浮点数 1.0 具有相同的哈希值：

```
assert hash(1) == hash(1.0) == 1
```

因此，根据最近查看规则，我们应该期望与 1.0 关联的值成为键的值：

```
numbers = {1: "one", 1.0: "one point one"}

print(numbers)
# output: {1: 'one point one'}
```

第 3.6 节

如提示所示，这些评估被称为*短路评估**。当 Python 尝试评估 expr_a 或 expr_b 时，如果它发现第一个表达式为 True，则使用第一个对象；否则，它使用第二个表达式。一些例子支持这个规则：

```
assert ({1, 2, 3} or {4, 5, 6}) == {1, 2, 3}
assert (False or []) == []
assert ("Hello" or "World") == "Hello"
```

当 Python 尝试评估 expr_a 和 expr_b 时，如果它发现第一个表达式为 False，则使用第一个对象；否则，它使用第二个表达式。一些例子支持这个规则：

```
assert ({1, 2, 3} and {4, 5, 6}) == {4, 5, 6}
assert (False and []) == False
assert ("Hello" and "World") == "World"
```

这个规则可能比或操作更难记住。这里有一个提示：因为它们是 and 操作的短路评估，所以只有当两者都为 True 时才被评估为 True。因此，如果 Python 发现第一个表达式为 False，则执行评估；结果必须是 False。因此，Python 使用第一个表达式。

第四章

第 4.1 节

当你从一个切片创建子序列时，它应该与原始序列完全相同。以下是一些示例：

```
num_list = [1, 2, 3, 4]
num_tuple = (1, 2, 3, 4)
num_str = "1234"

print(num_list[:2])
# output: [1, 2]

print(num_tuple[:2])
# output: (1, 2)

print(num_str[:2])
# output: 12
```

你可以使用 range 对象进行相同的切片操作。正如你所期望的，子序列也是一个 range 对象：

```
num_range = range(1, 5)

print(num_range[:2])
# output: range(1, 3)
```

第 4.2 节

我们需要获取 11 月的销售额。以下是整年的数据：

```
revenue_by_month = [95, 100, 80, 93, 92, 110, 102, 88, 96, 98, 115, 120]
```

如同该节所述，我们可以使用 revenue_by_month[-2]通过负索引来获取这个数据点。如果我们想使用正索引，我们可以通过计算长度来获取它：

```
assert revenue_by_month[-2] == 
➥ revenue_by_month[len(revenue_by_month) - 2]
```

第 4.3 节

如果你运行以下代码片段，你会遇到 ValueError：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

tasks = [
    Task("Laundry", 3),
    Task("Museum", 4),
    Task("Homework", 5),
    Task("Ticket", 2)
]

task_to_search = Task("Homework", 5)
tasks.index(task_to_search)
# ERROR: ValueError: <__main__.Task object at 0x7fee281be3e0> 
➥ is not in list
```

这种错误的原因是，尽管 task_to_search 看起来在 tasks 列表的第三项具有相同的属性，但自定义类的实例对象默认是不可比较的。内置数据，如字符串，是可比较的，因此你可以使用索引方法来定位项目。为了使比较工作，你必须重写 __eq__ 特殊方法：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def __eq__(self, __o: object):
        return self.__dict__ == __o.__dict__

tasks = [
    Task("Laundry", 3),
    Task("Museum", 4),
    Task("Homework", 5),
    Task("Ticket", 2)
]

task_to_search = Task("Homework", 5)
print(tasks.index(task_to_search))
# output: 2
```

请注意，你将在第八章学习如何定义自定义类。

第 4.4 节

当你解包一个包含嵌套结构的列表对象时，你可以像它们独立存在一样解包内部结构。以下代码展示了如何操作：

```
data_to_unpack = [1, (2, 3), 4]

a, (b, c), d = data_to_unpack
print(a, b, c, d)
# output: 1, 2, 3, 4
```

第 4.5 节

如果你直接将嵌套列表对象乘以 3，你将重复元素三次：

```
numbers = [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]]
print(numbers * 3)

# output: [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [1, 2, 3], 
➥ [4, 5, 6], [7, 8, 9], [10, 11, 12], [1, 2, 3], [4, 5, 6], [7, 8, 9],
➥ [10, 11, 12]]
```

然而，所需的输出是将每个元素乘以 3。对于这种类型的数据，你必须使用 for 循环：

```
numbers_multiplied = []
for number_list in numbers:
    embedded_list = []
    for number in number_list:
        number_multiplied = number * 3
        embedded_list.append(number_multiplied)
    numbers_multiplied.append(embedded_list)

print(numbers_multiplied)
# output: [[3, 6, 9], [12, 15, 18], [21, 24, 27], [30, 33, 36]]
```

嵌套的 for 循环不易阅读。一个更好的解决方案是使用列表推导，如第 5.2 节所述：

```
numbers_multiplied2 = [x*3 for number_list in numbers for x in number_list]
assert numbers_multiplied == numbers_multiplied2
```

显然，如果你的应用程序涉及大量的数值计算，那么 NumPy 库中的数组等数据结构（参见附录 B 中的包安装说明）是更好的选择。你可以通过以下方式使用 NumPy 库找到更简洁的解决方案：

```
import numpy as np

numbers_array = np.array(numbers)

print(numbers_array * 3)

# output the following lines:
[[ 3  6  9]
 [12 15 18]
 [21 24 27]
 [30 33 36]]
```

如此代码片段所示，与 NumPy 数组相乘的操作类似于你通常用数字进行的其他代数运算。这种做法不是更方便吗？

第五章

第 5.1 节

要连接三个或更多可迭代对象，我们按顺序列出它们。zip 迭代器的每个项目都包含来自每个可迭代对象的一个成员，形成一个元组对象，如下例所示：

```
numbers_int = [1, 2, 3]
numbers_word = ("one", "two", "three")
letters = "abc"
for item in zip(numbers_int, numbers_word, letters):
    print(item)

# output the following lines:
(1, 'one', 'a')
(2, 'two', 'b')
(3, 'three', 'c')
```

由 zip 操作形成的元素数量取决于元素最少的可迭代对象。以下示例提供了一个说明：

```
numbers_fewer = [1, 2]
numbers_more = [3, 4, 5, 6]
for item in zip(numbers_fewer, numbers_more):
    print(item)

# output the following lines:
(1, 3)
(2, 4)
```

一个可迭代对象 numbers_fewer 有两个元素，而另一个 numbers_more 有四个元素。当我们 zip 它们时，我们有两个配对，与 numbers_fewer 的数量相匹配。

第 5.2 节

尝试使用（expression for item in iterable）运行代码。以下是一个示例：

```
numbers = [1, 2, 3]

numbers_gen = (x*x for x in numbers)

print(type(numbers_gen))
# output: <class 'generator'>
```

如此代码片段所示，表达式 (x*x for x in numbers) 创建了一个生成器，这是一种内存高效的迭代器（见第 7.4 节）。显然，它不是一个元组对象，Python 中也没有元组推导的概念。

第 5.3 节

假设我们有一个以下的字典对象：

```
numbers = {"one": 1, "two": 2}
```

我们可以遍历这个字典对象的键：

```
for key in numbers.keys():
    print(key)

# output the following lines:
one
two
```

我们可以遍历这个字典对象的值：

```
for value in numbers.values():
    print(value)

# output the following lines:
1
2

```

我们可以遍历键值对：

```
for key, value in numbers.items():
    print(f"{key}: {value}")

# output the following lines:
one: 1
two: 2
```

在前面的代码中，这些项作为键和值形成元组对象，我们可以解包这个元组。值得注意的是，这里有一个语法糖。当我们遍历键时，我们可以直接使用字典对象本身，如下所示：

```
for key in numbers:
    print(key)

# output the following lines:
one
two
```

第 5.4 节

供您参考，您需要搜索的任务列表如下

```
from collections import namedtuple

Task = namedtuple("Task", "title, description, urgency")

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

当您尝试使用 break 语句查找紧急任务时，您可以这样做（如列表 5.7 所示）：

```
first_urgent_task1 = None

for task in tasks:
    if task.urgency == 5:
        first_urgent_task1 = task
        break

print(first_urgent_task1)
# output: Task(title='Homework', description='Physics and math', urgency=5)
```

挑战在于询问如果我们没有为 first_urgent_task1 设置初始值会发生什么。因为可能我们可能不会遇到任何紧急任务，所以 first_urgent_task1 永远不会被设置，使其无法使用。考虑以下修改以查看潜在的问题：

```
for task in tasks:
    if task.urgency > 5:
        first_urgent_task2 = task
        break

print(first_urgent_task2)
# ERROR: NameError: name 'first_urgent_task2' is not defined.
```

如此代码片段所示，如果任务的紧急程度大于 5，我们要求任务必须是紧急的。在这种情况下，似乎没有任务满足这一标准，因此 first_urgen_task2 永远不会被设置。当我们尝试打印它时，我们会遇到 NameError（见第 10.4 节）。

第六章

第 6.1 节

我们可以将时间戳作为默认参数嵌入。这个时间戳反映了定义时的时间，而不是调用时的时间：

```
from datetime import datetime
from time import sleep

def set_start_time(time=datetime.today()):
    print(f"Time: {time}")

for _ in range(3):
    set_start_time()
    sleep(1.0)

# output the following lines:
Time: 2022-04-25 20:22:06.337848
Time: 2022-04-25 20:22:06.337848
Time: 2022-04-25 20:22:06.337848
```

如您所见，我们多次调用函数，以为我们可以得到不同的时间戳。但每个时间戳都是相同的，显示了函数创建的时间。

第 6.2 节

返回值具有相同的结构，纬度和经度，我们可以创建一个命名元组来捕获这两个值。以下是一个可能的重构版本：

```
from collections import namedtuple

Coordinate = namedtuple("Coordinate", ["latitude", "longitude"])

def locate_me():
    # look up the user's current location
    return coordinate0

def locate_home():
    # look up the user's home location
    return coordinate1

def locate_work():
    # look up the user's work location
    return coordinate2
```

现在我们可以为这些函数中的每一个只返回一个元组对象，而不是返回两个值。

第 6.3 节

以下函数可以接受一个作为 int 或 str 列表参数，并提供类型提示：

```
def run_computation(numbers: list[int | str]):
    pass
```

在这个例子中，我们使用类型提示：list[int | str]，这意味着列表对象可以包含整数或字符串。

第 6.4 节

调用 example(a=1, b=2) 是有效的，因为我们使用了两个关键字参数。调用 example(1, 2) 是无效的，因为我们使用了位置参数，但函数接受关键字参数。调用 example(2a=1, 2b=2) 是无效的，因为这些标识符是无效的（它们不能以数字开头）。调用 example() 是有效的，因为它使用了零个关键字参数。**kwargs 表示可变数量的关键字参数，包括零个关键字参数。

第 6.5 节

我们可以使用以下 Google 风格的文档字符串：

```
def quotient(dividend, divisor, taking_int=False):
    """
    Calculate the product of two numbers with a base factor.

    Args:
      dividend: int | float, the dividend in the division
      divisor: int | float, the divisor in the division
      taking_int: bool, whether only taking the integer part of 
      ➥ the quotient;
        default: False, which calculates the precise quotient of the 
        ➥ two numbers

    Returns:
      float | int, the quotient of the dividend and divisor

    Raises:
      ZeroDivisionError, when the divisor is 0
    """

    if divisor == 0:
        raise ZeroDivisionError("division by zero")
    result = dividend / divisor
    if taking_int:
        result = int(result)
    return result
```

第七章

第 7.1 节

所有 lambda 函数都有一个名为 `<lambda>` 的名称，这是它们的官方名称，这也是为什么 lambda 函数被称为匿名函数。相比之下，一个常规定义的函数有一个与函数头部中定义的标识符相匹配的名称：

```
add_five = lambda x: x + 5

print(add_five.__name__)
# output: <lambda>

def add_ten(x):
    return x + 10

print(add_ten.__name__)
# output: add_ten
```

7.2 节

如提示所述，用户可能会使用不匹配任何指定条件的参数。我们应该为这种不期望的调用做好准备。通过使用 `get`，当指定的操作不在 `actions` 字典对象中时，我们可以使用 `fallback_action`。

7.3 节

如提示所示，我们需要添加另一层函数来处理参数。这是解决方案：

```
import functools
import time

def logging_time_app(app_name):
    def decorator(func):
        @functools.wraps(func)
        def logger(*args, **kwargs):
            """Log the time"""
            print(f"{app_name} --- {func.__name__} starts")
            start_t = time.time()
            value_returned = func(*args, **kwargs)
            end_t = time.time()
            print(f"{app_name} *** {func.__name__} ends; used time: 
            ➥ {end_t - start_t:.2f} s")
            return value_returned

        return logger

    return decorator

@logging_time_app("Task Tracker")
def example_app():
    pass

example_app()
# output the following lines:
Task Tracker --- example_app starts
Task Tracker *** example_app ends; used time: 0.00 s
```

最外层的函数 `logging_time_app` 是装饰器，它将应用程序名称作为其参数。在这个函数内部，我们定义了我们通常使用的典型装饰器，并且这个装饰器接受我们将要装饰的实际函数。

7.4 节

根据提示，我们可以编写以下生成器函数，它生成斐波那契数列中的数字：

```
def fibonacci(n):
    a, b = 0, 1
while a < n:
        yield a
        a, b = b, a + b
```

由于斐波那契数列是通过将两个连续的数字相加来创建下一个数字，因此我们用其前两个数字初始化序列，并相应地创建后续的数字。我们可以通过创建一个列表对象来尝试这个函数：

```
below_fiften = fibonacci(15)

numbers = list(below_fiften)

print(numbers)
# output: [0, 1, 1, 2, 3, 5, 8, 13]
```

这个列表表示了直到 13 的斐波那契数列。

7.5 节

假设我们有一个名为 `run_stats_model` 的函数和一个名为 `run_stats_model_a` 的部分函数：

```
from functools import partial

def run_stats_model(dataset, model, output_path):
    calculated_stats = 123
    return calculated_stats

run_stats_model_a = partial(run_stats_model, model="model_a", 
➥ output_path="project_a/stats/")
```

从 `run_stats_model` 创建部分函数。使用提示，我们可以查看这个部分函数的属性：

```
print(dir(run_stats_model_a))
# output: ['__call__', '__class__', '__class_getitem__', '__delattr__', 
➥ '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', 
➥ '__getattribute__', '__gt__', '__hash__', '__init__', 
➥ '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', 
➥ '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', 
➥ '__setstate__', '__sizeof__', '__str__', '__subclasshook__', 
➥ '__vectorcalloffset__', 'args', 'func', 'keywords']
```

如您所见，该函数有一个名为 `func` 的属性，这可能是告诉我们哪个函数是源函数的属性：

```
print(run_stats_model_a.func)
# output: <function run_stats_model at 0x7fedf82c30a0>
```

的确，它是 `run_stats_model` 函数。您还可以尝试找出 `args` 和 `keywords` 属性是什么。

8 章节内容

8.1 节

在 6.1 节中，我说过我们应该使用 `None` 作为可变参数的默认值。我们也应该在 `__init__` 方法中做同样的事情：

```
class Task:
    def __init__(self, title, desc, urgency, tags=None):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        if tags is None:
            self.tags = []
        else:
            self.tags = tags
```

我们还可以尝试三元表达式 `var = value_true if condition else value_false`。因此，我们可以这样更新前面的代码：

```
class Task:
    def __init__(self, title, desc, urgency, tags=None):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self.tags = [] if tags is None else tags
```

8.2 节

由于我们从一个元组对象创建实例对象，我们需要访问类的构造函数。因此，我们需要定义一个类方法来访问类的数据：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    @classmethod
    def task_from_tuple(cls, data):
        title, desc, urgency = data
        return cls(title, desc, urgency)
```

8.3 节

按照列表 8.9 中所示的示例，我们可以将相同的方法应用到紧急情况：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self._urgency = urgency

    @property
    def urgency(self):
        return self._urgency

    @urgency.setter
    def urgency(self, value):
        if value in range(1, 6):
            self._urgency = value
        else:
            raise ValueError("Can't set a value outside of 1 - 5")
```

详细说明请见列表 8.9。

8.4 节

我们可以不用硬编码类名，而是使用其特殊属性以编程方式检索此信息：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    def __repr__(self):
        return f"{self.__class__.__name__}({self.title!r}, {self.desc!r}, 
        ➥ {self.urgency})"
```

特殊属性 `__class__` 获取实例对象的类，该类具有 `__name__` 特殊属性，可以获取其类名。

8.5 节

以下代码展示了如何在子类中重写初始化方法：

```
class Employee:
    def __init__(self, name, employee_id):
        self.name = name
        self.employee_id = employee_id

class Supervisor:
    def __init__(self, name, employee_id, subordinates):
        super().__init__(name, employee_id)
        self.subordinates = subordinates
```

在 `Supervisor` 类的 `__init__` 方法中，我们使用 `super()` 创建其超类 `Employee` 的代理对象，这样我们就可以通过发送 `name` 和 `employee_id` 来使用其 `__init__` 方法。

9 章节内容

9.1 节

因为 move_to 与特定实例相关，我们可以将其转换为 Direction 类的实例方法：

```
from enum import Enum

class Direction(Enum):
    NORTH = 0
    SOUTH = 1
    EAST = 2
    WEST = 3

    def __str__(self):
        return self.name.lower()

    def move_to(self, distance: float):
        if self in self.__class__:
            message = f"Go to the {self} for {distance} miles"
        else:
            message = "Wrong input for direction"
        print(message)
```

如此代码片段所示，我们将 move_to 方法的第一个参数重命名为 self，它指向实例对象。在函数体内，我们可以使用 self.__class__ 来获取对 Direction 类的引用。

第 9.2 节

当我们创建数据类时，如果我们为字段设置默认值，我们可以使用 dataclasses 模块的 field 函数，该函数处理可变字段的默认值设置。以下代码显示了如何实现此功能：

```
from dataclasses import dataclass, field

@dataclass
class Bill:
    table_number: int
    meal_amount: float
    served_by: str
    tip_amount: float
    dishes: field(default_factory=list)
```

在此代码中，dishes 字段是可变的，我们可以将 default_factory 参数指定为 list，以便创建一个空列表对象。

第 9.3 节

如提示所述，元组对象是可序列化的，我们可以直接将它们转换为 JavaScript 对象表示法（JSON）字符串，如下所示：

```
import json
from collections import namedtuple

User = namedtuple("User", "first_name last_name age")
user = User("John", "Smith", "39")

print(json.dumps(user))
# output: ["John", "Smith", "39"]
```

第 9.4 节

假设你构建了一个客户管理应用，使用以下 Client 数据模型：

```
class ClientV0:
    def __init__(self, first_name, last_name, middle_initial='-'):
        self.first_name = first_name
        self.last_name = last_name
        self.middle_initial = middle_initial
        self.initials = first_name[0] + middle_initial + last_name[0]
```

一切都应该很简单。当你获取实例对象的缩写时，它使用你最初设置的值。但是，应用程序有一个允许用户更改其名称的功能，因此他们的缩写也可能在更新。为了使缩写即时计算，我们可以将属性 initials 转换为函数，如下所示：

```
class ClientV1:
    def __init__(self, first_name, last_name, middle_initial='-'):
        self.first_name = first_name
        self.last_name = last_name
        self.middle_initial = middle_initial

    def initials(self):
        return self.first_name[0] + self.middle_initial + self.last_name[0]
```

这种方法可行——但它可能会破坏你的代码。之前，你使用 client.initials 来访问客户的缩写；现在你必须使用 client.initials()。为了避免使用调用操作符，你可以应用属性装饰器：

```
class ClientV2:
    def __init__(self, first_name, last_name, middle_initial='-'):
        self.first_name = first_name
        self.last_name = last_name
        self.middle_initial = middle_initial

@property
    def initials(self):
        return self.first_name[0] + self.middle_initial + self.last_name[0]
```

这样，你只需使用 client.initials 来保持你的应用程序编程接口（API）的一致性，但通过调用此属性的函数来提供即时计算。因此，使用装饰器可以帮助你避免 API 中断更改。即使实现已经变成属性而不是属性，你也能保持 API 的一致性。

第 9.5 节

因为所有这些方法都可以是非公开的，所以我通过使用下划线前缀将它们转换为受保护的方法：

```
class Account:
    def __init__(self, student_id):
        self.student_id = student_id
        # query the database to get additional information using student_id
        self.account_number = self._get_account_number_from_db()
        self.balance = self._get_balance_from_db()

    def _get_account_number_from_db(self):
        # query database to locate the account number using student_id
        account_number = 123456
        return account_number

    def _get_balance_from_db(self):
        # query database to get the balance for the account number
        balance = 100.00
        return balance

class Demographics:
    def __init__(self, student_id):
        self.student_id = student_id
        # query the database to get additional information
        age, gender, race = self._get_demographics_from_db()
        self.age = age
        self.gender = gender
        self.race = race

    def _get_demographics_from_db(self):
        # query database to get the demographics using student_id
        birthday = "08/14/2010"
        age = self._calculated_age(birthday)
        gender = "Female"
        race = "Black"
        return age, gender, race

    @staticmethod
    def _calculated_age(birthday):
        # get today's date and calculate the difference from birthday
        age = 12
        return age
```

第十章

第 10.1 节

如提示所述，collections.abc 模块有 Iterable 类，可迭代对象通常应该实现了所需的 __iter__ 方法。因此，我们可以使用 isinstance 函数在这个类上检查一个对象是否是可迭代的：

```
from collections.abc import Iterable

def is_iterable(obj):
    if isinstance(obj, Iterable):
        outcome = "is an iterable"
    else:
        outcome = "is not an iterable"
    print(type(obj), outcome)
```

使用这个更新的函数，我们可以检查一些常见的数据类型：

```
is_iterable([1, 2, 3])
# output: <class 'list'> is an iterable

is_iterable((404, "Data"))
# output: <class 'tuple'> is an iterable

is_iterable("abc")
# output: <class 'str'> is an iterable

is_iterable(456)
# output: <class 'int'> is not an iterable
```

第 10.2 节

为了测试在函数中使用变量如何改变引用计数，我们可以编写一个简单的函数：

```
import sys

class Task:
    def __init__(self, title):
        self.title = title

task = Task("Homework")

def get_detail(obj):
    print(sys.getrefcount(obj))
```

如果我们用 task 变量调用 get_detail，引用计数变为

```
get_detail(task)
# output: 4
```

为什么是 4？第一次计数是任务变量本身。当你调用 get_detail 时，你发送 task，使计数变为 2。函数 get_detail 接收 task，使计数变为 2。在函数体内，调用 sys.getrefcount 添加另一个计数，使计数变为 4。

第 10.3 节

根据挑战中指定的要求，我们可以将我们的 Task 类更新为以下版本：

```
class Task:
    def __init__(self, title, desc, tags = None):
        self.title = title
        self.desc = desc
        self.tags = [] if tags is None else tags

    def __copy__(self):
        new_title = f"Copied: {self.title}"
        new_desc = self.desc
        new_tags = self.tags.copy()
        new_task = self.__class__(new_title, new_desc, new_tags)
        return new_task
```

In the __copy__ method, we create a new title and a new tags list for the copied object. We can check whether the __copy__ method works as intended by using this code:

```
from copy import copy

task = Task("Homework", "Math and physics", ["school", "urgent"])

new_task = copy(task)

print(new_task.__dict__)
# output: {'title': 'Copied: Homework', 'desc': 'Math and physics', 
➥ 'tags': ['school', 'urgent']}
```

To double-check whether the tags attributes of these two objects are indeed different, we can try changing one list:

```
task.tags.append("red")
print(task.tags)
# output: ['school', 'urgent', 'red']

print(new_task.tags)
# output: ['school', 'urgent']
```

Everything works as expected: task.tags and new_task.tags are two distinct list objects.

第 10.4 节

In Python, the if...else... statement doesn’t form its own scope, unlike classes and functions. As there is no scope, you can change a global variable without using the global keyword, as shown in this example:

```
import random

weather = "sunny"

if random.randint(1, 100) % 2:
weather = "cloudy"
else:
    weather = "rainy"

print(weather)
# output: cloudy     ❶
```

❶ You may get a different result because of the randomness.

As shown in this code snippet, we change the weather variable without the global keyword, indicating that the if...else... statement doesn’t form a scope, making weather fall outside it.

第 10.5 节

When you define a decorator as a class, to keep the metadata for a decorated function, you know that you need to wrap the function. But unlike a decorator function, in which you use the wraps decorator, a class-based decorator uses the method update_wrapper, which helps keep the metadata:

```
import time
import functools

class TimeLogger:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        def logger(*args, **kwargs):
            start = time.time()
            result = func(*args, **kwargs)
            print(f"Calling {func.__name__}: {time.time() - start:.5f}")
            return result
        self._logger = logger

    def __call__(self, *args, **kwargs):
        return self._logger(*args, **kwargs)

@TimeLogger
def calculate_sum(n):
    return sum(range(n))

print(calculate_sum.__name__)
# output: calculate_sum
```

Using update_wrapper is like using the wraps decorator. You update the wrapper in the __init__ method of the TimeLogger class. Notably, the wraps decorator is syntactic sugar, as it’s invoking the update_wrapper under the hood.

第十一章

第 11.1 节

我们需要给每个项目添加一个换行符。使用列表推导式，我们可以通过 list_data 创建一个新的列表对象：

```
list_data = [
'1001,Homework,5',
'1002,Laundry,3',
'1003,Grocery,4'
]

updated_list_data = [f"{x}\n" for x in list_data]
```

With the updated list, we can use the writelines function to produce the desired file. We can double-check whether the writing is successful by reading the data:

```
with open("tasks_list_write.txt", "w") as file:
    file.writelines(updated_list_data)

with open("tasks_list_write.txt") as file:
    print(file.read())

# output the following lines:
1001,Homework,5
1002,Laundry,3
1003,Grocery,4
```

第 11.2 节

The writerows works with a list object, so we can embed each row’s data (list object) within an outer list object, as suggested by the hint:

```
tasks = [
    ['1001', 'Homework', '5'],
    ['1002', 'Laundry', '3'],
    ['1003', 'Grocery', '4']
]
```

Then we can run the following code to write this list:

```
import csv

with open("tasks_writer.txt", "w", newline="") as file:
    csv_writer = csv.writer(file)
    csv_writer.writerows(tasks)
```

如果我们打开文件 tasks_writer.txt，我们应该看到数据被正确输入。

第 11.3 节

We override the __reduce__ method within the MaliciousTask class as follows:

```
import os

class MaliciousTask:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def __reduce__(self):
        print("__reduce__ is called")
        return os.system, ('rm hacking.txt',)
```

Specifically, we use ('rm hacking.txt',) instead of ('touch hacking.txt'). The command rm means that we’ll delete the specified file. After updating the class, we can run the code in listing 11.14 to see the effect.

第 11.4 节

We can call the exists method on an instance of the Path class to check a file’s existence. Thus, we can update listing 11.17 to the following version:

```
from pathlib import Path
import shutil

shutil.rmtree("subjects")     ❶

subject_ids = [123, 124, 125]
data_folder = Path("data")

for subject_id in subject_ids:
    subject_folder = Path(f"subjects/subject_{subject_id}")
    subject_folder.mkdir(parents=True, exist_ok=True)

    for subject_file in data_folder.glob(f"*{subject_id}*"):
        filename = subject_file.name
        target_path = subject_folder / filename
        if not target_path.exists():
            _ = shutil.copy(subject_file, target_path)
            print(f"Copying {filename} to {target_path}")
        else:
            print(f"{filename} already exists at {target_path}")
```

❶ 移除现有的文件夹

As highlighted in this code, we copy the files only if the file at the target path doesn’t exist, preventing us from overwriting already-processed files.

第 11.5 节

我们知道可以通过访问文件的 st_mtime 属性来找到文件的修改时间。因此，我们可以创建以下函数来返回过去 24 小时内修改的文件：

```
from pathlib import Path
import time

def select_recent_files_24h(directory):
    dir_path = Path(directory)
    current_time = time.time()
    time_cutoff = current_time - 24 * 3600
    good_files = []
    for file_path in dir_path.glob("*"):
        file_time = file_path.stat().st_mtime
        if time_cutoff <= file_time <= current_time:
            good_files.append(file_path)

    return good_files
```

模式"*"允许我们遍历目录中的所有文件。我们指定文件的修改时间必须在过去的 24 小时内。如果一个文件满足这个要求，我们就将其添加到 good_files 列表中，作为这个函数的最终输出。

第十二章

第 12.1 节

我们可以调用记录器的 hasHandlers 方法来检查在添加处理器之前记录器是否有任何处理器：

```
import logging

logger = logging.getLogger(__name__)

if not logger.hasHandlers():
    file_handler = logging.FileHandler("taskier.log")
    logger.addHandler(file_handler)
```

为了清除处理器，我们可以操作记录器的 handlers 属性，它是一个列表对象：

```
print(logger.handlers)
# output: [<FileHandler /directory/taskier.log (NOTSET)>]

logger.handlers.clear()     ❶

print(logger.handlers)
# output: []
```

❶ 移除所有处理器

第 12.2 节

为了演示会发生什么，我使用了一个流处理器，以便消息可以在控制台中打印：

```
import logging

logger = logging.getLogger(__name__)
logger.handlers = []
logger.setLevel(logging.WARNING)

stream_handler = logging.StreamHandler()
stream_handler.setLevel(logging.DEBUG)
logger.addHandler(stream_handler)

logger.info("It's an info message.")
# output: None (hide automatically in the console)
logger.warning("It's a warning message.")
# output: It's a warning message.
```

如果你在这个控制台中运行此代码，你会看到只显示了警告消息；INFO 级别的日志消息低于记录器的级别，因此它不会被发送到处理器。相比之下，WARNING 级别的消息符合记录器的级别要求，并被转发到处理器。

第 12.3 节

如提示所示，你可以在控制台中运行可能有问题代码并查看发生了什么。以下是一个示例：

```
>>> urgency = int("3#")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: invalid literal for int() with base 10: '3#'
```

你会看到你遇到了 ValueError 异常。回退并在这个 try...except...语句中添加这个异常：

```
try:
    urgency = int(urgency_str)
except ValueError:
    # the operation when ValueError happens
```

第 12.4 节

如果你运行挑战中的代码，你会看到你的控制台有如下输出：

```
Done processing text: Laundry,3
finally
```

你看不到任务被返回，因为在 try 子句的返回语句执行之前，finally 子句中的返回语句已经执行了。

第 12.5 节

为了让你能够多次尝试代码，我定义了一个函数，可以根据不同的输入创建任务：

```
def create_task(task_title): 
    try:
        print(f"Trying to process {task_title}")
        task = Task(task_title)
    except TypeError as e:
        print(f"Couldn't create the task, error: {e}")
    else:
        print(f"Created task: {task}")
    finally:
        print(f"Done processing {task_title}")
```

这个函数使用了异常处理中的所有四个子句。尝试调用这个函数：

```
>>> create_task(100)
Trying to process 100
Couldn't create the task, error: Please instantiate the Task using 
➥ string as its title
Done processing 100
>>> create_task("Laundry")
Trying to process Laundry
Created task: <__main__.Task object at 0x1043e7b80>
Done processing Laundry
```

当你使用非 str 对象时，你会看到 try、except 和 finally 子句被执行。当你使用 str 对象时，你会看到 try、else 和 finally 子句被执行。

第十三章

第 13.1 节

有不同的方法使回溯更加复杂。以下是一个可能的解决方案：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def _report(self):
        print("report")
        report = "Urgency: " + self.urgency

    def _send_report(self):
        print("send report")
        self._report()

    def _update_db(self):
        # update the record in the database
        print("update the database")
        self._send_report()

    def update_urgency(self, urgency):
        self.urgency = urgency
        self._update_db()

task = Task("Laundry", 3)
task.update_urgency(4)

# output the following lines:
update the database
send report
report
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 17, in update_urgency
  File "<stdin>", line 14, in _update_db
  File "<stdin>", line 10, in _send_report
  File "<stdin>", line 7, in _report
TypeError: can only concatenate str (not "int") to str
```

在类中，我们使用多种方法相互调用，导致回溯有多个调用。

第 13.2 节

命名空间动态跟踪变量。调用内置的 locals 函数可以揭示在特定时刻本地命名空间中可用的内容。以下代码片段是变化的快照：

```
$ python3 task_debug.py
> /fullpath/task_debug.py(10)create_task()
-> task_text = obtain_text_data(inject_bug)
(Pdb) locals()
{'inject_bug': False}
(Pdb) n
> /fullpath/task_debug.py(11)create_task()
-> title, urgency_text = task_text.split(",")
(Pdb) locals()
{'inject_bug': False, 'task_text': 'Laundry,3'}
(Pdb)
```

第 13.3 节

我们可以定义以下函数，从元组对象创建 Task 类的实例：

```
def create_task_from_tuple(task_tuple):
    title, urgency = task_tuple
    task = Task(title, urgency)
    return task
```

我们可以在 create_task_from_tuple 函数的测试类中定义以下测试函数：

```
import unittest

class TestTaskCreation(unittest.TestCase):
    def setUp(self):
        task_to_compare = Task("Laundry", 3)
        self.task_dict = task_to_compare.__dict__

    def test_create_task_from_tuple(self):
        task_tuple = ("Laundry", 3)
        created_task = create_task_from_tuple(task_tuple)
        self.assertEqual(created_task.__dict__, self.task_dict)
```

第 13.4 节

你可以更新方法使其显式地抛出异常。你需要按照以下方式更改 test_class.py 文件中的 Task 类：

```
class Task:
    def __init__(self, title, urgency):
        self.title = title
        self.urgency = urgency

    def formatted_display(self):
        displayed_text = f"{self.title} ({self.urgency})"
        raise TypeError("This is a TypeError")
        # the next return statement will be skipped due to raising 
        ➥ an exception
        return displayed_text
```

当你再次运行 test_task_class.py 时，你将在命令行工具中看到以下输出，显示我们遇到了由于代码中的 TypeError 而导致的错误。请注意，输出显示..E 而不是..F，因为它是一个错误而不是测试失败：

```
$ python3 test_task_class.py
..E
======================================================================
ERROR: test_formatted_display (__main__.TestTask)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/fullpath/test_task_class.py", line 21, in test_formatted_display
    displayed_text = task.formatted_display()
  File "/fullpath/task_class.py", line 22, in formatted_display
    raise TypeError("This is a TypeError")
TypeError: This is a TypeError

----------------------------------------------------------------------
Ran 3 tests in 0.001s

FAILED (errors=1)
```

第十四章

第 14.1 节

如果您的电脑是 Mac，请使用终端；如果您的电脑在 Windows 下运行，请使用命令行工具。导航到所需的目录，然后运行以下命令以创建虚拟环境：

```
$ python3 -m venv python-env
```

创建虚拟环境后，您需要运行以下命令来激活它：

```
# for Mac:
$ source taskier-env/bin/activate

# for Windows:
> taskier-env\Scripts\activate.bat
```

要安装 pandas 库，请运行以下命令：

```
$ pip install pandas
```

要在 Visual Studio Code 中使用此虚拟环境，请参阅第 14.1.4 节以获取详细说明。

第 14.2 节

我们可以使用布尔标志来指示记录是否找到：

```
def delete_from_db(self):
    """Delete the record from the database
    """
    if app_db == TaskierDBOption.DB_CSV.value:
        with open(app_db, "r+") as file:
            lines = file.readlines()
            found_record = False
            for line in lines:
                if line.startswith(self.task_id):
                    found_record = True
                    lines.remove(line)
                    break
            if not found_record:
                raise Exception("Record not found error.")
            else:
                file.seek(0)
                file.truncate()
                file.writelines(lines)
```

如此代码片段所示，我们为标志设置了一个初始的 False 值。如果我们找到记录，我们将其设置为 True。当布尔值为 False 时，我们可以引发异常。

第 14.3 节

第七章介绍了如何创建一个时间记录装饰器。以下是一个可能的实现，摘自列表 7.9：

```
import functools
import time

def logging_time_wraps(func):
 @functools.wraps(func)
    def logger(*args, **kwargs):
        """Log the time"""
        print(f"--- {func.__name__} starts")
        start_t = time.time()
        value_returned = func(*args, **kwargs)
        end_t = time.time()
        print(f"*** {func.__name__} ends; used time: {end_t - 
        ➥ start_t:.10f} s")
        return value_returned

    return logger
```

您可以使用这个装饰器来装饰类中的方法。为了展示一个概念证明，我装饰了 load_tasks 方法：

```
@classmethod
@logging_time_wraps
def load_tasks(cls, statuses: list[TaskStatus]=None, 
➥ urgencies: list[int]=None, content: str=""):
```

虽然我并不打算进行正式的比较，但看起来 SQLite 3 数据库在数据读取速度方面优于 CSV 文件。请注意，我们处理的是少量数据，因此这两个来源之间的差异似乎微不足道：

```
# Using the CSV file as the data source
*** load_tasks ends; used time: 0.0008411407 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0005502701 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0004429817 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002791882 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0003058910 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0005359650 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002870560 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0004091263 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0004007816 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002658367 s

# Using the SQLite as the data source
--- load_tasks starts
*** load_tasks ends; used time: 0.0003259182 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002837181 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0004198551 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002789497 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0003492832 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0003030300 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0004410744 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0003309250 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0003337860 s
--- load_tasks starts
*** load_tasks ends; used time: 0.0002810955 s
```

第 14.4 节

我们可以在 streamlit 的 selectbox 小部件中使用任何可迭代对象作为选项。当我们使用字典对象作为可迭代对象时，使用 dict 和 dict.keys()是相同的，如下例所示：

```
numbers = {0: "zero", 1: "one", 2: "two"}

assert list(numbers) == list(numbers.keys())
```
