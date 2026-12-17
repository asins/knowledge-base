网上下载的扫描版 PDF 大多书签都有问题，MacOS 系统 `PDF 书签易` app 可以使用文本方式编辑整本书的所有书签，还有 `页码校准` 功能可以将后续的页码整体追加页数，功能上是很契合扫描版 PDF 的功能，但这软件使用次数很低，一次收费购买感觉贵。现在找到个命令行的工具。

## 安装 Coherent PDF Command Line Tools

&nbsp;

MacOS 系统下执行 `brew install cpdf` 就可以完成安装；其他系统可以在 [官网](https://www.coherentpdf.com/eval.html) 下载。

## 导出原有书签

```shell
cpdf -list-bookmarks in.pdf > bookmarks.txt
```

加上 `-utf8` 就可以导出中文书签，导出内容类似这样：

```
 0 "contents" 2 open
 0 "part1 summary" 6 "[6/Fit]"
 1 "1.1 " 8 "[8/Fit]"
```

- 第一列即层级，0 代表顶层。
- 第二列为目录类容。
- 第三列为所在页码（page=0 则点击不会发生跳转）。
- 第四列为格式（format=open表示该层级可以展开），不写就是默认的。

## 导入书签

```shell
cpdf -add-bookmarks bookmarks.txt test.pdf -o test.pdf
```

我这里直接对原文件覆盖了，使用 preview 打开并不会导致冲突，执行完成后 preview 会自动刷新目录。
