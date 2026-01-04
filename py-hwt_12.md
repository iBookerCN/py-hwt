# 9 超越基础使用类

本章涵盖

+   创建枚举

+   消除自定义类的样板代码

+   处理 JSON 数据

+   创建懒属性

+   重构繁琐的类

Python 在其核心是一个面向对象的语言。面向对象语言的标志是使用对象来保存数据和提供功能，这通常需要你实现定义良好的自定义类。在第八章中，你学习了定义类的必要技术。但还有很多其他技术可以帮助我们定义更健壮的自定义类，从而使我们能够构建一个具有良好定义的数据模型的更易于维护的代码库。

自定义类通常需要实现几个特殊方法，例如包括 __init__ 和 __repr__。随着你编写更多的代码，你可能会发现编写这些方法很繁琐，因为它们可能是样板代码。你知道你可以使用 dataclass 装饰器来移除样板代码吗？

在本章中，你将学习高级技术。其中一些技术，如创建枚举，有特定的用例（例如，当你需要枚举时，比如在我们的任务管理应用程序中的任务状态）。其他技术更为基础，如重构繁琐的类和创建懒属性，无论你制作什么应用程序，你都会发现这些技术很有用。请特别注意这些与项目无关的技术。

## 9.1 我该如何创建枚举？

在我们的应用程序中，一些数据自然地属于同一概念伞下的同一概念。考虑四个方向——北、东、南和西，它们都属于方向类别。当我们在我们应用程序中表示这些数据时，最简单的方法是使用字符串：“north”、“east”、“south”和“west”。然而，当我们编写一个期望方向的函数时，即使我们提供了类型提示，用户也可能不清楚他们应该提供什么数据，如下例所示：

```
def move_to(direction: str, distance: float):
    if direction in {"north", "south", "east", "west"}:
        message = f"Go to the {direction} for {distance} miles"
    else:
        message = "Wrong input for direction"
    print(message)
```

因为字符串缺乏固有的语义，当用户调用此函数时，他们没有任何线索关于他们应该提供什么，可能会使用一个与函数不兼容的语义上有意义的字符串：

```
move_to("North", 2)

# output: Wrong input for direction
```

如你所预期，如果我们能提供更多关于方向参数的具体类型信息，用户就会清楚地知道他们应该输入什么。此外，当你定义一个具有离散成员的类型时，例如星期和季节，枚举就有一个完美的用例。本节将探讨这个特性。

### 9.1.1 避免为枚举使用常规类

有些人关于实现枚举的第一想法可能是使用一个常规的自定义类。然而，正如本节所讨论的，如果你使用常规类来实现枚举，可能会遇到一些缺点。首先，让我们看看使用自定义类的一个可能的实现样子：

```
class Direction:
    NORTH = 0
    SOUTH = 1
    EAST = 2
    WEST = 3
```

从风格的角度来看，有两点是值得注意的：

+   因为这四个方向是常量，所以通常使用全部大写字母。

+   在大多数编程语言中，枚举使用整数值作为枚举成员的值。

除了这两点风格说明之外，此实现通过在 Direction 类中定义类属性进行了一些“黑客式”操作。你可以通过访问这些类属性来使用这些“枚举”（正如你将在 9.1.3 节中看到的，它们并不是真正的枚举）：

```
print(Direction.NORTH)
# output: 0

print(Direction.SOUTH)
# output: 1
```

你可能注意到一些缺点。首先，这些成员的类型不是 Direction，这阻止了你在函数中使用 Direction 时使用这些成员（如图 9.1 所示）。

![CH09_F01_Cui](img/CH09_F01_Cui.png)

图 9.1 当类属性用作枚举时类型不兼容。你可以使用自定义类作为参数的类型提示，但不能在函数调用中使用成员。

成员 Direction.North 的值为 0，这是一个整数，而不是 Direction 类的实例。当你使用枚举时，你应该期待每个成员都是枚举类的实例。

另一个缺点是，你不能迭代类来遍历每个成员，因为“成员”是类属性；它们不是一个统一的实体，也不能代表枚举概念。相比之下，真正的枚举类应该支持迭代每个成员。这些缺点削弱了常规类作为枚举的目的，这是一个非 Pythonic 的实现。正如下一节所揭示的，我们将使用 enum 模块来解决这些缺点。

### 9.1.2 创建枚举类

你在 8.5 节中学习了关于子类的内容。创建枚举类是创建 enum 模块中内置 Enum 类的子类的过程。在本节中，你将学习如何实现一个表示方向的枚举类。下面的列表显示了代码。

列表 9.1 实现枚举类

```
from enum import Enum

class Direction(Enum):
    NORTH = 0
    SOUTH = 1
    EAST = 2
    WEST = 3
```

与自定义类实现相比，真正的枚举类是 Enum 类的子类。通过继承 Enum，枚举类将看似类属性转换为离散成员。在类体内部，我们指定成员及其关联的值。值得注意的是，我们还可以将枚举类创建为一行代码：

```
class DirectionOneLiner(Enum):
    NORTH = 0; SOUTH = 1; EAST = 2; WEST = 3
```

尽管你可以通过在单行上使用分号分隔成员来在枚举类中声明成员，但我建议使用前者风格——为每个成员定义一行——因为它有更好的可读性。

可读性 枚举类中的每个成员应占一行，这样更容易看到成员是什么，以及计算成员的数量。

在许多用例中，你不需要关心成员的原始值。在我们的示例中，我们一直在使用增量的小整数，但你也可以使用任何整数：

```
class DirectionRandomInt(Enum):
    NORTH = 100
    SOUTH = 200
    EAST = 300
    WEST = 400
```

此外，Python 并不限制成员原始值所使用的数据类型。你还可以使用字符串代替整数，如下例所示：

```
class DirectionString(Enum):
    NORTH = "N"
    SOUTH = "S"
    EAST = "E"
    WEST = "W"
```

### 9.1.3 使用枚举

在我们定义枚举类之后，是时候探索如何从类中使用枚举了。本节涵盖了这一主题。

检查枚举成员的类型

枚举的第一个用途是检查枚举成员的类型。从 9.1.1 节中，我们知道当我们使用常规类时，使用类属性的枚举没有类的类型。在真正的枚举类中，一切工作方式都不同，如下例所示：

```
north = Direction.NORTH

print("north type:", type(north))
# output: north type: <enum 'Direction'>

print("north check instance of Direction:", isinstance(north, Direction))
# output: north check instance of Direction: True
```

如您所见，枚举类的“属性”类型与类类型相同：北变量具有 Direction 类的类型。也就是说，每个成员代表类的一个预定义实例。

使用枚举成员的属性

由于成员本质上都是枚举类的实例，所以每个成员都有实例属性并不令人惊讶。在这些属性中，最重要的是名称和值，它们是枚举成员的名称及其关联的值：

```
print("north name:", north.name)
# output: north name: NORTH

print("north value:", north.value)
# output: north value: 0
```

成员的值在多种用例中很有用。假设我们收到一个应用程序编程接口（API）响应，其中整数表示用户应前往的方向。以下代码片段展示了这一场景：

