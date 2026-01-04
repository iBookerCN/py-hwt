# 8 定义用户友好的类

本章涵盖了

+   定义初始化方法

+   创建实例、静态和类方法

+   将封装应用于类

+   创建适当的字符串表示

+   定义超类和子类

任何应用程序的核心是数据。尽管内置数据类型对于管理数据很有用，但你可能会发现它们有限，因为它们只具有设计用来处理最通用功能（包括命名元组（第 3.3 节））的属性和方法。你可能已经注意到，你没有有用的方法来操作带有命名元组的任务。但是，任务管理应用程序（就像所有通用应用程序一样）解决特定的业务需求，这需要能够处理这些需求的数据模型。因此，自定义类是你应用程序中不可或缺的元素。通过为类定义适当的属性，你可以更好地捕捉到应用程序中所需的数据。通过定义适当的方法，你可以更好地处理应用程序中的数据。

在本章中，我专注于如何为你的类定义属性和不同种类的的方法，主要使用任务管理应用程序中的 Task 类作为讨论相关主题的一部分。定义一个好的自定义类的目标是使其用户友好——不仅在其属性和方法方面（应该提供什么）方面健壮，而且在实现其功能时的可维护性方面（如何组织）。

## 8.1 我该如何定义一个类的初始化方法？

当我们使用内置类，如 list 和 dict 时，我们可以使用它们的构造函数来创建这些类的实例对象（或实例）。创建实例的过程被称为*实例化**：你创建了实例对象。在底层，创建实例对象涉及调用 __init__ 方法，如下一列表所示。

列表 8.1 创建一个没有有意义初始化的 Task 类

```
class Task:
    def __init__(self):
        print("Creating an instance of Task class")

task = Task()
# output: Creating an instance of Task class
```

正如你所见，我们调用构造函数 Task()来创建一个实例，这会触发调用 __init__ 方法。如果你想知道这个方法（init）的名字意味着什么，它代表的是*初始化**，*为实例对象设置初始状态。因此，这个方法是在自定义类中几乎总是定义的最基本的方法。在本节中，你将学习定义初始化方法：__init__ 的最佳实践。

### 8.1.1 揭秘 self：__init__ 中的第一个参数

在列表 8.1 中，尽管我们没有为 __init__ 方法提供任何实现，但该方法仍然有一个参数：self。更广泛地说，如果你曾经阅读过别人的代码，你应该看到他们的 __init__ 方法也使用 self 作为其第一个参数。如果你想知道 self 是什么，本节通过回答四个问题来揭开它的神秘面纱：

+   self 代表什么？

+   为什么我们不需要为 self 传递参数？

+   Self 是一个关键字吗？

+   我们是否必须使用 self 作为参数名？

Self：实例对象

第一个问题是什么 self 代表。当你在一个类中定义方法时，大多数情况下，这些方法是为了操作实例对象，例如`__init__`，它为新实例对象设置初始属性。因此，我们需要一种方便的方式来引用实例对象。如果你恰好了解其他面向对象编程（OOP）语言，你知道这些语言可能使用 this、that、self 或 it 来引用实例对象。Python 在方法定义中使用 self 来引用实例对象。为了证明 self 指向新创建的实例对象，我们可以使用内置的 id 函数，它唯一地标识内存中的对象，如下所示：

```
class Task:
    def __init__(self):
        print(f"Memory address (self): {id(self)}")

task = Task()
# output: Memory address (self): 140702458470768

task_address = f"Memory address (task): {id(task)}"
print(task_address)
# output: Memory address (task): 140702458470768     ❶
```

❶ 在您的计算机上可能会得到不同的值，并且每次运行都可能得到新的值。

打印输出显示自我和任务的内存地址是相同的，这意味着它们是同一个对象——新创建的 Task 类实例对象。

提示：id 函数检查对象的内存地址。因为每个对象都有一个唯一的内存地址，当对象具有相同的内存地址时，它们就是同一个对象。

隐式设置 self

当我们通过调用构造函数`Task()`创建实例对象时，我们不使用任何参数。但是底层的`__init__`方法确实需要一个参数：self。你如何解释这种明显的冲突？原因是 self 参数被 Python 隐式设置。正如你将看到的，Python 通过调用`__new__`创建实例对象，并将其作为 self 参数传递给`__init__`。为了理解 self 参数的隐式设置，观察以下代码片段：

```
class Task:
    def __init__(self):
        print(f"__init__ gets called, creating object at {id(self)}")

    def __new__(cls):
        new_task = object.__new__(cls)
        print(f"__new__ gets called, creating object at {id(new_task)}")
        return new_task

task = Task()
# output the following lines:
__new__ gets called, creating object at 140702458469952
__init__ gets called, creating object at 140702458469952
```

在此代码中，我们调用构造函数`Task()`。请注意，构造过程涉及底层连续自动调用两个特殊方法：`__new__`和`__init__`。`__new__`方法创建并返回（粗体）新的实例对象，而`__init__`方法不返回任何内容。这种返回值差异的原因是在调用`__new__`之后，你需要引用你刚刚创建的实例对象。因此，如果`__new__`方法不返回那个新实例对象，你就无法访问和使用它。相比之下，`__init__`方法接受 self 作为参数；它指向新的实例并在原地操作实例。

为了模拟实例构造是一个两步过程，它调用`__new__`和`__init__`，我们可以手动调用这两个方法。请注意，这种模拟是为了演示底层机制，在代码库中很少使用：

```
task = Task.__new__(Task)
# output: __new__ gets called, creating object at 140702458476192

Task.__init__(task)
# output: __init__ gets called, creating object at 140702458476192
```

首先，我们使用`__new__`方法创建实例对象：task。然后我们可以在`__init__`方法中将 task 设置为 self 参数。正如你可以从内存地址中看出的，我们正在操作同一个实例对象。图 8.1 总结了这个过程。

![CH08_F01_Cui](img/CH08_F01_Cui.png)

图 8.1 后台详细的实例化过程。当你通过调用构造函数创建实例对象时，实例对象首先通过 `__new__` 方法创建。当它被创建时，它被发送到 `__init__` 方法以完成初始化，在那里设置实例的属性。

由于构造函数调用与两步实例化的等价性，你可以认为直接使用构造函数是两步过程的语法糖。此外，使用构造函数进行实例化更简洁、更易读。

`self` 不是一个关键字

在 Python 中，我们使用 `def` 来表示我们正在创建一个函数，使用 `for` 来表示我们正在运行一个循环。`def` 和 `for` 是 Python 中的关键字，意味着它们被语言保留用于特殊操作。由于我们在 Python 中使用 `self` 来引用实例，这看起来像是一个特殊操作，这可能会让一些人认为 `self` 是一个关键字。然而，正如你将看到的，`self` 并不是一个关键字。关键字的一个规则是，你不能将关键字用作变量名，如下面的例子所示：

```
def = 5
# ERROR: SyntaxError: invalid syntax

class = 7
# ERROR: SyntaxError: invalid syntax

self = 9
# Works!
```

我们不能给 `def` 或 `class` 赋值，但我们可以给 `self` 赋值，这清楚地表明 `self` 与其他关键字有本质的不同。实际上，检查一个词是否是保留关键字的一个更正式的方法是利用关键字模块，它提供了一个方便的 `iskeyword` 函数：

```
import keyword

words_to_check = ["def", "class", "self", "lambda"]
for word in words_to_check:
    print(f"Is {word:⁸} a keyword? {keyword.iskeyword(word)}")

# output the following lines:
Is   def    a keyword? True
Is  class   a keyword? True
Is   self   a keyword? False
Is  lambda  a keyword? True
```

如前述代码片段所示，`def`、`class` 和 `lambda` 被识别为关键字，而 `self` 则不是关键字。

