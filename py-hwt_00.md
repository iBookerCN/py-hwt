# 前言

## 前言

我们可能是人类历史上最幸运的一代。我们不再处于新石器时代或工业时代；我们已经进入了信息时代。先进的信息技术，尤其是计算机和网络，已经改变了人类生活。我们可以在不到半天的时间内从家乡飞往数千英里外的另一个地方。如果我们愿意，我们可以用智能手机预约医生，并通过视频通话参加预约。我们可以从在线商店订购几乎任何东西，几天或甚至几小时内就能收到。

过去几十年中，这些变革伴随着大量数据的积累。处理和分析这些数据的工作促进了新跨学科领域——数据科学的产生。作为一名行为科学家，我花了很多时间处理数据，所以你可以说我正在将数据科学应用于行为研究。然而，处理如此大量数据需要的不只是纸和笔。相反，我一直在用一种出色的编程语言：Python 编写代码来清理数据并运行统计模型。

作为一名自学成才的程序员，我知道掌握 Python 或其他任何编程语言并不容易——不是因为学习所有技术（以及知道何时使用它们）需要很长时间，而是因为可用的学习资源太多，例如在线课程、教程视频、博客文章，当然还有书籍。你如何选择最适合你的资源呢？

当我开始学习 Python 时，我也有同样的疑问。多年来，我尝试了各种资源，我发现最好的学习资源是书籍，因为书籍有结构化的内容，可以让你深入语言。在学习过程中，你可以根据自己的节奏来学习。无论何时需要，你都可以放慢速度来消化难点。此外，如果出现任何问题，你可以快速查阅书架上的书籍。

市面上大多数 Python 书籍都是为初学者编写的（详细介绍了语言的基本功能）或高级用户（涵盖了更少通用化的专业技术）。毫无疑问，其中一些书籍非常出色。然而，从学习曲线的角度来看，我觉得缺少了一本书：一本针对 Python 学习者晚期初学者和早期中级水平的书。这些阶段至关重要，因为学习者正在形成正确的编码习惯，并找出特定上下文适当的 Pythonic 技术。从内容角度来看，我认为缺少的书应该解决大多数读者都能与他们工作相关联的通用编程问题，无论他们用 Python 做什么：网页开发或数据科学。换句话说，更多的读者可以从这样的书中受益，因为它将提供通用的、领域无关的知识。

我写这本书是为了填补初学者和高级书籍之间的差距。我希望你在阅读后能感觉到你学到了一些东西。

## 致谢

适合阅读这本书的人

我还想感谢 Manning 团队：出版人 Marjan Bace，他领导了优秀的编辑和生产团队；副出版人 Michael Stephens，他邀请我写这本书；资深开发编辑 Marina Michaels，她负责协调和编辑；René van den Berg，他负责技术编辑；Walter Alexander 和 Ignacio Torres，他们提供了代码审查；Aleksandar Dragosavljević，他负责组织同行评审；以及生产团队，他们为格式化这本书付出了辛勤努力。

最后，感谢那些提供了宝贵反馈的审稿人：Alexei Znamensky，Alexey Vyskubov，Ariel Andres，Brent Boylan，Chris Kolosiwsky，Christopher Kardell，Christopher Villanueva，Claudiu Schiller，Clifford Thurber，Dirk Gomez，Ganesh Swaminathan，Georgios Doumas，Gerald Mack，Gregory Grimes，Igor Dudchenko，Iyabo Sindiku，James Matlock，Jeffrey M. Smith，Josh McAdams，Keerthi Shetty，Larry Cai，Louis Aloia，Marcus Geselle，Mary Anne Thygesen，Mike Baran，Ninoslav Cerkez，Oliver Korten，Piergiorgio Faraglia，Radhakrishna M.V.，Rajinder Yadav，Raymond Cheung，Robert Wenner，Shankar Swamy，Sriram Macharla，Giri S. Swaminathan，Steven Herrera，以及 Vitosh K. Doynov。他们的建议帮助使这本书变得更好。

## 关于这本书

在这本书中，我从专业无关的角度专注于教授 Python 的必要技术。尽管有各种各样的 Python 包适用于不同的专业，如数据科学和 Web 开发，但这些包都是建立在 Python 的核心特性之上的。无论你使用什么特定领域的 Python 包来完成工作，你都必须对基本技术有很好的理解，例如选择合适的数据模型和编写结构良好的函数和类。这些技术使你能够舒适地使用特定领域的包。

### 我想感谢我的导师，德克萨斯大学 MD 安德森癌症中心的 Paul Cinciripini 博士和 Jason Robinson 博士，他们在追求将 Python 作为我们分析工作的语言的过程中支持了我。这项努力最终导致了这本书的诞生。

如果你已经自学了一段时间并使用 Python，但感觉你的 Python 知识结构不完整，我认为你是一个晚期初学者或早期中级用户。这本书非常适合你，因为你需要以结构化的方式巩固和综合你的 Python 知识。在这本书中，我确定了每一章的几个主题，以解决你可能在工作中遇到的一些常见问题。我对这些主题的覆盖不仅教你如何解决特定问题，而且将内容置于更广泛的背景下，展示当你在一个项目中工作时，为什么以及如何关注这个主题。这样，你不是学习个别技术来完成单独的任务；你是在完成一个项目的同时学习这些技术。

### 本书组织结构：路线图