```
direction_value = 2

direction = Direction(direction_value)

print("Direction to go:", direction)
# output: Direction to go: Direction.EAST
```

如您所见，我们通过向构造函数提供适用值来构造枚举成员。因为 EAST 在 Direction 类中的值为 2，所以使用 2 调用构造函数创建 EAST 方向。如果您尝试创建一个具有未定义值的成员，您会遇到异常：

```
unknown_direction = Direction(8)
# ERROR: ValueError: 8 is not a valid Direction
```

迭代所有枚举成员

我们定义枚举的主要原因是为了将相关概念以枚举类成员的形式分组。当用户想要找出这些成员是什么时，他们可以迭代枚举类——这是常规类所不具备的功能。本节展示了如何迭代枚举类的成员。

枚举类 Direction，作为 Enum 的子类，按设计是一个由其成员组成的可迭代对象。因此，我们可以对 Direction 类使用迭代技术，如下所示：

```
all_directions = list(Direction)

print(all_directions)
# output: [<Direction.NORTH: 0>, <Direction.SOUTH: 1>, 
➥ <Direction.EAST: 2>, <Direction.WEST: 3>]
```

此代码展示了如何创建一个包含所有方向的列表对象。如 5.1 节所述，我们通过使用列表构造函数和可迭代对象：Direction 类来创建列表。因为 Direction 是可迭代的，所以您也可以在 for 循环中使用它：

```
for direction in Direction:
    pass
```

### 9.1.4 为枚举类定义方法

在本质上，枚举类仍然是一个 Python 自定义类，因此我们可以定义适用方法来为类添加更多灵活的功能。我们已经学习了如何创建枚举，并且知道枚举类是一个可迭代的对象。我们现在准备好更新 move_to 函数，如下代码片段所示：

```
def move_to(direction: Direction, distance: float):
    if direction in Direction:
        message = f"Go to the {direction} for {distance} miles"
    else:
        message = "Wrong input for direction"
    print(message)
```

需要注意的一个重要事项是，我们在 Direction 中使用 direction 来确定提供的方向参数是否合适。当我们调用此函数时，我们得到期望的类型提示。然而，输出看起来并不完美：

```
move_to(Direction.NORTH, 3)
# output: Go to the Direction.NORTH for 3 miles
```

输出并不友好，因为显示的方向是 "Direction.NORTH" 而不是你预期的 north。为了解决这个问题，我们可以定义一个自定义实例方法来为成员显示适当的人类可读输出，如下一列表所示。

列表 9.2 添加自定义方法

```
class Direction(Enum):
    NORTH = 0
    SOUTH = 1
    EAST = 2
    WEST = 3

    def __str__(self):
        return self.name.lower()

def move_to(direction: Direction, distance: float):
    if direction in Direction:
        message = f"Go to the {direction} for {distance} miles"
    else:
        message = "Wrong input for direction"
    print(message)

move_to(Direction.NORTH, 3)
# output: Go to the north for 3 miles
```

在列表 9.2 中，有两件重要的事情值得关注：

+   我们在 Direction 类中重写了 __str__ 方法。如第 8.4 节所述，__str__ 决定了实例的字符串表示。

+   在消息的 f-string 中，大括号包围着 direction，它在幕后调用 __str__ 方法。从打印输出中，你可以看到我们得到了方向参数的人类可读输出。

列表 9.2 中的代码片段显示，你可以覆盖枚举类中的特殊方法。你还可以根据需要定义其他方法。例如，你可以在 Direction 类中将 move_to 函数定义为实例方法；我将把这个任务留给你在第 9.1.6 节中挑战。

### 9.1.5 讨论

枚举是在你有一些相关概念属于同一类别时最常用的技术。要使用枚举，通过在 enum 模块中从 Enum 类派生创建一个枚举类。当你需要向枚举类添加自定义行为时，你可以像处理常规类一样定义方法。

### 9.1.6 挑战

Zoe 正在构建一个基于位置的应用程序，其中她定义了一个 Direction 类，如前几节所示。在列表 9.2 中，move_to 函数是在 Direction 类外部定义的，但她认为将此函数作为实例方法更合理。你能帮她完成转换吗？

提示：将 move_to 函数放置在 Direction 类体内部。对于实例方法，别忘了第一个参数是 self，它指的是实例对象。

## 9.2 我如何使用数据类来消除样板代码？

数据是任何编程项目的核心元素。所有程序都有一个数据的位置。在第 3.3 节中，你学习了如何通过使用命名元组创建轻量级的数据模型。然而，由于它们的不可变性，命名元组最好用作数据持有者。如果你想实现数据的可变性和在数据操作中的更大灵活性，你需要创建一个自定义类，如第八章所讨论的。在自定义类中，最佳实践包括实现特殊方法，如 __init__ 和 __repr__：

```
class CustomData:
    def __init__(self, attr0, attr1, attr2):
        self.attr0 = attr0
        self.attr1 = attr1
        self.attr2 = attr2

    def __repr__(self):
        return f"CustomData({self.attr0}, {self.attr1}, {self.attr2})"
```

在 __init__ 方法中，我们将所有参数分配给实例的每个属性，而在 __repr__ 方法中，我们创建一个 f-string，它模仿字符串字面量以进行实例化。这些方法的代码是样板代码，这意味着一切都遵循预定义的模板。如果你定义了许多其他类，你将几乎为这些方法做同样的事情。为什么我们不能消除这种样板代码？在本节中，我们将发现如何使用数据类创建一个没有所有样板代码的类。

概念 在编程中，*样板代码* 指的是在需要高度相似（或相同）代码的地方未做任何重大修改的代码。样板代码是一种重复的模式，尽管它处于更高的层次。

### 9.2.1 使用 dataclass 装饰器创建数据类

第 7.3 节介绍了装饰器，它们在不修改原始函数性能的情况下为装饰的函数提供额外的功能。然而，装饰器不仅可以装饰函数，当它们被正确定义时，也可以装饰类。其中一种特殊的装饰器是 dataclass，它通过装饰类来处理样板代码，正如本节所讨论的。

dataclass 装饰器在 dataclasses 模块中可用。在讨论如何使用这个装饰器之前，请检查下一列表中的代码，该代码创建了一个用于模拟餐厅账单管理的数据类。

列表 9.3 创建数据类

```
from dataclasses import dataclass

@dataclass
class Bill:
    table_number: int
    meal_amount: float
    served_by: str
    tip_amount: float
```

在列表 9.3 中观察以下三点：

+   *我们导入* dataclass *装饰器* 从* dataclasses *模块，该模块是标准 Python 库的一部分。* 如果你从官方 Python 网站安装 Python，dataclasses 模块应该已经存在于你的计算机上。

+   *与使用函数装饰器类似，你将装饰器放置在类的头部上方，形式为* @dataclass。

+   *在类的主体中，你指定具有相应类型的属性。* 注意，指定类型对于数据类是必需的。

在本节的开始，我提到我们可以使用数据类来消除一些样板代码，包括 __init__ 和 __repr__。换句话说，dataclass 装饰器已经处理了样板代码：

