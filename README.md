# some SZU $\LaTeX$ templates

$\LaTeX$ versions of the Word documents templates of SZU

九成九复刻2026年春季大学物理实验(3)物理实验模板

目前唯一的区别是首页左上角课程序号那里，此处生成的pdf多一行实验类型，而且由于没有一键居中手调参数导致首页略偏右侧（这里欢迎修正）

---

目前已有：

- [some SZU $\\LaTeX$ templates](#some-szu-latex-templates)
- [使用说明](#使用说明)
  - [大学物理实验报告](#大学物理实验报告)
    - [其它](#其它)

# 使用说明

## 大学物理实验报告

文档包括`template.tex`和`phyreport.cls`

附带一个Bash下运行的脚本`build.sh`，建议打开粘贴命令，成功后会生成一个template.pdf

`phyreport.cls`一般不需要动，实验报告修改`template.tex`即可。

至于提交时需要使用Word文档的话，网上有很多在线转换，MS Word据说也提供相应功能。

不过话说回来，Word格式只是存根管理用的，老师一般都收PDF。

### 其它
#### 插入一页预习报告
文档类定义了`\includePDFFirstPage`函数，可以调用它来插入
#### 如何打表格
使用`\begin{table}[H]\end{table}`命令，里面套`tabular`，具体在template.tex已给出例子
#### 日期表现
留空的日期会打横线，填写任意内容（包括空格之类）会加上`textbf{...}`加粗打印
#### 原作者？
参见https://chenyu76.github.io/writings/some-szu-LaTeX-template.html ，本模板修改样式自该仓库，至于那是谁，我不认识