知识点 你可以通过在关键字模块中调用 `kwlist` 函数来获取整个关键字列表。

倾向于使用 `self` 作为参数名

我们知道 `self` 在 `__init__` 中指的是实例对象，并且它不是一个关键字。我们可能已经看到 `__init__` 中的第一个参数总是 `self`；因此，我们可能认为它必须命名为 `self`。然而，我们没有义务将 `self` 作为参数名。我们可以使用任何合法的变量名（但不能是关键字）。下面的代码片段显示了在 `__init__` 中使用此变量名而不是 `self` 的用法：

```
class Task:
    def __init__(this):
        print("An instance is created with this instead of self.")

task = Task()
# output: An instance is created with this instead of self.
```

如你所见，当我们使用这种方式时，我们仍然可以无任何问题地创建 Task 类的实例对象。从语法角度来看，我们没有义务在 `__init__` 中使用 `self`。但我们应该使用 `self`；在 `__init__` 中使用 `self` 是一种约定，每个 Python 程序员都应该遵守这个约定。

可读性 遵循常见的约定，例如在 `__init__` 中使用 `self`。当你遵循约定时，其他人阅读你的代码会更容易，因为他们确切地知道你的意思。

### 8.1.2 在 `__init__` 中设置合适的参数

在我展示的例子中，我没有在 `__init__` 方法中包含除 `self` 之外的任何参数。本节展示了我们应该考虑在 `__init__` 方法中使用哪些参数。

__init__ 方法旨在完成新实例对象的初始化过程，特别是将基本属性设置到实例中。第 3.3 节中关于命名元组的讨论提到，Task 类应该为每个任务处理三个属性：标题、描述和紧急程度。以下代码片段显示了使用命名元组创建的数据模型：

```
from collections import namedtuple

Task = namedtuple("Task", "title desc urgency")

task = Task("Laundry", "Wash clothes", 3)

print(task)
# output: Task(title='Laundry', desc='Wash clothes', urgency=3)
```

正如你所看到的，使用基于命名元组的模型，我们通过指定所有三个属性来创建实例对象。因此，当我们创建一个除了命名元组之外的定制类时，我们应该有相同的机制，允许用户设置这些属性，将必要的参数添加到 __init__ 方法中：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
```

通过接受参数，__init__ 可以执行额外的初始化过程：从参数中为实例设置初始属性。需要注意的是，这些参数应该与实例对象的属性相关。在 __init__ 方法的主体中，我们使用参数设置实例的属性。使用这个更新的 __init__ 方法，我们可以通过提供参数来创建实例对象：

```
task = Task("Laundry", "Wash clothes", 3)
```

当实例被创建时，它已经设置了所有需要的属性。要检查新实例的属性，你可以检查实例的特殊属性 __dict__。正如你所看到的，新实例 task 具有这些属性，它们被存储为一个字典对象：

```
print(task.__dict__)
# output: {'title': 'Laundry', 'desc': 'Wash clothes', 'urgency': 3}
```

对于 Task 类，这个特定的例子适用于任务管理应用程序，但你的项目使用不同的定制类来满足你的数据建模需求。因此，问题是当你构建自己的定制类时，在 __init__ 方法中构建参数时你应该考虑哪些因素。一般来说，我建议以下经验法则：

+   *识别所需的参数.* 当你创建一个实例时，你希望新的实例具有所有已设置并准备使用的属性。因此，你需要识别出设置实例属性所需的参数。

+   *优先考虑关键字参数.* 你的自定义类可能需要十个初始属性，这些属性需要为新实例对象设置。然而，有些属性比其他属性更重要。你希望在较不重要的属性之前列出更重要的属性。

+   *使用关键字作为位置参数.* 这个要求更多的是一种风格约定，而不是规则。你希望用户能够将重要的参数设置为位置参数，因为在不指定关键字参数的情况下调用构造函数比使用关键字参数更简洁。

+   *限制位置参数的数量.* 这个点与前面的点相关。虽然我们更喜欢在 __init__ 方法中使用位置参数，但当位置参数太多时，读者可能不知道哪个是哪个。因此，作为一个经验法则，我建议不要使用超过四个位置参数。你可以将额外的参数设置为关键字参数（第 6.4.1 节）。

+   *设置适用的默认值。* 在本质上，__init__ 是一个函数。因此，为了使调用此函数更容易，你希望为大多数用户不费心更改的参数设置默认值。在十个初始属性中，大多数情况下可能七个是相同的；因此，你可以为这七个属性设置默认值。

### 8.1.3 在 __init__ 中指定所有属性

在第 8.1.2 节中，我们讨论了在 __init__ 方法中设置参数。通过这些参数，我们在 __init__ 方法的主体中为实例对象设置相应的属性。实例对象可以拥有的属性比从 __init__ 的参数创建的属性更多。尽管你可以在类的任何地方设置实例的属性，但最佳实践是在 __init__ 方法的主体中指定实例对象的全部属性。本节讨论了这种实践。

首先，考虑下一个列表，其中实例的属性在多个地方初始化。请注意，我不推荐这种模式，因为它不清楚实例可以有哪些属性。

列表 8.2 在 __init__ 之外设置属性

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    def complete(self):
        self.status = "completed"

    def add_tag(self, tag):
        if not self.tags:
            self.tags = []
        self.tags.append(tag)
```

查看以 self 为第一个参数的方法被称为 *实例方法*，这些方法旨在由类的实例对象调用。我们将在第 8.2 节中讨论它们。

在列表 8.2 中，除了标题、描述和紧急程度属性外，我们在 complete 和 add_tag 方法中分别设置了状态和标签属性。你不希望在整个类中（除了在 __init__ 方法内部）初始化实例属性的模式，原因有两个：

+   当你尝试访问这些属性时，除非你已经调用了这些两个方法来相应地设置这些属性，否则你会遇到 AttributeError。换句话说，如果你在未调用相关方法的情况下意外地访问这些属性，你的应用程序将会崩溃：

    ```
    task = Task("Laundry", "Wash clothes", 3)
    print(task.status)

    # ERROR: AttributeError: 'Task' object has no attribute 'status'

    task.complete()
    print(task.status)
    # output: completed
    ```

+   用户很难知道类的一个实例对象可以有哪些属性。尤其是当你的应用程序很复杂时，你的类可能有很多功能。如果你在这些方法中设置属性，用户在试图找出实例对象的属性时会有一个噩梦。

由于这两个原因，我们应该在 __init__ 中指定所有属性，即使某些属性将通过特定的方法调用进行更新。在这些情况下，这些属性应该有一个合理的初始值。下一个列表显示了期望的模式。

列表 8.3 在 __init__ 中设置所有属性

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self.status = "created"
        self.tags = []

    def complete(self):
        self.status = "completed"

    def add_tag(self, tag):
        self.tags.append(tag)