```
bill0 = Bill(5, 60.5, "John", 10)

bill_output = f"Today's bill: {bill0}"

print(bill_output)
# output: Today's bill: Bill(table_number=5, meal_amount=60.5,
➥ served_by='John', tip_amount=10)
```

如你所见，我们创建了一个 Bill 类的实例对象，尽管在类中从未显式定义 __init__ 方法。以类似的方式，在不实现 __repr__ 方法的情况下，我们得到了实例的正确字符串表示形式，它模仿了实例化时的字符串。

### 9.2.2 为字段设置默认值

在初始化方法中为某些属性设置默认值可以使代码更简洁并节省用户的时间。数据类支持为属性设置默认值。在本节中，你将学习在数据类中设置默认值的规则。

在深入技术细节之前，我需要澄清一个关键概念。在自定义类中，在头部下方，我们列出类属性。在数据类中，dataclass 装饰器将这些属性转换为实例属性，这些属性被称为*字段**。我提到这些字段需要类型注解。为什么？从机制上讲，dataclass 装饰器利用类的*注解*来定位字段：

```
print(Bill.__annotations__)
# output: {'table_number': <class 'int'>, 'meal_amount': 
➥ <class 'float'>, 'served_by': <class 'str'>, 
➥ 'tip_amount': <class 'float'>}
```

如你所见，我们通过访问 __annotations__ 特殊属性来检索类的所有字段。相反，如果你没有注解某些属性，它们就不能成为 __annotations__ 属性的一部分，这阻止了 dataclass 装饰器定位这些字段。因此，dataclass 装饰器无法正确构建数据类。图 9.2 总结了创建数据类的底层过程。

![CH09_F02_Cui](img/CH09_F02_Cui.png)

图 9.2 使用 dataclass 装饰器创建数据类的底层工作流程。dataclass 装饰器利用字段的类型注解来创建样板代码，包括 __init__ 和 __repr__。

在图 9.2 中，使用注解字段，dataclass 装饰器创建了相应的 __init__ 方法。当你为字段设置默认值时，它们也成为 __init__ 方法的一部分。为字段设置默认值涉及到使用第六章中描述的语法：你指定默认值在类型注解之后，如下列所示。

列表 9.4 为字段设置默认值

```
@dataclass
class Bill:
    table_number: int
    meal_amount: float
    served_by: str
    tip_amount: float = 0
```

因为你在 tip_amount 字段中指定了默认值，当你创建 Bill 类的实例对象时，你可以省略这个字段，它将被默认值填充：

```
bill1 = Bill(5, 60.5, "John")

print(bill1)
# output: Bill(table_number=5, meal_amount=60.5, 
➥ served_by='John', tip_amount=0)
```

在第 6.1 节中，我讨论了为函数设置默认参数时，强调带有默认值的参数不能在无默认值的参数之前。同样的规则也适用于数据类。当你设置一个带有默认值且在无默认值字段之前的字段时，你会遇到 TypeError。如果你使用 PyCharm 等集成开发环境（IDE），当你这样做时，会显示警告（图 9.3）。

![CH09_F03_Cui](img/CH09_F03_Cui.png)

图 9.3 在数据类定义中将带有默认值的字段放置在无默认值字段之前时的警告

### 9.2.3 使数据类不可变

与不可变的命名元组相比，数据类的字段可以针对每个实例进行修改；因此，数据类是可变的。然而，根据具体的使用情况，数据的可变性可能不是所希望的。在本节中，你将学习如何使数据类不可变。

数据类装饰器不仅可以单独使用，不带任何参数，形式为@dataclass，还可以接受额外的参数以提供自定义的装饰行为。一些值得注意的参数包括 init 和 repr，它们默认设置为 True，这意味着我们要求数据类装饰器实现 __init__ 和 __repr__。在其他参数中，有一个与可变性相关：frozen。当你想让你的数据类不可变时，你应该将 frozen 设置为 True。以下代码片段显示了用法：

```
@dataclass(frozen=True)
class ImmutableBill:
    meal_amount: float
    served_by: str

immutable_bill = ImmutableBill(50, "John")
immutable_bill.served_by = "David"

# ERROR: dataclasses.FrozenInstanceError: cannot assign 
➥ to field 'served_by'
```

如你所见，对于数据类 ImmutableBill，实例创建后，我们不能再更新其字段。这种不可变性可以保护你免受意外数据更改——这是你可以从定义为不可变的命名元组中获得的特性。

可维护性 如果你不希望你的数据类更改其数据，考虑将它们的字段冻结以防止意外更改。

### 9.2.4 创建现有数据类的子类

在本质上，数据类与其他常规自定义类具有相同的可扩展性。如 8.5 节所述，我们可以创建一个类层次结构。在数据类的术语中，我们也可以创建一个子类。但数据类装饰器的几个方面使得数据类的子类化与常规类的子类化（未使用数据类装饰器定义）不同，如本节所述。

继承超类的字段

我们知道在数据类中，其属性成为数据字段。当你创建现有数据类的子类时，超类的所有字段自动成为子类字段的一部分：

```
@dataclass
class BaseBill:
    meal_amount: float

@dataclass
class TippedBill(BaseBill):
    tip_amount: float
```

问题：你能尝试对冻结的数据类进行子类化吗？

如此例所示，我们创建了 TippedBill 类作为 BaseBill 的子类。这两个类都应该使用数据类装饰器来使它们成为数据类。子类 TippedBill 的构造函数包括超类的字段和它自己的字段：

```
tipped_bill = TippedBill(60, 10)

print(tipped_bill)
# output: TippedBill(meal_amount=60, tip_amount=10)
```

当你创建子类的实例时，请记住，超类的字段先于子类的字段，顺序很重要！

避免为超类使用默认值

我们已经看到，数据类的子类使用其超类和自己的所有字段，遵循超类 -> 子类的顺序。然而，在 9.2.2 节中，你了解到具有默认值的字段必须放在没有默认值的字段之后。这一要求有一个重要的含义：如果超类有具有默认值的字段，你必须为每个子类的字段指定默认值。否则，你的代码将无法工作，如下例所示：

```
@dataclass
class BaseBill:
    meal_amount: float = 50

@dataclass
class TippedBill(BaseBill):
    tip_amount: float

# ERROR: TypeError: non-default argument 'tip_amount' 
➥ follows default argument
```

因此，在大多数情况下，你可能想避免为超类设置默认值，这样你将会有更多的灵活性来实现你的子类。如果你为超类设置了默认值，你也必须为子类指定默认值：

```
@dataclass
class BaseBill:
    meal_amount: float = 50

@dataclass
class TippedBill(BaseBill):
    tip_amount: float = 0
```

### 9.2.5 讨论

使用 dataclass 装饰器，你可以轻松地将普通类转换为数据类，这有助于消除你否则必须编写的许多样板代码。与轻量级的数据模型命名元组相比，我们使用数据类，因为它们是可变的数据模型，并且因为它们通过定义自定义功能支持可扩展性，就像常规自定义类一样。如果需要，我们可以冻结属性以防止不希望的数据更改——这是命名元组也具有的优势。

