# 现代结构工程师基础手册（FMSE-Handbook）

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