```

使用更新的模式，在你创建一个实例对象之后，它已经正确分配了所有属性，我们可以通过访问 __dict__ 特殊属性来检查它们：

```
task = Task("Laundry", "Wash clothes", 3)
print(task.__dict__)
# output: {'title': 'Laundry', 'desc': 'Wash clothes',
➥ 'urgency': 3, 'status': 'created', 'tags': []}
```

可维护性 通过将所有属性放在 __init__ 中，你让你的队友清楚地知道类的一个实例对象可以有哪些属性。当你访问任何属性时，它总是有一个值，所以不会引发 AttributeError。

现在，你可以直接访问状态和标签属性，而无需首先调用 complete 和 add_tag 方法。更重要的是，读者可以扫描 __init__ 方法来了解实例的可用属性，而不是在各种方法中寻找隐藏的属性（列表 8.2）。图 8.2 展示了两种模式的对比。

![CH08_F02_Cui](img/CH08_F02_Cui.png)

图 8.2 展示了两个模式之间的对比，这两个模式在指定实例对象属性的位置上有所不同。在不推荐的模式中，你在各种地方初始化属性。在推荐的模式中，你只在 __init__ 方法中初始化属性，这样读者就可以清楚地知道实例对象有哪些属性。

### 8.1.4 在 __init__ 方法外定义类属性

初始化方法应该通过在实例级别上定义其属性来为实例对象提供初始化。值得注意的是，所有实例对象可以共享属性。在这种情况下，你不应该将它们包括为实例属性，而应该考虑类属性。本节讨论了这一特性。

概念 *类属性* 是那些属于类的（作为一个对象）属性，并且类的所有实例对象通过类共享这些属性。

为了简化，假设每个任务都有一个创建任务的属性用户。理论上，你可以通过以下 __init__ 方法将用户作为一个实例属性：

```
def __init__(self, title, desc, urgency, user):
    self.title = title
    self.desc = desc
    self.urgency = urgency
    self.user = user
```

因为用户是一个实例属性，你预期你的应用程序需要更多的内存，因为你需要为每个实例保存用户数据。但重要的是要知道，在应用程序中，用户登录后，将只有一个用户会创建所有任务。因此，所有实例都应该共享属性用户。为了帮助减少为每个实例保存用户数据的内存成本，你应该在这种情况下创建一个类属性：

```
class Task:
    user = "the logged in user"

    def __init__(self, title, desc, urgency):
        pass
```

根据数据模型，你可能需要为你的类定义额外的类属性。定义类属性是节省内存的重要技术，因为实例通过引用内存中相同的底层对象来共享相同的属性。从可读性的角度来看，了解你将类属性放在类定义头部下方和 __init__ 方法上方是至关重要的。

可读性 所有类属性都应该是明确和清晰的。将它们放在类定义头部下方。

### 8.1.5 讨论

您几乎总是在自定义类中实现 `__init__` 方法。`__init__` 方法应包含实例对象的全部属性，这样读者就不必猜测实例具有哪些属性。此外，将 `__init__` 方法放在类体中的其他方法之前。为什么？从可读性的角度来看，我们想知道一个类可以持有什么数据；实例的属性代表类持有的数据。定义一个合适的 `__init__` 方法是在自定义类中首先想要做的工作。

### 8.1.6 挑战

莉亚正在开发任务管理应用以学习 Python 编程。她建议在实例化时允许用户指定标签。因此，她需要在 `__init__` 方法中添加标签作为参数（见列表 8.3）。在大多数情况下，她期望用户将空列表设置给标签参数。在这种情况下，她应该为标签设置什么默认值？

提示 在其核心，`__init__` 是一个函数。你可能还记得从第 6.1 节中，我们应该在函数中为可变参数设置一个默认值。

## 8.2 我何时定义实例、静态和类方法？

在我们为实例对象设置了适当的属性之后，是时候为类提供功能了。在列表 8.3 中，该类有两个函数：complete 和 add_tag。这些函数被称为 *实例方法*。除了实例方法之外，您还可以定义静态和类方法。这些方法适用于不同的用例。本节探讨了需要定义实例、静态或类方法的场景。

### 8.2.1 为操作单个实例定义实例方法

实例方法旨在在类的实例对象上调用。因此，当您想更改单个实例对象的数据或运行依赖于单个实例对象数据的操作时，例如属性或其他实例方法，您需要定义实例方法。

提醒 从语法上讲，您可以为 `self` 参数使用不同的参数名，但使用 `self` 作为名称是一种约定。

实例方法的标志是您将其第一个参数设置为 `self`。如第 8.1.1 节中广泛讨论的那样，`self` 指的是 `__init__` 方法中的实例对象，这对于所有实例方法都是正确的。在列表 8.4 中，我们通过简单修改列表 8.3 中的 Task 类的 complete 方法来验证实例方法中的 `self` 参数也指向实例对象。请注意，为了节省空间，我没有包括 Task 类的其他实现细节，例如 `__init__`。

列表 8.4 创建和使用实例方法

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self._status = "created"

    def complete(self):
        print(f"Memory Address (self): {id(self)}")
        self.status = "completed"

task = Task("Laundry", "Wash clothes", 3)
task.complete()
# output: Memory Address (self): 140508514865536

task_id = f"Memory Address (task): {id(task)}"
print(task_id)
# output: Memory Address (task): 140508514865536
```

如你所见，在完整方法中，`self` 与任务实例具有相同的内存地址，这表明 `self` 确实是我们调用方法的实例对象。在底层，实例方法是通过类调用方法并以实例作为参数来调用的，如图 8.3 所示。

![CH08_F03_Cui](img/CH08_F03_Cui.png)

图 8.3 调用实例方法的基本操作。当你使用实例对象来调用实例方法时，它被处理为使用类来调用方法，其中实例对象作为参数。最后，函数的操作应用于调用实例方法的实例对象。

实例方法的单一目的是操作特定的实例对象。也就是说，你总是采用以下调用模式来使用实例方法：instance.instance_method(arg0, arg1, arg2)。

在实例方法的主体中，操作应该是关于操作我们调用的实例对象。因此，如果你发现该方法不操作实例或不依赖于实例相关数据，那么很可能该方法一开始就不应该作为实例方法实现。相反，你可能需要将其实现为静态方法。

### 8.2.2 定义用于实用功能的静态方法

当你实现不针对任何特定实例的实用相关函数时，你需要定义一个静态方法。本节讨论了如何定义静态方法。

与使用 self 作为其第一个参数的实例方法不同，静态方法不使用 self，因为它旨在独立于任何实例对象，并且没有必要引用特定的实例。为了定义静态方法，我们在类的主体中使用 staticmethod 装饰器为函数。考虑列表 8.5 中的示例。

提醒装饰器在不改变其原始功能的情况下为装饰的函数添加额外的功能。

列表 8.5 创建静态方法

```
from datetime import datetime

class Task:
    @staticmethod
    def get_timestamp():
        now = datetime.now()
        timestamp = now.strftime("%b %d %Y, %H:%M")
        return timestamp
```

在列表 8.5 中，get_timestamp 是使用 @staticmethod 装饰器定义的静态方法。在这个静态方法中，我们创建了一个格式化的时间戳字符串，我们可以在需要向用户显示确切时间时使用它。要调用此方法，我们使用以下模式：CustomClass.static_method(arg0, arg1, arg2)。我们可以尝试使用 get_timestamp 静态方法来尝试这个模式：

```
refresh_time = f"Data Refreshed: {Task.get_timestamp()}"

print(refresh_time)
# output: Data Refreshed: Mar 04 2022, 15:43
```

如你所见，我们通过调用 Task.get_timestamp() 使用静态方法，它以所需格式检索当前时间戳。这种操作代表了一种通用实用需求；正如你可以想象的那样，有多个场景需要显示时间戳。提供实用功能是静态方法的主要目的。也就是说，当你需要定义与任何实例对象无关的实用相关方法时，你应该使用 @staticmethod 装饰器来创建静态方法。当你阅读他人的自定义类并注意到任何使用 @staticmethod 的情况时，你知道它是一个静态方法，因为 staticmethod 装饰器是静态方法的标志。

### 8.2.3 定义用于访问类级属性的类方法

在 8.2.2 节中，你学习了如何定义不需要访问单个实例对象的实用方法静态方法。可能有些方法需要访问类的属性。在这种情况下，你需要定义一个类方法。

类方法的第一个显著特征是，你使用 cls 作为它的第一个参数。就像实例方法中的 self 一样，cls 不是一个关键字，你可以给这个参数其他适用的名称，但按照惯例，我们将其命名为 cls，并且每个 Python 程序员都应该遵守这个惯例。