### 9.2.6 挑战

布拉德利在一家网站公司的分析团队工作。他在项目中使用数据类。他知道当他为一个函数中的可变参数设置默认值时（第 6.1 节），惯例是使用 None 作为默认值。但他不确定对于如列表这样的可变数据类字段，他应该使用什么值。你能想出他应该设置什么默认值吗？

提示：dataclass 模块有一个名为 field 的函数，该函数旨在为可变字段设置默认值。

## 9.3 如何准备和处理 JSON 数据？

当你的应用程序与外部实体（如其他网站）交互时，应该有一个数据交换机制。你可能需要从另一个服务器下载数据，例如，通常以 API 的形式。JavaScript 对象表示法（JSON）是不同系统之间数据交换中最受欢迎的格式之一。假设我们的任务管理应用程序使用一个 API 从服务器获取以下 JSON 数据，它类似于 Python 中的字典对象：

```
{
  "title": "Laundry",
  "desc": "Wash clothes",
  "urgency": 3
}
```

对于另一个 API，我们可能得到以下数据，它类似于 Python 中的由两个字典对象组成的列表对象。请注意，我已经通过使用适当的缩进来格式化字符串，使其更容易阅读：

```
[
  {
    "title": "Laundry",
    "desc": "Wash clothes",
    "urgency": 3
  },
  {
    "title": "Homework",
    "desc": "Physics + Math",
    "urgency": 5
  }
]
```

当你以字符串形式接收这些数据时，为了进一步操作数据，你希望将其转换为适当的类（第八章讨论）。更普遍地说，JSON 的出色可读性和其类似对象的架构使其成为任何你可能会工作的应用程序中的通用数据格式。在本节中，你将了解在 Python 中处理 JSON 数据的基本技术。

### 9.3.1 理解 JSON 的数据结构

在你学习处理 JSON 数据之前，你需要了解 JSON 数据的结构及其与 Python 数据类型的关系。本节致力于介绍 JSON 数据。如果你对这个主题很熟悉，请随时跳到下一节。

JSON 数据以键值对的形式组织在成对的花括号中，例如 {"title": "Laundry", "desc": "Wash clothes", "urgency": 3}。JSON 对象要求它们的键只能是字符串，这一要求允许不同系统之间的标准通信。显示的值包括字符串和整数，但 JSON 支持其他数据类型，包括布尔值、数组（类似于 Python 中的列表）和对象，如表 9.1 所总结。

表 9.1 JSON 数据类型

| 数据类型 | 数据内容 |
| --- | --- |
| String | 双引号包围的字符串字面量 |
| Number | 数字字面量，包括整数和小数 |
| Boolean | 布尔值，true 或 false（全部小写） |
| Array | 包围在方括号中的支持数据类型列表 |
| Object | 花括号包围的键值对 |
| Null | 表示任何有效数据类型空值的特殊值（null） |

我们知道我们可以使用单引号或双引号来表示 Python 字符串。但是 JSON 字符串必须仅用双引号包围。单引号的不当使用会创建无效的 JSON 数据，这些数据无法被常见的 JSON 解析器处理。

注意：在 JSON 中，只能使用双引号来包围字符串。

重要的是要知道 JSON 支持嵌套数据结构。一个 JSON 对象可以包含另一个 JSON 对象，例如。数组可以是任何支持的数据类型的列表，包括对象。以下是一些示例：

```
embedded object:    {"one": {"one": 1}, "two": {"two": 2}}
array of strings:   ["one", "two", "three"]
```

JSON 中混合不同数据类型的灵活性使我们能够以键值对的形式构建具有清晰结构信息复杂的数据。

### 9.3.2 在 JSON 和 Python 之间映射数据类型

当你使用 Python 开发应用程序，并且你的应用程序通过 JSON 与其他系统交互时，你必须知道如何在不同数据类型之间进行转换。从高层次来看，转换涉及不同的 JSON 数据类型如何映射到相应的 Python 数据类型。

由于 JSON 和 Python 都用于通用目的，因此 JSON 数据类型有对应的原生 Python 数据结构也就不足为奇了。图 9.4 展示了这些转换。大多数转换都很直接。但是 Python 没有与 JSON 对象中的数字相对应的原生数据类型，这些数字不区分整数和浮点数，统称为数字。相比之下，当 JSON 中的数字是整数或实数时，Python 使用 int 和 float 来表示。

![CH09_F04_Cui](img/CH09_F04_Cui.png)

图 9.4 JSON 和 Python 之间的数据转换以及支持示例。请注意，由于这两种语言使用不同的术语，这些类型在 JSON 和 Python 中的名称不同，例如 String 与 str。

### 9.3.3 反序列化 JSON 字符串

当我们将 JSON 数据读取到其他编程语言的数据结构中，如 Python，我们进行 *解码* 或 *反序列化* JSON 数据。阅读和解码过程的更正式术语是 *反序列化*。在本节中，你将学习如何将 JSON 数据读取到 Python 中。

我提到，网络服务通常使用 JSON 对象作为 API 响应，并且这些响应以文本形式表示，以促进系统间数据交换。考虑以下以 Python 字符串对象表示的响应：

```
tasks_json = """
[
  {
    "title": "Laundry",
    "desc": "Wash clothes",
    "urgency": 3
  },
  {
    "title": "Homework",
    "desc": "Physics + Math",
    "urgency": 5
  }
]
"""   ❶
```

❶ 使用三引号表示多行字符串

标准 Python 库包含 json 模块，该模块专门用于反序列化 JSON 数据。为了读取这个 JSON 字符串，我们使用 loads 方法。如下面的代码片段所示，我们获得一个由两个格式良好的字典对象组成的列表对象，这些对象代表最初保存在 JSON 数组中的两个 JSON 对象：

```
import json

tasks_read = json.loads(tasks_json)

print(tasks_read)
# output: [{'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3},
➥ {'title': 'Homework', 'desc': 'Physics + Math', 'urgency': 5}]
```

如果数据以字典的形式存在，我们无法利用第九章中讨论的 Task 类中定义的功能。因此，我们需要将这些字典对象转换为 Task 类的实例。这种转换突出了类方法的完美用例，如下面的列表所示。

列表 9.5 将字典对象转换为自定义类的实例

```
from dataclasses import dataclass

@dataclass
class Task:
    title: str
    desc: str
    urgency: int

@classmethod
def task_from_dict(cls, task_dict):
    return cls(**task_dict)

tasks = [Task.task_from_dict(x) for x in tasks_read]

print(tasks)
# output: [Task(title='Laundry', desc='Wash clothes', urgency=3),
➥ Task(title='Homework', desc='Physics + Math', urgency=5)]
```

在列表 9.5 中，我们成功地将字典对象列表转换为 Task 实例对象列表，正如我们计划的那样。值得注意的是，我们使用了迄今为止学到的几种技术。正如第一章（第 1.4 节）中提到的，我们在过程中尝试综合各种技术。以下是关键要点：

