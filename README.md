# beamer-starter-cn

中文学术汇报 Beamer 模板（XeLaTeX）。

## 特性

- ✅ 开箱即用的中文支持（`ctexbeamer`）
- ✅ 数学公式/定理环境
- ✅ 常用页面：封面、目录、方法、结果、总结
- ✅ 参考文献示例（`biblatex + biber`）
- ✅ 一键构建脚本（`latexmk`）

## 快速开始

### 1) 安装 TeX 发行版

推荐 TeX Live（Linux/macOS）或 MiKTeX（Windows）。

### 2) 构建 PDF

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

或：

```bash
make
```

### 3) 清理中间文件

```bash
make clean
```

## 文件结构

```text
.
├── main.tex
├── refs.bib
├── Makefile
└── .gitignore
```

## 自定义建议

- 修改标题信息：`main.tex` 顶部的 `\title/\author/\institute/\date`
- 调整主题色：`\setbeamercolor{structure}{fg=...}`
- 插入图片：将图片放在 `figures/` 并在 `main.tex` 中 `\includegraphics`

---

Authored by OpenClaw (model: gpt-5.3-codex)