可读性 你在类方法中将第一个参数命名为 cls。当其他程序员看到 cls 时，他们会知道它指的是类。

静态方法的实现需要使用 @staticmethod 装饰器。类方法也使用 @classmethod 装饰器——这是类方法的第二个显著特征。这个方法被称为 *类方法*，因为它需要访问类的属性或方法。考虑一个例子。假设在我们的任务管理应用程序中，我们以字典对象的形式获取数据，该对象存储了任务的详细信息：

```
task_dict = {"title": "Laundry", "desc": "Wash clothes", "urgency": 3}
```

从这个字典对象构建 Task 类的实例对象，我们可能需要执行以下操作：

```
task = Task(task_dict["title"], task_dict["desc"], task_dict["urgency"])
```

但因为我们可能经常获取这种字典数据并创建相应的 Task 实例，我们应该提供一个更方便的方式来满足这种需求。幸运的是，类方法是一个很好的解决方案，如下面的列表所示。

列表 8.6 创建类方法

```
class Task:
     def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self._status = "created"

    @classmethod
    def task_from_dict(cls, task_dict):
        title = task_dict["title"]
        desc = task_dict["desc"]
        urgency = task_dict["urgency"]
        task_obj = cls(title, desc, urgency)
        return task_obj
```

如列表 8.6 所示，我们使用 @classmethod 定义了一个名为 task_from_dict 的类方法。在这个方法的主体中，因为 cls 代表我们正在工作的类（Task），我们可以直接使用类的构造函数——cls(title, desc, urgency)—来创建实例对象。通过这个类方法，我们可以方便地从字典对象创建 Task 实例对象：

```
task = Task.task_from_dict(task_dict)

print(task.__dict__)
# output: {'title': 'Laundry', 'desc': 'Wash clothes',
➥ 'urgency': 3, 'status': 'created', 'tags': []}
```

从一般的角度来看，类方法主要用作 *工厂方法**，这意味着这类方法用于从特定形式的数据创建实例对象。第 4.5 节提到，DataFrame 是 pandas 库中类似于电子表格的数据模型。它有几个类方法——from_dict 和 from_records，你可以使用这些方法来构建 DataFrame 类的实例对象。

### 8.2.4 讨论部分

在三种方法中，实例方法和类方法是最直接的。静态方法稍微复杂一些。因为它们旨在提供实用功能，所以通常可以在类外部定义它们；毕竟，它们不需要操作任何实例或类。一般来说，我建议如果你定义的静态方法比类应该处理的功能更通用，就将静态方法放在类外部。以数据处理库 pandas 为例，核心数据模型是 Series 和 DataFrame 类。一个实用函数 to_datetime 将数据转换为日期对象。这个函数解决了一个更普遍的需求；因此，它不是在 Series 或 DataFrame 中作为静态方法实现的。

### 8.2.5 挑战

当利亚继续在任务管理应用上工作时，她意识到她需要从一个元组对象中创建一个 Task 类的实例：("Laundry", "Wash clothes", 3)。她应该在类中实现哪种方法来满足这个需求？

提示：我们在列表 8.6 中实现了一个从字典对象创建实例对象的方法。

## 8.3 我该如何对类应用更细粒度的访问控制？

在一个自定义类中，你可能定义了数十个方法。其中一些方法是供你（类的开发者）内部使用的，而其他方法则是供其他使用你的类的开发者使用的。考虑以下场景。在 Task 类中，另一个方法为 complete 方法格式化笔记：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self._status = "created"
        self.note = ""

    def complete(self, note = ""):
        self.status = "completed"
        self.note = self.format_note(note)

    def format_note(self, note):
        formatted_note = note.title()
        return formatted_note
```

当用户调用 complete 方法时，这个方法通过调用 format_note 方法将一个格式化的笔记设置到 note 属性中。值得注意的是，用户也可以直接调用 format_note。这种行为并不是期望的行为，因为面向对象编程的一个基本原则是封装：你只暴露用户需要访问的属性和方法，而不暴露更多。封装的隐含意义是，你为类应用更细粒度的访问控制。在本节中，我们将讨论一些关键的访问控制技术。

概念*封装*指的是在面向对象编程语言中广泛采用的一种编码原则，其中你将数据和方法捆绑到一个类中，并只允许访问对用户相关的数据部分。

公共的、受保护的和私有的

在典型的面向对象编程语言中，为了限制对特定属性或方法的访问，许多语言使用 protected 或 private 作为关键字。protected 和 private 的反义词是 public，意味着属性和方法对类内外所有用户都是可用的。*受保护的*意味着属性和方法对类及其子类可用，但不在类外部。*私有的*意味着属性和方法仅对类本身可用，对它的子类或类外部不可用。由于它们对内部访问的限制，*私有的*和*受保护的*也被称为*非公共的*。

### 8.3.1 通过使用下划线作为前缀创建受保护的方法

在其核心，Python 是一种面向对象编程（OOP）语言。然而，与其他使用私有和/或受保护进行访问控制的 OOP 语言不同，Python 没有正式的机制来限制对任何属性或方法的访问。换句话说，类中的所有内容都是公开的，Python 没有受保护或私有的关键字。创建访问控制机制的惯例是使用下划线作为属性或方法的前缀。单下划线前缀表示受保护，双下划线前缀表示私有（如第 8.3.2 节所述）。在本节中，你将学习如何定义受保护方法。值得注意的是，相同的机制也适用于创建受保护和私有属性。

当我在第 3.3 节中谈到命名元组时，我提到创建命名元组数据模型允许我们利用集成开发环境（IDE）的自动完成提示，在输入对象后的点号后填充可用的属性。然而，如果填充的列表包括你不会使用的函数，这种方法可能不方便。作为用户，你不会自己调用 format_note 方法；因此，自动完成建议不显示 format_note（如图 8.4 所示）。

![CH08_F04_Cui](img/CH08_F04_Cui.png)

图 8.4 为实例对象提供的不同自动完成提示。如果自动完成提示包括用户不需要使用的函数，则不太理想——在这种情况下，是 format_note 方法。

显然，通过在自动完成提示列表中隐藏你不需要的函数，你可以提高编码效率。但是，IDE 如何知道要隐藏哪些函数呢？秘诀在于使用下划线作为方法名称的前缀，这表示它是一个受保护的方法。我们可以将方法命名为 _format_note。下划线前缀的意义有两重：

+   此方法不打算在课堂外使用，因此在你在课堂外工作时，自动完成提示中不会显示，如图 8.4 的右侧面板所示。

+   当你在类内工作时，此方法作为自动完成提示的一部分仍然可用，如图 8.5 所示。

![CH08_F05_Cui](img/CH08_F05_Cui.png)

图 8.5 类中受保护方法的可用性。在你输入点号后，实例对象可用的属性和方法会显示在列表中，并且列表中包括受保护方法。

这两个含义与封装原则一致。你限制外部用户访问他们不需要的功能，同时保持对需要这些功能的用户可用相同的功能。

### 8.3.2 使用双下划线作为前缀创建私有方法

在 8.3.1 节中，你学习了如何定义受保护的方法来限制用户对不想让他们看到的方法的公共访问。除了使用受保护的方法外，你还可以定义私有方法，这可以达到相同的封装效果。在本节中，你将学习如何定义私有方法。更重要的是，你将了解为什么有时定义私有方法而不是受保护的方法是一个好主意。

你已经了解到定义私有方法需要使用两个下划线作为前缀。让我们继续以`format_note`方法为例。为了使方法私有，将名称更改为`__format_note`。通过这个名称更改，方法的访问权限将始终限制在类的内部（如图 8.6 所示）。

![CH08_F06_Cui](img/CH08_F06_Cui.png)

图 8.6 内部访问但外部无法访问私有方法。`__format_note` 方法以两个下划线开头，这意味着它是私有的。私有方法仅可在类内部使用。

受保护方法和私有方法在类内部的可访问性方面相似。然而，如 8.3.1 节开头所述，Python 中并没有严格意义上的非公共方法。如果你想访问受保护的方法，你可以，尽管许多 IDE 会显示警告，如图 8.7 所示。

![CH08_F07_Cui](img/CH08_F07_Cui.png)

图 8.7 在类外部调用受保护的方法在技术上是被允许的，但出于这种意外行为，会出现警告，因为受保护的方法并不打算用于外部使用。

当有人试图在类外部访问私有方法时会发生什么？会发生一件看似奇怪的事情。如下面的代码片段所示，不存在这样的方法或属性：

```
task.__format_note("a note")
# ERROR: AttributeError: 'Task' object has no attribute '__format_note'.
```

这种在类外部对`__format_note`的“不可访问性”标志着私有方法和受保护方法之间的一项重大区别，因为它似乎比像`_format_note`这样的受保护方法更私密。因此，如果你想对非公共方法有更严格的访问限制，你应该使用双下划线作为前缀来创建私有方法，而不是使用单下划线来创建受保护的方法。

可维护性 由于受保护方法和私有方法之间的公共访问规则不同，如果你想有更严格的访问限制，应使用私有方法。

我说过 Python 没有真正的非公共方法，这就是为什么我在本节前面将“不可访问性”用引号括起来的原因。但是，问题是如果你需要如何访问私有方法。你可能想操作其他人开发的包内的某些代码，例如。如下面的代码片段所示，你可以通过调用`_Task__format_note("a note")`来访问私有方法。

```
task._Task__format_note("a note")
# output: 'A Note'
```

这种技术称为*名称混淆**，它将私有方法转换为具有不同名称的方法，允许在类外调用私有方法。具体来说，名称混淆遵循以下规则：__private_method -> _ClassName__private_method。因此，__format_note 变为 _Task__format_note，我们可以在 Task 类外调用这个私有方法。

概念 *名称混淆* 是通过使用 _ClassName 作为前缀将私有方法名称转换为不同名称的过程。然后，私有方法可以在类外访问。

除了具有不同的公共访问规则外，受保护和私有方法在定义它们的子类中访问它们时也有不同的规则。我将在第 8.5 节中回顾这个主题。

### 8.3.3 使用属性装饰器创建只读属性

实现自定义类的一个主要原因是你可以定义你需要的尽可能多的属性，这样自定义类作为一个统一的实体，可以通过定义良好的属性和方法捆绑所有相关数据。值得注意的是，自定义类是*可变的*，这意味着你可以更改实例对象的属性。但是你可能不希望用户更改某些属性。在这种情况下，你应该考虑另一种访问控制技术：*只读属性*。用户可以读取这些属性，但不能更改它们。在本节中，你将学习如何定义只读属性。

对于 Task 类，考虑 status 属性。目前，用户可以自由更改实例的 status 属性：

```
print(task.status)
# output: created

