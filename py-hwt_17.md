# 12 日志记录和异常处理

本章涵盖

+   将日志记录到文件

+   正确格式化日志

+   处理异常

+   抛出异常

当我们将应用程序移入生产环境时，我们暂时“失去”了对产品的控制；我们必须依赖产品本身的行为。如果我们开发阶段非常小心，我们可能非常幸运地拥有一个完美的产品，没有任何错误。然而，这种情况几乎从未发生过。因此，我们应该知道，各种问题，如我们的 Web 应用程序的不寻常流量，都可能发生。如果出现任何问题，我们不要惊慌；我们开始解决问题的过程。

有时，我们没有机会与报告问题的用户交谈，即使我们有，他们提供的信息也可能相当有限，这并不能帮助我们识别潜在的问题。幸运的是，因为我们预计我们的产品可能会出现问题，我们的应用程序记录了用户的活动和相关应用程序事件，这使得我们能够研究事情可能出错的地方。这些日志记录在通过持续监控其性能使我们的产品平稳运行方面发挥着至关重要的作用。由于日志记录非常有用，我们应该在开发期间将其集成到我们的应用程序中。同时，由于用户输入，我们应该预料到会发生特定的异常。例如，有人试图获取一个除以零的结果，这会导致 ZeroDivisionError 异常；我们应该正确处理这个异常，以便应用程序可以继续运行。在本章中，我们研究日志记录和异常处理。

## 12.1 我如何使用日志记录来监控我的程序？

软件开发中最令人沮丧的事情可能是调试一个无法重现的问题。如果你足够幸运，你可能会有一些不太懂技术的最终用户的各种轶事描述。然而，这些描述可能没有意义，因为表面上相同的问题可能有多个根本原因。因此，常识告诉我们，在将应用程序交给最终用户之前，你应该正确设置日志记录来监控应用程序的性能。当用户在应用程序的特定模块中遇到任何问题时，你可以提取相关的日志信息，解决问题应该会花费更少的时间。本节介绍了 Python 中日志记录的基本功能。

### 12.1.1 创建 Logger 对象以记录应用程序事件

在 Python 中，一切皆对象，因此我们使用对象来记录应用程序事件并不令人惊讶。具体来说，Logger 对象为我们执行日志记录。在本节中，你将了解创建 Logger 对象的最佳实践。

在标准的 Python 库中，logging 模块提供了日志记录功能。此模块包含 Logger 类，该类的构造函数接受一个名称来创建一个实例对象：

```
import logging

logger_not_good = logging.Logger("task_app")
```

这段代码片段创建了一个 `Logger` 对象。但你可能想知道为什么我称这个日志记录器为 `logger_not_good`？在解释之前，先看看创建 `Logger` 对象的正确方法：

```
logger_good = logging.getLogger("task_app")
```

在这里，我们通过提供日志记录器的名称来调用 `getLogger` 函数。我们应该使用 `getLogger` 而不是调用构造函数的原因是我们想要一个共享的 `Logger` 类实例来处理日志记录。更具体地说，在一个应用程序或模块中，我们可能想在多个地方检索日志记录器。如果我们使用构造函数，最终会得到多个不同的日志记录器，就像这个例子中所示：

```
logger0 = logging.Logger("task_app")
logger1 = logging.Logger("task_app")
logger2 = logging.Logger("task_app")

assert logger0 is not logger1
assert logger1 is not logger2
assert logger0 is not logger2     ❶
```

❶ 你可以通过使用 AND 操作将这些比较组合成一个单独的比较。

你必须分别配置这些日志记录器（我在第 12.2 节中讨论了配置），确保它们有相同的配置，以便它们可以正常工作。没有理由你应该为同一个模块使用多个日志记录器；只有一个日志记录器应该完成这项工作。正如这个例子所示，使用 `getLogger` 确保我们总是检索到相同的日志记录器：

```
logger0_good = logging.getLogger("task_app")
logger1_good = logging.getLogger("task_app")
logger2_good = logging.getLogger("task_app")

assert logger0_good is logger1_good is logger2_good
```

使用 `is` 比较可以知道，无论你调用多少次 `getLogger`，日志记录器都是相同的。当它是同一个日志记录器时，你可以配置一次，在整个应用程序执行的生命周期中，它将以相同的方式表现。

作为最佳实践，如果你在应用程序中的每个模块创建模块级别的日志记录器，我建议你通过运行 `logging.getLogger (__name__)` 来创建日志记录器。`__name__` 是一个用于模块名的特殊属性。例如，当你将模块命名为 `taskier.py` 时，该模块的 `__name__` 属性是 `taskier`。

可维护性 总是使用 `getLogger` 来获取你的模块或应用程序的相同日志记录器。对于模块级别的日志记录器，最好使用 `getLogger (__name__)` 来获取日志记录器。

### 12.1.2 使用文件存储应用程序事件

在所有前面的章节中，我几乎总是使用 `print` 函数来显示特定代码片段执行期间的重要消息。假设我们想在任务管理应用程序中创建一个用户创建任务的日志。下面的列表显示了代码的简化版本。

列表 12.1 使用 `print` 创建日志

```
class Task:
    def __init__(self, title):
        self.title = title

    def remove_from_db(self):
        # operations to remove the task from the database
        task_removed = True
        return task_removed

task = Task("Laundry")
if task.remove_from_db():
    print(f"removed the task {task.title} from the database")
```

我们可以在任务成功移除后打印一条消息。但这种方法只能在活跃的编码阶段工作，因为打印的消息会显示在 Python 控制台中。当你提交应用程序进行生产时，几乎不可能以连续的方式监控打印消息。因此，一个可持续的方法是使用永久介质存储应用程序事件：文件。在本节中，我将向你展示如何将事件发送到文件。

注意 当你在文件中存储事件时，你可以多次检查这些事件；因此，你的方法是可以持续的。相比之下，如果你使用 `print` 函数，事件将被发送到控制台，当控制台关闭时，你会丢失记录的信息。

我们可以将负责记录所有内容的记录器视为一个整体。因此，要记录文件中的事件，我们必须向记录器提供特定的配置，这通过设置 *处理器* 来实现。日志模块包含一个名为 FileHandler 的类；我们可以使用这个类来指定记录器应保存事件的文件，如下一列表所示。

列表 12.2 向记录器添加文件处理器

```
logger = logging.getLogger(__name__)

file_handler = logging.FileHandler("taskier.log")    ❶

logger.addHandler(file_handler)                      ❷
```

❶ 指定文件处理器

❷ 将处理器添加到记录器

如列表 12.2 所示，我们指定所有记录都应发送到 taskier.log 文件，并通过调用 addHandler 方法将文件与记录器关联起来。值得注意的是，运行此代码后，您应该看到当前目录中存在 taskier.log 文件。现在记录器知道记录的保存位置，我们准备检查下一列表中日志的工作方式。

