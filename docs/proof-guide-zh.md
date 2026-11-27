[返回仓库首页](../README.md) · [英文原稿 PDF](../proof-of-GRH.pdf)

# 从余体积界到临界线

这份导读追踪英文手稿的核心推理。手稿先用同一族 $\theta$ 提升的平方余体积上下界，推出素数幂平滑余项的单侧上界。随后将这个上界转化为狄利克雷 $L$ 函数的零点限制，并用函数方程得到临界线结论。

**准确范围**　定理 1.1 的结论是，狄利克雷 $L$ 函数在临界带 $0<\Re s<1$ 内的零点均满足 $\Re s=1/2$。以下按手稿的论证结构展开。

## 1. 逻辑树

第 3 节把四个命题接到同一条推导上。命题 3.2 和 3.3 提供余体积的两侧估计，命题 3.4 把所得算术界转成零点结论。[原稿第 3 节及四个命题](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L323-L382)

```mermaid
flowchart TD
    A["第 4–5 节 · 命题 3.1<br/>选参数、空间、层与测度"]
    B["第 6–8 节、附录 A–C<br/>几乎张成、整除性与长度控制"]
    C["第 9–11 节、附录 D–F<br/>扭曲、Selmer 界、分母与乘积公式"]
    U["命题 3.2 · 平方余体积上界<br/>含 H − mℛ"]
    L["命题 3.3 · 平方余体积下界<br/>含同一个 H"]
    D["上下界比较<br/>消去 H，得到 mℛ 的上界"]
    E["引理 2.1<br/>将 ℛ 写成素数幂余项的组合"]
    P["固定模数的素数定理<br/>控制辅助尺度的余项"]
    F["目标尺度的单侧估计<br/>R_q₀(x) ≪ x^(−1/2+6ε)"]
    G["命题 3.4 · 单侧零点判据<br/>二次扭曲、梅林变换、朗道引理"]
    H["推广到任意模数<br/>排除临界线右侧的零点"]
    I["函数方程<br/>排除临界带左半部的零点"]
    J["定理 1.1<br/>临界带内的零点均在线上"]
    A --> B --> U --> D
    A --> C --> L --> D
    D --> E --> F
    P --> F
    F --> G --> H --> I --> J
    classDef data fill:#eff6ff,stroke:#5079ad,color:#153454
    classDef algebra fill:#fff3dd,stroke:#ac792b,color:#523710
    classDef analysis fill:#e6f4ed,stroke:#448468,color:#123e30
    class A,B,C data
    class U,L,D,E,P,F algebra
    class G,H,I,J analysis
```

## 2. 把目标写成素数幂余项

手稿给每个整数赋予权重

$$
\lambda_q(n)=\mathbf 1_{n\equiv 1\pmod q}\,\Lambda(n)(1-\chi_d(n)).
$$

冯·曼戈尔特函数 $\Lambda(n)$ 把求和集中在素数幂上。同余条件取出指定的算术级数。二次特征 $\chi_d$ 提供扭曲权重，也进入后面的零点分离。对加权和作平滑，再扣除主项和归一化常数，得到

$$
R_q(y)=\sum_{n\le y}\lambda_q(n)\left(\frac1n-\frac1y\right)
-\frac{\log y}{\varphi(q)}-c_q.
$$

$R_q(y)$ 衡量这组平滑后的素数幂权重偏离主项的程度。文章在构造所用的模数 $q_0$ 上寻求任意小 $\eta>0$ 下的单侧估计 $R_{q_0}(x)\le Cx^{-1/2+\eta}$。命题 3.4 说明这个上界如何给出零点结论。[引理 2.1 与余项定义](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L52-L171)

## 3. 比较平方余体积，得到平方根尺度

手稿构造长度为 $m\asymp\sqrt{x}$ 的 $\theta$ 提升链。在维数为 $D$ 的目标空间中，它选出 $n$ 个线性无关向量，满足 $n\ge(1-4/b^2)D$。$\mathcal V_\sigma(y)$ 是这些向量提升并取共轭后的格拉姆行列式，也就是平方余体积。$H$ 是共同主项，$\mathcal R$ 编码素数幂余项，$\delta$ 记录整性所需的指数代价，$\mathcal B_{\mathrm{cov}}$ 控制余体积估计的误差。

**命题 3.2 的上界**来自整除性和提升向量的长度估计。

$$
\log\mathcal V_\sigma(y)\le n\bigl(H-m\mathcal R+\mathcal B_{\mathrm{cov}}\bigr).
$$

**命题 3.3 的下界**使用扭曲、Selmer 长度、分母控制与乘积公式。如果所有共轭下都有 $\log\mathcal V_\sigma(y)\le V_{\mathrm{up}}$，则

$$
D(H-3\mathcal B_{\mathrm{cov}})\le V_{\mathrm{up}}+2\delta.
$$

代入命题 3.2 的上界后，两条估计约束同一族向量和同一套整格。

$$
D(H-3\mathcal B_{\mathrm{cov}})
\le n(H-m\mathcal R+\mathcal B_{\mathrm{cov}})+2\delta.
$$