task.status = "completed"
print(task.status)
# output: completed
```

为了封装的目的，我们不允许用户自由设置状态属性。例如，要将任务的状态更新为完成，他们应该调用完整方法。所以问题是如何防止用户手动设置状态。解决方案是利用属性装饰器。下一个列表显示了技术。

列表 8.7 使用属性装饰器

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency
        self._status = "created"

    @property
    def status(self):
        return self._status

    def complete(self):
        self._status = "completed"
```

在列表 8.7 中，我们只保留与定义只读属性技术相关的代码。在代码中，我们应该注意三个重要的事情：

+   实例有一个受保护的属性 _status。

+   我们定义了一个实例方法 status，它被属性装饰器装饰。

+   在完整方法中，我们更新 _status 属性。

我们知道当我们对一个对象调用方法时，我们使用调用操作符——方法名称后面的括号。但是属性装饰器使得方法可以像属性一样访问。为了简单起见，你可以将带有属性装饰器的方法称为属性，并且不需要使用调用操作符来访问属性：

```
task = Task("Laundry", "Wash clothes", 3)

print(task.status)
# output: created
```

值得注意的是，属性代表一个只读属性。你可以像前面的代码片段中那样读取它。然而，你不能设置它，这正是你想要的：防止用户直接设置状态，如下面的列表所示。

列表 8.8 只读属性

```
>>> task.status = "completed"
# ERROR: AttributeError: can't set attribute 'status'
```

可维护性 创建只读属性可以防止用户更改特定的属性，从而保持数据稳定性。

在更一般的情况下，当你定义一个只读属性时，通常需要创建一个受保护的属性来内部处理相应的数据。例如，`status` 就是一个只读属性，我们使用 `_status` 来在类内部处理与状态相关的数据。

问题 为什么我们想要使用受保护的属性而不是私有属性？从子类访问的角度考虑它们之间的区别。

### 8.3.4 使用属性设置器验证数据完整性

在 8.3.3 节中，我们介绍了属性装饰器，我们使用它为 Task 类创建了只读属性 `status`。只读属性的含义是我们不能为其设置值。然而，这种行为并不总是我们想要的。有时，我们希望有一种机制来为属性设置值。本节讨论的设置属性的有用场景之一是验证数据完整性。

概念 在像 Java 这样的传统面向对象语言中，有两个概念与属性相关：获取器和设置器。*获取器* 是允许你检索属性值的函数，而 *设置器* 是通过它设置属性值的函数。属性装饰器创建了一个获取器，在接下来的段落中，我们将创建一个设置器。

假设我们允许用户直接设置 `status` 属性。然而，值必须是有效的。考虑一个任务的状态可以是创建、开始、完成或暂停。我们如何确保设置的值是其中之一？这种属性的数据验证可以通过属性设置器技术来最好地解决，如下一列表所示。

列表 8.9 为属性创建设置器

```
class Task:
    # __init__ stays the same

    @property
    def status(self):
        return self._status

    @status.setter
    def status(self, value):
        allowed_values = ["created", "started", "completed", "suspended"]
        if value in allowed_values:
            self._status = value
            print(f"task status set to {value}")
        else:
            print(f"invalid status: {value}")      ❶
```

❶ 最佳实践是抛出异常（见第 12.4 节）。

在列表 8.9 中，在创建 `status` 属性之后，我们通过使用 `@status.setter` 创建了这个属性的设置器，它采用了通用的形式 `@property_name.setter`。这个设置器是一个实例方法，它接受一个值参数，代表我们想要分配给属性的值。在设置器的主体中，我们验证该值是否是四种可能性之一。有了这个设置器，我们就能设置 `status` 属性：

```
task = Task("Laundry", "Wash clothes", 3)
task.status = "completed"
# output: task status set to completed

task.status = "random"
# output: invalid status: random
```

如你所见，我们可以直接将状态设置为“完成”。更重要的是，当我们尝试设置一个无效值时，我们会收到这个错误的提示。尽管我们可以创建获取器和设置器来将属性转换为属性，但我们不想这样做，因为这会使类变得复杂。除非你出于只读或数据验证等理由实现属性，否则你应该直接访问和设置属性，而不是通过属性。这种直接访问和操作的模式使 Python 与其他面向对象的语言区分开来，通常使 Python 代码更加简洁。

### 8.3.5 讨论

定义私有和受保护的方是实现类封装的基本技术；它有助于最小化类的公共属性。当用户与类一起工作时，他们会收到这些公共属性的自动完成提示，使他们的工作更加高效。不要试图通过创建 setter 和 getter 来封装一切，就像其他一些面向对象语言所做的那样；这种做法不符合 Python 风格。在大多数情况下，你应该使用直接访问和设置属性，而不是使用属性，因为前者更直接，且需要更少的实现代码。

