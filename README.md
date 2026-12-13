# SHUBeamer · 上海大学幻灯片
[![License: LPPL 1.3c](https://img.shields.io/badge/License-LPPL%201.3c-238636?style=flat-square&logo=latex)](LICENSE)
![XeLaTeX](https://img.shields.io/badge/Compiler-XeLaTeX-00457C?style=flat-square&logo=latex)
![Version](https://img.shields.io/badge/Version-2.4.1-00457C?style=flat-square)
![Stars](https://img.shields.io/github/stars/Rulakas/SHUBeamer)

**Unofficial Beamer Template for Shanghai University**

[![SHUBeamer slide preview](examples/preview.gif)](examples/demo.pdf)

**[查看完整示例 PDF（14 页）](examples/demo.pdf)**

## 概述
SHUBeamer 是为上海大学师生设计的非官方上海大学 LaTeX 幻灯片模板，采用简洁统一的学术版式，支持自动续页、图表题注、作者—年份引用及院系标徽切换。

除了常见的Beamer外，还专门支持和优化了中文排版，现在你能用更现代和舒适的排版来写幻灯片啦。此外，本模板还支持了文社科学术幻灯片版式中常见的引述等等。

非常感谢以下开源项目提供的参考与支持：

- [UCAS Beamer](https://github.com/icgw/ucas-beamer)
- [THU Beamer Theme](https://github.com/tuna/THU-Beamer-Theme/)

## 使用
下载或克隆本项目，在 [Overleaf](https://www.overleaf.com/) 或 [TeXPage](https://www.texpage.com/zh) 上传项目，选择 **XeLaTeX** 编译 `main.tex`，按需修改内容即可。参考文献使用 Biber。

本地 TeX Live 用户可执行：

```bash
latexmk -xelatex -outdir=build main.tex
```

## 许可
本项目代码采用 [LaTeX Project Public License 1.3c（LPPL）](LICENSE)。

示例中的图片、引用材料、上海大学及上海大学社会学院标徽归各自原权利人所有，不适用上述代码许可。

## 其他
生成式人工智能使用披露：由ChatGPT6.2完成自适应间距、防御式代码等具体实现并帮助清理和梳理代码，使项目更整洁。