利用 $n$ 接近 $D$ 控制缺失维数的损失，可以消去共同主项 $H$。手稿的公式（11）给出

$$
\boxed{m\mathcal R\le fa(\log b)^5.}
$$

**关键增益是 $m^{-1}\asymp x^{-1/2}$。** 若 $\mathcal R$ 太大，第一条界会迫使这族向量围成的体积低于第二条界允许的范围。[原稿第 3.2 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L398-L434)

## 4. 把算术量换回素数幂余项

引理 2.1 给出精确分布恒等式。

$$
\mathcal R
=a\left\{|B|\bigl(R_{q_0}(x)-R_{q_0}(x_1)\bigr)+|A|R_1(x_1)\right\}.
$$

联立公式（11）、$f=\varphi(q_0)|A|$ 和 $|A|\le |B|\log b$，解出目标余项的上界。

$$
R_{q_0}(x)\le
\frac{\varphi(q_0)(\log b)^6}{m}
+|R_{q_0}(x_1)|+(\log b)|R_1(x_1)|.
$$

取 $\log b=x^\varepsilon$、$\log x_1=x^{\varepsilon/6}$ 和 $m\asymp\sqrt{x}$，第一项的量级为 $x^{-1/2+6\varepsilon}$。固定模数的素数定理给出 $R_q(y)=O((\log y)^{-M})$，其中 $M>0$ 可以任意选大。因而辅助尺度 $x_1$ 上的两项合计为 $O(x^{-2})$。

$$
\boxed{
R_{q_0}(x)\le \varphi(q_0)x^{-1/2+6\varepsilon}
+O_{q_0,d,\varepsilon}(x^{-2}).
}
$$

接近平方根的主指数来自余体积比较。固定模数的素数定理控制辅助尺度上的误差。[原稿第 3.3 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L436-L491)

## 5. 单侧上界如何排除零点

任取 $1/2<\beta<1$。令 $6\varepsilon<\beta-1/2$，便有 $R_q(x)\le x^{\beta-1}$ 对充分大的 $x$ 成立。这里取判据所用的模数 $q=q_0$，并按手稿要求对指定同余类的每个固定素数 $d$ 应用该估计。于是 $A(x)=x^{\beta-1}-R_q(x)$ 最终非负。

在 $\Re s>1$，逐项积分得到

$$
\int_1^\infty R_q(x)x^{-s}\,dx=\frac{G_q(s)/s-c_q}{s-1}.
$$

$G_q(s)$ 由若干 $L$ 函数的对数导数之差组成。$L$ 函数的零点使对数导数出现极点，进而可能使这个梅林变换出现极点。

要处理可能的极点相消，手稿先固定一个待排除的零点 $\rho$，再选取二次扭曲，使所有相关的 $L(s,\psi\chi_d)$ 在 $\Re s\ge\beta$ 且 $|\Im s|\le|\Im\rho|$ 的区域内无零点。这样，原来的零点在 $\rho$ 处产生的极点就会保留下来。

$A(x)$ 的梅林变换在 $\Re s>1$ 表示为

$$
\int_1^\infty A(x)x^{-s}\,dx=\frac1{s-\beta}-\frac{G_q(s)/s-c_q}{s-1}.
$$

这里使用**朗道引理与实轴上可能极点的留数符号**。若收敛横坐标是某个 $z>\beta$，朗道引理要求变换在 $z$ 奇异。手稿排除了 $z\ge1$ 上的实轴奇点。在 $\beta<z<1$，若存在极点，其留数为负。从右侧趋近该点时，变换会趋于负无穷，而 $A(x)$ 在尾部非负，且有限初始区间的贡献有界。这给出矛盾。

因此梅林变换在 $\Re s>\beta$ 全纯，原先假设的零点所产生的极点也随之被排除。令 $\beta$ 任意接近 $1/2$，得到临界线右侧的无零点结论。主特征在 $s=1$ 的极点由手稿的归一化单独处理。[原稿第 3.5 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L534-L694)

## 6. 从右半部到临界线

1. **推广到任意模数。** 对原模数 $q$，取 $q_0=18480q$，将原特征诱导至模 $q_0$。在 $\Re s>0$，额外的有限个欧拉因子没有零点，故结论可传回原来的 $L$ 函数。
2. **用函数方程反射零点。** 若 $L(s,\chi)$ 在临界带内有零点 $\rho$，则相应完备函数的函数方程给出共轭特征在 $1-\rho$ 处的零点。若 $\Re\rho<1/2$，反射后的零点便落在已经排除的右半部。

所以临界带内的零点只能满足 $\Re\rho=1/2$。[原稿第 3.4 节](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/blob/163ad1f1289299b14dad7f48aa292cd5f85c69ca/sections/opening.tex#L493-L532)

## 形式化验证记录

Andrew Sutherland 的页面记录了 Lean 提交 `72fead10` 的可读版和紧凑版验证。记录包括构建、定理陈述比较、公理检查和多个内核检查。这份导读的范围是梳理自然语言手稿的论证主干。逐项审查证明，以及核对自然语言手稿与 Lean 代码的逐段对应，属于独立的验证工作。[MIT 验证记录](https://math.mit.edu/~drew/shortgrh/)