### 8.3.6 挑战

假设紧急属性应该有一个介于 1 和 5 之间的整数值。你能将其转换为具有 setter 的属性吗？setter 允许你检查值。

提示：您可以使用一个受保护的属性，例如`_urgency`，作为紧急数据的内部表示，并创建一个名为`urgency`的属性。

## 8.4 如何自定义类的字符串表示？

在第 8.1 节中，我们学习了初始化方法`__init__`。这种方法的名字被两对双下划线包围，被称为*特殊方法**。特殊方法执行特殊操作，例如`__init__`，当使用构造函数创建实例对象时会被调用。值得注意的是，当我们在一个类中实现特殊方法时，可以说我们正在重写这个方法，因为所有 Python 类都是对象类的子类，而对象类实现了这些特殊方法。

概念：在面向对象编程语言中，重写意味着子类为其父类中定义的方法提供了不同的实现。

在本节中，我将向你展示另外两个特殊方法：`__str__`和`__repr__`，它们为类提供了定制的字符串表示。

### 8.4.1 重写`__str__`以显示实例的有意义信息

在许多地方，我们需要检查我们正在处理的实例对象。一个常见的方法是`print`函数，它显示了对象的字符串表示。使用这种方法，我们可以看到`Task`类的实例看起来像什么：

```
print(task)
# output: <__main__.Task object at 0x7f9f280d6800>
```

这些信息包括实例的类及其内存地址，但没有其他信息。换句话说，我们看不到关于实例的任何更有意义的信息，例如其属性。在本节中，我们将看到如何使用`print`函数显示实例的更多有意义信息。

当你使用`print`与自定义类实例一起使用时，被调用的特殊方法是`__str__`，它定义了实例的字符串表示。为了提供除了前面代码片段中显示的默认字符串表示之外的定制字符串表示，我们可以在我们的`Task`类中重写`__str__`，如下一个列表所示。

列表 8.10 在类中重写`__str__`

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    def __str__(self):
        return f"{self.title}: {self.desc}, urgency level {self.urgency}"
```

当你在类中重写`__str__`时，你应该注意三件事：

+   它是一个实例方法，因为它旨在为实例对象提供一个字符串表示。

+   它应该返回一个 `str` 对象作为其返回值。

+   返回的字符串应该为实例提供描述性信息。在我们的例子中，我们希望显示实例的关键属性，包括标题、描述和紧急程度。

在重写 `__str__` 方法之后，我们可以通过 `print` 函数看到我们观察到的结果：

```
task = Task("Laundry", "Wash clothes", 3)

print(task)
# output: Laundry: Wash clothes, urgency level 3
```

除了 `print` 之外，我们还经常使用 f-string 准备字符串输出以供数据显示。当你将实例对象包含在大括号中时，实例的插值会调用底层的 `__str__` 方法。观察以下行为：

```
planned_task = f"Next Task - {task}"

print(planned_task)
# output: Next Task - Laundry: Wash clothes, urgency level 3
```

如果你想要显式调用实例上的 `__str__` 方法，首选的方法是 `str(instance)`，尽管我们也可以直接调用 `Class.__str__(instance)`：

```
str(task)
# output: Laundry: Wash clothes, urgency level 3
```

### 8.4.2 重写 `__repr__` 以提供实例化信息

许多人喜欢在交互式 Python 控制台中使用 Python，尤其是在学习 Python 时，因为控制台提供了代码的实时输出。在控制台中，如果你输入一个 `str` 变量，你会看到它的字符串值：

```
>>> planned_task
'Next Task - Laundry: Wash clothes, urgency level 3'
```

如果你尝试对任务实例这样做，你会看到类似以下的内容：

```
>>> task
<__main__.Task object at 0x7f9f280d6f80>
```

我们已经实现了 `__str__` 方法，它不会改变在交互式控制台中显示的实例信息。在本节中，我们将看到如何更改控制台显示的字符串表示。

当交互式控制台显示实例的字符串表示时，调用的特殊方法是 `__repr__`。首先，我将向你展示如何在类中实现 `__repr__`（参见列表 8.11），并解释需要注意的关键事项：

+   它是一个实例方法，因为它基于特定实例提供字符串表示信息。

+   它返回一个字符串值。

+   字符串应该提供有关实例化的信息。具体来说，如果其他用户将字符串作为代码输入，它应该创建一个具有与当前实例对象相同属性的实例对象。

列表 8.11 在类中重写 `__repr__`

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    def __str__(self):
        return f"{self.title}: {self.desc}, urgency level {self.urgency}"

    def __repr__(self):
        return f"Task({self.title!r}, {self.desc!r}, {self.urgency})"   ❶
```

❶ `!r` 请求使用 `__repr__` 方法进行字符串插值。

在实现 `__repr__` 之后，我们可以在交互式 Python 控制台中检查 `Task` 类的实例：

```
>>> task = Task("Laundry", "Wash clothes", 3)
>>> task
Task('Laundry', 'Wash clothes', 3)
```

要在实例上调用 `__repr__`，你应该使用 `repr(instance)` 而不是 `Class.__repr__(instance)`：

```
repr(task)
# output: Task('Laundry', 'Wash clothes', 3)
```

### 8.4.3 理解 `__str__` 和 `__repr__` 之间的区别

在 8.4.1 和 8.4.2 节中，你学习了 `__str__` 和 `__repr__`，这两个方法都是为了为自定义类的实例提供字符串表示。本节将讨论它们之间的区别。

不同的目的

第一个区别，也是最大的区别，是这两个方法服务于不同的目的。`__repr__` 提供的字符串旨在用于调试和开发，因此它是为开发者准备的。具体来说，开发者应该能够从字符串中直接构造实例。如 2.2 节中提到的，我们可以使用内置函数 `eval` 来评估字符串字面量以推导出底层对象。我们在这里也可以做同样的事情：

```
task = Task("Laundry", "Wash clothes", 3)

task_repr = repr(task)

task_repr_eval = eval(task_repr)

print(type(task_repr_eval))
# output: <class '__main__.Task'>

print(task_repr_eval)
# output: Laundry: Wash clothes, urgency level 3
```

相比之下，`__str__` 提供的字符串旨在显示描述性信息，并且是为代码的常规用户设计的。因此，这个字符串比 `__repr__` 提供的字符串不那么正式，后者显示了实例化信息。

不同用法

尽管这两种方法都为类提供了字符串表示形式，但 `__str__` 是既支持 `print` 函数又支持 f-string 中插值的底层方法。相比之下，`__repr__` 是当你尝试在交互式控制台中检查实例时应该使用的方法。

在列表 8.11 中，你可能注意到我们在 `self.title` 的插值中添加了 `!r`。`!r` 被称为 *转换标志**，它要求对象被插值的字符串调用 `__repr__` 而不是 `__str__` 来创建字符串表示形式。默认情况下，插值自定义类的实例使用由 `__str__` 创建的字符串。为了覆盖此默认行为，你使用实例后的转换标志：`f"{instance!r}"`。相关地，实例的默认转换标志是 `!s`，它使用由 `__str__` 创建的字符串。换句话说，表达式 `f"{instance}"` 和 `f"{instance!s}"` 是等效的。

你可能想知道为什么我们需要为标题和描述使用 `!r` 标志，而不是紧急情况。原因是标题和描述都是 `str` 对象。它们从 `__str__` 生成的字符串没有引号。因此，如果我们使用它们的默认插值，`__repr__` 的字符串不能用来构造实例对象，如下所示：

```
class Task:
    def __init__(self, title, desc, urgency):
        self.title = title
        self.desc = desc
        self.urgency = urgency

    def __str__(self):
        return f"{self.title}: {self.desc}, urgency level {self.urgency}"

    def __repr__(self):
        return f"Task({self.title}, {self.desc}, {self.urgency})"

task = Task("Laundry", "Wash clothes", 3)

print(repr(task))
# output: Task(Laundry, Wash clothes, 3)
```

