# 现代结构工程师基础手册（FMSE-Handbook）

[![Build LaTeX PDF](https://github.com/QTH1225/FMSE-handbook/actions/workflows/build-pdf.yml/badge.svg)](https://github.com/QTH1225/FMSE-handbook/actions/workflows/build-pdf.yml)

## 在线预览与 PDF 下载

- **在线阅读（GitHub Pages，随 `main` 分支自动同步）**：[点击在线预览最新编译版](https://qth1225.github.io/FMSE-handbook/)（PDF 直链：[`FMSE-handbook.pdf`](https://qth1225.github.io/FMSE-handbook/FMSE-handbook.pdf)）
- **正式发布版（GitHub Releases，手动发版）**：[前往 Releases 下载已发布版本](https://github.com/QTH1225/FMSE-handbook/releases)（最新正式版直链：[`releases/latest/FMSE-handbook.pdf`](https://github.com/QTH1225/FMSE-handbook/releases/latest/download/FMSE-handbook.pdf)）
- **开发构建产物（Actions Artifacts）**：每次提交后也可在 [GitHub Actions](https://github.com/QTH1225/FMSE-handbook/actions) 最新运行记录页面最底部的 **Artifacts** 栏下载 `FMSE-handbook-pdf`。

## 本地编译

```bash
lualatex --shell-escape main.tex
biber main
lualatex --shell-escape main.tex
```

或使用 `latexmk` 一键编译：

```bash
latexmk -lualatex -shell-escape main.tex
```

## 许可证与致谢

- 本项目的 LaTeX 源代码（`*.tex` 等）遵循 **GNU Lesser General Public License v3.0 (LGPL-3.0)** 协议开源；排版模板修改自臧炫懿开源的 [`ZangXuanyi/fai-for-dbd`](https://github.com/ZangXuanyi/fai-for-dbd)（LGPL-3.0）。
- 本项目的文字内容遵循 **Creative Commons Attribution 4.0 International (CC BY 4.0)** 协议开源。
- 详见 [LICENCE](./LICENCE) 与 [licence.tex](./licence.tex)。