+   我们在 Task 类上使用 dataclass 装饰器（第 9.2 节），这样我们就不必实现 __init__ 和 __repr__ 的样板代码。

+   类方法（第 8.2.3 节）task_from_dict 中的 cls 参数指的是 Task 类。

+   我们知道**kwargs**指的是可变数量的关键字参数（第 6.4 节），并且被打包为一个字典对象。相反，为了访问键值对，**运算符**将字典对象转换为关键字参数，构造函数使用这些参数来创建 Task 类的新实例。

我们已经看到了如何将 JSON 数组转换为 Python 中的列表对象。loads 方法非常灵活。该方法不仅可以将 JSON 数组转换为列表，还可以解析除对象以外的任何 JSON 数据类型。以下是一些示例：

```
json.loads("2.2")
# output: 2.2

json.loads('"A string"')
# output: 'A string'

json.loads('false')           ❶
# output: False

json.loads('null') is None    ❷
# output: True
```

❶ 布尔值

❷ JSON null 转换为 Python None

这些字符串代表 JSON 数据，包括浮点数、字符串、布尔值和 Null，并且它们都通过 loads 方法进行转换，无需任何定制。所有的转换都是自动完成的，这突出了 Python 作为通用语言的力量。

### 9.3.4 将 Python 数据序列化为 JSON 格式

当你处理来自外部实体的 JSON 数据时，你正在构建一个传入通信路由。同时，你可能需要构建一个传出路由，以便你的应用程序可以向外部世界发送适用的信息。

如图 9.5 所示，反序列化 JSON 数据的相反过程是从其他数据创建 JSON 数据，这个过程称为*序列化*。因此，当我们把 Python 数据转换为 JSON 数据时，我们序列化 Python 对象为 JSON 数据。本节讨论 JSON 序列化。

![CH09_F05_Cui](img/CH09_F05_Cui.png)

图 9.5 JSON 与 Python 之间的数据转换。当你将 JSON 转换为 Python 时，这个过程是*反序列化*；当你将 Python 转换为 JSON 时，这个过程是*序列化*。

与 loads 方法一样，json 模块有 dumps 方法来处理 JSON 数据序列化。对于基本内置数据类型，转换是直接的：

```
builtin_data = ['text', False, {"0": None, 1: [1.0, 2.0]}]

builtin_json = repr(json.dumps(builtin_data))     ❶

print(builtin_json)
# output: '["text", false, {"0": null, "1": [1.0, 2.0]}]'
```

❶ 要显示字符串的引号，请使用 repr。

在这个例子中，请注意，dumps 方法创建了一个包含不同类型 JSON 数据的 JSON 数组。最重要的观察结果是，尽管原始列表对象使用的是原生 Python 数据结构，但生成的 JSON 字符串具有相应的 JSON 数据结构。注意以下转换：

+   单引号（'text'）包围的字符串现在使用双引号（"text"）。

+   Python 的 bool 对象 False 变为 false。

+   对象 None 变为 null。

+   因为只有字符串可以是 JSON 键，所以数字 1 自动转换为它的字符串对应物，"1"。

如果您尝试序列化自定义类（如 Task）的实例对象会发生什么？以下是结果：

```
json.dumps(tasks[0])

# ERROR: TypeError: Object of type Task is not JSON serializable
```

如您所见，我们无法序列化自定义类实例。主要原因是一个自定义类实例可能包含许多属性和其他元数据，如果没有适当的指令，Python 就不知道应该序列化哪些数据。因此，为了使自定义类可序列化，我们必须提供序列化指令。以下是一个可能的解决方案（请注意，存在其他解决方案）：

```
dumped_task = json.dumps(tasks[0], default=lambda x: x.__dict__)

print(dumped_task)
# output: {"title": "Laundry", "desc": "Wash clothes", "urgency": 3}
```

我们对 dumps 函数调用所做的最重要的更改是使用默认参数。此参数指示编码器（进行编码或序列化的底层对象）在无法序列化对象时应使用哪个对象（作为后备）。在这种情况下，因为我们知道编码器无法序列化 Task 类实例对象，所以我们指示编码器使用其字典表示形式。编码器知道如何转换内置的 dict 类。

在转换过程中，我们经常使用两个其他功能。首先，为了以更可读的格式创建 JSON 对象，我们可以设置 indent 参数以获得适当的缩进：

```
task_dict = {"title": "Laundry", "desc": "Wash clothes", "urgency": 3}

print(json.dumps(task_dict, indent=2))
# output the following lines:
{
  "title": "Laundry",
  "desc": "Wash clothes",
  "urgency": 3
}
```

每个级别都进行了适当的缩进，以指示 JSON 对象及其键值对的相对结构。

可读性 使用适当的缩进来提高 JSON 数据的可读性。可读性在创建 JSON 字符串时尤其相关。

另一个有用的功能是设置 sort_keys 参数。因为我们将其设置为 True，所以创建的 JSON 字符串的键按字母顺序排序，这使得我们更容易查找信息，尤其是对于多个项目。观察以下功能：

```
user_info = {"name": "John", "age": 35, "city": "San Francisco", 
➥ "home": "123 Main St.", "zip_code": 12345, "sex": "Male"}

print(json.dumps(user_info, indent=2, sort_keys=True))
# output the following lines:
{
  "age": 35,
  "city": "San Francisco",
  "home": "123 Main St.",
  "name": "John",
  "sex": "Male",
  "zip_code": 12345
}
```

### 9.3.5 讨论

JSON 可能是不同系统之间数据交换中最流行的数据格式。你应该知道如何使用原生 Python 对象来反序列化和序列化 JSON 数据。需要注意的是，Python 中自定义类的实例默认情况下不是 JSON 可序列化的，因此你应该指定自定义编码行为。除了处理 JSON 字符串外，json 模块还提供了 dump 和 load 方法来直接处理 JSON 文件。这些方法的调用签名几乎与 dumps 和 loads 的调用签名相同。

### 9.3.6 挑战

卢卡斯正在构建一个社交媒体网络应用作为他的暑期实习项目。在他的应用中，他使用命名元组作为数据模型。假设项目有以下命名元组类：

```
from collections import namedtuple

User = namedtuple("User", "first_name last_name age")
user = User("John", "Smith", "39")
```

如果他尝试序列化用户对象会发生什么？

提示：元组对象是 JSON 可序列化的，在序列化后成为 JSON 数组。

## 9.4 如何创建延迟属性以提高性能？

*延迟* *评估* 是一种通用的编程实现范式，它将评估操作推迟到需要执行时。通常，当操作昂贵，需要大量处理时间或内存时，延迟评估是首选的评估模式。例如，生成器（第 7.4 节）是延迟评估的应用，它延迟检索和产生下一个项。延迟评估也是自定义类中的一个相关主题。具体来说，你可以为实例对象定义延迟属性以节省时间或内存。在本节中，你将了解如何定义延迟属性。

### 9.4.1 确定使用场景

让我们先确定一个合适的使用场景。假设我们的任务管理应用是一个社交媒体应用，用户可以关注其他用户。一个功能是查看用户的关注者。在应用中，我们可以通过点击用户的缩略图进一步查看用户的详细配置文件。考虑以下列表中的实现。

