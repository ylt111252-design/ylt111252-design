[English](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.md) · **简体中文** · [Bahasa Melayu](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.ms.md)

# 你好，我是 Lintong

我是一名计算机科学本科生，正在马来西亚寻找软件工程实习。我用 Kotlin 开发 Android 应用，用 Java 和 SQL 处理数据，也用 Python 检查机器学习项目的数据质量。

## Circadian-Mood · Android 毕业设计

我用 **Kotlin、Jetpack Compose 和 Room** 开发了一个离线睡眠与情绪日记应用。决策树在手机上运行。用户修改一条记录后，应用会重新校验输入、计算情绪估计值，并更新原来的历史记录。

![24 小时输入校验示意图。其他三项共 20 小时，运动 240 分钟恰好符合要求，241 分钟则超出上限。](docs/day.svg)

举个例子，睡眠 8 小时、屏幕使用 8 小时、社交 4 小时，运动填 240 分钟刚好满一天。多填一分钟，应用就会拦截。这条规则也有局限，例如视频通话既是社交活动，也可能计入屏幕时间。

## 两个可以运行的示例

| 项目 | 可以试试 | 在项目目录运行 |
| --- | --- | --- |
| [联系人管理](https://github.com/ylt111252-design/contact-book-demo/blob/main/README.zh-CN.md) · Java 17 | 新增同名联系人，再尝试把两人的邮箱改成一样。修改会被拒绝，原记录保留。 | `java ContactBook.java` |
| [训练集与验证集查重](https://github.com/ylt111252-design/dataset-split-audit/blob/main/README.zh-CN.md) · Python 3.10+ | 找出改过文件名、却同时存在于两个集合的图片。重复副本只计一次。 | `python audit.py --demo` |

两个示例都使用虚构或程序生成的数据。桌面通讯录延伸了 Servlet 和 JDBC 课程项目中的一个设计问题。为联系人分配独立编号后，系统就能区分重名的人。

## 小组项目中的经验

**图像分类** · 在三分类血细胞项目中，我主要负责模型训练和评估。后来复核时发现，训练集和验证集里有内容完全相同的图片。原验证分数因此无法可靠说明模型面对新图片的表现。上面的 Python 示例演示了如何发现这类重复。

**Java TCP 答题游戏** · 我们小组用 Swing 实现了答题界面，由服务端出题和计分。每次提交答案都携带题目编号，上一轮迟到的回复不会误计到下一轮。