这本书由六个部分组成，如下面的图所示。在第一部分（第 2-5 章），你学习内置数据模型，例如字符串、列表和字典。这些数据模型是任何项目的基石。在第二部分（第 6 和 7 章），你学习定义函数的最佳实践。函数对于任何项目都是至关重要的，因为它们负责操作数据以生成所需的输出。在第三部分（第 8 和 9 章），你学习定义自定义类的技术。我们不是使用内置类，而是定义自定义类来更好地模拟我们项目中的数据。在第四部分（第 10 和 11 章），你学习使用对象和操作计算机上的文件的基础知识。在第五部分（第 12 和 13 章），你学习各种保护程序的技术，包括日志记录、异常处理和测试。在第六部分（第十四章），你综合所学知识来制作一个网络应用程序——这是一个作为其他所有章节教学框架的项目。

![FM_F01_Cui](img/FM_F01_Cui.png)

为了跟上教学进度，我建议你在学习这本书时使用计算机，这将帮助你更快地熟悉 Python 语法和技术。我已经在 GitHub 上上传了所有代码，你可以在[`github.com/ycui1/python_how_to`](https://github.com/ycui1/python_how_to)找到我的公共仓库。然而，在这本书中，每当我向你展示一些代码时，我都会提供必要的解释和输出，所以即使你在阅读这本书时没有计算机也完全可以。

如果你确实打算使用计算机，你的计算机操作系统无关紧要。Windows、macOS 和 Linux 都可以，因为 Python 是一种跨平台编程语言。（有关 Python 安装说明，请参阅附录 A 在线内容。）因为我专注于最近 Python 版本中已经稳定的必要技术，所以你的计算机运行的是 Python 3.8 或更早版本并不重要，但为了最大限度地利用本书，我建议你安装 Python 3.10 或更高版本。

### 关于附录

本书在线版本包含五个附录。附录 A，使用 IDLE 中的 REPL 学习 Python，展示了如何交互式地编写 Python 代码。附录 B，使用 pip 管理 Python 包，展示了如何管理 Python 包。附录 C，使用 Jupyter Notebook：一个基于网页的交互式 Python 编辑器，展示了如何使用 Jupyter Notebook。附录 D，将版本控制集成到你的项目中，展示了版本控制在你代码库中的重要性。附录 E，准备你的包以供公开分发，展示了如何发布你的包。

### 关于代码

本书包含许多源代码示例，无论是编号列表还是与普通文本内联。在这两种情况下，源代码都使用固定宽度字体格式化，如这样，以将其与普通文本区分开来。有时，代码也会加粗以突出章节中先前步骤的变化，例如当新功能添加到现有代码行时。

在许多情况下，原始源代码已被重新格式化；我已添加换行和重新整理缩进来适应书籍中的可用页面空间。在极少数情况下，列表中包括行续行标记（➥）。此外，当代码在文本中描述时，源代码中的注释已从列表中删除。代码注释伴随许多列表，突出显示重要概念。

你可以从本书的 liveBook（在线）版本中获取可执行的代码片段，网址为 [`livebook.manning.com/book/python-how-to`](https://livebook.manning.com/book/python-how-to)。书中示例的完整代码可以从 Manning 网站 [`www.manning.com/books/python-how-to`](https://www.manning.com/books/python-how-to) 和 GitHub [`github.com/ycui1/python_how_to`](https://github.com/ycui1/python_how_to) 下载。

### liveBook 讨论论坛

购买 *Python How-To* 包括免费访问 liveBook，Manning 的在线阅读平台。使用 liveBook 的独家讨论功能，你可以对整本书或特定章节或段落附加评论。为自己做笔记、提问和回答技术问题，以及从作者和其他用户那里获得帮助都非常简单。要访问论坛，请访问 [`livebook.manning.com/book/python-how-to/discussion`](https://livebook.manning.com/book/python-how-to/discussion)。你可以在 [`livebook.manning.com/discussion`](https://livebook.manning.com/discussion) 了解更多关于 Manning 论坛和行为准则的信息。

Manning 对我们读者的承诺是提供一个场所，在那里个人读者之间以及读者与作者之间可以进行有意义的对话。这不是对作者参与特定数量活动的承诺，作者对论坛的贡献仍然是自愿的（且未付费）。我们建议您尝试向作者提出一些挑战性的问题，以免他们的兴趣转移！只要这本书有售，论坛和先前讨论的存档将可在出版社的网站上访问。

### 其他在线资源

您可以在[`docs.python.org/3`](https://docs.python.org/3)找到官方文档，包括教程和参考。作者 Yong Cui 博士经常在 Medium([`medium.com/@yongcui01`](https://medium.com/@yongcui01))上撰写关于 Python 和相关数据科学主题的博客。

## 关于作者

Yong Cui 博士是一位在生物医学领域工作了超过 15 年的科学家。他的研究专注于开发使用 Swift 和 Kotlin 的移动健康应用程序，用于行为干预。作为他最喜欢的语言，Python 是他进行数据分析、机器学习和研究工具开发的首选语言。在业余时间，他喜欢撰写关于各种技术主题的博客文章，包括移动开发、Python 编程和人工智能。

## 关于封面插图

《Python How-To》封面上的插图标题为“Paysanne des environs de Soleure”，或“Solothurn 地区的农妇”，取自 Jacques Grasset de Saint-Sauveur 的作品集，该作品集于 1788 年出版。每一幅插图都绘制得非常精细，并手工着色。

在那些日子里，仅凭人们的服饰就能轻易识别他们居住的地方以及他们的职业或社会地位。Manning 通过基于几个世纪前丰富多样的地域文化的书封面来庆祝计算机行业的创新精神和主动性，这些文化通过如这一系列图片的图片被重新带回生活。