列表 9.6 创建 User 类

```
class User:
    def __init__(self, username):
        self.username = username
        self.profile_data = self._get_profile_data()
        print(f"### User {username} created")

    def _get_profile_data(self):
        # get the data from the server and load it into memory
        print("*** Run the expensive operation")
        fetched_data = " Extensive data, including thumbnail, 
        ➥ followers, etc."
        return fetched_data

def get_followers(username):
    # get the followers from the server for the user
    usernames_fetched = ["John", "Aaron", "Zack"]
    followers = [User(username) for username in usernames_fetched]
    return followers
```

我们定义 User 类来管理用户相关数据，get_followers 函数用于获取用户的关注者。当我们调用这个函数时，我们观察到以下输出：

```
followers = get_followers("Ashley")
# output the following lines:
*** Run the expensive operation
### User John created
*** Run the expensive operation
### User Aaron created
*** Run the expensive operation
### User Zack created
```

如你所见，当我们获取用户的关注者时，我们为每个用户创建多个实例对象。这个过程需要昂贵的操作来获取配置文件数据，因为应用程序必须连接到远程服务器下载数据并将其加载到内存中。然而，配置文件数据并不需要，因为我们只需要显示关注者的用户名，除非用户点击关注者；然后关注者的配置文件数据才变得相关。预先为所有用户加载数据是一个不必要的操作，因此我们应该考虑使用延迟评估技术来避免繁重的操作。接下来的几节将探讨实现延迟属性的两个方法。

### 9.4.2 覆盖 __getattr_ 特殊方法以实现延迟属性

在自定义类中，我们可以覆盖除 `__str__` 和 `__repr__` 之外的特殊方法来定义自定义行为（第 8.3 节）。其中一种方法，`__getattr__`，与检索实例属性相关。在本节中，我们将看到如何通过覆盖 `__getattr__` 来实现懒属性。

对于自定义类，实例对象的属性保存在一个字典对象中，可以通过特殊属性 `__dict__` 访问。这个字典对象使用属性名作为键，属性值作为相应的值。当你使用点符号访问实例对象的属性时，如果字典对象包含该属性，它将返回该值。如果字典对象不包含该属性，特殊方法 `__getattr__` 将作为后备机制被调用，并尝试为请求的属性提供一个值。图 9.6 描述了与访问 `__dict__` 和 `__getattr__` 相关的解决实例属性顺序。

注意：属性解析顺序比图 9.6 所示的更复杂。实例的属性也可以使用类的属性作为后备，例如。图 9.6 是一个简化版本，适用于常见场景。

![CH09_F06_Cui](img/CH09_F06_Cui.png)

图 9.6 展示了解决实例对象属性顺序。Python 首先检查实例对象的字典对象是否包含该属性。如果字典对象不包含该属性，Python 会检查是否可以通过调用 `__getattr__` 特殊方法返回一个值。

现在我们已经了解了 `__dict__` 和 `__getattr__` 如何协同工作以提供实例对象的所需属性，我们准备查看覆盖 `__getattr__` 以实现懒属性的具体实现，如下所示。

列表 9.7 在类中覆盖 `__getattr__`

```
class User:
    def __init__(self, username):
        self.username = username
        print(f"### User {username} created")

    def __getattr__(self, item):
        print(f"__getattr__ called for {item}")
        if item == "profile_data":
            profile_data = self._get_profile_data()
            setattr(self, item, profile_data)
            return profile_data

    def _get_profile_data(self):
        # get the data from the server and load it into memory
        print("*** Run the expensive operation")
        fetched_data = "Extensive data, including thumbnail, 
        ➥ followers, etc."
        return fetched_data
```

与列表 9.6 相比，列表 9.7 有两个显著的变化：

+   *`__init__` 方法移除了设置 *profile_data* 属性**。这种移除是必要的，因为如果设置了，即使设置为 None，profile_data 属性及其值也会存储在对象的 `__dict__` 属性中。特殊方法 `__getattr__` 无法被调用，这违背了使用 `__getattr__` 实现懒属性的目的。

+   *在 *`__getattr__`* 方法中，我们指定当访问 *profile_data* 属性时，我们将运行昂贵的操作以获取用户的配置数据。重要的是要注意，我们还使用 `setattr` 设置了获取的数据；当再次访问 profile_data 属性时，它将立即可用。

这些更改后，我们期望以下行为：

+   *行动 1*—当创建用户时，没有配置文件数据，防止了前期进行昂贵的操作。

+   *行动 2*—当我们访问属性时，可以触发昂贵的操作以提供所需的属性。

+   *行动 3*——当我们第二次访问属性时，没有必要再次运行昂贵的操作。

让我们看看我们的预期是否得到满足：

```
followers = get_followers("Ashley")    ❶
# output the following lines:
### User John created
### User Aaron created
### User Zack created

follower0 = followers[0]
follower0.profile_data                 ❷
# output the following lines:
__getattr__ called for profile_data
*** Run the expensive operation
'Extensive data, including thumbnail, followers, etc.'

follower0.profile_data                 ❸
'Extensive data, including thumbnail, followers, etc.'
```

❶ 行动 1

❷ 行动 2

❸ 行动 3

对于行动 1，当我们获取一个用户的关注者时，创建的 User 实例对象只包含用户名，这节省了内存！对于行动 2，当我们第一次访问 profile_data 时，会运行昂贵的操作来获取数据。对于行动 3，当我们第二次访问 profile_data 时，我们获取数据而不触发昂贵的操作，这节省了时间！

### 9.4.3 将属性作为延迟属性实现

在 8.3 节中，你学习了如何使用属性装饰器创建只读属性，作为一种更精细的访问控制方法。因为属性装饰器允许我们“拦截”属性是如何被访问的，我们可以用它来实现本节中讨论的延迟属性功能。请注意，属性并不是严格意义上的属性，但在支持点符号方面，属性和属性是相似的。

到现在为止，你应该熟悉使用属性装饰器。你可以直接跳到下一个列表，看看如何创建涉及 @property 的延迟属性。

列表 9.8 创建延迟属性装饰器

```
class User:
    def __init__(self, username):
        self.username = username
        self._profile_data = None
        print(f"### User {username} created")

    @property
    def profile_data(self):
        if self._profile_data is None:
            print("_profile_data is None")
            self._profile_data = self._get_profile_data()
        else:
            print("_profile_data is set")
        return self._profile_data

    def _get_profile_data(self):
        # get the data from the server and load it into memory
        print("*** Run the expensive operation")
        fetched_data = "Extensive data, including thumbnail, 
        ➥ followers, etc."
        return fetched_data
```

与列表 9.6 相比，列表 9.8 有两个显著的变化：

+   在 **__init__** 方法中，我们将 _profile_data_ 属性设置为 None。_profile_ 数据是 profile_data 属性的内部管理对应物；将其设置为 None 相比于在实例化期间获取数据可以节省内存。