在修订后的类中，我们省略了标题和描述的 `!r` 转换标志。从打印输出中，我们可以看到洗衣和洗衣服不再有引号。正如你所预期的，我们不能从这个字符串构造一个任务实例：

```
eval(repr(task))
# ERROR: SyntaxError: invalid syntax. Perhaps you forgot a comma?
```

相比之下，`__repr__` 的字符串表示形式确实有引号，因为字符串字面量需要引号，例如 "Laundry" 与 Laundry。前者是一个有效的 `str` 对象，但后者不是。（它将被视为名为 Laundry 的变量，但不能使用，因为我们从未定义名为 Laundry 的变量。）

### 8.4.4 讨论

`__repr__` 方法的根本目的是以明确的方式解释对象是什么。因为从 `repr` 方法生成的字符串（注意调用 `repr` 会调用类中的 `__repr__` 方法）应该代表我们可以用来重建类似对象的文本，所以由 `repr` 生成的任何字符串都应该有引号以使其成为有效的 Python 字符串字面量。如果你使用 f-string，不要忘记使用 `!r` 转换标志。我建议你为自定义类实现 `__str__` 和 `__repr__` 方法。如果你只想实现一个方法，则覆盖 `__repr__`，因为当 `__str__` 没有实现时，Python 会使用 `__repr__`。

### 8.4.5 挑战

对于 Task 类，我们在 __repr__ 方法中返回 f"Task({self.title!r}, {self.desc!r}, {self.urgency})"，在 f-string 中硬编码了类名 Task。一个通用的编程原则是我们尽量减少硬编码的数据。你知道我们如何以编程方式检索类名吗？

提示 一个实例有一个特殊的属性 __class__ 来标识其类，一个类有一个特殊的属性 __name__ 来检索类的名称。

## 8.5 为什么以及如何创建超类和子类？

在面向对象编程（OOP）中，*继承*是一个基本概念，它通常指的是创建一个子类，该子类可以重用父类的实现，或其部分实现。同时，你可以对子类应用定制的实现，这使得子类在解决特定问题方面比父类做得更好。子类也被称为*子类*，父类也被称为*超类*。

知识点 子类和超类是相对的。一个子类是其自身子类的超类。

创建子类是一个比我们之前讨论的许多其他主题更高级的话题。正如你将在本节中发现的那样，管理具有多个子类的超类比管理不同且无关的类要复杂得多。因此，一个经验法则是，在决定实现子类之前，你需要证明使用子类的合理性。在本节中，我们将回顾构成良好理由的内容，并检查实现子类的技术细节。

### 8.5.1 确定子类的使用场景

当你的项目范围扩大时，你需要定义更多的类来处理增加的数据。在这个阶段，所有类之间没有继承关系。然而，你注意到一些类在功能上相似；存在一定程度的代码重复。如果你回想起 DRY（不要重复自己）原则，你可能会意识到是时候重构这些类了。一个基本的方法是创建子类以减少类之间的重叠实现。在本节中，我们将了解何时使用子类。

自顶向下（超类到子类）还是自底向上（子类到超类）？

当你在项目中尝试实现子类时，可能会出现两种常见的场景。在第一种场景中，你从一个类作为数据模型开始，然后意识到你需要从这个类创建子类以形成更具体的数据模型。在第二种场景中，你从多个类作为独立的数据模型开始，然后意识到这些类之间有相当多的功能相似。在这种情况下，你可以创建一个超类，当前类可以从该超类继承。

这两种情况都可能出现在项目中。在本节中，我们将重点关注第二种情况：自下而上的情况。根据我的经验，一个项目通常从一个扁平的数据模型结构开始——每个模型有多个类。当你实现这些类时，你会认识到它们之间的相似性，这使得创建一个超类成为必要。

假设我们的任务管理应用程序支持用户注册。存在两种类型的用户：主管和下属。当我们开始开发我们的应用程序时，我们创建了两个独立的类，分别是 Supervisor 和 Subordinate，分别用于管理主管和下属的数据。图 8.8 提供了这两个类的属性和方法的可视概述。

![CH08_F08_Cui](img/CH08_F08_Cui.png)

图 8.8 Supervisor 和 Subordinate 类的相似性和差异。这两个类中有一些属性和方法是相同的；其他属性和方法是不同的。

如您所见，这两个类很相似，共享大多数属性和方法。在这种情况下，你应该考虑创建一个处理共享功能性的超类。为了处理每种类型的独特功能，你可以从超类继承以创建两个子类。图 8.9 提供了继承结构的可视概述。

![CH08_F09_Cui](img/CH08_F09_Cui.png)

图 8.9 创建处理共享属性和方法的超类。在子类中，你实现特定的属性和方法。你还应该注意，默认情况下，子类从超类继承所有非私有属性和方法。

如图 8.9 所示，当我们创建一个超类时，我们将所有共享的属性和方法从子类移动到超类。在子类中，你实现特定的属性和方法。这些说明可能听起来过于抽象。让我们在下一节中看看更多的实现代码。

### 8.5.2 自动继承超类的属性和方法

之前，我提到类之间的功能重叠是创建超类的基础，这有助于减少代码重复。在本节中，你将了解为什么我们需要更少的代码来实现继承。

为了了解超类和子类是如何一起工作的，让我们继续使用员工-主管的例子。请首先阅读下一列表中的代码。我们在 Supervisor 类中没有实现自定义的 __init__；我将其任务留给了 8.5.6 节。

列表 8.12 超类和子类的基本结构

```
class Employee:
    def __init__(self, name, employee_id):
        self.name = name
        self.employee_id = employee_id

    def login(self):
        print(f"An employee {self.name} just logged in.")

    def logout(self):
        print(f"An employee {self.name} just logged out.")

class Supervisor(Employee):
    pass
```

当你定义一个子类时，你指定超类在类名后面的括号中。在这里，超类是 Employee，所以我们将其放在 Supervisor 之后。值得注意的是，子类 Supervisor 自动从其超类 Employee 继承一切，包括其初始化和其他方法。我们可以在以下代码片段中观察到这一特性：

```
supervisor = Supervisor("John", "1001")

print(supervisor.name)
# output: John

supervisor.login()
# output: An employee John just logged in.
```

如你所见，我们通过调用 Supervisor("John", "1001")创建了一个实例。Supervisor 类的主体只使用了 pass 语句。Supervisor 支持实例化，但创建的实例对象具有属性和方法，因为 Supervisor 类从 Employee 类继承而来。

从一般的角度来看，当你的子类与超类具有相同的属性和方法时，你不需要在子类中提供任何实现，因为子类会自动从超类获得所有属性和方法。

### 8.5.3 覆盖超类的方法以提供定制行为

在 8.5.2 节中，你了解到子类会自动从超类继承所有属性和方法。然而，有时你可能想要为子类提供定制的功能。在本节中，你将学习如何覆盖超类的方法，为子类提供特定的实现。

完全覆盖方法

你可以完全覆盖超类的方法。与一些需要使用覆盖关键字的重写某些面向对象语言不同，Python 允许你使用与超类不同的实现来定义相同的方法。让我们以登录方法为例：

```
class Supervisor(Employee):
    def login(self):
        print(f"A supervisor {self.name} just logged in.")
```

在子类中更新了登录方法后，我们可以看到 Supervisor 类的实例将调用子类的登录方法，而不是超类的登录方法：

```
supervisor = Supervisor("John", "1001")

supervisor.login()
# output: A supervisor John just logged in.
```

