<div align="center">

# 狄利克雷广义黎曼猜想

**自然语言证明的阅读导览 · Reading guide to the Dirichlet GRH manuscript**

[中文导读](docs/proof-guide-zh.md) · [英文原稿 PDF](proof-of-GRH.pdf) · [上游项目](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis) · [Lean 验证记录](https://math.mit.edu/~drew/shortgrh/)

</div>

## 我做了什么

我把英文手稿转排成了 Markdown，也整理了一份简体中文译稿。Markdown 保留了章节目录、原稿公式、定理编号和交叉引用，方便按章节阅读，也方便 AI 工具按定理或公式定位原文。我还把中文译稿排成 A4 版和 Acrobat 小册子裁边版。

中文稿使用机器辅助翻译。我整理了译稿，并校订了摘要、引言和主要命题。

**原稿署名**　Levent Alpöge 与 Claude。Kaiwen Jin 基于 Lean 形式化版本整理英文自然语言稿。我负责 Markdown 转排和中文译稿整理。

## 阅读和下载

| 版本 | 入口 |
| --- | --- |
| 英文全文 | [阅读 Markdown](docs/editions/proof-of-GRH-EN.md) · [下载 Markdown](https://raw.githubusercontent.com/Gongkddz/Natural-Language-Proof-Generalized-Riemann-Hypothesis/main/docs/editions/proof-of-GRH-EN.md) · [原稿 PDF](proof-of-GRH.pdf) |
| 简体中文全文 | [阅读 Markdown](docs/editions/proof-of-GRH-ZH.md) · [下载 Markdown](https://raw.githubusercontent.com/Gongkddz/Natural-Language-Proof-Generalized-Riemann-Hypothesis/main/docs/editions/proof-of-GRH-ZH.md) |
| 中文打印版 | [A4 PDF](https://github.com/Gongkddz/Natural-Language-Proof-Generalized-Riemann-Hypothesis/releases/download/reading-edition-v1/proof-of-GRH-ZH-A4.pdf) · [Acrobat 小册子裁边 PDF](https://github.com/Gongkddz/Natural-Language-Proof-Generalized-Riemann-Hypothesis/releases/download/reading-edition-v1/proof-of-GRH-ZH-booklet.pdf) |

## 一眼看懂证明主线

手稿比较同一族 $\theta$ 提升的**平方余体积**的上下界。共同主项抵消后，得到素数幂分布余项的单侧上界。零点判据据此排除临界线右侧的零点，再由函数方程排除临界带左半部的零点。

```mermaid
flowchart LR
    A["同一族 θ 提升<br/>比较余体积上下界"]
    B["共同主项抵消<br/>得到素数幂余项上界"]
    C["应用单侧零点判据<br/>排除临界线右侧零点"]
    D["应用函数方程<br/>零点落在临界线上"]
    A --> B --> C --> D
    classDef main fill:#eff6ff,stroke:#5079ad,color:#153454
    classDef result fill:#e6f4ed,stroke:#448468,color:#123e30
    class A,B,C main
    class D result
```

| 阅读入口 | 在原稿里的位置 |
| --- | --- |
| **结论的范围** | 定理 1.1 涉及狄利克雷 $L$ 函数在 $0<\Re s<1$ 内的零点。[引言](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L1-L8) |
| **平方根尺度从哪来** | 提升链的长度 $m\asymp\sqrt{x}$。消去共同主项后，除以 $m$ 得到 $m^{-1}$ 的增益。[第 3.2 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L398-L419) |
| **余项为什么能限制零点** | 二次扭曲分离极点，再用梅林变换和朗道引理控制收敛半平面。[第 3.5 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L534-L694) |

[**继续阅读完整中文导读 →**](docs/proof-guide-zh.md)

## 原稿与形式化验证

- [英文自然语言手稿 · 固定版本 163ad1f](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/tree/163ad1f1289299b14dad7f48aa292cd5f85c69ca)
- [Levent Alpöge 的原始公告](https://alpo.ge/remark.pdf)
- [Lean 4 形式化 · 固定版本 72fead10](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207)
- [Andrew Sutherland 的构建、定理陈述及内核检查记录](https://math.mit.edu/~drew/shortgrh/)

验证记录对应所列 Lean 提交。这里的导读梳理英文自然语言手稿的推理主干，覆盖范围是论证结构。

<details>
<summary>原稿文件与 LaTeX 构建命令</summary>

## Files and build

- [proof-of-GRH.pdf](proof-of-GRH.pdf) is the typeset manuscript.
- `main.tex` is the entry point. The manuscript sections are in `sections/`,
  and `references.bib` is in the repository root.

Build with XeLaTeX and BibTeX from the repository root. The commands use
the timestamp of the checked PDF.

```sh
(
  set -e
  export SOURCE_DATE_EPOCH=1795708800 FORCE_SOURCE_DATE=1 TZ=UTC
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  bibtex main
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  mv main.pdf proof-of-GRH.pdf
)
```


</details>