+   我们将 _profile_data_ 实现为一个属性。在这个方法中，我们检查 _profile_data_ 是否已设置，并且只有在 _profile_ 数据未设置时才运行昂贵的操作。如果已设置，我们返回该值。

如 9.4.2 节所述，我们期望从 9.8 列表中实现的 User 类中获取相同的三种行为：

```
followers = get_followers("Ashley")
# output the following lines:
### User John created
### User Aaron created
### User Zack created

follower0 = followers[0]
follower0.profile_data
# output the following lines:
_profile_data is None
*** Run the expensive operation
'Extensive data, including thumbnail, followers, etc.'

follower0.profile_data
# output the following lines:
_profile_data is set
'Extensive data, including thumbnail, followers, etc.'
```

与我们预期的行为一致，当用户被创建时，他们的配置文件数据不会被加载。相反，当请求用户的配置文件数据时，会执行昂贵的操作，这正是延迟评估的核心——直到必须执行时才进行评估，从而节省时间（不运行耗时操作）和内存（不使用任何内存来存储大量数据）。

### 9.4.4 讨论

你可以通过覆盖 __getattr__ 或实现一个属性为自定义类提供延迟评估的属性。我建议使用属性方法；它更直接，并且所有实现都是明确的。相比之下，覆盖 __getattr__ 需要了解 Python 实例对象的属性解析顺序是如何工作的。

### 9.4.5 挑战

Tim 正在更新他公司发布的 Python 包。包中的一个 API 访问对象的属性，例如 user.initials。随着最近的更新，他需要对这个属性有更精细的控制。他如何创建一个属性来维护 API？

提示：属性和属性都支持点符号。你可以在更新的代码库中将先前定义的属性转换为属性。

## 9.5 我该如何定义具有不同关注点的类？

随着你项目的开发，你会发现你必须处理更多的数据。假设你从一个类开始来管理数据。为了适应不断增长的数据量，如果你的类坚持使用单一类，它可能会变得笨拙。这个问题的潜在原因之一是类可能具有混合的关注点；一个类模型了不同类型的数据，这可能会使你的项目难以维护。

想象一下图 9.7 中显示的两个场景。在第一个场景中，一个大框（你的类）包含两种类型的对象（数据）。在第二个场景中，你有两个较小的框（两个独立的类），每个框只包含一种类型的对象。你可以判断哪种场景更适合管理对象。

![CH09_F07_Cui](img/CH09_F07_Cui.png)

图 9.7 当对象由其自身类型在单独的框中处理，而不是存储混合对象的较大框时，组织得更好

在本节中，我将向你展示如何定义具有不同关注点的类，这是重构项目的重要形式。这个主题对于提高项目的长期可维护性很重要，因为移动多个较轻的框比移动一个巨大的重框更容易。你会发现，当每个类专注于一个目的时，维护和更新数据模型是可管理的。

### 9.5.1 分析一个类

在理想的项目中，我们有一个经验丰富的领导者，可以为我们的项目设计完美的数据结构：我们的项目有多个小的类，每个类都针对特定的数据模型。然而，假设你被分配到更新和维护你公司的一个遗留项目。你会发现基本的数据模型是一个巨大的单一类，这使得这个项目几乎无法更新。在本节中，你将看到这种笨拙的类可能的样子以及如何分析它。

假设这个项目涉及一个学区使用的用于管理数据的程序。一个关键类是 Student，它存储所有与学生相关的数据。这个类的结构如下所示。请注意，为了简单起见，我只展示了 Student 类的一部分。

列表 9.9 具有混合目的的类

```
class Student:
    def __init__(self, first_name, last_name, student_id):
        self.first_name = first_name
        self.last_name = last_name
        self.student_id = student_id
        self.account_number = self.get_account_number()
        self.balance = self.get_balance()
        age, gender, race = self.get_demographics()
        self.age = age
        self.gender = gender
        self.race = race

    def get_account_number(self):
        # query database to locate the account number using student_id
        account_number = 123456
        return account_number

    def get_balance(self):
        # query database to get the balance for the account number
        balance = 100.00
        return balance

    def get_demographics(self):
        # query database to get the demographics using student_id
        birthday = "08/14/2010"
        age = self.calculated_age(birthday)
        gender = "Female"
        race = "Black"
        return age, gender, race

    @staticmethod
    def calculated_age(birthday):
        # get today's date and calculate the difference from birthday
        age = 12
        return age
```

在你对现有类进行任何操作之前，生成一个图表来检查其组件是个好主意。虽然你可以用不同的方式创建这样的图表，但关键是高层次的视图。为此，使用统一建模语言（UML）图（图 9.8）。

![CH09_F08_Cui](img/CH09_F08_Cui.png)

图 9.8 学生类的 UML 图（版本 0）。在图中，我们列出了类的所有属性和方法。

概念 UML 是可视化系统设计的一种标准方式，显示了系统的组件及其连接。

在 UML 图的版本 0 中，你不会做出判断，只是列出 Student 类的结构组件。为了帮助查看数据，你列出方法的名称而不包含任何实现细节。在获得类的结构信息后，下一步是检查其功能组件（图 9.9）。

![CH09_F09_Cui](img/CH09_F09_Cui.png)

图 9.9 Student 类的 UML 图（版本 1）。在这个图中，我们根据功能将方法分组。

在 UML 图（版本 1）中，共同实现相同功能的方法被分组在一起。这里，我们有两个功能组件：一个处理学生的午餐账户，另一个处理学生的人口统计信息。此外，每个功能组件都有相关的属性。

### 9.5.2 创建额外的类以隔离关注点

图 9.9 展示了 Student 类的一部分。在实际项目中，这个类可能包含许多其他功能，例如午餐账户和人口统计信息可能包括其他方法。例如，管理午餐账户的功能可能有许多额外的操作，如挂失卡片和合并多个账户。实现这些操作会使 Student 类变得复杂。正如本节所讨论的，我们应该创建具有单独关注点的额外类。

当我们分析 Student 类时，我们识别出两个主要的功能组件：午餐账户和人口统计信息，它们代表了与 Student 类不同的关注点。因此，这两个功能组件可以形成它们自己的类。在我们编写任何代码之前，我们可以继续完善我们的 UML 图（图 9.10），其更新版本反映了我们应用程序的额外结构组件。

![CH09_F10_Cui](img/CH09_F10_Cui.png)

图 9.10 将处理 Account 和 Demographics 的功能隔离成单独的类（UML 图版本 2）。请注意，我列出了每个类可能存在的其他属性和方法。

更新的 UML 图展示了两个额外的类：Account 和 Demographics。Account 类具有管理学生午餐账户的属性和方法，而 Demographics 类具有处理学生人口统计信息的属性和方法。

### 9.5.3 连接相关类

当我们创建 Account 和 Demographics 类时，这个过程是单向的；我们从现有的 Student 类中提取信息。这两个类仍然是独立的，并且还没有与 Student 类协同工作。在本节中，我们将连接它们，以便它们以整洁的方式协同工作。

使用属性连接数据

