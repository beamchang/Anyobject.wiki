Markdown 练习文件
================================

![手动滑稽](http://markdown.tw/images/208x128.png)

**NOTE:** 这个仅仅是练习语法用的，不登大雅。


这里练习个链接替换 [baidu][dog]

[dog]:https://www.baidu.com

Markdown: Syntax
=================

* [语法](#p1)
  *  [链接](#p1_1)
  *  [代码](#p1_2)
  *  [加粗](#p1_3)
  *  [倾斜](#p1_4)
* [效果](#p2)
  *  [html标签](#p2_1)
  *  [特殊字符转换](#p2_2)
  *  [区域元素](#p2_3)
  *  [分割线](#p2_4)
* [感谢](#laopo)

**注意:** 这份文件是用markdown写的，可以查看借鉴文档[markdown src](https://github.com/othree/markdown-syntax-zhtw/blob/master/syntax.md)。

* * *

<h2 id="p1"> 语法 </h2>

<h3 id="p1_1">链接</h3>

Markdwon 的目标是实现「易读易写」，注意到了易读，没发现易写。

不过最需要强调的是它的可读性，一份使用Markdown格式撰写的文件应该可以直接以纯文字装饰。Markdown语法受到一些既有的text-to-HTML格式的影响，包括[Setext][1]、[atx][2]、[Textile][3]、[reStructuredText][4]、[Grutatext][5] 和 [EtText][6]。 extera  [区域元素][7]

 [1]: http://docutils.sourceforge.net/mirror/setext.html
 [2]: http://www.aaronsw.com/2002/atx/
 [3]: http://textism.com/tools/textile/
 [4]: http://docutils.sourceforge.net/rst.html
 [5]: http://www.triptico.com/software/grutatxt.html
 [6]: http://ettext.taint.org/doc/
 [7]: #p2_3

因此Markdown的语法全是由标点符号组成，并经过谨慎选择，是为了让它们看起来就像是要表达的意思。

<h3 id="p1_2">代码</h3>

代码块:把需要带背景的文字填在``区域内，e.g.

`门前大桥下，游过一群鸭，咕嘎咕嘎，游过许多鸭。 别考个鸭蛋抱回家……`

<h3 id="p1_3">加粗</h3>

加粗:需要加粗的文字，放在\*\* \*\*之间 e.g.

 门前 **鸭子** 一箩筐，鸭子俩字就加粗。

<h3 id="p1_4">倾斜</h3>

倾斜:需要倾斜的蚊子，放在 \_ \_之间  e.g.

 我是一只喝醉了的 _小姨子_。

<h2 id="p2"> 效果 </h2>

<h3 id="p2_1">html标签</h3>

只有区域元素--比如 `<div>`、`<table>`、`<pre>`、`<p>` 等标签，必须在前后加上空格。 这些元素的开始与结束，不可以用 tab 或 空格来缩排。
举例来说，在 Markdown 文件加上一段 HTML 表格：

    这句话前面加了四个空格<下面的文字同理>

    <table>
     <tr>
      <td>td里面</td>
     </tr>
    </table>

    上面的table标签结束,看看效果

请注意， Markdown 语法在HTML区域中将不会被处理。

<h3 id="p2_2">特殊字符转换</h3>

在 HTML 文件中，有两个字元需要特殊处理`<` 和 `&` 。 

在 Markdown 中 

    需要用到`&`时，非html链接处需要改为 `&copy;` 

    需要用到 `<` 时，非html链接处需要改为 `&lt;`

<h3 id="p2_3"> 区域元素 </h3>

    # 这是一级标题

    ## 这是二级标题

哈哈，在一个规则内引用另一个规则，是不生效的。

    This is an H1
    ====

    This is an H2
    ----

任意数量的 `=` 和 `-` 都可以有效果


Markdown 使用 email形式的区域引言，每行前面加上 `>` ：

    > 我是一只小鸭子，嘎嘎嘎嘎嘎
    > 我真是一直小鸭子

>一层引言

>> 二层引言

>>> 三层引言


这里加入列表:

* 你

* 他

* 我

还有 `1.` 、 `2.` ...之类

1. 你

2. 他

3. 我


<h3 id="p2_4"> 分割线 </h3>

你可以在一行用三个或以上的星号、减号、底线来创建一个分割线

    * * *
  
    ***

    ******

    ----

    - - - -

* * *

# 表格


| Left-Aligned | Center Aligned | Right Aligned |
| :-- |:-------:| --:|
| col 3 is | some wordy text | $1600 |
| col 2 is | centered | $12 |
| zebra stripes | are neat | $1 |


    | row 0 | row 1 | row2 |
    | :--- | :----: | ---: |
    | row1 | aaa | $100 |



***