列表 12.3 将记录写入日志文件

```
task = Task("Laundry")
if task.remove_from_db():
    logger.warning(f"removed the task {task.title} from the database")
```

在此代码片段中，我们通过调用 logger.warning 来写入警告记录。如果我们打开 taskier.log 文件，我们应该能够看到这条记录。

PEEK 每条日志消息都是一个日志记录，它是 LogRecord 类的实例。第 12.2.3 节讨论了日志记录的格式化。

如果您更喜欢程序化的方式来查看记录，请运行以下代码。您知道如何读取文本文件（第 11.1 节），对吧？请注意，我编写了一个函数来检查文件内容，因为我们将在以后多次检查日志文件，因此有一个这样的函数很有帮助：

```
def check_log_content(filename):
    with open(filename) as file:
        return file.read()

log_records = check_log_content("taskier.log")
print(log_records)

# output: removed the task Laundry from the database
```

提示：使用 with 语句打开文件，以便它可以自动关闭文件。

如您所见，我们读取了整个文件，内容与我们预期相符：一条关于从数据库中删除任务的记录。

### 12.1.3 向记录器添加多个处理器

在第 12.1.2 节中，我们看到了如何向记录器添加文件处理器，以便将日志记录发送到文件。记录器可以有多个处理器，我们将在本节中讨论这一点。

除了文件处理器之外，日志模块还提供了流处理器，可以在交互式控制台中记录记录。在软件开发过程中，我们可以使用文件来保存日志记录以供以后参考，但在此同时，我们可以向记录器添加一个流处理器，以便我们可以在控制台中查看记录，从而实现实时反馈，如下所示。这样，我们就不需要打开或读取日志来检索记录。

列表 12.4 使用记录器与流处理器

```
stream_handler = logging.StreamHandler()

logger.addHandler(stream_handler)

logger.warning("Just a random warning event.")
# output the following: Just a random warning event.
```

我们调用 StreamHandler 构造函数来创建一个流处理器并将其添加到记录器中。当我们向记录器发送警告日志记录时，这条消息会在控制台中打印出来。同时，我们可以检查相同的记录器是否也记录了我们之前添加的文件处理器中的消息：

```
log_records = check_log_content("taskier.log")

print(log_records)
# output the following lines:
removed the task Laundry from the database
Just a random warning event.
```

如您所见，日志文件记录了与流处理器相同的事件。请注意，日志文件中记录了我们之前输入的内容。

对于日志记录器，你可以设置多个文件处理器和流处理器。实际上，你可以为日志记录器设置多个文件处理器。假设你想要为备份目的创建两个重复的日志文件。你可以为每个日志文件设置两个文件处理器。此外，你可以为处理器设置不同的级别（如第 12.2.2 节所述），从而更精细地控制处理器，以捕获哪些类型的日志记录。