你可能已经注意到，Account 和 Demographics 类都有 student_id 属性。由于学生识别号码的唯一性，可以通过唯一的 student_id 连接特定学生的所有数据。为了在 Student 和 Account/Demographics 之间建立双向交通，Student 类的实例对象应该能够通过 student_id 访问账户和人口统计信息。接下来的列表展示了如何连接实例对象。

列表 9.10 分离类以具有不同的关注点

```
class Account:
    def __init__(self, student_id):
        # query the database to get additional information using student_id
        self.account_number = 123456
        self.balance = 100

class Demographics:
    def __init__(self, student_id):
        # query the database to get additional information using student_id
        self.age = 12
        self.gender = "Female"
        self.race = "Black"

class Student:
    def __init__(self, first_name, last_name, student_id):
        self.first_name = first_name
        self.last_name = last_name
        self.student_id = student_id
        self.account = Account(self.student_id)
        self.demographics = Demographics(self.student_id)
```

在列表 9.10 中，我们定义了 Account 和 Demographics 类，仅实现了初始化方法。值得注意的是，我们通过添加两个属性：account 和 demographics，分别对应 Account 和 Demographics 类的实例对象，来更新 Student 类的初始化方法。这样做，我们连接了这三个类。现在我们可以检查 Student 类实例的属性：

```
student = Student("John", "Smith", "987654")
print(student.account.__dict__)
# output: {'account_number': 123456, 'balance': 100}

print(student.demographics.__dict__)
# output: {'age': 12, 'gender': 'Female', 'race': 'Black'}
```

如您所见，实例 student 具有正确的账户和人口统计信息，因为它具有 Account 和 Demographics 的实例作为其属性。请注意，我们可以将 student_id 作为 Account 和 Demographics 类实例对象的属性保存。然而，我们不必这样做，因为 Student 的实例对象具有账户和人口统计属性；连接已经建立。

连接方法

在这三个类之间连接数据是直接的。有趣的部分是连接方法。

创建额外类别的目的不仅仅是让它们持有特定的属性。更重要的是使用这些类来提供专门的函数。具体来说，我们的计划是将所有账户管理的实现移动到 Account 类，将所有人口统计的实现移动到 Demographics 类。下面的列表展示了 Account 和 Demographics 类的更新版本。

列表 9.11 更新的 Account 和 Demographics 类

```
class Account:
    def __init__(self, student_id):
        self.student_id = student_id
        # query the database to get additional information using student_id
        self.account_number = self.get_account_number_from_db()
        self.balance = self.get_balance_from_db()

    def get_account_number_from_db(self):
        # query database to locate the account number using student_id
        account_number = 123456
        return account_number

    def get_balance_from_db(self):
        # query database to get the balance for the account number
        balance = 100.00
        return balance

class Demographics:
    def __init__(self, student_id):
        self.student_id = student_id
        # query the database to get additional information
        age, gender, race = self.get_demographics_from_db()
        self.age = age
        self.gender = gender
        self.race = race

    def get_demographics_from_db(self):
        # query database to get the demographics using student_id
        birthday = "08/14/2010"
        age = self.calculated_age(birthday)
        gender = "Female"
        race = "Black"
        return age, gender, race

    @staticmethod
    def calculated_age(birthday):
        # get today's date and calculate the difference from birthday
        age = 12
        return age
```

问题：如果数据库操作成本高昂，例如在云端托管数据库，它们可以实施为延迟属性。你能回忆起如何做吗？请参阅第 9.4 节。

在我们的应用程序中，每当我们要显示学生的账户信息时，我们可以直接利用 Account 类。我们可以通过运行以下代码来显示学生的余额：

```
balance_output = f"Balance: {student.account.balance}"

print(balance_output)
# output: Balance: 100.0
```

以类似的方式，我们可以通过运行以下代码来展示学生的人口统计信息：

```
demo = student.demographics

demo_output = f"Age: {demo.age}; Gender: {demo.gender}; Race: {demo.race}"

print(demo_output)
# output: Age: 12; Gender: Female; Race: Black
```

注意，一些用户可能更喜欢使用来自较少类的函数，因此他们可能会在 Student 类中创建一些方法：

```
class Student:
    def __init__(self, first_name, last_name, student_id):
        self.first_name = first_name
        self.last_name = last_name
        self.student_id = student_id
        self.account = Account(self.student_id)
        self.demographics = Demographics(self.student_id)

    def get_account_balance(self):
        return self.account.balance

    def get_demographics(self):
        demo = self.demographics
        return demo.age, demo.gender, demo.race
```

我们可以通过调用 Student 实例上的 `get_account_balance` 和 `get_demographics` 方法来获取账户余额和人口统计信息。然而，我不推荐这种模式。它使得 Student 和 Account/Demographics 类之间的联系过于紧密——这是一个被称为 *紧密耦合* 的问题。当你更新 Account 类时，你可能也必须更新 Student 类，因为它的功能（获取账户余额）依赖于 Account。

可维护性：不要在相关类之间引入紧密耦合。为了最佳的可维护性，类应该处于松散耦合状态。

### 9.5.4 讨论

在开始你的项目之前，使用 UML 图来规划数据管理所需的基本类是一个好习惯。然而，不要期望这项工作是一次性的。随着项目的进展，你可能会意识到某些类变得越来越复杂。在整个项目开发过程中不时地思考你的数据模型是一个很好的习惯。单一的目标是使类保持瘦小和松散连接——也就是说，相关的类可以一起工作，但不要过度依赖彼此，这样在紧密耦合的设计中重构会变得困难。

### 9.5.5 挑战

在本节代码片段中，我故意将类中的所有方法都设置为公开。然而，如第 8.3 节所述，将用户不需要访问的方法设置为非公开是一个最佳实践。作为一个挑战，你能将列表 9.11 中的适用方法设置为非公开吗？

提示：如果你想定义一个非公开方法，请使用下划线作为方法名的前缀。

## 摘要

+   当你需要将相关概念分组时，可以通过继承 Enum 类来创建枚举类。

+   枚举类使得遍历可能值和成员检查变得方便。

+   使用 dataclass 装饰器创建类以避免样板代码，例如实现 `__init__` 和 `__repr__`。当你使用这个装饰器时，请记住使用类型注解来创建适用的字段。

+   JSON 数据是不同系统间通用的数据交换格式。我们可以使用 json 模块将 JSON 转换为原生 Python 数据结构（JSON 反序列化）以及相反的过程（JSON 序列化）。

+   自定义类的实例通常不是 JSON 序列化的。你应该为类的 JSON 序列化提供特定的编码指令。

+   你可以使用 `__getattr__` 来实现延迟属性，但必须理解 `__getattr__` 是当属性不包含在对象的 `__dict__` 属性中时的一个后备机制。

+   实现属性允许你更精细地控制特定的属性。在延迟属性的情况下，你可以将 None 设置为内部管理的对应属性。当请求属性时，你可以设置对应属性。

+   课堂应该保持单一目的。当你的类在范围上增长，你意识到它具有多种目的时，你应该重构你的类以创建不同的类，每个类都针对特定的需求。

+   使用 UML 图来分析类的结构，这让你能够从高层次上清晰地理解类。