我们没有为注销方法提供定制实现。正如您所预料的，如果我们对实例调用注销，将触发 Employee 类的注销实现。Python 是如何确定应该使用哪个实现的呢？答案涉及一个重要的概念：*方法解析顺序*（MRO），它决定了在层次类结构中特定方法实现的顺序。

概念：MRO 决定了在继承类结构中实例的方法或属性是如何被评估的。

由于 Python 支持多重继承——一个类可以继承多个类——多重继承中的 MRO 更为复杂。在这里，让我们关注最常见的情况：只有一个超类的子类。图 8.10 说明了 MRO 是如何工作的。请注意，当你定义一个没有显式超类的类时，Python 使用 object 类作为其超类——在 Employee 的情况下，object 的一个子类。

![CH08_F10_Cui](img/CH08_F10_Cui.png)

图 8.10 层次类结构中的 MRO。当你对一个实例调用方法时，Python 首先检查其类中的方法。如果方法被解析，则应用该实现。如果没有解析，则向上移动到其超类。如果仍然没有，则向上移动到对象超类，尝试解析该方法。如果方法仍然没有解析，则引发 AttributeError 异常。如果类继承结构有更多层级，则每个层级都会被检查。

当你在实例上调用一个方法时，实例对象通过其类有一个已建立的 MRO（方法解析顺序），你可以使用 mro 方法来检查：

```
Supervisor.mro()

# output the following line:
[<class '__main__.Supervisor'>, <class '__main__.Employee'>,
➥ <class 'object'>]
```

正如你所见，解析顺序是 Supervisor -> Employee -> object。也就是说，按照这个顺序，如果在任何类中找到了方法的实现，它就会被解析和评估。如果检查了所有类而没有解析到方法，则会引发 AttributeError 异常。

部分重写方法

你并不总是希望对超类中的方法有不同的实现。相反，你希望保留超类的实现，并在其基础上应用额外的定制。在这种情况下，我们是在部分重写一个方法。

这次，考虑注销方法。除了超类的实现之外，我们希望应用一个特定于管理员的定制行为——为了简单起见，显示“Additional logout actions for a supervisor”的消息。以下代码片段展示了我们应该如何实现这个行为：

```
class Supervisor(Employee):
    def logout(self):
        super().logout()
        print("Additional logout actions for a supervisor")
```

最重要的是要注意，我们使用 super() 作为对超类的引用来创建一个超类的代理对象。从概念上讲，你可以将 super() 视为一个超类的临时实例对象，允许我们在该对象上调用超类的 logout 方法。有了这个部分重写的 logout 方法，你期望什么输出？以下就是结果：

```
supervisor = Supervisor("John", "1001")

supervisor.logout()
# output the following lines:
An employee John just logged out.
Additional logout actions for a supervisor
```

从输出中，我们可以看到，在管理员实例上调用 logout 不仅通过 super().logout() 调用了 Employee 类的 logout 方法，还调用了 Supervisor 的 logout 方法中的额外定制实现。

### 8.5.4 创建超类的非公共方法

在 8.3 节中，我们介绍了两个非公共属性/方法：受保护的和私有的。除了它们的命名差异（一个下划线前缀与两个下划线前缀）之外，我们还提到它们在子类中的可访问性不同。在本节中，我们将观察这种差异，并从类继承的角度看何时创建受保护的或私有方法。

首先，假设我们的超类 Employee 有以下实现。除了初始化方法外，我们定义了一个受保护的成员方法 _request_vacation 和一个私有方法 __transfer_group：

```
class Employee:
    def __init__(self, name, employee_id):
        self.name = name
        self.employee_id = employee_id

    def _request_vacation(self):
        print("Send a vacation request to the employee's supervisor.")

    def __transfer_group(self):
        print("Transfer the employee to a different group.")
```

我们准备好创建一个继承自 Employee 的子类 Supervisor。为了说明在子类中受保护和私有在可访问性方面的差异，让我们尝试在 Supervisor 中访问这些非公共方法：

```
class Supervisor(Employee):
    def do_something(self):
        self._request_vacation()
        self.__transfer_group()
```

在这个子类中，我们定义了一个实例方法 do_something，在其中我们调用了 _request_vacation 和 __transfer_group。当你调用 do_something 时，你期望会发生什么？给自己一些时间思考。记住，子类继承了受保护的成员方法。如果你准备好了，这里就是答案：

```
supervisor = Supervisor("John", "1001")
supervisor.do_something()

# output the following lines:
Send a vacation request to the employee's supervisor.
# ERROR: AttributeError: 'Supervisor' object has no attribute 
➥ '_Supervisor__transfer_group'
```

如你所见，_request_vacation 被成功调用，这是预期的。但是 __transfer_group 无法被调用，因为使用双下划线作为前缀触发了名称改写。因此，不要尝试调用 __transfer_group，Python 会尝试调用 _Supervisor__transfer_group，这是一个在 Supervisor 中未定义的方法！

考虑到子类中不同的可访问性，你应该根据以下原则定义非公开方法：如果你期望子类应该能够访问非公开方法，你应该定义受保护的方法，子类可以继承这些方法。如果你期望子类不应该访问非公开方法，你应该定义私有方法。

### 8.5.5 讨论

在面向对象的世界中，创建分层类结构是一种基本技术，并且对于构建干净、可维护的代码库来说是一项关键技能。超类负责处理在其子类之间共享的属性和方法。如果你在类似类中定义相同的方法，而不是在多个位置处理方法，你需要只在超类中维护这些方法。

你应该意识到创建分层类结构是有代价的。因为子类依赖于超类的行为，这种相互关系或紧密耦合可能会使代码库的更新变得棘手或困难。当你想要向子类添加内容时，你可能还需要更新其超类。因此，在你的项目中，最好使用更扁平的数据模型。然而，如果你注意到类之间存在重叠的功能，则不妨实现超类和子类。

### 8.5.6 挑战

在 8.1 节中，我们学习了如何在自定义类中实现 __init__ 方法。如果子类与超类有相同的实现，你根本不需要重写 __init__。但是，如果你需要定制的初始化，就像 Supervisor 的情况一样，你想要重写 __init__。你如何在 Supervisor 类中重写 __init__？

提示重写 __init__ 与其他方法的重写没有区别。你使用 super()创建一个代理对象来使用超类的构造函数。

## 概述

+   你的类应该将 __init__ 作为第一个方法，并初始化实例的所有属性，即使某些属性的值为 None。

+   初始化方法 __init__ 是一个实例方法，它使用 self 作为其第一个参数。你应该了解幕后的事情——如何通过调用构造函数来创建实例。

+   当所有实例共享相同的属性值时，你应该将它们定义为类属性，这有助于节省内存。

+   通常情况下，你可以在类中定义三种方法：实例方法（注意第一个参数是 self），静态方法（使用@staticmethod 装饰器），以及类方法（使用@classmethod 装饰器）。你应该了解这些方法之间的区别以及何时使用哪种方法。

+   当你定义一个类时，考虑最小化用户需要访问的属性和方法。通过“隐藏”它们，例如通过定义受保护的和私有方法，你帮助用户提高他们的编码效率，因为他们不需要在自动完成提示列表中烦恼这些非公开方法。

+   属性装饰器允许你创建一个只读属性，这有助于你通过不允许数据更改来创建数据完整性。如果你想允许用户更改属性，你可以为属性创建一个设置器，这也是你验证数据完整性的机会。

+   当你定义一个类时，你希望重写`__str__`和`__repr__`，以便为用户和开发者提供适当的字符串表示。

+   创建一个分层类结构有助于你在数据模型之间存在相似性时管理你的数据。共享的数据可以放入超类中，这使得开发和维护代码库变得更加容易。

+   在创建分层类结构之前三思而后行，因为你可能通过处理超类和子类而使你的数据模型过于复杂。
