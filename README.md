# 你好，我是 QinuoFreddy

信息管理与信息系统本科生，正在学习机器学习和信息检索。我喜欢从一个能动手验证的问题开始，再回头看公式、代码和出错的例子。

## 数字只移了一格，为什么就认错了？

[手写数字平移实验](https://github.com/QinuoFreddy/digits-shift-lab) 用 NumPy 实现 3 近邻分类器。在同一批 360 张验证图上，右移一格让正确数从 **353** 降到 **209**。只给训练集增加四个方向的平移副本后，右移组认对了 **352** 张。

[![原图与平移图的预测对照，图中例子均为没有丢失边缘笔画的误判](https://raw.githubusercontent.com/QinuoFreddy/digits-shift-lab/main/shift.png)](https://github.com/QinuoFreddy/digits-shift-lab/blob/main/digits.ipynb)

## 另外两个练习

| 项目 | 想弄清的问题 | 从这里开始 |
| --- | --- | --- |
| [408 知识卡检索](https://github.com/QinuoFreddy/408-knowledge-retrieval) | 不记得“抖动”这个词，只描述电脑频繁换页，能搜到吗？ | [30 道检索题](https://github.com/QinuoFreddy/408-knowledge-retrieval/blob/main/questions.tsv) |
| [NumPy 机器学习算法](https://github.com/QinuoFreddy/Machine-Learning-from-Scratch) | 模型能运行，怎样知道梯度写对了？ | [距离、投票与梯度检查](https://github.com/QinuoFreddy/Machine-Learning-from-Scratch/blob/main/test_models.py) |

**常用工具**　Python、NumPy、Jupyter Notebook、MySQL

下一步想试试对角线平移，并收集更多用日常语言描述的检索问题。三个项目的初版均有 AI 辅助，仓库内提供复现步骤和测试。