在大多数情况下，我们只需要使用流处理器和文件处理器。但在某些特定用例中，其他几种处理器可能很有用。尽管我不会详细讨论它们，因为它们不常使用，但了解它们的存在是好的（见 [`mng.bz/E0pD`](http://mng.bz/E0pD)）。

如图 12.1 所示，我们可以将不同类型的处理器附加到日志记录器上。我已经介绍了流处理器和文件处理器。一些值得注意的处理器包括 SMTP 处理器，可以将日志记录作为电子邮件发送；HTTP 处理器，可以通过 HTTP GET 或 POST 请求将日志记录发送到 Web 服务器；以及队列处理器，可以将日志记录发送到队列，例如在另一个线程中的队列。

![CH12_F01_Cui](img/CH12_F01_Cui.png)

图 12.1 常见处理器可以附加到日志记录器上。当我们创建日志记录器时，我们可以实例化各种处理器并将它们附加到日志记录器上。这些处理器有其各自预定的用途。

### 12.1.4 讨论

我们应该使用文件来记录重要的应用程序事件，这样我们就可以定位到解决任何出现问题的必要信息。在开发阶段，将流处理器设置到日志记录器中会有所帮助，这样你就可以实时在控制台上查看日志记录。

### 12.1.5 挑战

约翰最近开始将日志记录集成到他的项目中。他知道他可以通过调用 logging.getLogger(__name__) 来检索模块使用的日志记录器。他运行了列表 12.2 中的代码，为日志记录器添加了一个文件处理器。如果他多次运行代码，日志记录器会有多个文件处理器，尽管这些文件处理器都指向同一个文件。当他记录任何事件时，文件会有重复的记录。他应该如何更新列表 12.2 中的代码，以便只添加一次文件处理器？如果他确实为日志记录器设置了多个处理器，他应该如何移除它们？

提示 1 日志记录器有一个名为 hasHandlers 的方法，你可以使用它来检查日志记录器是否有处理器。如果日志记录器没有任何处理器，你可以添加一个处理器。

提示 2 你可以将日志记录器的处理器保存为列表对象，并且你可以清空列表，这样处理器就会从日志记录器中移除。

## 12.2 我应该如何正确保存日志记录？

根据应用程序的大小，在一段较长的时间内，日志文件可能会积累许多记录，数量可能达到数千或数百万。检查这些记录以找到所需信息可能真的非常痛苦。为了演示目的，我在 12.1 节中使用了简单的消息作为日志记录。然而，对于一个任务管理应用程序，你可能会看到一些这样的记录：

```
-- app is starting
-- created a new task Laundry
-- removed the task from the database
-- successfully changed the tags for the task
-- updated the task's status to completed
-- FAILED to change the task's status!!!
```

如你所见，由于记录的格式化（前导两个短横线）最少，很难找到报告问题的潜在记录。幸运的是，我们可以对日志记录进行分类和格式化，以包含更多信息，使我们的调试体验不那么痛苦。在本节中，我将向你展示如何通过关注使用不同的日志级别来正确保存日志记录，并展示如何对日志记录进行格式化以提高可读性。

### 12.2.1 使用级别对应用程序事件进行分类

软件中并非所有问题都具有相同的优先级。有些问题需要立即修复，而有些则可以稍后处理。我们可以将相同的逻辑应用到我们的日志系统中。通过使用不同的日志级别，我们可以突出显示问题的紧迫性/重要性。在 12.3 节中，我们调用 logger.warning 来写入一个警告级别的记录。正如本节所讨论的，警告级别之上还有多个级别，你将学习如何文件处理程序和日志与级别一起工作。

在 Python 的日志模块中，我们有五个级别（DEBUG、INFO、WARNING、ERROR 和 CRITICAL）以及一个基本级别（NOTSET），其数值为 0，通常不使用。每个级别都有一个数值，数值越高，问题越严重。图 12.2 显示了这些级别以及关于每个级别应捕获哪些记录的一般指南。

![CH12_F02_Cui](img/CH12_F02_Cui.png)

图 12.2 不同用途的五个日志级别。有五个日志级别——DEBUG、INFO、WARNING、ERROR 和 CRITICAL，它们的严重性依次增加。

这五个级别在日志模块中被定义为整数常量；它们的数值从 10 到 50，以 10 为增量。如图 12.1 所示，这些级别旨在用于不同的目的，当你使用这些级别时，应遵守这些指南。但我还没有讨论如何使用这些级别。

这些级别的第一个用途是设置记录器的级别。除了文件处理程序属性外，记录器还有一个重要的属性，称为级别。当我们设置记录器的特定级别，如 INFO 时，所有 INFO 级别或更严重（意味着 WARNING、ERROR 和 CRITICAL）的日志记录都将被记录器捕获。让我们看看它是如何工作的：

```
logger = logging.getLogger(__name__)
logger.setLevel(logging.WARNING)

print(logger.level, logging._levelToName[logger.level])  ❶
# output: 30 WARNING
```

❶ 获取级别的名称

在这个代码片段中，我们将记录器设置为 WARNING 级别，当我们检查记录器的级别时，它确实是 WARNING。当记录器设置为 WARNING 级别时，我们期望只有警告、错误和关键消息会被记录器捕获。我们可以在下面的列表中观察到这种效果。

列表 12.5 在不同级别记录记录

```
def logging_messages_all_levels():
    logger.critical("--Critical message")
    logger.error("--Error message")
    logger.warning("--Warning message")
    logger.info("--Info message")
    logger.debug("--Debug message")

logging_messages_all_levels()

log_records = check_log_content("taskier.log")
print(log_records)

# output the following lines:
removed the task Laundry from the database
Just a random warning event.
--Critical message
--Error message
--Warning message
```

如列表 12.5 所示，我们发送了五条消息，每条消息对应五个级别。从打印输出中，你可以看到 INFO 和 DEBUG 消息没有被记录在日志文件中，因为记录器被设置为 WARNING 级别。

如你可能已经注意到的，我们使用 `logger.critical` 发送关键消息，`logger.error` 发送错误消息，等等。了解这些方法很重要，因为我们可以创建不同级别的记录。级别设置直接决定了记录器将如何捕获记录。文件处理器也可以接受级别设置，如下一节所述。

### 12.2.2 设置处理器级别

级别的另一种用途是设置处理器的级别。当我们设置记录器的级别时，该级别适用于记录器级别，这并不总是期望的。记录器可以有多个处理器，我们可能需要将这些处理器应用于不同的级别，以便它们可以在指定的级别保存记录。本节讨论了这种用法。

让我们以文件处理器为例。假设我们的任务管理应用程序有两个日志文件，一个记录 WARNING 级别及以上的记录，另一个只记录 CRITICAL 记录。下一个列表显示了可能的实现。

列表 12.6 为单个文件处理器设置级别

```
logger.setLevel(logging.DEBUG)                  ❶

handler_warning = logging.FileHandler("taskier_warning.log")
handler_warning.setLevel(logging.WARNING)       ❷
logger.addHandler(handler_warning)

handler_critical = logging.FileHandler("taskier_critical.log")
handler_critical.setLevel(logging.CRITICAL)     ❸
logger.addHandler(handler_critical)

logging_messages_all_levels()

warning_log_records = check_log_content("taskier_warning.log")
print(warning_log_records)
# output the following lines:
--Critical message
--Error message
--Warning message

critical_log_records = check_log_content("taskier_critical.log")
print(critical_log_records)
# output the following line:
--Critical message
```

❶ 将记录器的级别设置为 DEBUG

❷ 在 WARNING 级别添加处理器

❸ 在 CRITICAL 级别添加处理器

如列表 12.6 所示，我们首先将记录器的级别设置为 DEBUG，这允许记录器捕获 DEBUG 级别或以上的任何消息。为了展示我们如何在处理器级别自定义级别，我在记录器中添加了两个文件处理器，一个在 WARNING 级别，另一个在 CRITICAL 级别。

在我们以所有级别记录多个消息之后，我们发现每个文件都捕获了其指定级别的记录。`taskier_critical.log` 文件只有一个 CRITICAL 记录，而 `taskier_warning.log` 文件有 WARNING、ERROR 和 CRITICAL 消息。

### 12.2.3 为处理器设置格式

在上一节中，你学习了如何初始化一个记录器，并使用文件处理器和所需的记录级别来配置记录器。另一个重要的配置是格式化记录。没有适当的格式化，很难定位问题。格式化记录记录的目标是突出每个记录中的关键信息，例如事件的时间和消息的级别。

尽管我们本可以继续配置一个文件处理器来进行格式化，但我们必须读取日志文件以检索日志记录，这对于教程目的来说有些不便。因此，我们将使用流处理器。流处理器将日志记录输出到交互式控制台，这使得查看结果更加容易（见以下列表）。

列表 12.7 为流处理器格式化日志记录

```
import logging

logger = logging.getLogger(__name__)              ❶
logger.setLevel(logging.DEBUG)                    ❶

logger.handlers = []                              ❷

formatter = logging.Formatter("%(asctime)s [%(levelname)s] - 
➥ %(name)s - %(message)s")                       ❸

stream_handler = logging.StreamHandler()
stream_handler.setLevel(logging.DEBUG)
stream_handler.setFormatter(formatter)            ❹
logger.addHandler(stream_handler)

def log_some_records():
    logger.info("App is starting")
    logger.error("Failed to save the task to the db")
    logger.info("Created a task by the user")
    logger.critical("Can't update the status of the task")

log_some_records()

# output the following lines:
2022-05-18 10:45:00,900 [INFO] - __main__ - App is starting
2022-05-18 10:45:00,907 [ERROR] - __main__ - Failed to save the 
➥ task to the db
2022-05-18 10:45:00,912 [INFO] - __main__ - Created a task by the user
2022-05-18 10:45:00,917 [CRITICAL] - __main__ - Can't update the 
➥ status of the task
```

❶ 获取记录器并设置级别

❷ 移除之前设置的处理器

❸ 创建一个格式化器

❹ 使用格式化器配置处理器

如列表 12.7 所示，logging 模块有一个 Formatter 类，我们可以用它来创建一个用于格式化的实例。请注意，格式化器使用%样式而不是 f-strings（第 2.1 节），这是根据类的要求。本质上，格式化器应包括事件记录的时间、记录的级别和消息。还包括模块的名称也很有用——在我们的例子中是 __main__ 模块，因为我们是在交互式控制台中运行的。

从打印记录中可以看出，日志的可读性得到了显著提高。由于记录中包含了级别，我们更容易关注记录，例如 ERROR 和 CRITICAL。同时，我们还有事件的日期和时间戳，我们可以使用它们将事件与我们的应用程序之外的相关事件相关联。例如，如果我们看到午夜有很多错误，那是因为服务器在那个时间正在维护吗？

可读性 总是格式化日志记录，以便更容易定位相关问题。

### 12.2.4 讨论

到目前为止，你应该已经很好地理解了 Python 中日志记录的工作方式。图 12.3 展示了日志记录的一般工作流程。

![CH12_F03_Cui](img/CH12_F03_Cui.png)

图 12.3 日志记录的一般过程。第一步是通过调用 getLogger 获取记录器。然后（可选）我们可以设置记录器的级别。要记录文件中的记录，我们应该向记录器添加一个文件处理器。我们可以调用相应的方法来记录特定级别的消息。

我们应该清楚五个级别的含义，并按预期的方式使用它们。例如，如果某些功能对于软件的正常执行至关重要，那么当它们出错时，你应该将它们记录为 CRITICAL。因为记录器只能记录等于或高于设置级别的消息，如果我们想有更全面的日志记录，那么将记录器的级别设置为 INFO 或 DEBUG 非常重要，这样就可以捕获更多记录。

### 12.2.5 挑战

约翰是一个新项目中的事件日志记录员。他已经意识到他可以同时设置记录器和处理器的级别。假设记录器的级别是 WARNING，而处理器的级别是 DEBUG。如果他调用 logger.info("It's an info message.")会发生什么？处理器会捕获这个记录吗？

提示 在记录器将消息发送到处理器之前，会检查消息是否与记录器的级别匹配。

## 12.3 我该如何处理异常？

在第 2.2 节中讨论如何将字符串转换为获取其底层数据时，你了解到一些字符串代表数字（例如 "1" 和 "2"），并且我们可以使用这些字符串调用 int 构造函数来获取这些整数值。假设我们的任务管理应用有一个处理字符串数据的函数，它代表存储在文本文件中的任务的一行数据。为了简单起见，假设一个任务只有标题和紧急程度作为其属性：

```
from collections import namedtuple
Task = namedtuple("Task", ["title", "urgency"])  ❶
task_text0 = "Laundry,3"

def process_task_string0(text):
    title, urgency_str = text.split(",")         ❷
    urgency = int(urgency_str)
    task = Task(title, urgency)
    return task

processed_task0 = process_task_string0(task_text0)

assert processed_task0 == Task(title='Laundry', urgency=3)
```

❶ 创建一个命名元组类

❷ 解包创建的列表对象

在这个代码片段中，我们定义了 process_task_string0 来处理文本数据并创建 Task 类的实例。一切看起来都很正常。但如果文本被损坏，比如 Laundry,3#，会发生什么呢？让我们试试看：

```
task_text1 = "Laudry,3#"
processed_task1 = process_task_string0(task_text1)
# ERROR: ValueError: invalid literal for int() with base 10: '3#'
```

我们不能通过调用 int("3#") 将 3# 转换为有效的整数，这会导致 ValueError 异常。

在许多情况下，我们不能假设事情会像我们预期的那样进行，尤其是在处理需要特定输入才能工作的代码块时。例如，int 构造函数需要一个整数或表示整数值的字符串。在这种情况下，我们应该在开发阶段处理潜在的 ValueError 异常，以防止错误在运行时停止我们的应用程序。本节讨论了 Python 中异常处理的关键方面。

### 12.3.1 使用 try...except... 处理异常

当发生 ValueError 等异常时，你的应用程序会停止运行（除非本节讨论的异常被处理）。这种现象——当软件突然停止执行时——通常被称为 *崩溃*。软件可以通过不同的方式崩溃，其中一些是软件本身无法控制的，例如当计算机内存不足时。当我们预期运行一段代码可能会引发特定的异常时，例如，我们应该通过正确处理异常来考虑这种可能性，以防止应用程序崩溃。在本节中，我们将看到异常处理的基本代码块。

*异常* 或 *错误* 是所有编程语言中的一个通用概念。在 Python 中处理异常的标准方式是使用 try...except... 块。许多其他语言使用 try...catch... 块。图 12.4 显示了 try...except... 语句的一般工作流程。

![CH12_F04_Cui](img/CH12_F04_Cui.png)

图 12.4 try...except 语句的工作流程。我们将可能引发异常的代码包含在 try 子句中。当引发此类异常时，except 子句将被执行，执行将移动到语句外的代码。如果执行 try 子句中的代码时没有引发异常，Python 将跳过 except 子句。

如图 12.4 所示，Python 试图执行 try 子句中的代码。如果一切顺利，它将跳过 except 子句并继续执行 try...except 语句之外的代码。如果发生异常，except 子句将被执行，并且 try 子句中引发异常之后的任何代码也将被跳过。下一个列表显示了 try...except...是如何工作的示例。

列表 12.8 在函数中使用 try...except

```
def process_task_string1(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
    except:
        print("Couldn't cast the number")
        return None
    task = Task(title, urgency)
    return task
```

注意：不要使用裸 except 语句。参见 12.3.2 节。

在列表 12.8 中，process_task_string1 函数包含了 try...except...语句。具体来说，在 try 子句中，我们包含了可能引发异常的代码——在这种情况下，将 urgency_str 转换为整数。作为一个重要的注意事项，我们不希望 try 子句中包含大量代码，因为这会使我们难以知道哪些代码可能导致异常。

可读性：try 子句应仅包含可能引发异常的代码。

为了简单和演示目的，except 子句中包含了调用 print 函数。重要的是要知道，只有当捕获到异常时，except 子句才会被执行。我们可以在以下代码片段中观察到这种效果：

```
processed_task1 = process_task_string1(task_text1)
# output: Couldn't cast the number

assert processed_task1 is None
```

我们在 except 子句中返回 None，并且可以通过比较 processed_task1 与 None 来验证它。如果 try 子句的执行没有引发任何异常，except 子句将被跳过，并且 try...except...语句之外的代码将继续执行：

```
processed_task0 = process_task_string1(task_text0)

assert processed_task0 == Task(title='Laundry', urgency=3)
```

问题：你认为在这个例子中，使用自定义类对象而不是像 Task 这样的命名元组类进行比较是否可行？

如你所见，当 task_text0 包含构建 Task 类实例所需的数据时，一切都会像 process_task_string0 函数中那样正常工作，就像 try...except...语句在 process_task_string1 中不存在一样！

### 12.3.2 在 except 子句中指定异常

在列表 12.8 中，except 子句通过关键字本身使用裸 except。然而，我不推荐这种用法。相反，except 子句允许我们指定在子句中处理的异常。正如本节所述，我们应该明确指出要捕获的异常。

指定异常是必要的；否则，裸 except 子句将捕获所有异常，甚至是你不期望的异常。假设我们有一个待处理的任务，在将紧急程度转换为级别后需要更新：

```
def process_task_string2(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        pending_task.urgency = urgency
    except:
        print("Couldn't cast the number")
        return None
    task = Task(title, urgency)
    return task
```

注意：我们通常尽量减少 try 子句中的代码。我为了教学目的添加了一行会导致异常的额外代码，以说明我们可能需要处理多个异常。

前面的 try 子句中有一行额外的代码：pending_task.urgency = urgency。你可能已经意识到，这段代码会导致 NameError 异常，因为我们从未定义过具有此名称的变量，它也不在任何命名空间中可用。在以下代码片段中观察这一效果：

```
pending_task.urgency = 3
# ERROR: NameError: name 'pending_task' is not defined
```

因此，当我们调用 process_task_string2 时，我们可能会有 ValueError 和 NameError 异常，裸 except 将无差别地处理这两个异常：

```
process_task_string2("Laundry,3")
# output: Couldn't cast the number
```

我们应该预期 task_text0 能够无任何问题地被处理，并且我们应该得到一个转换后的 urgency 级别为 3。但是打印信息表明数字无法转换，这表明转换过程中可能存在问题。

为了避免歧义，永远不要使用裸 except；相反，要明确指定异常。在这种情况下，我们已经知道 ValueError 是可能的；因此，我们在 except 关键字后指定这个异常。如果 try 子句运行，并且引发了 ValueError 异常，这个子句将被执行，如下面的列表所示。

列表 12.9 指定异常

```
def process_task_string3(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        pending_task.urgency = urgency
    except ValueError:
        print("Couldn't cast the number")
        return None
    task = Task(title, urgency)
    return task
```

使用更新的函数，只有在捕获到 ValueError 异常时，代码才会显示打印信息：

```
process_task_string3("Laundry,3#")
# output: Couldn't cast the number
```

因为 int 构造函数无法将"3#"转换为整数，所以 ValueError 异常被按预期处理。注意，当我们用预期产生正确的 Task 实例的字符串调用此函数时，我们仍然应该看到 NameError，因为我们没有代码来处理它：

```
process_task_string3("Laudry,3")
# ERROR: NameError: name 'pending_task' is not defined
```

### 12.3.3 处理多个异常

我们知道代码是线性执行的，在执行 int(urgency_str)类型转换操作后，执行继续到 pending_task.urgency = urgency，这应该引发一个 NameError 异常。到目前为止，这个异常没有被处理。我们可以在 try...except...语句中处理多个异常。

我们有两种处理多个异常的方法。当异常不相关时，我们应该使用多个 except 子句，每个 except 处理一种不同的异常，如下面的列表所示。

列表 12.10 使用多个 except 子句

```
def process_task_string4(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        pending_task.urgency = urgency
    except ValueError:
        print("Couldn't cast the number")
        return None
    except NameError:
        print("You're referencing an undefined name")
        return None
    task = Task(title, urgency)
    return task
```

如列表 12.10 所示，我们通过添加一个额外的 except 子句来更新函数，该子句处理潜在的 NameError 异常。

注意：我们的代码包含这些看似“愚蠢”的错误是为了演示目的。其中一些错误与代码本身的质量有关，这些错误应该通过更改代码而不是处理异常来修复。

通过这次更新，我们可以验证这个异常是否被处理，如下面的打印信息所示：

```
process_task_string4("Laundry,3")
# output: You're referencing an undefined name
```

维护性：对于不相关的异常，使用单独的 except 子句。如果异常在语义上是相关的，可以使用单个 except 子句将它们分组。然而，如果你愿意，仍然可以单独处理这些异常。

除了使用多个 except 子句外，你还可以在单个 except 子句中指定多个异常来处理多个异常。下面的列表显示了示例。

列表 12.11 except 子句中的多个异常

```
def process_task_string5(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        pending_task.urgency = urgency
    except (ValueError, NameError):
        print("Couldn't process the task string")
        return None
    task = Task(title, urgency)
    return task
```

在这个例子中，我们将两个异常作为一个元组对象列在单个 except 子句中。这样，如果捕获到任一异常，相同的 except 子句将被执行：

```
process_task_string5("Laundry,3")            ❶
# output: Couldn't process the task string

process_task_string5("Laundry,3#")           ❷
# output: Couldn't process the task string
```

❶ 预期 NameError 异常。

❷ 预期 ValueError 异常。

我们尝试了两种不同的字符串，使用 "Laundry,3" 会引发 NameError 异常，而使用 "Laundry,3#" 会引发 ValueError 异常。请注意，当捕获到异常时，执行会跳转到 except 子句。在后一种情况下，当运行 int(urgency_str) 引发 ValueError 时，我们不会期望出现 NameError。

### 12.3.4 显示异常的更多信息

except 子句在捕获到指定的异常时处理该异常。在我之前使用的代码示例中，我已经打印出消息作为异常的反馈。但是，这些消息缺乏有关异常的详细信息，我可以向用户提供更具体的信息。

要获取捕获到的异常的更多信息，我们可以使用 except SpecificException as var_name 语法将异常分配给一个变量。我们可以更新我们的函数以利用此功能，如下一列表所示。

列表 12.12 从异常创建变量

```
def process_task_string6(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
 except ValueError as ex:
        print(f"Couldn't cast the number. Description: {ex}")
        return None
    task = Task(title, urgency)
    return task
```

如列表 12.12 所示，我们将捕获到的 ValueError 异常分配给 ex，以便我们可以在子句中使用这个变量。为了简单起见，我们将只打印出 ValueError 异常：

```
process_task_string6("Laundry,3#")
# output the following line:
Couldn't cast the number. Description: invalid literal 
➥ for int() with base 10: '3#'
```

从消息中，我们知道转换失败是因为 "3#" 不能转换为整数。请注意，我调用 print 函数是为了教学目的，显示异常的详细描述。对于前端应用程序，例如任务管理应用程序，我们可以显示一个 WARNING 消息来通知用户这个错误，他们可以相应地纠正它。

### 12.3.5 讨论

正确处理异常是提高用户应用体验的关键。我们不能忽视异常的后果；如果未正确处理，它们将使您的应用程序崩溃。因此，在应用程序的开发阶段，我们应该对可能出错代码保持谨慎。不要担心在代码中使用 try...except... 语句。尽管它们可能看起来会延长代码，但它们使应用程序更加健壮；即使发生异常，它们仍然可以运行，因为它们得到了适当的处理。

### 12.3.6 挑战

Bob 是一位经验丰富的程序员，他在代码中遵循最佳实践。他明白，当他编写 try...except... 语句时，他应该明确他正在处理的精确异常。存在许多种类的异常。他在开发阶段如何找出适用于特定用例的适当异常呢？例如，在列表 12.9 中，他如何知道需要处理可能的 ValueError 异常？

提示：除了在官方 Python 文档中查找有关异常的信息外，您还可以运行可能存在问题的代码以查看您正在获取哪些异常；然后您可以相应地处理它们。

## 12.4 如何在异常处理中使用 else 和 finally 子句？

在 Python 中处理异常的最基本形式是使用 try...except... 语句。这个语句由一个 try 子句和至少一个 except 子句组成。以下示例是列表 12.12 的一部分：

```
try:
    urgency = int(urgency_str)
except ValueError as ex:
    print(f"Couldn't cast the number. Description: {ex}")
    return None
task = Task(title, urgency)
```

我们知道代码 task = Task(title, urgency) 在 try...except... 语句之后运行。值得注意的是，except 子句包含一个返回语句（return None）。如果我没有包含它，由于在 except 子句中没有定义 urgency，运行 task = Task(title, urgency) 将会引发 UnboundLocalError 异常。但我们知道，代码 task = Task(title, urgency) 仅在 try 子句中的代码没有引发异常时才相关。有没有更好的方法来明确我们只想在没有异常的情况下运行某些代码？这个问题引出了下一节的主题：向 try...except... 语句添加 else 子句。12.4.2 节讨论了 finally 子句，这是完整 try...except... 语句中的另一个可选组件。

### 12.4.1 使用 else 继续在 try 子句中的代码逻辑

在 12.3 节中，我提到最小化 try 子句的长度是至关重要的，只包含可能引发异常的代码。当 try 子句完成执行后，Python 将运行 try...except... 语句之后的代码。然而，语句之后的代码只有在 try 子句中的代码没有引发任何异常时才有意义。为了实现这个功能，我们应该在 try 和 except 子句之上使用 else 子句。

在 try...except... 语句中，try 关键字意味着我们将尝试执行可能引发异常的代码，而 except 关键字意味着我们将处理我们捕获到的异常。那么术语 else 呢？这个名字可能听起来有些令人困惑。（还有什么 *else*？）为了理解它，我们必须承认整个 try...except...else... 语句的目的是处理异常。更具体地说，一个目标就是捕获这样的异常。因此，如果我们能够捕获异常，我们将处理它；否则，我们将继续执行。else 子句负责“否则”部分的工作。下面的列表显示了示例。

列表 12.13 向 try...except 语句添加 else 子句

```
def process_task_string7(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
    except ValueError as ex:
        print(f"Couldn't cast the number. Description: {ex}")
        return None                                            ❶
    else:
        task = Task(title, urgency)
        return task
```

❶ 你可以省略这个可选的返回 None 语句。

如列表 12.13 所示，我们在 except 子句之后包含一个 else 子句。在 else 子句中，我们使用标题和紧急程度创建 Task 类（在 12.3 节开头定义）的实例对象。如果我们没有 ValueError 异常，我们应该期望获得一个实例对象：

```
processed_task7 = process_task_string7("Laundry,3")

assert processed_task7 == Task("Laundry", 3)
```

如此代码片段所示，我们获得了 Task 类的实例类，这表明 else 子句中的代码执行成功。当引发 ValueError 异常时会发生什么？观察结果：

```
processed_task = process_task_string7("Laundry,3#")
# output the following line:
Couldn't cast the number. Description: invalid literal for 
➥ int() with base 10: '3#'

print(processed_task)
# output: None
```

首先要注意的是，异常处理子句执行是因为捕获到的`ValueError`异常。另一件要注意的事情是，调用`process_task_string7`函数的返回值是`None`，这表明当异常处理子句运行并返回`None`时，else 子句中的代码并没有执行。

### 12.4.2 使用 finally 子句清理异常处理

正如你在 12.4.1 节中看到的，except 和 else 子句中只有一个会运行。如果 try 子句抛出异常，except 子句（处理异常）会运行；如果 try 子句没有抛出异常，else 子句会运行。然而，有时我们有一些无论异常状态如何都希望运行的代码。例如，在处理任务字符串的函数中，我们可能希望通知用户处理已完成，无论是否成功。这正是 finally 子句所能完成的任务，正如我们将在本节中看到的那样。图 12.5 提供了异常处理中四个可能子句的图形概述。

![CH12_F05_Cui](img/CH12_F05_Cui.png)

图 12.5 完整的 try...except...else...finally...语句中的四个子句。try 子句包括可能抛出异常的代码。except 子句包括处理可能异常的代码。else 子句仅在未抛出异常的情况下运行。finally 子句在 except 子句或 else 子句之后运行。

如其名称所示，finally 子句应该放在 try...except...语句的末尾（图 12.5）。如果你使用 else 子句，finally 子句应该跟在其后；否则，它跟在 except 子句后面。无论异常抛出的状态如何，finally 子句中的代码都会执行。下面的列表展示了 finally 是如何通过继续处理存储任务数据的字符串的例子来工作的。

列表 12.14 在 try...except 语句中使用 finally 子句

```
def process_task_string8(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
    except ValueError as ex:
        print(f"Couldn't cast the number. Description: {ex}")
        return None
    else:
        task = Task(title, urgency)
        return task
    finally:
        print(f"Done processing text: {text}")
```

在列表 12.14 中，我们将 finally 子句添加到 try...except...语句中。为了简单起见，我们打印出一个消息，显示处理已完成。这个 finally 子句应该在是否抛出`ValueError`异常的情况下都运行：

```
task_no_exception = process_task_string8("Laundry,3")
# output the following line:
Done processing text: Laundry,3

task_exception = process_task_string8("Laundry,3#")
# output the following lines:
Couldn't cast the number. Description: invalid literal for int() 
➥ with base 10: '3#'
Done processing text: Laundry,3#
```

在对`process_task_string8`函数的两次调用中，我们可以看到 finally 子句通过打印 f-string 消息来执行。你可能想知道使用 finally 子句的目的是什么。如果它无论异常状态如何都会运行，为什么我们不将其放在 try...except...语句之外？因为我们知道代码通常按线性方式执行，通过将其放在语句之外，我们保证它将跟随 except 或 else 子句。

如你所注意到的，我使用了“通常”这个词，因为 finally 子句有一个不典型的规则。如果 try 子句遇到 break、continue 或 return 语句，finally 子句会在执行 break、continue 或 return 语句之前运行。这个规则是必要的，以确保 finally 子句中的代码执行，因为在典型场景中，这些语句会结束当前执行并跳过剩余的代码。我们可以在以下示例中观察到这种效果：

```
def process_task_string9(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        task = Task(title, urgency)
        return task
    except ValueError as ex:
        print(f"Couldn't cast the number. Description: {ex}")
        return None
    finally:
        print(f"Done processing text: {text}")

task = process_task_string9("Laundry,3")
# output: Done processing text: Laundry,3

assert task == Task("Laundry", 3)
```

如代码片段所示，我们在 try 子句中包含了一个返回语句。与其它场景不同，返回语句会立即结束函数的执行。在这里，我们看到在 finally 子句中调用了 print 函数，这支持了我们之前的观点，即 finally 子句无论异常状态如何都会执行，即使 try 或 except 子句中包含返回语句。因为 finally 子句无论是否抛出异常都会执行，所以我们经常在处理共享资源，如文件和网络连接时使用 finally 子句。我们希望在 try 子句中完成所需操作（或抛出异常）的情况下，都能在 finally 子句中释放这些资源。

### 12.4.3 讨论

在异常处理功能的四个子句中，你应该始终使用 try 和 except，因为它们构成了处理异常的基础。try 子句“尝试”执行代码，因为它可能会抛出异常，而 except 子句则捕获并处理这些异常。尽管 else 和 finally 子句是可选的，但它们有自己的用例，你应该了解。

### 12.4.4 挑战

我们知道，在 finally 子句存在的情况下，如果 try 子句中包含返回语句，它仍然会在 try 子句中的返回语句之前运行 finally 子句中的代码。以下示例中调用 process_ task_challenge 函数的返回值是什么？

```
def process_task_challenge(text):
    title, urgency_str = text.split(",")
    try:
        urgency = int(urgency_str)
        task = Task(title, urgency)
        return task
    except ValueError as ex:
        print(f"Couldn't cast the number. Description: {ex}")
        return None
    finally:
        print(f"Done processing text: {text}")
        return "finally"

processed = process_task_challenge("Laundry,3")
print(processed)
```

提示：因为 finally 子句中的代码在 try 子句中的返回语句之前运行，所以它会立即结束函数，因为 finally 子句本身包含一个返回语句。try 子句中的返回语句将被跳过。

## 12.5 如何使用自定义异常类抛出有信息的异常？

当我们学习用 Python 编程时，会犯各种各样的错误。一些错误是由于语法错误造成的，比如在 if...else...语句中缺少冒号。当我们对所有语法有了基本理解后，可能会遇到其他错误，这些错误主要与从语义或逻辑角度正确使用特定功能有关。正如在第 12.3 节和第 12.4 节中广泛使用的那样，ValueError 就是这样的错误。作为另一个例子，当我们尝试将一个数除以零时，我们会遇到 ZeroDivisionError：

```
int("3#")
# ERROR: ValueError: invalid literal for int() with base 10: '3#'

1 / 0
# ERROR: ZeroDivisionError: division by zero
```

在这两种情况下，错误消息不仅告诉我们具体的异常名称，还提供了错误描述，这有助于我们找出我们做错了什么。当我们为其他开发者创建库或包时，向用户显示适当的错误消息非常重要，这样他们才知道如何调试代码或处理异常。在本节中，你将学习如何使用自定义异常类引发信息丰富的异常。

### 12.5.1 使用自定义消息引发异常

到目前为止，我们已经看到了 Python 评估我们的代码时引发的异常。然而，我们还没有学习如何自己引发异常。在本节中，我将展示我们如何引发异常以及如何为异常提供自定义消息。

概念 当我们在代码中“产生”异常以指示某些问题时，我们说我们 *引发* 异常。一些其他语言使用 *throw* 来实现这个目的。

我一直在使用 *raise* 来表示某些代码产生了异常。不出所料，raise 是 Python 中引发异常的关键字。当我们运行以下代码到控制台时，我们也应该看到 traceback：

```
>>> raise ValueError
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError

>>> raise ZeroDivisionError
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError
```

我们通过使用格式 raise ExceptionClass 来引发异常。ValueError 和 ZeroDivisionError 是两个异常类。严格来说，当我们引发异常时，我们是在引发异常类的实例对象；因此，此示例的格式是 raise ExceptionClass() 的语法糖，其中 ExceptionClass() 创建了一个类的实例对象。

概念 在编程中，*语法糖* 指的是简单但执行与更复杂对应操作相同的用法。

同样，当我们处理异常时，我们正在处理异常类的实例。观察以下示例的效果：

```
try:
    1 / 0
except ZeroDivisionError as ex:
    print(f"Type: {type(ex)}")
print(f"Is an instance of ZeroDivisionError? 
➥ {isinstance(ex, ZeroDivisionError)}")

# output the following lines:
Type: <class 'ZeroDivisionError'>
Is an instance of ZeroDivisionError? True
```

如此例所示，我们知道 1 / 0 会引发 ZeroDivisionError 异常，并在 except 子句中处理它。从打印的消息中，我们知道引发的异常确实是 ZeroDivisionError 类的实例对象。

运行 raise ValueError 似乎没有用。如果你还记得，当我们调用 int("3#") 时，错误消息明确告诉我们这个异常的原因：ValueError: invalid literal for int() with base 10: ' 3#'。要向异常提供自定义消息，我们使用格式 raise ExceptionClass("custom message")。以下是一些示例：

```
raise ValueError("Please use the correct parameter.")
# ERROR: ValueError: Please use the correct parameter.

code_used = "3#"
raise ValueError(f"You used a wrong parameter: {code_used!r}")   ❶
# ERROR: ValueError: You used a wrong parameter: '3#'
```

❶ 使用 repr !r 转换来生成引号内的字符串

当我们向异常类构造函数提供自定义消息时，引发的异常会附带该消息，通知用户异常的详细信息。请注意，此消息应简短；我们不希望用一大段可能只会使他们困惑的描述来压倒用户。

可读性 当你向异常类提供自定义消息时，要简洁。

### 12.5.2 优先使用内置异常类

在我们讨论早期章节中的数据模型时，你在学习自定义类（第八章和第九章）之前，学习了内置数据类型，如 str（第二章）、list 和 tuple（第三章）。这种顺序的原因是内置数据类型是表示数据的最基本形式，所有 Python 程序员都很好地理解它们。我们可以将同样的哲学应用到异常上。当我们需要抛出异常时，我们更喜欢使用内置异常类型。

我们知道，异常是通过从异常类创建实例对象来引发的。因此，要使用内置异常类，我们需要了解最常见的那些。不要害怕不知道它们；每个学习编码的人都会犯各种错误，从而引发异常。你将逐渐学会你的代码中哪种异常与哪种错误相关联。图 12.6 提供了常见异常的概述。

![CH12_F06_Cui](img/CH12_F06_Cui.png)

图 12.6 常见的内置异常类。BaseException 类是所有其他异常类的超类。我们与之交互的大多数异常类都是 Exception 类的子类。

BaseException 是所有内置异常的基类，包括如 KeyboardInterrupt 和 SystemExit 这样的系统退出异常。一般来说，我们不应该从这个类继承来定义我们自己的自定义异常类；相反，我们应该使用 Exception 类（见 12.5.3 节）来避免捕获系统退出异常。我们遇到的一些常见异常类，如 ValueError 和 NameError，是 Exception 类的直接或间接子类。

虽然定义自定义异常类并不困难，但当我们想到抛出异常时，我们应该首先考虑内置异常类，因为它们更被普通开发者所熟知。考虑一个简单的例子：

```
class Task:
    def __init__(self, title):
        self.title = title
```

在这个代码片段中，我们定义了一个具有标题属性的任务类，该属性是一个字符串。目前，我们没有强制用户使用字符串对象来实例化任务类。如果我们确实想强制这一要求，我们可以在代码中包含类型检查，并在提供的参数不是字符串对象时抛出异常，如下一个列表所示。

列表 12.15 在构造函数中抛出异常的类创建

```
class Task:
    def __init__(self, title):
        if isinstance(title, str):
            self.title = title
        else:
            raise TypeError("Please instantiate the Task 
            ➥ using string as its title")

task = Task(100)
# ERROR: TypeError: Please instantiate the Task using string as its title
```

通过使用列表 12.15 中的内置 TypeError，我们使用户更容易理解他们为参数使用了错误的数据类型。

可读性：在抛出异常时，优先使用内置异常类，因为它们对用户来说更熟悉。

### 12.5.3 定义自定义异常类

当你创建自己的 Python 包时，如果内置的异常类不能满足你的需求，定义自定义异常类是很常见的。在本节中，我将向你展示定义自定义异常类的最佳实践。

如在第 12.5.2 节简要提到的，我们的自定义异常类应该继承自 Exception 类。对于自定义包，最佳实践是为您的包创建一个基本异常类，然后通过继承基本类创建额外的异常类。为您的包创建基本异常允许用户在需要时处理所有包的异常。

如果您需要定义自己的自定义异常类，请为您的包创建一个基本异常类，这些类应继承自基本类。假设对于任务管理应用，我们正在将其构建为一个其他开发者可以使用的包，以便他们可以使用 Task 类作为数据模型，通过使用不同的前端库来构建另一个应用。对于这个可能被命名为 taskier 的包，我们可以定义一个名为 TaskierError 的基本异常类：

```
class TaskierError(Exception):
    pass
```

在这个特定于包的基本异常类中，我们不需要有任何实现细节。我们可以简单地使用 pass 语句来满足语法要求。（类体不能为空。）

对于任务包，我们可以定义更具体的异常类。例如，我们可以允许用户从他们的电脑上传 CSV 文件以从多个任务中检索数据。以下列表定义了一个要求文件具有.csv 扩展名的异常。

列表 12.16 定义自定义异常类

```
class FileExtensionError(TaskierError):
    def __init__(self, file_path):
        super().__init__()
        self.file_path = file_path

    def __str__(self):
        return f"The file ({self.file_path}) doesn't appear to be a 
        ➥ CSV file."

# In another part of our package
from pathlib import Path

def upload_file(file_path):
    path = Path(file_path)
    if path.suffix.lower() != ".csv":
        raise FileExtensionError(file_path)
    else:
        print(f"Processing the file at {file_path}")
```

注意列表 12.16 中的两个重要事项：

+   *自定义异常类可以接受额外的实例化参数。* 这里，我们包括 file_path 参数（注意创建异常的消息是可选的），因为我们想向读者展示指定路径上的文件不是正确的格式。

+   *我们重写了* __str__ *方法。* 如您从第 8.4 节回忆起来，这个方法在我们打印实例对象时被调用。

在我们包的另一个部分，我们使用这个异常类。如前述代码所示，upload_file 函数检查文件的扩展名（第 11.5 节）并在扩展名不正确时引发异常。

当其他开发者使用我们的包时，他们可能会构建一个控件小部件，允许用户上传文件。他们的应用可能具有以下功能：

```
def custom_upload_file(file_path):
    try:
        upload_file(file_path)
    except FileExtensionError as ex:
        print(ex)
    else:
        print("Custom upload file is done.")

custom_upload_file("tasks.csv")   #A Calling the function with a CSV file
# output the following lines:
Processing the file at tasks.csv
Custom upload file is done.

custom_upload_file("tasks.docx")   #B Calling the function with a docx file
# output: The file at tasks.docx doesn't appear to be a CSV file.
```

在这个例子中，我们使用两种不同类型的文件调用自定义函数：CSV 文件和 Microsoft Word 文档文件。如您所见，当我们不使用正确的文件时，except 子句会捕获 FileExtensionError 并打印我们在 __str__ 类中实现的错误消息。

如果需要，我们可以在我们的包中定义额外的自定义异常类。例如，我们可以定义一个名为 FileFormatError 的异常类，用于文件不包含所需数据时使用。作为另一个例子，我们可以定义一个名为 InputArgumentError 的异常类，用于开发者在关键函数中使用错误的参数时使用。这两个类都应该继承自 TaskierError。图 12.7 显示了自定义包中异常类的层次结构。

![CH12_F07_Cui](img/CH12_F07_Cui.png)

图 12.7 自定义包中自定义异常类的层次结构。我们通过继承 Exception 类创建一个特定于包的基本异常类。从这个基类出发，我们可以定义多个异常类，以引发特定的异常。

### 12.5.4 讨论

虽然你可以定义自定义异常类来引发信息丰富的异常，但尽可能使用内置异常类。然而，如果你正在创建自定义包或库，你可能发现创建自己的自定义异常类来生成更具体的错误消息更有意义，从而帮助包的用户（开发者）调试问题。值得注意的是，你应该首先定义一个特定于包的基本异常类。这些自定义异常类的行为类似于常规的自定义类，如果需要，你可以覆盖特殊方法，如 __str__。

### 12.5.5 挑战

在列表 12.15 中，Task 类可以在其构造函数中引发 TypeError 异常。你能编写一些代码，通过使用 try...except...else...finally...语句来处理这个异常吗？

提示：你应该在 try 子句中调用构造函数，并处理可能出现的 TypeError 异常。

## 摘要

+   最佳实践是调用 getLogger 来检索你模块的记录器，这保证了你获得的是同一个记录器而不是创建多个。

+   为了长期存储目的，通常会将文件处理器附加到记录器上，以便将日志记录保存到文件中。

+   在开发阶段，显示日志在控制台中有助于调试。你还可以将流处理器添加到记录器中。

+   为了更好地跟踪日志记录的严重性，你应该将这些记录按不同级别进行分类：DEBUG、INFO、WARNING、ERROR 和 CRITICAL。

+   你可以通过设置适当的日志级别来设置记录器和处理器，以便它们跟踪所需级别的记录。

+   为了提高可读性，格式化日志记录始终是一个好主意。关键信息包括时间戳、严重级别、适用模块和消息。

+   try...except...语句是 Python 中处理异常的基本格式。try 子句应仅包含可能引发异常的代码。你应该在 except 子句中明确指出你正在处理的异常。

+   虽然您可以在单个 except 子句中将多个异常作为一个元组对象捆绑起来，但我建议您使用多个 except 子句而不是一个 except 子句——除非这些异常确实非常相关。

+   当 try 子句没有引发异常时，else 子句会执行。finally 子句可以用来清理异常处理；无论 try 子句中是否引发了异常，它都会执行。

+   您可以通过使用内置的异常类来引发异常，并向这些异常提供自定义消息以使其更具信息性。

+   当您定义自定义异常类时，请记住您应该继承自 Exception 类，而不是 BaseException 类。

+   如果您的包中包含自定义异常类，最佳实践是从其中定义额外的自定义异常子类的包特定基异常类。
