# 狄利克雷 $L$ 函数广义黎曼猜想的证明

Levent Alpöge · Claude

自然语言整理：Kaiwen Jin，基于 Lean 4 的 grh-compact。中文正文采用已交付的机器译稿，摘要、引言和主要命题已人工校订。

[英文原稿 · 提交 163ad1f](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/tree/163ad1f)

## 摘要

比较 $\theta$ 提升余体积的两个界，可以得到素数幂平滑和的单侧估计，并由此推出狄利克雷广义黎曼猜想。上界来自一族近乎张成的提升所满足的整除关系。推导下界时，在每个有限位嵌入处选取一个扭曲，使其最初若干次幂同时满足塞尔默长度估计与归一化赫克值界，再比较原格上的相应行列式。对同一向量族应用乘积公式后，可以比较这两个界。固定模数的素数定理随后给出零点判据所需的估计。

## 目录

- [1 引言](#grh-page-opening)
- [2 素数幂余项与形式空间](#grh-sec-data)
  - [2.1 余体积与指数](#grh-heading-3)
  - [2.2 记号与约定](#grh-sec-notation-conventions)
- [3 四个命题及其应用](#grh-sec-assembly)
  - [3.1 分歧素数的选取](#grh-heading-6)
  - [3.2 主项抵消](#grh-heading-7)
  - [3.3 第二尺度上的估计](#grh-heading-8)
  - [3.4 推广到所有特征](#grh-heading-9)
  - [3.5 单侧零点判据的证明](#grh-heading-10)
- [4 比较所需数据的选取](#grh-sec-parameter-choice)
  - [4.1 阶较高的位的集合](#grh-heading-12)
  - [4.2 标记素数与层](#grh-heading-13)
  - [4.3 所选层上的阿基米德大小](#grh-sec-archimedean-size)
- [5 厄米空间与层](#grh-sec-hermitian-spaces)
  - [5.1 权与测度](#grh-heading-16)
  - [5.2 范数一环面的特征](#grh-heading-17)
  - [5.3 有限层上的提升](#grh-heading-18)
- [6 主同余层上的张成](#grh-sec-spanning)
  - [6.1 两个能量估计](#grh-heading-20)
  - [6.2 投影与张成比例](#grh-heading-21)
  - [6.3 主同余层上的维数比较](#grh-sec-principal-traces)
- [7 提升在定号情形下的表达式](#grh-sec-seesaw)
  - [7.1 联合最高权向量](#grh-heading-24)
  - [7.2 周期恒等式中的两个投影](#grh-sec-seesaw-projections)
  - [7.3 单次提升下的周期](#grh-heading-26)
  - [7.4 展开周期中的有限和](#grh-heading-27)
  - [7.5 两条相邻箭头的配对](#grh-heading-28)
  - [7.6 整的有限位数据](#grh-heading-29)
- [8 整除性与短族](#grh-sec-short-comparison)
  - [8.1 小整列](#grh-heading-31)
  - [8.2 投影与类和范数](#grh-sec-short-projection)
  - [8.3 局部损失的累积](#grh-heading-33)
  - [8.4 定号空间上的整性比较](#grh-sec-short-integral-columns)
  - [8.5 提升的共轭大小](#grh-sec-short-conjugate-size)
  - [8.6 共同的短族](#grh-heading-45)
- [9 下界比较中的同步扭曲](#grh-sec-fit-twists)
  - [9.1 截断对应的伽罗瓦表示](#grh-sec-fit-galois)
  - [9.2 局部条件与辅助素数](#grh-sec-fit-pencils)
  - [9.3 多项式特化](#grh-sec-fit-specialization)
  - [9.4 值族与欧拉因子](#grh-sec-fit-euler-insertion)
  - [9.5 适用于所有行及各次幂的同一特征](#grh-sec-fit-one-character)
  - [9.6 奇上循环的一致界](#grh-sec-fit-odd-cocycles)
  - [9.7 对有理素数求和](#grh-sec-fit-summation)
- [10 整关系与提升投影的分母](#grh-sec-denominators)
  - [10.1 原行上的损失](#grh-heading-60)
  - [10.2 原有层上的投影](#grh-heading-61)
  - [10.3 压缩为格拉姆行列式](#grh-heading-62)
- [11 高度与余体积下界的比较](#grh-sec-lower-volume)
  - [11.1 适用于变化扭曲的乘积公式](#grh-heading-64)
  - [11.2 辅助 θ 提升](#grh-heading-65)
  - [11.3 主同余层的范数](#grh-sec-comparison-rallis)
  - [11.4 秩一部分对高度的贡献](#grh-sec-rank-one-height)
  - [11.5 θ 核比较中的剩余测度](#grh-sec-comparison-exchange)
  - [11.6 由幺模系数确定](#grh-sec-exchange-fourier-determination)
  - [11.7 给定空间上方的交换](#grh-sec-exchange-top)
  - [11.8 单个平面的常数项](#grh-sec-exchange-one-plane)
  - [11.9 等秩周期与交换常数](#grh-sec-exchange-equal-rank)
  - [11.10 交换中的行列式多项式](#grh-sec-exchange-polynomials)
  - [11.11 整比较形式](#grh-sec-comparison-forms)
  - [11.12 比较形式在有限位的行列式](#grh-sec-actual-finite-gram)
  - [11.13 单次提升的行列式](#grh-heading-93)
  - [11.14 加权 θ 三角形](#grh-sec-weighted-triangle)
  - [11.15 由单次提升过渡到提升链](#grh-heading-95)
  - [11.16 主同余层的互补形式](#grh-sec-completion-rows)
  - [11.17 原向量族的补全](#grh-heading-104)
- [A 耦合 θ 导数](#grh-app-coupled-derivatives)
  - [A.1 归一化的复乘 θ 函数](#grh-sec-cm-theta)
  - [A.2 各位的耦合](#grh-heading-107)
  - [A.3 舒尔导数的整除性](#grh-heading-108)
  - [A.4 标准 θ 函数的周期](#grh-sec-theta-period)
  - [A.5 乘积、真空向量与有限位导数](#grh-sec-standard-theta-products)
  - [A.6 θ 导数的共轭](#grh-sec-arch-theta-conjugates)
- [B 开胞腔及其局部估计](#grh-app-poisson)
  - [B.1 标架坐标与局部测度分解](#grh-sec-open-cell-coordinates)
  - [B.2 沿旗的加法求和](#grh-heading-114)
  - [B.3 频率的加权计数](#grh-heading-115)
  - [B.4 幺幂商的测度](#grh-app-unipotent-measure)
  - [B.5 子空间计数与同余计数](#grh-heading-117)
  - [B.6 链节对的判别式](#grh-sec-link-discriminant)
  - [B.7 双链节和中的类格](#grh-sec-link-count)
  - [B.8 开胞腔估计的尺度](#grh-heading-120)
  - [B.9 开胞腔的有限位测度](#grh-sec-finite-cell-measures)
  - [B.10 有限位傅里叶估计](#grh-sec-finite-cell-fourier)
  - [B.11 标记向量的底项](#grh-sec-finite-cell-bottom)
  - [B.12 顶层核与属平均](#grh-sec-finite-cell-packets)
  - [B.13 能量中的有限位因子和实位因子](#grh-sec-finite-cell-energy)
  - [B.14 实位的贝塞尔积分](#grh-app-real-cell)
- [C 局部比较](#grh-app-local)
  - [C.1 主同余层上的两个矩](#grh-heading-144)
  - [C.2 层素数处的共轭平均](#grh-heading-145)
  - [C.3 阿基米德位上的迹匹配](#grh-sec-infinite-tests)
- [D 行格上的晶体上循环](#grh-app-crystalline-defect)
  - [D.1 跳跃窗口与剩余域上的弗罗贝尼乌斯](#grh-heading-148)
  - [D.2 整性条件下的局部周期估计](#grh-heading-149)
  - [D.3 局部损失的界](#grh-heading-167)
  - [D.4 损失总和](#grh-heading-170)
- [E 回到原有层的一阶计算](#grh-app-first-order-return)
  - [E.1 分裂辅助素数处的局部算子](#grh-subsec-fo-local-operator)
  - [E.2 有序辅助位的使用](#grh-subsec-fo-ordered-places)
  - [E.3 一阶系数](#grh-subsec-fo-first-order-coefficient)
  - [E.4 原格上的精确算子](#grh-subsec-fo-exact-return)
- [F 行系统和列系统的伽罗瓦表示](#grh-app-galois-rows)
  - [F.1 在定号成员处附接表示](#grh-heading-178)
  - [F.2 标记型与扭曲型](#grh-heading-179)
  - [F.3 截断系统及其归一化](#grh-heading-180)
  - [F.4 两个辅助局部算子](#grh-heading-181)
  - [F.5 有序辅助位的弗罗贝尼乌斯条件](#grh-heading-182)
- [参考文献](#grh-page-bibliography)

<a id="grh-page-opening"></a>

## 1 引言

<a id="grh-thm-grh"></a>

**定理 1.1**. 对任意狄利克雷特征$\chi$，$L(s,\chi)$在$0<\Re s<1$内的每个零点均位于直线$\Re s=1/2$上。更确切地说，在$\Re s>1/2$时有$L(s,\chi)\ne 0$。对主特征，须从该陈述中排除其在$s=1$处的极点。

证明比较同一族近乎张成的 θ 提升的余体积平方的两个界。上界来自一条整 θ 提升链上的整除关系。该上界的算术项包含两个素数幂平滑余项之差，以及较小尺度上的校正项。

为求下界，在每个有限位嵌入处选取一个反分圆扭曲，使它的前$m$个幂次同时满足塞尔默长度估计与归一化赫克值的界。这些幂次统一在原扭曲的导子所确定的层上使用。塞尔默估计控制原赫克格上格拉姆行列式在各有限位的分母。赫克值的界用于比较各次提升的体积。利用提升链的加权体积恒等式，并以可控方式补全短族，即可对同一组向量应用乘积公式。共同主项抵消，得到的素数幂余项的界获得因子$m^{-1}$所带来的改进，其中$m\asymp x^{1/2}$。

固定模数的素数定理控制较小尺度的余项，据此得到较大尺度上的单侧估计。用二次扭曲分离所得梅林变换中对数导数的极点。再用朗道引理排除临界直线右侧的零点，并通过函数方程得到临界带内的结论。

第[2](#grh-sec-data)节和第[3](#grh-sec-assembly)节建立比较框架，并从四个命题推出主定理。第[4](#grh-sec-parameter-choice)节和第[5](#grh-sec-hermitian-spaces)节确定参数、空间和测度。第[6](#grh-sec-spanning)至[8](#grh-sec-short-comparison)节构造短族并证明上界。第[9](#grh-sec-fit-twists)至[11](#grh-sec-lower-volume)节给出扭曲估计、原格上的有限位比较及下界。附录[A](#grh-app-coupled-derivatives)至[C](#grh-app-local)提供微分恒等式、开胞腔估计及局部比较。附录[D](#grh-app-crystalline-defect)至[F](#grh-app-galois-rows)给出晶体情形下的界、到整格的下降及伽罗瓦表示的构造。

<a id="grh-sec-data"></a>

## 2 素数幂余项与形式空间

设$q_0$为$18480$的正倍数，设$d$为模$q_0$同余于$q_0/2-1$的素数。于是$d\equiv7 \pmod 8$，且$d$与$q_0$互素。这是因为$(q_0/2-1)^2\equiv1\pmod{q_0}$且$8\mid q_0/2$。记$K=\mathbf Q(\sqrt{-d})$与$\chi_d(n)=(n/d)$，其中勒让德符号在$d$的倍数处延拓为零。

对于$q=1$或$q=q_0$，令

$$
\lambda_q(n)=\mathbf 1_{n\equiv1\ (q)}\Lambda(n)(1-\chi_d(n)).
$$

这里$\Lambda$是冯·曼戈尔特函数。以下使用整函数

$$
L^\natural(s,\psi)=
 \begin{cases}(s-1)L(s,\psi),&\psi\text{ 为主特征},\\
 L(s,\psi),&\psi\text{ 为非主特征}.
 \end{cases}
$$

固定$q,d$，定义

<a id="grh-eq-mean"></a>

$$
\begin{aligned}
 G_q(s)&=\frac{1}{\varphi(q)}\left(
  \sum_{\psi\bmod q}\left(
   \frac{(L^\natural)'(s,\psi\chi_d)}{L^\natural(s,\psi\chi_d)}
   -\frac{(L^\natural)'(s,\psi)}{L^\natural(s,\psi)}
  \right)-1\right),\\
 c_q&=\Re G_q(1).
 \end{aligned}
\tag{1}
$$

乘积$\psi\chi_d$是模$qd$的特征。狄利克雷函数在$1$处的非消失性，以及它在主特征情形的单极点，保证上式中的对数导数在该处正则。对$y\ge1$，定义余项

<a id="grh-eq-remainder"></a>

$$
R_q(y)=\sum_{n\le y}\lambda_q(n)
   \left(\frac1n-\frac1y\right)-\frac{\log y}{\varphi(q)}-c_q .
\tag{2}
$$

下面给出比较余体积所需的数据。固定$q_0,d$。三个实数尺度$x,x_1,b>1$和整数$m$满足

<a id="grh-eq-scales"></a>

$$
(\log b)^{100}\le x,\qquad x^{10^6}\le x_1,\qquad
 x_1^{10^6}\le b,\qquad \sqrt{x}\le m\le2\sqrt{x}.
\tag{3}
$$

若$m=2^u$，置$s=22u$、$N_1=q_0\,2^s3^{\lfloor\log_3 s\rfloor+5}$及$E=K(\zeta_{N_1})$，其中$\zeta_{N_1}$是本原单位根。$K$的固定嵌入的所有复延拓给出$E$的无穷位$\Phi$的指标，记$f=|\Phi|$。由$d\nmid N_1$可知，$K$与$\mathbf Q(\zeta_{N_1})$在$\mathbf Q$上线性不交。因此，按对$\zeta_{N_1}$的作用，将$\Phi$等同于$(\mathbf Z/N_1\mathbf Z)^\times$。令$A=\{\tau\in\Phi:\tau\equiv1\bmod q_0\}$。到$(\mathbf Z/q_0\mathbf Z)^\times$的约化映射是满射，因而$f=\varphi(q_0)|A|$。所需数据还包括位的非空集合$B$，这些位均属于类$-1\bmod q_0$，且$|A|\le |B|\log b$。令$a$为不小于$xb$的最小$N_1$倍数。定义$\sigma\in\Phi$处的名义阶为

$$
w(\sigma)=
 \begin{cases}a/x,&\sigma\in B,\\ a/x_1,&\sigma\notin B.\end{cases}
$$

给$\Phi$中的元素作标记时，与$N_1$互素的整数用其单位类标记，与$N_1$不互素的整数用单位元类标记。记此标记为$[n]$。对$u>0$，定义

$$
P(u,\tau)=
  \sum_{n\le a}\Lambda(n)(1-\chi_d(n))
   \left(\frac{u}{n}-w([-n]\tau)\right)_+ ,
 \qquad z_+=\max(z,0).
$$

整除$N_1$的每个素数都在$K$中分裂。因此，满足$\Lambda(n)(1-\chi_d(n))\ne0$的项必有$(n,N_1)=1$。为验证分裂，取$c=(1+\sqrt{-d})/2$，其范数为$(d+1)/4$。整除$N_1$的素数都整除该范数，且$(c)+(\overline c)=\mathcal O_K$。整除$(c)$的惰性素数也会整除$(\overline c)$。由于$K$的判别式为$-d$，整除$N_1$的素数均不分歧。

记$c_1$为$c_q$在$q=1$处的值。在$a$阶导数之和中，共同减去的量为

$$
P_* = a\left(\log a+c_1-\frac1f\sum_{\sigma\in\Phi}\log w(\sigma)\right),
 \qquad
 \mathcal R=\sum_{\tau\in A}\bigl(P(a,\tau)-P_*\bigr).
$$

下面给出后文所用的精确分布恒等式。

<a id="grh-lem-distribution"></a>

**引理 2.1**. 对上述素数幂权重，有

<a id="grh-eq-distribution"></a>

$$
\mathcal R=a\left\{|B|\bigl(R_{q_0}(x)-R_{q_0}(x_1)\bigr)
                  +|A|R_1(x_1)\right\}.
\tag{4}
$$

*证明。* 对每个有贡献的$n$，乘以$[-n]$把$A$双射到$q_0$上方的$-n$的剩余类。当$n\equiv1\bmod q_0$时，恰有$|B|$种$\tau\in A$的选择使$[-n]\tau$属于$B$。在其他情形下，选择数为零。对$y=x,x_1$，当$n\le y$时有$(a/n-a/y)_+=a(1/n-1/y)$，当$n>y$时贡献为零。由于$x\le x_1\le b\le a$，两个权重均可去掉在$a$处的截断。由此得到

$$
\begin{aligned}
a^{-1}\sum_{\tau\in A}P(a,\tau)
 &= |A|\sum_{n\le x_1}\lambda_1(n)(1/n-1/x_1)\\
 &\quad+|B|\sum_{n\le x}\lambda_{q_0}(n)(1/n-1/x)\\
 &\quad-|B|\sum_{n\le x_1}\lambda_{q_0}(n)(1/n-1/x_1).
\end{aligned}
$$

右端的对数项与常数项之和为

$$
|A|(\log x_1+c_1)+
 |B|\frac{\log x-\log x_1}{\varphi(q_0)}.
$$

根据$w$与$f=|A|\varphi(q_0)$的定义，上式等于$|A|P_*/a$。 ◻

<a id="grh-heading-3"></a>

### 2.1 余体积与指数

自守部分使用$k=r+1-m$，其中$r$是$[x^5,3x^5]$中$3$的幂。源是秩为 $k$ 的定酉群上的代数形式空间。有两个分裂素数 $g_0,g_1$ 和一个分裂素数 $N$。我们写 $g=g_0g_1$。在 $E$ 超过 $g$ 的选定位置 $v$ 处，等级 $r$ 中的主同余层的降低给出 $\mathsf G=\prod_v\mathrm{GL}_r(\mathbf F_v)$。维度为 $D$ 的目标 $W$ 是在第 [6](#grh-sec-spanning) 节中指定的实秩一投影中，秩为 $r$ 的第一组 $U(Y_0)$ 的主同余层形式上的正交中心幂等 $e_0$ 的图像。投影仪 $e_0$ 是有限类型元组的总和，由具有非零常数项的 $r$ 次无平方因子的首一多项式索引。在每一级素数上，至少有一个标签与原根不可约。任何标签都不能在被驯服指数 $M_\omega=(q_0d)^{s+6}$ 杀死的剩余域中具有根。第一步的秩 $r$ 群是 $\varrho=m/2-1$ 双曲平面和秩 $k+1$ 的中间空间上的群，分裂素数 $N$ 位于其负线上。庞加莱映射从列空间开始。它对 $N$ 分支列的限制，在所有平移中按相同的非零跷跷板常数进行缩放，后面是 $|\mathsf G|e_0 s$ 、 $s\in\mathsf G$。因此，这两次比较涉及 $g$ 级别的一个目标空间。

扭曲$\vartheta$是重量为零的反分圆字符，驯导子与$gN$不相交。其共轭导体具有不相交的支撑。在整个链中，使用$\vartheta$最初选择的位置处的水平，包括当其残基特征的幂在那里微不足道时。允许使用平凡特征。$m$个提升的复合$\Theta_\vartheta$定义在主同余层空间$V$上，使用第$j$个提升中的$\vartheta^j$。比较使用其对$W$的限制。设$W_\vartheta$为接受提升的空间。

空间$W_\vartheta$在类和归一化中具有彼得松个乘积。在此归一化中，具有阶$a_c$稳定剂的级别类别与权重$1/a_c$一起出现。它的值是指示权重的多项式表示形式的向量，具有固定的有理Weyl 格拉姆形式。设$\mathbf C_\ell$是$\overline{\mathbf Q}_\ell$的补全，加上$|\ell|_\ell=\ell^{-1}$。在嵌入$\iota\colon \mathbf C\hookrightarrow\mathbf C_\ell$处，$W_\vartheta$中的整模块由每个类别中的值属于局部外尔格的形式组成，由该类别的有限阿代尔的代表进行传输。它用$\mathcal L_{\vartheta,\iota}$表示，带有标量环$\mathcal O_\iota=\iota^{-1}(\mathcal O_{\mathbf C_\ell})$。对于元组$y$和$\sigma\in\operatorname{Aut}(\mathbf C)$，写

$$
\mathcal V_\sigma(y)=\det\!\bigl[
  \langle(\Theta_1y_i)^\sigma,(\Theta_1y_j)^\sigma\rangle
 \bigr]_{i,j}.
$$

在取厄米个乘积之前，将自同构应用于有限类和中的坐标。共轭形式的这种描述使其正性直接来自正的韦伊格拉姆形式。

如果对于每个有限素数集$T$存在满足$\sum_{\ell\in T}e_\ell\le\delta$的实数$e_\ell$，则该元组的索引最多为$\delta$，具有以下性质。给定$\ell,\iota,\vartheta$和$\ell$素数到$\vartheta$的导体，存在一个矩阵$U=(u_{ij})$超过$\mathcal O_\iota$使得

<a id="grh-eq-index"></a>

$$
|\iota(\det U)|_\ell\ge e^{-e_\ell},
 \qquad
 \sum_j u_{ij}\Theta_\vartheta y_j\in\mathcal L_{\vartheta,\iota}
 \quad\text{对任意 }i .
\tag{5}
$$

指数$e_\ell$与$\ell$处的嵌入和扭曲相同。为每个人单独选择矩阵。

要指定常见的主要术语，请输入

$$
\Omega=\frac{2\pi}{\operatorname{rd}_E}
           \exp\!\left(\gamma-\frac{L'(1,\chi_d)}{L(1,\chi_d)}\right),
 \qquad
 J(j)=\log(j!)-j\log(\Omega/g),
$$

其中$\operatorname{rd}_E=|\operatorname{disc}(E)|^{1/[E:\mathbf Q]}$和$\gamma$是欧拉常数。将$w(\sigma)$填入$w_0(\sigma)$，四舍五入为$N_1$的倍数，再加上$r^8$。定义

$$
H=mk\sum_{\sigma\in\Phi}
   \bigl(J(w_0(\sigma))-P(w(\sigma),\sigma)\bigr),\qquad
 \mathcal B=fa(\log b)^3 .
$$

余体积范围内的误差容限为$\mathcal B_{\mathrm{cov}}=\mathcal B\log b$。设$\overline w=f^{-1}\sum_\sigma\log w(\sigma)$和$G=\log(g\,\operatorname{rd}_E/(2\pi))$。层素数$N$与$1\bmod M_\omega^2$全等，其对数在从$\sqrt{\log b}$开始的长度区间内选取

$$
\lambda=m(\overline w+G)-G-\tfrac{15}{2}\log b.
$$

<a id="grh-sec-notation-conventions"></a>

### 2.2 记号与约定

对于$q=1$或$q=q_0$，$R_q(y)$是[(2)](#grh-eq-remainder)中的素数幂平滑余项。我们为主体$\psi$写$L^\natural(s,\psi)=(s-1)L(s,\psi)$，否则写$L^\natural(s,\psi)=L(s,\psi)$。余体积比较评估$x$和$x_1$处的余数，以及$\log x_1=x^{\varepsilon/6}$和$\log b=x^\varepsilon$。这里$b$是尺寸参数，$x$在$q_0,d,\varepsilon$固定的情况下趋于无穷大。

在 $K(g)$ 处的主同余层空间 $V$ 上，中心幂等 $e_0$ 选择 $W=e_0 V$。复合材料 $\Theta_\vartheta$ 在 $j$ 升降机中使用 $\vartheta^j$，水平由 $\vartheta$ 的原始支撑规定。[5](#grh-sec-hermitian-spaces) 节的 Haar 测度将体积一赋予有限格稳定器，并在实处使用紧对偶归一化。商使用有理点上的计数度量。稳定器阶 $a_c$ 的确定类别具有类别总和权重 $1/a_c$。定义 $\Theta_\vartheta$ 的链中的每个 θ 积分都除以其源级别的体积。

在系数位置$(\ell,\iota)$处，我们将$\iota$视为嵌入$\mathbf C\hookrightarrow\mathbf C_\ell$并使用$|\ell|_\ell=\ell^{-1}$和$v_\ell(\ell)=1$。对于$\mathbf Q_\ell$的有限扩展的整数环$O$，$\mathop{\mathrm{length}}_O$表示普通的$O$模长度，$\operatorname{len}_\ell=\mathop{\mathrm{length}}_O/e(O/\mathbf Z_\ell)$表示。因此$O/\ell O$的归一化长度是1。

格$\mathcal L_{\vartheta,\iota}$由$\iota$处的传输Weyl格定义，$\mathcal V_\sigma(y)$是将$\sigma$应用于其类值坐标后未扭曲提升的余体积的平方。常用主项为$H$，误差容限为$\mathcal B_{\mathrm{cov}}$。命题[3.3](#grh-prop-long)中，$V_{\mathrm{up}}$是假设$\mathcal V_\sigma(y)\le e^{V_{\mathrm{up}}}$中每$\sigma$的指数，$\delta$是[(5)](#grh-eq-index)的指数界。我们使用粗体表示$\mathbf Q,\mathbf C$，黑板粗体表示阿德尔$\mathbb A$，书法字母（例如$\mathcal O,\mathcal L$）表示整数和格环，以及Fraktur字母（例如$\mathfrak p$）表示理想。$\mathop{\mathrm{tr}}$、$\mathop{\mathrm{ord}}$、$\mathop{\mathrm{length}}$等运算符是直立的。

<a id="grh-sec-assembly"></a>

## 3 四个命题及其应用

以下存在性及比较结论共同涉及前述构造。上界与下界涉及同一组映射及整模，它们均由存在性命题中的数据确定。

<a id="grh-prop-data"></a>

**命题 3.1** (比较数据的存在性). 固定满足上述条件的$q_0,d$，并固定$0<\varepsilon<1/100$。对每个充分大的实数$x$，构造给出满足[(3)](#grh-eq-scales)且满足下式的数据

<a id="grh-eq-scales-exact"></a>

$$
\log b=x^\varepsilon,\qquad
 \log x_1=x^{\varepsilon/6},\qquad
 |A|\le |B|\log b .
\tag{6}
$$

上述各秩、层、扭曲映射族及实数均属于同一组数据，且$(10^6\log x)^2\le\log x_1$。其目标空间的维数为正，共同主项满足

<a id="grh-eq-crude-main"></a>

$$
|H|+m|\mathcal R|\le b^2x^{99}.
\tag{7}
$$

<a id="grh-prop-short"></a>

**命题 3.2** (一族短提升). 对命题[3.1](#grh-prop-data)中的数据，$W$中存在一个线性无关的元组$y_1,\ldots,y_n$，其指数至多为$\delta$，且满足

<a id="grh-eq-short-index"></a>

$$
\begin{aligned}
n&\ge(1-4/b^2)D,
 &
 \delta&\le5D\log(1+b^2)\mathcal B,
\end{aligned}
\tag{8}
$$

<a id="grh-eq-short-vol"></a>

$$
\begin{aligned}
\mathcal V_\sigma(y)&\le
     \exp\{n(H-m\mathcal R+\mathcal B_{\mathrm{cov}})\}
     &&(\sigma\in\operatorname{Aut}(\mathbf C)).
\end{aligned}
\tag{9}
$$

<a id="grh-prop-long"></a>

**命题 3.3** (余体积下界). 对同一组数据，设$y_1,\ldots,y_n$在$W$中线性无关，且$n\ge(1-4/b^2)D$、指数至多为$\delta$。若对每个$\sigma$都有$\mathcal V_\sigma(y)\le e^{V_{\mathrm{up}}}$，则

<a id="grh-eq-long"></a>

$$
D(H-3\mathcal B_{\mathrm{cov}})\le V_{\mathrm{up}}+2\delta .
\tag{10}
$$

<a id="grh-prop-zeros"></a>

**命题 3.4** (单侧零点判据). 设$8\mid q_0$。令$a_0$为模$q_0$的单位类，且$a_0\equiv7\bmod 8$。设$\beta>1/2$。假设对每个素数$d\equiv a_0\bmod q_0$，均有$R_{q_0}(x)\le x^{\beta-1}$对充分大的实数$x$成立，其中阈值可依赖于$d$。则对任意$\psi\bmod q_0$以及满足$\Re\rho>\beta$的任意$\rho$，均有$L^\natural(\rho,\psi)\ne0$。

<a id="grh-heading-6"></a>

### 3.1 分歧素数的选取

矮家庭在$A$的每个地方都使用惩罚$a\log N$。定义

$$
H_{\rm row}=H+m\sum_{\tau\in A}\bigl(J(a)-P(a,\tau)\bigr)
                 -|A|a\log N .
$$

这是[4.3](#grh-sec-archimedean-size)节中的$H_N$。使用$\log N\ge\lambda$及其项$-\tfrac{15}{2}\log b$，计算得出$H_{\rm row}\le H-m\mathcal R+\mathcal B$。同一部分显示$|H|+m|\mathcal R|=o(b^2)$，从而给出[(7)](#grh-eq-crude-main)。又$a\ge xb$给出$b\le \mathcal B_{\mathrm{cov}}$。

<a id="grh-heading-7"></a>

### 3.2 主项抵消

从命题[3.2](#grh-prop-short)中取出元组并放入$h=H-m\mathcal R+\mathcal B_{\mathrm{cov}}$。将命题[3.3](#grh-prop-long)与$V_{\mathrm{up}}=nh$一起应用。独立给出$n\le D$，[(7)](#grh-eq-crude-main)给出$-h\le b^2 x^{99}$。因此，当$h<0$时，元组中缺失的维度的成本也是有界的：

$$
nh=Dh+(D-n)(-h)\le Dh+4D x^{99}.
$$

与指数界限一起给出

$$
D(H-3\mathcal B_{\mathrm{cov}})\le
 D(H-m\mathcal R+\mathcal B_{\mathrm{cov}})+4Dx^{99}
    +10D\log(1+b^2)\mathcal B.
$$

特别是

<a id="grh-eq-star-reduction"></a>

$$
m\mathcal R\le4\mathcal B_{\mathrm{cov}}+4x^{99}+10\log(1+b^2)\mathcal B
             \le fa(\log b)^5
\tag{11}
$$

对于足够大的$x$尺度[(6)](#grh-eq-scales-exact)。对于最后一个不等式，除以$\mathcal B_{\mathrm{cov}}$。由于$a\ge xb=x\exp(x^\varepsilon)$和$f\ge1$，$x^{99}/\mathcal B_{\mathrm{cov}}$趋于零。比率$\log(1+b^2)/\log b$趋于$2$。最终得到的有界表达最多是$\log b$。该计算既不使用$\mathcal R$也不使用$H$的符号。

短族涉及所有地方的单一理性缩放。[6](#grh-sec-spanning)节中的等级估计和[8](#grh-sec-short-comparison)节中的整除性估计分别输入其未缩放和缩放图像。

[11](#grh-sec-lower-volume)节从有限分母界和 theta 比较得出下比较。两个积分测试在单个 Gram 配对的每个参数中对原始元组的索引进行一次充电。

<a id="grh-heading-8"></a>

### 3.3 第二尺度上的估计

$R_q$的归一化在这里很重要。让$E_q(t)=\sum_{n\le t}\lambda_q(n)-t/\varphi(q)$。对于固定的$q,d$和每个$J>0$，级数中的素数定理给出

<a id="grh-eq-pnt-error"></a>

$$
E_q(t)=O_{q,d,J}\!\left(t(\log t)^{-J}\right).
\tag{12}
$$

事实上，将 Siegel--Walfisz\[[28](#grh-bib-mv), Corollary 11.19\]应用于单位类模$qd$，这是固定的。类模$q$是$1$。在单位模$d$上，权重$1-(a/d)$之和为$d-1$，由中国剩余定理得出主项$t/\varphi(q)$。$d$中的素数幂贡献$O(\log t)$。素数幂素数的除法$q$不属于类$1\bmod q$。对于$q=1$，相同的论证仅使用模$d$的类。

逐项积分$\int_n^y t^{-2}\,dt=1/n-1/y$得出

$$
R_q(y)=\int_1^y E_q(t)\frac{dt}{t^2}-c_q.
$$

对于$\Re s>1$，特征正交性和欧拉积给出

$$
G_q(s)=\sum_{n\ge1}\lambda_q(n)n^{-s}
             -\frac{s}{\varphi(q)(s-1)}
       =s\int_1^\infty E_q(t)t^{-s-1}\,dt .
$$

减法计算单个主特征：$\psi\chi_d$对于每个$\psi\bmod q$都是非主数。对于实数$s\downarrow1$、[(12)](#grh-eq-pnt-error)和$J>1$给出积分的可积主函数。因此$G_q(1)=\int_1^\infty E_q(t)t^{-2}\,dt$是实数并且等于$c_q$。将$J=B_0'+1$代$B_0'>0$，得

<a id="grh-eq-pnt-smoothed"></a>

$$
|R_q(y)|=\left|\int_y^\infty E_q(t)\frac{dt}{t^2}\right|
                =O_{q,d,B_0'}\!\bigl((\log y)^{-B_0'}\bigr).
\tag{13}
$$

使用[(11)](#grh-eq-star-reduction)和$f=\varphi(q_0)|A|$解[(4)](#grh-eq-distribution)为$R_{q_0}(x)$。同时命题[3.1](#grh-prop-data)中的$x_1$给出

$$
\begin{aligned}
R_{q_0}(x)
 &\le \frac{\varphi(q_0)(\log b)^6}{m}
          +|R_{q_0}(x_1)|+(\log b)|R_1(x_1)|\\
 &\le \varphi(q_0)x^{-1/2+6\varepsilon}
          +O_{q_0,d,\varepsilon}(x^{-2}).
\end{aligned}
$$

最后一行选择[(13)](#grh-eq-pnt-smoothed)中的$B_0'\varepsilon/6\ge3$； $\log x_1=x^{\varepsilon/6}$和$\log b=x^\varepsilon$。因子$\log b$之前的两个余数的大小都是$O(x^{-3})$。为所需类别的每个固定$d$和所有足够大的实数$x$获得界限。$d$中的一致性是不必要的。

<a id="grh-heading-9"></a>

### 3.4 推广到所有特征

令$\chi$为对$q\ge1$取模的字符，并代入$q_0=18480q$。将$\chi$归纳为字符$\psi\bmod q_0$。他们的欧拉积因因子$1-\chi(p)p^{-s}$、$p\mid q_0$、$p\nmid q$而不同。自$|\chi(p)p^{-s}|<1$起，$\Re s>0$中的每个都是非零。乘积的等式从$\Re s>1$亚态延伸。若$\Re\rho>1/2$，则取

$$
1/2<\beta<\min\{1,\Re\rho\},\qquad
 0<\varepsilon<\min\{1/100,(\beta-1/2)/6\}.
$$

对于每个质数$d\equiv q_0/2-1\bmod q_0$，第二个尺度的界限最终给出$R_{q_0}(x)\le x^{\beta-1}$。将命题[3.4](#grh-prop-zeros)应用于该剩余类别。它排除$L^\natural(s,\psi)$处$\rho$处的零。若$\rho=1$且原字为主，则$L$具有陈述中指定的极点。在所有其他有问题的点上，$L(\rho,\chi)\ne0$通过欧拉因子的比较。

对于导子$q'$的原始特征，条带$0<\Re s<1$中的完整函数为

$$
(q'/\pi)^{(s+a_\chi)/2}\,
      \Gamma((s+a_\chi)/2)\,L(s,\chi),
 \qquad (-1)^{a_\chi}=\chi(-1),\quad a_\chi\in\{0,1\}.
$$

补全与该条中的$L$具有相同的零，并且函数方程反映$\rho$处的零到$1-\rho$处$\overline\chi$的补全的零。反射方程对于导子$1$的平凡本原特征也有效，其中完成的 zeta 函数的极点位于开放带之外。因此，半平面结果排除了条带中$\Re s=1/2$左侧的零。对于原始字符，与其原始诱导子相关的欧拉因子在整个开放带中再次不为零。由此由命题[3.1](#grh-prop-data)-[3.4](#grh-prop-zeros)证明定理[1.1](#grh-thm-grh)。

<a id="grh-heading-10"></a>

### 3.5 单侧零点判据的证明

对于$\beta\ge1$，该断言是根据$\Re s>1$中的收敛欧拉积得出的。我们可以假设$\beta<1$。

二次扭曲的作用是分离对数导数之和的极点。我们首先建立这种分离所需的不为零。固定模数$q$、实数$T_0\ge0$和$1/2<\beta<1$。对于素数$d\equiv7\bmod8$模$q$的任何单位类，该类中存在$d$，使得所有$L(s,\psi\chi_d)$、$\psi\bmod q$在

$$
\Re s\ge\beta,\qquad |\Im s|\le T_0 .
$$

为了看到这一点，让 $\psi_0$ 成为固定 $\psi$ 的原始诱导子。$\psi_0$ 与 $\chi_d$ 的扭转是原始的，因为这两个导子是互质的。$\psi\chi_d$ 的额外欧拉因子在 $\Re s>0$ 中没有零。它足以限制有限多个 $\psi_0$ 中每一个的本原扭曲的异常素数。

对于$j\in\{0,1\}$，输入$g_j(u)=u^j e^{-\pi u^2}$。对于以 1 为界的序列$c$，定义

$$
\theta_{d,c}(t)=\sum_{n\ge1}c(n)\left(\frac{-d}{n_{\rm odd}}\right)
                       g_j(nt),
$$

其中$n_{\rm odd}$是$n$的奇数部分，符号是雅可比。在选定的素数$d$处，二次互易和$(2/d)=1$将该符号标识为$\chi_d(n)$。设$T\ge1$、$X\le T^2$、$\eta>0$。对于$t\ge T^{-1}$，平方的展开给出

<a id="grh-eq-theta-mean"></a>

$$
\sum_{1\le d\le X}|\theta_{d,c}(t)|^2
       \ll_\eta T^2 t^{-1-2\eta}.
\tag{14}
$$

事实上，当$nm$或$2nm$是一个正方形时，用$T^2$作为$d$和$g_j(u)\ll_\eta u^{-1/2-\eta}$的内和。对于$nm$一个方格，写下$n=a v^2$、$m=a w^2$以及相同的无方格部分$a$。$a,v,w$中得到的级数收敛。对于$2nm$，正方形使用与$2n,m$相同的参数，仅引入一个常数。在其他情况下，$d$-和中的字符是非主模$nm$的奇数部分。 Pólya--Vinogradov 也为这个原语字符\[[28](#grh-bib-mv), Theorem 9.18\]将总和限制为$O(\sqrt{nm}\log(2nm))$。对于$g_j(u)\ll_\eta u^{-3/2-\eta}$，自$\sum_{n,m}(nm)^{-1-\eta}\log(2nm)<\infty$以来，所得序列以$O_\eta(t^{-3-2\eta})$为界。这最多是[(14)](#grh-eq-theta-mean)的右边。

将[(14)](#grh-eq-theta-mean)对$dt/\sqrt t$的柯西-施瓦茨界积分得出

$$
\sum_{1\le d\le X}\int_{1/T}^\infty
             |\theta_{d,c}(t)|\,\frac{dt}{\sqrt t}
       \ll_\eta T^{2+\eta}.
$$

选择$T=(qX)^{1/2}$，使用$c=\psi_0$和$c=\mu\psi_0$，其中$\mu$是莫比乌斯函数，并取$\psi_0\chi_d$的奇偶校验为$j$，对于这些$d$来说这是固定的。在最多$O_{q,\eta}(X^{1-\eta/2})$个素数的集合之外，$\chi=\psi_0\chi_d$的两个积分之和最多为$T^{2\eta}$。

对于这个宇称和导子$Q\le T^2$的本原非主$\chi$，写$\theta_\chi(t)=\sum_{n\ge1}\chi(n)g_j(nt)$。通过泊松求和得到的 theta 变换给出

$$
|\theta_\chi(t)|=(\sqrt Q\,t)^{-1}
                |\theta_{\overline\chi}(1/(Qt))| .
$$

特别是，使用$Q\le T^2$和$|\theta_{\overline\chi}|=|\theta_\chi|$，$\int_0^{1/T}|\theta_\chi(t)|\,dt/\sqrt t$由其从$1/T$到无穷大的积分界定。让$G_j(s)=\tfrac12\pi^{-(s+j)/2}\Gamma((s+j)/2)$。$\theta_\chi$与$t^{s-1}dt$的梅林变换是$G_j(s)L(s,\chi)$，先经过绝对收敛，再经过theta变换。写$M_{\mu\chi}(s)=\int_{1/T}^\infty t^{s-1}\theta_{\mu\chi}(t)\,dt$。在条带$1/2\le\Re s\le2$上，考虑

$$
G_j(s)^2-G_j(s)L(s,\chi) M_{\mu\chi}(s).
$$

它在条带上以积分公式为界，左边缘以尾积分上的两个界限为界$O(T^{4\eta})$。在右边缘，$L(s,\chi)^{-1}$的欧拉积显示从$0$到$1/T$的差异是$\theta_{\mu\chi}$积分的$G_j(s)L(s,\chi)$倍。由于$\sum_n|g_j(nt)|\ll t^{-1}$为$0<t\le1$，此贡献为$O(1/T)$。三线不等式给出了条带内$\Re s\ge1/2+9\eta$上的边界$O(T^{-2\eta})$。在$L(s,\chi)$为零时，表达式等于$G_j(s)^2$，它在$1/2\le\Re s\le1,\ |\Im s|\le T_0$上远离零。对于所有大的$T$，这排除了非例外素数的零。选择$0<9\eta<\beta-1/2$。规定级数中的素数定理提供了$\gg_q X/\log X$个合格的素数，超过了有限多个诱导字符的例外集的并集。这证明了所断言的不消失。

现在将$L^\natural(s,\psi)$之一与$\Re\rho>\beta$固定为可能的零$\rho$，取$q=q_0$和$T_0=|\Im\rho|$，并选择如上的$d$。$G_q,R_q$的定义适用于每一个这样的互质对$q,d$。在$\Re s>1$中，将素数幂和对数项积分得出

$$
\int_1^\infty R_q(x)x^{-s}\,dx
                =\frac{G_q(s)/s-c_q}{s-1}.
$$

该表达式亚态地延伸至$\Re s>0$。从$G_q(1)=c_q$开始，在$1$处有规律。远离$1$，其可能的极点很简单，有残数

$$
\frac{\sum_{\psi\bmod q}\bigl(
   \mathop{\mathrm{ord}}_z L^\natural(s,\psi)-\mathop{\mathrm{ord}}_z L^\natural(s,\psi\chi_d)
                         \bigr)}
      {\varphi(q) z(1-z)} .
$$

这里$\mathop{\mathrm{ord}}_z$表示$s=z$处的顺序。在实点$z\in(\beta,1)$处，根据$d$的选择，分子是非负的。

根据命题[3.4](#grh-prop-zeros)的假设，$A(x)=x^{\beta-1}-R_q(x)$最终是非负的。其梅林变换为

$$
\int_1^\infty A(x)x^{-s}\,dx
      =\frac1{s-\beta}-\frac{G_q(s)/s-c_q}{s-1}.
$$

如果其收敛横坐标是一个实点$z>\beta$，则变换将在朗道引理处有一个奇点\[[28](#grh-bib-mv), Lemma 15.1\]。实轴上$1$或其右侧不存在奇点。根据前面的留数公式，在$(\beta,1)$中的实极点处，留数必须为负。从右侧接近这样的极点将使变换趋于负无穷大，而最终非负部分的贡献是非负的，并且初始有界区间贡献有界函数。这是不可能的。因此$\Re s>\beta$中的变换是全纯的。在$\rho$处，扭转阶数为零，未扭转阶数之和为正。如$\rho\ne1$，该公式给出了一个真正的极点，即矛盾。这就证明了命题[3.4](#grh-prop-zeros)。

<a id="grh-page-parameters"></a>

<a id="grh-sec-parameter-choice"></a>

## 4 比较所需数据的选取

如命题[3.1](#grh-prop-data)中修正$q_0,d,\varepsilon$。本节中$x$的所有阈值可能取决于这三个数字。设置$\log b=x^\varepsilon$和$\log x_1=x^{\varepsilon/6}$。取$m$和$r$分别是$2$和$3$的最小幂至少$x^{1/2}$和$x^5$。对于大的$x$，这些选择满足[(3)](#grh-eq-scales)、$(10^6\log x)^2\le\log x_1$和$6\log\log x_1=\log\log b$。最后一个数量的增长超出了仅取决于$q_0,d$的任何常数。有了$s=22\log_2 m$和$c=\lfloor\log_3 s\rfloor+5$，我们有

$$
s\le32\log x,\qquad x^{11}\le2^s\le 2^{22}x^{11},\qquad
 |A|=2^s3^c\le243s\,2^s .
$$

$|A|$的公式是两个数的商，使用$2,3\mid q_0$。

<a id="grh-heading-12"></a>

### 4.1 阶较高的位的集合

写$\phi\colon (\mathbf Z/N_1\mathbf Z)^\times\to(\mathbf Z/2^s\mathbf Z)^\times$表示减少。我们选择$-1\bmod q_0 3^c$类中的$B$，具有$|B|\ge |A|/\log b$和以下属性。对于$\sigma,\tau,\rho\in B$和$0<i<j\le324s$，

<a id="grh-eq-three-place"></a>

$$
\phi(\tau/\sigma)^j=\phi(\rho/\sigma)^i
     \quad\Longrightarrow\quad \phi(\tau/\sigma)=1 .
\tag{15}
$$

输入$u=1+q_0 3^c$，单位模$N_1$。如果是$v=v_2(q_0)$，则$h\ge0$是$v\ge2$和$v_2(u^{2^h}-1)=v+h$。在每次平方时，因子$u^{2^h}+1$的估值为一。由于$\phi(u)$的阶数是2的幂，所以大$x$就是$2^{s-v}$。

选择一个整数$n>264/\varepsilon$，放入$J_0=324s$，取$2$的最大次方，即$M$，带$M^n\le 2^s/\log x_1$。对于大$x$、$M\ge2$和

$$
\frac{2^s}{2^n\log x_1}<M^n\le\frac{2^s}{\log x_1},\qquad
 (J_0M)^n\le2^{s-v}.
$$

确实，$2^v J_0^n/\log x_1\to0$。在$n$个位置的数字$0,\ldots,M-1$的$M^n$个向量中，有一组$\mathcal S$个至少$M^n/(nM^2)$个向量，具有共同的平方欧几里得范数，因为范数平方取从$0$到$n(M-1)^2$的整数值。与$a\in\mathcal S$类关联到$-u^{[a]}$类，其中$[a]=\sum_{h=0}^{n-1}a_h(J_0M)^h$。让$B$由这些类组成。它们的指数低于$\phi(u)$的顺序，因此类别是不同的，并且$\phi$是$B$上的单射。

对于三个向量$a,b',c'\in\mathcal S$，[(15)](#grh-eq-three-place)中的等式给出$j[b']\equiv i[c']+(j-i)[a]\pmod{2^{s-v}}$。两边都在$(J_0M)^n$以下，并且其数字都小于$J_0M$。因此$b'=(i/j)c'+(1-i/j)a$。平方欧氏范数的严格凸性给出$a=b'=c'$。最后，

$$
|B|\ge\frac{M^n}{nM^2}
      >\frac{2^s}{2^n n\,x^{\varepsilon/6}(2^{22}x^{11})^{2/n}}.
$$

指数$\varepsilon/6+22/n$小于$\varepsilon/4$。与$|A|\le243s\,2^s$比较，证明了大$x$所需的基数。

<a id="grh-heading-13"></a>

### 4.2 标记素数与层

设置$M_\omega=(q_0d)^{s+6}$和$Q=M_\omega^2$。我们有$N_1d\mid M_\omega$因为$2,3\mid q_0$和$c\le s+5$。对于大的$x$，每个区间$(e^U,e^{U+1}]$和$U\ge10\log b$都包含一个与$1\bmod Q$全等的素数。确实是$Q=x^{O_{q_0,d}(1)}$，并且可以在这个范围内用$Q\le U^{A_0}$固定$A_0$。减去两个 Siegel--Walfisz 估计\[[28](#grh-bib-mv), Corollary 11.19\]给出区间内的加权素幂和：

$$
\frac{(e-1)e^U}{\varphi(Q)}
     +O_{A_0}\bigl(e^U e^{-c_0\sqrt U}\bigr),\qquad c_0>0 .
$$

通过分别计算每个指数可能的底数，真素数幂的权重是$O(e^{(U+1)/2}(1+U)^2)$。两个错误都是$o(e^U/\varphi(Q))$统一为$U\ge10\log b$。

在不相交区间中取$|\operatorname{Cl}(K)|+1$这样的素数，其左端点$10\log b+2i$在对数刻度上，$0\le i\le|\operatorname{Cl}(K)|$。对于大的$x$，它们位于$[b^{10},b^{11}]$中。他们在$E$中彻底分裂。事实上，$E\subset\mathbf Q(\zeta_{N_1d})$和它们的类模$N_1d$是$1$。对于场包含，二次高斯和$\tau=\sum_{a\bmod d}\chi_d(a)\zeta_d^a$满足$\overline\tau=-\tau$和$|\tau|^2=d$；第一个恒等式是将$a$替换为$-a$，第二个恒等式是对两个非零残基的比率求和。

在每个素数上方选择一个$K$的素理想。两个，说$g_0,g_1$上面的$\mathfrak p_0,\mathfrak p_1$，有相同的理想阶层。因此$\mathfrak p_0\overline{\mathfrak p_1}=(\pi_g)$为$K$和$\pi_g\overline{\pi_g}=g_0g_1$的整数$\pi_g$。$E$的素数除以$g_i$之上的$\overline{\pi_g}$，在每个共轭对中给出一个素数。每个$i$有$f$个这样的素数，基数$g_i$有剩余域个。

$\mathbf Q(\zeta_{N_1d})$的根判别式至多是$N_1d$。事实上，在原根处对$T^{N_1d}-1$的分圆因式分解表明$\Phi_{N_1d}'(\zeta_{N_1d})$按分圆顺序除以$N_1d$。采用规范限制了顺序的判别式。判别塔公式给出$\log\operatorname{rd}_E=O_{q_0,d}(\log x)$。从$a=xb+O(N_1)$和$\log x_1=o(\log b)$开始，我们在$\sigma$中统一有$\log w(\sigma)=(1+o(1))\log b$。还有

$$
(20-o(1))\log b\le G\le(22+o(1))\log b .
$$

因此$m\log b\le\lambda\le29m\log b$为大$x$。初步估计给出$N\equiv1\bmod Q$和$\lambda<\log N\le\lambda+1$，因此

$$
\lambda\le\log N\le\lambda+\sqrt{\log b},\qquad
 \log N\le30m\log b .
$$

该素数与 $g_0,g_1$ 不同。由于 $N\equiv1\bmod4$， $N$ 是两个整数平方和。接下来是 $N$ 和 $u+\sqrt{-1}$ 中 $\mathbf Z[\sqrt{-1}]$ 的最大公约数，其中 $u^2\equiv-1\bmod N$。因此$\pi_N\in\mathcal O_E$可以与$\pi_N\overline{\pi_N}=N$一起选择。在 $E$ 高于 $N$ 的每个素数处，两个因子之一的估值为 1，另一个估值为零，估值在 $N$ 上取值为 1。

<a id="grh-sec-archimedean-size"></a>

### 4.3 所选层上的阿基米德大小

对于大的$x$，基本界限给出$f=O_{q_0}(x^{12})$、$a\le2xb$和$w_0(\sigma)\le2b$。对于$0<u\le a$，

$$
0\le P(u,\tau)\le2u\sum_{n\le a}\frac{\Lambda(n)}n
                   \le2u\log a(1+\log a).
$$

作为$\log(\Omega/g)=O_{q_0,d}(\log b)$，我们还有$|J(w_0(\sigma))|=O_{q_0,d}(b\log b)$。特别是

$$
|H|=O_{q_0,d}(mkfb(\log b)^2),\qquad
 m|\mathcal R|=O_{q_0,d}(mfa(\log b)^2).
$$

两者合起来就是$o(b^2)$，因为$m,k,f$和$\log b$受到$x$的幂的限制。

长喷射的阿基米德个尺寸和关卡增益进入组合

$$
H_N= H+m\sum_{\tau\in A}(J(a)-P(a,\tau))-|A|a\log N.
$$

将$\zeta$在[(1)](#grh-eq-mean)中的$1$处进行洛朗展开，得到$c_1=-1-\gamma+L'(1,\chi_d)/L(1,\chi_d)$，即$-1-\log(\Omega\operatorname{rd}_E/(2\pi))$。因此$J(a)-P_*=\log(a!)-a\log a+a(1+\overline w+G)$。凹性给出$\log(a!)-\tfrac12\log a\le\int_1^a\log t\,dt$。从$\log N\ge\lambda$开始，我们得到

$$
H_N\le H-m\mathcal R+
 |A|\bigl(m(1+\tfrac12\log a)+a(G+\tfrac{15}2\log b)\bigr)
 \le H-m\mathcal R+\mathcal B.
$$

最后一步的中间误差项是$O_{q_0,d}(fa\log b)$和$\mathcal B=fa(\log b)^3$。

<a id="grh-page-spaces"></a>

<a id="grh-sec-hermitian-spaces"></a>

## 5 厄米空间与层

$E/\mathbf Q$的不同是由$\sqrt{-d}\,\Phi'_{N_1}(\zeta_{N_1})$产生的。为此，$K$和$\mathbf Q(\zeta_{N_1})$的判别式是互质的。在每个有理素数处，两个整数环中的一个是无分支的，并且该环的扩展是有限的。它对另一个整数环的基数变化再次是离散评估环的无分支扩展的产物，因此是整体封闭的。这给出$\mathcal O_E=\mathcal O_K[\zeta_{N_1}]$。单基因不同公式和不同的传递性现在给出了断言。

输入$\zeta=\zeta_{N_1}$和$d_0=\deg\Phi_{N_1}$。对$\Phi_{N_1}$的互易性在$\zeta$处微分，得到$\overline{\Phi'_{N_1}(\zeta)}=-\zeta^{2-d_0}\Phi'_{N_1}(\zeta)$。因此$i\zeta^{1-d_0/2}\Phi'_{N_1}(\zeta)$是真实的，我们可以选择

$$
\varpi=i\zeta^{1-d_0/2}\sqrt{-d}\,\Phi'_{N_1}(\zeta),\qquad
 \overline\varpi=-\varpi .
$$

特别是$\prod_{\tau\in\Phi}|\tau(\varpi)| =\operatorname{rd}_E^f$。扩展名$E/E^+$在每有限位处都是无分支的。事实上，$\zeta-\zeta^{-1}$是一个单位，因为$\zeta^2$的阶数至少可以被两个素数整除。对于原$M$根，当$M$至少有两个不同的素因数时，$1-\zeta_M$的范数是$\Phi_M(1)=1$，如下通过在$\Phi_M(T)=\prod_{e\mid M}(T^e-1)^{\mu(M/e)}$中取$T=1$处的极限。共轭在每个地方都对$\zeta$的剩余类产生非平凡的作用，因此它不属于任何惯性群。

写$C_0=(1+\sqrt{-d})/2$。在其他地方分隔$C_0$和分量$1$的地方使用有限伊代尔$\alpha$和分量$\Phi'_{N_1}(\zeta)^{-1}$。在每个地方，产品$\alpha\overline\alpha\,\Phi'_{N_1}(\zeta)$都是一个单位。事实上，导数可以除$N_1$。$N_1$上的质数正好整除$C_0,\overline{C_0}$之一，并且根据互易，导数及其共轭具有相同的值。如果$\beta_g$是伊代尔，而$\pi_g$元件位于$\pi_g$和$1$元件分开的地方，则设置

$$
a_f=\alpha/\beta_g,\qquad
 u_j=(a_f/\overline{a_f})^{\lceil(m-j)/2\rceil}\quad(0\le j\le m).
$$

共轭下的$u_j$范数是$1$。

输入$t=5r$和$n_j=k+j(t+1)$。在步骤$j$，定空间$X_j$是$E^{n_j}$，具有恒等格拉姆矩阵。对于$0\le j<m$，取$Y_j=X_j\oplus E^{m-1-j}$，等级$r+jt$。添加的字符串具有反对角条目$1$，但其中间条目（如果存在）为$-N$。取$Y_m=E^{r+mt}$与恒等格拉姆矩阵。

如果字符串长度是偶数，则$Y_j$上的格是在$X_j$的原始基础上，将字符串的前半部分乘以$u_j/a_f$，后半部分乘以$u_j\overline{a_f}$得到的。反对角配对保持$1$。奇数长度时将字符串乘以$u_j$；对于$X_j$的中间向量$z$和最后一个向量$e$，将$e$替换为

$$
e'=\overline{\pi_N}^{-1}e+N^{-1}u_jz .
$$

在对$(e',u_jz)$中，格拉姆矩阵是$\begin{psmallmatrix}0&-1\\-1&-N\end{psmallmatrix}$。它有行列式$-1$。因此，显示的格是自对偶的，包括在$N$以上的地方。在$j=m$处使用标准格。

在分裂局部对上，通过将一个自由模与其对偶配对获得自对偶厄米格，因此它具有标准正交框架。在非分裂有限位处，二次扩张是无分支的。残基延伸上的非简并厄米形式具有非零范数的向量：否则对于所有残基标量$c$用$v+w$和$v+c w$极化将使每个配对因残基迹线的非简并性而为零。举起这样一个向量。局部单位的范数投射到基本单位上，首先通过有限域范数，然后在每个更高阶上通过残差迹。这允许分离单位范数基向量，并且迭代给出所需的基。这些局部等距在其有限框架中用标准积分酉群来识别每个格稳定剂。从显示的点阵基到标准正交坐标系的变化可以在划分$\overline{\pi_g}$的标记位置处与$1$一致。在这样的分裂对中，我们在这一侧规定恒等式，并在另一侧采用其格拉姆对偶。

在$Y_0$的标记处，还原的核心是$K(g)$，还原到$\mathsf G=\prod_{i=0}^1\prod_{w\mid(g_i,\overline{\pi_g})} \mathrm{GL}_{r}(\mathbf F_w)$。$K(g)$在$X_0$上的逆像是这些相同位置的主同余层，附加条件是最后一行是$(0,\ldots,0,1)$模$\pi_N$。为了验证，让$h=(h_{ab})$作用于$X_0$并固定字符串。在$e_i$和$i<k$上，其$u_0z$在新格坐标中的系数为$-h_{ki}/\pi_N$。在$e'$上，其$e_a$方向$a<k$的系数为$h_{ak}/\overline{\pi_N}$，其在缩放中间方向的系数为$(1-h_{kk})/N$。在$w\mid\pi_N$处，这正是最后一行的条件；在共轭处是它的转置条件。$h^{-1}$的条件相同。在其他地方，两个中间坐标的基变化都有积分项和积分逆，因为$N$在那里是一个单位。在标记处，显示的公式在$h$还原为恒等式时准确地给出恒等式约简。

我们将对确定的组使用以下结果。如果等级$n\le2n_m$的级别包含在标记位置的主同余层中，则有限阿代尔的级的每个稳定器都是微不足道的。对于这种稳定器中的$\gamma$，迹是一个代数整数，而$\operatorname{tr}\gamma-n$可以被每个选定的素数整除。它的非零范数至少为$g^f$。在无穷大处，矩阵是酉的，最多给出一个范数$(2n)^{2f}$。由于$g>(2n)^2$，迹必须等于$n$。具有迹$n$的酉矩阵就是恒等式，证明了这一说法。

<a id="grh-heading-16"></a>

### 5.1 权与测度

输入$h_2=r^8$、$h=2h_2$、$w_j(v)=w_0(v)+jh$。在每个$v\in\Phi$处以$r$坐标开始，编号为$0,\ldots,r-1$，并放置

$$
\lambda_v(i)=
 \begin{cases}
 k/2-1-i,&i+1<k,\\
 h_2-w_{i+2-k}(v),&i+1\ge k .
 \end{cases}
$$

在$Y_j$的实坐标系中，第一个块中的负坐标是$i-k-j$非负偶数的坐标。其中有$\lfloor(m-j)/2\rfloor$个，显示有理形式的负指标。大小为$t$的$j$个块中的其他坐标为正。双倍 Harish-Chandra 参数在第一个块中具有条目$2\lambda_v(i)$，在块$1\le a\le j$的位置$0\le u<t$中具有条目$t-1-2w_a(v)-2u$，当$j$为奇数时，从每个条目中减去$1$。这些是真实帧的指定顺序；上面的有理格不使用这种排序。在$Y_0$中，未加倍参数中相反符号坐标的条目至少相差$h$。在条目$h_2-w_a(v)$中，距离至少为$h$，并且它们与前$k-1$条目的距离大于$h$，因为$a/x_1$比$r$的任何固定幂增长得更快。

在有限的酉群上，我们给格稳定剂体积为一。在具有等级$n$的签名矩阵$J$的实位，转换为恒等式并取斜厄米坐标$J\,dg$中的勒贝格密度。独立项是对角线上的虚部以及对角线上方的实部和虚部。我们将该密度除以$\prod_{a=1}^n 2\pi^a/(a-1)!$。事实上，对于$J=1$，第一列的映射识别了$U(n-1)$与$\mathbf C^n$中的单位球体的商。在恒等式处，独立的第一列条目给出了该球体的欧几里得切线密度。通过$n$归纳，传递性和球体面积给出乘积公式。因此，这一选择给出了关于紧凑组的第一卷。在真实的签名框架中，它是紧凑对偶 Haar 归一化。在坐标中

$$
g=(1+\tfrac12J^{-1}S)(1-\tfrac12J^{-1}S)^{-1}
 \qquad (S^*=-S)
$$

乘以$|\det(1-\tfrac12J^{-1}S)|^{-2n}$得到不变密度。接下来是对凯莱图进行微分，并在斜厄米个矩阵上取$T\mapsto B^*TB$的实数行列式，通过奇异值分解得到$|\det B|^{2n}$。

我们使用这些度量和有理点上的计数度量的乘积。在有限级$K'$的定群上，具有阶$a_c$稳定子的类的体积是$\mathop{\mathrm{vol}}(K')/a_c$。将彼得松乘积除以$\mathop{\mathrm{vol}}(K')$得出类别的权重$1/a_c$。如果将 Weyl 值形式实现为针对单位最高向量的标量系数，则紧致 Schur 正交性也会将其逐点乘积除以 Weyl 维数。因此，对于这种实现，第[2](#grh-sec-data)部分的 Weyl 类和积是标量彼得松积的$d_{\rm Weyl}/\mathop{\mathrm{vol}}(K')$倍。 theta 积分中的有限级因子是$\mathop{\mathrm{vol}}(K')^{-1}$。

<a id="grh-heading-17"></a>

### 5.2 范数一环面的特征

写下$F=E^+$，将$U=E_\infty^\times \prod_{w<\infty}\mathcal O_w^\times$放入$E$的伊代尔中。有一个单一的伊代尔级字符$\upsilon$与

$$
\upsilon(z)=\prod_{v\in\Phi}z_v/|z_v|\quad(z\in U),
 \qquad \upsilon(\bar z)=\upsilon(z)^{-1}.
$$

我们给出的构建是为了固定局部特征。$E$中的所有单位根都有除$N_1$的阶。事实上，$E\subset\mathbf Q(\zeta_{N_1d})$，以及与后一个域相邻的序统一根$a'$不能保持其程度，除非$a'\mid N_1d$。这是从$\operatorname{lcm}(a',N_1d)$的结论，使用$2\mid N_1d$得出的。如果是$d\mid a'$，则字段$E$将包含$\mathbf Q(\zeta_{N_1d})$，度数为$(d-1)f>2f$。分圆单位$\delta=i(\zeta-1)$满足$\delta/\bar\delta=\zeta$和$\prod_{v\in\Phi}v(\delta)=1$。对于后一个恒等式，使用两个因子的分圆范数，这两个因子都是一个。$\zeta-1$的范数是 1，因为$N_1$至少有两个素因数。因此，每个单位根都是$\delta'/\bar\delta'$与$\delta'$的商，该单位的乘积超过$\Phi$是一。

$U$上的角度特征在$U\cap E^\times N_{E/F}(\mathbb A_E^\times)$上是微不足道的，范数嵌入为$z\bar z$。为了证明这一点，将交集的一个元素写为$a'z\bar z$。由于$a'/\bar a'$是一个有限单位，每个复数绝对值为一，因此它是单位根。最后一个事实是通过限制其所有幂的积分多项式的系数来得出的。我们可以将$a'$乘以上面的单位$\delta'$之一，得到$a'\delta'\in F^\times$，而不改变角积。在每个有限位处，伊代尔$a'\delta' z\bar z$是一个单位，因此是局部范数，因为$E/F$在那里是无分支的。$E/F$的互易现在给出$\prod_{v\in\Phi}\operatorname{sgn}(v(a'\delta'))=1$\[[26](#grh-bib-milnecft), Chapter V, Theorem 5.3\]。这就是所需要的有角度的产品。因此，角特征通过$E^\times N_{E/F}(\mathbb A_E^\times)$上的琐碎延伸，然后通过圆群的整除性延伸到完整的伊代尔群。扩展是连续的，因为$U$是开放的。它对$\mathbb A_F^\times$的限制是$E/F$的二次特征：它在$F^\times$和范数上是微不足道的，并且在只有一个实数位置的伊代尔负数上是$-1$。特别是，它在有限均匀器$E$处取值$-1$，该均匀器来自惰性位置$F$。 Weil 表示的数据是$\upsilon$、上面的有限$\alpha$和$j_E=-1/\sqrt{-d}$。这里$v(j_E)$有正虚部，$(1-j_E^{-1})/2=C_0$是积分，$j_E\alpha\bar\alpha$在每个有限位产生不同的倒数。

在每个标记位置$w$处取一个顺序为$M_\omega^2$的剩余字符，从$M_\omega^2\mid g_i-1$开始可能。设$\omega_w$为其$M_\omega$次幂，并使用远离标记位置的小字符。自$N_1\mid M_\omega$以来，所有$\omega_w$在统一根源的意象上都是微不足道的。在具有单位有限元的范数一伊代尔的子群上，有两个规定的特征。第一个具有权重$-w_0(v)$并且在有限位处是微不足道的，第二个在所选分割坐标中具有权重零和有限部分$\prod_w\omega_w$。他们对有理范一单位的限制是微不足道的。这些单位是单位根，对于根$\zeta^a$，第一个特征中的角积是一：$w_0(v)-h_2$在每个$v$和$\prod_{v\in\Phi}v(\zeta)=1$处是$N_1$的倍数。通过有理点下降到商并从该开子群延伸得到自同构字符$\mu^\flat$和$\chi_g$。将$\upsilon$对范数一伊代尔的限制写成$\upsilon_1$。排名转换前第$j$次提升的角色是

$$
\mu^\flat\bigl(\upsilon_1^{-h}\chi_g\bigr)^j\vartheta^j.
$$

它具有重量$-w_j(v)$和残留特征$\omega_w^j\vartheta_w^j$。对于一对等级$n,n'$，每个特征都被移动相应的因子$\upsilon_1^{\lfloor n/2\rfloor}$或$\upsilon_1^{\lfloor n'/2\rfloor}$，由$\operatorname{Hom}(Y_{j-1},Y_j)$上Weil表示中的目标决定因素和逆源决定因素作用。

<a id="grh-heading-18"></a>

### 5.3 有限层上的提升

对于$1\le j\le m$，第$j$次提升使用$Y_{j-1},Y_j$对，字符和等级在上面移动。令$\mathfrak q$为$\vartheta$支撑中位置的无平方乘积，仅使用每个分裂对中选定的成员。将$K_j(\vartheta)$设置为这些地方以及$Y_j$稳定器中$g_0,g_1$以上标记处的还原核。有限θ基准是$\operatorname{Hom}(Y_{j-1},Y_j)$上带有残差标签的标准格真空的一部分

$$
I_{j-1,j}=\binom{1_{r+(j-1)t}}0
$$

在那些地方。在每个实位，提升对两个有序 Harish-Chandra 参数使用联合谐波。在源中，系数与对偶参数配对。将$Y_{j-1}$上的每个 θ 积分归一化为$\mathop{\mathrm{vol}}(K_{j-1}(\vartheta))^{-1}$。贴图$\Theta_\vartheta$是合成的结果。

$Y_m$的最后一层是对标记位置进行缩减的核以及$\mathfrak q$处上块抛物线的反像，以大小为$r,t,\ldots,t$的块。给初始块编号$0$。分块上三角矩阵$k$处$\mathfrak q$处的字符为

$$
\prod_{w\mid\mathfrak q}\prod_{l=1}^m\vartheta_w^l(\det k_{ll}).
$$

为了检查等变性，自对偶有限框架中的格真空由 Weil 表示的格实现中的格等距固定。在分裂残差处，真空的分量由两个网格框架中的矩阵索引。接下来是投影到双残差坐标的有限平移组的字符上。与矩阵$D$的配对给出了该组上的字符$A\mapsto\psi_w(\mathop{\mathrm{tr}}(AD))$。积分等距通过对这些特征的对立作用作用于这些组件，因此对源上的$k$和对目标上的$k'$有剩余作用$D\mapsto k'Dk^{-1}$。此操作中的附加标量是该对的两个行列式字符的商。权一分裂特征具有平凡的有限单位部分，因此边$j$处的标量为$\prod_w \omega_w^j\vartheta_w^j(\det k'/\det k)$。

如果$k'$是上块三角形，$k$是它的前$j$块，则标签$I_{j-1,j}$是固定的。因此，在 theta 积分中改变变量$k$就给出了新块$\prod_w \omega_w^j\vartheta_w^j(\det k'_{jj})$的标量。迭代给出了显示的级别特征，因为$\mathfrak q$处的第一个块作用于由那里的最大积分子群固定的$Y_0$上的形式。特别是，如果$Y_m$上的有限元$k_s$在标记位置上减少到$\mathop{\mathrm{diag}}(s,1,\ldots,1)$并且在$\mathfrak q$上减少到$1$，那么

<a id="grh-eq-lift-equivariance"></a>

$$
\Theta_\vartheta(\rho(s)y)(g')=
              (\Theta_\vartheta y)(g'k_s).
\tag{16}
$$

所有$k_s$都可以在格稳定剂中选择，并且这些残基的不同提升对最终的能级形式产生相同的作用。

对于确定计算中的权重，将$a_{v,1}=a$放在$A$上，将$a_{v,1}=0$放在别处。高度$k$的列数是$a_{v,k}=w_1(v)-(k+t+1)/2$。在$k<d'\equiv k\pmod{t+1}$高处使用$a_{v,d'}=h-(t+1)$；所有其他重数均为零。在$X_j$上使用高度严格小于$n_j$的列，如果$j\ge1$则将多项式权重乘以行列式$e_j(v)=n_{j-1}/2-w_j(v)$，则为$e_0(v)=0$。特别是$X_0$权重是短列的单行权重。

在对$Y_m$的限制下，让$d'\ge k$的$c(d')=h_2-(t+1)/2$与$k$模$t+1$一致，否则为零。高度为$d'$的列在$c(d')$种情况下保持其高度，并在其他情况下丢失其最后一个框。对于$1\le d'<n_m$，高度$d'$的结果列数是$c(d')+a_{v,d'+1}-c(d'+1)$。行列式指数仍然是$e_m(v)$，并且限制使用因子$\prod_v v(\overline{\pi_N})^{-q_v}$，其中$q_v=e_m(v)+\sum_{1\le d'<n_m}(a_{v,d'}-c(d'))$。$X_m$上全高的列的重数为零。这些权重指定了最终的 Weyl 格，并使用相同的行列式指数在每个有限位嵌入处。

<a id="grh-page-spanning"></a>

<a id="grh-sec-spanning"></a>

## 6 主同余层上的张成

令$G_\infty$为[2](#grh-sec-data)节第一庞加莱构造中的实群。其厄米空间是$\varrho$双曲平面与格拉姆矩阵$\mathop{\mathrm{diag}}(1_k,-N)$中间空间之和。[5](#grh-sec-hermitian-spaces)节$Y_0$上的格在标记处定义了有限稳定器$K_f$和归约核$K(g)$。写出$\mathsf G=\mathsf G_0\times\mathsf G_1=K_f/K(g)$，与$\mathsf G_i$一起写出$g_i$上面的因素。每个$g_i$上有$f=[E:\mathbf Q]/2$个标记位置，其中剩余域的尺寸为$g_i$。

在每个$v$处，令$e_v$为由形式度乘以$\lambda_v$的最低紧凑类型的单位最高向量的共轭系数给出的卷积幂等。在这些幂等乘积的图像中，空间$V$由$K(g)$处的尖点形式组成。 Schur 正交性将该图像识别为指定实数表示的多重空间，因为它在该表示上的投影具有秩一。因此，相同的维度由迹一伪系数来计数。

贝塞尔子群$\mathsf S=\mathsf U H_0$通过其单能特性和酉多项式表示作用于中间空间的正$k$维部分$H_0$。我们验证了其真实贝塞尔函数的权重假设。按照[5](#grh-sec-hermitian-spaces)节的顺序，最低的紧凑重量是$\Lambda=\lambda+\rho-2\rho_c$。在前$k-1$个条目上，所有正号都消失，从$\lambda_i=k/2-1-i$、$\rho_i=(r-1)/2-i$和$(\rho_c)_i=(k+\varrho-1)/2-i$开始。其余条目具有交替符号，从正号和$\lambda_{k-1+j}=-w_0(v)-(2j+1)h_2$开始。每个条目中的修正$\rho-2\rho_c$的绝对值最多为$2r$。因此，对于大的$x$，剩余的最低权重在$[-3w_0(v),-w_0(v)]$中严格递减。$H_0$上的紧伴是$a_{v,1}$度的单行表示。取命题[B.1](#grh-prop-real-peak-supplier)中的$B=w_0(v)$。自$h=2r^8$、$f=O_{q_0}(x^{12})$和$r\ge x^5$以来，相反符号间隙至少为$h$，超出了[(137)](#grh-eq-real-gap)中的界限。所有双倍参数，包括$H_0$上的参数，都以$3a+4r$和$3w_0(v)+a_{v,1}\le2b^2$为界。

设$h_c$是$H_0$类在$K(g)$的逆像处的代表。设$W_a(y)$为对应的阿基米德乘积贝塞尔函数。根据引理[B.2](#grh-lem-real-cutoff)，对于指定的商度量，它们在$\mathsf U(\mathbf R)\backslash G_\infty$上是正交的。列空间$C$有一个由$(c,a)$索引的正交基；写$d_c=\dim C$。贝塞尔函数使用在$v$处将各向同性框架的第$j$个向量缩放$\kappa_v^{\varrho-j}/\sqrt N$获得的实坐标，其中$\kappa_v=g\,v(\varpi)/(2\pi i)$和$\varpi$产生不同。对偶向量按倒数因子缩放。在这些坐标中，令$\nu$为单能格类的余体积。附录[B.4](#grh-app-unipotent-measure)的计算给出了其常用值。

<a id="grh-heading-20"></a>

### 6.1 两个能量估计

使用[B.14](#grh-app-real-cell)节的截断$\beta_c$，其在单能格和类下转换为一。对于左右乘以$\mathsf U$下稳定的有理元子集$T$，设

$$
\begin{aligned}
A_T(c,s,c')_{a,a'}
 &=\sum_{\gamma}\int_{G_\infty}\beta_c(y)
       \beta_{c'}(\gamma^{-1}y)
       W_a(y)\overline{W_{a'}(\gamma^{-1}y)}\,dy ,
\end{aligned}
$$

其中总和超过$\gamma\in T$，使得$h_c^{-1}\gamma h_{c'}$位于$K_f$并减少到$s$。在此公式中，$\gamma$的有限坐标和实坐标分别使用指定的格基和重新缩放的实坐标系。写出$A_T(s)$作为完整的分块矩阵。设$A=A_{\mathsf S}+A_{\mathsf T}$，其中$\mathsf T$是$\mathsf S$的补集。对于$\Omega\subset\mathsf G$定义

$$
\mathcal E(A_T,\Omega)=\nu^{-2}\sum_{s\in\Omega}\|A_T(s)\|_{\rm HS}^2.
$$

设$Q\colon C\to V$为$K(g)$处的庞加莱图，右平移为$\rho$。在行格基上由有限框架$x_f$再由$\eta^{-1}$、$\eta=u_0^{-1}1_k\in H_0(\mathbb A_f)$的图像共轭。列坐标为正交贝塞尔坐标中中心右平移$u_0 1_k$后的值。这会在$N$处对类进行排列并与残差标量翻译进行交换。由此产生的框架变化与标记位置处的身份还原是一体的，因此识别了还原和商操作的核心。真实标志框使用指定的哈尔测度。因此，被加数在传输帧中具有支持$h_c^{-1}\eta g_f^{\rm latt} \in K(g)$和$g_f^{\rm latt}$。

在会议上，支持者选择一个合理的翻译。该类别的所有其他项都因$K(g)$中的相对有限分量点而不同。推论[B.4](#grh-cor-real-absolute-tail)中的逐点估计，具有残基同一性和两个类别$c$，统一限制了绝对种子值的总和。类单能分区的总和为 1，并且该特征在该格上是微不足道的。因此，可积实幂等再现了 Fubini 的级数，并且第[7.2](#grh-sec-seesaw-projections)节的尖点和衰变论证将其置于$V$中。

其矩阵系数为

<a id="grh-eq-unfold"></a>

$$
Q^*\rho(s)Q=\mathop{\mathrm{vol}}(K(g))A(s).
\tag{17}
$$

使用类别截止值展开两个分期。当$h_c^{-1}\gamma h_{c'}$减少到$s$时，幸存的相对有理元具有有限支持；那么交集就是$K(g)$的一个陪集，给出了它的精确体积。剩下的积分就是$A(s)$的条目。推论[B.4](#grh-cor-real-absolute-tail)提供绝对收敛。

用$\overline{\mathsf S}\subset\mathsf G$表示$\mathsf S$的积分点的图像，并令$\Omega_i$为$s$的集合，其第$i$个分量出现在$\overline{\mathsf S}$中。写$d_\infty$为贝塞尔度的乘积，写$M_r$为阶$r$中标准自对偶亏格的质量。这些矩阵的两个界限采用以下形式

<a id="grh-eq-off-energy"></a>

$$
\begin{aligned}
\mathcal E(A_{\mathsf T},\Omega_i)&\le
           b^{-12}|\overline{\mathsf S}|d_c,\qquad i=0,1,
\end{aligned}
\tag{18}
$$

<a id="grh-eq-total-energy"></a>

$$
\begin{aligned}
\mathcal E(A,\mathsf G)&\le(1+9b^{-4})\frac{d_c^2}{d_\infty M_r}.
\end{aligned}
\tag{19}
$$

第一个估计是其他残基组投影的整个纤维的联合。这就是在该因素中应用中央投影仪后它变得有用的原因。

设置$\tau=b^{kf/4}$、$c_{\mathrm{ind}}=2\tau^6/g^{kf}$、$E_0=d_c^2/(d_\infty M_r)$、$E_1=|\overline{\mathsf S}|d_c$。这两个尺度的比例是

<a id="grh-eq-energy-scale-ratio"></a>

$$
\log(E_0/E_1)=fk(\log g-\tfrac{15}{2}\log b)
             +\log B_\infty+f\log((k-1)!)+o(fk\log b),
\tag{20}
$$

其中$B_\infty=d_c/\#\{c\}$。要查看这一点，请使用第[B.13](#grh-sec-finite-cell-energy)和$|\overline{\mathsf S}|=|\bar H_0|g^{f\varrho(2k+2\varrho+1)}$部分的班级计数$\#\{c\}=|\bar H_0|(N^k-1)^f M_k$。后一个指数计算每个分割处框架标志的单能部首的自由条目剩余域。在第[C.3](#grh-sec-infinite-tests)节的度公式中，前$k-1$个条目内的差异贡献$\prod_{j=0}^{k-2}j!$。它们与剩余条目的差异的绝对值都是$w(v)+O(mh+k)$，并且剩余条目之间的差异是正的并且多项式有界于$x$。由于$mh+k=o(w(v))$统一，这给出

$$
\log d_\infty=m(k-1)f\overline w
      -f\sum_{j=k-1}^{r-1}\log(j!)+o(fk\log b).
$$

第[B.13](#grh-sec-finite-cell-energy)节的连续质量比给出

$$
\log(M_r/M_k)=f\sum_{j=k}^{r-1}\log(j!)
   +fk(m-1)\log(\operatorname{rd}_E/(2\pi))+o(fk\log b).
$$

将这些表达式代入$E_0/E_1$。用$k\log N$替换$\log(N^k-1)$需要花费$O(N^{-k})$和$\varrho(2k+2\varrho+1)=(m-2)k+O(m^2)$。$\log N$的公式现在给出[(20)](#grh-eq-energy-scale-ratio)。$v$处的多项式坐标计数为$B_v=\binom{k-1+a_{v,1}}{k-1}$，其中$a_{v,1}=a$处为$v\in A$处，其他地方为零。从$a\le 2xb$开始，二项式的乘积表达式给出

$$
0\le\log B_\infty+f\log((k-1)!)\le(1+o(1))fk\log b.
$$

特别是对于大的$x$、$B_\infty\le b^{2kf}$、$\tau^{44}E_1\le E_0$和$\tau^{18}c_{\mathrm{ind}}E_0\le E_1$。最后一个不等式使用$\tau^{18}c_{\mathrm{ind}}=2b^{6kf}/g^{kf}$。自$g\ge b^{20}$又$c_{\mathrm{ind}}\le1$。

在选定的$w\mid g_i$处，由$\Omega_i$计数的元素固定第一帧向量。在共轭处，动作是对偶坐标系中的逆转置；它也固定相应的第一个向量。这些约束下的剩余范数的乘积是$X=g_i^{2f}$。从$g\le b^{23}$和$g_i\ge b^{10}$开始，

$$
\frac{\tau^{12}}{X^k}\le
 \frac{b^{6kf}}{g^{kf}}\le \tau^{18}c_{\mathrm{ind}}.
$$

对于每个帧索引$a$，粗能量边界中的特殊标志位置将要求两个标志在第$a$条线上具有相同的范数前导系数$\zeta$。在$a=0$处，$\zeta$是积分，并且在$g_i$以上的每个选定位置减少到$1$。若$\zeta\ne1$，其非零代数范数$N_{E/\mathbf Q}(\zeta-1)$的绝对值至少为$g_i^f$。$\zeta$的所有复共轭的绝对值为1，因此相同范数最多为$2^{2f}$。因此$\zeta=1$。现在，在公共标志中表达连续的帧向量给出了帧的单位三角形变化，这将$\gamma$放入$\mathsf S$中。因此，在$A_{\mathsf T}$至$\Omega_i$中没有关于这种特殊地位的条款。在此应用程序中，粗边界没有保留的链接项。加上津贴$C=E_1$，它给出[(18)](#grh-eq-off-energy)。与保留的单链方格相同的求和给出附录[C](#grh-app-local)中的[(19)](#grh-eq-total-energy)。

<a id="grh-heading-21"></a>

### 6.2 投影与张成比例

对于$j=0,1$，令$e^{(j)}$为$g_j$上的好元组的张量幂等之和。该结构中的投影仪满足

<a id="grh-eq-small-share"></a>

$$
(1-e^{(j)})(1)\le \tfrac12 b^{-8}.
\tag{21}
$$

恒等系数在群代数中取。完整的好投影机是$e_0=e^{(0)}e^{(1)}$。写上$R=\rho(e_0)$作为$W$上的正交投影，然后写上$P=Q/\sqrt{\mathop{\mathrm{vol}}(K(g))\nu}$。

要验证[(21)](#grh-eq-small-share)，请考虑大小$Q=g_j$的剩余域。如果无平方标签$c$具有明显的度数不可约因子$d_1,\ldots,d_s$，则根据格林度数公式\[[12](#grh-bib-green), Theorem 14\]，其表示具有度数$\prod_{i=1}^r(Q^i-1)/\prod_k(Q^{d_k}-1)$。它在正则表示中所占的份额是度数的平方除以$|\mathrm{GL}_r(\mathbf F_Q)|$。至少是

$$
Q^{-r}\prod_{i=1}^r(1-Q^{-i})\ge Q^{-r}(1-r/Q).
$$

$Q^r$个单次次数-$r$个多项式中，至多$(1+M_\omega)Q^{r-1}$个有禁止线性因子，包括因子$X$。最多$rQ^{r-1}$个重复因子：对于每一个次数$d'\ge1$，能被某个单次次数-$d'$多项式的平方整除的数最多是$Q^{d'}Q^{r-2d'}$。因此，不符合本地标签条件的份额最多为$(1+M_\omega+2r)/Q$。

通过计算$\mathbf F_{Q^r}^\times$在其弗罗贝尼乌斯个轨道上的生成元，有$\varphi(Q^r-1)/r$个原始标签。对于整数$a_1>1$、$a_1/\varphi(a_1)\le1+2\log a_1$：如果有$u$个不同的素因数，则欧拉积以$\prod_{i=1}^u(1+1/i)=u+1$、$2^u\le a_1$为界。这里的参数为$(1-r/Q)(Q^r-1)\ge Q^r/2$，所以原始标签至少共享$1/(2r(1+2r\log Q))$。普通股上的$f$残留因素是独立的。局部条件失败的概率最多为$f(1+M_\omega+2r)/Q$；没有原始标签的概率最多是$\exp(-f/(2r(1+2r\log Q)))$。第一个界限最终最多为$b^{-9}$，因为$Q\ge b^{10}$，而$f(1+M_\omega+2r)$在$x$中最多以多项式增长，对于固定的$q_0,d$。对于第二个，$f\ge 2^s=m^{22}\ge x^{11}$、$r\le3x^5$和$\log Q\le11\log b$最终表明$f/(2r(1+2r\log Q))\ge9\log b$。因此不良份额总数最多为$2b^{-9}\le b^{-8}/2$。

贝塞尔子群贡献的两个性质是有用的。首先，$A_{\mathsf S}(1)=\nu I$。事实上，通过 $1$ 投影到 $H_0$ 给出了两个列类的相等性和平凡类自同构。因此，这些项正是单能格类的元素。对第二个截止值求和得到 $\nu$ 乘以单能商上的正交积分。其次，对于每个 $s\in\overline{\mathsf S}$ 和 $c$，都有一个比 $(c,s,p_s(c))$ 有理数的 $\sigma_c\in\mathsf S$。为了构造它，将 $h_c$ 乘以 $s$ 的积分提升分解为单能部分和 $H_0$ 部分。$H_0$ 部分通过双陪集分解选择 $p_s(c)$，单能坐标中的加法近似将剩余的有限部分带入 $K(g)$。将两个这样的项与相同的右类（其中一个倒置）组合起来，给出了恒等式上的项，因此 $c\mapsto p_s(c)$ 是一种排列。通过 $\sigma_c$ 改变幅度中的变量可以通过贝塞尔坐标上的酉映射来实现这种排列。单能字符贡献模数一的标量。变换后的截止值给出相同的积分，因为两侧类格作用保留了核，并且截止值的两个乘积在其轨道上的总和为一。

令$x$为$\mathbf C[\mathsf G_j]$中的自伴中心幂等，并使用左卷积设置$F_x=x*(A_{\mathsf T}/\nu)$。前面变量的变化，以及$x$在第$j$个分量共轭下的不变性，将$s\in\overline{\mathsf S}$给出$\|F_x(s)\|_{\rm HS}=\|F_x(1)\|_{\rm HS}$。在$\Omega_{1-j}$上的矩阵值函数空间上，$x$的卷积是正交投影。特别是，[(18)](#grh-eq-off-energy)给出

$$
|\overline{\mathsf S}|\,\|F_x(1)\|_{\rm HS}^2
 \le\sum_{s\in\Omega_{1-j}}\|F_x(s)\|_{\rm HS}^2
 \le b^{-12}|\overline{\mathsf S}|d_c .
$$

柯西-施瓦茨将$F_x(1)$列的范数之和限制为$b^{-6}d_c$，最多为$b^{-4}d_c$。取$x=1$得证

<a id="grh-eq-near-isometry"></a>

$$
\sum_a\|(P^*P-I)u_a\|\le b^{-4}d_c
\tag{22}
$$

为栏目基础$(u_a)$。

对于$x=1-e^{(j)}$，其系数范数为$\sum_t|x(t)|^2=x(1)$。为了计算$\mathsf S$迹，在标记位置处的积分子群上取有限 Haar 概率积分。在$t$-陪集中，如果陪集满足幺幂子群，则被积函数为单能性的相位，否则为零。该公式通过$\mathsf U H_0$分解任何有贡献的有理项。它的$H_0$分量比其他层素数分量有微不足道的减少，因此该层的游离度是微不足道的。对积分共轭求平均不会改变$x(t)$加权的总和。用$\phi_t$表示共轭陪集中的这些相，有限相界为$\sum_{t\in\mathsf G_j}|\phi_t|^2\le2$。它遵循附录[C](#grh-app-local)中的共轭平均相位估计，具有不相交的水平陪集。因此$\mathsf S$迹的绝对值至多为$d_c\sqrt{2x(1)}\le b^{-4}d_c$。由已证明的列界所得出的补体踪迹至多为$b^{-4}d_c$。两良投影通勤，故$1-R\le\rho(1-e^{(0)})+\rho(1-e^{(1)})$为正算子。因此

<a id="grh-eq-lost-trace"></a>

$$
\mathop{\mathrm{tr}}(P^*(1-R)P)\le4b^{-4}d_c.
\tag{23}
$$

特别是$\mathop{\mathrm{tr}}(P^*RP)\ge(1-5b^{-4})d_c>0$。

写$D=\dim W$，让$Y\subset W$，然后放$\phi=\dim Y/D$。实际空间$W$的尺寸估算为

<a id="grh-eq-target-dimension"></a>

$$
D\le|\mathsf G|d_\infty M_r .
\tag{24}
$$

下面讨论其迹线比较。现在采取$U_s=(R\rho(s)P)^{-1}Y$。在$U_s$上，$\rho(s)P$的平方范数是其到$Y$和$W^\perp$的投影的平方和。对$U_s$的正交基求和得出

$$
\dim U_s\le\mathop{\mathrm{tr}}(\operatorname{pr}_Y\rho(s)PP^*\rho(s)^*)+
                      5b^{-4}d_c .
$$

事实上，$W^\perp$迹的边界是[(23)](#grh-eq-lost-trace)，而用恒等式替换$P^*P$的校正则受[(22)](#grh-eq-near-isometry)的边界：对于投影$P_{U_s}$，每个被加数$\langle P_{U_s}u_a,(P^*P-I)u_a\rangle$最多具有模数$\|(P^*P-I)u_a\|$。

对于$T=\sum_s\rho(s)PP^*\rho(s)^*$，展开希尔伯特-施密特平方并按$s^{-1}t$分组对给出

$$
\|T\|_{\rm HS}^2=|\mathsf G|\sum_s\|P^*\rho(s)P\|_{\rm HS}^2 .
$$

柯西-施瓦茨，[(19)](#grh-eq-total-energy)和[(24)](#grh-eq-target-dimension)将$\mathop{\mathrm{tr}}(\operatorname{pr}_Y\rho(s)PP^*\rho(s)^*)$的平均值限制为

$$
d_c\sqrt{\phi(1+9b^{-4})}\le\tfrac12d_c(1+\phi+9b^{-4}).
$$

因此有些$s$有$\dim U_s\le (1+\phi+19b^{-4})d_c/2$。

列上的分枝运算符是$1-z_w$与$N$上方所选位置的$f$的乘积。这里$z_w$是$w$处残差标量子群的生成器的平移。$z_w$的固定空间最多具有$d_c/(N-1)$维：传递到包含该标量动作的子组，通过在$w$处减少，索引在原始列级别上具有$N-1$的倍数。这两个级别仍然在标记的素数处强加全等，因此它们的类稳定器是微不足道的。列类的数量除以索引，并且系数维度在两个级别上相同。对于任何线性映射$A$和子空间$Y$，$\dim(A(1-z_w))^{-1}Y\le\dim A^{-1}Y+\dim\ker(1-z_w)$。连续应用这个，分枝图的原像变为

$$
\dim(\operatorname{pr}_W\rho(s)P R_N)^{-1}Y
 \le d_c\left(\frac{1+\phi}{2}+\frac{19}{2b^4}+
                         \frac f{N-1}\right),
$$

其中$R_N=\prod_{w\mid N}(1-z_w)$。该结构有$N-1\ge b^9$、$f\le b$、$b\ge1000$，所以最后两项加起来最多是$\eta=b^{-2}$。

从$Y=0$开始，只要缺陷$t=1-\dim(Y)/D$大于$4\eta$，就与该图像相邻。缺陷至少下降$\Delta=(t/2-\eta)d_c/D$。若实际下降为$\Delta'\ge\Delta$，则$5D\log(1+t/\eta)$至少下降

$$
\frac{5D\Delta'}{t+\eta}\ge d_c .
$$

确实，$\log(1+u)\ge u/(1+u)$对应$u\ge0$，$5(t/2-\eta)\ge t+\eta$对应$t\ge4\eta$。该势能的正初始值为$5D\log(1+b^2)$。因此，该构造给出了第[3](#grh-sec-assembly)节中所断言的等级和成本。

<a id="grh-sec-principal-traces"></a>

### 6.3 主同余层上的维数比较

在厄米格$\mathcal O_E^r$上使用阶$r$确定空间，与$W$具有相同的有限层和相同的权重参数。我们分别比较$e_0$每个被加数的迹线。对于一个好的标签族$c=(c_w)_w$，为$w$处的有限不可约表示写下$\tau_{c_w}$。其卷积函数由稳定器$K_w$支持，为

$$
F_{c,w}(u)=
     \frac{\dim\tau_{c_w}}{\mathop{\mathrm{vol}}(K_w)}
           \overline{\operatorname{tr}\tau_{c_w}(\bar u)}
       \qquad(u\in K_w).
$$

在另一个有限位处，使用稳定器的归一化平均值。乘积的卷积在主同余层不变量中具有范围，并且在该空间上它充当$c$的张量幂等。

对于每个$g_0,g_1$，都有一个带有尖牙$\tau_{c_w}$的分裂位。通过中央均匀器的微不足道的作用，将其对偶膨胀到$\mathrm{GL}_r(\mathcal O_w)$并延伸到$E_w^\times\mathrm{GL}_r(\mathcal O_w)$。在非中心嘉当双陪集中，两个指数块是严格分开的。紧群相交形成一个子群，其一侧还原为真抛物线的单能根，另一侧还原为$1$。尖利杀死了它的交织者。因此，麦基分解给出了紧缩归纳中归纳类型的一份副本。每个非零子表示，在$1$处转换为非零评估并投影到该副本上之后，包含生成的副本。由于其系数以中心为模的紧致性，归纳法是超尖点的。诱导组支持的标准正交基的系数，被$\mathbf1_{|\det|=1}$截断，得到带有显示因子的$F_{c,w}$。这些在\[[16](#grh-bib-harrislabesse), §1.9\]的意义上是强烈尖头的。

自对偶格的有限等距确定了群及其所有检验。在非分裂位置，归一化球形单位在常见的准分裂群上是相同的，因此给出相同的传递\[[16](#grh-bib-harrislabesse), §1.6\]。在无穷远，附录[C.3](#grh-sec-infinite-tests)的带符号伪系数与稳定轨道积分中的紧凑型投影仪相匹配。其在指定系列上的踪迹为$(-1)^{p_+p_-}$；他们的乘积是 1，因为$f$是偶数并且签名是恒定的。

将\[[16](#grh-bib-harrislabesse), Proposition 1.10.6\]应用于截断系数的每个乘积，对第一个分割因子处的对角系数之和使用线性。该因素提供（a.1）身份转移，第二个提供（b.1），以及真实测试提供（c）。两种形式上规定的函数具有相同的稳定传递。更明确地说，同一参考文献的命题 1.10.5(i) 将每个尖尖迹与该公共函数的迹进行比较。在远离标记位置的地方，有限识别还识别出水平测试与赫克函数的卷积。因此，该论证比较了任何这样的赫克运算符在每个好被加数上的踪迹。它通过将两个非紧形式匹配到相同的确定形式来应用它们。对好的标签进行总结可以得出好的空间的平等性。

恒等赫克运算符给出了维度相等。在主同余层$K(g)$，等级$r$确定的组根据[5](#grh-sec-hermitian-spaces)节具有平凡的类别稳定器。因此，具有稳定器阶数为$a_c$的最高等级类别具有$|\mathsf G|/a_c$提升至$K(g)$。根据[C.3](#grh-sec-infinite-tests)节中的紧对偶度公式，无穷远处的系数维数为$d_\infty$。完整的定维是$|\mathsf G|d_\infty\sum_c1/a_c=|\mathsf G|d_\infty M_r$，其良好被加数的边界如[(24)](#grh-eq-target-dimension)中所示。

<a id="grh-sec-seesaw"></a>

## 7 提升在定号情形下的表达式

<a id="grh-page-seesaw"></a>

简短估计使用确定空间$X_j$上的总和来评估$Y_j$中定义的提升。在这个表达式的改变中，我们保留源格、每个射流的权重和$N$中的因子。扭曲可以改变总和的系数，但整比较将为每次扭曲使用相同的源模块。

<a id="grh-heading-24"></a>

### 7.1 联合最高权向量

对于从 $Y_j$ 到 $Y_{j+1}$ 的箭头，输入 $n=r+jt$ 、 $n'=n+t$ 和 $w=w_{j+1}(v)$。在 $v$ 处写入 $Y_j$ 的双参数 $L_j$，并在源上使用双参数 $-L_j$。以振荡器真空为中心的两个参数是

$$
L_{j+1}+2w+(n\bmod 2),\qquad -L_j-2w-(n'\bmod 2).
$$

在具有未移位参数$R$的继承位置中，这些条目是$R+2w,-R-2w$。添加的位置有居中条目$t-1-2u$、$0\le u<t$。继承的条目绝对值大于$t$。$R+2w$的符号是相应两个位置上的签名符号的乘积。对于初始块的最后$m$个位置，从$R+2w=(1+2(j+1-l))h$到$R=h-2w_l(v)$。正的初始位置和较早添加的区块有$R+2w>t$个。未加倍参数中的相反符号间隙至少为$h_2-(t-1)/2$，对于较大的$x$超过$500(n+n')^3$。

设$\Lambda=\lambda+\rho-2\rho_c$表示最低紧权，其中$\rho$和$\rho_c$分别是按规定顺序的正根和正紧根的半和。在目标行上，从$\Lambda$中减去其真空权重$\lfloor n/2\rfloor-w$减去符号相反的源列数。源上的相应差异是匹配行上这些差异的负数。这是通过计算每个符号的先前条目而获得的，新块位于正和负中心条目之间。新区块上的差异为零。在每对签名符号处，对每个整数$a'\ge0$，在绝对差值超过$a'$的匹配行和列上取小数。这些未成年人的乘积给出了两个最低的紧凑重量。事实上，每层中的行和列组是适当的紧凑提升顺序中的初始段，因此应用提升偏振会重复镜子的行或列。对角偏振计算层数。给定行或列中使用的所有变量都具有相同的振荡器符号，因为匹配使用不相交的行和列对。定义谐波条件的混合微分因此消失。每个次要都位于不同的行和列上，因此它们的乘积不为零。我们在每个地方的真实 theta 数据中使用这个多项式。

<a id="grh-sec-seesaw-projections"></a>

### 7.2 周期恒等式中的两个投影

按照[6](#grh-sec-spanning)节的约定，将$Y_j$的实系数幂等写成$E_j$。如果$q_\infty$是刚刚构造的向量，$\omega$是真实的Weil表示，那么

<a id="grh-eq-seesaw-projectors"></a>

$$
\begin{gathered}
 \omega(E_{j+1})\omega(E_j^\vee)q_\infty
  =\omega(E_j^\vee)q_\infty=\omega(E_{j+1})q_\infty,\\
 E_j^\vee(z)=E_j(z^{-1}).
 \end{gathered}
\tag{25}
$$

输入$n=r+jt$、$n'=n+t$、$w=w_{j+1}(v)$、$\epsilon_d=d\bmod 2$。由于$r,t$是奇数，所以$L_j$的奇偶校验校正为$\epsilon_{n'}$，$L_{j+1}$的奇偶校验校正为$\epsilon_n$。在$\operatorname{Hom}(Y_j,Y_{j+1})$的张量描述中，列变量经过$x^{-\mathsf t}=J\bar xJ^{-1}$变换，其中$J$是源签名矩阵。这个共轭动作携带了原始的双参数$-L_j/2$到$L_j/2$，每个签名块中的坐标按递减顺序排列。取一野的$V$为大厄米空间，$W$为小对偶空间，其形状乘以$v(j_E)$。将此因子放在任一侧，张量形式不会改变\[[18](#grh-bib-ichinotempered), §2.2\]。海森堡因子是$\exp(-2\pi i\operatorname{Tr}_{\mathbf C/\mathbf R}(v(j_E)H)/2)$，因此$\psi(x)=e^{-2\pi i x}$和斜厄米签名是自$\operatorname{Im}v(j_E)>0$以来给定的签名。

小签名和大签名分别写上$(p,q)$和$(p',q')$。在符号$\varepsilon$的大坐标上，真空指数为$\lfloor n/2\rfloor-w$减去相反符号的小坐标的数量。在小坐标上，它是$\lfloor n'/2\rfloor-w$减去相反符号的大坐标的数量，因为逆转置会反转原始环面坐标。这些分别是\[[18](#grh-bib-ichinotempered), Lemma 7.10\]加$n_0/2$和$m_0/2$的半签名移位，其中

$$
\chi_V=(z/|z|)^{m_0},\quad \chi_W=(z/|z|)^{n_0},\qquad
 m_0=-2w-\epsilon_{n'},\quad n_0=-2w-\epsilon_n.
$$

事实上，两个分裂的差异是一个统一的特征，这是由其对紧凑环面的限制决定的。

在小组中居中的条目是$c_i=(L_{j,i}+2w+\epsilon_{n'})/2$。对于第一个块的最后$m$个位置，索引为$l=1,\ldots,m$，它们是$h_2+(j+1-l)h$。当$l\le j+1$时，这些位置有两个正的签名符号，而当$l\ge j+2$时，这些位置有相反的签名符号。第一个$k-1$个条目和较早添加的块具有正居中条目和两个正签名。因此，在一野的四个列表中，$\alpha$由所有正中心条目组成，$\gamma$为空，$\beta,\delta$根据正负小组符号划分负中心条目。正项至少为$(t+1)/2$条，负项最多为$-(t+1)/2$条。相应的计数满足$p'=p_++q_-+t$和$q'=p_-+q_+$。

李的局部公式\[[18](#grh-bib-ichinotempered), proof of Lemma 8.2\]现在给出了大群上的${}^n A_{\mathfrak q}(\lambda')$。其归一化权重$\lambda'-n_0/2$是单例的$c_i$，正数$c_i$保留签名，负数$c_i$则相反。在这些之间是一个紧凑的$U(t)$块的零重量。按新坐标对其正根进行排序。正列维根的半和$\rho_{\mathfrak l}$在该块上添加$(t-1-2u)/2$、$0\le u<t$，因此在指定的签名坐标中为$d=\lambda'+\rho_{\mathfrak l}=L_{j+1}/2$。在非归一化归纳法中写下$a=\lambda'-\rho(\mathfrak u)=d-\rho$。这是一个可接受的酉列维字符，因为它是整数，在紧致块上恒定，并且$d$的连续间隙按降序排列至少为一个。指定的离散系列具有卡西米尔$\langle d,d\rangle-\langle\rho,\rho\rangle$和最低的紧凑重量

$$
d+\rho-2\rho_c=a+2\rho(\mathfrak u\cap\mathfrak p),
$$

因为李维斯很紧凑。这些是\[[41](#grh-bib-voganzuckerman), Proposition 6.1\]中的卡西米尔型和紧凑型。因此，这个离散序列就是提升。原动作中的对是对偶小系列和指定大系列。豪对偶性在相反方向上给出了相同的配对\[[17](#grh-bib-howeduality), Theorems 1 and 2.1\]。

对于任一组，令$P$为其该组中其级数的等型子空间上的希尔伯特投影。多项式振荡器模块$P$下的图像是最大等型商的商。事实上，希尔伯特多重空间中向量的收缩给出了分隔该图像的点的序列的交织映射。根据豪对偶性，该商对于两个紧群是可接受的并且具有有限长度。不变的正内积通过在有限维紧等型空间上取正交补来分割每个子模块。因此，每个不可约被加数在另一组上都有指定的伙伴。 Schur 正交性给出了系数幂等性，作为该系列的每个副本中所选行的投影。事实上，对于$\pi$中单位向量$e$的幂等$E$，卷积$E*\delta_g*E$就是$\langle\pi(g)e,e\rangle E$。因此，单位表示范围内的任何单位向量都会生成具有该系数的$\pi$的副本。将幂等应用于$q_\infty$可以保留伙伴的紧凑最高权重。从结构上看，这是最低紧凑型的重量，该型号在合作伙伴系列中有多种。另一个幂等因此固定这个向量。这从两个方向证明了[(25)](#grh-eq-seesaw-projectors)。

我们给出插入两个幂等的收敛论证。在薛定格实现中，我们可以使用单位高斯的系数范数相对于其所有海森堡平移，在相空间上积分。逆系数变换恢复该范数中的向量。特别是，θ和对其来说是连续的：在求逆之后，有理格上平移真空的绝对值之和统一限制在其阿代尔的商上。该限制来自于有限位处的紧支持以及对实数求和。所得格的高斯过平移此范数中的实辛变换$S$的算子范数在维度$D$的实 Schrödinger 空间中至多为$C\|S\|^{D/2}$。计算时，使用倒数对中的奇异值$s_i,s_i^{-1}$。逆系数变换和海森堡协方差通过变换后的高斯窗的范数的乘积来限制该范数。在一个坐标上，通过进行两个高斯积分，高斯系数积分获得因子$((s_i+s_i^{-1})/2)^{1/2}$。这给出了断言的界限。在我们的 Hom 空间$D=nn'$中，基本张量作用的范数最多是$\|g\|\|h\|$在两个实群上。因此，每次插入最多花费其系数的$nn'$范数矩。这些矩存在于衰变界[(139)](#grh-eq-real-coefficient-decay)。这里，对于大的$x$，间隙超过$500(n+n')^3+2nn'+8(n+n')^2$：在移位列表中，第一个块带有分离的顺序$w_l$，添加的块只有正号，相反符号之间的间隙在$h_2/2$下方。高斯范数中的收敛意味着希尔伯特范数中的相等性。

在任何固定的有限水平上，取有限多个有限阿代尔的个代表和相应算术商的实数西格尔集。然后，相同的范数界限使得这些集合上的每组中至多多项式增长的内核，并且一个实变量的乘法满足前面的矩估计。源上的快速减小足以使卷积和 θ 积分进行交换。明确地，用$f=R(E_j)f$替换提升中的$g\mapsto gz^{-1}$会在其实向量上插入$\omega(E_j^\vee)$。对目标进行右卷积插入$\omega(E_{j+1})$。式[(25)](#grh-eq-seesaw-projectors)证明目标是通过目标幂等再现的。

即使在已知其有界性之前将其应用于收敛 theta 积分，在固定有限级别上进行的幂等卷积也会产生快速减小的尖点形式。首先通过限制其绝对值，将积分结果截断为目标商的函数。它的卷积是平方可积的并且具有零真常数项。事实上，展开单能商使用$\int E_{j+1}(a u b)\,du$在相应的实单能根上表达卷积核的每个常数项。这些积分消失是因为该离散级数系数在包络代数中心下是有限的并且属于 Harish--Chandra Schwartz 空间。因此，它的左平移和右平移具有零真常数项\[[15](#grh-bib-harishchandracollectedv), Theorem 9.1, p. 48\]。对于有界函数和可积系数来说，展开是绝对的。在固定的有限水平上，实数算术商的数量是有限的。在每一个上，固定无穷小特征的理想和固定紧型的幂等给出了有限维自同构空间\[[7](#grh-bib-borelreductive), Theorem 8.4 in the author's notes\]；另见\[[14](#grh-bib-harishchandraautomorphic), Theorem 1\]。通过矩估计，随着截断阈值趋向无穷大，这些卷积的值收敛到未截断的卷积。通过在有限确定集上进行评估，函数的有限维空间被封闭以实现逐点收敛。提升属于该空间，并且在西格尔集上快速减小\[[24](#grh-bib-millerschmiddecay), Theorems 2.23 and 2.24\]。在逆积分中，目标形式的共轭在同一向量上插入$\omega(E_{j+1})$，[(25)](#grh-eq-seesaw-projectors)给出双源类型。在两个西格尔集上，联合范数估计是两个实数范数的多项式界限的乘积。两种形式的快速下降给出了二重积分的绝对收敛。由此Fubini给出了与原提升相同的θ 核和规定的水平体积因子的转置关系。

<a id="grh-heading-26"></a>

### 7.3 单次提升下的周期

对于源字符串等级$s-1-2i$和等级零$X_j$，使用下面描述的字符串映射$T$。对于目标评分$d'$，theta常数项由有理矩阵$Z_1$对至少为零的度矩阵进行索引，其中输入度$(b,a)$是$d'(b)-\deg(a)$。我们使用零分级和实际目标分级。无论哪种方式，保留与$T$一致的条款

$$
\deg(a)>0,\qquad \deg'(b)<\deg(a)
$$

给出相同的傅里叶系数：对这些条目的对偶加商求平均值，字符为$T$。此比较使用厄米形式的等级反转伴随。

我们回想一下两次轨道计算。对源单能进行平均会消除一项，除非其特征与保留其负度项的子群上的$T$一致。详细地说，让$v'$至少在$\max(1,2+\deg(a'))$级得到支持。如果$Z_1v'$在$d'(b)+\deg(c)\le0$时在目标$d'$级中最多消失$\max(\deg(a'),-1)$和$(Z_1)_{b,(a')^\vee}v'_c=0$，则使用$v'$和位置$a'$对偶向量的艾希勒变换将$Z_1$改变正度，并且将源等级提高至少两倍。通过改变其加性参数，根据阿代尔的字符的非简并性，可以得到：

$$
[(Z_1^*Z_1-T^*T)v']_{a'}=0 .
$$

这是横流的海森堡相位的线性系数。这里的星号是两种形式的附加词，$(a')^\vee$反转字符串。

对于目标等级为零，在此测试中使用正等级源列及其对偶以获得$T$上半列的 格拉姆 矩阵。$Z_1$的这些列是独立的：在关系中选择最低等级的非零系数，然后在其后继者处使用检验。该后继者处的$T^*T v'$项是所选系数的非零倍数。 Rational Witt 扩展现在将正级列与$T$的列对齐。共入条件的稳定子正是目标贝塞尔群。要看到这一点，请降低目标琴弦等级。高一级的源列在目标字符串中具有非零主元，并且仅在其上方之前处理过的项。因此，稳定器以较高等级为模来固定该目标矢量。酉性提供了相反的块和对定商的作用。

对于实际的目标评分，来自正源评分的负度条目已经由公共条件固定。对于其余条目，按照等级递增的顺序从目标字符串的底部开始下降。要测试$(b,a)$和$\deg'(b)<\deg(a)\le0$，请使用比目标主元高一级的源列与$b$对偶，并取$a'=a^\vee$。它在$Z_1$下的图像具有对偶于$b$的向量的非零倍数的枢轴，具有更高次数的项。这些其他术语与$Z_1e_a$较低目标等级中已显示为零的条目配对。测试中的两个支持条件都受到这些相同的约束。与$T^*T$的同一性因此固定了$Z_{1,ba}=T_{ba}$。只有$T$的班级在第二次扩展中幸存下来。零分级中的轨道分解和实际分级中的该单项给出了目标贝塞尔商的展开，其中常数项为$T$。有理不变性源自该常数项的协方差。其下一步的单能特征源自$TT^*$，即目标串与其下一个中间因子的移位。在开始时，移位给出了自$j_E c_{\rm st}=-(g\varpi)^{-1}$以来的庞加莱特征。

这里可以在两个傅里叶展开之间传递之前检查绝对收敛性。在可积再现实现中，为混合模型零项写入$E_0$，为互补各向同性坐标的嵌入写入$\kappa$。在合适的框架中，真空$u$具有$u(0)\ne0$。由于真空因子的分裂，所以$\|E_0\rho(z+\kappa t)u\|=|G_0(\pi z+t)|$、与$\pi$的投影到余坐标和$G_0$可积。事实上，这里的两个因子是真正的高斯因子和有限积分盒指标。与$c'=\int_{L'}|u(-\kappa t)|\,dt>0$建立一个紧凑邻域$L'$。复制恒等式$\int F(z)\rho(z)w\,dz=w(0)F$，在取零项之前与$w=\rho(\kappa t)u$一起应用，给出

$$
c'\|E_0\rho(\kappa\eta)F\|
 \le \int |F(z)|\int_{\eta+L'}|G_0(\pi z+t)|\,dt\,dz .
$$

有理数$\eta$的集合$\eta+L'$的重叠最多为$\#((L'-L')\cap E^{\dim t})$。因此，零项的范数之和以常数倍$\|F\|_1$为界，并且 theta 函数的应用限制了绝对傅里叶和。

前面的贝塞尔商是紧凑的，因此传入函数和 Weil 在其代表上的平移是有界的。在目标点处，用以下意义上的有界高度的有理等价类和真实框架替换其有限类和真实框架。在其移动的自对偶格中，厄米欧几里得长度小于 1 的向量跨越各向同性空间，因为它们的厄米对是积分的，并且所有复数绝对值都小于 1。在单一坐标系中，在每个实数位置将此跨度扩大两倍，并将对偶各向同性跨度扩大$1/2$，固定补数。实际最小值$\mu$增加到至少$\min(2\mu,1/2)$。事实上，之前比一个短的每个向量都位于扩展子空间中。经过$O(1+|\log\mu|)$次扩张后，最小值被限制在下面。马勒紧致性现在将移动的自对偶格置于紧集模有理等距中。每个膨胀的矩阵范围在实数群的固定紧凑子集上。因此，相关的 Weil 算子范数至多是由倒数第一最小值、连续性和次乘性定义的高度的固定幂。快速递减的自同构检验在目标商的积分中吸收了该幂。这些界限允许对两个周期进行傅里叶重排和富比尼重排。在最初的庞加莱步骤中，绝对和来自于用于展开[(17)](#grh-eq-unfold)的相同截止主音。

<a id="grh-heading-27"></a>

### 7.4 展开周期中的有限和

我们记录有限轨道和的归一化。对于分级的$Y_j$，令$B_j$为其定群与其分级串的上单位三角形群的乘积。设$S_j=B_j(\mathbb A_f)$和$J_j=K_j(\vartheta)$。假设$A_j$是包含$J_j$的紧开，紧集$D_j'$满足每个$S_j$轨道的有限点可以做出贡献。每个轨道从该组中选择一个$xJ_j$，并形成其$S_j\cap A_j$轨道的并集$T_j$。这是一个有限集，因为$A_jD_j'$是紧的。将$T_j$的给定点带回$T_j$的$S_j\cap A_j$的陪集数为

$$
\mu(xJ_j)=
 [S_j\cap xJ_jx^{-1}:S_j\cap xJ_jx^{-1}\cap A_j].
$$

如果对于某个固定的$e$，$xJ_jx^{-1}$的每个元素在$A_j$中都有其$q^e$次方，则该索引除以$q$次方。事实上，稳定器与普通核心的有限商具有除以$q^e$的指数。根据柯西定理，每个素数除以其阶数除以$q$。

在$S_j$中给出$S_j\cap A_j$卷一。沿任何有贡献的轨道的$\mathbf 1_{T_j}/\mu$的平均值是一。对于泛型系数和自守检验函数的乘积，首先分解$B_j(E^+)\backslash U(Y_j)(\mathbb A)$到$B_j(\mathbb A)\backslash U(Y_j)(\mathbb A)$上的积分。后一张图上的非负截止值$\beta$，每个左$B_j(\mathbb A)$轨道上平均有一个，在插入有限截止值后给出无限权重$\int_{S_j}\beta(g_\infty,s)\,ds$。假设内部$B_j$-周期是

$$
\mathop{\mathrm{vol}}(J_j)^{-1}a_j(g_\infty)b_j(g_fJ_j).
$$

Fubini 然后给出有限和$\sum_{x\in T_j}b_j(x)/\mu(x)$乘以实际因子相对于上述截止值的积分。一旦$a_j$和$A_j$固定，此常数就固定，然后再选择$J_j,T_j$或$b_j$。每个$J_j$-陪集的体积抵消了该周期内的倒数体积。我们可以首先将此论证应用于绝对值。如果有限因子非零，则周期的绝对可积性给出了分离的实数因子相对于其截断的可积性。如果所有这些因素都为零，则周期也为零。

对于这些切割，采取$A_0=K(g)$，并在稍后阶段采取完整的格稳定剂$A_j$。有限框架中初始庞加莱支持为$B_0(\mathbb A_f)K(g)$。接下来是在零级子群上展开其定义的周期：有限项只有在框架稳定器左平移后才能进入$K(g)$。在后期阶段，有限陪集由字符串标志的主元在积分自适应基础上控制。写$s=m-1-j$表示其长度，写$\beta_i$表示对角轴。相对于参考枢轴

$$
u_j\quad(s\ \text{为奇数}),\qquad
 u_j a_f^{-1},\ u_j\bar a_f
       \quad(s\ \text{偶数情形，前半部分和后半部分}),
$$

它们的估值差异在扭曲位置及其共轭处为零，并且在这些位置处于$[-j,j]$中。我们给出了用于该陈述的有限比较。

让$c_{\rm st}=-(j_E g\varpi)^{-1}\in E^+$。字符串评估$T\colon Y_j\to Y_{j+1}$杀死$X_j$，将每个特征串位置发送到较短字符串的相同位置，并且对于奇数$s$具有正、零和负等级的系数$1,-Nc_{\rm st}, c_{\rm st}$，对于偶数$s$具有正负等级的系数$c_{\rm st},1$。会降低一级。有限数据由$b_0\widehat{\mathcal O}_E^{\dim Y_j\dim Y_{j+1}}$的平移确定，其中$b_0$的估值是$\overline{\alpha/a_f}$的估值，在每个选定的扭曲位置额外增加一个。接下来通过扩展其有限加性特征中的残差增量并应用真空平移规则。对于该数据的平移，乘以$\bar b_0/\alpha$后，$T$处零项的非零迫使负度项中的频率与两个移动坐标系中的整矩阵一致。事实上，互补各向同性空间中的不变平移通过其整格上字符的正交性消灭了所有其他频率。等效地，当目标等级小于源等级时，两个有限框架$X,X'$和$W'_{ba}=(\bar b_0/\alpha)T_{ba}$中存在$W'=X'\! L X^{-1}$和$L$积分。若$B,B'$为两个适应碱基，则矩阵

$$
(B')^{-1}W'J^{-1} B^{-*}
    =((B')^{-1}X')L(B^{-1}X)^*
$$

是不可或缺的。其$(i,s-1-i)$项是涉及$T_{ii}$的单一负度比较。写出$T_{ii}=c_iJ_{i,s-1-i}$给出$v_w(\beta'_i)\le v_w(\bar b_0c_i/(\alpha\bar\beta_{s-1-i}))$。这里$c_i=1$或者$c_{\rm st}$，$c_{\rm st}$有$a_f\bar a_f$的估值。减去参考值给出下一个偏差的上限，仅在共轭扭曲位置额外一个。在积分厄米格中配对相反的主元给出了该上限的下限，因为它们的估值和是非负的。

最后一个断言的例外是在$N$上的奇数串的中间枢轴处，由于形式中的因素$-N$，总和可以是$-1$。在这种情况下，将给定的上半场枢轴（包括中间的枢轴）放入$w\mid\pi_N$处的对角框架中。在定块上使用恒等式，在相反位置上使用逆共轭枢轴。在共轭处取格拉姆对偶。中间和与$-1$的相等使得该框架在两个地方都具有给定的上半轴估值。具有相同估值的两个框架的不同之处在于左贝塞尔组和右积分稳定器。新框架与那里的确定最大紧群进行交换。因此，通过零项的等方差性和$N$处行列式特征的无分支性，$R_N$中使用的$w$处的中心平移对该系数的作用微不足道。$R_N$中的因子$1-z_w$杀死它，在非零周期内排除此异常。

对于关于框架的轨道断言，首先将枢轴乘以局部单位以使上半弦的对角枢轴相等。然后，它们的积分原始列具有相同的 格拉姆 矩阵。在剩余域上，它们之间的等距通过分裂非简并部分并选择根式的对偶而延伸。为了提升模数更高的功率，请求解保留这些列上的 格拉姆 矩阵的线性校正，然后将校正扩展到全帧。方程的厄米部分是使用积分痕一元素求解的。倾斜部分扩展了原始列上的规定值，因为它们是直接被加数。这适用于未分支的二次扩展，包括两个，以及通过扩展一个因子上的列和另一个因子上的成对协向量来扩展一对分裂。完成所得的局部等轴测图即可得到所需的贝塞尔轨道。

因此，$D_j'$可以由每个已实现的偏差向量的一个积分稳定器陪集组成，并在扭曲位置及其共轭处支持代表。在每个这样的位置处的有限归约群对于其下方的有理素数$p$都有主核亲$p$。在与固定代表共轭时，$p$足够高的幂将该核带入$A_j$。因此，权重$1/\mu$的分母由$q=\prod_{w\mid\mathfrak q}Nw$支持。当$\mathfrak q=1$时，割有$D_j'=A_j$、$\mu=1$个，最多$C_{\rm cut}=g^{fn_m^2}$个陪集。这是根据等级最多$n_m$的显着归约核的商的顺序得出的。

<a id="grh-heading-28"></a>

### 7.5 两条相邻箭头的配对

考虑$Y_j$中的两个箭头为偶数$j$。第一个有限 Hom 空间被取到它的伴随，并且第一个目标形式被否定。令$T,T'$为两个弦映射。在最终的目标空间总和中，频率为$(T^*,T')$。对反对角弦的直接求值给出$-TT^*+(T')^*T'=0$；两个乘积都是平移两个位置，每个位置的系数相同，包括中间的因子$-N$。第一个分量中的伴随保留了度数，因为形式配对相反的等级。两个 theta 评估的乘积是其张量在此缩放伴随下的 theta 评估。该识别中的比较常数由真空固定。对正度空间求平均给出组合空间上的零项。在第一个单能上，$T(u-1)$的海森堡特征取消了即将到来的周期的特征。在中间单能的两个频率是$T^*u,T'u$，因此它们的相位被显示的各向同性抵消。剩余的零度位移具有两个中间矢量的各向同性线$E(z+z'')$中的值。实际上中间字符串的一级向量映射到$c_{\rm st}(z+z'')$，系数就是$X_{j+1}$上$u-1$对应的行。该行是单能的累加，并且是满射的，如使用一级向量和$X_{j+1}$上任何规定的双行的艾希勒平移所见。沿着它的积分正是去除该平面的进一步零项。最后一对中间的字符串是空的。那里向量$z/\pi_N$变成$X_m$的附加单位向量。

对于字符因子，将第一个特征串长度写为$2u+1$，将这对的三个确定空格上的决定因素写为$\delta_i$。在组合Hom空间的正度子空间上，行列式为$(\delta_0\delta_2)^u\delta_1^{-p'}$，其中$p'$是正级目标向量的数量。零项贡献了其$\upsilon$值的倒数。在中间对$p'=2u-1$和去除平面贡献$\upsilon(\delta_1)$。最后一对$p'=u=0$。在包含缩放伴随因子后，这些因素消除了原始字符和确定字符之间的排名偏移$(u,-2u,u)$。范一行列式不带有绝对值因子。在有限坐标中，评估的顺序是按频率$\alpha^{-1}(T^*,T')$平移，取两个零项，然后应用逆张量识别。

在定空间上，所得实函数是组合定提升上的线性函数。对于多项式实数数据，接下来是分离两组变量并应用 Schur 正交性。矩形矩阵上多项式的柯西分解是无重数的。规定紧凑类型中的多项式部分是 Schur 矩阵项的线性组合。它的积分给出了射流的两个 Schur 矩阵的相应系数，按照两个箭头的顺序。在每个有限元组处，紧积分在实 Fock 向量中是连续的。多项式是稠密的。对于任意真实数据的传递，对于所有$\vartheta$，取在所有有限元组、列和测试向量上评估的固定有限维确定系数空间的对偶图像。通过在分隔图像的有限坐标集处进行评估，该图像针对逐点收敛而闭合。因此，一个线性函数在这些评估中同时起作用。系数描述扩展到评估的实向量。它独立于$\vartheta$，因为所有的扭曲都具有相同的实际重量。最后一步，紧凑平均是沿着$U(Y_m)\hookrightarrow U(X_m)$进行限制的交织器。[5](#grh-sec-hermitian-spaces)节的列规则将权重交织在一起，因此交织器是标量乘以指定的分支图。因素$\prod_v v(\bar\pi_N)^{-q_v}$也包含在这个限制之中。最高向量系数用其韦伊值代数形式标识解析定形：最高向量的紧轨道跨越其不可约表示，因此这些系数决定了整个值。因此，与紧凑体积积分可以给出具有相同限制图的有限类和配对。

<a id="grh-heading-29"></a>

### 7.6 整的有限位数据

要评估原始格上的有限零项，请更改$N$处的框架。输入$P=\{w:w\mid\pi_N\}$和$j_P=1_P$。让$\epsilon\in\widehat{\mathcal O}_E^\times$有$\epsilon\bar\epsilon=-1$，通过局部单位上的范满射是可能的。在最后两个确定的方向$e,e'$放

$$
A_N=(\pi_N-1)j_P+(\bar\pi_N^{-1}-1)\bar j_P,\qquad
 \rho_N=e+\bar\epsilon\,\bar j_P e',\qquad
 \gamma_N=1+A_N\rho_N\rho_N^* .
$$

这是幺正的，因为$\rho_N^*\rho_N=1$和$(1+A_N)(1+\bar A_N)=1$。在两个局部因子中它的区块是

$$
\begin{pmatrix}\pi_N&(\pi_N-1)\epsilon\\0&1\end{pmatrix},
 \qquad
 \begin{pmatrix}\bar\pi_N^{-1}&0\\
       (\bar\pi_N^{-1}-1)\bar\epsilon&1\end{pmatrix}.
$$

对于$x=\gamma_N e_a$列，设置$b_a=A_N\pi_N^{-1}(\epsilon j_P\mathbf1_{a=e'} +\bar j_P\mathbf1_{a=e})$。那么$x$在两个显示方向外积分，$\bar\pi_N x$积分，两个余数$b_a-x_e/\pi_N$和$\bar\epsilon b_a-x_{e'}/\pi_N$积分。这是旧框架的两个混合坐标$e',u_jz$中的完整性条件。事实上，$e'$上的系数是$\bar\pi_N x_e$，$u_jz$上的系数是$x_z/u_j-x_e/\pi_N$。

令$\delta$为所选伊代尔除以$\bar\pi_g$的共轭商，因此它等于$N$分之一。该对中第一个翻转因子的缩放比例为$s_0=\bar\epsilon\bar\alpha/\alpha$。将上面的列嵌入到第一个因子上具有该尺度的零度空间中，并添加$s_0u_jb_a(z+z'')$。从$u_{j+2}=u_j/(a_f/\bar a_f)$开始，第二个换算中间系数为$\bar\epsilon\delta b_a =\bar\epsilon b_a$。因此，较小格平移的提升矩阵在两个旧格中都是积分的。在最后一对中，新坐标$z/\pi_N$在其有限框架中具有对角因子$\delta$。对应的余数为$-(x_e+\epsilon x_{e'})/\pi_N$，由相同的两个同余积分。该提升矩阵消除了附加下的叠加频率，因为频率在确定的中间块上为零。

在混合实现中，平移真空的有限零项为零，除非其在积分变量中的频率位于用于该平均值的积分子群的对偶中。刚刚构建的积分提升矩阵使得原始真空的零项通过传输的较小自对偶格中的平移来固定。相应的不变线是一维的。因此，这项是固定标量乘以它的真空。混合实现中的平移公式给出相同的标量乘以单位根乘以提升矩阵的伴随平移的真空，当双格条件失败时，因子为零。要查看积分偏移，请从原始平移中减去整向量，将其放入幸存坐标与各向同性积分变量的总和中。然后，伴随函数会读取幸存的坐标，因为它会杀死各向同性变量。改变减法向量可以改变整向量的余数和单位根的相位。这也解释了为什么叠加频率在确定坐标上没有给出额外的偏移。

远离$N$，框架$\gamma_N$为一，$b_a$消失。在翻转空间两侧的因子$\bar\pi_g,\pi_g$之后，伴随性保持完整性。在新的最终坐标处，它保留与刚刚描述的因子$\delta$相同的条件。结合两个箭头返回，在远离$qN$的地方，平移乘以$\pi_g$后是积分的。对于有限等距的真空变换$k$，格平移上的展开是相位绝对值为一的$\widehat{\mathcal O}_E^d/ (\widehat{\mathcal O}_E^d\cap k^{-1}\widehat{\mathcal O}_E^d)$上的平均值，乘以$k$的有限韦伊乘数。这是通过平移投影到传输的不变线来获得的。乘数绝对值的平方是平均组的指数，通过取真空投影的范数如下。如果$b_k$是交点阵的基矩阵，则平均值的乘数是$\Delta_f(k)=\chi_f(\det b_k)$，$\chi_f$如[A.4](#grh-sec-theta-period)节。非归一化和的系数为$\Delta_f(k)/|\Delta_f(k)|^2$。在超过$\ell\nmid q$的地方，$k$和$k^{-1}$是整数，取局部基等于原来的基。因此该因子和平均指数的单位为$\ell$。这些单位行列式上的提升字符的值也是单位，因为它们的有限单位部分是留数字符。对于固定对角因子$\delta$，索引除以$g^{f d}$。将固定振荡器乘法器和真空评估与韦伊作用中的行列式特征分开。前者给出与扭曲无关的标量。保留有限张量系数中由$\vartheta$产生的每个行列式值，包括其在$\delta$上的值。具有有限导子的权重零特征通过紧凑范数一伊代尔类群的有限商因子，因此这些值是单位根。它们的共轭绝对值和有限完整性都不会改变估计值。对于原始箭头的每个移动数据，残差增量在每个共轭中具有最多 1 范数的傅里叶平均值。其分母与$q$素数的部分除以$C_{\rm cut}$。一对的评估加上除数$C_{\rm cut}^{\,2}$，因为组合的定本空间的秩最多为$2n_m^2$。

$N$处的剩余展开式具有特别简单的形式。在$P$的共轭处，邻接$\bar\pi_N^{-1}\widehat{\mathcal O}_E(1,\bar\epsilon)$得到$\gamma_N\widehat{\mathcal O}_E^2$；其他方向不变。不相交陪集在每个$w\in P$处的中间定群的$N$-残差空间中给出由$y$索引的和。在第一个箭头的逆伴随下，这些是同声翻译

$$
-y/N\quad\text{在第一个末列},\qquad
 -\overline y/N\quad\text{在第二个末行}.
$$

在此扩展之前，所有翻译都是在$N$上整合的，并且它们没有引入额外的依赖于$y$的阶段。投影到两侧的$N$-真空仅保持$y=0$。因此，将同时求和应用于该投影即可恢复原始对数据。特别是，最终的翻译元组在远离$qN$的每个地方都具有乘以$\pi_g$后的积分。它们的系数在远离$q$（包括$N$）的所有有理素数处满足更强的条件。

连续的切割给出有限的系数和。在此总和中使用归一化有限海森堡转换。与 theta 乘积公式 中的平移相关的相位也可以包含在它们的系数中。使用每个箭头中第[A.4](#grh-sec-theta-period)部分按$\kappa_0^{n_j n_{j+1}}$缩放的真空。相应的逆因子一次包含在下面的固定标量$C_f$中。对于$\mathfrak q=1$，在真空评估之前其绝对和至多为$C_{\rm cut}^{\,m}$。后者评价中使用的固定分母由$d_{\rm cut}=C_{\rm cut}^{\,2m}$清除。如果$A_\infty$是通过将连续的实截止积分应用到最终的紧凑平均系数而得到的，而$C_f$是固定的有限评估标量的乘积，则原始周期等于$A_\infty C_f$乘以该有限和在清除分母之前的周期。如果该乘积非零，则选择$c_{\rm ss}=d_{\rm cut}/(A_\infty C_f)$；如果该乘积为零，则选择$c_{\rm ss}=1$零数据。因此，庞加莱输入的归一化是非零的，并且对于所有扭曲都是通用的。每对的$N$-展开式中的项数最多为$N^{fn_m}$。在案例$\mathfrak q=1$中，每$\sigma$之后得到的系数和至多为

$$
C_{\rm cut}^{\,3m}N^{fn_m m/2}\le \exp(x^{60}).
$$

系数在所有不除$q$的素数上的嵌入处是积分，包括那些超过$g$和$N$的素数。

最后，整个张量和在每个 $X_j$ 的源稳定器下保持不变，最后一组元素固定为 1。在评估之前，先排列 $T_j$ 并保留其轨道重数。有限评估通过其伴随物与定域块和零项行列式计算的兼容性将两个动作交织在一起。这种不变性属于张量之和。在生成的迭代积分中，我们可以对指定列级别的 $X_j$ 的有限类求和。水平-体积因素相互抵消，类别稳定因素变得微不足道。因此，这些值是喷流 Schur 矩阵的组成之和，没有来自类别的新分母。系数运算、同时的 $N$ 平移和以及分支图对于每个扭曲都引用相同的 Weyl 格。对于每个 $\vartheta$，固定上面的有限支持系数函数 $\Psi$，对每个允许的扭曲使用相同的 $c_{\rm ss}\ne0$。每个箭头的界限适用于每个受支持的元组以及该箭头处的两个类代表，因此可以在求和之前获取界限的乘积。将 $B_{\vartheta,\Psi}$ 写入由这些类和和最终限制给出的映射，我们得到，对于每一列 $\phi\in C_N$，

<a id="grh-eq-seesaw-definite"></a>

$$
\Theta_\vartheta\mathsf P(c_{\rm ss}\phi)
             =B_{\vartheta,\Psi}\phi,\qquad \phi\in C_N ,
\tag{26}
$$

其中$\mathsf P$表示原始庞加莱图。实际上，通过转置关系和有限轨道和，每个步骤都在与共轭目标测试的配对中给出了相等性。在最后一步，确定的类和配对是非简并的，因此其配对的相等性是在所述有限坐标中两个提升的相等性。

<a id="grh-page-short"></a>

<a id="grh-sec-short-comparison"></a>

## 8 整除性与短族

<a id="grh-heading-31"></a>

### 8.1 小整列

列空间$C$由$X_0$上的代数形式组成，其级别如第[5](#grh-sec-hermitian-spaces)节所述。它的 Weyl 表示是超过$A$的张量积，每个地方都有一行长度$a$。在$\Phi\setminus A$处是微不足道的，行列式指数为零。在单行表示中，向量$z=(z_1,\ldots,z_k)$处的评估具有坐标$z^{\mathbf m}$和$|\mathbf m|=a$。范数的平方是

$$
\sum_{|\mathbf m|=a}\frac{a!}{\mathbf m!}|z^{\mathbf m}|^2
     =\left(\sum_{j=1}^k |z_j|^2\right)^a.
$$

事实上，单项式对于具有平方范数的差分对是正交的$\mathbf m!$，并且最高的单项式具有平方范数$a!$。由该最高范数归一化的对偶形式给出了显示的韦伊形式。在局部 Weyl 格中，当$z$的坐标是积分时，这些评估坐标是积分的。

<a id="grh-lem-small-columns"></a>

**引理 8.1**. 子空间$C_N=R_N C$由所有有限嵌入处的列积分组成，并且每个Weyl范数平方值的每个共轭最多$\exp(\mathcal B)$。

*证明。* 对于由$h$表示的有限类，让$L_h=E^k\cap h\widehat{\mathcal O}_E^k$在$\mathbf C^{fk}$上具有正的厄米度量。它是厄米自对偶的，正如在所有有限完成中所看到的那样。实内积的对偶是$2\mathfrak D_E^{-1} L_h$，因为实内积是厄米形式的迹的一半。整数$N_1d$属于$\mathfrak D_E$：相对异生成元除以$N_1$，$K$的异生成元由$\sqrt{-d}$生成，除以$d$。因此乘以$N_1d$将实对偶变为$L_h$。每个非零$z\in L_h$的长度至少为一，因为其厄米平方是非零代数整数，并且至少一个共轭的绝对值至少为一。因此，实对偶的第一个最小值至少为$(N_1d)^{-1}$。

根据欧几里得转移不等式\[[3](#grh-bib-banaszczyktransference), Theorem 2.1\]，$L_h$的最后一个最小值至多是$2fkN_1d$。从该大小的实数线性独立格向量族中选择$k$向量$v_1,\ldots,v_k$，使它们形成$E$基。这种选择的存在是因为维度小于$k$的$E$-子空间的维度小于$2fk$的真实跨度。在每个$\tau\in A$处用$t_{\tau j}$个单位根评估$\sum_j t_{\tau j}\tau(v_j)$处的 Weyl 表示。在每个有限嵌入中，坐标在传输格中都是积分。在评估之前，每个共轭体的向量长度最多为$k(2fkN_1d)$。因此，任何这样的评估张量最多都有范数的平方

$$
(2fk^2N_1d)^{2a|A|}.
$$

这些张量跨越值空间。评估上的线性函数消失为零，因为其$t_{\tau j}$中的多项式在每个变量中的次数最多为$a$，并且在每个变量中具有超过$a$个不同条目的网格上消失。在第[5](#grh-sec-hermitian-spaces)节中，类稳定器是微不足道的，因此张量可以用作一类支持的形式的值。扩展到其他代表通过有理酉矩阵起作用并传输有限格，保留两个界限。

运算符$R_N$是第[6](#grh-sec-spanning)节的$f$个运算符$1-z_w$的乘积。中心翻译保留了值的积分和阿基米德条件，因此在取得这些差异后，它们将范数平方乘以至多$4^f$。所得界限的对数为$O_{q_0,d}(fa\log x)$，对于较大的$x$，最多为$\mathcal B$。由于$R_N$将$C$的生成集变为$C_N$的生成集，这证明了断言。 ◻

<a id="grh-sec-short-projection"></a>

### 8.2 投影与类和范数

在最终的确定空间中，在Weyl坐标中为$(g')^{-1}$的作用写下$\Gamma(g',\iota)$，在$v$处使用$E$的有限嵌入$u\mapsto \iota(\overline{v(u)})$。形式$\phi$在$g'$处的积分条件是$\Gamma(g',\iota)\iota(\phi(g'))$在$\mathcal O_{\mathbf C_\ell}$中有坐标。因此，格稳定剂的任何元素的右平移都保持了完整性。实际上，对这些坐标的附加作用是通过积分可逆 Weyl 矩阵进行的，包括其行列式幂。这验证了每个类别的一名代表中来自相同条件的所有代表的完整性。

对于中心幂等$e_0$，$|\mathsf G|e_0$的系数是代数整数。对于不可约有限表示$\tau$，它在$s$处的贡献是$(\dim\tau)\operatorname{tr}\tau(s^{-1})$，即具有整数重数的单位根之和。投影仪中的表示的$(\dim\tau)^2$之和至多为$|\mathsf G|$，因此在$\mathbf C$的任何自同构之后，系数的绝对值之和至多为$|\mathsf G|^2$。从[(16)](#grh-eq-lift-equivariance)可以看出，在$\Theta_\vartheta$之前应用$|\mathsf G|\rho(e_0s)$可以保留提升上的每个积分界限。如果$(\Theta_1 y)^\sigma$的所有值最多具有Weyl范数的平方$M'$，则$(\Theta_1(|\mathsf G|\rho(e_0s)y))^\sigma$的所有值最多具有范数的平方$|\mathsf G|^4 M'$。三角不等式用于每个值处的相同正定 Weyl 格拉姆 矩阵。

为了用于传递类和，对于大的 $x$，在秩 $n\le n_m$ 的标准正空间上包含 $gN$ 主同余层的任何级别的类数量最多为 $\exp(x^{50})$。为了证明这一点，在由最多 $U_0=2fnN_1d$ 的欧几里得范数向量组成的任何自对偶类格中选择一个 $E$ 基，使用秩 $n$ 中引理 [8.1](#grh-lem-small-columns) 的转移论证。它的 Gram 条目是完整的，并且在每次嵌入时都受到 $U_0^2$ 的限制。通过将球包装在代数整数格中，其第一个最小值至少为 1，可能的 格拉姆 矩阵的数量最多为 $(1+2\sqrt f\,U_0^2)^{2fn^2}$。对于每个 格拉姆 矩阵，使用由 $\mathcal O_E$ 上所选基础生成的格 $A'$。具有该基础的每个类格都位于 $A'$ 及其对偶 $(A')^\vee$ 之间。根据格拉姆行列式上的阿达玛不等式和指数的范数公式，群 $(A')^\vee/A'$ 的阶数最多为 $U_0^{4fn}$。该群的子群至多有 $2fn$ 生成器，因为其在 $(A')^\vee$ 中的逆像是秩为 $2fn$ 的自由阿贝尔群。因此，过格最多有 $U_0^{8 f^2n^2}$ 的可能性，达到由所选基础指定的等距。$gN$ 的主同余层通过减少所有以 $gN$ 为模的矩阵项，在每个光纤中添加最多 $(gN)^{2fn^2}$ 类。结果界限的对数是

$$
O\bigl(f^2 n_m^2\log x+fn_m^2\log(gN)\bigr)\le x^{50}.
$$

这里$n_m=O(x^{11/2})$、$f=O(x^{12})$、$\log(gN)=O(x^{1/2+\varepsilon})$。由于类和的权重最多为$1/a_c$和$\log|\mathsf G|=O(fr^2\log g)$，之前的逐点界限给出的类和范数的平方最多为$e^{x^{99}}M'$。

<a id="grh-heading-33"></a>

### 8.3 局部损失的累积

对于素数$p$和$0<u\le a$写

$$
P_p(u,\tau)=\frac{1-\chi_d(p)}2
 \sum_{\substack{e\ge1\\ e\ {\rm odd}\ {\rm or}\ p=d}}
   \bigl(u/p^e-w([-p^e]\tau)\bigr)_+ .
$$

我们有$P(u,\tau)=2\sum_p P_p(u,\tau)\log p$。对于惰性素数，仅出现奇次幂。在分支素数$d$处，每个幂都以权重$\log d$出现，这说明了$P_d$中的因子$1/2$。分裂素数没有贡献。所有的总和都是有限的，有$p<x_1$的支持，因为$w(\tau)\ge a/x_1$。定义增益

$$
G_p=m\left(\sum_{\tau\in A}P_p(a,\tau)
                   +k\sum_{\tau\in\Phi}P_p(w(\tau),\tau)\right).
$$

$x_1$以下非分裂素数之外为零。对于这些素数，将

$$
c_p=3fa(\log b)^2\frac{\xi_p}{p},
 \qquad
 \xi_p=
 \begin{cases}
 m,&p\equiv 1\text{ 或 }-1\bmod m,\\
 1,&\text{其他情形}.
 \end{cases}
$$

将$c_N=4mfb$放在其他素数处，将$c_p=0$放在其他素数处。层素数$N$大于$x_1$。

<a id="grh-lem-sum-local-loss"></a>

**引理 8.2**. 总损失满足$\sum_p c_p\log p\le\mathcal B$。

*证明。* 为了将$\xi_p/p$的和限制在非分裂素数上，将普通项扩展到$x_1$以下的所有整数。对于两个特殊类别，用$m/(mj-1)\le2/j$和$m/(mj+1)\le1/j$代替$j\ge1$；在任一班级$j\le x_1$。所得的总和最多为$4(1+\log x_1)$。使用$\log N\le30m\log b$和$m^2\le4x$给出

$$
\sum_p c_p\log p
 \le12fa(\log b)^2(1+\log x_1)\log x_1
             +480fa\log b.
$$

除以$fa(\log b)^3$并使用$\log x_1=(\log b)^{1/6}$。该比率趋于零。 ◻

令$Q_0$为庞加莱映射对$C_N$的限制，乘以公共常数跷跷板。放$Q_s=|\mathsf G|\rho(e_0s)Q_0$。对于嵌入$\iota\colon \mathbf C\hookrightarrow\mathbf C_\ell$，使用$X_0$上的传输外尔格，为$\iota$处的列积分写下$C_{\iota}^{\rm int}$。

<a id="grh-sec-short-integral-columns"></a>

### 8.4 定号空间上的整性比较

写下$K_j^X$表示对$\bar\pi_g$进行恒等约简，最后一行在$X_j$上对$\pi_N$进行固定模。在$j=0$处的空间是$C$。$\iota\colon \mathbf C\hookrightarrow\mathbf C_p$下，令$w_v$为$\iota\circ v$引出的地方，并使用[5](#grh-sec-hermitian-spaces)节的截断图$\kappa=(a_{v,h})$。对于重量的形式$(\kappa,e_j)$，传输的 Weyl 格由下式测量

$$
\mathcal G_{j,D_j}(F;g)=
 \left\|\rho_{\kappa,e_j}
      \left(\left(((gD_j)^{-1})_{\iota\circ\bar v}\right)_{v\in\Phi}\right)
      \iota(F(g))\right\|_{\infty,p},
$$

其中范数是 Weyl 坐标中的最大值。有理协变取消了常见的左有理平移。上面$p$可逆的右因子积分通过积分 Weyl 作用及其逆来保留规范。将$F$乘以$z$即可将仪表乘以$|\iota(z)|_p$。仪表列最多写为$gD_0$，所以写$L(D_0)$，所以$L(1)=C_\iota^{\rm int}$。

在固定的$\vartheta$处，放置$q=\operatorname{N}\mathfrak q$。[7](#grh-sec-seesaw)节的有限和使用$\operatorname{Hom}(X_j,X_{j+1})(\mathbb A_f)$中海森堡平移的元组$t=(t_j)_{0\le j<m}$。其系数函数$\Psi$有有限支持，每个支持的$\pi_gt_j$都是远离$qN$的积分，如果$p\nmid q$则为$|\iota(\Psi(t))|_p\le 1$。翻译后的向量是

$$
v_j(t_j)=\rho_f(t_j)\kappa_0^{\,n_jn_{j+1}}\phi_j^0,
$$

其中$\phi_j^0$是标准真空，$\kappa_0$是第[A.5](#grh-sec-standard-theta-products)节中的一阶积分归一化。用这个数据总和写出$B_{\vartheta,\Psi}$作为确定链，然后限制为$Y_m$及其归一化分支图。由于公共标量$c_{\rm ss}$已包含在$Q_0$中，[(26)](#grh-eq-seesaw-definite)在$C_N$上给出$B_{\vartheta,\Psi}z=\Theta_\vartheta Q_0z$。

对于$u_\infty=1$重量的范数决定性特征$e(v)$满足

$$
|\iota(\mu(u))|_p=\prod_v|u_{w_v}|_p^{-e(v)}.
$$

事实上，由于范数一级类群的有限性，一些$u^{s'}\gamma$、$\gamma\in E^1$是完整的，并且位于驯服部分的核心中。然后$\mu(u)^{s'}=\prod_v v(\gamma)^{e(v)}$和$|\gamma|_{w_v}=|u|_{w_v}^{-s'}$。因此行列式是积分可逆矩阵上的单位。韦伊乘数也是其中的一个单位：它的绝对行列式因子通过平移格的初等除数的估值为零，其余因子是单位根。因此，平移真空的积分跨度在$p$之上的$\delta t_j$积分，对于$\delta\in\mathcal O_K\setminus\{0\}$来说，在两个积分酉群之下都是稳定的。

输入列和求和张量数据在$K_j^X$下是不变的，因此有限类积分是相应双陪集的和，具有平凡的稳定器。如果箭头$j$采用$gD_j$处的标距到$hD_{j+1}$处的标距，系数为$p^{\epsilon_j}$，则超量度给出链条的$p^{\sum_j\epsilon_j}$。在对与其两个水平交换的基准进行任何线性运算之后，同样成立。

最后一步，写$\kappa=\gamma+\kappa'$，其中$\kappa'$统计保持原来高度的列，$\gamma$统计缩短一的列。目标图是$\kappa_Y(h)=\kappa'(h)+\gamma(h+1)$。分支图可以通过由输出中至少$k$的高度控制的算子范数来接管$\mathbf Z$。我们给出了结构，因为对这些特定高度的控制用于实际规范估计。

令$P_{\rm br}(Y)$为源上前导列辅数的乘积，首先对$\gamma$计数的列取添加的行，最后对$\kappa'$计数的列取添加的行。对于秩为$n_m-1$的矩阵$X$的乘积，考虑

$$
P_{\rm br}\bigl(\mathop{\mathrm{diag}}(X^{\mathsf t},1)Y\bigr).
$$

如果在每个实数位置，$Y$的最后一行是$(y,0,\ldots,0)$，则沿该行展开会得到目标次乘积的$y$次方。在缩短的列中，它们的行顺序是$2,3,\ldots,n_m-1,1$；其他栏目为$1,2,\ldots,n_m-1$。这些产品中的目标矩阵是$Y_0^{\mathsf t}X$，其中$Y_0$是$Y$的顶部方块。

对于目标未成年人的该产品，将身高小于$k$的列分开。这些都来自缩短的列。为他们的图表写上$\beta$，为其余列的图表写上$\alpha'$。放

$$
L_v=\sum_{h\ge k}h\,a^Y_{v,h},
   \qquad L_*=\sum_{v\in\Phi} L_v,\qquad
   c_*=\prod_{v\in\Phi} L_v! .
$$

$\alpha'$-变量中的乘积乘以$c_*$是积分 Weyl 向量的 Gram 协向量。事实上，Weyl 向量通过对未成年人乘积的评估嵌入到列外幂的张量中。整体矫直提供整体嵌入。它的范数是 Gram 归一化中的一个，可以在最高权重向量上看到。次数的乘积是该张量中的坐标协向量。将外幂展开为$L_v$次张量幂内的反对称张量，$\alpha'$的 Schur 型的正交投影是对称群的中心幂等。其系数的分母为$L_v!$除以特征公式。它保留了反对称张量，并且该子格是原始的，因为它的系数是积分交替数组。因此，乘以$L_v!$给出投影协向量的积分标准画面坐标。

考虑将目标 Weyl 空间的 Cartan 嵌入到$V_\beta\otimes V_{\alpha'}$中，与次多项式的乘法对偶。它是一个等距，如下所示，是范数一的乘积最高向量。它通过拉直得到积分，并且具有积分左逆，因为组合形状中的每个标准画面产品都是其两个子画面的乘积。在上面的两个行顺序中，循环顺序的前$k-1$个字母属于$\alpha'$的每一列。对于这些字母中的每一个，其在未成年人乘积中的频率因此是其在$\beta$的极端画面中的频率加上$\alpha'$-列的数量。在列张量中，任何给定的字母每列最多出现一次。因此，在嘉当嵌入下，$\beta$-因子必须包含这些字母中的每一个，至少与其极端画面一样频繁。它们的频率已经耗尽了它的程度，并且它们的权重空间是一维排列的最高权重空间。因此，$c_*$乘以乘积的 Gram 向量嵌入为$\beta$的置换最高向量，并与$\alpha'$的积分 Gram 向量张量。左逆表明原始 Gram 向量是积分的。代入$Y_0^{\mathsf t}X$保留了这个格，因为多项式表示的 Weyl 矩阵具有积分项。

对于一般$Y$，将每一列乘以第一个最后行条目$y$，然后从第一个之后的列中减去第一个原始列乘以它们的最后行条目。最后一行变成$(y^2,0,\ldots,0)$；所有的未成年人都获得了其学位所赋予的$y$的权力。取消系数恒等式中的单项式，可以看到$c_*P_{\rm br}(\mathop{\mathrm{diag}}(X^{\mathsf t},1)Y)$在$X$中有积分的 Gram 向量系数。使用系数一的不同主导单项式提取$Y$中的标准表格系数。这就给出了积分分支矩阵$J$。

将$\mathop{\mathrm{diag}}(h_v,z_v)$代入$Y$给出

$$
J\rho_{\kappa,e_m}\bigl((\mathop{\mathrm{diag}}(h_v,z_v))_{v\in\Phi}\bigr)
 =\left(\prod_v z_v^{q_v}\right)
       \rho_{\kappa_Y,e_m}\bigl((h_v)_{v\in\Phi}\bigr)J .
$$

这里$q_v=e_m(v)+\sum_h\gamma_v(h)$是[5](#grh-sec-hermitian-spaces)节中指定的指数。$J$的格拉姆伴随将目标最高向量发送到具有多项式$c_*P_{\rm br}$的向量。该向量非零。它的范数至多是$c_*$，因为两个置换最高多项式的乘积对于等距嘉当嵌入来说是对偶的。根据不可约性$JJ^*$是目标上的标量，因此$\|J\|\le c_*$。跷跷板中的$J$的选择就是通过这种归一化进行的。紧积分中的任何比例因子都进入$c_{\rm ss}$。

确实$L_*=O(fmn_mh_2)\le x^{60}$为大$x$。高度$k$的列缩短为$k-1$，高度为1的列对$L_*$没有贡献。因此对于固定的 Weyl Gram 范数，

<a id="grh-eq-short-branch-norm"></a>

$$
\|Jx\|^2\le e^{x^{70}}\|x\|^2,\qquad
 q_v\ge a_{v,1}-2b .
\tag{27}
$$

第二个不等式由$e_m(v)$和$w_m(v)\le2b$的公式得出。归一化限制包括$\prod_v v(\bar\pi_N)^{-q_v}$，因此对于每个复共轭，其平方范数最多增加

<a id="grh-eq-short-branch-real"></a>

$$
\exp\!\left(x^{70}-\log N\sum_v q_v\right).
\tag{28}
$$

$q_v$的不等式保留了真实范数估计中的因子$-|A|a\log N$。

在$p\ne N$处，归一化限制的标量是$p$-adic 单位，并且$J$不会增加规格。在$p=N$取$D_m$，用$w\in\{\,\bar w_v:v\in\Phi\,\}$处的最后一个对角坐标$N$除以$\pi_N$，并在该半部分的其他位置除以$1$，在其另一半上使用共轭转置坐标。对于仪表的$v$分量，$D_m$和$\iota(v(\bar\pi_N))$的最后一个坐标具有相同的范数。因此，它们的$q_v$幂的乘积在归一化限制中被取消。同样的界限也适用于$Y_m$。目标整模块是与给定最终层空间的交集。在选择$\vartheta$之前，源格和用于传输格的 Weyl 表示是固定的。

<a id="grh-heading-35"></a>

#### 素数$N$

写下$P_N=\{w:w\mid\pi_N\}$，并让$S_\iota=\{\bar w_v:v\in\Phi\}$位于$p=N$处。两者都是分裂位的一半，另一半是通过共轭给出的。对于$S\subset S_\iota$，令$U_j(S)$表示有限酉对角线，其最后一项是$S$上的$N^{-1}$和$S_\iota\setminus S$上的$1$。放

$$
D_j=U_j(S_\iota\cap P_N)^{-1},\qquad U_j=U_j(S_\iota).
$$

这里和下面$S_\iota$上的对角线在共轭处通过反转置延伸。在$S_\iota$上，共轭层$D_j^{-1}K_j^XD_j$的最后一列是最后一个基向量模$N$。在$P_N$处，共轭将左下方的条目除以$N$，并将右上角的条目乘以$N$。在相反的地方，相同的条件来自逆转置。因此共轭能级具有高于$N$的积分可逆矩阵。

令$R'_j(g)$为$D_jgD_j^{-1}$的右译。对于两个连续的Hom空间，将$S_\iota$上最后一列模$N$为$z$的整矩阵的指示符写为$b_z$。对于积分框中的矩阵$X$，令$r_N(X)$为其最后一行模$N$。在那里定义$c_z(X)=\psi_N(r_N(X)\cdot z)$并将其扩展为零。这里$z$的范围是中阶和$\psi_N(y)=\psi_0(-\widetilde y/N)$的留数向量，$\widetilde y$是$S_\iota$和$\psi_0$有限真空的加性特征的提升。在两个箭头中，第[7](#grh-sec-seesaw)部分的同时和，两个输入向量都投影到$N$-真空，是由

$$
b_z(TD_j),\qquad c_z(D'_{j+2}T'),\qquad
   D'_{j+2}=U_{j+2}(S_\iota\setminus P_N)^{-1}.
$$

对于这个恒等式，就$P_N$中的$S_\iota$而言，当该列乘以$N$是整数并且其减少等于翻译标签时，翻译后的最后一列恰好是整数。在互补部分，逆转置将该条件与最后一行的条件交换。因此，每对参数都存在一个残差向量。其剩余的海森堡相位为$\psi_N(r_N(D'_{j+2}T')\cdot z)$。在施加原始$N$-真空的积分坐标上，所有其他因素均保持不变。

使用$L_j[f]$作为提升，基准点由$f$命名，并在 Weil 表示中由$(D_j,D_{j+1})$传输。对于第$j$条带有基变字符$\chi_j$的边定义

$$
\begin{aligned}
A_j(k)&=\prod_{w\in S_\iota}(\chi_j)_w(\det k_w)
                           |\det k_w|_w^{-n_j/2},\\
  B_j(k)&=\prod_{w\in S_\iota}(\chi_j)_w(\det k_w)
                           |\det k_w|_w^{-n_{j+1}/2}.
\end{aligned}
$$

这些因素中的范数$|\cdot|_w$是$E_w$的归一化局部绝对值。在这些地方，对命名数据的操作是$A_j(k)B_j(g)^{-1}f(k^{-1}Tg)$对$(g,k)$。通过结合两个显示的命名函数，该对的运算符是

$$
B_j(D_j) A_{j+1}(D'_{j+2})\,
 R'_{j+2}(U_{j+2})\sum_z L_{j+1}[c_z] L_j[b_z].
$$

等级转换后的两个单一字符具有相同的基数变化$\chi_j$，因为所有$n_j$都是偶数。它们在$N$处是无分支的，因此积分可逆矩阵的平移律没有特征因子。

对于每个$w\in S_\iota$，在$1-R'_0(u_w)$的图像中存在一个分支柱，其中$u_w$是一个积分标量单元，在$S_\iota$的其他分量上具有恒等残差。$P_N$的分支暗示了这个版本，因为相反位置的中心翻译是由它的逆表示的。同一单元的两个动作的中心等方差通过$b_e$的提升保留了这些图像，其中$e$是最后一个基向量。如果$z=0$在某个$w$处，算子$L_j[b_z]$在源上的单位标量下是不变的，因此它的贡献在该图像上消失。对于剩余的每个$z$，选择坐标的积分可逆变化，以$e$到$z$模$N$。它在两个提升之间的作用被$b_z,c_z$的变换定律抵消。每个这样的术语与$z=e$的术语相同；他们的数量是一个整数。

对于最后一个坐标是$S_\iota$上的单位的留数向量$y$，选择最后一行和最后一列都等于$y$模$N$的积分可逆$k_y$。在每个剩余域个包含这些数据的矩阵是$y_{\rm last}^{-1}CC^{\mathsf t}$，其中$C$的恒等式最后一列被$y$替换。定义

$$
{\mathfrak F}_j=
      R'_j(U_j)\sum_{y:\ y_{\rm last}\ {\rm unit}}
              \psi_N(y_{\rm last})R'_j(k_y).
$$

变化$T\mapsto U_{j+1}^{-1}TU_j$将最后一行指示器变为最后一列指示器。将$c_e$扩展到其最后一行剩余类并使用该恒等式在分支子空间上给出，

$$
R'_{j+1}(U_{j+1})L_j[c_e]
  ={\mathfrak F}_{j+1}L_j[b_e]
  =\gamma_j L_j[b_e]{\mathfrak F}_j,\qquad
 \gamma_j=\frac{A_j(U_{j+1})}{B_j(U_j)}.
$$

按最后一个留数为零的位置对非单位项进行分组。每个这样的子和在任何这些地方的源中心单元下都是不变的，因此在分支子空间上消失。在第一个恒等式中，$k_y$的最后一列给出了所需的向量，在第二个恒等式中，它的最后一行给出了所需的向量。操作员${\mathfrak F}_j$与中央单位通勤。而且${\mathfrak F}_0$保留了$C$。事实上，如果共轭水平元素固定最后一列模$N$，则通过$U_0^{-1}$将其共轭，给出保留最后一行的整矩阵。其作用是将$y$与单位最后一个坐标进行排列并保留$\psi_N(y_{\rm last})$。在其他素数处，所有这些运算符都通过原始级别起作用。

由于$S_\iota$上有$\det U_{j+1}=\det U_j$，所以$\gamma_j$中的公共字符相消，剩下的因子是$N$的非负幂，所以$|\iota(\gamma_j)|_N\le1$。对于一对中的两个对角字符因子中的每一个，界限为 $N^{2fb}$。实际上，范数一字符对于每个 $v$ 最多贡献 $N^{2b}$ $w_j(v)\le2b$，并且负半秩的局部行列式绝对值贡献 $N$ 的非负幂。迭代将 $m/2$ 运算符 ${\mathfrak F}_j$ 移动到初始列，总成本最多为 $N^{2mfb}$。它在每个边缘的剩余数据由 $b_e$ 命名并由相应的 $(D_j,D_{j+1})$ 传输。

$S_\iota$上的有限矩阵空间上的指标的傅里叶展开式的分母除以$N^{fn_jn_{j+1}}$。该展开式中的平移仅在$\overline{S_\iota}$上具有可能的$N$-分母：$w$处矩阵条目的加性特征由其在$\bar w$处的对偶条目上的平移表示。让$C_0=(1+\sqrt{-d})/2$。取$a_N=C_0-c$，其中$c$是与$\iota$诱导的$K$素数中$C_0$具有相同残基的整数。边$\overline{S_\iota}$位于该素数之上。乘以$a_N$使得所有翻译条目在$N$之上积分。共轭$\bar a_N$是诱导素数处的一个单位，因为$\bar C_0-C_0=-\sqrt{-d}$是那里的一个单位。使用参数$a_N$的普通积分射流估计不会产生比例损失，因为$\bar a_Nd$和$\bar\pi_g$都是$\iota$单位。因此，以$b_e$命名的基准最多将$D_j,D_{j+1}$处的规格乘以$N^{fb}$。转换后的指标与刚刚证明的最后一列条件的水平动作进行交换：源和目标归约都固定$e$，并且当$T$这样做时，$k^{-1}Tg$将$e$精确地映射到$e$。这允许将普通类和应用到转换后的链上。分支后，在分支$\phi$上，使得${\mathfrak F}_0^{m/2}\phi\in L(D_0)$，我们有

<a id="grh-eq-short-n-gauge"></a>

$$
\mathcal G_{Y_m,1}(B_{\vartheta,\Psi}\phi;h)\le N^{3mfb}.
\tag{29}
$$

<a id="grh-lem-short-n-index"></a>

**引理 8.3**. 对于每个$\iota\colon \mathbf C\hookrightarrow\mathbf C_N$，模块

$$
M_N=L(1)\cap({\mathfrak F}_0^{m/2})^{-1}L(D_0)
$$

允许将$L(1)$中的每个有限元组积分重组到$M_N$中，且评估的行列式最多为$4mfb\dim C$。

*证明。* 放入$D=D_0$，固定$S\subset S_\iota$。对于$K_0^X$的每个双陪集，选择一个代表$g$，其中$gDU_0(S)$和$U_0(S)gD$在$N$之上都是整数且可逆的。有理数酉群中的弱近似确保了这一点：当$gD=U_0(S)^{-1}$时，这些地方的两个开条件成立。对于$\phi\in L(DU_0(S))$，$\phi(g)$在固定Weyl 基中的所有坐标都是积分。在每个这样的代表处，使画面$T$的坐标可被$N^{n_T}$整除，其中$n_T$用最后一个字母计算其框，并在实际位置上求和。那么$\rho_{\kappa,0}(U_0(S))\phi(g)$是积分。对于任何$k\in K_0^X$，

$$
U_0(S)gkD=(U_0(S)gD)(D^{-1}kD)
$$

在$N$之上是积分且可逆的。因此所得形式属于$L(D)$。

要在有限元组上执行这些整除性，请在每个坐标处使用整行运算，以在元组的条目中留下最小评估的单个条目。如果该条目的估值小于$n_T$，则将其行乘以$N^{n_T}$除以该条目。这在行列式估值中最多花费$n_T$，并且先前强加的可分性在行操作中仍然存在。总成本最多为$fa\dim C/k$，因为每个$k$个字母在画面上通过排列对称性具有相同的指数和，并且每个实数位置的次数最多为$a$。取$S=S_\iota\cap P_N$得到初始比较$L(1)\to L(D)$。

对于任何$\phi\in L(D)$，$g$处的${\mathfrak F}_0\phi$项是$gDU_0(S_\iota)k_yD^{-1}$处值的一个单位乘以。其$D$量规在$gDU_0(S_\iota)k_y$处测量，系数$k_y$是积分。由此可见${\mathfrak F}_0\phi\in L(DU_0(S_\iota))$。将前面的比较应用于该图像元组并拉回其重组矩阵，然后迭代。这些比较中的矩阵$m/2+1$最多具有产品决定因素评估$(m/2+1)fa\dim C/k\le4mfb\dim C$。所有这些选择都涉及原始列并且独立于$\vartheta$和$\Psi$。 ◻

<a id="grh-heading-36"></a>

#### $N$以外的素数

由[A.5](#grh-sec-standard-theta-products)节可知，$t_j$与$\delta t_j$积分平移的真空积分跨度在$\bar\delta d\,c_{\rm jet}$尺度上具有积分多项式导数。在不同的尺度下，基本尺度的$c$倍，Schur 矩阵的每个条目都会获得因子

$$
\left|\frac{\iota(c)}{\iota(\bar\delta d)}\right|_p^{\,B_j},
 \qquad B_j=\sum_{v\in\Phi}\sum_{h<n_{j+1}} h\,a_{v,h}.
$$

这是因为 Schur jet 中的每个多项式都有$B_j$次；标量扭曲存在于两个行列式字符中。通过弱逼近将$p$上的源点和目标点移动到积分位置，并利用积分等距下真空跨度的稳定性，进行规范的比较。对于$p\nmid qN$，可接受的数据给出$\delta=\pi_g$。实际比例为$c=\bar\pi_g$，因此$p\ne d$的因子为 1。该计算包括两个标记的质数$g_0,g_1$，其中因子$\bar\pi_g$精确补偿允许的平移。因此，除了$N$以外的所有素数和低于$x_1$的非分裂素数，可以在行列式成本为零且规格最多为1的情况下取$M=L(1)$。

假设现在$p<x_1$是不可分裂的。这里$p\nmid N_1gN$和$\pi_g$是一个单位，所以数据位于$\delta=1$的积分范围内。[A.5](#grh-sec-standard-theta-products)节的非分裂展开适用于$c=\bar\pi_g$处的跨度。附录[A](#grh-app-coupled-derivatives)的符号中，重标度具有估值

$$
\rho_p=\begin{cases}
           (p^2-1)^{-1},&p\text{ 在下列域中惰性 }K,\\
           (2(p-1))^{-1},&p=d.
         \end{cases}
$$

引理[A.3](#grh-lem-coupling)中的模$\pi$具有估值$\omega_p=(1-\chi_d(p))/2$。为要单独处理高度一列的嵌入集合编写$V_0\subset\Phi$。通过针对此$V_0$计算[(110)](#grh-eq-coupling-cost)中的$C$，[(112)](#grh-eq-schur-derivative-val)中特定行上的任何费用之前的指数为

$$
J_j(p,V_0)=
   \left(\frac{1}{p-1}-\rho_p\right)B_j
     -\omega_p C-fn_{j+1}^3(1+\lfloor\log_p B_j\rfloor).
$$

代入$\lambda_p=c_p/3$，令$A\setminus V_0$中的$a/p^e$除以$v,v'=[-p^e]v$之和为$\mathcal D_p(V_0)$，$e\ge1$为奇数或$p=d$。然后

<a id="grh-eq-short-jet-gain"></a>

$$
J_j(p,V_0)\ \ge\
 \frac{G_p}{m}-\mathcal D_p(V_0)
   +\omega_p |A\cap V_0|\frac{a}{x_1}
   -\frac{fa(\log b)^2}{mp}.
\tag{30}
$$

证明时，写出$A_v=a\mathbf{1}_{v\in A}$、$A_v^\circ=A_v\mathbf{1}_{v\notin V_0}$、$R_v,L_v$作为高度$2\le h<n_{j+1}$处的列数和它们的盒子总数，并省略全高行列式。它们与显示权重的界限是$R_v\le w(v)+x^{60}$和$kw(v)\le L_v\le kw(v)+x^{60}$。只有高度为$k$的列对$kw(v)$项有贡献，并且由于四舍五入的权重和所有较高的列造成的差异最多为$x^{60}$。$J_j$的第一项正好是$\omega_p\sum_{e\ {\rm live},\,v}(A_v+L_v)/p^e$。这里$e$是正数，如果$p$是惰性的则为奇数。该因子通过对相应的几何级数求和得出。$C$中的配对使用这些指数直至$p^e\le B_j$，当$p=d$时使用$e=0$。减去现场$e$场$v'=[-p^e]v$场演出的成本

$$
\frac{A_v}{p^e}
  -\min\!\left(\frac{A_v^\circ}{p^e},R_{v'}+A_{v'}^\circ\right)
  +\left(\frac{L_v}{p^e}-L_{v'}\right)_+
  -\frac{R_v}{p^e}.
$$

$L$项的正部分至少是$k(w(v)/p^e-w(v'))_+-x^{60}$。如果$v\in A\setminus V_0$和$v'\notin A\setminus V_0$，前两项至少是$(a/p^e-w(v'))_+-x^{60}$。如果$v,v'\in A\setminus V_0$我们可以保留这个正数减去$a/p^e$。对于$v\in A\cap V_0$，这两项给出$a/p^e$；在$e=1$处，这至少是正数加上$a/x_1$。对于$v\notin A$，项为零。

对于大的$x$，自$R_v/p^e\le (a/x+x^{60})/p$和$p<x_1$以来，所有显示的误差均以$v,e$为界以$4a/(mp)$为界。对于$p=d$，配对成本中还有$e=0$项。在$v'=[-1]v$处，两个地方不能同时属于$A$，也不能同时属于$B$，因为它们的模$q_0$的类相反。因此，那里的成本受到$R_{v'}+R_v+ka/x_1+x^{60}\le4a/(mp)$的限制。当$e>\lfloor\log_p B_j\rfloor$时，没有成本，并且所需的正部分受到完整几何项的限制。最后$n_{j+1}^3\le a/(mp)$和$B_j\le b^2$为大$x$。$4a/(mp)$个误差与数字和项的总和最多为$fa(\log b)^2/(mp)$个。根据定义，正数部分之和为$G_p/m$。因为$\omega_p\le1$，所以碰撞项可以以$\mathcal D_p(V_0)$为界。这就证明了[(30)](#grh-eq-short-jet-gain)。

令$r_p$为与$m\le p^{r_p}$、$o_p=\mathop{\mathrm{ord}}_{(\mathbf Z/q_0\mathbf Z)^\times}(-p)$的最小整数。首先考虑不满足所有四个条件的素数

<a id="grh-eq-short-mark-conditions"></a>

$$
p\text{ 惰性},\qquad p\not\equiv\pm1\bmod m,\qquad
  o_p\text{ 为奇数},\qquad o_p\le r_p.
\tag{31}
$$

在$p=d$处没有碰撞。确实是$d^2\equiv1\bmod q_0$，而$1$和$d$都不是$-1\bmod q_0$。在惰性素数处，碰撞需要$o_p\mid e$和$e$个奇数。因此，如果$p\not\equiv\pm1\bmod m$，第一个可能的碰撞有$e\ge r_p+1$，并且其几何尾部给出$m\mathcal D_p(\varnothing)\le2fa/p$。对于$p\equiv\pm1\bmod m$，可以从$e=1$求和得到$2mfa/p$。无论哪种情况$m\mathcal D_p(\varnothing)\le\lambda_p$。因此，方程[(30)](#grh-eq-short-jet-gain)和普通类总和在所有$L(1)$上给出最多$p^{2\lambda_p-G_p}$的规格。对于每个小的非分裂素数，即使[(31)](#grh-eq-short-mark-conditions)成立，将列乘以$p^{s_p}$（其中$s_p=\lceil2mfa/p\rceil$）后的相同参数，在$p^{s_p}L(1)$上给出最多$p^{\lambda_p-G_p}$的规范。

<a id="grh-heading-37"></a>

#### 其余惰性素数处的转移

假设[(31)](#grh-eq-short-mark-conditions)。令$\Lambda$包含来自$A$和$V_0=\{v:w_v\in\Lambda\}$遇到的每个共轭对的一个诱导素数。$E=K(\zeta_{N_1})$上的弗罗贝尼乌斯通过共轭作用于$K$，并通过$p$作用于合根。因此$[-p]$将每个$w_v$发送到$\bar w_v$。这两个素数是不同的：如果复共轭在该分解群中，那么它将是奇数弗罗贝尼乌斯次方，因为$p$在$K$中是惰性的。$-p$的相同奇次幂将是$1\bmod N_1$，这意味着$p\equiv-1\bmod m$，因为单位群模$m$是$2$群。$[-p]$与$A$相交的每个轨道都与$B$不相交，因为它的图像模$q_0$具有奇数阶。碰撞交换了两个半集，所以$\mathcal D_p(V_0)=0$。嵌入的共轭配对也在这些轨道上保留了$w_{j+1}(v)$。对于$w\in\Lambda$，输入$A_w=a\#\{v\in A:w_v=w\}$。

令$T_{w,i}$表示基本球面双陪集上的非归一化和，其中$i$对角项$p$位于$w$处，逆转置项位于$\bar w$处。在位置$w\in\Lambda$处，以及在跷跷板和中的任何受支持的基准上，那里的有限向量位于真空线中，因为$w,\bar w$处的平移是积分的。两个决定性特征都是无分支的。局部残差基数为$Q_w=p^{2h_w}$，其中$h_w\le f$。对于每条边，球面多项式为

$$
P_j(X)=\sum_{i=0}^{n_j}(-X)^iQ_w^{\binom i2}T_{w,i}.
$$

其动作通过第$j$次提升从$n_j$级到$n_{j+1}$级，输入$Q_w^{(t+1)/2}X$和额外因子

$$
\prod_{k'=0}^{t}(1-Q_w^{k'+n_j/2}\chi_j(p_w)X),
$$

其中$p_w$是均匀化器，$\chi_j$是常见的碱基变化字符。事实上，每个双陪集中的右陪集由残差空间的子空间索引。在阶为$d'$的矩阵中，完整性条件将它们限制在两侧维度为$n_j-d'$或$n_{j+1}-d'$的湮灭子空间。它们的系数之和为相应的$q$-二项式乘积。将等级$n_{j+1}-d'$的后一个乘积分解为其前$t+1$个因子以及移位后的等级$n_j-d'$的乘积给出了公式。 Weil 决定因素恰好是目标侧的$Q_w^{n_j/2}\chi_j(p_w)$和源侧的$Q_w^{n_{j+1}/2}\chi_j(p_w)$。因此，这两个计数比较相同的命名函数，这通过等方差证明了提升的同一性。源上的算子在此双线性恒等式中位于$w$处，因为它已在配对中移动。

选择初始$j+1$箭头链的最后一组变量为$-U$。在$X_i$上使用$-U p^{h_w(n_{j+1}-n_i)}$。利用这些变量，额外因素的乘积具有常数系数1和整系数$\iota$。事实上，通过轨道两半上的平衡重量，$\chi_i(p_w)$是一个$p$-adic 单位。乘以其倒数作为幂级数并取系数$U^{r_p}$。如果$C_{j+1}$是初始链，则所得关系为

$$
\sum_{i\le r_p}c_i T_{w,i}C_{j+1}
          =p^{\delta_p}C_{j+1}T_{w,r_p},
       \qquad \delta_p=r_pf(n_m+r_p),
       \qquad c_i\in\mathcal O_\iota .
$$

这里$T_{w,r_p}$在重新缩放之前的系数是$p^{h_w r_p(n_{j+1}-n_0)} Q_w^{\binom{r_p}{\,2\,}}$，它除以$p^{\delta_p}$。这解释了系数的完整性，并表明它们独立于支持的元组中的真空平移。

我们现在估计移动的内核。在$w$处选定的分量上，最后和中双陪集之一的元素具有围绕对角线的积分左因子和右因子，其中条目$p$位于大小最多为$r_p$的子集$I_w$上。在共轭分量中，相应的对角线条目是$p^{-1}$。在用于传输目标 Schur 矩阵的 Weyl 动作中，对角线出现指数

$$
u_{v,b}=\mathbf{1}_{\bar w_v\in\Lambda,\ b\in I_{\bar w_v}}
              -\mathbf{1}_{ w_v\in\Lambda,\ b\in I_{w_v}} .
$$

符号由嵌入$\iota\circ\bar v$以及将对角线从有限参数移动到核的值来确定。它的行列式权重贡献在对$v$求和后取消，因为替换$v\mapsto[-p]v$以相等的权重$e_{j+1}(v)$交换两个素数半部分。

在成对射流估计中，如果$b\notin I_{w_v}$，则将电荷 1 分配给高度为$v\in V_0$的列的行$b$，并分配给$v$和$\bar w_v\in\Lambda$处的所有行$b\in I_{\bar w_v}$。将零分配给其他行。附录[A](#grh-app-coupled-derivatives)中免除的每个高度对都有一个带电端，因为奇数弗罗贝尼乌斯指数交换了一半。从电荷中减去 Weyl 对角线指数$u_{v,b}$。每个高度的净成本为 1 - 在$v\in V_0$处一个方框，在这些位置的每个剩余列上至多$r_p$，而在另一半则为零。对于第二个边界，表的列中的行是不同的。因此，第$j$个移动的内核的规格最多为

$$
p^{\,\sum_{w\in\Lambda}A_w
            +r_p\sum_{v\in V_0}R_v-J_j(p,V_0)}.
$$

双陪集的积分因子保留了真空跨度，因此估计值适用于整个翻译的内核。

将$Y=\prod_{w\in\Lambda}p^{A_w}T_{w,r_p}$放在$C$上。运算符$p^{A_w}T_{w,r_p}$将$L(1)$纳入自身：在初始画面中，唯一可能的负对角线估值来自嵌入$v\in A$和$w_v=w$，每个成本最多$a$。该传输将源$p^{A_w}T_{w,r_p}$替换为带有系数$p^{A_w-\delta_p}c_i$的目标陪集之和。在那个素数处，核界中的因子$p^{A_w}$因此被$p^{\delta_p}$取代。在每个箭头处，这些目标操作与原始数据跨度上的两个级别操作进行交换。接下来是在选定位置使用球形度排列正确的陪集并通过与源操作进行交换。依次应用转移，修改后的$m$升降机链条就是$Y^m\phi$升降机的原始链条。我们仍然可以使用简单的类总和。

在每条边的局部指数之和中，

$$
|\Lambda|\delta_p+r_p\sum_{v\in V_0}R_v
     \le \frac{\lambda_p}{m}
                     +|A\cap V_0|\frac{a}{x_1}.
$$

事实上$w(v)=a/x_1$在相关轨道上。对于$p\le m$、$r_p(a/x_1+x^{60})\le a/(mp)$。对于$p>m$，$r_p=1=o_p$，那么每一个这样的$v$都属于$A$，减去$a/x_1$后只剩下$x^{60}\le a/(mp)$。在规模范围内，贡献$|\Lambda|\delta_p$至多为$fa/(mp)$。将[(30)](#grh-eq-short-jet-gain)与$\omega_p=1$和$\mathcal D_p(V_0)=0$相加，现在在$Y^mL(1)$上最多给出$p^{2\lambda_p-G_p}$的规格。

要指定原始列所需的基本除数，请选择类代表$g_c$积分上方的$p$。平凡稳定子将$L(1)$与$g_c$处的积分外尔坐标的乘积等同起来。固定$w\in\Lambda$，放$O_w=\mathcal O_{E_w}$，写$D_w=\mathop{\mathrm{diag}}(pI_{r_p},I_{k-r_p})$。其双陪集的右$\mathrm{GL}_k(O_w)$陪集由$\gamma D_w$表示，其中$\gamma$范围超过$\mathrm{GL}_k(O_w)/\mathcal P_w$并且

$$
\mathcal P_w=\mathrm{GL}_k(O_w)\cap
                    D_w \mathrm{GL}_k(O_w)D_w^{-1}.
$$

对于每个类$c$和陪集$\gamma$，取$g_c$中获得的点，将其$w$分量替换为$\gamma D_w$，将共轭分量替换为其反转置。将这一点表达为$\xi_e g_{c(e)}k_e$，用$e=(c,\gamma)$，有理数$\xi_e$，$k_e\in K_0^X$。然后

$$
(\xi_e)_w=\gamma D_w G_e
                 \quad\text{满足 }G_e\in\mathrm{GL}_k(O_w).
$$

对应关系$e\mapsto(c(e),G_e^{\mathsf t}\mathcal P_w)$是单射的。若两像重合，则$G_e G_{e'}^{-1}\in\mathcal P_w^{\mathsf t}$、$D_w G_e G_{e'}^{-1}D_w^{-1}$积分可逆。因此$\xi_e\xi_{e'}^{-1}$是$w$和$\bar w$之上的积分。根据显示的分解，这对由两个类代表进行的修改属于$K_0^X$。因此，两个类别是相同的，并且它们的平凡稳定器给出$\xi_e=\xi_{e'}$。由此可见，两个$\gamma$的模$\mathcal P_w$一致。通过计数，对应关系是双射的。

对于诱导$w$的顶部$v$，诱导$w$或$\bar w$的顶部形成循环序列$([-p]^{o_p})^u v$。其周期是 $m$ 的倍数。事实上，$-p$ 模 $N_1$ 的阶数是偶数。对于 $s'$ 和 $(-p)^{s'}\equiv1\bmod N_1$ 的偶数指数，$(-p)^{s'}-1$ 在 $2$ 的估值是 $v_2(p-1)+v_2(p+1)+v_2(s')-1$。前两项之和小于 $2\log_2 m$，而 $2^{22\log_2 m}$ 整除 $N_1$。因此 $m\mid s'$，除以 $o_p$ 保留了这种整除性。连续项产生共轭素数。对于 $w$ 处的连续嵌入，在诱导 $w$ 的一侧使用 $v$，在另一侧使用共轭嵌入。它们的还原按 $p^{o_p}$ -Frobenius 依次不同。残差字段大小为 $p^{\mathop{\mathrm{ord}}_{(\mathbf Z/N_1\mathbf Z)^\times}(-p)}$，因为 $p$ 在 $K(\zeta_{N_1})$ 上的分解群是由 $(\text{共轭},p)$ 生成的，并且其阶数是偶数。

在这些循环因子中，将$\rho_{\rm cyc}(G)$作为次数-$a$次对称幂矩阵的张量，将$G$放在一侧，在另一侧引入$w$和$G^{-\mathsf t}$，每个都读取刚刚指定的嵌入。对于这些对称幂中的单项式，令$d_{\rm mon}$为其第一侧最后$k-r_p$坐标和相反侧第一个$r_p$坐标的总次数。在$L(1)$上，由$e$贡献的算子$H_w=p^{A_w}T_{w,r_p}$的$c(e)$到$c$的区块是

<a id="grh-eq-short-marked-matrix"></a>

$$
U_e\otimes
 \left(\rho_{\rm cyc}(G_e^{-1})\,
          \mathop{\mathrm{diag}}(p^{d_{\rm mon}})\,
          \rho_{\rm cyc}(\gamma^{-1})\right)^{\mathsf t},
 \qquad U_e\in\mathrm{GL}(\mathcal O_\iota).
\tag{32}
$$

实际上，对单项式评估坐标的作用是对输入矩阵转置的单项多项式的对称幂作用的转置。前半部分的评估矩阵是$\gamma D_wG_e$的逆转置。多项式运算转置后，$p^a$用$pD_w^{-1}$代替$D_w^{-1}$。另一半的评估矩阵是$\gamma D_wG_e$，转置后得到$G_e^{\mathsf t}D_w\gamma^{\mathsf t}$。这正是公式中的两个对角线度数。在该对外部的每个嵌入处，有理矩阵都是积分可逆的，给出$U_e$。这将计算原始类代表的传输 Weyl 格上的有限矩阵。

<a id="grh-heading-38"></a>

#### 初等因子

设$\nu$为$w,\bar w$之上的顶部循环序列的长度，并代入$P=p^{o_p}$。因此

$$
\nu=\frac{\mathop{\mathrm{ord}}_{(\mathbf Z/N_1\mathbf Z)^\times}(-p)}{o_p},
 \qquad Q=P^\nu,\qquad l=\nu/2,\qquad r'=r_p.
$$

在这个证明中$Q$是$w$处的剩余基数。我们从$0$到$k-1$对坐标进行编号，用$\mathbf Z/\nu\mathbf Z$对字母进行编号，从引出$w$的一侧开始。以单项式为基础，在每个字母中写出$a$次多项式的$V$。让$\rho=\rho_{\rm cyc}$作用于这些多项式。在交替逆转置之前，为这些因子中的$O_w$的嵌入写下$\iota_s$。在评估环$\mathcal O_p=\mathcal O_{\mathbf C_p}$上进行计算，并为$L(1)$的标量外延写上$L_p$。对于等级-$d$格的积分自同态$T$

$$
\delta_s(T)=v_p\bigl(I_d([T\mid p^s I])\bigr),
$$

最大未成年人的最低估值。这等于$T L_p+p^s L_p$的行列式估值，并且在标量扩展下保持不变，因为有限多个次数位于原始环中。该图像的完整子格给出了 Cauchy--Binet 的上限。最小化列的选择实现了$L(1)$上的界限。对于满阶积分平方$B,D$，

$$
\delta_s(BTD)\le\delta_s(T)+v_p(\det B)+v_p(\det D).
$$

确实以史密斯形式写$D=U\mathop{\mathrm{diag}}(t_i)V$。右乘$U$使得理想的最大次数不变。在最小化$[TU\mid p^s I]$列的选择中，所选的$TU$列获得因子$t_i$，最多花费$v_p(\det D)$，而$V$保留图像。所选内容左乘$B$加上$v_p(\det B)$，并保留$p^s L_p$中的同余列。

局部嵌入$\iota_s$满足$\iota_{s+1}(z)\equiv\iota_s(z)^P\bmod p$。事实上，$O_w$是无分支的，并且它在最大无分支子环中的嵌入与模$p$一致，如残数弗罗贝尼乌斯所示。把$\omega$固定在$\omega^2=p$上，写上$v_\omega=2v_p$。

指数估计使用单项式的深度，如[(32)](#grh-eq-short-marked-matrix)中所示，以及检测近交错指数的第二个权重。对于两个坐标$b,b'$，用$u_s$表示偶数字母的变量$b'$，用$b$表示奇数字母的变量，用$\bar u_s$表示另一个变量。这些坐标在$i$处的多余部分是

<a id="grh-eq-short-smith-excess"></a>

$$
E_i(\alpha;b,b')=\frac1Q\sum_s
 \bigl(P^{1+[s-1-i]_\nu}\alpha_{u_s}
                  -P^{[s-i]_\nu}\alpha_{\bar u_s}\bigr).
\tag{33}
$$

这里$[\,\cdot\,]_\nu$是最少的非负残基。当配对为$r'-1,r'$时，写$E_i(\alpha)$。如果$I$是$\mathcal O_p$的理想，则设$W_y(I)$由多项式组成，在具有块$r'$、$k-r'$的块对角组的每一帧中，任意字母处超过$>y$处的系数属于$I$。在剩余域上相同的空间写上$W_y$，这些系数为零。在该字段上写下$V_d$，以便在每个$\mathrm{GL}_k(O_w)$帧中支持深度至少为$d$的多项式。

<a id="grh-heading-39"></a>

##### 不同框架中的最小项。

令$\lambda(z)$为变量的实数权重，$\lambda(u_s)-\lambda(\bar u_s)\in[2/5,8/5]$。假设$f_\alpha X^\alpha$是一个在$f$的所有平移中估值最小的项加上包含对$b,b'$的交换和平移的组的权重。然后每个$i$对应$E_i(\alpha;b,b')\le0$。该主张包括估价微不足道的残留物现场案例。

要看到这一点，请固定$i$，设置$x_s=\bar u_s$、$y_s=u_s$、$d_s=P^{[s-i]_\nu}$，然后将$e_i=Q$、$e_s=d_s$设置为$s\ne i$。当$s$和$i$奇偶校验相同时，设置$\tau=(\lambda(y_i)-\lambda(x_i))/Q$和$\epsilon_s=-1$，否则设置$+1$。在带有额外变量$T$的多项式中，使用替换

$$
\begin{array}{ll}
 x_i\mapsto X_iT^Q,\quad y_i\mapsto X_i,\\
 x_s\mapsto X_sT^{Qd_s}-\epsilon_s Y_s T^{d_s},\quad
 y_s\mapsto Y_s-\epsilon_s X_s &(s\ne i).
 \end{array}
$$

其他变量不变。用 $F(T)$ 表示通过将 $y_i$ 合并到 $x_i$ 中从 $\alpha$ 获得的单项式的系数。我们可以缩放 $f$ 以获得整系数。工作取模评估元素的理想值严格大于$v_\omega(f_\alpha)$。

首先给出$T$重量$-\tau$、$X_s$重量$\lambda(x_s)+Qd_s\tau$和$Y_s$重量$\lambda(y_s)$。未修正的替换项具有原始权重。每个更正都有严格更大的权重：对于$s\ne i$、$d_s\ge P\ge5$和$d_s/Q\le1/P$给出$\lambda(x_s)+Qd_s\tau>\lambda(y_s)$和$\lambda(y_s)-d_s\tau>\lambda(x_s)$。因此，$F$最多具有对理想模$D=Q\sum_s d_s\alpha_{x_s}$的度数。那里的$D$次系数是$f_\alpha$，因为合并后的单项式和指数$D$恢复了$i$处的两个原始指数。该系数非零。

对于$z\in O_w$，交换之后，在矩阵乘积中，参数$-z$在偶数$i$处和参数$z$在奇数$i$处的平移通过$x_s\mapsto y_s,\ y_s\mapsto x_s+\epsilon_s\iota_s(z)y_s$起作用。将此操作后显示的替换应用于$f$的逆翻译，并将$T$替换为$T+\iota_i(z)$。给出$T$的重量$+\tau$，$X_s$的重量$\lambda(x_s)$和$Y_s$的重量$\lambda(y_s)-e_s\tau$。合并后的变量在两个原始字母上仍然具有相同的权重$x_i,y_i$。在$i$处，$y_i$的像是$X_i((T+\iota_i(z))^Q-\iota_i(z))$，与$X_iT^Q\bmod p$全等。在$s\ne i$处，$y_s$的图像是

$$
X_s((T+\iota_i(z))^{Qd_s}-\iota_s(z))
 +\epsilon_s Y_s(\iota_s(z)-(T+\iota_i(z))^{d_s}).
$$

模$p$其两项有权重$\lambda(x_s)+Qd_s\tau$和$\lambda(y_s)$；自$\lambda(y_s)-\lambda(x_s)\le 8/5$和$d_s\tau\le8/(5P)$以来，错误带有额外的估价$2$并且具有至少$\lambda(y_s)$的权重加估价。根据同样的不等式，$x_s$的图像至少具有$\lambda(x_s)$的权重。现在，逆平移的最小假设迫使每个低于$\sum_s e_s\alpha_{y_s}$级的$F(T+\iota_i(z))$泰勒系数进入所选理想状态。$z$的$Q$不同剩余类别给出成对的互质单调线性因子，因为它们的差异是单位。它们的指定幂的乘积除以商环中的$F$。与$D$比较得出[(33)](#grh-eq-short-smith-excess)，过量最多为零。

<a id="grh-heading-40"></a>

##### 饱和度和深度。

对于具有最大理想$\mathfrak m$的评估环$R$上的矩阵$T\colon L\to L'$，让条形表示减少。对于非零标量$\tau$

$$
S_\tau(T)=\overline{\tau^{-1}T(L)\cap L'},\qquad
 F_\tau(T)=\overline{\{u\in L:Tu\in\tau\mathfrak m L'\}} .
$$

然后$\dim S_\tau(T)+\dim F_\tau(T)=\mathop{\mathrm{rank}}L$。在史密斯底下，非零对角线条目$t_i$和$v_p(t_i)\le v_p(\tau)$为$S_\tau$贡献一；每个其他源方向都对$F_\tau$贡献 1。同样的减少表明饱和度$T(L\otimes\operatorname{Frac}(R))\cap L'$是一个直接被加数。估价环上有限矩阵的史密斯基通过选择最小估价条目并清除其行和列而存在。

考虑一个堆栈$A$，其中块$D_\omega\rho(g_e)$从指示的源类到第$e$条边，其中$D_\omega=\mathop{\mathrm{diag}}(\omega^{d_{\rm mon}})$。假设$(c(e),g_e^{-1}\mathcal P_w)$遍历所有类和parahoric陪集。$g_e$左边与旁角相乘不会改变整个块的整除性。事实上，$D_\omega\rho(h)D_\omega^{-1}$对于$h\in\mathcal P_w$是积分可逆的：在变量级别，负深度差迫使条目可被$p=\omega^2$整除，对于奇数逆转置也是如此。因此，如果列上的堆栈可被标量整除，则每个类和每个帧中的$D_\omega\rho(g)$同样成立$g$。

用饱和度写$A=Q_1D_1$，$Q_1$左可逆，$D_1$方。按覆盖度$F_{\omega^d}(A)\subset\prod_{\rm classes} V_{d+1}$：每一帧中$\mathfrak m$最多有$d$个深度系数。框架$g=1$将所有枢轴估值$v_\omega(t_i)$限制为$M=\nu a$。自$v_\omega(t_i)\le\sum_{0\le d<M}\mathbf1_{v_\omega(t_i)>d}$以来，

$$
v_\omega(\det D_1)
    \le |\{\text{源端的类}\}|\sum_{0\le d<M}\dim V_d .
$$

对于每个整数$c\ge0$，原始因子$Q_1$在每个块中都有$W_{2c}((\omega^c))$中的图像。事实上，对于分数域列$F$来说，其图像中的任何向量都是$AF$。对于每个源组件，在其所有框架上获得评估加深度减去$E_i/2$的最小值，因为系数函数的有限集在紧群$\mathrm{GL}_k(O_w)$上是连续的。如果该分量为零，则没有任何内容可显示。区分根的两个变量的权重相差$[2/5,8/5]$中的一个数字，因为第一个变量的深度为 1，第二个变量的深度为 0。使用所有框架应用的最小项断言意味着最小的非正过量。但是根据$AF$的完整性和陪集覆盖范围，估值加上深度对于$F$来说总是非负的。因此最小值是非负的。这证明了多余的$>2c$可以被$\omega^c$整除，包括在莱维平移一个块之后，因为该平移与$D_\omega$交换。

<a id="grh-heading-41"></a>

##### 配对的积分近似。

设$c_0=(k+k^2)o_p\nu^2$、$c=2c_0+2$，并假设

$$
\nu a k(l+2)+a+k<P^l,\qquad y\ge6c+2 .
$$

存在一个积分对角矩阵$B_0$和$B_0 \rho(g^{\mathsf t})=\rho(g)^{\mathsf t}B_0$，以及一个整矩阵$Z$使得

<a id="grh-eq-short-smith-pairing"></a>

$$
ZV\subset W_y((\omega^c)),\qquad
 u^{\mathsf t}B_0 Z F\equiv p^{c_0}u^{\mathsf t} F\bmod\omega^c
       \quad(u\in W_{y-4c-2}((\omega^c))).
\tag{34}
$$

这里包含中的$V$表示$\mathcal O_p$上的单项格。$B_0$的对角线条目是$\prod_s p^{k o_p\nu}/\binom{a}{\alpha_s}$。它们和$B_1=p^{k o_p\nu^2}B_0^{-1}$的条目是不可分割的。对于$v$个变量的$D<Q$次多项式，根据阶乘估值的数字和公式，其$p$-估值最多为$v o_p\nu$。转置恒等式是具有对角线条目$\prod_s 1/\binom{a}{\alpha_s}$的单项式配对，如下通过对称化坐标配对的张量幂来实现。

给出$X_{j,bc}$行权重$\lambda_b$和列权重$\lambda_c$，以及$\lambda_b=(\mathbf1_{b=r'}-\mathbf1_{b=r'-1})/P^l$。对于所有行权重或那些$>y-2c-1$，我们在$X_j$次或更少的$D_*$次多项式上构造一个列维共轭不变函数，其中$D_*=\nu a k(l+2)P^l$。它消除了不相等的行和列权重，等于所选权重上$1$处的$p^{k^2o_p\nu}$次评估，并且是所选权重上支持的函数的列维共轭之和。

在$d_0$度中取$X_j^{\mathsf t}$块对角线部分的$d_0$倍张量幂。其系数矩阵位于列维元素的评估范围内。事实上，被所有可逆分块矩阵求值消灭的齐次多项式可以乘以分块行列式。它的次数是$\le D_*+k<Q$，因此有限场插值使其为零。吊装由中山整体给出跨度。块外系数为零。由列维平移所选输入权重的基本张量生成的格$N_0$是由该评估范围有限生成的，并且通过史密斯约简而自由。每个系数矩阵都保留它。将$X_j^\gamma$的系数矩阵乘以$p^{k^2o_p\nu}/\binom{d_0}{\gamma}$，并在$N_0$上求迹。标量通过多项式界限进行积分。协方差遵循纯幂$(\mathop{\mathrm{tr}}(AX_j))^{d_0}$，它给出$A$的块部分的缩放张量幂和特征零的跨度。对于不相等的权重，矩阵将一个权重空间映射到另一个权重空间，并且其平方为零。在选定的权重下，它的迹线是完整的迹线，因为它消除了互补的输入空间。这是$1$中的分级评估。在选定的基本张量的平移中表达$N_0$的基，将迹写为指示的共轭泛函之和。

使用独立泛型矩阵$X_j$在$V$上形成矩阵$\mathcal F$。在字母$s$中取下列矩阵的$a$次对称幂。其行$b$为产品所在行

$$
X_{s-h+1}^{[P^{h-1}]}\cdots X_{s-1}^{[P]}X_s,\qquad
     h=l+\mathbf1_{(b,s)\text{ 深}},
$$

在偶数一侧；在奇数一侧，它是该乘积的转置辅助词的相应行。括号表示逐项的权力。对字母求张量积。每个$X_j$的度数最多为$D_*$。对于列维元素$g$，将$\iota_j(g)^{-1}X_j\iota_j(g)$代入$\mathcal F$中，并将所得算子与$\rho(g)$共轭。结果$\mathcal F^g$是由相同的产品给出的，第$d$个因子现在在$s$处

$$
\iota_s(g)
  \bigl(\iota_{s-d}(g)^{-1}X_{s-d}\iota_{s-d}(g)\bigr)^{[P^d]}
 \iota_s(g)^{-1}.
$$

由于$g$是块对角线，因此共轭与两行长度交换；对于奇数字母，使用转置副词的共轭恒等式。每个新因子都与原来的因子模$p$一致。

对于矩阵变量的单项式$\gamma$，假设其两个权重除可能的$X_i$之外的所有$X_j$都一致。在$\mathcal F^g$行$\alpha$中，只要满足以下条件，其系数就能被$\omega^c$整除：

<a id="grh-eq-short-smith-gap"></a>

$$
\left|E_{i+l}(\alpha)-\operatorname{row}_i(\gamma)\right|
                         >2c+1.
\tag{35}
$$

为了计算，让$\eta$作为差值的符号并输入$A_d(b)=\eta\lambda_b P^d/(2Q)$。为$j=i$赋予$X_{j,bc}$权重$A_\nu(b)$，否则为$A_{[j-i]_\nu}(b)-A_{[j-i]_\nu}(c)$。输入$\alpha_{s,d}(b)=A_{d+[s-d-i]_\nu}(b)$和$u_0=(2P^l)^{-1}$。$b,c$、$d\le l$位因子每一项的权重加上估值至少为$\alpha_{s,d+1}(b)-\alpha_{s,d}(c)-u_0$。对于原始术语，这是通过取消循环索引来实现的，其中$s-d=i$处的差异以$|A_d(c)|\le u_0$为界。在误差模$p$下，每个变量权重的绝对值最大为$1/P^d$，次数为$P^d$，其系数至少有$2$的估值。因此权重和估值之和至少为$1$，从$|\alpha_{s,d+1}(b)|,|\alpha_{s,d}(c)|\le1/2$起就足够了。矩阵产品望远镜。从$\sum_b \alpha_{s,d}(b)=0$开始，奇数辅因子贡献了省略的行权重的负值，每个条目的误差最多为$k(l+2)u_0$。然后，使用两个长度$l$和$l+1$，对称幂的行权重至少为$\eta E_{i+l}(\alpha)/2-\nu a k(l+2)u_0$。$\gamma$的权重是$\eta\operatorname{row}_i(\gamma)/2$，因为其他行和列的权重抵消了。由于误差为$<1/2$，[(35)](#grh-eq-short-smith-gap)给出了期望的估值。

分别为具有所有和上面选定的大行权重的泛函编写 $\kappa_j^+$ 和 $\kappa_j^-$。将 $\bigotimes_j(\kappa_j^+-\kappa_j^-)$ 逐项应用到 $\mathcal F$ 并在右侧乘以 $B_1$ 以定义 $Z$。在任何 Levi 框架中，差异函数会消除大的行重量，因此 [(35)](#grh-eq-short-smith-gap) 对于 $i$ 在多余的字母 $>y$ 处给出了 [(34)](#grh-eq-short-smith-pairing) 的第一个断言。这里泛函的不变性允许在 $\mathcal F^g$ 上读取帧更改。带有所有加号的项简化为对恒等式的评估，并给出 $B_0 Z=p^{c_0}$ 乘以该项的恒等式。在任何其他项中，选择一个 $\kappa_i^-$ 并将其表示为其大行权重所支持的泛函共轭之和。利用其他字母的不变性将每个共轭移动到 $\mathcal F^g$。左侧 $B_0$ 的转置恒等式给出了 $u$ 的 Levi 翻译。高于超出的 $y-4c-2$ 的系数会消失模 $\omega^c$，低于该超出的 [(35)](#grh-eq-short-smith-gap) 适用于大行重量。这就证明了第二个断言。

<a id="grh-heading-42"></a>

##### 计算剩余空间。

输入$d_V=\binom{a+k-1}{k-1}^{\nu}$，假设$0<2r'\le k$、$3r'<l$、$0<\kappa\le1$、$y\ge1$、

<a id="grh-eq-short-smith-sizes"></a>

$$
\begin{gathered}
  2(\nu+2)k/y\le\kappa,\qquad
  (y+\nu(k+1))kP^{3r'}+k+2\le a/y,\\
  \nu a\left(P^{-2r'}+\frac{(r')^2}{kP}\right)\le z_* .
 \end{gathered}
\tag{36}
$$

我们声称

<a id="grh-eq-short-smith-count"></a>

$$
[\mathrm{GL}_k(O_w):\mathcal P_w]\dim W_y
          \le (1+\kappa)d_V,\qquad
 \sum_{0\le d<M}\dim V_d \le (1+z_*)d_V .
\tag{37}
$$

对于第一个，令$\mathcal L_w$为块对角群，$\mathcal B_w$为$O_w$的剩余域上的下三角子群的逆像。取$(\mathcal B_w\cap\mathcal L_w)\backslash\mathcal L_w$的代表。对于$Q$的任意幂$U$，对每个指数向量$0\le\delta_{b,s}<U$使用一种形式$f_\delta\in W_y$。形式

$$
\sum_\delta f_\delta(X^U)X^{\gamma(\delta)},\qquad
 \gamma_{b,s}(\delta)=\delta_{b,s}+
 U\mathbf1_{b=r'-1}\left(k-\left\lfloor
                    \frac{\sum_b\delta_{b,s}}U\right\rfloor\right).
$$

指数模$U$的不同留数表明总和决定族。其在字母中的程度在于$[U(a+k),U(a+k+1)]$。在所选代表中取最小项，偶数字母的权重为$b$，奇数字母的权重为$-b$。下三角平移不能减少该权重，即使在动作使用逆转置的奇数侧也是如此。最小项断言适用于任一块内的所有相邻对，在这些对上给出非正过量。在杰出对处，超出量最多为$U(y+\nu(k+1))$。事实上，替换$X\mapsto X^U$与留数表示可交换，其矩阵条目位于$\mathbf F_Q$中。翻译项是翻译后指数的$U$乘以$f_\delta$和最多$U(k+1)$个字母度数的指数之和。每个变量最多有一个超额权重。

令$\Sigma(D)$由非负实指数向量组成，每个字母中的和为$[D_s-1,D_s]$。让$\mathcal C(h)$将除$h$之外的所有相邻超出边界强加为零，在每个字母中的可区分对处。在所选帧中，$\mathcal C(y+\nu(k+1))\cap\Sigma(a+k+1)$中网格点处的系数图是由前面的最小项参数单射的。将得到的维数不等式除以$U^{k\nu}$，令$U$趋于无穷大。网格数除以$U^{k\nu}$趋向于体积，因为这个有界多面体的测度边界为零。这限制了$\dim W_y$该体积乘以所选帧的数量。

圆锥体$\mathcal C(0)$占板体积的一部分$1/\#\mathrm{Flags}_k(\mathbf F_Q)$。为了计算它，将$\beta_{b,s}=\epsilon_s(Pv_{b,s+1}-v_{b,s})$和$\epsilon_s=1$放在偶数步上，将$-1$放在奇数步上。[(33)](#grh-eq-short-smith-excess)中的总和望远镜至$(1-Q^{-1})(\beta_{u_i}-(v_{b,i}-v_{b',i}))$。因此，非负性和相邻过剩条件在偶数步长处给出$Pv_{b,s+1}\ge v_{b,s}\ge Pv_{b+1,s+1}$，在奇数步长处给出$v_{b,s}\ge Pv_{b,s+1}\ge v_{b+1,s}$。特别是字母是按降序排列的。按照该顺序，偶数步的比较$\mathbf1_{v_{b,s}<Pv_{b',s+1}}$（以及奇数步的反向比较）的决定因素是通过相邻减法离开墙壁的交错指示符。对所有字母进行排序会给出在循环中取消的迹象。

扩展行列式乘积允许在映射$v\mapsto\beta$中的每一步进行排列，用$v_{\sigma_s(b),s}$替换$v_{b,s}$。这些排列使字母总和不变。消除该图中的前$\nu-1$个字母给出绝对值的行列式$\lvert\det(QI-\prod_s\sigma_s)\rvert$。对扩展的乘积进行积分并除以订单的$(k!)^\nu$个选择，从而得出比率

$$
\frac{\operatorname{vol}(\mathcal C(0)\cap\Sigma(D))}
      {\operatorname{vol}(\Sigma(D))}
  =\frac{(Q-1)^k}{k!}
    \sum_{\sigma\in S_k}
           \frac{\operatorname{sgn}\sigma}{\lvert\det(QI-\sigma)\rvert}.
$$

右边仅取决于$Q,k$。加上一个正步长和乘数$Q$，圆锥体就是$\beta_b\ge Q\beta_{b+1}$。坐标$\beta_b\mapsto(1+Q+\cdots+Q^b)(\beta_b-Q\beta_{b+1})$和$\beta_k=0$的变化，将该圆锥映射到非负正交，保留总和，并具有行列式$\prod_{b=0}^{k-1}(1+\cdots+Q^b)$。这是完整的标志计数，证明了所断言的比率。

存在一个非负向量 $\sigma$，每个坐标最多为 $P^{3r'}$，其相邻超出项均为非正，且其可区分项最多为 $-1$。对于刚刚使用的结构，偶数字母取 $v_{b,s}=h_b$，奇数字母取 $v_{b,s}=Ph_b$，其中 $h_b=2P^{2(r'-1-b)}$ 表示 $b<r'$，否则为 $h_b=0$。生成的 $\sigma$ 对于偶数字母为 $(P^2-1)h_b$，对于奇数字母为 0。相同的伸缩公式给出了界限，因为 $h_b=P^2h_{b+1}$ 为 $b<r'-1$ 和 $h_{r'-1}=2$。将$(y+\nu(k+1))\sigma$放大的圆锥体平移为$\mathcal C(0)$。到[(36)](#grh-eq-short-smith-sizes)，翻译后的slab中的大写字母和最多为$a+a/y$。通过单纯体体积积分，该尺寸的每个宽一板的体积最多为 $(a+a/y)^{k-1}/(k-1)!$。$\mathcal P_w$ 和所选 Levi 框架的两个索引乘以完整的标志计数。自$\binom{a+k-1}{k-1}\ge a^{k-1}/(k-1)!$起，剩余体积比至多为$\exp(\nu(k-1)/y)\le1+\kappa$乘以[(36)](#grh-eq-short-smith-sizes)。这就证明了 [(37)](#grh-eq-short-smith-count) 的第一个不等式。

对于深度计数，将深度零的变量视为剩余域上的独立标量。给出索引$b<2r'$的每个深度变量的成本$P^{-1}$和索引$b\ge2r'$的每个深度变量的成本$P^{-2r'}$。将成本写为变量$v$处的$1/\kappa_v$。在上部非对角块中，使用矩阵$A$，其允许的条目为$(b,b+r')$和$(b,j)$，分别对应$0\le b<r'$、$2r'\le j<k$。读取$\mathbf F_Q$中的参数。$f\in V_d$的每个平移都是深层变量理想值的$d$次方。特别是，在通过$\rho((1+A)^{-1})$平移该理想而获得的所有点$z(A)$处，$f$消失为$d$。这些点在偶数字母的深度索引$j$处具有坐标$\sum_b\iota_s(A_{bj})X_{b,s}$，在奇数字母的深度索引$b$处具有坐标$-\sum_j\iota_s(A_{bj})X_{j,s}$。这是从$A^2=0$和奇数字母的逆转置得出的。

我们证明，在标量场中，每个 $z(A)_v^{\kappa_v}$ 都是成本 $z(A)$ 坐标中严格低于 1 的多项式，其系数与 $A$ 无关。固定嵌入 $i$。对于每个高列 $j\ge2r'$ 读取偶数字母 $i-\ell_b$ 中的 $j$ 坐标，其中选择 $\ell_b\in\{2b,2b+1\}$ 来提供偶校验。将这些读数提高到 $P^{\ell_b}$ 表示 $\iota_i(A_{bj})$ 以成本 $P^{\ell_b-2r'}<1$ 的线性组合。它们的标量矩阵是可逆的：对于 $a\ge b$，将 $X_{a,i-\ell_b}$ 专门化为 $1$，否则将其专门化为 $0$，使其成为具有单位对角线的三角形。这里 $2r'<\nu$ 确保字母不同。然后，在减去高列条目后，直接从偶数 $i$ 中的索引 $b+r'$ 处或奇数 $i$ 中的 $b$ 处的读取中恢复剩余的匹配条目 $\iota_i(A_{b,b+r'})$。这些读取的成本为 $P^{-1}$。这会恢复所有参数，因此点是不同的。现在，通过使用 $i=s+\log_P\kappa_v$ 恢复的参数，在坐标公式中采用 Frobenius 幂可以给出建议的低成本多项式。

有$Q^{r'(k-2r'+1)}=\prod_v\kappa_v$点。对于等式注释，每个字母中都有成本 $P^{-1}$ 的 $r'$ 深度变量，偶数字母中的成本 $k-2r'$ 的深度变量 $P^{-2r'}$。如果 $G_v$ 是刚刚构造的多项式，则输入 $B_v=X_v^{\kappa_v}-G_v$。对于 $d>0$，乘积 $X^\alpha \prod_v B_v^{\beta_v}$ 与 $\alpha_v<\kappa_v$ 、 $\sum_v\beta_v<d$ 跨越了 $d$ 以下的所有射流：用 $G_v+B_v$ 替换 $X_v^{\kappa_v}$，降低第一个被加数中的成本并累积第二个被加数中消失多项式的幂。带有 $\sum\beta_v\ge d$ 的项可以丢弃。替换以剩余单项式的成本下降而终止。根据中国剩余定理，射流的维数就是这些乘积的数量，因此它们的图像是独立的。所有单项式的成本都低于 $d$ 的多项式仅在这些产品中具有扩展，因为替代品永远不会增加成本。除非为零，否则在这些点上订购 $d$ 不会消失。对于 $d=0$，同样的结论成立，因为成本是非负的。

由此可见，对成本单项式的限制至少$d$在$V_d$上是内射的。$a$次单项式的每个变量的平均指数是$a/k$。在$d$中求和最多计算每个单项式加上其成本。通过上面两类深层变量的计数，平均成本最多为$\nu a(P^{-2r'}+(r')^2/(kP))$。这就证明了[(37)](#grh-eq-short-smith-count)的第二个不等式。

<a id="grh-heading-43"></a>

##### 将两个因式分解配对。

让$d_C=\dim C$。将$c(e)$中的块$D_\omega\rho(G_e^{-\mathsf t})$用作第一堆$A_1$，将$c$中的$D_\omega\rho(\gamma^{-1})$用作第二堆$A_2$。在每个堆栈中，其他张量因子保持不变。两个反向平行标签是$G_e^{\mathsf t}\mathcal P_w$和$\gamma\mathcal P_w$，因此两个堆栈都具有所需的覆盖范围。通过深度分解将$A_i=Q_i D_i$写成$R_i Q_i=1$。$B_0$和[(32)](#grh-eq-short-marked-matrix)的转置配对给出

$$
H_w(1\otimes B_0)=D_2^{\mathsf t}\mathcal B Q_1D_1,
    \qquad
    \mathcal B=Q_2^{\mathsf t}\mathop{\mathrm{diag}}_e(U_e\otimes B_0).
$$

放$\mathcal M=\mathop{\mathrm{diag}}_e(U_e^{-1}\otimes Z)R_2^{\mathsf t}$。由于$y-4c-2\ge2c$、[(34)](#grh-eq-short-smith-pairing)应用于$Q_2$的列，得到$\mathcal B\mathcal M\equiv p^{c_0}I\bmod\omega^c$。另外，如果$Q_1u-\mathcal M v=p^{c_0}\omega F$与$F$积分，则其减少是每个边缘和每个未触及的张量坐标处的$W_y$向量。事实上，左边的两个术语都在$W_y((\omega^c))$和$p^{c_0}\omega=\omega^{c-1}$中。

设置$\tau=p^{c_0}\omega$和$T=(1-Q_1R_1)\mathcal M\colon L_p\to\ker R_1$。如果$Tv\in\tau\ker R_1$，则在前面的断言中取$u=R_1\mathcal M v$，将$Tv/\tau$的约简放入边缘空间$W_y$中。$Q_1L_p$的还原也在这些空间之中，与$\ker R_1$互补。由[(37)](#grh-eq-short-smith-count)得出$\dim S_\tau(T)\le\kappa d_C$。提升$F_\tau(T)$的基础，并完成$L_p$的基础$(v_i)$。在这些第一个基向量上，

$$
\mathcal B Q_1 R_1\mathcal M v_i
         \equiv p^{c_0}v_i\pmod{\tau L_p}.
$$

使用这些列并在其余方向上使用$p^{s'}v_i$。提取各自的标量后，各列形成一个模$\mathfrak m$的基，因此$\delta_{s'}(\mathcal B Q_1)\le(c_0+\kappa s')d_C$。

在配对中将$D_1$放在右侧，将$D_2^{\mathsf t}$放在左侧，行列式理想不等式的成本最多为$v_p(\det D_1)+v_p(\det D_2)$。深度分解和[(37)](#grh-eq-short-smith-count)将增加的成本限制为$(1+z_*)d_C$，在每一端使用$v_p=v_\omega/2$。$1\otimes B_0$的预合成在$L_p$内有图像，因此相同的上限适用于没有此预合成的原始算子。从$c_0+1=c/2\le y$开始，我们已经证明了界限$(y+z_*+\kappa s')d_C$。

在[(32)](#grh-eq-short-marked-matrix)中取

$$
y=x^{40},\qquad \kappa=x^{-14},\qquad
 z_*=\frac{128A_w\log b}{mp}.
$$

循环长度$\nu$是偶数，可被$m$整除，最多为$f$，最多为$f=O_{q_0}(x^{12})$。还有$k\asymp x^5$、$o_p\le r'\le1+\log_2 m$、$a=xb+O(N_1)$。因此$6c+2=O_{q_0}(x^{34}\log x) <y$和$2(\nu+2)k/y\le\kappa$为大$x$。自$p<x_1$、$\log P^{3r'}=O((\log x)^2\log x_1)=o(\log b)$。这给出了[(36)](#grh-eq-short-smith-sizes)中的板不等式。度不等式$\nu a k(l+2)+a+k<P^l$由$\log b=o(m)$和$P\ge5$得出。不等式$2r'\le k$和$3r'<l$源自$r'=O(\log x)$。最后$A_w=\nu a/2$和$P^{-2r'}\le1/(mp)$，从$p^{r'}\ge m$和$r'\ge1$开始。而且$(r')^2/(kP)=o(1/(mp))$。这就证明了[(36)](#grh-eq-short-smith-sizes)中的最后一个不等式。特别是，对于每个整数$s'\ge0$，所需的重组为$H_wL(1)+p^{s'}L(1)$至多具有行列式估值

<a id="grh-eq-short-marked-smith"></a>

$$
\left(\frac{128 A_w\log b}{mp}+
                 \frac{s'}{x^{14}}+x^{40}\right)\dim C .
\tag{38}
$$

截断的决定性成本添加在产品下。事实上，$HL(1)+p^{s'}L(1)$模$HH'L(1)+p^{s'}L(1)$是$L(1)/(H'L(1)+p^{s'}L(1))$在$H$下的图像。添加两个包含物中的决定因素估值。对于

$$
M=Y^mL(1)+p^{s_p}L(1)
$$

决定成本最多为

$$
m\left(\frac{128\log b}{mp}\sum_w A_w
        +|\Lambda|\left(\frac{s_p}{x^{14}}+x^{40}\right)\right)\dim C
       \ \le\ 3\lambda_p\dim C .
$$

最后一个不等式用$\sum_w A_w\le fa$、$|\Lambda|\le f$、$f=O_{q_0}(x^{12})$、$m^2\le4x$、$a/(mp)\ge x^{60}$。前面的两个内核边界最多给出$M$上的$p^{2\lambda_p-G_p}$个规范。特别是所声称的重组和规格比较涉及在扭曲之前固定的单个模块及其有限数据。

<a id="grh-lem-short-finite-comparison"></a>

**引理 8.4**. 对于每个$p,\iota$和整数$\beta<G_p-c_p+1$，都有一个子模块$M\subset C_\iota^{\rm int}$，其决定成本最多为$c_p\dim C$，这样对于每个允许的扭曲$\vartheta$和$p\nmid q$以及所有$z\in M\cap C_N$，对于每个$s\in\mathsf G$，形式$p^{-\beta}\Theta_\vartheta Q_s z$位于$\mathcal L_{\vartheta,\iota}$中。

*证明。* 在$N$处使用引理[8.3](#grh-lem-short-n-index)和[(29)](#grh-eq-short-n-gauge)。在$N$之外，小非分裂素数取$L(1)$，成本为零，规格最多为一。在小的非分裂素数处，使用刚刚构建的适当模块。它的规格最多是$p^{2\lambda_p-G_p}$，因为$\lambda_p\ge1$对于大$x$和$\beta<G_p-3\lambda_p+1$来说就足够了。自$mfb\ge1$起于$N$、$\beta<-4mfb+1\le-3mfb$。在其他素数$\beta\le0$如果$G_p=c_p=0$。这些界限适用于跷跷板恒等式的常见比例缩放庞加莱图。

$|\mathsf G|e_0s$的完整性及其在接收Weyl格上的等变性在[8.2](#grh-sec-short-projection)节中用[(16)](#grh-eq-lift-equivariance)证明了。应用此投影和平移可以保留每个允许扭曲的积分界限，具有相同的$M$。 ◻

<a id="grh-sec-short-conjugate-size"></a>

### 8.5 提升的共轭大小

对于箭头$X_j\to X_{j+1}$，Schur 矩阵是通过将其在零处的多项式微分算子应用于尺度$\bar\pi_g c_{\rm jet}$处的泰勒级数来获得的。这里$c_{\rm jet}$是附录[A.4](#grh-sec-theta-period)的周期归一化。该图使用高度最多为$n_j$的柱。源上的全高列通过行列式起作用，两个权重的行列式幂给出了内核中的字符。在实数位，目标指数和源指数分别为$n_j/2-w_{j+1}(v)$和$n_{j+1}/2-w_{j+1}(v)+a_{v,n_j}$。后者是$n_{j-1}/2-w_j(v)$换$j\ge1$。这里$a_{v,n_j}=h-(t+1)$代表$j\ge1$，公式第一步用$e_0=0$解释。这是全高柱的决定性贡献。输入和输出使用相同的 Weyl 形式。

在$v$处写下$d_{j,v,i}$作为该图中第$i$行的长度，从零开始计数。如果$Z_v$有平方奇异值$\rho_{v,0}\ge\rho_{v,1}\ge\cdots$，那么

$$
\|S_\kappa(Z)\|^2\le
       \prod_{v,i}\rho_{v,i}^{d_{j,v,i}}
$$

在这些韦伊规范中。事实上，在奇异值分解中取基的两个幺正变化。在对角矩阵上，平方算子的特征值是由表格索引的条目的乘积。每列高度$h'$使用$h'$个不同的条目，其乘积以$h'$个最大条目的乘积为界。将这些列边界相乘即可得出所要求的行指数，包括全高度处的行列式贡献。

将 $\sigma$ 应用于多项式喷射后，附录 [A.6](#grh-sec-arch-theta-conjugates) 中导数和共轭的高斯公式将其矩阵系数给出为具有相同归一化高斯和多项式尺度平方 $g/\Omega$ 的积分。因数 $g$ 是 $|\sigma\bar\pi_g|^2$，来自 $\pi_g\bar\pi_g=g$。明确地，对于 Schur 矩阵系数多项式 $P$，积分是 $P(c'\overline z)e^{-\|z\|^2/2}F'(z)\,dz/\pi^{H_j}$ 在 $\mathbf C^{H_j}$ 上的积分，其中 $H_j=fn_jn_{j+1}$ 和 $|c'|^2=g/\Omega$。其有限基准$F'$满足[(114)](#grh-eq-conjugate-vacuum-bound)。高斯公式通过对福克积分中的再现指数求微分而得出。在应用公式之前，所有多项式系数（包括两个配对向量的多项式系数）都已共轭。不固定 $K$ 的共轭通过与复共轭组合具有相同的范数界，因为所有 Weyl 格拉姆 矩阵都是实数。有限行列式在每个共轭中具有绝对值一。在一次幂之后，它们的值是有理一范数的共轭值的乘积，通过范一字符的类群论证。

供$L_0=a+1$使用

$$
t^d\le d!\left(\frac g\Omega\right)^d
       \exp\!\left(\frac d{L_0}
                   +\frac{\Omega t}{g}e^{-1/L_0}\right).
$$

接下来保留指数级数中的第$d$项。将其应用于$c'Z$的每个平方奇异值，以及$d=d_{j,v,i}$。它们的总和是$(g/\Omega)\|z\|^2$。求平方根并积分得到指数$(1-e^{-1/L_0})/2$的高斯，其在该归一化中的积分最多为$(2L_0+2)^{H_j}$。因此，每个射流的平方范数的对数的边界为

$$
\sum_{v,i}J(d_{j,v,i})+
 2H_j\log(2L_0+2)+2C_d(N_1n_jn_{j+1}+1)^2
      +\sum_{v,i}d_{j,v,i}/L_0 .
$$

最后三项箭头上的总和是$O_{q_0,d}(x^{60})$。这是从$n_m=O(x^{11/2})$、$\log(a+1)=O(\log b+\log x)$、$N_1=O_{q_0}(x^{11}\log x)$、$f=O_{q_0}(x^{12})$和$d_{j,v,i}\le 2a$得出大$x$。

要阅读主要术语，第[5](#grh-sec-hermitian-spaces)节中的列数给出

$$
d_{j,v,i}\le
 \begin{cases}
 a_{v,1}+2b+h_2^2,& i=0,\\
 w_0(v)+h_2^2,&0<i<k,\\
 h_2^2,&i\ge k.
 \end{cases}
$$

事实上，高度$k$的贡献最多为$w_0(v)+h$，其他高柱的贡献最多为$n_m h$，与$h$的总和为$<h_2^2$。又$w_1(v)\le 2b$作大$x$。由于$g>\Omega$对于大$x$来说，将整数输入增加$J$至$c$，在指定范围内最多花费$c(\log(2a+1)+\log(g/\Omega))$。所有箭头的额外高度成本总计为$O_{q_0,d}(mfb\log b)$。因此，总阶乘部分和水平调整的界限为

$$
m\sum_{v\in A}J(a)+mk\sum_v J(w_0(v))-|A|a\log N
                         +O_{q_0,d}(mfb\log b).
$$

使用[(27)](#grh-eq-short-branch-norm)和$q_v\ge a_{v,1}-2b$进行电平调整。事实上，绝对分支因子的平方是$N^{-\sum_v q_v}$。自$m=O(\sqrt{x})$和$a\ge xb$以来，所有附加项$mfb\log b$都是$o(\mathcal B)$。

做课堂总结时，中间阶段的选择最多为$\exp(mx^{50})$个。第[7](#grh-sec-seesaw)节的每个共轭中平凡扭曲的系数和至多为$\exp(x^{60})$。因此，将估计应用于引理[8.1](#grh-lem-small-columns)的整列并使用有界类和和投影因子，我们得到

<a id="grh-eq-short-unscaled"></a>

$$
\|(\Theta_1Q_s z)^\sigma\|^2
   \le \exp\!\left(H_N+2\sum_pG_p\log p+2\mathcal B+x^{99}\right).
\tag{39}
$$

在这个不等式中，对$2\mathcal B$的两个贡献是输入范数和累积权重误差。主阶乘项与$H_N+2\sum_pG_p\log p$之间的恒等式直接来自$G_p$的定义。

<a id="grh-heading-45"></a>

### 8.6 共同的短族

我们将引理[8.1](#grh-lem-small-columns)和引理[8.4](#grh-lem-short-finite-comparison)的积分跨集$S$上的共轭长度界[(39)](#grh-eq-short-unscaled)结合起来。后者适用于每个$\ell,\iota$到每个整数$\beta<G_\ell-c_\ell+1$。它提供了最多$c_\ell\dim C$的决定性成本子模块，其分支柱乘以$\ell^{-\beta}$后具有积分提升，均匀地在$\ell$处允许的扭曲。

有理标量在选择族之前是固定的：

$$
u=\prod_p p^{\lfloor c_p-G_p\rfloor},\qquad P_s=uQ_s .
$$

由[(39)](#grh-eq-short-unscaled)和引理[8.2](#grh-lem-sum-local-loss)，$(\Theta_1P_s z)^\sigma$的长度平方最多为$\exp(H_N+4\mathcal B+x^{99})$。对于大的$x$，第[4](#grh-sec-parameter-choice)节中的$H_N$的边界使得最多$\exp(H-m\mathcal R+\mathcal B_{\mathrm{cov}})$。

对于从集合$P_s S$、$s\in T$和$T\subset\mathsf G$中选择的有限元组，输入$e_\ell=|T|(\dim C)c_\ell\log\ell$。在$\ell$处使用$\beta=-\lfloor c_\ell-G_\ell\rfloor$。商$u/\ell^{-\beta}$是$\ell$进数单位。按翻译$s$对元组进行分组，为每个条目选择$S$中的一个原像。要查看任意长度的群$h'$的成本，令$B'$为$M$中包含的完整格的基础矩阵，其中$v_\ell(\det B')\le(\dim C)c_\ell$。为由$[B'\mid F]$的列生成的模块取一个基础矩阵$S'$，其中$F$列出了该组中的原像。估价环上的有限自由模块的有限生成子模块通过史密斯约简是自由的。上块行

$$
\begin{pmatrix} (S')^{-1}B' & (S')^{-1}F\\0 & I_{h'}\end{pmatrix}
$$

是主观的。使用其目标的基础的提升，然后是其内核的基础，给出了单模列变化。得到的右下块$U'$满足

$$
v_\ell(\det U')=v_\ell(\det B')-v_\ell(\det S')\le v_\ell(\det B'),
$$

$FU'$取$B'$生成的格中的值。新列也按线性排列在$C_N$中。原始元组的块对角重组最多具有估价决定因素$|T|(\dim C)c_\ell$，并且其提升条目是积分的。这就用$e_\ell$证明了[(5)](#grh-eq-index)。特别是，边界$e_\ell$对于$\ell$处的所有嵌入和扭曲都是通用的。由引理[8.2](#grh-lem-sum-local-loss)，$\sum_{\ell\in U}e_\ell\le|T|(\dim C)\mathcal B$对于素数的任何有限集$U$。

最后，[6](#grh-sec-spanning)节中的排名估计使用相同的$Q_s$的图像，因为它们的共同非零乘数保留了图像。选择集合$T$和$|T|\dim C\le5D\log(1+b^2)$，并从$P_sS$和$n\ge(1-4/b^2)D$的并集中选择$\sum_{s\in T}\mathop{\mathrm{im}}P_s$的基$y_1,\ldots,y_n$。指数估计给出[(8)](#grh-eq-short-index)。 Hadamard 与平方长度界限的不等式为同一元组上的每个$\sigma$给出[(9)](#grh-eq-short-vol)。这就证明了命题[3.2](#grh-prop-short)。

<a id="grh-page-fit-twists"></a>

<a id="grh-sec-fit-twists"></a>

## 9 下界比较中的同步扭曲

保留[2](#grh-sec-data)部分的场、阿基米德参数、两个标记的分裂素数和主同余层投影仪$e_0$。在$g_0,g_1$上方的所选位置写上$\mathcal M$，并设置$t=5r$。对于$1\le j\le m$，使用$r$级的对角厄米空间，带符号$+, \ldots,+,-,\ldots,-$，带$k+j-1$正号，以及[5](#grh-sec-hermitian-spaces)段的行参数。写下$\mathcal W_j$，因为其在主同余层的良好形式$g$。因此$\mathcal W_m$是$I_r$上的好空间。余体积对比中的$W$空间是$Y_0$上原本好的空间。

第$j$个辅助对具有这个等级$r$源和确定的接收器$I_{r+t}$。对于权重为零的字符$\xi$，其特征为$\mu_j^0\xi$，其中$\mu_j^0=\mu^\flat(\upsilon_1^{-h}\chi_g)^j$。接收器电平以$\mathcal M$为模固定前$r$列，并以$\xi$的选定位置为模保留互补的$t$平面。其后一级的特征是第一块行列式上$\xi$的逆留数特征。在$\mathcal M$处，有限群通过将第一个块平移乘以其行列式$\omega_w^j$来起作用。如果$\varsigma_i(v)$是行参数，从零开始编号，则正列使用$\varsigma$的相邻差值，下端点在$\lfloor t/2\rfloor-w_j(v)$处被剪裁。负列以相反的顺序使用相邻差异，并在$-w_j(v)-\lfloor t/2\rfloor$处剪裁上端点。两次计数都减一并取正数部分。混合重量读取互补高度处的负列并具有行列式指数$-\sum_{a=1}^{r+t-1}k^-_a(v)$。在伴随助词θ 提升下为$\mathcal W_j$的图像写下$Z_{j,\xi}$。其测试的幂等性是作用于接收者的$e_0$。

一对 $P=(\nu,z)$ 由 $1\le z\le t$ 和一个重量为 $-c(v)$ 的角色组成，$z\le c(v)\le4b$ 和 $\mathcal M$ 上支持的驯服部分组成。如果它的驯服部分在 $\mathcal M$ 的每个地方都是不平凡的，则称其为分支。$j$ 的排名一测试对每个 $v$ 使用 $m<z\le r$ 、残基字符 $\omega^j$ 和 $w_j(v)+r-t\le c(v)\le w_j(v)$ 的对。对于这样的一对，接收器是 $I_{2z}$，具有单行权重 $c(v)-z$。将 $I_1$ 上的常量形式的类和 theta 提升写为 $\Xi_{P,\xi}$，具有相同的辅助级别规则和字符 $\nu\xi$。$\mathbf C\Xi_{P,\xi}$ 线是截断，在 $\mathcal M$ 的每个地方幂等标记为 $X-1$。通过将其生成器乘以 $\kappa_0^{2z}(\bar\pi_g c_{\rm jet})^{\sum_v(c(v)-z)}$，这条线不会改变。

对于任一切割$Z$，令$e$为其指示的幂等性，$r_{\rm in}$为源等级。假设$y'$满足$Z$的分割测试，如果

<a id="grh-eq-fit-split-test"></a>

$$
y'\perp\mathop{\mathrm{im}}e\cap Z^\perp\cap\ker H_w(s_w)
\tag{40}
$$

在标记和扭曲位置及其共轭之外的每个分割位置$w$。这里 $H_w$ 是倒数接收器 Hecke 多项式，$s_w=(a_w(\#\mathbf F_w)^{t_{\rm in}-1})^{-1}$，其中 $t_{\rm in}$ 是秩差，$a_w$ 是源归一化字符的 Frobenius 值。在那个正常化过程中

$$
a_w=(\#\mathbf F_w)^{r_{\rm in}/2}\,
    \upsilon(\varpi_w)^{-r_{\rm in}}\,
    \upsilon_1^{r_-}(\varpi_w/\bar\varpi_w),
$$

其中$\varpi_w$是局部均匀器的有限伊代尔，$r_-$是负源符号的数量。排名$(r_{\rm in},t_{\rm in})$分别是$(r,t)$和$(1,2z-1)$。投影和配对使用接收器类和度量。

对于分支对和$s\in\{1,-1\}$，将

$$
\mathcal R_{P}(\xi,s)=
 \frac{|L^{\mathcal M\cup Q}(z,(\nu\xi^s)^{-1})|}
      {|L^{\mathcal M}(z,\nu^{-1})|}.
$$

上标指定反分圆赫克$L$函数中省略的因子，使用所选的一半。集合$Q$是$\xi$选择的支撑。

<a id="grh-sec-fit-galois"></a>

### 9.1 截断对应的伽罗瓦表示

修正系数位置$(\ell,\iota)$。按$v_\ell(\ell)=1$归一化估值。长度$\operatorname{len}_\ell$是有限系数环$O$上的长度除以其分枝指数。放$M=\lfloor rB_\ell\rfloor+1$。

这些行按$(j,p)$索引，$1\le j\le m$和$p$在$\mathcal W_m$上有一个赫克本征系统，并在每个$j$处进行一级测试。这是一个有限集。对于一阶测试，权重范围在有限集合上，并且给定权重的两个特征因固定驯服级别的有限范一伊代尔类商的字符而异。这也证明了价值估计中使用的分支对的有限性。定理[F.1](#grh-thm-actual-galois-rows)在规定的权重和水平下建立了以下伽罗瓦条件。

1.  每行$R_i$是等级$n_i=r_{\rm in}$的$G_E=\mathop{\mathrm{Gal}}(\overline E/E)$的连续$\ell$-adic表示。排名$n_i$和排名差$t_i=t_{\rm in}$都是奇数，有$n_i\le r$和$t_i\le5r$。其迹满足$\mathop{\mathrm{tr}}R_i(\gamma^c)=\epsilon(\gamma)^{1-t_i} \mathop{\mathrm{tr}}R_i(\gamma^{-1})$，其中$\epsilon$是分圆的。在$\ell g$之外它是无分支的。在$v\mid\ell$处，它可能是结晶的，并且在$v\nmid g$处跳跃，并且是结晶的。在选定的标记位置，其归一化标签是按残差字符缩放的有限标签$\omega_w^{-j}$。缩放前的一级标签是$X-1$。在等级$r$中，每个标记的有理素数上方都有一个原始标签。缩放标签在两个排名中都排除了$1$。我们在该场所的每个延伸处都使用该标签。对于惯性元素的温和指数$d$，应用根为$\iota(T_w(x)^d)$的多项式作为归一化标签的根$x$，具有重数。这里$T_w$是忠实的残差特征，兼容地扩展到$(Nw)^{n_i!}$阶的残差域。在度数$n_i!$的无分支延伸上，取$u^{(Nw)^{n_i!}-1}=\varpi_w$。指数是$T_w(\overline{\gamma u/u})$相对于$\exp(2\pi i/((Nw)^{n_i!}-1))$的指数。 Off$\ell$该行具有有限惯性图像并且多项式消除了矩阵。以上$\ell$它消除了每个系数嵌入的潜在结晶周期上相应的惯性算子，从而导致了延长。在共轭处使用相同的多项式进行逆共轭。

    在对应于复嵌入$\sigma$的系数嵌入中，让$J_i(\sigma)$是$R_i$的跳跃的多重集。在所选的 CM 类型上写下$s_\sigma=1$，在其共轭上写下$s_\sigma=-1$。每$u\in J_i(\sigma)$满足

    $$
    \tfrac12h_2\le |u|\le h_2^2
     \quad\text{或}\quad |s_\sigma u+w_j(\sigma)|\le t=5r.
    $$

    这里的$w_j(\sigma)$是在$\sigma$的地方读的。每次嵌入时$|u|\le2h_2^2$次$k$次的次数最多为$n_i m$次。$\sigma$处及其共轭处的负跳跃次数最多为$n_i$。

2.  For each fixed allowed tuple of labels $c_0$, take the space of smooth receiver forms with the old level conditions and the $c_0$-projection.在远离添加位置的地方施加原始紧致水平，在添加位置施加辅助主同余水平。每个有限辅助集都使用相同的标签和平滑形式的环境空间。在原始层面它包含$\mathcal P_{c_0}$的图像。群阶除以$M_g$，所以$M_g\mathcal P_{c_0}$可以通过中心投影仪的特征公式积分。它的系数是有限字符值的整数和，每个有限表示的次数都是整数。翻译中的决定性字符具有单位值。

    在这些空间中，对每个接收特征系统$x$使用归一化列$U_x$。它是连续的，其图像代数上具有非简并迹配对，并且具有相同的具有秩差的共轭迹定律$t_{\rm in}$。对于固定本征系统$i$和特征$\xi$的提升，其迹为

    <a id="grh-eq-fit-row-string"></a>

    $$
    \mathop{\mathrm{tr}}U_x(\gamma)=\psi(\gamma)\mathop{\mathrm{tr}}R_i(\gamma)
                       +\sum_{b=0}^{t_{\rm in}-1}\epsilon(\gamma)^{-b},
     \qquad \psi=\text{the \(\ell\)-adic avatar of \(\xi^{-1}\)} .
    \tag{41}
    $$

    每个$\xi$都是相同的$R_i$。每个$j$处的良好源本征系统出现在$\mathcal W_m$处，并且提升将有限标签投影仪交织在一起。这些事实指定了一组跨越$Z$的行。

    在添加任何辅助位置之前，柱的跳跃由接收器重量固定。对于参加举重的排，他们是与 $0,\ldots,t_{\rm in}-1$ 一起跳跃。这些列在 $\ell g$ 、扭曲位置和添加的分割位置上未分支，在每种情况下都允许共轭位置。它们在 $v\mid\ell$ 到 $g$ 时呈结晶状。在 $v\mid\ell$ 的显着盛期，它们可能是结晶的。在嵌入标记消灭子的每个系数的周期上，使用与 $t_{\rm in}$ 根 $1$ 相邻的缩放标签。在 $\ell$ 附近的标记位置，列具有有限惯性图像，并且这些多项式消除了矩阵。有限惯性使得每个这样的矩阵都是半简单的，因此即使具有重复的标签根，根集也决定了零化子。在扭转位置，惯性作用在 $\gamma$ 至 $(X-\psi(\gamma))(X-1)$ 处被消除。标记处的歼灭子及其共轭子分别对应惯性元及其共轭逆元，如附录[D](#grh-app-crystalline-defect)。

3.  对于分离球面位置$w$和$\ell$，将$x$的单次球面赫克多项式写成$P_{w,x}$，输入$N_x=r_{\rm in}+t_{\rm in}$，然后设置

    $$
    Q_{w,x}(X)=a_w^{-N_x} P_{w,x}(a_w X).
    $$

    令$\phi_w$表示几何弗罗贝尼乌斯。多项式$\iota(Q_{w,x})$消去$U_x(\phi_w)$。归一化头像在$\phi_w$取值$\iota(a_w)^{-1}$。此外，对于每个$\eta>0$，$\det(X-U_x(\phi_w))-\iota(Q_{w,x})$的系数在一组素数范数分裂Frobenii上最多具有$\eta$个范数。可以对下面使用的每个开放弗罗贝尼乌斯条件下的任何有限系统集合进行这种比较。这是用于从赫克特征值传递到$G_E$特征系数的近似值。在添加的分裂位处，采取$\phi,\tau$提升均匀器的局部 Artin 图像和用于有限超幻特征的单元生成器。在正火扭曲前的表示上使用以下条件。在直线斜视情况下，令$\zeta$为第一个对角线生成器上的字符的$\iota$-图像，并假设$\zeta^{N_x!}\ne1$。驯服的矩阵被$(X-1)(X-\zeta)$杀死并与弗罗贝尼乌斯矩阵交换。对于该特征空间中的每个非零向量，向量上都有一个指数函数非零，在均匀化器处具有指数值$\theta_0,\ldots,\theta_{N_x-1}$。在这种类型上，函数将行赫克运算符与$\theta_0$交织在一起。对于每个整数$d$，$\phi\tau^d$的矩阵被具有根$\iota(\theta_0)\zeta^d$和$\iota(\theta_i)$、$1\le i<N_x$的多项式杀死。在完整残基组的行列式类型上，驯服矩阵是由生成器上的该特征给出的标量。这些条件涉及附录[E](#grh-app-first-order-return)中使用的有限类型。

<a id="grh-prop-fit-twists"></a>

**命题 9.1** (一系列规则曲折的同时发生). 假设上述伽罗瓦个假设成立。对于每个$(\ell,\iota)$，都有一个权重为零的有限阶驯服反分圆字符$\vartheta_\iota$。它的支持$Q_\iota$由素范数除$\ell gN$组成，与其共轭不相交，并且是每个$\vartheta_\iota^j$、$1\le j\le m$的支持。估计[(57)](#grh-eq-tested-det)保持在$Z_{j,\vartheta_\iota^j}$，并且每个第一名都在$j$处晋级。同样的选择满足

$$
\big|\iota(\mathcal R_P(\vartheta_\iota^j,s)^{-1})\big|_\ell
       \le \exp(9c_\ell\log\ell)
$$

对于每个分支的$P$和$s=\pm1$。对于每个有理素数的有限集$T$，

$$
\sum_{\ell\in T}B_\ell\log\ell\le B_0,\qquad
 9\sum_{\ell\in T}c_\ell\log\ell\le x^{999},
 \qquad B_0=\frac{\mathcal B}{mk}.
$$

行选择首先给出以下长度估计。这里的晶体关系是有理类在$H^1_f$中的积分余环上的有限支持线性关系。

<a id="grh-lem-fit-strict-selmer"></a>

**引理 9.2** (严格的塞尔默条件的扭曲). 在第一个伽罗瓦假设下，可以取单个$\vartheta=\vartheta_\iota$，具有命题[9.1](#grh-prop-fit-twists)的支持属性。对于每个$1\le j\le m$，将$\psi_j$等于$\vartheta^{-j}$的头像。对于$v\mid\ell$的分解群来说这是微不足道的。用于在$v\in Q_\iota$、$\sum_{v\in Q_\iota}v_\ell(\psi_j(\tau_v)-1)\le c_\ell$处选择驯服发电机$\tau_v$。

对于每个 $i,j$，都有一个循环平凡的 $\gamma_i\in G_E$ 和一个标量 $s_i\in\overline{\mathbf Q}_\ell$。在每个足够大的有限系数环 $O$ 上，$R_i$ 中都有一个格 $T_i$， $\psi_j R_i(\gamma_i)$ 作用于 $s_i$，其中 $s_i-1\in O^\times$。将$T_i/\ell^M T_i$上未分枝的$\ell g Q_\iota\overline{Q_\iota}$上的余环写为$Z^1_{\rm strict}$，在$v\mid\ell$处服从晶体关系，并在$\gamma_i$处消失。然后

<a id="grh-eq-fit-strict-selmer"></a>

$$
\operatorname{len}_\ell Z^1_{\rm strict}
       \le (10f n_i+1)c_\ell .
\tag{42}
$$

同样的特化给出了命题[9.1](#grh-prop-fit-twists)的值界。

<a id="grh-sec-fit-pencils"></a>

### 9.2 局部条件与辅助素数

输入$S=\{v:v\mid\ell g\}$和$S_0=\{v:v\mid\ell gN\}$。辅助集由素范位$P$和$P,\bar P\notin S_0$组成，每个共轭对中仅选择一个成员。选择标记的$w\nmid\ell$和驯惯性发生器$z$而不是$w$。对于伽罗瓦元素$g$，写$g^{-c}=(cgc^{-1})^{-1}$，在$E$上与$c$复共轭。

对于等级$n_i$的行，我们在足够大的$O$上使用整矩阵格$\rho_i$，在$g$和$\ell$上使用标量惯性元素$\gamma_i$，以及长度余量$\beta_i$。该格跨越整个矩阵代数，在$S$之外是无分支的，并且其约简模$\ell^M$具有有限图像。其剩余域个元素多于$4n_i+2$个。元素$\gamma_i$在分圆上是微不足道的。$\gamma_i$和$\gamma_i^{-c}$均以一个标量$s_i$起作用，以$s_i-1$和$s_i+1$为单位。令$L_i$为$\ell$上晶体上循环定义的线性关系。共边界满足$L_i$。 For $a\mid\ell^M$, let $C_{i,v}(O/a)$ be the local cocycle module at $v\in S$ with these conditions, taking a choice of decomposition group of least length.标量对$\rho_i(\gamma_i')=\alpha_i1$、$\rho_i((\gamma_i')^{-c})=\alpha_i'1$给出标量差$d_i=\alpha_i-\epsilon((\gamma_i')^c)\alpha_i'$。这些当地条件的不平等是

$$
\sum_{v\in S}\mathop{\mathrm{length}}_O C_{i,v}(O/a)
 +n_i\operatorname{ord}_O(d_i)
 \le (|S|+f)n_i\mathop{\mathrm{length}}_O(O/a)+\beta_i .
$$

这里$\operatorname{ord}_O$是给出均匀化器值一的估值。所选$z$处的额外决定成本满足

<a id="grh-eq-fit-local-length"></a>

$$
\frac{\beta_i+
       \operatorname{ord}_O\det(\rho_i(z)-1)+
       \operatorname{ord}_O\det(\rho_i(z^{-c})-1)}
      {e(O/\mathbf Z_\ell)}
 \le 10 f n_i c_\ell .
\tag{43}
$$

我们从固定行的当地情况来验证余额。由于行是连续的并且其图像是紧凑的，因此存在稳定的格。它的约简模$\ell^M$是有限的。放大$O$以包含驯服生成器在$q=g_a\ne\ell$上原始标签处的特征值。先取$n_i=r$。特征值是原$(q^r-1)$-st根的弗罗贝尼乌斯轨道乘以除$M_\omega$阶的根。他们仍然很原始。对于每个素数除以乘根的阶数，其主阶数严格小于$q^r-1$对应的主部分，因为$M_\omega^2\mid q-1$。

这些特征值在$O$的剩余域中仍然不同。对于$0<a<r$，我们有$\gcd(q^r-1,q^a-1)=q^{\gcd(r,a)}-1$，它是$q^{r/3}-1$的约数，因为$r$是$3$的幂。商

$$
\frac{q^r-1}{q^{r/3}-1}=q^{2r/3}+q^{r/3}+1
$$

有$3$-估值一，并且大于$3$。其公约数用$q^{r/3}-1$除以$3$。因此它有除$3$以外的素因数，它不能整除$q^{r/3}-1$。如果是$\ell\ne3$，则$q^r-1$的$3$部分超过$q^{\gcd(r,a)}-1$的部分。如果$\ell=3$，则另一个素数对素数到$\ell$部分给出同样严格的整除性。约简是在$\ell$素数阶根上内射的，因此特征值有明显的约简。

驯服生成器的拉格朗日投影仪是积分的，因为它们的分母是这些特征值的差。 Thus the lattice splits into rank-one eigenspaces cyclically permuted by arithmetic 弗罗贝尼乌斯.跟随弗罗贝尼乌斯次幂的投影仪给出每对具有单位系数的特征线之间的映射。该范围包含所有矩阵单元。弗罗贝尼乌斯的$r$次方是标量，因为它保留每条线并与传输其基数的循环进行交换。其分圆值为$q^r$。 The $(q^r-1)/(q-1)$-st power of 驯惯性 is scalar of order $q-1$.对于$n_i=1$，弗罗贝尼乌斯具有分圆值$q$，驯服标量具有阶$M_\omega/\gcd(M_\omega,j)$，来自$\omega^j$和标签$X-1$。在这两种情况下都选择$p\in\{2,5\}$和$p\ne\ell$。 The $p$-part of the order of the scalar is at least $p^{s+6}/m$, since $M_\omega=(q_0d)^{s+6}$. Its residual order exceeds $4n_i+2$, so the scalar minus or plus one is a unit.分圆特征对于这个惯性群来说是微不足道的。

在$\ell$之外的每个标记位置，驯服生成器的特征值$\lambda$具有将某些$1\le a\le r$除以$q^a-1$的阶数，除以其在有限标签中的轨道。归一化标签不包括$1$。根据共轭对偶惯性关系，在共轭处也是如此。因此$v_\ell(\lambda-1)\le v_\ell(q^a-1)\le v_\ell(M_g)$。对于第一个不等式，在$X=\lambda-1$处展开$((1+X)^{q^a-1}-1)/X$。 Its value is zero and its constant coefficient is $q^a-1$.差值的乘积给出$v_\ell\det(\rho_i(\gamma)-1)\le n_i v_\ell(M_g)$。

For the cocycle length at such a place, use the evaluations at 驯惯性 and 弗罗贝尼乌斯.在驯服发电机处消失的上循环模$a$也会因惯性而消失。它的仿射作用具有微不足道的狂野部分，因为行具有并且平移群具有$\ell$-幂阶。 The 驯惯性 image is generated by the tame generator.对于惯性为零的共循环，比较其在$\varphi\gamma$和$(\varphi\gamma\varphi^{-1})\varphi$处的评估。它在$\varphi$处的值由惯性固定并确定上循环。驯服评价的形象最多有长度$n_i\mathop{\mathrm{length}}_O(O/a)$。其核的长度按史密斯形式最多为$\operatorname{ord}_O\det(\rho_i(\gamma)-1)$。在$\ell$以上的位置，有理有限上循环空间的维度为$n_i$加上该位置嵌入的负 Hodge--Tate 跳跃数。上同调有限条件的维数为$\dim(D_{\mathrm{dR}}/F^0)+\dim H^0$，共边界的维数为$n_i-\dim H^0$\[[6](#grh-bib-blochkato), Proposition 3.8\]。积分有限上循环格是饱和的，如第[10](#grh-sec-denominators)节中所示，因此其图像模$a$的长度受此等级乘以$\mathop{\mathrm{length}}_O(O/a)$的限制。每对共轭嵌入最多贡献$n_i$个负跳跃，给出$fn_i$个余量。

对于标量校正，将共轭自对偶性的迹恒等式应用于$g\gamma$，与$\rho_i(g)=\alpha I$。矩阵$\rho_i(\gamma^{-c})$跨越矩阵代数，因此迹配对给出$\rho_i(g^{-c})=\epsilon(g)^{t_i-1}\alpha I$。在标量弗罗贝尼乌斯次方时，差异为$\alpha(1-q^{n_i t_i})$。自$n_i t_i\le rt$起其估值最多为$v_\ell(M_g)$，$\alpha$为一个单位。在标量惯性下，迹恒等式给出$\rho_i(\gamma_i^{-c})=\rho_i(\gamma_i)$。有理标记质数最多有$4f$个位置。它们的超长、标量校正和两个选择的行列式的总归一化长度最多为$(4f+3)n_i v_\ell(M_g)\le10fn_i c_\ell$，如[(43)](#grh-eq-fit-local-length)中的要求。

对于辅助集$J$，指数$N'$处的铅笔有一个元素$P_0\in J$和来自范一伊代尔类群的同态$h_P\colon G_E\to\mathbf Z/\ell^{N'}\mathbf Z$，在$P,\bar P$上无分支，在$\ell$以上的分解群上是平凡的。为驯服的生成器写下$\tau_P$，在$P$的扩展上写下$\varphi_P$为算术弗罗贝尼乌斯。同态有$h_P(\tau_P)=1$，有反分圆，并且满足

$$
N P\equiv1\pmod{\ell^{N'}},\qquad
 h_R(\varphi_P)=\mathbf 1_{R=P_0}\ (P\ne P_0).
$$

这里$N P=\#\mathbf F_P$。帮助者弗罗贝尼乌斯$\varphi_{P_0}$位于$z$的指定邻域内。斜率$u_{P,i}\in O$给出了两个关系

<a id="grh-eq-fit-ties"></a>

$$
c(\tau_P)=u_{P,i}c(\varphi_P),\qquad
 c(\tau_P^{-c})=u_{P,i}c(\varphi_P^{-c}).
\tag{44}
$$

非零斜率要求弗罗贝尼乌斯两个动作在$\rho_i\bmod\ell^M$上都是微不足道的。令$X_i(J,a)$为以$a$为模的连续上循环，在$S\cup J\cup\bar J$处未分支，满足$L_i$、关系和$c(\gamma_i)=0$。

通过类场论和切博塔列夫获得了具有$J=\{P_0\}$和零斜率的辅助铅笔。选择一个包含$\ell$以上位置的有限共轭不变集$S'$，使得$S'$-理想类群是平凡的，将$w,\bar w$保留在$S'$之外。所有理想类别的代表都可以通过近似取素到该对。邻接$S'$个单位的有限生成集的$\ell^{N'}$个单位根和$\ell^{N'}$个单位根。这个 Kummer 扩展在$w$处是未分支的，因为生成元是那里的单位，并且$\ell$是留数特征的素数。因此，惯性元件$z$固定该延伸。 Chebotarev 在禁止有限集之外给出了素范数$P_0$，其中弗罗贝尼乌斯与规定的$z$接近，并且在 Kummer 扩展上是微不足道的。在应用切博塔列夫时，可以要求素数在指定$z$邻域的有限伽罗瓦商中无分支，并选择$P_0$的扩展以匹配指定的共轭代表。

特别是$\ell^{N'}\mid NP_0-1$和$S'$单位在$P_0$处减少到$\ell^{N'}$次方。$\mathbf F_{P_0}^{\times}$上的商字符将剩余驯服生成器发送到$1$，通过给出均匀器值零来扩展到$E_{P_0}^{\times}$。这对于$S'$单位来说是微不足道的。每个有限伊代尔都是$S'$之外的主伊代尔乘以伊代尔积分。因此，局部特征定义了一个有限的伊代尔类特征$\eta$，对于$S'$处的完整局部群来说是微不足道的。通过Artin互易$x\mapsto\eta(x/\bar x)$给出$h_{P_0}$。位置$P_0,\bar P_0$是不同的，因为$P_0$在伽罗瓦CM 域中具有素范数。因此$h_{P_0}$将选择的驯服生成器发送到$1$，并且它对$\ell$上每个分解群的限制是微不足道的。如果需要，可以通过驯服生成器集$h_{P_0}(\varphi_{P_0})=0$的幂来修改弗罗贝尼乌斯代表，并且在有限商中具有相同的图像。

镜像边界具有以下形式。假设$X_i(J,a)$包含一个具有单位坐标的上循环。对于单独将铅笔延伸到行$i$上的所有斜率的每个$P\notin J$，让$Y$也允许在$P,\bar P$处产生分支，并保留旧的关系。在$(\tau_P,\tau_P^{-c})$和$(\varphi_P,\varphi_P^{-c})$处的配对评价中写下$T$和$F$。如果在每次这样的分机处都选择$F X_i(J,a)\subset TY$，则$\mathop{\mathrm{length}}_O X_i(J,a)\le\beta_i$。镜像估计使用全局互易配对中的弗罗贝尼乌斯检验的共轭对和平衡不等式中的标量差。

镜像界中的代数计数如下。写出$A=(O/a)^{n_i}$、$\rho=\rho_i$，并令$U$为$\rho\bmod\ell^M$的核与分圆特征模$m=\ell^{M+1}$的核的交集。设$H_0$为$U$与$G_E$的换向器以及$\gamma_i,\gamma_i^{-c}$的正常闭合的交点。设置$H=H_0\cap cH_0c^{-1}$。它是$G_E$的正规子群，包含在$U$中，在$c$下稳定，并且包含每个$[g,\gamma_i]$。由于$\gamma_i,\gamma_i^{-c}$的两个作用是标量，因此最后一个包含在共轭两侧都成立。让$z_0=\tau_{P_0}$；两者$z_0,z_0^c$都位于$U$之中。对于具有单位坐标的严格模的上循环$y$，考虑加性同态$x\colon U\to\operatorname{Hom}(A,\mathbf Q/\mathbf Z)$满足

$$
x(gug^{-1})(v)
     =x(u)(\epsilon(g)\rho(g)^{-1}v).
$$

对于每个$h\in H$和$t\in O$，两个互易检验提供的对称性是，

<a id="grh-eq-fit-isotropic-coset"></a>

$$
x(z_0h)(t y(z_0h))=x((z_0h)^c)(t y((z_0h)^c)).
\tag{45}
$$

考虑到这种对称性，可能的限制数量$x|_U$最多为$|A[d_i]|$，局部长度估计的标量差$d_i$。

确实选择$g_0$，使$y(g_0)$的一个坐标为一个单位，并设置$\tau=[g_0,\gamma_i]$。从$y(\gamma_i)=0$开始，上循环恒等式给出$y(\tau)=(1-s_i)y(g_0)$，带有单位坐标。$x$和$y$都是$U$的加法。取$b,k\in H$中[(45)](#grh-eq-fit-isotropic-coset)的第二个差。由此产生的交叉项，对于$k=g\tau g^{-1}$，给出

$$
\begin{aligned}
 &x(b)(t\rho(g)y(\tau))
   +x(\tau)(t\epsilon(g)\rho(g)^{-1}y(b))\\
 &\qquad=x(b^c)(t\rho(g^c)y(\tau^c))
      +x(\tau^c)(t\epsilon(g^c)\rho(g^c)^{-1}y(b^c)).
\end{aligned}
$$

将$g$替换为$\gamma_i g$。那么第一项和最后一项就是$t$乘以$s_i$，另外两项乘以$s_i^{-1}$。减去$s_i^{-1}t$处的原方程。由于$s_i-s_i^{-1}$是一个单位，因此给出

<a id="grh-eq-fit-isotropic-cross"></a>

$$
x(b)(t\rho(g)y(\tau))
  =x(\tau^c)(t\epsilon(g^c)\rho(g^c)^{-1}y(b^c)).
\tag{46}
$$

向量$\rho(g)y(\tau)$通过矩阵跨度属性和单位坐标跨越$A$和$O$。由此可见，具有相同$x(\tau^c)$的两个同态在$H$上一致。他们同意所有$U$，因为对于$u\in U$，$x([u,\gamma_i])(v)=x(u)((1-s_i^{-1})v)$。

在[(46)](#grh-eq-fit-isotropic-cross)中取$b=\tau^c$。将$g$替换为$g\gamma_i'$，左边的参数乘以$\alpha_i$，右边的参数乘以$\epsilon((\gamma_i')^c)\alpha_i'$。用插入$t$中的后一个标量减去原始恒等式表明$x(\tau^c)$在$d_i A$上消失。它的选择受到$\lvert\operatorname{Hom}(A/d_i A,\mathbf Q/\mathbf Z)\rvert =\lvert A[d_i]\rvert$的限制。这证明了所述对称性下的计数。

<a id="grh-heading-49"></a>

##### 拆分测试。

将$B=S\cup J\cup\bar J$放入$\gamma_i$的条件之前，并让$C_v$是具有旧关系$L_i$和$J$处关系的全局上循环的局部限制模。每个$C_v$包含局部共边界。在$v\in S$取$C_{i,v}$的最小长度分解群，故$C_v\subseteq C_{i,v}$。在$B\setminus S$处取所选驯服和弗罗贝尼乌斯元素或其共轭物处的组。弗罗贝尼乌斯处的值决定了领带的驯服值，野性惯性为零值。因此$|C_v|\le |A|$在后面这些地方。

取$K$作为$U$的固定域。选择包含$B$的$E$位的有限集$T$、$K$的分枝以及划分$m$的素数，使得$K$的类群在定位于$T$以上的所有位点后变得平凡。$K$的这些定域单元的$m$个根生成$E$的有限伽罗瓦扩展。对于$U$对这些根的每个可能的作用，在$T$之外选择一个不同的测试素数，在$K/E$中分裂，并通过固定的原语$m$根来定向其驯服的生成器。令$D$为$d$测试素数的集合。设$Y_D$是具有$C_v$条件的上循环，在$B\cup D$之外无分支，并让$Y_\varnothing$在$D$处也施加无分支。$g\in U$的测试索引写$\pi(g)$。[E.2](#grh-subsec-fo-ordered-places)节的幂余数和共限制论证适用于$U$-平凡模块$A$。形成评价消灭器时，去掉条件$y(\gamma_i)=0$。局部共边界通过无分支性和斜率上的标量作用条件满足其他旧关系。因此，旧的驯服评估的消灭器$w=(w_j)$给出了具有上述等方差的$x(g)=w_{\pi(g)}$。这个限制决定了$w$，因为每个指标都已达到。对于任何在不同的新分裂位处添加分枝且具有旧局部条件的上循环$y'$，$x(\varphi)(y'(\delta))$的总和为零。这里$\varphi\in U$和$\delta$都有固定的驯服方向。

<a id="grh-heading-50"></a>

##### 规定的共轭对。

固定$h\in H$和$t\in O$。在$z_0h$取一个邻域，其上的函数

$$
g\longmapsto x(g)(t y(g)),\qquad
 g\longmapsto x(g^c)(t y(g^c))
$$

是恒定的，其中$g,g^c\in U$和所有旧字符值都是恒定的。每个旧字符$h_R$在$H$上消失，并在$z_0$上取值$\mathbf 1_{R=P_0}$。要在该邻域中找到新位置，请使用辅助构造，并附加要求新字符在所有旧非辅助位置的完整分解组上为零。将这些位置、它们的共轭体以及上述$\ell$的位置包括在用于杀死类群的集合中，并从排除的素数中选择剩余的类群代表。局部单位是$P_0$处和$\gamma_i,\gamma_i^{-c}$惯性处的普通局部单位。因此$z_0h$固定了单位根扩张，因为它属于这些惯性群的正常闭包。 Chebotarev 在旧位置之外给出了素范数$P$，$S_0$，配对的例外集及其共轭，在所选邻域中具有弗罗贝尼乌斯$\varphi$，并且在单位根扩展上是微不足道的。避免在定义邻域的有限商中产生分支，以便其弗罗贝尼乌斯的所有提升都属于邻域。所得的反分圆残基字符具有规定的琐碎限制。它的驯服生成器$\tau_P$的值为1，所以我们可以选择角色值为0的提升$\varphi$。这些数据将铅笔延伸至第$i$行的每个斜率。

通过假设包含配对评估，存在一个宽松的循环$y'$

$$
y'(\tau_P)=y(\varphi),\qquad
 y'(\tau_P^{-c})=y(\varphi^{-c}).
$$

在$P$处取一个$m$方向的驯服生成器$\delta$。那么$\delta^{-c}$在$\bar P$处具有相同的方向，因为复共轭反转固定的$m$根并且逆补偿。由于$\rho$和$mA=0$在那里是未分支的，这对惯性通过$m$阶的循环驯服商来映射因子。存在一个公共整数$k$，使得$(\tau_P,\tau_P^{-c})$上的配对评估等于$k$乘以$(\delta,\delta^{-c})$上的评估。将两位和应用于$tk y'$和算术 Frobenii$(\varphi,\varphi^c)$。这给出了

$$
0=x(\varphi)(t y(\varphi))
       +x(\varphi^c)(t y(\varphi^{-c})).
$$

从$\varphi^c\in U$开始，$y$的最后一个值为$-y(\varphi^c)$。现在邻居的选择给出[(45)](#grh-eq-fit-isotropic-coset)。

<a id="grh-heading-51"></a>

##### 从歼灭者到长度。

写出$A^*=\operatorname{Hom}(A,\mu_m)$及其双重伽罗瓦动作。上同调中$Y_D$的塞尔默条件是$C_v$在$v\in B$处的图像、测试素数处的完整$H^1$以及其他地方的无分支条件。对偶条件的类在远离$B$的地方是未分支的，并且在测试素数处局部消失。其对$K$的限制有订单的库默坐标除以$m$。这些坐标由所选本地化中的单位表示：其他地方的估值是相应订单的倍数，并且本地化的类组是微不足道的。对这些单位根的所有作用均由$D$测试，包括$r\mid m$的$r$根的作用，因为它们是$m$根的幂。由于原始类在那里局部消失，因此它对$K$的限制为零。因此它是从$G_E/U$夸大的。$\gamma_i$的图像是这个商的中心，作用于$A^*$就像$s_i^{-1}$一样。对于商的上循环$b$，上循环规则给出

$$
(s_i^{-1}-1)b(g)=(g-1)b(\gamma_i).
$$

由于$s_i^{-1}-1$是可逆的，所以$b$是共边界。对偶塞尔默群和$A^*$的全局不变量都为零。

将 Greenberg--Wiles 公式\[[19](#grh-bib-iyengarkharemanningurban), Lemma 3.2 of the preprint\]对$E$应用到有限$\mathbf Z_\ell$-模$A$。它的泰特对偶是$A^*$，因为$m$杀死了$A$。使用$B$中的位置、测试位置以及$E$中的复数位置，并从上同调类传递回上循环。考虑局部共边界后，有限位$v\in B$贡献$|C_v|/|A|$。每个分割测试都会贡献$|A|$，因为局部动作微不足道，$m$将剩余基数除以一，并且局部互易对于完整的$H^1$给出$|A|^2$。每个复杂的地方都有贡献$|A|^{-1}$。全局不变量的商和全局共边界的数量相结合得出$|A|$。因此，有了$f$个复杂的地方，

$$
|Y_D|\ |A|^{|B|+f}=|A|^{d+1}\prod_{v\in B}|C_v|.
$$

$Y_D$联合驯服评价的核心是$Y_\varnothing$，其图像具有阶$|A|^d/|W|$，其中$W$是它的毁灭子。对$\gamma_i$处的全局共边界的评估是在$A$上，因此将$y(\gamma_i)=0$强加于$Y_\varnothing$上会将顺序除以$|A|$。该内核中包含严格模块$X_i(J,a)$。前面的计数给出$|W|\le |A[d_i]|$。因此

$$
|X_i(J,a)|\ |A|^{|S|+f}
 \le |A[d_i]|\prod_{v\in S}|C_{i,v}|.
$$

取$O$-长度，根据局部平衡不等式得出$\mathop{\mathrm{length}}_O X_i(J,a)\le \beta_i$和$\mathop{\mathrm{length}}_O A[d_i]\le n_i\operatorname{ord}_O(d_i)$。

这些断言给出了一个边界$J_0$，独立于$N'$，对于铅笔的大小

<a id="grh-eq-fit-tied-length"></a>

$$
\mathop{\mathrm{length}}_O X_i(J,\ell^M)\le\beta_i
             \quad\text{对任意 }i .
\tag{47}
$$

事实上，从单位理想和辅助铅笔开始归纳$O/a$的长度。将下一个除数写为$\varpi a$，$\varpi$为$O$的均匀化器。仅限于边界在$a$和$|J|+\sum_i\mathop{\mathrm{length}}_O X_i(J,\varpi a)$低于统一整数的铅笔。这种铅笔的存在是因为旧铅笔符合条件。为此，在每个新对的两个驯服生成器上施加零会将剩余模块注入未分支的上循环中$S$。评价损失最多为$2|J|\sum_i n_i\mathop{\mathrm{length}}_O(O/\varpi a)$。两个界限都独立于$N'$。在本课中选择一支铅笔，使$\varpi a$处的长度之和最小。

如果某行超过$\beta_i$，则某个循环有一个单位坐标。否则除以$\varpi$会将整个行模块嵌入到模$a$中。在镜像边界处有一个延伸$P$，其中$X_i(J,\varpi a)\cap F^{-1}(TY)$是正确的。宽松模块$Y$上的$T$的确切内核是旧的严格模块，通过驯惯性在两个地方检测。通用斜率使得$T-uF$的核的长度受$\ker T\cap F^{-1}(TY)$的核的长度限制。在$a$和$\varpi a$处可以使用相同的坡度。在每个商中，最多$2n_i$个反斜率的残差类别被配对评估空间上的诱导铅笔的特征多项式排除。为了获得这个多项式，取$sT-F$的核之和，将其$T$-图像提升到$O^{2n_i}$的自由子模，并将该和的$F$-映射提升到该子模。如果$s$离开约化特征多项式的根，则$s$减去提升的自同态是可逆的。$T$图像上的满射性将$sT-F$的核的长度限制在$T$的核的长度之和上。排除零也会留下剩余域大小的残数。在所有其他行上给出添加的质数零斜率。$\varpi a$处的长度总和至少减少一，并且$a$处的边界没有增加。这与极简性相矛盾。归纳法对$|J|$的一致约束证明了[(47)](#grh-eq-fit-tied-length)。

<a id="grh-sec-fit-specialization"></a>

### 9.3 多项式特化

固定有限多个边界$B_k'$、正数$\delta_0$和边界$q,L,a,m$。对于所有足够大的$N'$和足够大的$O$，考虑最多$q$个变量，$1\le d\le m$中的积分多项式$F_{k,d}$，每个坐标中的点$y_{k,d}$满足$v_\ell(F_{k,d}(y_{k,d}))\le B_k'$和$\ell\mid (y_{k,d,j}-1)^a$。对于总次数最多$L$的一元积分多项式$D_e$，存在一个元组$\ell^{N'}$个单位根$\zeta_j$，其中

<a id="grh-eq-fit-specialization"></a>

$$
v_\ell(F_{k,d}((\zeta_j^d)_j))\le B_k'+\delta_0,
 \qquad v_\ell(D_e(\zeta_j))\le\delta_0 .
\tag{48}
$$

对于一变量步骤，请选择$0<u<1$和$|\ell|_\ell<u^{\ell-1}$。假设积分多项式$G_k$的高斯范数半径$u$至少为$y_k>0$。如果每个$\ell^{N'}$次方根$\eta$都未通过某些测试$|G_k(\eta-1)|_\ell\ge u y_k$，则设置$P=\prod_kG_k$、$a_j=A(j+1)$和$u^A<|\ell|_\ell$，并且

$$
f_j(X)=(1+X)^{\ell^{j+1}}-1,\qquad u_j=u^{1/\ell^j}.
$$

对于$0\le j<N'$，用$\eta-1$索引$f_j$的根，令$k(\eta)$为失败的测试，放入$b_\eta=G_{k(\eta)}(\eta-1)$和$Q_\eta=P/G_{k(\eta)}$。多项式

$$
f_j' P^{a_j}
  -\sum_{\eta^{\ell^{j+1}}=1}
   \frac{f_j}{X-(\eta-1)}(Q_\eta b_\eta)^{a_j}
$$

通过求单根可以被$f_j$整除。在半径$u_s$和$s\ge j$处，每个根的绝对值都小于$u_s$，通过对原始$\ell$次幂根减一进行评估。自$|b_\eta|_\ell<u\|G_{k(\eta)}\|_{u_s}$以来，误差和的范数严格小于$|\ell|_\ell^{j+1}\|P\|_{u_s}^{a_j}$。因此在该半径处除以$f_j$的商的范数为

$$
|\ell|_\ell^{j+1}u_s^{-\ell^{j+1}}\|P\|_{u_s}^{a_j}.
$$

商的高斯范数从$u_j$到$u_{j+1}$的单调性得出

$$
\log\|P\|_{u_{j+1}}-\log\|P\|_{u_j}
      \ge\frac{(\ell-1)(-\log u)}{A(j+1)} .
$$

根据完整性，左侧最多望远镜至$-\sum_k\log y_k$。下界的调和和给出了大的矛盾$N'$。所有阈值均与$G_k$的程度无关。

对于多元陈述，取$u$与$u^{q+L+\ell+ma+1}>\max(|\ell|_\ell,\ell^{-\delta_0})$非常接近。一次固定一个坐标。对于幂$d$的测试，将下一个坐标读取为$(1+X)^d$。其旧坐标$y$的$d$次方根$\eta$有$|\eta-1|_\ell\le u$，因为这些绝对值的乘积是$|y-1|_\ell\le|\ell|_\ell^{1/a}<u^d$。因此，半径-$u$高斯范数至少是该测试的旧评估界限。单变量结果使每个边界都存在因子$u$损失。还包括$\prod_e D_e(1+X)$，其高斯范数至少为$u^L$。所选单位根处的每个因子的范数最多为 1。所得乘积下限$u^{L+1}$给出了$D_e$的各个界限。最多有$q$个坐标步，所以$u^q$吸收了$\delta_0$内的所有损失。

每个扭曲上循环模的归一化长度都有一个多项式界以模$\ell^M$为模。对于扭曲参数$Y_P$，使用形式作用$\prod_P Y_P^{h_P(g)}\rho_i(g)$，并用$[0,\ell^{N'})$中的指数代表。在点$Y_P^{\ell^{N'}}=1\bmod\ell^M$处，这是一个模$\ell^M$的动作。作用因子通过固定的有限商外$S\cup J\cup\bar J$。在该商的开正规核上，上循环是指数除法的加性同态$\ell^M$。在归纳有限集之外的该指数的最大阿贝尔商是由类域论有限的。因此，可以在所有专业化的一组有限组坐标上读取上循环。上循环恒等式和附加关系是这些坐标上的多项式线性方程。各坐标关系包含$\ell^M$次。在指定点，选择$O$以上的专用行模块的基，并将该基提升为多项式方程的行。提升行的行列式的估值等于史密斯范式的归一化长度。在任何其他点，完整关系模块都包含这些行，因此其上循环长度最多为该评估值。不等式也适用于扩大的系数环。

<a id="grh-sec-fit-euler-insertion"></a>

### 9.4 值族与欧拉因子

固定分支对$P=(\nu,z)$。在选定的模数$I$处，允许残差字符在$I$处变得微不足道。写$q_I=\prod_{w\in I}Nw$。我们使用驯服字符的函数$F_I(\xi)$，该模数满足

<a id="grh-eq-fit-group-ring"></a>

$$
F_I(\xi)=\sum_{a\in A_I} c_a\,\xi(u_a),
 \qquad u_a\in U(1)(\mathbb A_f),
 \qquad |\iota(c_a)|_\ell\le1\quad(\ell\nmid q_I)
\tag{49}
$$

对于指定素数处的所有嵌入$\iota$。该展开式中的集合和系数固定为$I$。空模处的函数在平凡特征处不为零。放

$$
K_z=\begin{cases}\{0\},&z\ge2,\\ \{0,1\},&z=1.\end{cases}
$$

在范数$q$的新分裂位$w$处，让$\xi$保持相同的字符，在$w,\bar w$处未分支，并设置$u=(\nu\xi)^{\rm bc}(\varpi_w)$。放大模量的公式为

<a id="grh-eq-fit-euler-law"></a>

$$
F_{I\cup\{w\}}(\xi)
   = F_I(\xi)
     \prod_{k\in K_z}\prod_{\delta\in\{1,-1\}}
         (1-u^\delta q^{k-z}).
\tag{50}
$$

对于$z\ge2$，设$\widetilde\Xi_{P,\xi}$为$\Xi_{P,\xi}$除以$\kappa_0^{2z}(\bar\pi_g c_{\rm jet})^{b_P}$，其中$b_P=\sum_v(c(v)-z)$。使用

$$
F_I(\xi)=\frac{M_gD_P^2}{q_I^{\,2z-1}}
                  \|\widetilde\Xi_{P,\xi}\|^2,\qquad
 D_P=g^{4fz}(gd)^{b_P}.
$$

此提升的内核使用第一基向量以所选位置为模的指示符以及第一坐标$1$以$I$为模的指示符。$I_1$的班级总数扩展到固定标记级别的班级和超过$A\in\prod_{w\in I}\mathbf F_w^\times$，在$I$中的位置使用$A$的提升。接下来将非零第一个坐标的指示符扩展为其$1$指示符的$A$索引平移。残留字符因子在翻译的源点处被吸收到内核中。由此产生的源集，例如$S_I$，与角色无关。它的源稳定器在固定标记水平上是微不足道的。将$\nu$替换为$\nu\xi$会将$g\in S_I$处的点核乘以$\xi(\det g)^{-1}$，因为接收器乘数与$\xi$无关。因此，范数的平方是$g,g'$处核的配对之和，乘以相应行列式商上的字符。

将积分射流估计应用于每个源点的点基准。对于傅里叶分母来说，整数是$g$，因为$q_Ig$属于一阶模数。阶$2z$中的傅里叶估计给出$g^{4fz}$，阶$b_P$射流估计给出$(gd)^{b_P}$。因此，在$q_I$之外的素数处，具有因子$D_P$的缩放内核在每次嵌入时都在接收器格中积分。接收器类配对是它们本地配对的总和除以类稳定器阶数。在共轭核中使用由复共轭组成的嵌入。因子$M_g$清除稳定订单，$q_I^{2z-1}$为一个单位。这给出了[(49)](#grh-eq-fit-group-ring)中的完整性。

<a id="grh-heading-54"></a>

##### 归一化的一阶值。

输入$n=2z$、$d_v=c(v)-z$、$S_I=\mathcal M\cup I$。使用带有分割字符$1$和$\nu\xi\upsilon_1^z$的对$(I_1,I_n)$，并为其未缩放的类和提升写下$\Xi_{P,\xi}$，也适用于仅在值估计中使用的$P$。在$\mathcal M$处，有限向量是规定列$e_1$的指示符。在$I$处，常数提升在$A\in\mathbf F_w^\times$上展开，使其有限向量为$(q-1)1_{\{Y_1=1\}}$，得到$q=Nw$。事实上，$A$-加数在测试$Y_1=1$的来源中是正确翻译的。每个都通过商测量的不变性和恒定源形式来提供其提升。源类总和仅在$\mathcal M$处使用主同余层，因此该平均使其源类体积因子保持不变。

利用这些有限数据和最高多项式$\prod_v X_{v,1}^{d_v}$，将[(65)](#grh-eq-rallis-comparison-doubling)中的图积分应用于$1$的提升。双重群有一个最大的各向同性空间为一阶，接收者是确定的$n>2$。因此，具有概率接收器测度的收敛Siegel-Weil恒等式适用\[[23](#grh-bib-liuarithmetictheta), Theorem 2.1(1)\]。双源中的有理拉格朗日量是图，因为$I_1$是各向异性的。它们的展开给出了振荡器矩阵系数对恒定源配对的积分。回到手稿商度量贡献$\mathop{\mathrm{vol}}[U(I_n)]$，而$1$与每个翻译的源配对是$\mathop{\mathrm{vol}}[U(I_1)]$。在无穷大，源上的多项式特征抵消了分裂特征的权重。其矩阵系数为常数$\prod_v d_v!$，因为高斯在费歇尔配对中具有范数1。从标量接收器彼得松范数到 Weyl 类和范数的转换乘以$d_c[K_{0,n}:K_{\rm rec}]$，其中$d_c=\prod_v\binom{n+d_v-1}{d_v}$。源上的转换将范数平方乘以$[K_{0,1}:K_{\mathcal M,1}]^2=\prod_{w\in\mathcal M}(Nw-1)^2$。

指定数据第一行上的有限线性函数在其支持上具有值 1。因此，在选定的分裂位处，系数消失，除非源标量是与 1 全等的单位。它是该子群上有限向量的平方范数。每个残差列具有质量$q^{-n}$，源子组具有乘法质量$(q-1)^{-1}$。通过对非零向量和线进行计数，$\mathcal M$和$I$处的接收器索引分别为$q^n-1$和$(q^n-1)/(q-1)$。由此产生的因素是

$$
\begin{array}{ll}
 w\in\mathcal M:
 &(q-1)^2 (q^n-1)q^{-n}/(q-1)
      =(q-1)(1-q^{-n}),\\[2pt]
 w\in I:
 &\dfrac{q^n-1}{q-1}(q-1)^2q^{n-1}q^{-n}/(q-1)
      =q^{n-1}(1-q^{-n}).
 \end{array}
$$

这里$\mathcal M$处的平方来自源类总和。$I$处的正方形来自$q^{n-1}$列上的平均测试向量。

在未标记的分裂对处取有限真空$1_{\mathcal O_w^n}$。写$u=(\nu\xi)^{\rm bc}(\varpi_w)$。对于源评估$a\in\mathbb Z$，振子半密度乘以两个积分框交集的质量为$q^{-|a|n/2}$。事实上$1_{\mathcal O_w^n}(Y)1_{\mathcal O_w^n}(\varpi_w^aY)$的积分是$q^{n\min(a,0)}$，半密度是$q^{-an/2}$。单一因子是$u^{-a}$，因为分裂幂$\upsilon_1^z$抵消了基数变化的Weil乘数$\upsilon^{-n}$。根据源单位子组的第一卷，对估值求和得出

$$
\sum_{a\in\mathbb Z}u^{-a}q^{-|a|z}
 =\frac{1-q^{-2z}}{(1-uq^{-z})(1-u^{-1}q^{-z})}.
$$

在非分裂位置，源是紧凑的，固定真空，并给出因子一。如果下面的残基尺寸为$q$，则局部碱基变化对于$E^+$和$Nw=q^2$的均化器来说是微不足道的。因此，局部$L$因子与$\zeta_{E^+}(2z)$的局部因子的比率也是 1。所有这些乘积绝对收敛于$z\ge2$。因此，未缩放的范数是

<a id="grh-eq-fit-rank-one-exact-norm"></a>

$$
\begin{aligned}
 \|\Xi_{P,\xi}\|^2
 &=\frac{\mathop{\mathrm{vol}}[U(I_n)]\,\mathop{\mathrm{vol}}[U(I_1)]}{\zeta_{E^+}(2z)}
     \prod_{w\in\mathcal M}(Nw-1)\\
 &\quad{}\times
     \left(\prod_v d_v!\right)d_c\,
     q_I^{n-1}L^{S_I}(z,(\nu\xi)^{-1}).
\end{aligned}
\tag{51}
$$

根据显示的共轭对产物和非分裂因子，此处的$L$-值为正。从$\Xi_{P,\xi}$到$\widetilde \Xi_{P,\xi}$的缩放与$I,\xi$无关。由[(51)](#grh-eq-fit-rank-one-exact-norm)可知$F_I(\xi)$是固定正常数乘以$L^{S_I}(z,(\nu\xi)^{-1})$。这适用于选定模数的每个驯服角色。在保持字符固定的同时放大$I$会准确地擦除新分割对处的两个未分支的欧拉因子。这就证明了[(50)](#grh-eq-fit-euler-law)对于$z\ge2$。

在$z=1$处，放入$-c'$重量的$c'(v)=c(v)-1$和$\alpha_\xi=\nu\xi\upsilon_1$。用满积分级别的二阶确定组上的类和$\Lambda_I(\xi)$，源点$1$，θ 核的为$(I_2,I_2,\alpha_\xi,\alpha_\xi)$。其阿基米德多项式为$\prod_v\det^{c'(v)}$。它的残差函数在$\mathcal M\cup I$的每个地方都是$(\omega_{\nu,w}\xi_w)(\det X)$，在单数$X$上用零扩展。它是远离该组及其共轭体的标准真空。将留数函数展开到$\operatorname{GL}_2(\mathcal O_E/\mathfrak m)$上，其中$\mathfrak m$是所选的模数。右侧行列式核的协方差将每个残差矩阵的系数吸收到同一性指标的翻译核中。每个结果被加数对$\xi$的唯一依赖是它的值对转换的接收点的行列式。类阶除以$M_g$，积分傅里叶和喷射估计给出一个独立于$I,\xi$的非零因子$D'_P$。在傅里叶估计中使用$g^2$，在二阶模中使用$q_Ig^2$。因此$M_gD'_P\Lambda_I(\xi)$具有如[(49)](#grh-eq-fit-group-ring)中的扩展。它的平方模也如此。如果一个线性和有系数$d_a$和点$v_a$，则其平方模的系数和点是$d_a\overline{d_b}$和$v_av_b^{-1}$。套装

$$
F_I(\xi)=|M_gD'_P\Lambda_I(\xi)|^2.
$$

<a id="grh-heading-55"></a>

##### 终点及其模量变化。

首先假设$\xi$的驯服部分在$I$的每个地方都是不平凡的。这个条件对于$I=\varnothing$来说是空的。那么，$\alpha_\xi=\nu\xi\upsilon_1$的驯服部分$\chi$恰恰在$S_I$上是不平凡的。取命题[11.8](#grh-thm-comparison-theta-exchange)中的$W=V=I_2$、$U=I_0$、$d=1$。使用$d_v=c(v)-1$堆叠行列式，不规定上行，取第二个分割字符为$\alpha_\xi$。比较字为$\alpha_\xi^{-1}\upsilon_1=(\nu\xi)^{-1}$，字重为$c(v)\ge1$。行列式函数$\Phi(X)=\chi(\det X)$的伙伴是空矩阵上的单位基准，因为$x(k)=k^{-1}$在这些等级上。零阶对上的实多项式是一。根据计数惯例和完全稳定器归一化，其真空度评估为 1，并且其商的测量值为 1。定二阶边上的实群和有限满紧群都有体积一，所以左边就是类和$\Lambda_I(\xi)$。

因此归一化标量$\gamma_{I,\xi}$满足$\gamma_{I,\xi}\Lambda_I(\xi)=1$。由行列式配对公式，

$$
|\gamma_{I,\xi}|^2=
       \frac{C_P}{\Pi_{S_I}((\nu\xi)^{-1},1)} .
$$

这里$C_P>0$，因为零秩值为1，而$C_P$取决于固定场、帧和多项式。本专业中的端点常数是第[11.8](#grh-sec-exchange-one-plane)节中的端点常数。在其等阶校准中，对$I_2$的两次应用以$e=1$和$e=-1$结束，并以$e=\dim V-\dim W/2$结束。在两个泊松极化之后，$e=0,-1$处的临界单平面项有梅林论证$1+\sigma,1-\sigma$。取它们的$s=2$条可积边，给出$e=0$在$\sigma=-2,1$上的绝对界限，以及$e=-1$在$\sigma=-1,2$上的绝对界限。两种极化的周期总和相同，并且端点占主导地位$\sigma=0$。因此，它们的$s=1$值是$s>1$上整个有限泰特因子的极限，如[(76)](#grh-eq-exchange-line-mellin)中所示。在所述的哈尔测度中，有限高斯范数提供$\prod_{w\in S_I}(Nw)^{-1}$，梅林变量中的均匀化器偏移在$s=1$处提供$\prod_{w\in S_I}(Nw)^2$。其余的圆锥因子和哈尔因子是固定的。因此$\Pi_{S_I}((\nu\xi)^{-1},1)$具有[(73)](#grh-eq-exchange-normalized-values)的归一化。当$\xi$的驯服支持为$I$时，这给出

<a id="grh-eq-fit-euler-endpoint"></a>

$$
|\Lambda_I(\xi)|^2
   = C_P^{-1}\left(\prod_{w\in\mathcal M}Nw\right)
       q_I\,|L^{S_I}(1,(\nu\xi)^{-1})|^2 .
\tag{52}
$$

特别是$F_\varnothing(1)\ne0$。

对于在字符固定的情况下改变所选模数的情况，令$w,\bar w\notin S_I\cup\bar S_I$并保留[(50)](#grh-eq-fit-euler-law)的符号$q,u$。归一化的二阶弗罗贝尼乌斯标量是$a_w=qu$。确实$\alpha_\xi^{\rm bc}\upsilon^{-2}=(\nu\xi)^{\rm bc}$。对于维度$j$的子空间$U\subset\mathbf F_w^2$，令$B_U$具有初等约数$1,\varpi_w$和重数$2-j,j$并满足$\ker\bar B_U=U$。接收器陪集$B_U^{\mathsf t}$对$1_{\mathcal O_w^{2\times2}}$的有限Weil作用通过乘数$a_w^j$测试$(B_U^{\mathsf t})^{-1}Y$的完整性。这相当于$Y$积分和$U\subset\ker(\bar Y^{\mathsf t})$。因此，在整矩阵上，$X$处的赫克多项式，

$$
\sum_{U\subset\ker(\bar Y^{\mathsf t})}
       (-Xa_w)^{\dim U}q^{\dim U(\dim U-1)/2}
       =\prod_{j=0}^{1-\operatorname{rank}\bar Y}(1-q^jXa_w).
$$

有限公式是零维、一维和二维子空间计数。在$X=a_w^{-1}$处，它是可逆归约的指示符，是$w$处琐碎残差特征的正确插入测试。每个右平移的满级积分给出了原始周期，在两个模上采用相同的商度量。因此计算所有陪集给出

$$
\Lambda_{I\cup\{w\}}(\xi)
   =(1-q^{-1}u^{-1})(1-u^{-1})\Lambda_I(\xi).
$$

取复数模的平方并使用$\bar u=u^{-1}$得出因子$1-u^\delta q^{k-1}$、$k\in\{0,1\}$、$\delta=\pm1$。这证明了[(50)](#grh-eq-fit-euler-law)对于每个允许插入所选模数的情况。

对于带有精确驯服支撑$I$的扭转$\xi$，$s=\pm1$的$\xi^s$也是如此。方程[(51)](#grh-eq-fit-rank-one-exact-norm)和[(52)](#grh-eq-fit-euler-endpoint)给出

<a id="grh-eq-fit-measure-ratio"></a>

$$
\frac{F_I(\xi^s)}{F_\varnothing(1)}
     =q_I^{a_z}\mathcal R_P(\xi,s)^{a_z+1},
 \qquad
 a_z=\begin{cases}0,&z\ge2,\\1,&z=1.\end{cases}
\tag{53}
$$

对于群环展开，选择$y_a$和$u_a=y_a/\bar y_a$，并让$\gamma_a$作为$y_a$的 Artin 代表。如果$\chi_\ell$是$\xi$的反头像，则设置

$$
V_{P,s}(I,\chi_\ell)
      =\sum_{a\in A_I}\iota(c_a)\chi_\ell(\gamma_a)^{-s}
      =\iota(F_I(\xi^s)).
$$

等式使用逆头像的局部互易。当在 $I$ 处允许具有较小支持的字符时，多项式及其系数也起作用。特别是$V_{P,s}(\varnothing,1)\ne0$。当 $I$ 为辅助时，$I$ 处的系数为 $\ell$ 积分。辅助伽罗瓦特征采用单位值，因为它们的连续图像是紧凑的。

使用代数赫克字符$(\nu^{\rm bc})^{-\delta}|\cdot|_{\mathbb A_E}^{\,k-z}$中的辅助字符$\nu_{P,k,\delta}$，其中$k\in K_z$和$\delta=\pm1$。对于对应于逆算术弗罗贝尼乌斯的均匀化器，$\xi^s$在允许的新位置$w$处的欧拉因子是

$$
1-\nu_{P,k,\delta}(\varphi_w)\chi_\ell(\varphi_w)^{s\delta},
 \qquad
 \nu_{P,k,\delta}(\varphi_w)
     =\iota\bigl(\nu^{\rm bc}(\varpi_w)^\delta q^{k-z}\bigr).
$$

如果$1-\nu_{P,k,\delta}(\varphi_w)\chi_\ell(\varphi_w)^{\pm1}$形式的所有因素的估值最多为$c'$，则插入$V_{P,s}$的估值增量最多为$8c'$，这是两个等级和符号的共同界限。在第[9.2](#grh-sec-fit-pencils)节的标记驯服生成器$z$处，范数移位是微不足道的，并且每个$\nu_{P,k,\delta}(z)$都是阶除$Nw-1$的非平凡根。身份

$$
(1-\eta)\sum_{j=0}^{n-1}(1+\eta+\cdots+\eta^{j-1})=n
 \qquad(\eta^n=1,\ \eta\ne1)
$$

将其与一的差异限制为$v_\ell(Nw-1)\le c_\ell$。这提供了用于选择辅助素数的标记值族界限。由于$q_I$是$\ell$-adic单位，对于精确支持$I$有一个界限

$$
v_\ell V_{P,s}(I,\chi_\ell)
     \le v_\ell V_{P,s}(\varnothing,1)+c',
 \qquad c'\ge0
$$

通过[(53)](#grh-eq-fit-measure-ratio)暗示$v_\ell\iota(\mathcal R_P(\xi,s))\le c'$。

<a id="grh-sec-fit-one-character"></a>

### 9.5 适用于所有行及各次幂的同一特征

对于每个分支对和两个符号，取所有有限多行和族$V_k=V_{P,s}$。令$B_i'$为[(43)](#grh-eq-fit-local-length)中的归一化长度余量，因此$B_i'\le10f n_i c_\ell$。与$(8J_0+2)\delta_0<c_\ell$一起选择$\delta_0>0$。使辅助器弗罗贝尼乌斯足够靠近标记的生成器，使其两行矩阵与标记对处的模$\ell^M$一致。所有有限多个辅助字符通过连续性满足辅助字符处相同的一差界$c_\ell$。

在第$i$行的线上，将$Y_{P_0}=U$和$Y_P=1+u_{P,i}(U-1)$放在其他素数处。在每条数值线上的其他位置放置$Y_{P_0}=U$和$Y_P=1$。在$U=1$处，省略了辅助关系的绑定行多项式的估值最多为$B_i'$×[(47)](#grh-eq-fit-tied-length)，并且行列式的边界为丢弃辅助关系。对于值多项式，最初仅使用辅助模数。$U=1$的插入估计将其估值限制在$v_\ell V_k(\varnothing,1)+8c_\ell$。

使用单变量特化，其中每个非辅助素数处的两个逆行矩阵的一元特征多项式以及其根为辅助弗罗贝尼乌斯值及其倒数的一元线性多项式。它们的总度数一致有界，因为$|J|\le J_0$。因此，人们可以按照第[9.3](#grh-sec-fit-specialization)节中合理的顺序选择线指数$a$，然后选择铅笔指数$N'\ge a+2M$。将所得的$U$与$U^{\ell^a}=1$一起取。通过专业化中使用的二项式恒等式，线坐标满足$(Y_P-1)^{\ell^a}\in\ell O$和$Y_P^{\ell^{N'}}=1\bmod\ell^M$。

在非辅助素数处，行损失来自于关系

$$
(U\rho_i(\varphi_P)-1)c(\tau_P)
               =(Y_P-1)c(\varphi_P).
$$

两个仿射动作对模$\ell^M$进行交换：仿射惯性动作的阶数除以$\ell^{a+2M}$和$N P\equiv1\bmod\ell^{N'}$。平局差异的核心在于$U\rho_i(\varphi_P)-1$。如果斜率非零则$\rho_i(\varphi_P)=1\bmod\ell^M$，斜率为零则$Y_P=1$。共轭逆元上的相同参数给出了另一个行列式。史密斯范式通过他们的估值来限制他们的归一化贡献。因此，单调测试给出的总行损失最多为$2J_0\delta_0$。在价值线上，角色在每个非帮助者弗罗贝尼乌斯处取值$U$。线性测试将插入其他素数的成本限制在$8J_0\delta_0$内。在结果线点处，未绑定行和全模值的边界分别为：

$$
B_i'+(2J_0+1)\delta_0,\qquad
 v_\ell V_k(\varnothing,1)+8c_\ell+(8J_0+1)\delta_0.
$$

对于每一行，为其线点处的未绑定模块选择一个锐行列式多项式。对于每个值测试，请使用$J$处的积分群环多项式。重复[(48)](#grh-eq-fit-specialization)中$d=1,\ldots,m$的每个多项式及其见证点。在每个坐标中包括单子测试$X^d-1$。二项式整除性给出了见证坐标假设。结果是$\ell^{N'}$次单位根的元组$(\zeta_P)_{P\in J}$。放

$$
\psi(g)=\prod_{P\in J}\zeta_P^{h_P(g)} .
$$

然后$\psi^d(\tau_P)=\zeta_P^d$，每$d,P$用$v_\ell(\zeta_P^d-1)\le\delta_0$。因此，所有权力都得到了支持$J$。他们的总估值最多是$J_0\delta_0<c_\ell$。每个$h_P$都是反分圆，对于$\ell$以上的分解群来说是微不足道的。这些角色的范一伊代尔描述给出了单个驯服$\vartheta_\iota$和逆头像$\psi$，而$\vartheta_\iota^d$的逆头像是$\psi^d$。事实上，对于每个伽罗瓦个元素$g$，

$$
\prod_{P\in J}(\zeta_P^d)^{h_P(g)}
       =\left(\prod_{P\in J}\zeta_P^{h_P(g)}\right)^d
       =\psi(g)^d .
$$

因此，在$(\zeta_P^d)_{P\in J}$处特化的多项式在$\vartheta_\iota^d$的逆化身处被评估。这里$Q_\iota=J$避免了$\ell gN$及其共轭体。

最终的专业化最多为线路上的每个边界添加$\delta_0$。这给出了[(42)](#grh-eq-fit-strict-selmer)中限制的长度，并且在同一个元组中，

$$
v_\ell V_k(Q_\iota,\psi^d)
 \le v_\ell V_k(\varnothing,1)+8c_\ell+(8J_0+2)\delta_0
 < v_\ell V_k(\varnothing,1)+9c_\ell .
$$

$\gamma_i$处的标量不变，因为$\gamma_i$处于明显的惯性中，而$\psi$在那里是无分支的。在任何较大的系数环上使用基数变化的格。新环在旧环的整基础上展开，将上循环关系、晶体条件和$\gamma_i$处的条件转化为每个坐标上的相应条件。对于晶体条件，这是从上面$\ell$的扭曲和$B_{\rm cris}$张量的简单性得出的。将所得长度除以分枝指数得出相同的归一化界限。该参数适用于实际未扭曲源空间的等级$r$行和等级一行，使用$M=\lfloor rB_\ell\rfloor+1$。

对于每个$1\le j\le m$，$\eta=\vartheta_\iota^j$都有精确的驯服支持$Q_\iota$并且满足每行严格的塞尔默长度限制。因此，命题[10.1](#grh-prop-original-level-denominator)适用于每个功率的实际切割。通过[(53)](#grh-eq-fit-measure-ratio)，对于每个分支对的两个符号，相同的幂满足因子$\exp(9c_\ell\log\ell)$的值界。这给出了命题[9.1](#grh-prop-fit-twists)对于单次扭曲的行列式和价值估计。

<a id="grh-sec-fit-odd-cocycles"></a>

### 9.6 奇上循环的一致界

写下$N_c=dN_1$、$y=N_c+t+3$、$H=\operatorname{Gal}(\overline{\mathbf Q}/\mathbf Q(\zeta_{N_c}))$。我们描述了将[10](#grh-sec-denominators)节的局部条件的界限简化为有理狄利克雷分量。

对于$1\le e<t$，选择一个具有以下两个算术性质的正整数$A_e$。对于每个素数$\ell$，某些$c\equiv1\bmod N_c$到$\ell$的素数有$(c^e-1)(c^{e+1}-1)\mid A_e$。如果$\chi$是$(-1)^e\chi(-1)=-1$模$N_c$的狄利克雷特征，那么整数$A_e$满足，对于$c\equiv1\bmod N_c$，

<a id="grh-eq-fit-stickelberger-congruence"></a>

$$
(c^{e+1}-1)A_e\equiv
  2u_{c,\chi}\sum_{a<N_c m}
       \left\lfloor\frac{ca}{N_c m}\right\rfloor a^e\chi(a)
         \pmod{mO}
 \qquad ((m,c)=1).
\tag{54}
$$

这里$O$是$\chi$的系数环，$u_{c,\chi}\in O$与$m$无关。

这些属性来自有限卷积和伯努利多项式计算。套装

$$
\begin{gathered}
 P(X)=(e+3)!\,N_c^{e+2}B_{e+2}(X/N_c),\\
 D_e=(e+3)!(e+2)N_c,\qquad b(X)=P'(X),
 \end{gathered}
$$

其中$B_j(X)$是伯努利多项式。然后由伯努利递推$P\in\mathbf Z[X]$、$P(X+N_c)-P(X)=D_e X^{e+1}$、$b(X)=D_e N_c^e B_{e+1}(X/N_c)$。对于$f=N_c m$，沿每个剩余类别伸缩第一个差异给出

$$
D_e\sum_{a<f}\chi(a)a^{e+1}
     \equiv f\sum_{b_0<N_c}\chi(b_0)b(b_0)\pmod{f^2O}.
$$

将排列$a\mapsto ca\bmod f$展开为一阶模$f^2$，给出

$$
(c^{e+1}-1)\sum_{a<f}\chi(a)a^{e+1}
 \equiv (e+1)c^e f\sum_{a<f}
           \left\lfloor\frac{ca}{f}\right\rfloor
           a^e\chi(a)\pmod{f^2O}.
$$

将$b_1(a)=2b(a)+(-1)^e\mathbf1_{a=1} +\mathbf1_{a=-1}$放在$(\mathbf Z/N_c\mathbf Z)^\times$上，在$b(a)$中使用最少的非负代表。具有条目$b_1(v/u)$的积分卷积矩阵在$\chi$-向量上具有特征值$2\sum_{b_0<N_c}\chi(b_0)b(b_0) +(-1)^e+\chi(-1)$。对于$(-1)^e\chi(-1)=-1$，两个相加项抵消，且根据$-e$处的狄利克雷函数方程，伯努利和非零。在另一个奇偶校验中，伯努利和为零，添加的项之和为$2(-1)^e$。因此行列式$\Delta_e$不为零。佐数表明每个特征值除以$\Delta_e$除以$O$，因为特征向量在恒等处具有坐标一。我们可能会采取

$$
A_e=|\Delta_e|\prod_{c\in\{N_c+1,\,2N_c+1\}}
                         (c^e-1)(c^{e+1}-1).
$$

$c$的两个选择互质，给出第一个性质。在上面的两个同余式中，将第二个同余乘以$D_e$，消去$f$，利用特征值整除性得到[(54)](#grh-eq-fit-stickelberger-congruence)。伯努利递推的估计$|B_j|\le j!$和$0\le x\le1$的估计$|B_j(x)|\le3j!$通过行列式展开给出$\log_2 A_e\le(N_c+e+3)^6$。事实上，对于$Y=N_c+e+3$，每个矩阵条目最多为$8Y^{3e+6}$，其维度最多为$Y$，并且两个整数因子加在一起最多为$(2Y)^{4e+2}$。

令$\alpha$为$G_\mathbf Q$上$(\epsilon^e\chi)^{-1}$的$(O/\ell^u O)$值上循环。在复共轭、远离$\ell$的$H$中的惯性以及$H\cap\ker\epsilon$与$\ell$上的分解群的交点上施加消失。我们首先证明$4A_e^2\alpha=0$为奇校验。案例$u=0$很简单，因此将$m_\ell=\ell^u$设置为$u\ge1$、$M=N_c m_\ell$和$K=\mathbf Q(\zeta_M)$。选择$c$与$\ell$素数，如$A_e$的第一个属性。$\alpha$到$G_K$的限制是在$\ell$之外无分支的同态。在$\ell$上方的地方，用$\epsilon(\delta)=c$惯性取$\delta$。这是可能的，因为当地的$\ell$能量分圆塔是完全分支的。元素$\delta$通过$c$在其$\ell$部分的同余来固定$\mu_{N_c}$，并且因为素数到$\ell$的根是无分支的。对于该分解群中的$g\in G_K$，$\delta$和$g$的交换子在$\ell$之上的规定消失群中。上循环规则给出$\alpha(\delta g\delta^{-1})=\alpha(g)$和$\alpha(\delta g\delta^{-1})=c^{-e}\alpha(g)$。因此$2(c^e-1)\alpha|_{G_K}$处处都是无分支的并且在$\ell$之上的分解群上消失。因子$2$也会消除任何实分解群上的值。

对于素数$q\equiv1\bmod M$，选择$q$上方的一个位置，并在那里将乘性特征$\theta\colon \mathbf F_q^\times\to\mu_{q-1}$减少到$a\mapsto a^{-1}$。写

$$
G_j=\sum_{a=1}^{q-1}\theta(a)^j\zeta_q^a,
 \qquad 0\le j<q-1 .
$$

有了$\operatorname{ord}_q(q)=1$，这些和就有$\operatorname{ord}_q(G_j)=j/(q-1)$。在$\zeta_q-1$的展开中，$i$次的系数减少到$\sum_{a\in\mathbf F_q^\times}a^{-j}\binom{a}{i}$。对于$i<j$为零，对于$i=j$则非零。这些系数位于$(q-1)$-st 单位根的未分支域中。因此，给出估值的第一项具有度数$j$。总和远离$q$的单位。事实上，$G_0=-1$以及$j\ne0$，乘以字符$\theta^{-j}$的和得到$q$次单位根。

对于$x\in M^{-1}\mathbf Z/\mathbf Z$，输入$G(x)=G_{(q-1)\{x\}}$并

$$
J_c(x)=\frac{G(x)^cG(-cx)}{G(cx)G(-x)^c}.
$$

改变$\zeta_q$的$b$次方，就是$G_j$乘以$\theta(b)^{-j}$。这些因素在$J_c(x)$中被取消。对$\mu_{q-1}$的作用通过相应的分圆乘数改变$x$。因此，$J_c(x)$在$K$中，$\sigma_a J_c(x)=J_c(ax)$在$\sigma_a(\zeta_M)=\zeta_M^a$中。在所选地点其估价为$D_c(x)=\lfloor c\{x\}\rfloor-\lfloor c\{-x\}\rfloor$。在$K$至$J_c(1/M)$和$2(c^e-1)\alpha|_{G_K}$上应用主 Artin 互易。地方单位出资为零。若$\phi$在所选处为算术弗罗贝尼乌斯，则其在$\sigma_a^{-1}$平移处的共轭值为$\alpha$-值$a^e\chi(a)\alpha(\phi)$。我们得到

<a id="grh-eq-fit-odd-artin-law"></a>

$$
2(c^e-1)\alpha(\phi)
       \sum_{a\in(\mathbf Z/M\mathbf Z)^\times}D_c(a/M)\,a^e\chi(a)=0 .
\tag{55}
$$

这里$O/\ell^u O$中的和使用了最少的非负代表。

在[(54)](#grh-eq-fit-stickelberger-congruence)中写下$S(f)$，取模$f$。奇校验使[(55)](#grh-eq-fit-odd-artin-law)中的和等于$2(S(M)-\ell^e\chi(\ell)S(M/\ell))$。$a$非单位模$N_c$项消失，$\ell\mid a$项恰好是相减后的和。在$m_\ell$和$m_\ell/\ell$处涂抹[(54)](#grh-eq-fit-stickelberger-congruence)。如$e\ge1$，第二个同余可以乘以$\ell^e\chi(\ell)$并读模$\ell^u$。它们的差异表明，[(55)](#grh-eq-fit-odd-artin-law)中的和除以$O/\ell^u O$中的$(c^{e+1}-1)A_e$，因为$1-\ell^e\chi(\ell)$是一个单位。由此可知$2A_e^2\alpha(\phi)=0$。 Chebotarev 对于在$K$中分裂的素数现在给出$2A_e^2\alpha|_{G_K}=0$，因为这种受限同态的零集在伽罗瓦共轭下是不变的。由此产生的上循环因子通过阿贝尔群$\mathop{\mathrm{Gal}}(K/\mathbf Q)$。在这个商中，复共轭的上循环规则，其中字符是$-1$并且上循环消失，给出另一个因子$2$。这证明了成分湮灭，包括在$\ell=2$处。

为了检测狄利克雷分量，假设$\ell>N_c+e+3$，输入$n=v_\ell(A_e)+1$，并选择一个正的$a\equiv1\bmod N_c$本原模$\ell$。因此$a^e-1$和$a^{e+1}-1$是对$\ell$取模的单位。设$\gamma$为$\ell$和$\epsilon(\gamma)=a$之上的惯性元素，并设$\lambda=\epsilon^{e+1}\chi$。对于有限的有理素数集$T$，将$\lambda$-上循环写为$Y(T)$，其中$O/\ell^n O$中的值在$\gamma$处消失，并且在$H$中远离$\ell$和$T$的惯性。

我们使用以下互易蕴涵。假设$z$属于分量，被$\ell$杀死，并在$T$素数之上的分解群上消失。如果$q\equiv1\bmod N_c\ell$和$z(\phi_q)\ne0$在$q$之上的弗罗贝尼乌斯处，则$Y(T\cup\{q\})[\ell]$的每个元素在$q$处惯性消失。

要看到这一点，请用$R=O/\ell O$识别$\ell$-扭转系数模块。$(\epsilon^e\chi)^{-1}$和$\lambda$的约简具有与$\ell$素数的阶次，因此它们的图像位于系数域$k\subset R$中，提升了$O$的剩余域$k$。提升是$R$中$X^{|k|}-X$的根的集合。如果$\kappa\in Y(T\cup\{q\})[\ell]$在$q$上方选定的位置分支，则通过$k$投影$z,\kappa$-从$R$到$k$的线性映射，保留它们各自的非零弗罗贝尼乌斯和惯性值。这些地图尊重系数作用。预计上循环的杯乘积的系数见$k(1)$。在$\mathbf Q(\zeta_{N_c\ell})$之外，其局部不变量在$q$之外消失。在$T$以上的素数处，这是从$z$的消失得出的，在$\ell$处，上面的惯性共轭论证适用于$a^e-1$可逆。在所有其他素数处，两个上循环在该域上都是无分支的。

根据局部互易性，$q$上方所选位置的局部不变量不为零。在未分支的类与第二类配对的情况下，在非零归一化因子范围内，不变式是算术上的第一类的值弗罗贝尼乌斯乘以驯惯性的$\ell$部分的第二类的值。由于杯积被完全限制在$\mathbf Q$和$q$处分裂，所以$q$以上$\varphi(N_c\ell)$处的不变量是相等的。根据全球互惠，它们的总和为零，这与$\ell\nmid\varphi(N_c\ell)$相矛盾。事实证明，这会因所选地点的惯性而消失。$q$之上的所有其他惯性群都与其共轭，并且系数作用对该惯性来说是微不足道的。因此，余环共轭公式在$q$以上的所有地方都给出了所要求的消失。

接下来我们构造高斯和导数。设$Q$是素数$q\equiv1\bmod aN_c\ell^n$的有限集，设$p$是与$p\equiv1\bmod N_c\ell^n \prod_{q\in Q}q$的素数。对于$p$上方选定的位置，$S\subseteq Q$有$\kappa_S\in Y(\{p\}\cup S)$。对于$q\in Q\setminus S$来说，$q$之上的$\kappa_S$的每个弗罗贝尼乌斯值都是该处惯性的$\kappa_{S\cup\{q\}}$值。如果$\kappa_\varnothing$在$p$处所选惯性上消失，那么在$O/\ell^nO$处有

<a id="grh-eq-fit-odd-derivative-input"></a>

$$
(\lambda(\gamma)-1)
   \sum_{b\in(\mathbf Z/N_c\ell^n\mathbf Z)^\times}
         D_a(b/(N_c\ell^n))\,b^e\chi(b)=0 .
\tag{56}
$$

输入$L=\ell^n$和$M_0=N_c L$。在整个计算过程中使用$\overline{\mathbf Q}^{\times}$中的加法符号。在$p$上选定的位置，使用$G(x)$作为指数$(p-1)\{x\}$的反Teichmüller特征的高斯和，其中$x\in\mathbf Q/\mathbf Z$的分母除以$p-1$。固定加性特征中的第$p$个原根。放

$$
J(x)=aG(x)-G(ax)-aG(-x)+G(-ax).
$$

上面$\zeta_p-1$的展开，加上$j=(p-1)\{x\}$，得到$v_p(G(x))=\{x\}$。对四项进行估值，得出$v_p(J(x))=D_a(x)$。所有高斯和均距$p$单位，由具有相反特征的乘积得出。改变加性特征会将$G(x)$乘以乘性特征的值，并且该因子在$J(x)$中取消。因此$gJ(x)=J(b_g x)$，其中$b_g$是分圆值模$p-1$。由Davenport--Hasse产品标识，$\sum_{u\bmod q}J(x+u/q)-J(qx)$为$q\in Q$的扭力\[[11](#grh-bib-davenporthassegauss)\]。与$x$无关的因子取消$x$和$-x$项之间的关系，乘以$a$将移位置换$q$次根。在$q$以上的地方，$J(x+u/q)$与$J(x)$有同样的减少。$q$阶的额外字符值在有限高斯和中减少到一。

选择$y_x\in\overline{\mathbf Q}^{\times}$和$L y_x=J(x)$。将原$L$次根固定在同一代数闭包中，以将$\mu_L$与$\mathbf Z/L\mathbf Z$识别。定义

$$
F_g(x)=(\gamma-g\gamma g^{-1})y_x\in\mu_L .
$$

元素$\gamma$和$g\gamma g^{-1}$在分圆场上一致，因此它们的差异通过其分圆等方差消除了扭转并杀死了$J(x)$。因此$F_g$与$g$中的根选择无关并且局部恒定。产物$g h$的根上的恒等式给出

$$
F_{g h}(x)=F_g(x)+\epsilon(g)F_h(b_g^{-1}x).
$$

又$F_\gamma=0$。$J$的乘积关系蕴涵$\sum_{u\bmod q}F_g(x+u/q)=F_g(qx)$，因为$y_x$之间的对应关系满足挠率。

对于$q\in Q$，选择一个满射对数$L_q\colon \mathbf F_q^\times\to\mathbf Z/L\mathbf Z$。对于班次$d_q\in\mathbf Z/L\mathbf Z$定义

$$
\Lambda_S^{d}(F)=
 \sum_{b\in(\mathbf Z/M_0\mathbf Z)^\times} b^e\chi(b)
 \sum_{(u_q)\in\prod_{q\in S}\mathbf F_q^\times}
    \prod_{q\in S}(L_q(u_q)-d_q)\,
         F\left(\frac b{M_0}+\sum_{q\in S}\frac{u_q}{q}\right).
$$

将$x\mapsto c x$替换为模$M_0\prod_{q\in S}q$的单位，将前因子更改$c^{-e}\chi(c)^{-1}$并将$d_q$移至$d_q+L_q(c)$。在$F_g$上，$\Lambda_S^d$独立于$d$。对于$|S|$上的归纳，改变$d_q$会产生，直到标量变化，根据乘积关系，$\Lambda_{S\setminus\{q\}}^{d'}$应用于$F_g(qx)-F_g(x)$。自$q\equiv1\bmod M_0$以来，通过替换和归纳假设，这是零。由此可知$\kappa_S(g)=\Lambda_S^0(F_g)$是系数字符$\lambda$、$\kappa_S(\gamma)=0$的上循环。$H$远离$\ell,p,S$的惯性固定了论证中统一的根源。$J(x)$和$J(b_\gamma x)$都是单位。它们的第$L$根是未分枝的，因为$L$对于残基特征来说是素数。这给出$\kappa_S\in Y(\{p\}\cup S)$。

对于局部关系，在$q\in Q\setminus S$上方固定一个位置，并让$\varphi$在那里算术弗罗贝尼乌斯。选择$\tau$的惯性，使$\tau^{-1}$通过$g_q\in\mathbf F_q^\times$和$L_q(g_q)=1$作用于$\mu_q$。$q-1$次的局部分圆扩张是完全分支的，惯性将$S$索引的参数中的素数固定为$q$单位根。对于这样的论证$x$，输入$x_u=x+u/q$。在这个地方写一个波浪号以减少。元素

$$
U_u=\widetilde{y_{x_u}-y_x},\qquad
 V_u=\widetilde{\gamma(y_{x_u}-y_x)}
$$

属于简化的$\mu_L$，通过对应$J$的高斯和同余。我们有$\tau^{-1}y_{x_u}=y_{x_{g_q u}}+\xi_u$、$\xi_u\in\mu_L$和$\widetilde{\xi_u}=U_u-U_{g_q u}$。由于$\tau$对剩余域作用微不足道，

$$
\widetilde{F_\tau(x_u)}
  =V_u-V_{g_q u}-\epsilon(\gamma)(U_u-U_{g_q u}).
$$

乘以$L_q(u)$并加上$u\ne0$。将翻译术语中的变量从$u$更改为$g_q u$留下$\sum_{u\ne0}(V_u-\epsilon(\gamma)U_u)$。

设定$W=\sum_{u\bmod q}y_{x_u}-q y_x$。最后的总和等于$\widetilde{\gamma W}-\epsilon(\gamma)\widetilde W$。根据产品标识，$R=W-\varphi y_x+q y_x$为扭转。约简得到$\widetilde R=\widetilde W\in\widetilde{\mu_L}$，因为$\varphi$作用于剩余域的$q$次方。$q$-$R$的主要部分在应用$\gamma$之前和之后都还原为恒等式。约简保留了素数到$q$部分的顺序，因此该部分具有除$L$的顺序。因此$\widetilde{\gamma R}=\epsilon(\gamma)\widetilde W$。因此总和等于$\widetilde{\gamma\varphi y_x-\varphi\gamma y_x} =\widetilde{F_\varphi(qx)}$。约简在$\mu_L$上是内射的。应用$\Lambda_S^0$并使用$q\equiv1\bmod M_0$和移位独立性给出$\kappa_{S\cup\{q\}}(\tau)=\kappa_S(\varphi)$。

最后在$p$上方选定的位置取一个驯服元素$\tau_p$，将均匀化器的$L$个根发送到其与所选原始统一根$L$个根的乘积。惯性固定局部单位的第$L$根。$J(x)$和$\gamma J(x)$的估值给出

$$
F_{\tau_p}(x)=\epsilon(\gamma)D_a(x)-D_a(b_\gamma x)
      \quad\text{在 }\mathbf Z/L\mathbf Z.
$$

如果$\kappa_\varnothing$因惯性而消失，则将$\Lambda_\varnothing^0$应用于这个等式，并通过乘以$b_\gamma$重新索引第二项。乘以$\epsilon(\gamma)^e\chi(b_\gamma)$得出[(56)](#grh-eq-fit-odd-derivative-input)。

假设没有$n$个评估检测到该组件。对于在$\mathbf Q(\zeta_{N_c\ell})$中分裂的最多$n$个素数的任何集合$T$，在每个素数上方的弗罗贝尼乌斯处进行评估，然后给出在这些弗罗贝尼乌斯个元素处消失的非零分量元素。通过乘以$\ell$的幂，可以安排该元素被$\ell$杀死并保持非零。它在$T$中每个素数之上的局部限制是一个无分支的同态，因此消失在所选位置的分解群上成立。然后，余环共轭公式在$T$以上的所有地方都给出了相同的消失。

被$\ell$杀死的组成元素是有限的，$Y(\varnothing)$的元素也是有限的。事实上，在限制相应的有限分圆域使作用变得平凡之后，每个都是有界指数的同态，远离$\ell$。局部单元和类组描述使得可能的限制是有限的，并且陪集代表的值也是有限的。第一个集合的每个非零元素$z$和第二个集合的每个非零元素$y_0$对任何较大分圆域的绝对伽罗瓦群都有非零限制。否则，上循环将通过阿贝尔商进行因式分解。它在复共轭或$\gamma$处的归一化将迫使其为零，因为相应的系数作用减去$1$是一个单位。对于每一对这样的元素，切博塔列夫选择一个素数$q\equiv1\bmod aN_c\ell^n$和弗罗贝尼乌斯，两者都不为零。人们可以施加这两个条件，因为两个真子群的并集不能穷尽分圆核。取$Q$作为这些素数的有限集。还选择一个被$\ell$杀死的非零分量元素$z$，然后，通过相同的论证，选择一个素数$p\equiv1\bmod N_c\ell^n\prod_{q\in Q}q$和$z(\phi_p)\ne0$。

假设$T$具有属性$Y(T)[\ell]\subset Y(\varnothing)$。互易蕴涵证明了$T=\{p\}$的这个性质，并且只要有一个被$\ell$杀死的组成元素，它在$T$处分解时消失并且在$q$之上的弗罗贝尼乌斯上不为零，就允许将$q$邻接到具有此性质的集合。对$i$进行降序归纳，证明只要$S\subset Q$、$|S|\le i$、$T=\{p\}\cup S$都具有该性质，$\ell^i\kappa_S\in Y(\varnothing)$就具有该性质。该主张适用于$i=n$。对于归纳步骤，$\ell^{i+1}\kappa_S$已经属于$Y(\varnothing)$了。如果这个上循环非零，则选择一个非零的$\ell$-扭转分量元素，在$T$处分解时消失。从$|T|\le i+1\le n$开始，这是可能的。它的配对素数$q\in Q$位于$T$之外，并允许与$T$相邻。那么$\ell^{i+1}\kappa_{S\cup\{q\}}$归纳起来就是$Y(\varnothing)$了。其在$q$以上的惯性值为零，与$\ell^{i+1}\kappa_S$处的非零弗罗贝尼乌斯值相矛盾。因此$\ell^{i+1}\kappa_S=0$，以及$T$的财产给出了$\ell^i\kappa_S$的主张。

在$i=0$处，底部导数在$p$处因惯性而消失。[(56)](#grh-eq-fit-odd-derivative-input)中，$\lambda(\gamma)-1=a^{e+1}-1$是一个单位。[(55)](#grh-eq-fit-odd-artin-law)之后的整除性论证，应用$a$代替$c$，然后在$O/\ell^nO$中给出$A_e=0$。这与$n$的定义相矛盾。证明$v_\ell(A_e)+1$评价就足够了。

令$x$属于$e>0$的$E$之上的奇数模。选择$G_\mathbf Q/H=(\mathbf Z/N_c\mathbf Z)^\times$中的代表$u_a$，与$u_1=1$，写$c_\infty$为复形共轭。对于每个$\chi$定义

$$
Z_\chi(g)=\sum_a(\epsilon^e\chi)(u_a)\,
    x\bigl(u_a(c_\infty g c_\infty^{-1}g^{-1})u_a^{-1}\bigr).
$$

内部论证在$H$中，因为$G_\mathbf Q/H$是交换矩阵。通过上循环共轭公式和因子$\epsilon(u_a)^e$，将右侧的$u_a$更改为$H$的元素，使被加数保持固定。恒等式$[c_\infty,gg']=[c_\infty,g]\,g[c_\infty,g']g^{-1}$和重新索引$a$证明了$(\epsilon^e\chi)^{-1}$的上循环规则。对于每个指定的局部群，$x$内的两个共轭因子属于$E$上相应的局部群，因此$Z_\chi$在那里消失。在$c_\infty$处，换向器是恒等式。$(\mathbf Z/N_c\mathbf Z)^\times$的特征的正交性在$G_E$上给出，

$$
\sum_\chi Z_\chi(g)=-2\varphi(N_c)x(g).
$$

事实上唯一幸存的被加数是$u_1=1$和$x([c_\infty,g])=-2x(g)$。从$c_\infty g c_\infty^{-1}$处的值减去$g$处的该恒等式，得出

$$
4\varphi(N_c)x(g)=
       -2\sum_{(-1)^e\chi(-1)=-1}Z_\chi(g).
$$

因此$C_e=4\varphi(N_c)\cdot4A_e^2$比$E$杀死奇数模块。

如果$\ell>y^2$，则分量检测器最多给出$\varphi(N_c)^2(v_\ell(A_e)+1)$个对$x$检测所有奇数$Z_\chi$的评估。这里$4\varphi(N_c)$是一个单位，所以他们检测到$x$，他们的数量最多是$y^{20}$。对于$\ell\le y^2$来说，最多取$F=\mathbf Q(\zeta_{N_c\ell^2})$度的$B=N_c\ell^2\le y^5$度。被$\ell$杀死的上循环限制于$G_F$上的未分支的外部$\ell$同态，因为$G_F$对$\ell$-挠系数的作用微不足道。它的值由在$\ell$之外未分支的指数$\ell$的最大阿贝尔商的生成器检测。类场论将该商的阶次限制为$h_F\ell^{2|S_\ell|+[F:\mathbf Q]}$，其中$S_\ell$是$F$的位置超过$\ell$。事实上，$\ell$处的单位和$S_\ell$处的局部$\ell$次幂的作用微不足道，并且每个这样的局部乘法群最多具有$\ell$次方索引$\ell^{2+[F_v:\mathbf Q_\ell]}$。还算$G_E/G_F$个代表，最多需要$B+\log_2 h_F+3B\log_2\ell$个评价。下面使用的类数估计和$|\operatorname{disc} F|\le B^B$将其与$y^{20}$结合起来。通过将核的任何非零元素乘以$\ell$的幂，直到其阶数为$\ell$，检测$\ell$-扭转的一组固定评估检测所有$\ell$-幂扭转。

在每个检测器处，该值属于$(O/\ell^u O)[C_e]$，归一化长度最多为$v_\ell(C_e)$。因此奇数模块最多具有归一化长度$y^{20}v_\ell(C_e)$。对于$e=0$，上循环是处处无分支的同态，最多给出归一化长度$v_\ell(h_E)$。可以取公共整数

$$
X_{\rm odd}=h_E\prod_{1\le e<t} C_e^{\,y^{20}}.
$$

$A_e$的界限与$\varphi(N_c)\le y$一起得到$X_{\rm odd}\le h_E\,2^{4y^{27}}$。

<a id="grh-sec-fit-summation"></a>

### 9.7 对有理素数求和

对于正整数$C$，分解得到$\sum_{\ell\in T} v_\ell(C)\log\ell\le\log C$。几何级数给出$\sum_{\ell\in T}2^{-\ell}\log\ell \le\sum_{n\ge1}n2^{-n}=2$。因此

$$
\sum_{\ell\in T}c_\ell\log\ell\le\log M_g+2.
$$

群阶界限$|\mathrm{GL}_{rt}(\mathbf F_q)|\le q^{(rt)^2}$给出$\log M_g\le f(rt)^2\log g$，因为这里是$t=5r=t_{\max}$。这是$O_{q_0,d}(x^{32+\varepsilon})$，所以第二个要求的界限对于大$x$成立。

前面的结构给出了$1\le X_{\rm odd}\le 2^{4(dN_1+t+3)^{27}}h_E$，类号$h_E$也覆盖了$e=0$。放$n=[E:\mathbf Q]$。根据闵可夫斯基的估计，每个理想类最多有一个范数的代表$2^n|\operatorname{disc}E|$。范数$A$的完整理想包含$A\mathcal O_E$。在每个$p\mid A$上，$A\mathcal O_E$的除数的选择数量最多为$\prod_{w\mid p}(1+e_w v_p(A))\le p^{n v_p(A)}$，其中$e_w$是分枝指数。不等式使用$1+j\le p^j$和$\sum_{w\mid p}e_w\le n$。因此，对于范数$A$和$h_E\le(2^n|\operatorname{disc}E|)^{n+1}$的理想，最多有$A^n$种选择。特别是$\log X_{\rm odd}$在$x$中通过字段和参数界限最多增长多项式。如果$C_\lambda$是[10](#grh-sec-denominators)节中定义$\lambda_\ell$的估值内的整数，则

$$
\log C_\lambda
 \le 2b_1\log(2b_1)
      +60 h_2^6\log(b_1+30h_2^3)
 =O_{q_0,d}(b\log b).
$$

使用$L_\ell$和$B_\ell$的定义给出

$$
\sum_{\ell\in T}B_\ell\log\ell
 \le h_2^{27}(\log M_g+2+\log X_{\rm odd})
 +4\cdot10^6 f\frac mk
          (b_1\log g+\log C_\lambda).
$$

第一项是$x$中的多项式，因此是$o(B_0)$。将秒除以$B_0=fa(\log b)^3/(mk)$得出

$$
O_{q_0,d}\!\left(\frac{m^2 b}{a(\log b)^2}\right)=o(1).
$$

因此，对于足够大的$x$来说，$\sum_{\ell\in T}B_\ell\log\ell$范围内的每一项至多是$B_0/2$，统一在$T$中。这就完成了命题[9.1](#grh-prop-fit-twists)。

<a id="grh-page-denominators"></a>

<a id="grh-sec-denominators"></a>

## 10 整关系与提升投影的分母

固定素数$\ell$，同构$\iota\colon \mathbf C\to\overline{\mathbf Q}_\ell$，以及第[9](#grh-sec-fit-twists)部分的一个切口$Z$，作为此处选择的扭曲幂。写出$d_Z=\dim_\mathbf CZ$，并令$V$为其与[2](#grh-sec-data)节的类值格和类和积的接收空间。我们使用$e$、$r_{\rm in}$、$t_{\rm in}$和$s_w$，如[9](#grh-sec-fit-twists)节。$\ell$-adic 绝对值由$|\ell|_\ell=\ell^{-1}$归一化。

输入 $t_{\max}=5r$ 并让 $M_g$ 成为 $\prod_{w\mid g}^{\mathrm{chosen}}\mathrm{GL}_{rt_{\max}}(\mathbf F_w)$ 的顺序。较小等级中的相应顺序将 $M_g$ 除以块对角线包含。令 $X_{\rm odd}$ 为奇数类组项的边界整数。使用 $h_2=r^8$ 和 $b_1$ 的最小倍数 $N_1$ 至少 $a/x$，定义

$$
\begin{aligned}
c_\ell&=v_\ell(M_g)+2^{-\ell},\\
 \lambda_\ell&=
 v_\ell\!\left((2b_1)!
    \left(\prod_{b_1-30h_2^3< j\le b_1+30h_2^3,\ j\ge1}j\right)^{h_2^3}\right),\\
 L_\ell&=10^6\frac mk\bigl(b_1v_\ell(g)+\lambda_\ell\bigr),\\
 B_\ell&=h_2^{27}\bigl(c_\ell+v_\ell(X_{\rm odd})\bigr)+4fL_\ell .
\end{aligned}
$$

<a id="grh-prop-original-level-denominator"></a>

**命题 10.1** (原始水平的分母). 假设第[9.1](#grh-sec-fit-galois)部分的伽罗瓦条件对于切割成立，并使用引理[9.2](#grh-lem-fit-strict-selmer)中的扭曲幂。对于$\ell$以上每个嵌入处的每个$y_1,\ldots,y_{d_Z}$积分，以及$\iota$处的每个$y'_1,\ldots,y'_{d_Z}$积分并满足[(40)](#grh-eq-fit-split-test)，有

<a id="grh-eq-tested-det"></a>

$$
\left|\iota\det\bigl[\langle y_a,\operatorname{pr}_Z y'_b\rangle
                  \bigr]_{a,b=1}^{d_Z}\right|_\ell
 \le \exp(d_Z r_{\rm in}B_\ell\log\ell).
\tag{57}
$$

这个估计中的向量、检验和投影都处于$V$的水平。

情况$d_Z=0$使用空行列式。对于正数$d_Z$，我们首先限制施加有限局部条件的损失。附录[E](#grh-app-first-order-return)使用该约束在原始级别上产生输入行列式的算子。

<a id="grh-heading-60"></a>

### 10.1 原行上的损失

在扭曲的伽罗瓦表示的整格$T$上取一行排名$n$。处理足够大的有限系数扩展的整数环$O$。通过将$O$-长度除以$v_O(\ell)$来归一化长度，使得$O/\ell O$的长度为一。输入$m_0=\lfloor rB_\ell\rfloor+1$和$a=\ell^{m_0}$。在用于赫克计算的有限多个特征系统中，令$u_x$为整格上的列表示。在选定的提升处，块为$T$，分圆字符为$1,\epsilon^{-1},\ldots,\epsilon^{1-t}$。

经检验的行上循环取$T/aT$中的值，并满足$u_x(\gamma)-1$之间的线性关系。这些是关系

$$
\sum_{\gamma}\theta_\gamma(u_x(\gamma)-1)=0
 \quad\text{对所有 }x,\qquad \theta_\gamma\in O
 \quad\text{具有有限支集}.
$$

他们对cocycle的评价是$\sum_\gamma\theta_\gamma c(\gamma)=0$。我们描述了在某个地方添加有限局部条件的效果$v\mid\ell$。为固定分解群写出$\Gamma_v$，为有理类在布洛赫-加藤有限子空间中的积分余环写出$T^\dagger=\operatorname{Hom}_O(T,O(1))$和$Z_f(T)$。同样，它们的有理外延分裂为$B_{\rm cris}$。人们可以在表示为晶体的有限扩展之后测试分裂：对有理周期上同调的限制是通过限制和共限制而内射的。

<a id="grh-lem-graph"></a>

**引理 10.2** (关系图). 令$U$为列矩阵格与伽罗瓦的直和，对每个列矩阵格进行左乘。服从所显示关系的行上循环是等变图$Y\to T/aT$下伽罗瓦-稳定格$Y\subset U$中晶体上循环的图像。

*证明。* 自$\delta D(\gamma)=D(\delta\gamma)-D(\delta)$以来，$D(\gamma)=(u_x(\gamma)-1)_x$的$O$-跨度$Y_0$是稳定的。这些关系定义了$Y_0$上的$D(\gamma)\mapsto c(\gamma)$图。上循环恒等式给出了它的等变性。作者：Artin--Rees，$Y_0\cap a^k U\subset aY_0$对于某些$k$。因此，我们可以通过将$a^k U$取零来将地图扩展到$Y=Y_0+a^k U$。$Y$上的余环$D$是$Y\otimes_O \operatorname{Frac}(O)$中单位矩阵元组的共界。因此，每个局部限制都属于$Z_f(Y)$，其图像就是$c$。 ◻

令$A_v(T)$为$Z_f(T)$模$a$的约减。它也是$Z_f(T)$上有限支持线性关系的约化所切出的空间。事实上，$Z_f(T)$在$T$值函数中是饱和的，因为有限条件是有理数。布洛赫-加藤认为它具有有限理性维度。在有限多个坐标处的评估将其嵌入有限自由的$O$-模块中，因此它是有限自由的。基的约简与饱和度无关，因此该基的有限坐标小数是一个单位。该小数的坐标可恢复任何线性组合的系数。用这些系数表达所有其他坐标给出了归约之前和之后所断言的关系。

在不改变格的情况下存在有限的局部长度估计。令$\mathcal C_v$为列周期、权重和惯性多项式界限为$v$的格类。它包含列矩阵被加数和块$T$。它在有限和和这些和的子格下是封闭的：每个周期分裂都在有理表示上进行检查，子表示的 Hodge-Tate 跳跃位于原始跳跃之中，并且惯性湮没多项式受到限制。让$H_v\subset Z_f(T^\dagger)$由上循环组成，其减少的杯与此类中的有限上循环消失。对于$\ell$的每个幂$a$，测试使用每个配对$p\colon Y\otimes T^\dagger\to O(1)$，其中$a^{-1}dp$是整数并且晶体。要从引理[10.2](#grh-lem-graph)获得这样的配对，请将$Y\to T/aT$提升到$O$-线性映射$p_0\colon Y\to T$，然后设置$p(y,t')=t'(p_0(y))$。则$a^{-1}dp$按等方差模$a$积分，是有理共界。因此，每个测试行共循环的减少与$H_v$的减少配对为零。

要识别消灭者，请输入$q=|T/aT|$和$d_v=[E_v:\mathbf Q_\ell]$。将$O(1)$值配对与$\operatorname{Hom}_{\mathbf Z_\ell}(O,\mathbf Z_\ell)$和$O$的生成器组合起来，将两个有限系数模识别为泰特对偶。生成器存在是因为逆差是离散评估环中的分数理想。有理有限类是精确消灭子，维度为$\dim H^0+\dim D_{\mathrm{dR}}/F^0$\[[6](#grh-bib-blochkato), Proposition 3.8 and Corollary 3.8.4\]。由于$H^2(E_v,\mathbf Z_\ell(1))$是无扭转的，它们的整体杯消失了。将共边界的等级添加到二维公式中得到$(2+d_v)\operatorname{rank}_{\mathbf Z_\ell}T$。由饱和度可知

$$
|A_v(T)|\,|A_v(T^\dagger)|=q^{2+d_v}
       =|Z^1(E_v,T/aT)|\,|B^1(E_v,T^\dagger/aT^\dagger)|.
$$

第二个等式是局部欧拉特征和泰特对偶\[[25](#grh-bib-milneadt), Chapter I, Corollary 2.3 and Theorem 2.8\]。事实上$|Z^1(E_v,T/aT)|=q^{1+d_v}|H^0(E_v,T^\dagger/aT^\dagger)|$。两个有限子群$A_v$都包含它们的共界，因此这个序恒等式和$H^1$上的完美配对将$A_v(T)$确定为上循环上$A_v(T^\dagger)$的零化子。

如果$S_v$是测试行上循环的限制空间，则通过减少$H_v$与$A_v^\dagger$的商配对，现在得出

<a id="grh-eq-local-loss"></a>

$$
\mathop{\mathrm{length}}_O(S_v/(S_v\cap A_v))
 \le \mathop{\mathrm{length}}_O\bigl(Z_f(T^\dagger)/H_v\bigr).
\tag{58}
$$

事实上，左商注入$A_v^\dagger$的有限商的对偶字符，其阶除以$Z_f(T^\dagger)$中的$H_v$的索引。具有单位根的杯子可以在有限模中或在$\overline{E}_v^\times$中通过 Kummer 序列和 Hilbert 90 计算。这是行坐标本身的长度估计。

对于一阶系数中使用的余环，添加素数处的联系施加零驯服值，并且归一化在标量$\gamma_0$处施加零。列表示在允许的位置之外是无分支的，因此图构造为上循环提供了相同的无分支性。因此，那些局部限制位于每个$A_v(T)$的元素属于$T/aT$上扭曲行的严格塞尔默组。其归一化长度最多为$(10fn+1)c_\ell$乘[(42)](#grh-eq-fit-strict-selmer)。该商嵌入到[(58)](#grh-eq-local-loss)中的局部商之和中。相同的局部参数适用于分圆块，其中全局界限是第[9.6](#grh-sec-fit-odd-cocycles)节的奇上循环估计。对一次切割的块求和，局部商的归一化长度最多为$4r_{\rm in}fL_\ell$×[(182)](#grh-eq-crys-defect-all-blocks)。因此，局部贡献是相加的并且发生一次，即使当系数使用多个素数时也是如此。

<a id="grh-lem-denominator-hecke-string"></a>

**引理 10.3** (球面根). 在分裂球面位置$w\nmid\ell$，如果归一化弗罗贝尼乌斯具有特征值$1$，则一元赫克多项式有$0\le i<t_{\rm in}$的根$a_w(Nw)^i$。

*证明。* [9.1](#grh-sec-fit-galois)节的湮没多项式条件给出根$a_w$，得到$|a_w|^2=(Nw)^{r_{\rm in}}$。将根除以$(Nw)^{(r_{\rm in}+t_{\rm in}-1)/2}$，则该根具有绝对值$(Nw)^{-(t_{\rm in}-1)/2}$。在球形酉分类\[[39](#grh-bib-tadicspherical), Theorem 3.2\]中，线段以零为中心或严格按照绝对值在$0$和$1/2$之间的数字移动。其绝对值指数间隔一。移位段不包含半整数指数。因此，包含显示根的未移位段也包含指数$(t_{\rm in}-1)/2$和每个中间步骤，具有相同的单位因子。恢复尺度给出所有规定的根。 ◻

<a id="grh-lem-denominator-cofactor"></a>

**引理 10.4** (共同弗罗贝尼乌斯组上的辅因子). 使用归一化表示$T\oplus\bigoplus_{i=0}^{t_{\rm in}-1}\epsilon^{-i}$固定提升，其中$T$是扭曲的行。假设$\gamma$在分圆上是平凡的，而$T(\gamma)=sI$与$|s|_\ell=1$是无关紧要的。如果$|s^j-1|_\ell=1$对应$1\le j\le\dim T$，那么每个$g\in G_E$都有一个平移$\gamma^i g$、$0\le i\le\dim T$，以及一个开邻域，其中$\det(1-T)$是一个单位。

考虑竞争系统的有限集合，其归一化特征多项式与以最大理想为模的提升的特征多项式一致，并且每个归一化伽罗瓦矩阵都有特征值$1$。在刚刚描述的邻域中的分裂球形弗罗贝尼乌斯处，假设第[9.1](#grh-sec-fit-galois)部分的系数比较是严格模集合中每个系统的最大理想值。每个归一化的赫克多项式都有因式分解

$$
\begin{gathered}
\iota(Q_{w,x})(X)
    = A_{w,x}(X)\prod_{i=0}^{t_{\rm in}-1}(X-(Nw)^i),\\
 A_{w,x}\in\mathcal O_{\overline{\mathbf Q}_\ell}[X],
 \qquad |A_{w,x}(1)|_\ell=1 .
\end{gathered}
$$

特别是$A_{w,x}$有一个整数标量倍数，其在$1$处的值为$1$。

*证明。* $G_E$的连续表示的图像是有界的。将其应用于任何元素的正幂和负幂表明其所有特征值都是单位。令$\lambda_1,\ldots,\lambda_n$为$T(g)$的特征值。对于固定的$a$，$s^i\lambda_a$的$n+1$次约减最多有一次等于$1$，因为$s^i$次幂的约约是不同的。因此，对于某些$i$来说，没有一个等于$1$。$\gamma^i g$处的行列式是一个单位，连续性给出邻域。

在该邻域中的弗罗贝尼乌斯处，令$A_0$为$T$的特征多项式，并让$S_w$为显示的模子串因子。提升的特征多项式为$A_0S_w$，因为逆分圆特征在几何弗罗贝尼乌斯上取值$Nw$。所有根$(Nw)^i$在特征零上都是不同的。因此引理[10.3](#grh-lem-denominator-hecke-string)给出$S_w$作为$\iota(Q_{w,x})$的约数。两次系数比较得到$\|(A_{w,x}-A_0)S_w\|_{\rm G}<1$，其中高斯范数是系数的最大绝对值。对于非零多项式，按最大范数系数缩放每个多项式会产生两个非零减少。他们的乘积具有非零约简，这证明了高斯范数的乘法性。作为$\|S_w\|_{\rm G}=1$，我们得到$\|A_{w,x}-A_0\|_{\rm G}<1$。多项式$A_0$是积分，$A_0(1)$是单位。因此，$A_{w,x}$是整数，而$A_{w,x}(1)$是所要求的单位。该论证在公共弗罗贝尼乌斯集合的每个地方都有效，因为所有比较都是在那里进行的。 ◻

<a id="grh-heading-61"></a>

### 10.2 原有层上的投影

固定一个好的有限标签$c_0$和该标签上的切割的特征系统$\mathcal X$。其正交幂等写为$\mathcal P_{c_0}$。定理[F.1](#grh-thm-actual-galois-rows)和引理[10.4](#grh-lem-denominator-cofactor)给出了辅助位置上的联立根和辅因子单位。附录[E](#grh-app-first-order-return)的一阶计算为每个$\pi\in\mathcal X$生成一个多项式$f$和一个积分赫克归一化器$b_{\pi}$。产品$b_\pi f$处于理想状态。全无平方单项式的真因数上的归一化器和$f$的所有系数在$\mathcal X$上消失。写下$d_\pi$作为全单项式系数$\pi$处的值。估计有

<a id="grh-eq-main-first-order-bound"></a>

$$
v_\ell(M_g^3d_\pi)\le r_{\rm in}B_\ell .
\tag{59}
$$

相对于固定归一化器和辅助位置的数量，理想轨迹的深度可以取任意大。

选择$b_\pi$如[(191)](#grh-eq-fo-normalizer)，在每个原始级系统上非零，其中某些$U_x(\gamma)-1$是可逆的。通过那里证明的有限多项式避免，这种选择是可能的。将$P_{\mathrm{supp}}$视为有限多个非零$b_\pi$值的线性因子的乘积。那么$P_{\mathrm{supp}}(0)\ne0$，在其非零轨迹$P_{\mathrm{supp}}(b_\pi)\ne0$上，每一个$U_x(\gamma)$都有特征值$1$。

在$\ell$和有限集合的层之外选择一个素范数的分裂球面位置。将引理[10.3](#grh-lem-denominator-hecke-string)应用到带有$P_{\mathrm{supp}}(b_\pi)\ne0$的特征系统。由于多项式$H_w$是倒数，因此它在$s_w$处的值在这些特征系统上消失。

子空间$Z$在有限标号和球形赫克算子下是稳定的，因为跨越提升是本征形。良好的投影和球算子与其伴随物可交换，因此它们也保留$Z^\perp$。从分割位置测试可以看出

$$
l_b=\mathcal P_{c_0}y'_b,\qquad
  w_b=\mathcal P_{c_0}\operatorname{pr}_Zy'_b
$$

在$P_{\mathrm{supp}}(b_\pi)\ne0$的系统上具有相同的组件。确实，它们的差异在于$Z^\perp$中，而$\mathop{\mathrm{im}}\mathcal P_{c_0}\cap\ker H_w(s_w)$中的部分经检验为零。[9.1](#grh-sec-fit-galois)节中的积分标签投影给出$\iota$处的$M_g l_b$积分。

命题[E.2](#grh-prop-fo-lattice-return)现在给出辅助层格上的整算子$V'$和对角线赫克系数$s$和$V'l_b=M_g s w_b$。这个恒等式的特征为零，其右侧是原始层次上的形式。它给出了原格上的$M_g^2s w_b$积分。$s$中最上面系数相乘的分隔符就是$\pi$处的一个单位。因此$G_\pi=s\mathcal P_{c_0}|_Z$对跨特征向量作用于对角线并满足

<a id="grh-eq-operators"></a>

$$
\begin{aligned}
 v_\ell\bigl(\iota(M_g^3 G_\pi|_\pi)\bigr)&\le r_{\rm in}B_\ell,\\
 \iota\!\left(M_g^3
       \langle y_a,G_\pi\operatorname{pr}_Z y'_b\rangle\right)
      &\in\mathcal O_{\overline{\mathbf Q}_\ell}
      \qquad(1\le a,b\le d_Z).
 \end{aligned}
\tag{60}
$$

第一行中的标量表示 $\pi$ 上的特征值。在第二行中，$M_g$ 的前两个因子用于标签和返回。第三个支付原始类别总和中的稳定器订单，该订单除以 $M_g$ 除以所选素数的减少。左侧 Weyl 坐标在共轭嵌入处积分，右侧 Weyl 坐标在 $\iota$ 处积分。这给出了第二行中每个配对的完整性。

从生成特征向量中选择$Z$的基$(z_i)$，并形成算子$G_i=G_{z_i}$。设置$\gamma=r_{\rm in}B_\ell\log\ell$和$M=M_g^3$。对于每个$j$，$\iota(MG_i)|_{z_j}$的至少一个对角线条目的范数至少为$e^{-\gamma}$。存在$\iota(MG_i)$的单个积分线性组合，其范数的每个对角线条目至少为$e^{-\gamma}$。对于每个$j$，将其条目除以最大范数条目。然后，归约时所得组合的消失仅排除系数空间中超过$\overline{\mathbf F}_\ell$的一个超平面。适当超平面的有限联合不能耗尽该空间。将任何允许的系数提升到评估环。该组合的配对矩阵通过[(60)](#grh-eq-operators)积分。在基$(z_i)$中，它是左评估矩阵、组合的对角矩阵和$(\operatorname{pr}_Zy'_b)$的坐标矩阵的乘积。取行列式证明[(57)](#grh-eq-tested-det)。

<a id="grh-heading-62"></a>

### 10.3 压缩为格拉姆行列式

<a id="grh-cor-original-level-gram"></a>

**推论 10.5** (压缩后的格拉姆行列式). 令$Z=Z_{j,\xi}$为等级-$r$割，让$B\colon \mathcal T\to V$为表中给定 Weyl 产品的线性映射。该产品的挂钩整数写$h=h_j$。假设$B^*|_Z$是单射且$BB^*Z$满足[(40)](#grh-eq-fit-split-test)。还假设，对于每个嵌入$\phi\colon \mathbf C\hookrightarrow\mathbf C_\ell$，只要每个表组件中的$\zeta$的共轭坐标属于在$\phi\circ\mathrm{conj}$处传输的Weyl点阵，$B\zeta$就在$\phi$处积分。在命题[10.1](#grh-prop-original-level-denominator)的假设下，

<a id="grh-eq-compressed-gram"></a>

$$
\left|\iota\det\bigl(h\operatorname{pr}_ZBB^*|_Z\bigr)\right|_\ell
       \le\exp(d_ZrB_\ell\log\ell).
\tag{61}
$$

*证明。* 写$G$为一表分量的有理Weyl 格拉姆矩阵，$F$为其次乘积积分基的Fischer乘积矩阵$q_i$。我们回顾一下归一化$GF=hI$。如果$P$是权重最高的未成年人的产物，那么$G$的定义核就是$P(Y^{\mathsf t}X)$。单项式$X^\alpha,X^\beta$的费歇尔配对是$\delta_{\alpha\beta}\alpha!$，因此转置替换是伴随的，而$F$是积分的。这些次要产品中最高的行重空间是$P$所跨越的线。实际上，此重量的填充必须使用高度$i$的每列中的前$i$行，并按行的递增顺序依次使用。在$Y=1$处，评估仅看到这个权重，而$P(1)=1$处。因此，$P$与任意基多项式$q$的配对是$h=(P,P)_{\rm Fischer}$的$h\,q(1)$。通过转位替换，$P(Y^{\mathsf t}X)$与$q(X)$的配对为$h\,q(Y)$。比较基中的系数给出$GF=hI$。超过阿基米德个因子的乘积使用张量积配对和这些$h$个因子的乘积。

对于每个类别$c$，其酉群中的弱近似给出了理性传输$\delta_c$，将有限代表放在$\ell$上所有位置的积分图中。事实上，在那些地方，代表的逆属于指定传输的开放陪集。令$C_c$为$\delta_c$的重量作用。它保留了厄米Weyl 积，因为$G$是实数，所以它的共轭体也是如此。对于具有此类和坐标$i$的表格组件，让$f_{c,i}$只有该组件非零，具有共轭坐标$C_c^{-1}F e_i$，其中$e_i$是坐标向量。那么$B f_{c,i}$按$B$的规定性质在每$\phi$处积分。酉性和$GF=hI$给出

$$
\langle f_{c,i},\zeta\rangle
       =h\,\overline{(C_c\overline{\zeta_c})_i}.
$$

如果多个表组件使用相同的类$c$，则在每个组件中使用一个这样的函数。

泛函$\langle f_{c,i},B^*z\rangle$通过$B^*|_Z$的单射性跨越$Z^\vee$。选择$d_Z$，其行列式在$Z$的任意一个基上具有最大$\iota$-范数，并让$z_b$作为它们的对偶基。替换所选次要的行给出

$$
|\iota\langle f_{c,i},B^*z_b\rangle|_\ell\le1
$$

对于每一个原始函数。根据显示的身份，每个传输组件中的$hB^*z_b$的共轭坐标在$\iota\circ\mathrm{conj}$处是积分。因此$hBB^*z_b$在$\iota$处是积分，并且位于假设的分割检验中。

取[(57)](#grh-eq-tested-det)中的$y_a=Bf_{c_a,i_a}$和$y'_b=hBB^*z_b$。根据对偶基的定义，

$$
\langle y_a,\operatorname{pr}_Zy'_b\rangle
   =\langle f_{c_a,i_a},B^*(h\operatorname{pr}_ZBB^*z_b)\rangle
$$

是$h\operatorname{pr}_ZBB^*|_Z$的$a,b$矩阵项。取行列式给出[(61)](#grh-eq-compressed-gram)。 ◻

如果$u$是图像$Z$的提升，则将其矩阵写在$Z$的正交基中。压缩乘积的三个矩阵相乘得出

$$
\det(u^*u)\det(h\operatorname{pr}_ZBB^*|_Z)
       =h^{d_Z}\det\!\bigl((B^*u)^*(B^*u)\bigr).
$$

根据$u$和$B^*|_Z$的单射性，左边的行列式是非零的。该恒等式用于代替扭转比较中的单升体积。

<a id="grh-page-volumes"></a>

<a id="grh-sec-lower-volume"></a>

## 11 高度与余体积下界的比较

写下$B_0=\mathcal B/(mk)$和$\mathfrak U=H/(mk)$。下面有限绝对值上的素数是索引$\iota$的一部分，它贯穿素数$\ell$和域同构$\mathbf C\simeq\overline{\mathbf Q}_\ell$的所有对。这种同构扩展了数域的任何规定嵌入。事实上，这两个域在代数上都是基数闭的$2^{\aleph_0}$。在可数子域上，它们的超越度都等于$2^{\aleph_0}$，因此可数子域的规定同构通过选择超越基然后选择代数闭包来扩展。

<a id="grh-heading-64"></a>

### 11.1 适用于变化扭曲的乘积公式

对于一个族$F=(F_\iota)_\iota$，如果有$z\in\mathbf C^\times$、$A\in\mathbf R$和真实的$E_\ell$，则写$\operatorname{ht}(F)\le C$，与$\ell$处的嵌入无关，这样

<a id="grh-eq-family-height"></a>

$$
|\sigma z|\le e^A,\qquad
 |\iota(zF_\iota)|_\ell\le e^{E_\ell},\qquad
 A+\sum_{\ell<X} E_\ell\le C
\tag{62}
$$

分别对于每个$\sigma\in\operatorname{Aut}(\mathbf C)$、每个$\iota$和所有足够大的$X$。总而言之，$\ell$超过了素数。乘以见证人证明了乘积上限的可加性。将$F_\iota$替换为$\iota$中绝对值较小的数量后，同样的证人适用。特别是，可以将$\ell$的扭转质数的导体范数的积分幂免费插入到$F_\iota$中。

如果$\operatorname{ht}(1)\le C$，证人$z$是代数的。否则，$\mathbf Q(z)$可以嵌入$\overline{\mathbf Q}_2$中，而$z$映射到任意大的$2$-adic范数的超越数。这样的数字存在于$\mathbf Q_2$中，因为$\mathbf Q_2$中的每个空球都是不可数的。将这种嵌入扩展到同构与$2$处的界限相矛盾。放$K_z=\mathbf Q(z)$。通过扩展$K_z$的复数嵌入，$|\operatorname{N}_{K_z/\mathbf Q}z|$的对数除以$[K_z:\mathbf Q]$，最多为$A$。将嵌入扩展到$\overline{\mathbf Q}_\ell$，$|\cdot|_\ell$中相同范数的对数除以$[K_z:\mathbf Q]$，最多为$E_\ell$。对于$X$，超过有理范数分子和分母的质因数，这些对数之和为零。因此$C\ge0$。

<a id="grh-heading-65"></a>

### 11.2 辅助 θ 提升

设$u_{\eta,j}$为该步骤辅助等级-$r$组的好形式上步骤$j$的伴随θ 提升，字符为$\eta$。其域具有维度$D$。在辅助定形空间写下$Z_{\eta,j}=\operatorname{im}u_{\eta,j}$。这里$\eta=\vartheta^j$承载的是$\vartheta$原指挥的电平。在确定的接收器上使用类和积，在源空间上使用彼得松积。放

$$
\lambda_j(\vartheta)=\det(u_{\vartheta^j,j}^*u_{\vartheta^j,j}),
 \qquad \mathfrak z(\vartheta)=\det(\Theta_\vartheta^*\Theta_\vartheta).
$$

这些是平方体积。

对于固定的$j$，写$u_\eta=u_{\eta,j}$、$Z_\eta=Z_{\eta,j}$。

<a id="grh-sec-comparison-rallis"></a>

### 11.3 主同余层的范数

对于固定步骤$j$，让$V=I_{r+t}$为接收者，$W_j$为$r$级源，$\mathcal W_j$为$g$级的良好形式。我们使用矩阵上的残差测试来计算辅助提升的范数，并使用第二个 Schwartz 函数来隔离其积分有限贡献。相同的计算适用于规定实数类型的整个主空间。

令$Q$为$\eta$、$S=\mathcal M\cup Q$、$R=\prod_{w\in S}k_w$的支持，其中$k_w=\mathbf F_w$。在$V$上的级别写上$n=r+t$、$K_\eta$，在源上写上$J$还原为$\mathrm{GL}_r(R)$的内核。共轭位通过逆转置读取。将$r$指定坐标写入$R^n$中，写入$i$并放入

$$
g_Q=\prod_{w\in Q}|\mathrm{GL}_r(k_w)|.
$$

下面具有剩余值$F_\eta(D)$的施瓦茨函数是在远离$S\cup\bar S$的标准有限真空下读取的。在留数矩阵上，其值为

<a id="grh-eq-rallis-comparison-residue"></a>

$$
F_\eta(D)=g_Q\,\mathbf 1\bigl[
      D_w=i_w\ (w\in\mathcal M),\
      i_w^{\mathsf t}D_w=1\ (w\in Q)
                          \bigr].
\tag{63}
$$

事实上，$Q$处的原始数据具有因子$\eta_w(\det(i_w^{\mathsf t}D_w))$，扩展为零。如果$i_w^{\mathsf t}D_w$是可逆的，那么$\mathrm{GL}_r(k_w)$恰好右移一个，使得这个顶部块成为恒等式。在其指标的平移之和中，Weil 行列式特征恢复了原始因子。如果块是奇异的，则每一项都为零。平移矩阵的提升是积分的，并且在$\mathcal M$处是微不足道的。源形式在这些提升下是右不变的，因此积分后每个被加数给出相同的提升。这给出了[(63)](#grh-eq-rallis-comparison-residue)中的$g_Q$，包括$g_\varnothing=1$。该论证也适用于固定角色力量的$Q$。

用于倍增配方组

<a id="grh-eq-rallis-comparison-mass"></a>

$$
\begin{aligned}
 c_\eta&=
  \frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}
       {|R|^{nr}|\mathrm{GL}_r(R)|},\\
 \delta_\eta&=[K_{0,V}:K_\eta]\,
  \frac{g_Q^2\prod_{w\in Q}(Nw)^{tr}}{|\mathrm{GL}_r(R)|}.
 \end{aligned}
\tag{64}
$$

每个$w\in Q$处有$tr$个自由残基条目，而$\mathcal M$处没有自由残基条目，这给出了分子。每个留数矩阵在有限振子内积中都具有质量$|R|^{-nr}$，因为原始矩阵格的体积为一。支持矩阵是原始矩阵，具有相同的左逆$i_w^{\mathsf t}$模$w$。如果$D$和$Dg_w$都属于积分提升中的支撑，则两个本原矩阵的左逆表明$g_w$和$g_w^{-1}$有积分项。约简两个左逆恒等式现在给出$g_w=1\bmod w$。在该同余群上，行列式特征是微不足道的。因此，在$S\cup\bar S$外的元素积分上，[(63)](#grh-eq-rallis-comparison-residue)中数据的有限矩阵系数等于其在$J$上的平方范数，并在$J$外消失。$J$的卷是$|\mathrm{GL}_r(R)|^{-1}$，产生$c_\eta$。源主同余层包含$J$。

我们还指定了真实因素。令$\lambda_v(p)$为[5](#grh-sec-hermitian-spaces)段的有序源参数，$p$从零开始。设置$a=k+j-1$，并在接收器上将$t$添加的坐标放置在第一个$a$和最后一个$r-a$继承坐标之间。在这个编号中，双倍的接收器参数是

$$
\begin{cases}
 r-2a+2(\lambda_v(p)+w_j(v)),
                     &\text{在继承位置 }p,\\
 r-2a+t-1-2u,       &\text{在新增位置 }0\le u<t .
 \end{cases}
$$

要从两个柱形获得此列表，请对正列进行连续差值，对负列进行反向差值。第[9](#grh-sec-fit-twists)节中的剪切端点将添加的块放置在它们之间。在负列的权重中，列高$s$至$n-s$的反映将它们的总列重数添加到每个坐标。行列式指数减去该重数。余下求和望远镜所显示的参数，同普通平移$r-2a$。两个分裂字符是$\upsilon_1^{\,r-a}$和$b_\eta=\mu_j^0\eta\,\upsilon_1^{\,n/2}$。减去真空位移在每个继承位置给出一对相反的条目$2(\lambda_v(p)+w_j(v))$和$-2(\lambda_v(p)+w_j(v))$。添加的居中条目是$t-1-2u$，因为$t$是奇数。对于$p<a$、$\lambda_v(p)+w_j(v)>t/2$。在$\lambda_v(p)=h_2-w_{p+2-k}(v)$部分中，这是从$p+2-k\le j$开始的。对于$p\ge a$，有$p+2-k\ge j+1$和$w_{p+2-k}-w_j\ge h=2h_2$，所以$\lambda_v(p)+w_j(v)<-t/2$。跨越相反的符号，源间隙至少为$h$。接收者是确定的。最低的紧凑重量通过与第[7.2](#grh-sec-seesaw-projections)节中相同的真空和柱数的减去来匹配。因此，$V$上的两个 Weyl 形状的最高多项式是这两种类型的联合调和$v_j$。使用 Fischer 产品$(\overline P(\partial)Q)(0)$和真空标准一。实向量及其乘积与重量零扭曲无关。

令$e_j$为源上的最低类型系数幂等，使用已固定的真实哈尔测度。定义

$$
J_j=\int_{U(W_j)_\infty}
     \langle v_j,\omega_\infty(x,1)v_j\rangle
              \frac{\overline{e_j(x)}}{e_j(1)}\,dx .
$$

为了证明积极性，首先要在一个真实的地方工作。两个最高向量跨越相应的紧致最高线，并在振子表示和对偶离散级数中生成相同不可约紧致类型$E_0$的副本。利用紧致群上的概率 Haar，将它们的张量与第二个共轭因子求平均得到$d_0^{-1}\sum_a j_1 v_a\otimes\overline{j_2 v_a}$，其中$d_0=\dim E_0$，向量$v_a$形成正交基，$j_1,j_2$是两个紧致嵌入。混合系数积分变为两个压缩Cartan算子的乘积的迹的积分的$d_0^{-2}$倍。这些平均值是合理的，因为最低系数可在源间隙中积分，并且振荡器系数受其平方范数限制。

在正嘉当元素上，离散级数压缩为正。在该系数\[[37](#grh-bib-sunmatrixcoefficients), Theorem 6.3 and equation (26)\]的极积分中，它是最低线的紧平移的格拉姆矩阵，由正主次乘积的倒数加权。对于振荡器压缩，令$Y=Y^*$为嘉当生成器，与源签名矩阵$J_W$进行反交换。对于$Y$的特征值对$\nu,-\nu$，写$E_\nu$作为其两个光谱投影的和，写$N_\nu$作为它们的差。在 Fock 多项式上使用导出算子

$$
\begin{aligned}
A&=d\omega(Y\otimes1),&
 N&=d\omega(N_\nu\otimes1),\\
 S'&=d\omega(J_WN_\nu\otimes J_V),&
 H&=d\omega(J_WE_\nu\otimes J_V).
\end{aligned}
$$

联合谐波的降低方程为$NP=S'P$。所示矩阵相乘得出$[A,N]=0$、$[A,S']=-2\nu H$、$[A,H]=-2\nu S'$。对于费歇尔积，算子$N$是斜伴随，而$S',H$是自伴随。不同对通勤的保度算子$H_\mu$。对于降低算子$L_\nu=N_\nu-S'_\nu$，相同的矩阵乘法给出$[H_\mu,L_\nu]=-2\delta_{\mu\nu}L_\nu$，因此$H_\mu$保留它们的公共核。如果$HP=m_\nu P$，将$S'\pm H$移过$\omega(\exp(sY))$并在另一个谐波$Q$上使用$NQ=S'Q$给出

$$
\langle Q,\omega(\exp(sY))NP\rangle
       =-m_\nu\tanh(\nu s)
                     \langle Q,\omega(\exp(sY))P\rangle .
$$

对于这一举动，两个换向器特征值为$-2\nu,2\nu$，$H$消去后的系数为$-\sinh(2\nu s)/(1+\cosh(2\nu s))$。多项式向量可解析这些算子。事实上，二次创建或湮没算子的范数最多为$d$次，并且最多将其更改为$O(d+2)$次。其在固定多项式上迭代放大$C$后有界$C^q q!$。对矩阵系数进行微分并对特征值对的最后显示求和，得到从$s=0$到$s=1$的正乘数$\prod_{\nu>0}(\cosh\nu)^{-m_\nu}$。因此，振荡器压缩是正的。在恒等式处，乘积迹严格为正，并且通过连续性，其积分为正。与实位相乘得出关于$J_j$的断言。

此计算也适用于下面的不定接收者。它使用源降低方程和$J_V^2=1$，以及实际的接收器签名矩阵。对于匹配对的联合最高谐波，源系数可通过相同的间隙界限进行积分。然后，正嘉当压缩给出谐波处源幂等的严格正矩阵元素。因此，它的投影是唯一实数伙伴最低线上的非零向量。

<a id="grh-lem-comparison-rallis-injective"></a>

**引理 11.1** (辅助提升处于原来的高度). 助词θ 提升在指定实数类型的快速递减形式的完整主空间上单射。特别是每个$u_{\eta,j}$在$\mathcal W_j$上单射。在同一主空间上，类和范数对是真空系数之和$\langle\phi_0,\omega_{1,b_\eta}(g,1)\phi_0\rangle$与源平移对的总和，具有公共标量

$$
A_j\delta_\eta |R|^{-nr},
 \qquad A_j=\mathop{\mathrm{vol}}[U(V)]\,d_{\kappa_j} J_j ,
$$

其中$d_{\kappa_j}$是接收器 Weyl 表示的维度。和中的陪集是子群积分off$S\cup\bar S$的陪集，代表是支持off$S\cup\bar S$的。

*证明。* 类和下降的伴随是刚刚使用的最高多项式的θ 提升。接下来，首先在紧凑的实际接收器组上进行积分，然后在其能级的有限轨道上进行积分。对于单位最高向量，第[5](#grh-sec-hermitian-spaces)节的因子在紧积分中为$d_{\kappa_j}^{-1}$，在有限积分中为$\mathop{\mathrm{vol}}(K_\eta)=[K_{0,V}:K_\eta]^{-1}$。他们给出了标量彼得松形式和 Weyl 类和形式之间的转换。

写$f=v_j\otimes F_\eta$。对于同一对上的 Schwartz 函数$f'$，在 Weyl 转换之前将θ 提升设为$\Theta_{f'} y'$。双源是$W_j\oplus W_j^{-}$，有两种相反的厄米形式。此分裂双群的 Siegel--Weil 公式适用于收敛范围$n>2r$\[[23](#grh-bib-liuarithmetictheta), Theorem 2.1(1)\]。等价地，\[[42](#grh-bib-weilsiegel), §§51--52\]适用于单一情况，接收器全局各向异性，并且在标记分裂位处具有满秩各向同性框架。在分割坐标中，全秩框架是对$A\colon E_w^r\to E_w^n$单射和$B\colon E_w^n\to E_w^r$满射，以及格拉姆矩阵$BA$。对于克零，在第一个$r$坐标中取$A$，在下一个$r$坐标中取$B$。在任何固定的 格拉姆 矩阵中，交集$\mathop{\mathrm{im}}A\cap\ker B=A\ker(BA)$决定了如何匹配两对的$\mathop{\mathrm{im}}A$和$\ker B$。通过提升$BA$的 cokernel 的共同基础，将它们的匹配扩展为补集。这给出了$\mathrm{GL}_n(E_w)$中将一对换成另一对的基础的变化。从概率平均值返回商积分时，一乘以$\mathop{\mathrm{vol}}[U(V)]$。

要传递到相反的被加数，请选择有限单位$c_f$，并用$c_f\bar c_f=-1$来构建$W_j^{-}$。它的有限框架是$c_f$倍于$W_j$。通过共轭其振荡系数并通过$(1,c_f^{-1})$改变其参数来传输$f'$，单位相可识别共轭下的两个真空θ泛函。事实上，理性海森堡平移下的不变性决定了标量范围内的 theta 泛函。海森堡商的周期实现的均方将该标量的绝对值固定为 1，因为共轭和框架的变化保留了归一化商测量和振荡器范数。相反的分裂字符是$a_j^{-1}\upsilon_1^r,b_\eta^{-1}\upsilon_1^n$，其中$a_j=\upsilon_1^{r-a}$。在加倍过程中，两个源动作被吸收到两个测试向量中。两个接收字符相乘为$\upsilon_1^r$，即分割加倍字符。因此，传输的$f'$的θ 核是框架改变之前的$f'$的复共轭。用这个传输向量形成双张量。非图有理拉格朗日函数满足非零向量中的第一个被加数$c$。它的零项在该方向的海森堡平移下是不变的。在标记的分裂位处，选择共轭一半上的翻译。它们对矩阵实现中第一个测试的影响是与$Dc$配对的加性特征。翻译后的测试仍然支持该位置的单射矩阵。因此，在紧支撑上，$Dc$位于零邻域之外。对双矩阵坐标中足够大的紧凑加法组进行平均会终止零项下的测试。现存的拉格朗日量正是有理源等距图$\{(\delta u,-u)\}$。对于对角图，零项是自对偶测度中$f\overline{f'}$的积分。在极化图中，有理系中$(u,-u)$的对偶坐标是$(J_W^{-1}u,J_W^{-1}u)/2$。它与图形坐标的配对是原始的。因此，图计算中的傅里叶反演没有引入决定因素。坐标$c_f^{-1}$在本次计算中取消了相反的有限框架。通过$\delta$平移得到系数$\langle f',\omega_{1,b_\eta}(\delta^{-1},1)f\rangle$。

对于绝对二重积分，接收器是紧模有理点。在简化的代表上，任一测试的平移范数在源点的高度上最多以多项式增长，由高斯格界限和第[7.2](#grh-sec-seesaw-projections)节的振荡器算子界限。快速下降使得乘积在两个源点上可积，在接收商上一致。对于绝对展开，固定施瓦茨截面的绝对值的西格尔和受$s_0=(n-r)/2$处的正标量西格尔级数限制。我们可以通过恒等处非零部分的有限多个紧平移的绝对西格尔级数之和来限制恒等处的标量级数。它在紧群上的值通过紧致性和连续性覆盖该群。在两个源变量的右平移下，标量界限最多增长其高度的固定幂。事实上，西格尔高度是标准各向同性框架的外积的范数，并且可逆右平移通过其外算子范数和其逆范数的倒数范数之间的因素来改变该范数。两种快速减少的源形式使得这个主数可以在减少的代表上积分。因此，富比尼既适用于二重积分，也适用于图的展开。将变量从第二个源点更改为其与第一个源点的比率展开有理图总和并给出

<a id="grh-eq-rallis-comparison-doubling"></a>

$$
\langle\Theta_{f'}y',\Theta_f y\rangle_{\mathrm{Pet}}
 =\mathop{\mathrm{vol}}[U(V)]\int_{U(W_j)(\mathbb A)}
   \langle f',\omega_{1,b_\eta}(g,1)f\rangle
              \langle y',R(g)y\rangle_{\mathrm{Pet}}\,dg .
\tag{65}
$$

这里$R(g)y(x)=y(xg)$，两个配对在第二个条目中是线性的。

我们描述使用[(65)](#grh-eq-rallis-comparison-doubling)作为非零论证的混合测试。在共轭稳定的有限位置集合中，其中$f$为真空，将$X=(1,\omega,0)^{\mathsf t}$放入大小为$r,r,n-2r$的块中，前两个块中的每一个都是标量乘以$1_r$和$\omega\bar\omega=-1$。这样的单位$\omega$通过取分量$1,-1$而存在于分裂位处，并且通过未分支单位范数的满射性而存在于非分裂处。然后$X^*X=0$。在该有限集中选择$z$与$\bar z=-z$和$|z|_w>1$，并在接收器中取$b=1+zXX^*$。它是幺正的，有逆元$1-zXX^*$。令$Y_0$为第一个块$1_r$的帧，其余为零。将局部真空$\phi_0$替换为$\rho(Y_0)\omega(1,b)\phi_0$，缩放至与$\phi_0$原始配对。缩放是可能的。在自对偶格实现中，平移真空线上的投影在平移格上进行平均。它与真空的平方重叠是两个格交点的正相对质量。积分平移$\rho(Y_0)$固定真空。

该修改后的矩阵系数与积分源点处的原始矩阵系数一致，因为它们作用于真空线。对于非整数源矩阵，选择最大范数$>1$的条目$g_{ia}$，如果矩阵上的正确操作需要，则使用源的逆矩阵。在两个未平移向量的公共稳定格中，使用源作用在位置$(a,i)$处的单项矩阵的平移和$b$乘以$d\sigma$，其中

$$
|\sigma|_w^{-1}=\max(|z|_w,|g_{ia}|_w),\qquad d\in\mathcal O_w.
$$

它属于两个格。应用$b^{-1}$后，每列$b$将遵循$|\sigma g_{ib}|_w\le1$。应用逆源动作后，遵循$|\sigma|_w\le1$和$|\sigma z|_w\le1$。在具有$Y_0$的海森堡换向器中，剪切的恒等项是积分的。剩余的配对是$d\sigma z g_{ia}$直到一个整数单元，因为$X$的枢轴块是恒等式。其系数$d$有范数$\min(|z|_w,|g_{ia}|_w)>1$。因此，对于某些积分$d$，自对偶加性特征是不平凡的。普通格下的不变性给出了乘以该特征的系数，迫使它消失。在任何共轭对的一个地方，这个论证就足够了，而在其他地方，测试保持不变。因此，混合系数在所选有限集的源点积分上精确地截断原始系数。

如果是$\Theta_f y=0$，则将这些混合测试和$y'=y$插入[(65)](#grh-eq-rallis-comparison-doubling)中。当有限集耗尽$S\cup\bar S$之外的位置时，主导收敛将积分留在所有这些位置上的点积分上。上面计算出的尖锐残差系数给出了实积分的$c_\eta$倍。对于指定类型的源向量 Schur 正交性给出

$$
\langle y',R(x)y\rangle_{\mathrm{Pet}}
    =\frac{\overline{e_j(x)}}{e_j(1)}
         \langle y',y\rangle_{\mathrm{Pet}}
$$

在真实的点上。对于$y'=y$，得到的结果是$c_\eta J_j\|y\|_{\mathrm{Pet}}^2$，所以$y=0$。 Weyl 转换对于类和伴随词$u_{\eta,j}$给出了相同的内射性。

对于与$f'=f$的配对，将绝对收敛积分划分为$S\cup\bar S$子群积分的陪集。那里的真空贡献了陪集代表处的矩阵系数。通过该代表翻译源配对与真实投影进行交换。因此，其余因子的积分是翻译后的彼得松对的$c_\eta J_j$倍。乘以$\mathop{\mathrm{vol}}[U(V)]$和接收器转换$d_{\kappa_j}[K_{0,V}:K_\eta]$给出语句中的标量。 ◻

<a id="grh-lem-comparison-rallis-real-convolution"></a>

**推论 11.2** (一个阿基米德卷积). 对于秩$r,n$和$n>2r$的酉空间以及全局维特指数$w<n-r$的接收器，令$f=v\otimes F$。假设源是确定的或接收者是确定的，并且在标记为分裂位的本原矩阵上支持有限测试。假设测试真空关闭$S\cup\bar S$。在子群积分off$S\cup\bar S$上，设其有限矩阵系数为非零常数乘以紧开子群$J$的指示符。如果快速减小的源形式$y$与$J$不变量，则$f$提升为零，并且$k(x)=\langle v,\omega_\infty(x,1)v\rangle$可积，则

$$
\int k(x)y(gx)\,dx=0
$$

在每个源点$g$。

*证明。* [(65)](#grh-eq-rallis-comparison-doubling)的图形展开要么使用标记的分裂位处的支撑，要么使用确定源的各向异性。在后一种情况下，各向同性图到第二个源的投影是单射的，因为它的核将是第一个源的各向同性子空间。对于这种情况下的绝对可积性，源商是紧凑的。自$n-w>r$起，双对的 theta 映射将 Schwartz 函数带入接收商商的$L^1$中的\[[42](#grh-bib-weilsiegel), §51, Proposition 8\]。在此规范中它是连续的。事实上，将有限测试限制在固定的紧开支撑和不变性子群上会留下一个有限维的有限空间，因此 Schwartz 空间是 Fréchet。如果一个序列在该空间中收敛并且其 theta 函数在$L^1$中收敛，则子序列几乎处处收敛。 θ 和的逐点连续性确定了几乎处处的极限。闭图定理给出了连续性，源的紧致性为其双倍数据的平移给出了统一的$L^1$界限。人们可以在源的紧凑代表上选择相同的有限支持和不变子群。

混合试验采用真空关闭$S\cup\bar S$。这两个论点都适用于第二个论点中的任意快速递减形式$y'$。现在，穷尽截止位置即可得到$y'$与指定卷积的彼得松乘积，乘以$J$上的非零质量。卷积属于$L^2$，因为它是通过可积系数$k$进行平移的积分。快速测试表格密集在源商的$L^2$中。由此可见，卷积几乎到处都消失了。它在$y$的有界上是连续的，并且在卷积中占主导地位。哈尔测度在开子集上的正性给出了逐点相等性。 ◻

<a id="grh-sec-rank-one-height"></a>

### 11.4 秩一部分对高度的贡献

让$S_g$成为在$g$上选择的位置。对于$U(1)$中的字符$\nu$、正整数$h'$和符号$\epsilon$，输入

$$
\rho_{\nu,h',\epsilon}(\eta)=
 \frac{|L^{S_g\cup Q(\eta)}(h',(\nu\eta^\epsilon)^{-1})|}
      {|L^{S_g}(h',\nu^{-1})|}.
$$

这里在范数一赫克$L$-函数中省略了一组位置的欧拉因子。步骤$j$的三对是

$$
\begin{array}{c|c|c|c}
     &\nu & z &\epsilon\\ \hline
 0&\mu_j^0\upsilon_1^{\,j+(t-11m-1)/2}&(k+7m)/2&1\\
 +&\upsilon_1^{-m}\chi_g^{j}&m&1\\
 -&\upsilon_1^{-m/2}\chi_g^{-j}&m/2&-1 .
 \end{array}
$$

基本字符是[5](#grh-sec-hermitian-spaces)节中的$\mu_j^0=\mu^\flat (\upsilon_1^{-h}\chi_g)^j$。表中的指数是整数，因为$t$是奇数，$k,m$是偶数。赫克乘积$\Gamma_j(\eta)$是这三对的乘积

$$
\left(\prod_{w\in S_g\cup Q(\eta)}\operatorname{N}w\right)^{z^2}
 \prod_{h'=1}^z |L^{S_g\cup Q(\eta)}(h',(\nu\eta^\epsilon)^{-1})|^2.
$$

比率$\Gamma_j(\eta)/\Gamma_j(1)$是对应$\rho_{\nu,h',\epsilon}(\eta)^2$乘积的$(\operatorname{N}Q(\eta))^{\sum z^2}$倍。

对于第一对和$7m/2<h'\le(k+7m)/2$，在等级$2h'$的确定群上相关的一级提升$F_\eta$是$U(1)$的平凡特征的提升。$v$处的射流度为

$$
d_v=w_j(v)-j-(t-11m-1)/2-h'.
$$

令$F_\eta$为该提升，具有[A.4](#grh-sec-theta-period)-[A.5](#grh-sec-standard-theta-products)节中常见的真空和喷射比例。这是[9.4](#grh-sec-fit-euler-insertion)节和$P=(\nu_{j,0},h')$节的$\widetilde\Xi_{P,\eta}$。在[(51)](#grh-eq-fit-rank-one-exact-norm)中，两个商卷$\zeta_{E^+}(2h')$、标记因子、费歇尔钩、Weyl 维数和标度都与$\eta$无关。指示的范数是接收器 Weyl 类和范数。取比例给出

<a id="grh-eq-rank-one-lvalue"></a>

$$
\rho_{\nu_{j,0},h',1}(\eta)
  =\frac{\|F_\eta\|^2}{\|F_1\|^2}
       (\operatorname{N}Q(\eta))^{1-2h'} .
\tag{66}
$$

对于相同的三个产品的分支条目，使用命题[9.1](#grh-prop-fit-twists)，在长度$m/2$的行上标记$-1$，在另外两行上标记$1$。三个$\Pi$-乘积中的$z^2$导子指数均使用$\eta=\vartheta_\iota^j$的实际公共支座$Q_\iota$，因此这些幂是$\ell$-adic单位。因此，这些值范围适用于相同的$\Gamma_j(\eta)/\Gamma_j(1)=|\gamma_\eta|^2$，其中$\gamma_\eta=\overline{\kappa_1/\kappa_\eta}$是定理[11.10](#grh-thm-actual-comparison-forms)的标量。

为了精确指定所需的比较，输入$N_g=|\operatorname{Cl}_{S_g}(U(1))|$，即在主同余层设置的一级类的大小，并输入

$$
F_\ell^0=\sum_{v\in\Phi}P_\ell(w(v),v).
$$

等级$12$核中一个导数的下界及其与$F_\eta$的比较提供了一个非零$p_0\in\mathbf C$，与嵌入无关，对所有$\sigma$而言，$|\sigma p_0|\le e^{B_0}$。他们为每个嵌入$\phi\colon \mathbf C\hookrightarrow\mathbf C_\ell$给出了测试表格$\Xi_\phi$，令人满意

<a id="grh-eq-rank-one-depth-test"></a>

$$
|\phi(p_0)|_\ell\ell^{-F_\ell^0}
 \le
 \left|\phi\left(
 \frac{N_g^2\langle\Xi_\phi,F_\eta\rangle}
      {\rho_2(\eta)}\right)\right|_\ell .
\tag{67}
$$

这里$\eta=\vartheta_\iota^j$和$\rho_2$是在所选位置处具有剩余字符$\omega$的四阶权重零提升的比率。[(67)](#grh-eq-rank-one-depth-test)中的每个测试形式在$\ell$以上的所有嵌入中都是积分的，并且满足$\mathbf CF_\eta$行的分割测试。

在所有这些不平等中，相同的$p_0$的出现是至关重要的。等级$12$核中使用的系数是每个$v$处的$d_v$次泰勒系数，乘以与提升相同的周期尺度中的$\prod_v d_v!$。其下限是根据共轭尺寸最多$\exp(fmb/k)$的标量$t_0\ne0$来测量的。要选择公共标量，请输入$c=\lceil60b/k\rceil$和

$$
D_v=\prod_{i=1}^c(\max(d_v-c,0)+i)^2 .
$$

令$T_0$为等级$12$的缩放真空的非零值，实际坐标为零。高斯分布是一，有限真空不为零。采取$t_0=g^{24f}T_0\prod_v D_v$。[A.6](#grh-sec-arch-theta-conjugates)节中归一化 CM theta 值的乘积将$\log|\sigma(T_0)|$与$C_d(12N_1+1)^2$限制在一起。$D_v$的乘积的对数以$2fc\log(1+\max_v d_v+c)$为界。由于$d_v=O(b)$和$\log b=o(m)$，这些边界和标记的质数大小给出了大$x$的$\log|\sigma(t_0)|\le fmb/k$。

令$\mathcal A=R[[\phi]]$为 CM 曲线的整形式函数，以对数坐标表示。在非分裂素数$p$处，使用引理[A.2](#grh-lem-cm-nonsplit-parameter)的参数$\varpi$和$v_p(\varpi)=\rho_p$。对于$n\ge0$，用$C_n$表示$|n![X^n]G|_p$与$G\in\mathcal A$的最大值除以$p^{(\rho_p-1/(p-1))n}$。最大值存在。只有$\phi^i$和$0\le i\le n$的幂才能贡献$n$次，并且积分组合的系数至多是各个系数中的最大值。整形式加法定律将$G(X+Y)$放入$R[[\phi(X),\phi(Y)]]$中。将$X^nY^{n'}$的系数乘以$n!n'!$得到$C_{n+n'}\le C_n C_{n'}$。如果一些$C_n<1$代表$n>0$，则$C_j\to0$，将$j$写为$n$的倍数加上有界余数。在参数构造中，$S(X)=T(\varpi X)/\varpi$和$T\in\mathcal A$。勒让德的阶乘恒等式给出$|[X^j]S|_p\le p^{\rho_p}C_j$。约简$\overline S$将是一个多项式。但是$\overline S-\overline S^{p^e}=X$乘[(106)](#grh-eq-cm-parameter-congruence)，这对于多项式来说是不可能的。因此，对于每个$n$，整形式函数具有至少$p^{(\rho_p-1/(p-1))n}$的绝对值的$n$阶导数。在分裂素数处输入$\rho_p=1/(p-1)$。$\mathcal O_K\otimes\mathbf Z_p$的两个幂等延伸到好模型的$p$幂挠率。正切空间为零的因子是 étale，Weil 配对将另一个与它的 Cartier 对偶识别在一起。在完整的未分支扩展上，étale 因子是恒定的，因此连接的形式群是乘法的。在对数坐标中，其乘法参数为$\exp(uX)-1$和$u$一个单位，因为这两个参数在整形式坐标中都有单位线性项。其$n$次导数的绝对值为$n\ge1$一； $n=0$使用常数函数。

<a id="grh-heading-68"></a>

##### 选择弗罗贝尼乌斯对。

输入$n_\sigma=d_\sigma$、$w_H=a/x$、$w_L=a/x_1$、$F_\sigma=P_p(w(\sigma),\sigma)$。度数满足$w(\sigma)\le n_\sigma\le w(\sigma)+x^{42}\le2b$。写$T_j\sigma=[-p^j]\sigma$。我们选择$y_\sigma\ge0$，并且每当$y_\sigma>0$时，在惰性$p$处选择一个奇数$i_\sigma$，这样

<a id="grh-eq-rank-one-pair-capacity"></a>

$$
p^{i_\tau}y_\tau+
       \sum_{T_{i_\sigma}\sigma=\tau}y_\sigma\le n_\tau.
\tag{68}
$$

在每个使用的目标$T_{i_\sigma}\sigma$处，拥有$y_\tau>0$和$j$个奇数的伙伴$T_j\tau$不能拥有$j<i_\sigma$。

对于$p>k$，非分裂素数对于大的$x$是惰性的。使用$i_\sigma=1$，放入$m_\sigma=(n_\sigma-c)_+$，取出

$$
y_\sigma=\min\{n_{T_1\sigma},\lfloor m_\sigma/p\rfloor\}.
$$

整数$c=\lceil60b/k\rceil$至少是$x^{42}$、$\lfloor m_\sigma/p\rfloor\le c$。因此，每个带有$n_\sigma\ge c$的来源都为传入的贡献留出了空间。在$n_\sigma<c$处没有传出贡献，并且传入贡献上限为$n_\sigma$。这就证明了[(68)](#grh-eq-rank-one-pair-capacity)。定义$\sqrt{D_\sigma}$的$c$个连续正整数的乘积可以被$c!$整除，即整数二项式系数。当$n_\sigma\ge c$我们有

$$
v_p(n_\sigma!)\le
 \lfloor m_\sigma/p\rfloor+v_p(D_\sigma)
$$

通过拆分最后的$c$个因素并使用$v_p(m_\sigma!)=\lfloor m_\sigma/p\rfloor+ v_p(\lfloor m_\sigma/p\rfloor!)$。从$n_\sigma!\mid c!$之后，同样的界限在$n_\sigma<c$处成立。如$m_\sigma\le w(\sigma)$，减去$y_\sigma$得到

<a id="grh-eq-rank-one-pair-large"></a>

$$
v_p(n_\sigma!)-y_\sigma
             \le F_\sigma+v_p(D_\sigma).
\tag{69}
$$

对$p\le k$，若$p$为惰性素数，记$T=[-p]$。当$\sigma$和$T^j\sigma$均位于$B$中，且$j<s$并满足$j$为正奇数时，从前者向后者连一条边。每个位至多有一条出边和一条入边，且不存在两条首尾相接的边。为说明这一点，先证$T\bmod 2^s$的阶大于$2s$。具体而言，对奇数$p$及$1\le h\le2s$，先将奇数次幂因式分解，再反复应用平方恒等式，可知$(-p)^h-1$在$2$处的赋值至多等于$p^2-1$的赋值加上$\log_2(2s)$。因此，若$2^s$整除前者，就有$2^s\le (p^2-1)2s$，与$p\le k=O(x^5)$和$2^s\ge x^{11}$矛盾。长度不同的两条出边、从共同终点反向读取的两条入边，或两条首尾相接的边，都会给出[(15)](#grh-eq-three-place)中的三元组。在最后一种情形，两个指数分别为第一条边的长度与两条边长度之和。由此得到的阶的界将与刚证明的界矛盾。在分歧素数$d$处，正指数下不存在一对厚位，因为$d^2\equiv1\bmod q_0$，且幂的两个剩余类$1,d$均不等于$-1\bmod q_0$。

取$i_\sigma$为唯一出边的长度，$y_\sigma=\lfloor n_\sigma/ p^{i_\sigma}\rfloor$为。在没有边缘的情况下设置$y_\sigma=0$。传入贡献最多为$2b/p$，小于$w_H$；它的目标没有传出边缘。这证明了[(68)](#grh-eq-rank-one-pair-capacity)以及本例中的无短合伙人性质。对于指数$e<s$，$n_\sigma/p^e$和$(w(\sigma)/p^e-w(T_e\sigma))_+$之间的差，在所选边缘处减去$y_\sigma$后，最多为$2w_L+1$。对于薄源，它以$n_\sigma/p^e$为界，对于薄目标，以$x^{42}+w_L$为界，而对于一对厚位置，则以底函数的误差为界。尺度范围给出$2w_L+1\le c/(2p\,2^e)$。对于$e\ge s$，可以直接用$n_\sigma/p^e\le c/(2p\,2^e)$，使用$p\ge13$，$4^s\ge k$，$n_\sigma\le2b$来限制差异。对所得几何边界求和并使用

$$
\frac{1-\chi_d(p)}2
 \sum_{\substack{e\ge1\\ e\ {\rm odd}\ {\rm or}\ p=d}}p^{-e}
       =\frac1{p-1}-\rho_p
$$

给出$(1/(p-1)-\rho_p)n_\sigma-y_\sigma\le F_\sigma+c/p$。最后$v_p(D_\sigma)\ge2\lfloor c/p\rfloor$和$c/p\ge4b_2+2$贯穿$p\le k$。因此

<a id="grh-eq-rank-one-pair-small"></a>

$$
\left(\frac1{p-1}-\rho_p\right)n_\sigma+4b_2-y_\sigma
            \le F_\sigma+v_p(D_\sigma).
\tag{70}
$$

<a id="grh-heading-69"></a>

##### theta 系数的乘积。

使用$I$-格和[A.5](#grh-sec-standard-theta-products)部分的块。对于取一次$\zeta$的所有幂的块，它们的对角权重是$N_1$，对于每个$\ell\mid N_1$的块，它们的对角权重是$C_\ell$。输入$C=\sum_{\ell\mid N_1}C_\ell$和$R_0=3\sum_v d_v$。对于每个$p\mid N_1$，$C\bmod p$中除$C_p\equiv m_p$之外的所有项都消失，因此$\gcd(N_1,C)=1$。$g$的大小给出$g-R_0(N_1+C)\ge(N_1-1)(C-1)$，因为$C$受$N_1,d$、$R_0\le6fb$和$g\ge b^{20}$中的固定多项式限制。每个至少$(N_1-1)(C-1)$的整数都是$A_1N_1+A_2C$和$A_1,A_2\ge0$的形式。确实选择$0\le A_2<N_1$作为余数模$N_1$； $N_1$的剩余倍数严格大于$-N_1$。拿走$R_0+A_1$份力量块和$R_0+A_2$份每个$\ell$块。框架的权重为$g$，每个索引行的重数为$c_i\ge R_0$。

在给定的有限嵌入下，系数$\iota(s_1\overline{v(w_i)})$通过选择$I$而积分。对于以下选定的行，它们的单位条件完全相同$v$。若$\alpha$为感应处的单位，则取$w_i=1$。否则$p\mid N_1$，所有权重嵌入都位于$K$处，其中$C_0$是非单位。在$p$块中使用$j=0,k=1,i=0$，得到$t_0'(1-\eta_p)/p^{v_p(N_1)}$。这里$t_0'$是一个单位，分圆差的估价抵消了$(1-\eta_p)/p^{v_p(N_1)}$的估价。$s_1$的范数是这些嵌入处不同的范数，因此这一行在$v$处都有单位系数。将线性形式写成$L_i=\sum_v L_{iv}X_v$，加上$L_{iv}=\iota(s_1\overline{v(w_i)})$，并写上$\Theta=\prod_i\theta(L_i)^{c_i}$。令$M(\alpha)$为$\Theta\prod_i\phi(L_i)^{e_i}$中$\alpha$处系数的最大范数，其中$\sum_i e_i\le|\alpha|$。只有这些力量才能在$\alpha$做出贡献。因此$\phi(L_i)$中任何积分级数的系数乘以$\Theta$，都以$M(\alpha)$为界。

对于$\Theta^{-1}$，根据整数四方表示和紧致性，选择$a_1,\ldots,a_4\in\mathbf Z_p$和$\sum a_j^2=-2$。函数$\exp(a_j^2 L(z)-L(a_jz))$是形式积分单位，其中$\theta=\exp(-L)$，通过[(105)](#grh-eq-cm-translate-integrality)和积分$a_j$的系数连续性。他们的产品是$\theta(z)^2\prod_j\theta(a_jz)$。因此，倒数$\Theta^{-1}$作为形式单位的整数因子乘以$\phi(L_i)$，乘以$\Theta(X)$，乘以四个级数$\Theta(a_j X)$。卷积的非阿基米德三角不等式现在将$\Theta^{-1}$的$\alpha$处的任何系数限制为某些分裂$\sum_j\alpha_j=\alpha$的五个$M(\alpha_j)$的乘积。同样，通过乘以和消去$\Theta$和$\Theta^{-1}$，$\phi(L_i)$中的积分级数的系数承认六部分界限。

在非分割$p$处，设置

$$
\tau_v=\sum_{T_{i_\sigma}\sigma=v} y_\sigma,\qquad
  (\mathbf b_{\mathrm{jet}})_v=p^{i_v}y_v+\tau_v ,
$$

当$y_v=0$时第一项解释为零。使用$F(X)=\Theta(\varpi X)$。如果有$y_v>0$，素数是惰性的，$F=\exp(\kappa\Psi)V$与$V$是一个整数单位级数，$v_p(\kappa)=1/(p-1)-1$，由范式和引理[A.3](#grh-lem-coupling)。每$v$处对变量$X_v$应用$\tau_v$个导数。在每次求导时，如果去除标量幂后的前一个表达式为$QF$，则将新表达式除以$\kappa$。多项式级数因子变为

$$
(\partial_v\Psi) Q+\kappa^{-1}
                  \bigl(\partial_v Q+Q\,\partial_v V/V\bigr).
$$

因为$p\ge13$、$\kappa^{-1}$减为零。赋予活跃变量，具有$y_\sigma>0$的权重为1，其他变量权重为$p^{\max i_\sigma}$，其中最大的占据活跃变量。对于$(\sigma,i_\sigma)$规定的每个导数，其第一个因子的约简具有唯一的$X_\sigma$上的指数$p^{i_\sigma}$和单位系数的最低项。事实上，其他活跃伙伴具有严格更大的奇数指数，并且权重排除了不活跃变量。因此，所得的$Q$的单位系数为$\mathbf b_{\mathrm{jet}}-\tau$。如果都是$y_v=0$，则使用$\tau=\mathbf b_{\mathrm{jet}}=0$和$Q=1$。

自$Q=(QF)F^{-1}$以来，存在$\beta,\gamma$和$\beta+\gamma=\mathbf b_{\mathrm{jet}}-\tau$，其中两个对应系数范数的乘积至少为1。差异身份产生

$$
|[X^{\beta+\tau}]F|_p\,|[X^\gamma]F^{-1}|_p
 \ge |\kappa|_p^{|\tau|}
       \prod_v \frac{|\beta_v!|_p}{|(\beta_v+\tau_v)!|_p}
 \ge p^{(1-1/(p-1))|\tau|+\sum_v v_p(\tau_v!)} .
$$

这里$\tau=0$处的公式没有使用$\kappa$；最后一个不等式使用积分二项式系数。取消缩放有助于$p^{\rho_p |\mathbf b_{\mathrm{jet}}|}$。$\Theta$的一因素界限和$\Theta^{-1}$的五因素界限给出了六个$M$因素，总多度$\mathbf b_{\mathrm{jet}}$和至少该乘积范数。

对于任意残差度数$u$的向量，将阶数$|u|$的一变量导数见证代入单位系数的框行上。多项式系数给出了精确的范数$\left|\frac{(|u|)!}{\prod_v u_v!}\right|_p$。这个整形式函数的六部分界至少给出一个乘积

$$
p^{(\rho_p-1/(p-1))|u|+\sum_v v_p(u_v!)} .
$$

在分裂素数处取$u=n$并附加六个常数项。在非分裂$p\le k$处取$u=n-\mathbf b_{\mathrm{jet}}$，经[(68)](#grh-eq-rank-one-pair-capacity)允许。自$u_v,\tau_v\le2b$和$2+\log_2(2b)\le2b_2$以来，勒让德公式在$\tau_v$和$u_v$处的阶乘在每个参数处最多损失$2b_2$。组合指数至少为$|\tau|+\rho_p|n|-4fb_2$。通过[(70)](#grh-eq-rank-one-pair-small)和$v_p(n_v!)\le n_v/(p-1)$，这至少是$\sum_v(v_p(n_v!)-F_v-v_p(D_v))$。

在惰性的非分裂$p>k$处，使用剩余度数处的框架矩阵的积分左逆。条目$R_{vi}=c_i\iota(\bar s_1\,v(w_i))$是积分，并且框架恒等式给出$RL=\iota(s_1\bar s_1 g)I$，自$p\nmid gN_1$以来的单位标量。如$\phi'(0)=1$，将$\phi(L_i)$与这个左逆相结合，给出每个$v$具有线性部分$X_v$的级数。它们的剩余度数的乘积指定了系数一的最低单项式。六部分界限为这些学位提供了至少一个乘积。前六部分自$|\mathbf b_{\mathrm{jet}}|=(p+1)|\tau|$以来至少具有$|\tau|$的指数。现在[(69)](#grh-eq-rank-one-pair-large)给出了与上面相同的界限。在所有情况下，选择的十二个$M(\alpha_j)$与$\sum_j\alpha_j=n$的乘积至少为

<a id="grh-eq-rank-one-twelve-norm"></a>

$$
p^{-F_p^0-\sum_v v_p(D_v)+\sum_v v_p(d_v!)}.
\tag{71}
$$

<a id="grh-heading-70"></a>

##### 指标系数。

对于十二个因子中的每一个，选择实现 $M(\alpha_j)$ 的幂 $e_{ij}$ 并使用框架行 $i$、列 $j$ 处的部分 $\theta^{\,c_i-3e_{ij}}(\phi\theta^3)^{e_{ij}}$。从$3e_{ij}\le c_i$开始，它的度数为$c_i$。截面 [A.5](#grh-sec-standard-theta-products) 的格和 θ 群构造适用于这些截面，并用 $\overline{\pi_g}$ 代替标量格尺度。在每一行中，jet 重新缩放之前的参数是 $\Omega_0\sum_v\overline{v(w_i)}X_{v,j}/ (A_*\overline{\pi_g})$。框架恒等式给出了自 $\pi_g\overline{\pi_g}=g$ 以来的真实埃尔米特乘数，迹配对将此参数的格位移放入 $\Lambda$ 中。因此，乘积是有限向量 $F^\sharp$ 的 theta 函数。根据单项式截面的积分扭转界限，其转换值在每个有限嵌入时最多具有范数 1。在比例 $\overline{\pi_g}c_{\rm jet}$ 中，jet 参数是 $L_i(X_{\cdot,j})$。$\gamma_{v,j}=(\alpha_j)_v$ 的系数 $\lambda(F^\sharp)$ 是十二个系数的乘积，因为列变量是不相交的。特别是$\sum_j\gamma_{v,j}=d_v$。

对于有限平均写$\Gamma=\{\xi\in E^{12}:\alpha^{-1}\xi\text{ 为有限整扩张}\}$。在[A.4](#grh-sec-theta-period)--[A.5](#grh-sec-standard-theta-products)段的阿基米德坐标中，放入

$$
\iota_\infty(\xi)=A_*\bigl(v(\xi_c)\bigr)_{v\in\Phi,\,1\le c\le12},
 \qquad \mathcal L=-\iota_\infty(\overline{\pi_g}\Gamma).
$$

有限迹配对的自对偶性给出了代表每个双格平移的有限完整性条件$\pi_g\alpha^{-1}\xi$积分。它还给出$g\mathcal L^\vee\subseteq\mathcal L$。有限正交性计算使用阶数为$g^{24f}$的$\mathcal L^\vee/g\mathcal L^\vee$，因为实格具有阶$24f$。将系数泛函$\lambda$应用于真空，以该恒等式进行平移，在定义$T_0$的有限点处进行评估，然后乘以$\kappa_0^{12}$。$F^\sharp$每个翻译值的范数最多为1。系数侧的重数是有限 theta 空间的维数，是一个整数。允许的真空平移是模数$(\overline{\pi_g})$处的指标之和，具有单位相因子，通过有限加性特征展开。因此

$$
|\iota(g^{24f}T_0\lambda(F^\sharp))|_p
 \le
 \max_{x_0}|\iota(\kappa_0^{12}\lambda(\mathbf1_{x_0}))|_p ,
$$

其中指标被读取为该模数下所有残渣柱上的有限真空数据。乘以$\prod_v d_v!$并使用[(71)](#grh-eq-rank-one-twelve-norm)在每次嵌入时给出相同的非零标量$t_0$，但有损失$p^{-F_p^0}$。对于外尔配对，指数为$\gamma$的单项式具有乘数$\prod_v d_v!/\prod_{v,j}\gamma_{v,j}!$，因为射流配对本身贡献$\prod_{v,j}\gamma_{v,j}!$。

对一级类集上的结果系数进行平均，得到一个特征，其傅里叶系数至少具有原始的$\ell$-adic 大小。事实上，归一化傅里叶系数的总和恢复了原始值。该类别的每个角色都延伸为一个驯服角色，其允许的支持超过$g$。在与$2h'$级的比较中，内核将确定的坐标分割为$12,4,4,2h'-20$级的块。最后两个块的归一化赫克值是在平凡的扭曲处获取的，具有残差字符$\omega$的四级块贡献$\rho_2(\eta)$。对于两个平凡扭曲因子，将它们在有限驯服字符组的字符处的归一化值写为$a(\chi),b(\chi)$。若傅里叶系数采用$\chi_0$，则

$$
\prod_\chi a(\chi)b(\chi_0\chi^{-1})
   =\left(\prod_\chi a(\chi)\right)\left(\prod_\chi b(\chi)\right).
$$

至少一项的绝对值至少是固定嵌入处的几何平均值的绝对值。因此，$p_0$可以选择为$t_0$乘以$1$处的归一化四阶值，并且是该固定乘积的适当根。该根的每个共轭的大小和归一化平坦值的大小都受到因子中相应最大值的限制。在[(67)](#grh-eq-rank-one-depth-test)中，从三个块到更大群上的整形式的过渡使用了它们核的乘积的附加恒等式。功效$N_g^2$来自于对附加项和$U(1)$上的平均值进行归一化。

该行的第一级分母估计成本为 $B_\ell\log\ell$。它还将两个此类测试的配对与 $N_g\operatorname{pr}_{\mathbf CF_\eta}$ 结合起来。对于此版本，取 $N_g$ 初始类代表对中心翻译的正确测试总和，以及每个翻译上中心字符的反转。可以在$\ell$上面的积分图中选择代表。这些图表中的中心翻译保留了 Weyl 格、良好幂等性和 Hecke 测试。总和由$N_g$在线上作用并留下正确的测试积分。因此，一级估计对总和应用一次。

将[(67)](#grh-eq-rank-one-depth-test)应用于$\iota$和$\iota\circ c$，并将该配对应用于两个结果向量。由于到直线的投影有矩阵$F_\eta F_\eta^*/\|F_\eta\|^2$，局部下界的乘积给出

$$
\left|\iota\left(
  p_0\overline{p_0}\frac{\rho_2(\eta)^2}{N_g^3\|F_\eta\|^2}
 \right)\right|_\ell
 \le \exp\{(B_\ell+2F_\ell^0)\log\ell\}.
$$

这两个测试在两个嵌入中都是不可或缺的。左侧检验中系数的共轭提供了配对中的第二个整结构。$\rho_2(\eta)^2/(N_g^3\|F_\eta\|^2)$的高度最多为$3B_0+\sum_v P(w(v),v)$：以$p_0\overline{p_0}$为见证，$\sum_\ell B_\ell\log\ell\le B_0$，$2\sum_\ell F_\ell^0\log\ell=\sum_v P(w(v),v)$。

<a id="grh-heading-71"></a>

##### 未扭曲范数的共轭。

固定半排$h'\ge2$并放入$n=2h'$。本段中$P=(\nu,h')$未扭曲，$d_v=c_P(v)-h'$、$b_P=\sum_v d_v$、$F_P=\widetilde\Xi_{P,1}$。标记集$S_g=\mathcal M$和等级决定了两个有限级别。源电平在标记处为主，接收电平以每个标记处为模固定$e_1$。根据[9.4](#grh-sec-fit-euler-insertion)节的定义，有限基准$\varphi_{\mathcal M}$是具有分裂薛定谔因子$\Psi(X)=\prod_{w\in\mathcal M}1_{X_w\in e_1+\mathfrak p_w\mathcal O_w^n}$的标准真空。源和接收器类权重是相应稳定器阶数的倒数。特别是水平、这些权重和有限数据独立于$\nu$和射流角度。

令$\sigma$固定$K$，将$\sigma'=c\sigma c$作为复共轭$c$，并令$p$为$p(v)=\sigma\circ v$给定的$\Phi$的排列。恒等式$c(v(x))=v(\bar x)$在$E$上给出$\sigma'\circ v=\sigma\circ v$。对于$U(1)$的有限点$u$，读$\nu(u)$，无限分量等于一。在有限源类群中，一个幂$u^N$有代表性的$a_f k$，其中主同余层$a\in E^\times$、$a\bar a=1$、$k$。因此$\nu(u)^N=\prod_v v(a)^{c_P(v)}$。每个$\sigma(v(a))$的绝对值都是一，因为$a\bar a=1$。因此

$$
|\sigma(\nu(u))|=1,\qquad
 \sigma'(\nu(u))=\overline{\sigma(\nu(u)^{-1})}
                =\sigma(\nu(u)).
$$

同样的等式也适用于残基单元上的驯服值。通过这个有限部分和权重为$-c_P(p^{-1}(v))$的阿基米德字符定义$\nu^\sigma$。通过将$\sigma$应用于该点上的旧有限部分和阿基米德部分之间的关系，它在每个有理范数点上的值为 1。其有限部分具有相同的无枝处和共轭驯化特征。因此$\sigma$和$\sigma'$在相同的有限水平上给出相同的对$P^\sigma=(\nu^\sigma,h')$。让$\Xi^\sigma=\Xi_{P^\sigma,1}$，让$P_p$通过将$v$处的因子发送到$p(v)$处的因子来重新索引Weyl坐标。

对于$\tau\in\{\sigma,\sigma'\}$，请使用$\operatorname{Hom}(I_1,I_n)$中附录[A.6](#grh-sec-arch-theta-conjugates)中的地图$L_\tau$和比例尺$t_\tau$。写下$b_\tau=z_\tau a_\tau$，其中$z_\tau\bar z_\tau=1$和$a_\tau\in\widehat{\mathcal O}_E^\times$。在其共轭处选择$w\in\mathcal M$和$a_{\tau,\bar w}=(b_\tau\bar b_\tau)_{\bar w}$处的$a_{\tau,w}=1$。这是可能的，因为标记的位置与其共轭不相交。在其他地方使用该附录的单位范数分解。然后

$$
L_\tau\varphi_{\mathcal M}
    =l_\tau\,\omega(z_\tau I_n)\varphi_{\mathcal M},
 \qquad l_\tau\ne0 .
$$

事实上，在标记位置处的积分框上，通过有限加性傅里叶反演将$e_1$的指示符以标记素数为模展开。以这些素数为模的盒子的特征具有在其共轭处支持的$y$的$\psi_0(\bar y\cdot X)$形式，其中$\psi_0$是导子$\widehat{\mathcal O}_E$在整格坐标中的有限加性特征。其因子在真空上展开命名$\rho_f(y)$。应用$L_\tau$并将$\omega(z_\tau I_n)$移出后，新的运算符为$\rho_f(a_\tau y)$。由于标记处为$a_{\tau,w}=1$，因此其在方框上的相位为$\psi_0(b_\tau\bar b_\tau\,\bar y\cdot X) =\tau(\psi_0(\bar y\cdot X))$。傅里叶系数由相同的$\tau$共轭。它们的总和重建了原始的零一指标。这给出了真空标量$l_\tau$的显示恒等式，该恒等式仅取决于等级、标记集和$\tau$。

将$R_{\tau,q}(M)=\tau(\Delta_q(M))/\Delta_q(M)$写为阶$q$中有限Weil乘子的比率。附录[A.6](#grh-sec-arch-theta-conjugates)和$L_\tau\ne0$的关系通过两次应用该关系并使用$\omega$的表示法得到$R_{\tau,n}(MM')=R_{\tau,n}(M)R_{\tau,n}(M')$。对于有限范数一标量$u$，选择伊代尔$a$和$a\widehat{\mathcal O}_E=\widehat{\mathcal O}_E\cap u^{-1}\widehat{\mathcal O}_E$。$ua$和$\bar a$的理想是相等的。事实上，他们的$w$估值都是$\max(0,v_w(u))$。因此，利用$\chi_f$的有限单位不变性和$u$的范数条件，乘法公式给出$\overline{\Delta_1(u)}=\upsilon_1(u)\Delta_1(u)$。由于$\Delta_1(u)\overline{\Delta_1(u)}$是有理格指数，这也给出

$$
R_{\tau,1}(u^{-1})^2
   =\frac{\tau(\upsilon_1(u))}{\upsilon_1(u)} .
$$

对于有限源点和接收点$u,h$，输入$A(u,h)=hu^{-1}$。定义$A(u,1)$的乘数的格交集是$n$一级交集的乘积。因此

$$
R_{\tau,n}(A(u,1))=R_{\tau,1}(u^{-1})^n.
$$

对于$\beta=\nu\upsilon_1^{h'}$和$\beta^\sigma=\nu^\sigma\upsilon_1^{h'}$，这给出

$$
\tau(\beta(u)^{-1})R_{\tau,n}(A(u,1))
  = \tau(\nu(u))^{-1}\tau(\upsilon_1(u))^{-h'}
         \left(\frac{\tau(\upsilon_1(u))}{\upsilon_1(u)}
               \right)^{h'}
  =\beta^\sigma(u)^{-1}.
$$

未缩放的提升将 Weyl jet 应用于具有项的源类总和

$$
\beta(u)^{-1}\,\omega(A(u,h))\varphi_{\mathcal M}.
$$

射流泛函在泰勒级数中具有多个有理系数$(d_v)_v$。事实上，它的坐标多项式是对列变量求值的单行 Schur 矩阵的条目，每个泰勒系数都乘以它的多索引阶乘。因此，在重新索引后，喷射比例的变化会产生影响$t_\tau^{b_P}$$P_p$。由刚才证明的有限恒等式，共轭被数采用$\omega(A(u,h))\omega(z_\tau I_n) =\omega(A(uz_\tau^{-1},h))$。将$u$更改为$uz_\tau^{-1}$会根据源类的权重进行排列，因为$U(1)$是交换矩阵，并且此转换保留了它们的稳定子。则分裂因子满足$\beta^\sigma(u)^{-1} =\beta^\sigma(z_\tau)^{-1} \beta^\sigma(uz_\tau^{-1})^{-1}$。因此，在每个有限接收点$h$处，完整源和的恒等式为

$$
P_p\,\tau\big((c_{\rm jet}^{b_P}\Xi_{P,1})(h)\big)
 = \lambda_\tau(P)R_{\tau,n}(h)\Xi^\sigma(h),\qquad
 \lambda_\tau(P)=t_\tau^{b_P}l_\tau\beta^\sigma(z_\tau)^{-1}.
$$

让$G_{\mathbf d}$表示这些权重的有理 Weyl 格拉姆 矩阵。排列$P_p$将其带到$\Xi^\sigma$的格拉姆矩阵，因为后者是相同局部韦伊格拉姆矩阵按排列顺序的张量积。对于$U_P=c_{\rm jet}^{b_P}\Xi_{P,1}$，共轭范数是混合接收器类别之和

$$
\sigma(\|U_P\|^2)=
  \sum_{[h]}\frac{1}{a_{[h]}}\,
     \overline{\sigma'(U_P(h))}^{\,T}
       G_{\mathbf d}\,\sigma(U_P(h)).
$$

这里$a_{[h]}$是接收器类稳定器阶数。两个 Weil 因子在每个$h$处抵消：

$$
R_{\sigma,n}(h)\overline{R_{\sigma',n}(h)}
  =\frac{\sigma(\Delta_n(h)\overline{\Delta_n(h)})}
         {\Delta_n(h)\overline{\Delta_n(h)}}=1 .
$$

因此班级总和是

$$
\overline{\lambda_{\sigma'}(P)}\lambda_\sigma(P)\|\Xi^\sigma\|^2.
$$

利用$F_P=\kappa_0^n\bar\pi_g^{\,b_P}U_P$、$\pi_g\bar\pi_g=g$、$|t_\tau|^2=\Omega^{-1}$，我们得到

$$
|\sigma(\|F_P\|^2)|
  = |\sigma((\kappa_0\bar\kappa_0)^n)|\,
     |l_{\sigma'}l_\sigma|\,(g/\Omega)^{b_P}
      \|\Xi^\sigma\|^2 .
$$

以空捻模数应用[(51)](#grh-eq-fit-rank-one-exact-norm)至$\Xi^\sigma$。当标记位置上的驯服字符微不足道时，该计算也使用相同的标记指示符，因为本地源子组在那里减少到一个。该公式中的商体积、zeta 因子和标记因子仅取决于公共等级和标记集。挂钩产品为$\prod_v d_v!$。有了$d_c=\prod_v\binom{n+d_v-1}{d_v}$，得到的恒等式是

$$
\log|\sigma(\|F_P\|^2)|
   = C_{\sigma,n}+\sum_v J(d_v)
      +\log d_c+\log L^{\mathcal M}(h',(\nu^\sigma)^{-1}),
$$

与所有这些对共有的$C_{\sigma,n}$。根据[9.4](#grh-sec-fit-euler-insertion)节中的欧拉因子，$L$-值为正。在$E$的每个素数处，当前的欧拉因子对对数的贡献是由$-\log(1-(\operatorname{N}w)^{-h'})\le 2(\operatorname{N}w)^{-2}$限制的绝对值。对素数求和最多给出$4f$，因为$[E:\mathbf Q]=2f$和$\sum_{p\ {\rm prime}}p^{-2}<1$。因此，对于所有$v$而言，$R_{\sigma,P}=\log d_c+\log L^{\mathcal M} (h',(\nu^\sigma)^{-1})$至少是$-4f$，并且当$d_v=0$时至多是$4f$。

对于扁平对$P^{\rm flat}=(\upsilon_1^{-h'},h')$，保持相同的标记水平并使用$F_{\rm flat}= \widetilde\Xi_{P^{\rm flat},1}$。[9.4](#grh-sec-fit-euler-insertion)节中实际类配对的有限积分估计在每个有限嵌入处给出$M_g g^{8fh'}\|F_{\rm flat}\|^2$积分。确实，$q_I=1$、$b_P=0$和傅里叶分母$D_P$是$g^{4fh'}$。精确的范数公式使得该值非零。为原创$F_1$拿高度见证

$$
Z=\frac{M_g g^{8fh'}\|F_{\rm flat}\|^2}{\|F_1\|^2}.
$$

在每个有限位嵌入处，$|\iota(Z\|F_1\|^2)|_\ell\le1$。在复杂的嵌入中，两个对数范数公式之间的公共常数相互抵消，给出

$$
\log|\sigma(Z)|
  \le \log M_g+f(8h'\log g+8)-\sum_v J(d_v)
  \le B_0-\sum_v J(w_0(v)).
$$

确实$d_v-w_0(v)=j(h-1)-(t-11m-1)/2-h'\ge0$在规定的范围内，$g>\Omega$为大$x$和$J$然后增加。剩余成本在$x$中以$\log M_g\le f(rt_{\max})^2\log g$和参数边界多项式为界，而$B_0=\mathcal B/(mk)$的增长速度比$x$的任何幂都快。由于$Z$是实数，所以$\sigma(Z)=(\sigma c)(Z)$；当$\sigma$引发$K$的非平凡自同构时，这证明了相同的界限。因此$\operatorname{ht}(\|F_1\|^2)\le B_0-\sum_v J(w_0(v))$。

分支比例$\rho_2(\eta)^{-1}$的高度最多为$x^{999}$。因此[(66)](#grh-eq-rank-one-lvalue)、高度界限的乘法、$x^{999}\le B_0$和$|N_g|_\ell\le1$给出

$$
\operatorname{ht}\bigl(\rho_{\nu,h',1}(\vartheta_\iota^j)^{-1}\bigr)
 \le 6B_0-\mathfrak U .
$$

第一个产品中有$k/2$个这样的比例。剩下的$7m/2+m+m/2=5m$个是分支比较，每个反高度最多$x^{999}$个。对乘积求平方并丢弃单位导体因子得到[(96)](#grh-eq-scalar-height-one)。

<a id="grh-sec-comparison-exchange"></a>

### 11.5 θ 核比较中的剩余测度

我们使用[5](#grh-sec-hermitian-spaces)节中的格稳定剂测度和实测度。对于具有完全有限格稳定剂$K_0$的定群$U$，写

$$
\Sigma_K f=\sum_{c\in U(E^+)\backslash U(\mathbb A_f)/K}
                    \frac{f(c)}{|\operatorname{Aut}_K(c)|},
 \qquad K\subset K_0.
$$

该表示法中的参数$f$必须在无穷大处不变并且在$K$的右侧。如果某个特征出现在内核中，则它与相反字符的向量的乘积进入$\Sigma_K$。对于任何这样的$f$和$K\subset K'\subset K_0$，

<a id="grh-eq-exchange-class-level"></a>

$$
\Sigma_K f
 = \frac{1}{\mathop{\mathrm{vol}}K}\int_{[U]}f
 = \Sigma_{K'}\Bigl(\sum_{k\in K'/K}f(\,\cdot\, k)\Bigr).
\tag{72}
$$

事实上，右边和的积分是$[K':K]$乘以$f$的积分。因此，这段文字使用了一个和，而没有进一步除以$[K':K]$。

对于包含一组分裂对中每个位置的一个位置和范数环面的一个特征$\nu$的有限集$S$，设置

<a id="grh-eq-exchange-normalized-values"></a>

$$
\Pi_S(\nu,d)=
  \left(\prod_{w\in S}Nw\right)^{d^2}
  \prod_{a=1}^{d}|L^S(a,\nu)|^2\qquad(d\ge0).
\tag{73}
$$

$L$-函数是$z\mapsto\nu(z/\bar z)$对$E$的伊代尔的函数，省略$S\cup\bar S$处的因子。特别是$\Pi_S(\nu,0)=1$。对于在常数项中使用负指数，我们输入$\Pi_S(\nu,-d)=\Pi_S(\nu,d)^{-1}$。如果$\nu$的角权重在每个实位都是正的，那么这些乘积是非零的。绝对收敛适用于大于一的整数。首先，改变基的字符的平方是重要的，并且适用于$1$行上通常的赫克非零。等价地，对于实数$s>1$的欧拉积和$3+4\cos\theta+\cos(2\theta)\ge0$给出$\zeta_E^S(s)^3|L^S(s,\nu)|^4|L^S(s,\nu^2)|\ge1$。零等于一与$\zeta_E^S$的单极点和两个非平凡赫克$L$函数的全纯性相矛盾。

<a id="grh-lem-exchange-finite-partners"></a>

**引理 11.3** (剩余环以上的补充块). 让$R=\mathcal O_E/\mathfrak m$和$\mathfrak m$支撑在所选的半对分裂上。令$\chi$为$R^\times$的一个特征，在非单位上用零扩展。在$R^{b+a}$中，为$k^{-1}$的最后$a$行写上$x(k)$，为$k$的前$b$列写上$y(k)$，为$k\in\mathrm{GL}_{b+a}(R)$。如果$\Phi,\Psi$在这些各自的矩阵组上得到支持并且满足，则将$\chi$称为一对

$$
\Phi(x(k))=\chi(\det k)\Psi(y(k)).
$$

分别用尺寸为$a,b$的方块$X_2,Y_1$写下$X=(X_1\ X_2)$、$Y=(Y_1\ Y_2)^{\mathsf t}$。对于$R_0$上$a$×$b$矩阵的商映射$R\to R_0=\mathcal O_E/\mathfrak n$和函数$f$，将

$$
\begin{aligned}
 \Phi_f(X)&=\chi^{-1}(\det X_2)f\bigl(\overline{X_2^{-1}X_1}\bigr),\\
 \Psi_f(Y)&=\chi^{-1}(\det Y_1)f\bigl(-\overline{Y_2Y_1^{-1}}\bigr),
 \end{aligned}
$$

其中上划线表示减少到$R_0$，并且如果其显示的逆函数未定义，则每个函数为零。这些函数是$\chi$的一对。

*证明。* 对于$X=x(k)$、$Y=y(k)$，$k^{-1}k$的最后一行给出$X_1Y_1+X_2Y_2=0$。左边的$k$乘以$\left(\begin{smallmatrix}1&0\\X_1&X_2\end{smallmatrix}\right)$，通过行列式也可以得到$\det X_2\det k=\det Y_1$。因此，这两个正方形块可以一起反转。当它们可逆时，$X_2^{-1}X_1=-Y_2Y_1^{-1}$，并且两个特征因子相差$\chi(\det k)$。当它们是单一的时，双方都会消失。最后，$\Phi_f$支持的矩阵是$\mathrm{GL}_{b+a}(R)$元素的逆矩阵的最后一个行块，通过在其上方补全$(1\ 0)$。通过添加最后的$a$个标准列来完成$\Psi_f$支座中的矩阵。这证明了支持断言。 ◻

让$H_0=\mathrm{GL}_b(R_0)$。如果$\Psi(Y)=\chi^{-1}(\det Y_1)f(\bar Y_2)$，定义

$$
\Psi^\flat(Y)=\sum_{k\in H_0}\chi(\det\widetilde k)
                                        \Psi(Y\widetilde k).
$$

提提升$\widetilde k\in\mathrm{GL}_b(R)$是通过提升每个局部因子并在$R_0$未见的因子上采用恒等式而存在的。人物身上的提升消失，剩下的公式就是$\chi^{-1}(\det Y_1)\sum_{k\in H_0} f(\bar Y_2 k)$。如果$Y_1$可逆，则将$\bar Y_2$替换为$-\overline{Y_2Y_1^{-1}}$后，和不变。因此，$\Psi^\flat$的配对函数是引理[11.3](#grh-lem-exchange-finite-partners)中的函数，其中$f$被替换为$Z\mapsto\sum_{k\in H_0}f(Zk)$。在theta积分中，从$\Psi$到$\Psi^\flat$的每个被加数的变化是$\operatorname{diag}(\widetilde k,1)$的积分有限提升的右平移，具有Weil作用的逆行列式特征。在平方因子的完全稳定器的类别总和下，这些项是相等的。因此，为这一对建立的身份，然后应用于非平均测试$\Psi$，带有因子$|\mathrm{GL}_b(R_0)|^{-1}$。

相同的有限关系可以写成核。对于$X=x(k)$和$Y=y(k)$，输入

$$
\mathcal K_\chi(X,Y)=\frac{\chi(\det k)}{|\mathrm{GL}_b(R)|},
$$

当没有$k$时，则输入$\mathcal K_\chi(X,Y)=0$。如果$k'$给出相同的两个块，则$k^{-1}k'$具有$\left(\begin{smallmatrix}1&C\\0&1\end{smallmatrix}\right)$的形式。特别是$\mathcal K_\chi$中的行列式是明确定义的。对于固定的$X=x(k)$，可能的$Y$是$\ker X$的底数$y(k)h$，和$h\in\mathrm{GL}_b(R)$。对应$k$的行列式乘以$\det h$。因此如果$\Psi(Yh)=\chi^{-1}(\det h)\Psi(Y)$，

<a id="grh-eq-comparison-graph-sum"></a>

$$
\sum_Y \mathcal K_\chi(x(k),Y)\Psi(Y)=\chi(\det k)\Psi(y(k)).
\tag{74}
$$

这个等式也适用于大小为零的方块，其中$\mathrm{GL}_0(R)$指定了阶数一。如果将$R$替换为其局部商的乘积，则所有支持条件和图总和因子均超过该乘积。特别是，它们适用于平方标记模数及其无平方商。

<a id="grh-lem-exchange-column-tests"></a>

**引理 11.4** (从一列测试过渡到局部恒定测试). 令$L$为所选分裂位处完成的乘积，$O$为整数环，$\varpi$为均匀器元组。让$\chi$成为$O^\times$上的一个驯服角色。对于$s\in M_{b,N}(O)$和$X\in M_{N,b}(O)$以及$sX=1$，设置

$$
p_s(Y)=1_{\{Y\in M_{N,b}(O)\}}\chi^{-1}(\det(sY)).
$$

和以前一样，非单位上的字符为零。$p_s$的$\mathrm{GL}_N(L)$平移的跨度包含满足$\Psi(Yh)=\chi^{-1}(\det h)\Psi(Y)$和$h\in\mathrm{GL}_b(O)$的原积分$N$×$b$矩阵所支持的每个局部常数函数。

*证明。* 根据紧致性，有$c$，其中$\Psi$在模$\varpi^c$的整矩阵类上是常数。放$D=Xs+\varpi^{-c}(1-Xs)$。它的倒数是积分的。对$K=\mathrm{GL}_N(O)$使用概率哈尔测度。当$p_s(DkY)\ne0$时，矩阵$A=skY$是可逆积分，$kY-XA$属于$\varpi^c M_{N,b}(O)$。因此$Y$是原始的。局部恒定性和右协方差给出$\Psi(k^{-1}X)=\Psi(YA^{-1})=\chi(\det A)\Psi(Y)$。因此

$$
\int_K \Psi(k^{-1}X)p_s(DkY)\,dk
       = \Psi(Y)\int_K|p_s(DkY)|\,dk .
$$

对于原语$Y$来说，右手积分是常数，因为这样的框架与$K$共轭，并且积分在$k$中是右不变量。在$Y=X$处它是正数，因为$DX=X$和$sX=1$。在非原始$Y$上，显示的身份两边都为零。左边的被积函数在$k$中是局部常数，均匀地在其紧致矩阵支持上。因此，积分是指定平移的有限线性组合。除以正常数即可证明该断言。 ◻

对于剩余域$k$上的加法傅里叶比较，令$\psi$是非平凡的，让$\chi\ne1$对$k^\times$。大小为$b$的矩阵高斯和为

$$
\mathcal G(T)=\sum_{D\in M_b(k)}
                 \chi^{-1}(\det D)\psi(\mathop{\mathrm{tr}}(TD)).
$$

对于单数$T$，选择$u\in\mathrm{GL}_b(k)$，它是$\ker T$中的一条线的补集上的恒等式，并通过$\chi$在其上非平凡的元素缩放该线。然后$Tu=T$，将$D$改为$uD$，将总和乘以$\chi^{-1}(\det u)$。这迫使$\mathcal G(T)=0$。对于可逆的$T$，代入$D=T^{-1}D'$得到$\mathcal G(T)=\chi(\det T)\mathcal G(1)$。加法矩阵组的 Parseval 现在给出

$$
|\mathrm{GL}_b(k)|\,|\mathcal G(1)|^2
             = |k|^{b^2}|\mathrm{GL}_b(k)|.
$$

因此，傅里叶变换对可逆指数以及非归一化和中的$|\mathcal G(1)|^2=|k|^{b^2}$有精确的支持。乘积超过剩余域时，计算适用于每个因子，因此单个奇异因子使变换为零。

<a id="grh-sec-exchange-fourier-determination"></a>

### 11.6 由幺模系数确定

在这里，我们建立了当源具有额外双曲平面时使用的傅里叶比较。令$X$为该阶段的源，$D$等级为$b>0$的各向同性框架，$u,v$与$D$正交的附加双曲平面的两个各向同性向量，一对一。下面的所有分裂都适用于有限自对偶格。特别是，框架及其对偶投影在有限坐标中是完整且原始的。格拉姆形式写为$J_X$，写为$D^\flat=D^*J_X$。对于大小为$b$的矩阵$M$，放入

$$
\begin{aligned}
n_D(M)&=1+D(M-M^*)D^\flat,\\
 F_T(g)&=\int_{M_b(E)\backslash M_b(\mathbb A_E)}
                 \psi(\mathop{\mathrm{tr}}(TM))F(n_D(M)g)\,dM,
\end{aligned}
$$

使用概率度量和标准加性特征。仅出现反厄米$T$，因为中心取决于$M-M^*$。有限配对中的逆差由[5](#grh-sec-hermitian-spaces)节的符号中的$\delta=j_E\alpha\bar\alpha$生成。因此，当$gD=D\gamma$在有限位处时，右中心平移$n_D(M)$将系数乘以$\psi_0(-\mathop{\mathrm{tr}}(M C_\gamma))$，其中$\psi_0(x)=\psi_f(\delta x)$具有积分导体，并且

$$
C_\gamma=\delta^{-1}\gamma^* T\gamma .
$$

接下来将$n_D(M)$与$g$共轭并转换紧凑积分变量。我们使用相同的定义，将$D$替换为$D_+=(u\ D)$或$D_-=(v\ D)$。具有较低行$(0\ T)$的$D_\pm$的系数将被称为有界系数。

<a id="grh-lem-exchange-fourier-determination"></a>

**引理 11.5**. 令$S$为分裂对的一半的非空选择，并让$F$为$U(X)$上的连续自守函数，由$S\cup\bar S$上的整紧群固定在右侧。假设在所有点$Y$将$D$固定在无穷远并且在$S\cup\bar S$上，每个有界系数在以下左平移下都是不变的。在$w\in S$处，使用$1+u a_w$和$a_w u=0$组成$D_+$，使用$1+v a_w$和$a_w v=0$组成$D_-$。使用$\bar w$处的共轭逆伴随词。该条件适用于与$D$正交的每个适应的双曲平面。

固定一个可反转的反厄米$T$。假设$F_T(Y)=0$，当$Y$将$D$固定在无穷远和$S\cup\bar S$上，$YD=D\gamma$在这些位置上，而$C_\gamma$在整数环上处处积分且可逆。那么每个$g$处的$F_T(g)=0$，其无穷远分量和$S\cup\bar S$处的分量都是一。

*证明。* 先用$D_+=(u\ D)$。如果$Y$处的有界系数非零，则其第一行为零。事实上，第一列中的$\bar S$支持的$n_{D_+}(M)$和$M$通过允许的翻译之一在$S$处起作用。因此，第一行的中心字符必须在分裂位处消灭所有第一列。局部配对的非简并性迫使理性的争论消失。

写出$N_u$作为线$Eu$的稳定剂的根式。在双曲坐标中，该平面的补集中的参数$c$将$v$至$v-c-\tfrac12(c^*J_Xc)u$发送到中心项，并将补集中的矢量$z$发送至$z+u c^*J_Xz$。对于$\bar S$上支持的$c$，二次项为零，并且$S$处的动作是允许的平移。对于有理$c$来说，这些变换是有理的，并且通过$\left(\begin{smallmatrix}1&c^*J_XD\\0&1\end{smallmatrix}\right)$作用于$(u\ D)$。通过该矩阵的共轭将系数固定为第一行零，正如$N_u$中心的平移一样。通过加性强近似，有理参数与非空集$\bar S$上支持的参数之和在加性阿黛尔空间中是稠密的。$N_u$中的群律在$c$的中心添加了修正。连续性现在表明，对于每个$n\in N_u$，$Y$处的非零边界系数与$nY$处第一行零的系数一致。与$u,v$互换也是如此。

将使用紧凑傅里叶反演的两个结果。首先，假设$F_T$在每个点都消失，共享$Y$的离$S\cup\bar S$有限分量，并在其他地方固定$D$。其$Y$处的边界系数消失。事实上，$n_{D_+}(M)$与$D$的中心交换，$F_T$沿$D_+$的第二个傅里叶平均值给出了 Fubini 的边界系数。对于被积函数，可以首先取$M$有理数加上$\bar S$上支持的矩阵，这是一个稠密集。理性翻译对$F_T$没有影响，第二个保留规定的成分并固定$D$。这个论证并不要求$F$在假设的分支翻译下保持不变。

二、放

$$
s_{+,d}=n_{D_-}\!
               \begin{pmatrix}0&d\\0&0\end{pmatrix}.
$$

这将固定$D$并将$u$发送至$u-Dd^*$。如果$D_+$的所有有界系数对于每个$d$都在$s_{+,d}Y$处消失，则$F_T(Y)=0$。为了看到这一点，请对$M\mapsto F_T(n_{D_+}(M)Y)$进行傅里叶展开。其指数具有右下块$T$，由第一傅里叶平均值。通过使用$T^{-1}R$求解$d^*$，任何带有左下块$R$的此类索引都会通过有理剪切被带到有边界索引。对于框架的合理变化，当$qD_+=D_+a$时，公式为$F_{T'}(qY)=F_{a^*T'a}(Y)$。该公式是通过改变概率哈尔测度的变量来得出的。所有傅里叶系数都消失，因此连续函数为零。这个推理也适用于$D_-$和右译的差异。

对于所选对中的固定$g$，将岩泽积分应用于$(u\ D)$，在$S\cup\bar S$有限位处与$gq(u\ D)=(u\ D)\left(\begin{smallmatrix}t&*\\0&\gamma \end{smallmatrix}\right)$积分获得$q$。旗帜版本遵循与旗帜$g^{-1}Eu\subset g^{-1}\operatorname{span}(u,D)$相交的格中的原始基，并通过积分维特扩展将其移动到标准基。对于推广，原始各向同性框架通过自对偶性承认积分对偶。它的 Gram 可以通过添加帧的倍数来使其为零，因为未分支整数代数上的迹是在上的。拆分这些双曲对并识别单模补集，如第[5](#grh-sec-hermitian-spaces)节所示。抛物线的结果元素是线根乘以线列维。其李维作用于$\operatorname{diag}(t,\gamma)$的$(u\ D)$和$\operatorname{diag}(\bar t^{-1},\gamma)$作用于$(v\ D)$。

证明点$Y$处的每个有界系数都消失，共享$g$的离$S\cup\bar S$有限分量，并在其他位置固定$D$。当$C_\gamma$是积分时，归纳其有限行列式估值之和。对于非零边界系数，右平移$q$并删除左根，如上所述，用点$Y_0$处的零首行系数替换它，此列维关闭$S\cup\bar S$。在$D$的基础上右积分中心元素固定$F$；它们的共轭乘以该系数乘以索引$C_\gamma$的字符。针对整数环测试每个矩阵条目显示$C_\gamma$积分。特别是非整数索引总是给出零。

我们以适用于任一线路选择的形式给出归纳步骤。若同一帧上第二个点的作用为$\left(\begin{smallmatrix}\tau&0\\z&\gamma \end{smallmatrix}\right)$，则称其上岩泽矩阵的右下块为$\beta$。左边第二个动作乘以它上面的 Iwasawa 矩阵的逆得到的矩阵是积分的。事实上，它是框架上的逆积分紧凑元件的作用，通过整体框架投影来读取。它的两个底部方块是$\beta^{-1}z,\beta^{-1}\gamma$。设置$H=\beta^{-1}\gamma$。非整数$\gamma^{-1}z$意味着$H$是非幺模的。如果$C_\beta$是整数，则$C_\gamma=H^*C_\beta H$是整数，因此$C_\beta$的行列式指数严格较小。如果它是非整数，则消失已经被证明。因此，该形状的第二个点处的非零边界系数强制$\gamma^{-1}z$积分。

在$Y_0$处，选择$d$作为离$S\cup\bar S$处的$C_\gamma^{-1}$行，其他地方为零。我们声称$F_T(Ys_{+,d})=F_T(Y)$在每个$Y$处共享$Y_0$的李维分量并在其他地方固定$D$。取$s_{-,x}Y$处差值$F(\cdot\,s_{+,d})-F$的$D_-$的边界系数，其中$s_{-,x}$是通过交换$u,v$来定义的。关闭$S\cup\bar S$框动作有底部方块$z=-x^*\bar t^{-1},\gamma$。右剪切位于$D_-$的中心。通过该框架动作将其右上角的块$d$结合起来，给出带有参数$d C_\gamma\gamma^{-1}z$的角色。通过将$d$与转换后的索引的左下块$\delta^{-1}\gamma^*Tz$配对可以看出这一点。如果有界系数非零，则上段给出$\gamma^{-1}z$积分。所选行$d C_\gamma$为标准坐标行，因此字符为1。因此，对于每个$x$和每个第一行，差异的边界系数都会消失。傅里叶反演的第二个结果证明了这一说法。

第一个结果现在表明$Y_0s_{+,d}$处的零第一行系数等于$Y_0$处的零第一行系数。此时$D_+$上的动作有左下方块$-\gamma d^*$。对于非零系数，归纳步骤强制$d^*$积分。使用所有行表明$C_\gamma^{-1}$是整数。因此$C_\gamma$是幺模的。在共享$Y_0$的列维分量并在其他地方固定$D$的每个点，原始框架$D$都受到相同的$\gamma$的作用。$F_T$假设的消失和第一个结果与$Y_0$处的非零边界系数相矛盾。这结束了归纳，包括行列式索引零。然后第二个结果产生了$F_T(g)$的规定消失。 ◻

<a id="grh-heading-74"></a>

##### 标准列及其傅里叶投影。

在选定的一半处将$s=D^\flat$放入整体框架中，然后将$p_s(Y)=1_{\{Y\ {\rm integral}\}}\chi^{-1}(\det sY)$放入。让$L=D$放在这些半边上，并选择双坐标行$s'$与$s'L=1$和$s'K=0$，其中$sK=1$。$s,s'$和框架$K,L$都是一体的。对于所提出的标量处两个 theta 积分的差异，有限右平移$a\in\mathrm{GL}(X)(E_w)$用$Y\mapsto\Psi(aY)$代替列函数，直到公共行列式标量。对于非整数$a$，使用完整的本地字符

$$
\chi_N(t)=\prod_{w\in S}\nu_w^{\rm bc}(t_w)|t_w|_w^{N/2},
 \qquad N=\dim X .
$$

在整数单位上它与$\chi$一致。方块平均线使用$\chi_N(\det)$和第一卷的积分稳定器。对于满秩$Y$处的基元支持函数，平均值是其在$Yh$处的值乘以$\chi_N(\det h)$，其中$h$是使列在格中基元的任何基础变化。所有这些$h$构成一个右整数陪集。行描述与左基础变化相同。对于$X_0=x(k),Y=y(k)$，互补块同一性因此给出了每个$k\in\mathrm{GL}(X)(E_w)$处这些平均值的匹配关系。在$\Psi(Y)\mapsto\Psi(aY)$下，匹配行更改$\Phi(X_0)\mapsto\chi_N(\det a)^{-1}\Phi(X_0a^{-1})$。接下来将关系中的$k$替换为$ak$。通过在有限接收器上展开并通过方块组改变变量，行积分通过其方块平均值进行因子分解。事实上，紧凑的满秩支持由有限多个基变化陪集覆盖，使其矩阵变得原始。将每个部分转换为原始矩阵。 Weil 作用的行列式乘数取消了平均特性。因此，差异在列平移的跨度上得到了很好的定义。对于行列式 1 剪切，其协方差具有标量 1。这些陈述适用于所选局部场和相关共轭分量的乘积。

任何适应的附加平面的有界系数都具有标准列引理[11.5](#grh-lem-exchange-fourier-determination)的激进不变性。在选定对处固定$D$的点$Y_0$处，通过有限协方差，一级左平移是用$U=Y_0^{-1}u$、$sU=0$、$aU=0$替换列函数中的$Y\mapsto Y+U aY$。翻译$Y\mapsto Y+U z sY$已经保留了每个数据上的边界系数：它们是$(u\ D)$的第一行中心翻译，并且它们相对于边界索引的迹为零。在$z=aH$以上的标准函数的平均值中，将$\dim(X)$大小的$H$积分乘以$b$，将$H$替换为$H+Y_1(sY)^{-1}$。这里$Y_1$是$\{Y+U z sY\}$的任意整元素，其中$p_s$不为零。这样的元素，如果存在的话，有$sY$一个单位矩阵和$aY_1=aY$。这种翻译保留了整矩阵上的概率哈尔测度，并将$p_s$的参数更改为$UaY$。当不存在这样的元素时，两个平均值都消失。平均值是局部恒定性和紧支持的有限线性组合。这证明了所需的激进不变性，对于相反的平面也是如此。

对于系数泛函$\Lambda$，原始$D$-框架固定在$S$处，设置

$$
p_z(Y)=p_s(Y+Lz sY).
$$

中心协方差显示为$\Lambda(p_z)=\psi_0(\mathop{\mathrm{tr}}(Cz))\Lambda(p_0)$，在选定的一半上显示为$C=\delta^{-1}T$。特别是，如果$\Lambda(p_0)\ne0$，那么$C$在那里是积分：$p_z=p_0$对于$z$是积分。将$p_{\varpi^{-1}\widetilde r}$与$\chi^{-1}(\det r)$加权后的余数矩阵$r$相加，称为$P$。其系数为矩阵高斯和约减$C$倍$\Lambda(p_0)$。因此，只有在每个选定位置具有$C$单模的系数才能做出贡献。

函数$Y\mapsto P(-\varpi^{-1}Y)$在每个$Y$处是$p_{s'}(Y)$的整数值非负倍数。为了验证这一点，请写$A=-\varpi^{-1}sY$。仅当$A$是积分单位矩阵且$Y-L\widetilde r A$属于$\varpi M_{\dim(X),b}(O)$时，被加数才能非零。由此可见，$Y$和$s'Y\equiv rA$是整数，所以两个特征的乘积是$\chi^{-1}(\det s'Y)$。在$Y=L-\varpi K$处出现术语$r=1$。引理[11.4](#grh-lem-exchange-column-tests)的证明，用$s'$代替$s$，也涵盖了这个加权标准函数的原始测试函数。额外的权重出现在右侧的非负积分中，并且在$L-\varpi K$处为正。

这些论点共同给出了以下标准。只需在$T$系数处匹配标准列的两个积分即可，其中有限框架作用使$\delta^{-1}T$处处都是单模。事实上，对于函数$P$，如果$T$是奇异的或者$\delta^{-1}T$在选定的一半处是非单模的，则由所选对支持的元素处的系数消失。对于其他索引，前面的引理在单模索引处传播所断言的等式。然后，紧凑傅里叶反演消除了这些元素的差异。弱近似给出了$U(X)(\mathbb A)$中它们有理平移的密度：使用稠密开集的凯莱参数化来近似无穷远分量和所选分裂对。最后，有限协方差和跨度参数适用于每个伙伴数据。在零秩小空间中，没有要测试的列积分或非平凡系数。相同的标准由具有空帧的单个系数组成。

对于非空框架，单模性是对有理 格拉姆 矩阵的有用限制$j_E^{-1}T$。如果其实符号型与规定的小接收器的实符号型一致，则有限框架作用和单模性通过[5](#grh-sec-hermitian-spaces)节中的单模格分类给出局部等距。 Landherr 的局部-全局原理给出了一个有理等距\[[22](#grh-bib-landherrhermitian), p. 247\]。在保持$D$到一帧动作的点上，通过该等距改变$D$的理性基础。该系数成为小型接收器的 格拉姆 矩阵中的系数。它的有限系数是用积分正交框架计算的，因为变换后的 Gram 属于相同的单模格类。因此，在单模比较中只需要该有理形式的系数以及其他实符号型的消失。

一个双曲平面的变化常数涉及以下有限归一化。将$k_w$、剩余域、$q_w=Nw$、$\chi_w$$k_w^\times$的非平凡乘性特征和$\psi_w$$k_w$的非平凡加性特征，将

$$
g_w=q_w^{-1}\sum_{a\in k_w^\times}\chi_w(a)^{-1}\psi_w(a).
$$

上面矩阵高斯和的大小为一的情况给出了非归一化和的平方模$q_w$。对于第一卷的原始整数格，每个剩余类都有质量$q_w^{-1}$，所以$|g_w|^2=q_w^{-1}$。$S$以上的乘积具有模数$\prod_{w\in S}q_w^{-1}$的平方。在整数$z\ge1$处，有限理想论证在每个分裂对的一个位置处向估值$-1$的转变将其范数幂的平方模乘以$\prod_{w\in S}q_w^{2z}$。伴随单平面常数项的有限 Mellin 因子具有平方大小，直至固定的 Haar 和真空因子，

$$
\left(\prod_{w\in S}q_w\right)^{2z-1}|L^S(z,\nu)|^2
 =\frac{\Pi_S(\nu,z)}{\Pi_S(\nu,z-1)}.
$$

对于$e\in\mathbf Z$，如果$e\ge0$则取$z=e+1$，如果$e<0$则取$z=-e$。无论哪种情况，显示的商都是$\Pi_S(\nu,e+1)/\Pi_S(\nu,e)$。无穷远锥积分及其实向量的确定与该有限计算分开输入。

在接下来的三小节中，驯服的支持$S$是非空的。

<a id="grh-sec-exchange-top"></a>

### 11.7 给定空间上方的交换

让$X$的适应分裂具有偶数阶$n=2j$的中间空间$W_1$和阶$b$的各向同性列。大接球手是$T=V'\oplus W_1$，小接球手是$V'$，等级$b$。让$e=\binom{1_b}{0}$。块的两个标准实数 格拉姆 矩阵是$J_0,J_1$和$J=J_0\oplus J_1$。在福克坐标中，$\mathbf C^d$上的加法哈尔测度是勒贝格测度的$\pi^{-d}$倍。威尔标度伊代尔$\mathbf a$具有第[5](#grh-sec-hermitian-spaces)部分的有限部分$\alpha$和无穷远部分$(2\pi\operatorname{Im}\tau(j_E))^{-1/2}$。

<a id="grh-heading-76"></a>

##### 构建两个真实数据。

$(W_1,V')$取固定快速缩小数据$v$，$(W_1,W_1)$取$v_1$，$\nu$的阿基米德权重写$\mu_\tau\ge0$。在每个实数因子中，选择矩阵逆矩阵$J_0$附近的平滑扩展$\Gamma(A)$。对于复杂框架元组$x$，定义$\zeta(x)=x\Gamma(x^*Jx)x^*Je$。如果$x^*Jx$接近$J_0$，则这是$e$在$x$列空间上的$J$正交投影。

选择在$e$的小紧凑邻域中支持的非负平滑凹凸$\sigma$，并在$e$处选择正值。在这个邻域中，$y$有一个光滑酉矩阵$k(y)$，将标准子空间带到$\operatorname{im}y$。事实上将该子空间写为$\operatorname{graph}C$并设置

$$
k(y)=
 \begin{pmatrix}1&-C^\dagger\\ C&1\end{pmatrix}
 \begin{pmatrix}(1+C^\dagger C)^{-1/2}&0\\0&(1+CC^\dagger)^{-1/2}\end{pmatrix},
 \qquad C^\dagger=J_0^{-1}C^*J_1 .
$$

二项式级数在缩小邻域后收敛。第一个因子的 格拉姆 矩阵是块对角线，其条目为 $1+C^\dagger C,1+CC^\dagger$，位于由 $J$ 定义的伴随中。这给出了统一性。$C$ 上的截止将 $k$ 平滑地延伸到邻域之外，并取同一组中的值。

在小型混合模型中规定该部分

$$
\begin{aligned}
v_{\mathrm{s}}[B]&=\kappa_0\,\sigma(eB)
       \prod_\tau|\det B_\tau|^{2(j+\mu_\tau)}v,\\
  \kappa_0^{-1}&=\int \sigma(eB)\prod_\tau|\det B_\tau|^{2(j+\mu_\tau)}
                           \prod_\tau \pi^{-b^2}\,dB_\tau .
\end{aligned}
$$

该积分是有限的且严格为正。$v_{\mathrm{s}}$的零处相反的混合切片恰好是$v$。要查看标量，相反的零项是原始加性真空测量中混合项的积分。在这个积分替代$Z=(A^{-1}\otimes I_b)U$中，其中$A$是$V'$的固定阿代尔的坐标系，$U$是未适应的混合坐标。加法 Haar 的推进力是 Haar 的$|\det A|_{\mathbb A}^{b}$倍。将相同的替换应用于与真空实向量的比较。现在这两个计算具有相同的有限混合项和相同的因子$|\det A|_{\mathbb A}^{b}$。$\exp(-\sum_\tau\|B_\tau\|_{\mathrm F}^2)$的剩余实真空积分为一。显示的选项$\kappa_0$给出了主张。

开大混合节，写$k=k(\zeta(x))$，由

$$
v_{\mathrm{l}}[x]=\kappa_0\,\sigma(\zeta(x))\,\sigma(k^{-1}x)
 \prod_\tau\overline{\det((k_\tau^{-1}x_\tau)_{\rm top})}^{\,2\mu_\tau}
       \ \Omega_{j-\mu,0}(1,k)(v\boxtimes v_1).
$$

两者都是真正的快速振荡向量。显示的截面是平滑的，在混合坐标中具有紧凑支撑（在大支撑$x=k(y)w$上，在$\sigma$的紧凑支撑中具有$y,w$），并且在其余薛定谔坐标中具有施瓦茨（Schwartz），所有施瓦茨半范数在那里都是一致的。为了直接检查后者，通过将其高斯系数与真空的海森堡平移相结合来恢复快速福克矢量。平移高斯的每个施瓦茨半范数都受到平移多项式的限制，并且其所有系数矩都是可积的。局部辛图中的真实 Weil 作用由线性替换、二次乘法和傅里叶变换给出，所有这些都在 Schwartz 函数上平滑，并且在紧凑参数集上边界一致。从混合实现回到单个实振荡矢量的变化是部分逆傅里叶变换和偏振的固定线性变化。这也显示了快速基准的加权力矩定义的构建工作。

<a id="grh-heading-77"></a>

##### 真实纤维计算。

对于$h\in U(T)_\infty$设置$y_0=\zeta(h^{-1}e)$、$\rho(h)=\sigma(y_0)$。如果$\rho(h)\ne0$、$k(y_0)eu=h^{-1}e$和$u^*J_0u=J_0$，因为它们是同一子空间的框架并且$h$是酉的。由此可见，$hk(y_0)\operatorname{diag}(u,1)$固定了$e$，所以$q_0\in U(W_1)_\infty$就是$\operatorname{diag}(1,q_0)$。放$p=\operatorname{diag}(u,q_0^{-1})$。对于小边坐标$B$，令$x=(ph)^{-1}eB=k(y_0)eB$。

如果$x$处的大截面非零，则$\sigma(k(\zeta(x))^{-1}x)\ne0$；因此$x^*Jx$接近$J_0$，因为$k(\zeta(x))$是酉的。如果小截面非零，则同样如此，因为$eB$属于$\sigma$的支持。无论哪种情况，$\Gamma(x^*Jx)$都是实际的逆，这意味着$\zeta(x)=\zeta(h^{-1}e)=y_0$，独立于$B$。两个真正的 Weil 运算符$\Omega_{j-\mu,0}(1,ph)$和$\Omega_{j-\mu,0}(1,k(y_0))$现在取消。除标量行列式因子得出

$$
\prod_\tau \frac{\overline{\det B_\tau}^{\,2\mu_\tau}}
                  {|\det B_\tau|^{2(j+\mu_\tau)}}=
      \tau_\infty(\det B_\infty)^{-1}
                    |\det B_\infty|_{\mathbb A}^{-n/2},
 \qquad \tau=\nu^{\rm BC}.
$$

这里复数处的$\tau(z)=\nu(z/\bar z)$和$|\,\cdot\,|_{\mathbb A}$是普通复数绝对值的平方。如果是$\rho(h)=0$，则使用$p=1$。$h^{-1}eB$处的任何非零切片都意味着$\zeta$是实际投影并且是$y_0$，与其第一个$\sigma$因子相矛盾。

这些张量上的θ 核个因子和加法平移作用于$V'$个因子。根据引理[11.6](#grh-lem-exchange-equal-rank-constant)，对$W_1$变量积分得到常数$\lambda_\nu=J_{W_1}(v_1,\nu;1)$。剩余被积函数中的标量为

$$
\rho(h)\lambda_\nu\,\tau_\infty(\det B_\infty)^{-1}
                         |\det B_\infty|_{\mathbb A}^{-n/2}.
$$

用$ph$替换$h$可以通过其子组变量的右不变性保留积分。

<a id="grh-heading-78"></a>

##### 傅里叶轨道及其测量。

写出$G=U(T)(\mathbb A)$、$L=U(V')(\mathbb A)$、$H=U(W_1)(\mathbb A)$、$P=L\times H\subset G$、$S_0=U(W_1)(F)\subset H$。在$X$的上抛物线上写下论证为$n(c,Z)m(q,g)$。全矩阵商的傅里叶平均使用概率度量，矩阵$M$由根坐标$-2j_E M$作用。有理系$D$处的混合项的半迹特征变为$\psi(-\mathop{\mathrm{tr}}(j_E D^*J_T D\,M))$。因此$j_ET_0$-系数恰好保留$D^*J_TD=T_0$。对于$T_0=J_{V'}$，维特扩展使框架成为一条有理轨道。其代表是大边的$e$和小边的$1_b$。它们的理性稳定剂是$S_0$和平凡群。

通过Weil公式将哈尔测度$d\dot k$对$P\backslash G$归一化

$$
\int_G\varphi(k)\,dk=\int_{P\backslash G}\int_L\int_H
  \varphi(\operatorname{diag}(y,\ell)k)\,d\ell\,dy\,d\dot k.
$$

对于合理展开的大轨道，首先将此恒等式应用于$G$上的紧支撑$\varphi$，然后通过计数$S_0$进行周期化。$H$积分里面的算商公式得出

$$
\int_{S_0\backslash G} F(k)\,d[k]
  =\int_{P\backslash G}\int_L\int_{[H]}
               F(\operatorname{diag}(y,\ell)k)\,d[\ell]\,dy\,d\dot k .
$$

通过商积分公式扩展到非负且绝对可积的函数。小轨道积分超过$L$且满哈尔测度，因为它的有理稳定子是微不足道的。$\lambda_\nu$上没有商体积乘数，它已经是这个计数商测量的积分。

写下$q=(\mathbf a A)Y$，其中$A$是$V'$的固定阿代尔的帧。对于幺模系数，$Y_f k_0$对于某个积分单位$k_0$来说是酉的，因为标准框架中的有限 Gram 是恒等式。$k$-纤维中大项做出贡献的必要条件是$k_f^{-1}\operatorname{diag}(y_f,\ell_f)^{-1}eY_f$的完整性。将列乘以$k_0$给出积分正交框架。通过维特积分积分将其移至$e$。生成的元素固定$e$，因此位于$H_f$块中。因此$k_f\in P_fK_{0,G}$。我们可以在$K_{0,G}$中选择$k_f$，它固定了大Weil作用下的标准行基准：行列式检验中的因子$\chi^{-1}(\det k_f)$取消了所选半部的Weil特征，并且在它们之外真空被固定。剩下的常见有限条件是$x=y_f^{-1}Y_f$是积分，然后进行相同的剩余振荡器测试。由于$xk_0$是整数单位，所以$x$是整数单位。

有限紧致轨道的质量为一。确实$P_f\cap K_{0,G}=K_{0,L}\times K_{0,H}$，其中有积哈尔质量一。将$\varphi={\bf1}_{K_{0,G}}$代入有限版本的韦伊公式，得到$\operatorname{vol}(P_f\backslash P_fK_{0,G})=1$。函数$\rho(h)$是左$P_\infty$不变的，因为$\zeta(h^{-1}e)$仅取决于跨度子空间。它的支持位于$P_\infty\backslash G_\infty$的紧致图块中，并且在恒等陪集附近为正。因此固定因子恰好是

$$
R=\int_{P_\infty\backslash G_\infty}\rho(h)\,d\dot h_\infty\in(0,\infty),
$$

其中$d\dot h_\infty$由固定实数哈尔测度诱发。

<a id="grh-heading-79"></a>

##### 决定因素在两方面。

输入$\gamma=\nu^{-1}\upsilon_1^j$、$\beta=\upsilon_1^b$。两个完整的源分裂字符是大边的$\gamma\beta$和小边的$\beta$。回想一下，对于第二个分割字符$\xi$，源 Levi 通过以下方式作用于$s$行切片：

$$
(\xi^{\rm BC}\upsilon^{-s})(\det q)^{-1}|\det q|_{\mathbb A}^{s/2}.
$$

由于$\upsilon_1^{\rm BC}=\upsilon^2$和$n=2j$，反转前的大列维字符和小列维字符分别是$\tau^{-1}\upsilon^b$和$\upsilon^b$。特别是它们的全标量比是$\tau(\det q)|\det q|_{\mathbb A}^{n/2}$。两项中都出现相同的加性自由基相，因为格拉姆矩阵是$T_0$。

有了$a=\det(\mathbf a A)$、$B=y^{-1}Y$、$u=\det(B_f)$，行列式恒等式就是$\det q=a\det y\det B_\infty\,u$。$u$和$\det y$都有理想范数一。此适配框架中的标准大排测试为$\varepsilon {\bf1}_{\rm int}\chi^{-1}(\det[D_K\,D_I])$，与$|\varepsilon|=1$。在$D_K=(x;0)$处的行列式是剩余$W_1$块的行列式的$\det x$倍。因此，剩余的大数据与小$V'$块和$W_1$上的标准行列式检验具有相同的真空$f$，乘以$\varepsilon\chi(\pi u)^{-1}$。小列检验是在共轭半数上转置后读取的，因此其标量为$\chi(\pi\bar u)^{-1}$。对于有限单元$u$，

$$
\frac{\chi(\pi u)^{-1}\tau_f(u)}
       {\chi(\pi\bar u)^{-1}}=1,
$$

自$\tau_f(u)=\chi(\pi(u/\bar u))$以来。这解释了取决于$x$的每个有限行列式特征。真实切片比例取消$\tau_\infty(\det B_\infty)|\det B_\infty|^{n/2}$。剩下的因子$\tau(\det y)=\nu(\det y)^2$将第一个缩减分裂字符由$\gamma$改为$\gamma\nu^2=\nu\upsilon_1^j$，正是小边第一个缩减分裂字符；根据定义，第一个特征乘以$\det y$上的值。$V'$块中的相同加法翻译仍然存在。因此，确切的顶部系数恒等式是

$$
(\theta_{\rm large})_{j_E T_0}
       =c_\nu(\theta_{\rm small})_{j_E T_0},\qquad
 c_\nu=R\,\frac{v_{\rm vac,l}}{v_{\rm vac,s}}\,
      |a|_{\mathbb A}^{n/2}\,\varepsilon\,\tau(a)\,\lambda_\nu .
$$

两个$v_{\rm vac}$是适应Hom分裂的固定混合真空因子，独立于$\nu$。$\varepsilon$和$\tau(a)$的模数都是1。如果任一混合切片可以非零，则通过$\sigma$的选择，其实数Gram在每无穷位处与$J_0$全等；应用$q$，固定尺度，酉点不会改变惯性。因此，对于任何其他实签名的可逆索引，两个系数都在抛物线上消失。

<a id="grh-heading-80"></a>

##### 绝对傅里叶展开。

令$H_{\min}$为移动接收格的第一个最小值的倒数，在1处被截断。第一个最小值在复嵌入中使用乘积欧几里得范数。平移真空的混合评估范数之和是一致有界的。它在混合坐标中的绝对值是平移的实高斯乘以固定紧致开放有限格和有界约化真空评估的平移的指标。有理格通过离散性满足最多固定数量的点中固定紧凑框的每次平移。对连续实框的高斯求和给出了统一的界限。高斯系数展开式中的积分将此界限扩展到由$L^1$高斯系数给出的振荡范数。

在$H_{\min}\le2$处，接收点设置紧凑，可以合理平移。为了看到这一点，移动的格具有固定的欧几里得余体积和第一个最小值至少$1/2$。闵可夫斯基第二定理给出了有界长度的独立向量，生成有界索引的子格。在它们的坐标中，有界索引的超格数量有限，因此可以选择一致有界积分基。它们的倒数以固定的余体积为界。在这些基础中，乘以$E$的整生成器和厄米配对的迹的整矩阵具有有界条目。这样的结构的数量是有限的。具有相同结构的两个基之间的识别是$E$-线性的，并且通过迹线配对的非简并性保留了厄米形式。这将有限分量减少到对完整紧群取模的固定有限集，并将实数分量减少到有界集。

对于一般的$H_{\min}$，长度小于一的向量在每个实位置上跨越完全各向同性的空间。它们的配对是模数在每个地方都小于一的代数整数，因此为零。如果$P_0$是实符号型帧中其跨度的正交投影，则$1+P_0-\tfrac12 J_TP_0J_T$对于$J_T$来说是酉的：它通过$2$作用于该跨度，通过$1/2$作用于其$J_T$图像，并通过$1$作用于正交补集。将其应用到实际坐标中，最小值至少为$\min(2/H_{\min},1/2)$。这些有界群元素及其逆元素位于一个固定的紧集合中。经过$O(1+\log H_{\min})$次应用后，就达到了紧凑的外壳。通过强连续性和一致有界性，振子算子一致有界在紧集上。因此，对于固定源点，模系数最多为 1 的混合项的有限和$F_h$对于某些$A$具有算子范数$O(H_{\min}^A)$。接收点的合理变化只是重新索引混合和。

对于$H_{\min}>2$，取移动格的非零有理各向同性柱$d$，其实际长度至多为$2/H_{\min}$。固定自适应源分裂的各向同性和中间列的有理矩阵$C=(K,I)$。有理矩阵$d z C^*J_X$（一行$z\in E^{b+n}$）的海森堡平移固定了每个混合评估：混合坐标不会移动，因为$C^*J_XK=0$，中心相位在有理自变量上是微不足道的，并且现存的海森堡平移对于简化的 theta 分布是有理的。对于它们的线性组合来说也是如此。由于$d$是各向同性的，所以平移通过加性子群进行交换。拉回两个阿代尔的个酉点后，对$z$中的紧加商进行平均。所得泛函在所有$z$下都是不变的。在选定的分裂位处，共轭半海森堡平移将有限测试乘以与$d_f'^* D C_f'$配对的加性特征，其中素数表示拉回的框架。该行在紧凑型支撑上非零：$d_f'\ne0$在那里，$D C_f'$在上面。事实上，通过标准检验的非零行列式条件，它可以到达$C$，并且抛物线变化可以通过可逆矩阵来改变$C$。紧致性现在给出了一个紧凑的加法双子组，其平均值杀死了测试。因此，商平均值在$F_h$下给出零。

用固定紧集表示加商，并将其乘以固定有理整数以清除有限平移的分母。这种乘法保留了商的哈尔概率。有限位移在有限测试中作用微不足道，因为$d_f'$在整格中，并且可以使用其固定平移稳定器。真正的转变是$O(H_{\min}^{-1})$。反复从恒等式中减去该平均值。其$N$倍差异，经$F_h$测试，与原向量上的$F_h$值相同。在高斯系数范数中，其实向量的范数$O(H_{\min}^{-N})$乘以固定阶的加权系数矩：真空平移在海森堡方向的导数的范数以方向长度乘以平移中的固定多项式为界，并且使用高斯系数重构对$N$导数进行积分。这在有限求和集和相位中一致地限制了$F_h$和$O(H_{\min}^{A-N})$。取$N>A$，并优化有限子集上的相位。绝对值之和受有限体积积分商的限制。这证明了所需的绝对可积性。

<a id="grh-sec-exchange-one-plane"></a>

### 11.8 单个平面的常数项

令$W_+=\mathbb H\oplus W$和$V_+=\mathbb H\oplus V$具有适应的双曲框架，写为$A$和$X$。输入$N=\dim W=2d$、$r=\dim V$、$e=r-d$。两个级别的互补排名是$b=N-r$。使用$b+r$的固定积分排序$\sigma$和$b+r+2$的相应排序$\sigma_+$。在标记的分裂位处，$P_A=(k_A,I_A,\ell_A)$有积分逆，带有行块$k_A',I_A',\ell_A'$，$X$也类似。对于积分$b$×$N$矩阵$s$，$\operatorname{Hom}(W_+,V_+)$上放大的标准行数据就是$sI_A'$和变量行叠加得到的行列式的$\chi^{-1}$。除非该矩阵在局部整数环上是整数且可逆的，否则它为零。较小的数据的定义与$s$相同。让$I_+(v';sI_A')$和$I(v;s)$表示这些数据和分裂字符$(a_+,a_+)$和$(a,a)$的两个商积分，其中$a=\nu^{-1}\upsilon_1^d$和$a_+=a\upsilon_1$。

使用商概率测度沿$A$取常数项。在线坐标中，这是$\mathbb A_E^N/E^N$和$\mathbb A_E/E$上概率测度乘积的前推。后者在自伴坐标中通过$b\mapsto b+\bar b$映射到中心。在目标上写下$m_X(c,h)$代表由$c^{-1},h,\bar c$执行的利维。岩泽密度的商是固定正因子$c_{\mathrm{Iw}}$的$|c|_E^{r+1}\,d^\times c\,dh\,dk$倍。这里，$E^\times\backslash\mathbb A_E^\times$上的$d^\times c$是由阿代尔的乘法哈尔测度和$E^\times$上的计数测度导出的，$dh$是$U(V)$上给定的商测度，$dk$是$U(V_+)$最大紧子群上的固定测度。事实上，$m_X(c,h)$的共轭作用于行列式范数$|c|_E^{-r}$的水平根，并通过$E^+$-范数$|c|_E^{-1}$的$(c\bar c)^{-1}$作用于其$E^+$-中心。这给出了岩泽公式中的逆模特征。

让$m_A(u,g)$通过$u,g,\bar u^{-1}$作用于$W_+$。我们用$u=1$或$r=N$。首先对 theta 和的中心进行积分，使有理向量$x\in V_+$与$k_A$收缩后具有各向同性。术语$x=0$消失了，因为$sI_A'$和该术语中的变量行都在标记的位置杀死了$k_A$。在其余向量上，有理群通过维特扩展在各向同性线上传递。展开他们的稳定器，然后在所选行上写下向量$\xi k_X$，$\xi\in E^\times$。对于水平平均值，通过共轭转置并乘以$\xi$来改变其有理加坐标。这引起了紧加商的自同构，因此概率测度保持固定。结果是两对同时存在零项，并在 Hom 空间中的行$k_X k_A'$中保留坐标$\xi$。在该混合模型中，两个残差各向同性坐标是$k_X k_A'$和$\ell_X\ell_A'$。第一个切片写为$\mathcal L_+(\xi)$，第二个切片写为$\mathcal L_-(\xi)$。具有固定自对偶加法测度的泊松求和在两个极化中给出相同的周期θ和。它在剩余双曲坐标中的公共零项被取完之后应用。通过混合模型 theta 估计，总和在每个固定群参数处绝对收敛。下面的有限计算在两个偏振中都给出了$\xi=0$处的零。因此常数项是积分的$c_{\mathrm{Iw}}$倍

$$
\Theta_0(c,h,k)=|c|_E^{r+1}
 \sum_{\xi\in E^\times}
 \theta\!\left(\mathcal L_\beta(\xi)
     \omega_{a_+,a_+}\bigl(m_A(u,g),m_X(c,h)k\bigr)f'\right)
$$

在显示的商岩泽坐标上，选择$\beta$之一。原始接收器和根式上的积分首先可以通过原始行数据和有限接收器体积的统一目标界限在根式商的紧凑表示上互换。下面检查展开表达式的绝对可积性。对于该检查，按各向同性线对有理向量进行分组。固定线的被加数是$\Theta_0$，具有完整的$\xi$-和和岩泽密度。一旦$\int|\Theta_0|$有限，非负函数的商积分公式给出了分组线被加数的绝对值之和的可积性。这证明了展开它们的总和是合理的。

霍姆空间中消除的公共各向同性坐标是$W$到$k_X$、$\ell_A$到$k_X$、$\ell_A$到$V$三个块。这些坐标的行列式是

$$
D=c^{-(N+1)}\bar u^{r+1}\det(h)/\det(g).
$$

最后消除的坐标将该行列式乘以$\overline{cu}$（对于$\mathcal L_+$）和$(cu)^{-1}$（对于$\mathcal L_-$）。混合模型零项对消除的坐标有贡献$\upsilon(\det)^{-1}|\det|_E^{1/2}$。接下来是改变自对偶傅里叶积分中的变量并取其半密度，具有分裂特征$\upsilon$。它的角度因子与两种偏振一致，因为$\upsilon(\bar x)=\upsilon(x)^{-1}$。两个残差切片参数分别变为$\xi cu$和$\xi\overline{cu}^{-1}$。将零项乘数与两个分割字符相结合，在输入$x=cu$时给出，

$$
|u|_E^{r+1}\nu_{\rm bc}(x)|x|_E^{-d-1_{\{\beta=-\}}}
$$

次下威尔动作同人物$(a,a)$。在本次计算中，两个新的列维行列式对分裂特征的贡献为$a_{+,{\rm bc}}(x)^{-1}=\nu_{\rm bc}(x)\upsilon(x)^{-N-2}$。额外的因素是在$u$的规定范围内的$\upsilon(u)^{r-N}|u|_E^{(N-r)/2}=1$。

将$\mathbf a$写为固定Weil标度理想，具有有限部分$\alpha$和无限分量$(2\pi\operatorname{Im}\tau(j_E))^{-1/2}$。在$\mathbf a\,y$处，切片$\mathcal L_\beta$具有实向量$\mathcal S_\beta(y_\infty)v'$，混合模型切片位于其最后一个坐标，其他新坐标为零。其有限向量为较小的标准向量乘以

<a id="grh-eq-exchange-line-slice"></a>

$$
\lambda_\beta G_\chi\,
  1_{\{y_f\ {\rm integral\ off}\ S\cup\bar S\}}\,
 \frac{\chi^{-1}_0(y_S)}{\chi^{-1}_0(\varpi_S\bar y_S)} .
\tag{75}
$$

这里$\chi^{-1}_0$将局部整数单位的反字符扩展为零，如果分母消失，则商被赋值为零。非零$\lambda_\beta$是适应的混合模型真空对剩余真空的值。这取决于两个框架和 Weil 归一化。为了验证[(75)](#grh-eq-exchange-line-slice)，在两个适应框架中表达堆叠矩阵。在常见的顺序$1,N,1$中，结果是块上三角，对角线$y_S,[s;Y],t$或$t,[s;Y],y_S$处于另一个极化。频率为零时的非对角混合模型积分超过第一卷的整格。更明确地说，行坐标的目标更改将$(v,z_b,z_r,w)$发送到$(z_b,k_Xv+I_Xz_r+\ell_Xw)$，并应用固定的行顺序。如果$Q_\sigma$是行的这种变化，那么帧变化的行列式是$\chi^{-1}(\det(P_A^{-1}Q_\sigma))$并且模数为1。$v\in S$处的剩余标量积分为

$$
\int_{\mathcal O_v}(\chi_v^{-1})_0(t)
                   \psi_{0,v}(\bar y_vt)\,dt
    =g_v\chi_v(\varpi_v\bar y_v)
                     1_{\{\varpi_v\bar y_v\in\mathcal O_v^\times\}},
$$

其中$y_v$上的条表示共轭局部分量。这里$\psi_{0,v}$有导子$\mathcal O_v$，$g_v$是$t\mapsto\psi_{0,v}(\varpi_v^{-1}t)$的归一化剩余高斯和。划分为剩余类，当频率估值低于$-1$时，使用$\varpi_v\mathcal O_v$平移获得零。当频率为整数时，驯化特性之和为零。单位情况遵循缩放剩余变量。因此$G_\chi$是$g_v$乘以所指示的帧字符和$|G_\chi|^2=\prod_{v\in S}q_v^{-1}$的乘积。在所有其他地方，真空都提供了[(75)](#grh-eq-exchange-line-slice)中的整体支持。

设$c_0$为$\bar S$和$\bar c_0|_S=\varpi_S$支撑的有限伊代尔，并把$K=c_0^{-1}\mathbf a$，$c_0$无限延伸一。[(75)](#grh-eq-exchange-line-slice)中$\lambda_\beta G_\chi$之后的因数为$F(y_f c_0)$，其中

$$
F(z)=1_{\{z\ {\rm integral\ off}\ S\cup\bar S\}}
           \frac{\chi^{-1}_0(z_S)}{\chi^{-1}_0(\bar z_S)} .
$$

对于$s_0>1$，下列有限伊代尔上的积分绝对收敛，等于$\eta_\beta L^S(s_0,\nu)$

$$
\int F(z)\nu_{\rm bc}(z)|z|_{E,f}^{s_0}\,d^\times z .
$$

事实上，在有限单位上，驯服定律给出了$F(z)\nu_{\rm bc}(z)=1$。将它们的翻译用与$S\cup\bar S$素数的整数除数分开。每个贡献其欧拉因子系数乘以有限单元的固定质量$\eta_\beta$。这里的哈尔测度是对$E_\infty^\times$进行乘法Haar后得到的有限伊代尔的因子。它独立于角色及其支持。

对于真实的$\sigma_0$，请输入$\Theta_{\sigma_0} =|cu|_E^{\sigma_0}\Theta_0$。在$+$极化处放置$s_0=e+1+\sigma_0$，在$-$极化处放置$s_0=-e-\sigma_0$。将$\xi$与$E^\times\backslash\mathbb A_E^\times$展开，然后使用$y=t_\beta(\xi'cu)K^{-1}$，其中$t_+(x)=x$、$t_-(x)=\bar x^{-1}$和$\xi'=t_\beta(\xi)$。这些对合将有理单位转化为有理单位并保留乘法 Haar。而且$\nu_{\rm bc}\circ t_\beta=\nu_{\rm bc}$。变量变化后的有限部分是前面的泰特积分。实部是下θ评估的积分

$$
\prod_\tau(a_\tau/|a_\tau|)^{2\mu_\tau}
                   \prod_\tau|a_\tau|^{2s_0}\,
  \mathcal S_\beta(a)\,
        \omega_\infty(1,k_\infty)v'
        \qquad (a\in E_\infty^\times).
$$

用$\mathcal C_\beta(s_0)v'$表示该向量在$k,a$上的积分。$k$的有限部分将较大的标准数据固定在大分裂特征下，因为其变量行的左乘以反因子改变特征。对于实积分，使用混合模型估计

$$
(1+\|a\|)^M\,\operatorname{mom}_j(\mathcal S_\beta(a)v)
       \le C_{j,M}\operatorname{mom}_{j+M}(v).
$$

接下来通过海森堡高斯平移来表达实振子向量，对每个平移高斯进行切片，并使用加权三角不等式。$k_\infty$-平移的紧集具有一致的矩界限。因此，对于所有有界$s_0$，每个时刻都可以在无穷大处积分，而对于$s_0\ge1$，每个时刻都可以在零处积分。下 theta 评估在$h$中统一受固定矩乘以常数$g,s$的限制，因为其有限标准行是满射的。这些界限证明了$s_0>1$的绝对展开并给出了公式

<a id="grh-eq-exchange-line-mellin"></a>

$$
\int \Theta_{\sigma_0}
   =\eta_\beta\lambda_\beta G_\chi\,\nu_{\rm bc}(K)
                     |K|_E^{s_0}L^S(s_0,\nu)\,
                  I(\mathcal C_\beta(s_0)v';s)(g).
\tag{76}
$$

如果是$e\ge0$，请选择$(\beta,z)=(+,e+1)$；如果是$e<0$，请选择$(\beta,z)=(-,-e)$。设置$L=z+1$。公式[(76)](#grh-eq-exchange-line-mellin)及其绝对可积性证明给出了原始周期被积函数在$\sigma_-=-e-L$和$\sigma_+=L-e-1$处的收敛性。这些有$\sigma_-<0<\sigma_+$。两个端点使用相同总和的两个偏振。它们的绝对值在封闭间隔上主导梅林被积函数。因此，原始梅林积分在那里绝对收敛且连续，并且对于实部在开区间内的复参数而言是全纯的。通过混合模型估计，[(76)](#grh-eq-exchange-line-mellin)的右侧连续为$s_0\downarrow1$，并且$L^S(s_0,\nu)$在\[[40](#grh-bib-tatethesis), §4.4\]处延续。因此，通过取整个有限 Tate 因子的极限，在临界情况$z=1$中，[(76)](#grh-eq-exchange-line-mellin)在$\sigma_0=0$处也成立。这种连续性的使用发生在分期之后。

写$f_{\rm cone}=\mathcal C_\beta(z)v'$，常数项为$\gamma I(f_{\rm cone};s)(g)$，其中

$$
\gamma=c_{\mathrm{Iw}}\eta_\beta\lambda_\beta G_\chi\,
                     \nu_{\rm bc}(K)|K|_E^zL^S(z,\nu).
$$

由于正角权重和[(73)](#grh-eq-exchange-normalized-values)的赫克非零参数，1 处的值不为零。从$|K|_E=|\mathbf a|_E\prod_{v\in S}q_v$开始，[(73)](#grh-eq-exchange-normalized-values)中的高斯范数和连续乘积的商给出

$$
|\gamma|^2\Pi_S(\nu,e)
 = C_{\rm step}\Pi_S(\nu,e+1),\qquad
 C_{\rm step}=\bigl|c_{\mathrm{Iw}}\eta_\beta
                       \lambda_\beta|\mathbf a|_E^{z}\bigr|^2>0 .
$$

对于负数$e$，乘积的商与$\Pi_S(\nu,-j)=\Pi_S(\nu,j)^{-1}$相同。$C_{\rm step}$中的所有因素均与驯服性状和标记集无关。

<a id="grh-heading-82"></a>

##### 与小边项组成。

使用源$W_+$和目标$U'$等级$b$的小内核。分裂的人物是$(\nu\upsilon_1^{d+1},\upsilon_1^b)$。它对分割对的相对半部分的有限测试是$sI_A'$的标准列数据的转置。在$m_A(1,g)$的常数项中，$U'$中的每个非零各向同性向量的贡献为零。事实上，相应的零项泛函在目标混合模型中沿各向同性方向的平移下是不变的。在标记处，命名数据中的变量满射到$U'$上，因此通过与非零各向同性向量收缩获得的行在支撑上不为零。在该位置对足够大的紧致可加性子群上的海森堡相位进行平均会杀死这个有限测试。这样的子群通过紧支持和避免零而存在。零向量贡献了$s$的较低标准列数据、零处的实际切片以及$\operatorname{Hom}(W_+,U')$的自适应分裂的固定非零真空因子$v_A$。这里$I_A'I_A=1$给出了下限检验。相同的统一目标界限证明了两个商积分的合理性。

假设扩大等级的恒等式具有系数$c_+$和$D_+|c_+|^2=\Pi_S(\nu,e+1)\ell(\nu)$。如果将$V_+$放入另一个相同符号模型的适应框架中，则将有理点和有限框架一起移动。这保留了给定的组测量并将内核乘以酉行列式相位$a_{\rm mov}$。移动后的大积分等于原积分的$a_{\rm mov}$倍，则较小阶的系数为

$$
c=a_{\rm mov}\,v_Ac_+/\gamma,\qquad
 D_{\rm low}=D_+ C_{\rm step}/|v_A|^2,\qquad
 D_{\rm low}|c|^2=\Pi_S(\nu,e)\ell(\nu).
$$

实向量是$f_{\rm cone}$，小切片为零。连续调整的单平面移除给出了这些关系的乘积。零切片组成是因为各向同性坐标是具有相同自对偶测度的直和。

对零秩特化中使用的行列式向量进行相同的删除。对于下行列式向量，设其$\tau$处的两个符号块指数为$j_\tau,j_\tau+2k_0$，$\mu_\tau=k_0+j_\tau$和$\dim W_+=2(k_0+q_{W_+})$。将其线性系数矩阵$F_0$推广为

$$
G=-\mathbf a_\infty^{-1}(k_Ak_X^*+\ell_A\ell_X^*)
                          +I_AF_0I_X^*
$$

在真实坐标中。等号行列式使用这个放大的矩阵。在实际振荡器变量的正值部分，混合切片在$Iu_+-(L+K)a$处求值，其中$I,L,K$是其适应的混合框架的中间块和各向同性块。接下来是对高斯及其相干平移进行切片。在双曲线框架中，两个额外的符号块对角线条目都是$a_\tau$。事实上，添加的二乘二块是$a_\tau 1_2$，它不会因从双曲线到符号框架的酉变化而改变。其余的行列式块是$F_0$的行列式块。因此，额外的共轭多项式因子为$\bar a_\tau^{2\mu_\tau}$，高斯贡献为$\exp(-\sum_\tau|a_\tau|^2)$。在目标实紧子群上，真空指数为$-j_\tau,-j_\tau-2k_0$，被两个行列式幂抵消。乘以锥体权重即可得到原始向量乘以

$$
\exp(-\sum_\tau |a_\tau|^2)
                 \prod_\tau |a_\tau|^{2(\mu_\tau+z)} .
$$

它的积分是有限的并且严格为正。将放大的矢量除以该积分（包括固定的紧凑体积）就得到了所要求保护的原像。

最后，在对[(78)](#grh-eq-comparison-normalized-global-exchange)中的小对求逆时，选择范数$-1$的固定有限积分伊代尔$t$，并在Hom空间上使用$(1,t\alpha/\bar\alpha)\epsilon_WY^*\epsilon_U$，其中$\epsilon_W,\epsilon_U$为其符号矩阵。这将归一化振荡器模型识别到模一的固定相位$d_{\rm flip}$并保留酉商测量。在列测试中，对标记为共轭一半的评估插入标量乘以$t$，因此进入阶段$\chi(t)^b$。交换后的第二个特征$\upsilon_1^b$的小内核是按其原始顺序的字符$(a,a)$的小积分的$d_{\rm flip}\chi(t)^b a(\det g)^{-1}$倍。带有$(a,a)$字符的大内核与手稿中的$(a,1)$有相同的差异$a(\det g)^{-1}$。

<a id="grh-sec-exchange-equal-rank"></a>

### 11.9 等秩周期与交换常数

对于承认适应双曲平面的偶数阶空间$Z$，在$g$处为等阶theta积分写$J_Z(v,\nu;g)$，并带有两个分裂字符$a_Z=\nu^{-1}\upsilon_1^{\dim Z/2}$。其有限检验是所选半部的积分单位矩阵和其他地方的标准真空的逆行列式特征。

<a id="grh-lem-exchange-equal-rank-constant"></a>

**引理 11.6**. 假设驯服支持$S$非空。对于快速$v$，$J_Z(v,\nu;g)$在$g$中是恒定的。

*证明。* 在选定的分割对上，[11.6](#grh-sec-exchange-fourier-determination)节中使用的方块平均值是$\Phi(D)\chi_N(\det D)$在完整的一般线性群上的积分，与$N=\dim Z$。$D$乘以$a$的左右平移均将该平均值乘以$\chi_N(\det a)^{-1}$。 Weil 表示中的两个线性作用具有相同的行列式和乘数。在分流接收器处，该乘数是$(a_Z^{\rm bc}\upsilon^{-N})(\det a)|\det a|_w^{-N/2}$，在该因子上是$\chi_N(\det a)^{-1}$。因此，源翻译与逆接收器翻译具有相同的效果，后者在接收器积分下消失。这证明了整个分裂群下的右不变性。

设$w$为$E^+$的一个选定分割点。群 $\mathrm{SU}(Z)$ 是单连通群并且绝对几乎简单，在 $w$ 处它是 $\mathrm{SL}_{\dim Z}(E^+_w)$，它是非紧的。远离 $w$ 的强近似适用于 \[[32](#grh-bib-platonovrapinchuk), §7.4, Theorem 7.12\]。对于 $s\in\mathrm{SU}(Z)(\mathbb A)$，用有理 $\eta$ 近似 $w$。通过右侧乘法器 $g_w^{-1}\eta_w^{-1}s_w g_w$ 校正 $\eta g$ 中 $w$ 处的分量。连续性和两个不变性给出 $J_Z(v,\nu;sg)=J_Z(v,\nu;g)$。$U(Z)$ 的每个 adelic 行列式对于空闲 $t$ 来说都是 $t/\bar t$，由 Hilbert 90 表示。在几乎所有地方，我们都可以将 $t$ 作为一个单位，通过将局部原像除以基场均匀化器来消除其估值。直线 Levi $m(t,1)$ 具有行列式 $t/\bar t$。因此，$J_Z$ 通过这个列维因式分解，并且在抛物线的根式下已经是不变的，其行列式是 1。

应用[11.8](#grh-sec-exchange-one-plane)节的大边常数项，使提升两侧的间距相同。行数据的小辅助补码的秩为零。该公式在列维$m(t,1)$行对于每个$t$有效，因为两个等级相等。其右侧与$t$无关；左边的常数项就是$J_Z$的值。这证明了恒常性。 ◻

接下来，我们在评估等秩周期之前跟踪标量。假设$W$的排名为$N=2(k+q)$，每个无穷位有$q$个负号、$k\ge1$和$\mu_\tau\ge k$。让$Y=\mathbb H\oplus W$。将快速$v_1$固定为$(Y,Y)$。套装

$$
\lambda_\nu=J_Y(v_1,\nu;1),\qquad
 R_\nu=\frac{|\lambda_\nu|^2}{\Pi_S(\nu,\dim Y/2)} .
$$

上述匹配和单平面去除对于$W$给出了以下陈述，并且对于通过去除至少一个适应平面而从$Y$获得的任何较小的偶数阶空间$W_0$。令$U_0,V_0$的等级与$\dim W_0$相加，并将其负号与$W_0$的负号相加。写下$b=\dim U_0$和$e=\dim V_0-\dim W_0/2$。对于小对上的每个固定快速递减基准，大对上有一个固定快速递减基准和一个常数$D_0>0$，独立于$\nu$及其支持，有

<a id="grh-eq-exchange-implicit-constant"></a>

$$
D_0|c_\nu|^2=\Pi_S(\nu,e)R_\nu .
\tag{77}
$$

这里$c_\nu$将恒等式中的小积分与左侧的大积分相乘。

构造时，首先将小对的顺序更改为源$W_0$，接收器$U_0$相反，如[11.8](#grh-sec-exchange-one-plane)节最后的计算。用$U_0^-$表示该接收者。取顶部源$\widetilde W=\mathbb H^b\oplus Y$和顶部大接收器$U_0^-\oplus Y$。这里的大半阶和源半阶的差别是$\dim Y/2$。顶部的小真实基准是在相反的混合模型中构造的，方法是在要移除的平面的坐标中采用紧支撑的整数一的非负平滑因子乘以规定的下向量。零处的相反切片正是由与第[11.7](#grh-sec-exchange-top)节中相同的归一化高斯积分得到的向量。将该顶部基准与$v_1$一起用作$v$。顶级大接球手的符号和排名超过$V_0$的双曲线和。事实上，如果从顶部源中删除$a$个平面，那么

$$
a=b+\frac{\dim Y-\dim W_0}{2},\qquad
 \operatorname{neg}(U_0^-)+\operatorname{neg}(Y)
   =\operatorname{neg}(V_0)+a.
$$

在识别分离平面时，有限框架随空间移动，仅给出单平面计算中描述的相位。顶部系数匹配和引理[11.5](#grh-lem-exchange-fourier-determination)首先给出所有标准测试的交换。其标量由顶部光纤计算给出，其平方模量是$|\lambda_\nu|^2$的固定倍数。零阶$U_0$的情况正是顶部的等阶常量，没有$b$列可以匹配。每次移除时，$\Pi_S$中的指数都会下降 1，并且小的实际数据会传递到相反的零切片。因此，顶部等式、一个平面的标量关系以及零切片的乘积给出了$W_0$和[(77)](#grh-eq-exchange-implicit-constant)处标准测试中的规定恒等式。[11.6](#grh-sec-exchange-fourier-determination)节的有限平均和列平移将其扩展到每个伙伴。小翻转和两侧的因子$a(\det g)^{-1}$按上面的计算抵消。它们的相位绝对值为一。

我们证明可以选择$v_1$，使得$R_\nu$严格为正且独立于$\nu$。放$J=I_{2k}$。由于$E/E^+$在有限位处未分支，因此$W$及其标准实数符号与采用自适应有限框架的$\mathbb H^q\oplus J$等距。有理符号分解使用来自一个正坐标和一个负坐标的双曲对，并且它们的有限本原框架的补集具有相同的单模格类。因此$Y$可以被视为$\mathbb H^{q+1}\oplus J$。

如果$\lambda_\nu$对于每个快速数据在一个驯服$\nu$处都为零，则在该特征处使用源$X=\mathbb H^{2k}\oplus Y$、大接收器$J^-\oplus Y$和小接收器$J^-$。这里$J^-$与$2k$完全相反。在$J^-$的单模索引处如[11.7](#grh-sec-exchange-top)节展开。对于每个快速大数据，通过$Y$消失，贡献为零。事实上，有限切片是$J^-$处规定的有限切片和$Y$处的平方行列式检验的乘积；真实切片是纯张量通过分辨率转换为高斯变换的积分。根据引理[11.6](#grh-lem-exchange-equal-rank-constant)，每个纯张量上的$Y$-周期为零。顶部展开中的加权高斯边界证明了这种积分的合理性。

对于任何其他实符号型的满秩索引，在框架中的某个实位处都有一条正线。通过轨道积分中坐标的单位变化将其单位向量移动到固定的正子空间中。在$J^-\oplus Y$的$2k+q+1$个负坐标中，其框架最多使用$2k-1$个负方向。对于每个相干振子矢量，还取$Y$的$q+1$负源坐标的负投影。它们的跨度连同框架投影的尺寸最多为$2k+q$。选择垂直于该跨度的单位负线。沿该线的旋转固定框架并在稳定器整体中允许。如果旋转$\bar z$，则降维作用中的真空系数为$z^{p_Y-(\dim Y/2-\mu_\tau)}=z^{k+\mu_\tau}$。根据其选择，该线上的负源相干参数为零。通过全纯高斯展开，其余参数仅贡献$z$的非负幂。因此，圆平均值为零。更明确地，这些参数中的相干指数在圆上具有均匀收敛的幂级数，在积分之前向其施加正真空功率。所选择的线可能取决于相干向量：稳定器积分在每次这样的旋转下都是不变的，因此它在每个相干向量上的值为零。绝对的展开和连续性使每一个快速的数据都消失了。现在，傅里叶测定给出了标准测试中大 theta 积分的消失。

将$X$和$J^-\oplus Y$平面移去$2k+q+1$平面，得到$J$和零空间。对这个零阶接收器取较低的高斯分布，并通过[11.8](#grh-sec-exchange-one-plane)节中的锥满射性将其提升回楼上的行列式向量，用$j_\tau=\mu_\tau-k$。在楼上假定消失的情况下，较小的积分在每一步都为零，因为它的乘数不为零。在等级 0 和$g=1$处，有限真空值和实高斯都是 1，这是一个矛盾。这证明了某些快速的不消失$v_1$。

固定这样一个向量。将[(77)](#grh-eq-exchange-implicit-constant)与源$J$一起使用，首先使用接收器$V_0=J,U_0=0$，然后使用$V_0=0,U_0=J$。在第一个应用中，小数据是零级真空。如果$(J,J)$上的结果基准为$y$，则将其作为第二次应用中的小基准。两个标量$b_\nu,c_\nu$满足

$$
D_1|b_\nu|^2=\Pi_S(\nu,k)R_\nu,\qquad
 D_2|c_\nu|^2=\Pi_S(\nu,-k)R_\nu .
$$

在第一个恒等式中，乘以$a_J(\det g)^{-1}$将大内核转换为具有两个特征$a_J$的内核。小的零阶内核获得相同的因子。因此，在平方行列式检验中得到的$J$上的等秩 theta 积分是常数$b_\nu$。在第二个应用中，使用相同的方形基准和小积分下的两个特征$a_J$。积分超过$g\in[U(J)]$。两个群都是定群并且具有紧商，因此 Fubini 是适用的。在右边它产生$c_\nu b_\nu\mathop{\mathrm{vol}}[U(J)]$。左边的零阶输出是固定结果实际数据乘以$\mathop{\mathrm{vol}}[U(J)]$的值$d_0$。特别是$d_0=c_\nu b_\nu$。取绝对平方并使用$\Pi_S(\nu,k)\Pi_S(\nu,-k)=1$给出

$$
R_\nu^2=D_1D_2|d_0|^2.
$$

根据前面的结构，有些$R_\nu$是正数，而全部都是非负数。因此它们等于相同的正常数。[(77)](#grh-eq-exchange-implicit-constant)中的替换给出了所讨论的空间和正权重的归一化交换。

<a id="grh-thm-comparison-normalized-exchange"></a>

**定理 11.7** (常态化交换). 令$W,V,U$为阶$N,a,b$的有理符号形式，具有$N=a+b$、$a=b+2d$、$d\ge0$，并使用适应的幺模有限框架。假设$W$的负索引$q$是$V$和$U$、$N\ge2q+2$的负索引之和。令$\nu$的权重至少为$N/2-q$，并且驯服支持等于$\mathfrak m$下的非空集$S$。设置$\alpha=\nu^{-1}\upsilon_1^{N/2}$。对于$\operatorname{Hom}(U,W)$上的每个固定快速实数据$v$，$\operatorname{Hom}(W,V)$上有一个快速实数据$x$和一个正实数据$C$，两者都与规定权重的驯服特性和模数无关，

<a id="grh-eq-comparison-normalized-global-exchange"></a>

$$
\begin{aligned}
 \int_{[U(V)]}\mathcal K^{W,V}_{\alpha,1}[\Phi,x](g,h)\,dh
   &= c_{\nu,\mathfrak m}
        \int_{[U(U)]}\mathcal K^{U,W}_{\alpha,\alpha}
                                    [\Psi,v](h,g)\,dh,\\
 |c_{\nu,\mathfrak m}|^2&=C\Pi_S(\nu,d).
 \end{aligned}
\tag{78}
$$

函数$\Phi,\Psi$是$\nu$的驯服特征的伙伴，从$S$处的整矩阵进行零扩展。韦伊矢量的有限部分是远离指定测试的真空。特别地，[(78)](#grh-eq-comparison-normalized-global-exchange)中的积分是[5](#grh-sec-hermitian-spaces)节的度量中的商积分。

*证明。* 在[(77)](#grh-eq-exchange-implicit-constant)中取$W_0=W$。参数$k=N/2-q$为正，所需重量条件为$\mu_\tau\ge k$。[11.9](#grh-sec-exchange-equal-rank)节中$R_\nu$的固定正值给出$C=R_\nu/D_0$。 ◻

<a id="grh-sec-exchange-polynomials"></a>

### 11.10 交换中的行列式多项式

让$W$有签名$(p+a,q)$，让$U$有签名$(p,q)$和排名$b=p+q$。写出$V=I_a$、$N=a+b$，并假设$a=b+2d$、$d\ge0$、$N\ge2q+2$。$W$和$U$上的$q$负坐标以同样的方式排序。在引理[11.3](#grh-lem-exchange-finite-partners)的意义上使用$a+b$有限坐标的固定匹配。在每个实数位置$\tau$处，规定$d_\tau$个大小为$p$×$p+a$的矩阵$E_{\tau k}$。对于$X$上的$\operatorname{Hom}(W,V)$上的正变量块，令$P_V$为将$E_{\tau k}$叠加在$X_\tau$之上所获得的方阵的行列式的乘积。在$\operatorname{Hom}(U,W)$上放

<a id="grh-eq-exchange-matched-polynomial"></a>

$$
P_U=\prod_\tau
       \det(Y_{\tau,--})^{d_\tau+N-2q}
       \prod_{k=1}^{d_\tau}\det(E_{\tau k}Y_{\tau,++}).
\tag{79}
$$

特别是$Y_{\tau,++}$有$p$列。该公式中的空行列式是一。

<a id="grh-thm-comparison-theta-exchange"></a>

**命题 11.8** (行列式配对). 令$\alpha$在$\tau$处具有权重$q-d_\tau$，让$\Phi,\Psi$成为其驯服字符的倒数的伙伴，并取任何第二个分裂字符$\beta$。那么$c'$使得

$$
c'\,\Sigma_{K_{0,V}}\mathcal K^{W,V}_{\alpha,\beta}
                       [\Phi,P_V](g,\cdot)
   = \int_{[U(U)]}\mathcal K^{U,W}_{\alpha/\beta,\alpha}
                                    [\Psi,P_U](h,g)\,dh ,
$$

与

$$
|c'|^2=\frac{C'}{\Pi_S(\alpha^{-1}\upsilon_1^{\,b+d},d)} .
$$

常数$C'$取决于固定空间和计数$d_\tau$。它与规定的矩阵、点、驯化特征和模数无关。

*证明。* 首先取$\beta=1$。在较大的一侧，令$L_g$为由指示积分定义的实振子向量中的线性泛函，$g$为$W$变量。它在快速矢量拓扑中是连续的，在实数$V$群下是不变的。将所有指定行固定在$E_0=(1_p\ 0)$处，并调用所得多项式$P_0,Q_0$。在[(78)](#grh-eq-comparison-normalized-global-exchange)中使用$v=Q_0$。

对于单位圆上的$z$，令$t_z$通过$z^{-2}1_p,z^{-1}1_a$作用于$W$的正坐标，并通过恒等式作用于负坐标。让$o_z=z^{-1}1_a$放在$V$上。在大多项式模型中的运算

$$
(\det o_z)^{d_\tau}\omega(t_z,o_z)
$$

将最后$a$个正列之外的每个变量乘以$z$，并固定剩余的变量。事实上，在正列上，替换是$X\mapsto o_z^{\mathsf t}Xt_z^{-\mathsf t}$，而在负列上，两个矩阵是倒置的。真空系数$(\det o_z)^{(q-d_\tau)-q}$被显示的功率抵消。对圆求平均值将多项式限制为其最后$a$个正列。然后对$U(V)$进行平均，选择该方块在其左组下按行列式幂$d_\tau$进行变换的函数。这些形成了由$P_0$的相应因子生成的单线。事实上，这样的变换定律通过 Zariski 密度从酉群延伸到$\mathrm{GL}_a(\mathbf C)$，并且恒等式的评估决定了可逆矩阵上的多项式，因此无处不在。取所有实位给出图像$\mathbf CP_0$的一个投影。这个计算从多项式延伸到[(78)](#grh-eq-comparison-normalized-global-exchange)中的真实数据$x$。平均值在振荡器空间上是连续的，多项式是稠密的，并且最终图像是一条闭合线。将$x$处的值写为$\kappa P_0$。

在小的方面$\omega(1,t_z)Q_0=z^{a d_\tau}Q_0$。[(79)](#grh-eq-exchange-matched-polynomial)中的正行列式贡献$z^{-2p d_\tau}$，真空贡献$\det(t_z)^{-d_\tau}=z^{(2p+a)d_\tau}$。因此，将[(78)](#grh-eq-comparison-normalized-global-exchange)应用于$g t_z$并乘以$(\det o_z)^{d_\tau}$，使得右侧与$z$无关。左边的平均值是$\kappa L_g(P_0)$。这证明了$E_0$与$c'=\kappa/c_{\nu,\mathfrak m}$所需的相等性。

要改变行，请将右侧的$g$平移为正块上的酉矩阵$k$。通过刚才使用的行列式替换，这两个多项式被转换为$E_0 k^{\mathsf t}$的多项式，具有相同的因子$(\det k)^{-d_\tau}$。当固定位置上的所有$E_{\tau k}$都相等时，这就证明了恒等性。为了完整性，酉群是复一般线性群中的 Zariski 稠密。当参数为复数时，斜厄米矩阵的实基的指数乘积给出全纯局部坐标图，因为该基跨越$\mathbf C$上的矩阵代数。所有酉矩阵的多项式消失首先对实参数消失，然后根据恒等定理对复参数消失，从而在一般线性群上消失。这将相等行上的恒等式扩展到任意公共矩阵。

对于不同的行，传递到$E_{\tau k}$行的$p$行的外积。两个行列式表达式在所得对称张量中都是线性的。从大的方面来说，它的测试张量是$X_\tau$行的互补外积的$d_\tau$次方。在较小的一侧，它是$Y_{\tau,++}$列的外积的$d_\tau$次方乘以负行列式幂。两种外部产品都是可分解的。因此，两个映射都在可分解向量的$d_\tau$次方的范围的正交补上消失。双线性和厄米正交补在这里一致，因为跨度在坐标共轭下是稳定的。等矩阵恒等式证明了该跨度上的相等性。在每个$\tau$处应用这个可以给出所有规定矩阵的断言恒等式。

两个数据上的有限条件使得大核在完全有限稳定器下不变：其左行列式特征被伙伴变换定律取消。其在完整稳定器处的实数类和有限类转换都具有第一卷。最后将大边的第二个特征$1$替换为$\beta$，其核乘以$\beta(\det g)^{-1}$。将第一个$\alpha$替换为较小的$\alpha/\beta$，得到完全相同的因子。从$N/2=b+d$开始，$c'$的指定模数从[(78)](#grh-eq-comparison-normalized-global-exchange)得出。 ◻

<a id="grh-sec-comparison-forms"></a>

### 11.11 整比较形式

固定 $j$。这里，允许的扭曲 $\eta$ 的权重为零，并且在其支撑 $Q$ 的每个位置处都有非平凡的驯服残留特征。支持与其共轭不相交，并且 $\operatorname{N}Q$ 与 $gN$ 互质。琐碎的扭曲有空的支持。写入 $\mathfrak m=\prod_{w\in S_g}\mathfrak p_w$、$R=\mathcal O_E/\mathfrak m^2$ 和 $\mathfrak M_\eta=\mathfrak m^2\prod_{w\in Q}\mathfrak p_w$。以下所有内核均使用 [5](#grh-sec-hermitian-spaces) 节的措施。在 $\mathcal K^{X,Y}_{a,b}[\Psi,P]$ 中，有限向量在整矩阵上以指定模数为模命名 $\Psi$，并且在其他地方是真空。其实向量为 $P$ 的 Fock 向量。这是在乘以下面的 CM 周期标量之前定义的下降内核中的真空。$K$ 级别的类和是除以 $\mathop{\mathrm{vol}}K$ 的商积分，如部分 [5](#grh-sec-hermitian-spaces) 中所示。

将接收器$I_{r+t}$拆分为$V''\oplus V^\circ$，等级为$n''=r+9m+1$和$n^\circ=t-9m-1$。$V''$ 的坐标是行坐标、 $3m$ 填充坐标和 $I^\flat=I_{6m+1}$。按此顺序，在有符号空间中读取时，填充为 $I_j^-\oplus I_{3m-j}$。将 $r$ 行的坐标嵌入写入 $V''$ 中，写入 $J$，将其坐标嵌入写入 $V^\circ$ 中，写入 $Z$。接收器的原始内含物是 $(0,Z)^{\mathsf t}$。令 $p_j=k+j-1$ , $h'=h_2-\lfloor(t+1)/2\rfloor$，并把

$$
L^+=I_{3m-j}\oplus I^\flat\oplus I_{3m},\qquad
  C=I_{3m},\qquad C^\pm=I_{2m}\oplus I_m^-.
$$

因此$C^\pm$有签名$(2m,m)$。

索引$i$由$s_i\in\operatorname{Mat}_{3m,n''}(R)$、主同余层$\mathfrak m^2$的$U(I^\flat)$的类$c_i^\flat$组成，并且在每个$v\in\Phi$、$h'$个$I^\flat$的$2m$行索引的有序列表。在$c_i^\flat$处选择其格的短有理基并将其基向量放入矩阵$D_i^\flat$的行中。主同余层$\mathfrak m^2$的每个$i$和$U(V^\circ)$的每个班级$c$有一个表条目$\zeta_{i,c}$。它的值空间是形状$k^-$在$V^\circ$上的负Weyl表示。给表空间$\mathcal T_j$Weyl 乘积之和，每个条目有一个被加数。它的钩整数$h_j$是该形状的最高次多项式与其自身的费歇尔乘积，乘积超过$v\in\Phi$。

令$Q_{i,\lambda}$为$L^+$变量中的以下坐标多项式。在$v$处，为每个$a<p_j$取$k_a^+(v)$个决定因素。每个都是通过将$2m$个向量堆叠在变量行上方而形成的。对于$0\le b<2m$，如果$a+b<p_j$则使用编号为$a+b$的正行向量，否则使用编号为$b$的正填充向量。使用变量行上方的$D_i^\flat$中指定的$2m$行，为每个$h'$个有序列表取一个附加行列式。在这两种情况下，列都是通过$2m$载体坐标和$n''$变量坐标与$p_j$正行坐标和$L^+$坐标的固定匹配来排序的。将这些决定因素乘以所有位置和列表。分离第一个$p_j$变量列，并使用$x\mapsto P_x$和[10](#grh-sec-denominators)节中的 格拉姆 矩阵在$V''$的正 Weyl 坐标$\lambda$中展开该多项式。该展开式的系数为$Q_{i,\lambda}$。这也为具有重复索引的列表定义了它们。

载体中使用的零权字符暂写$\chi_\eta^{\rm glob}=\chi_g^j\eta$，并放入

$$
a_j=\upsilon_1^{r_-},\qquad
  b_\eta''=\mu_j^0\eta\,\upsilon_1^{\,j+(t+k-1)/2},
 \qquad b^\circ=\upsilon_1^{m/2-j}.
$$

这里$r_-$是$W_j$的负号的个数。两个接收者分裂字符相乘为$b_\eta''b^\circ=\mu_j^0\eta\,\upsilon_1^{(r+t)/2}$。令$\chi_\eta$为$\chi_\eta^{\rm glob}$的驯化留数特征的乘积，从$\mathfrak M_\eta$减少到无平方模量。籽粒中使用的$R$上的原始字符表示为$\mathbf e_R$和$f_i(v)=\mathbf e_R(\operatorname{tr}(s_i v))$。在矩阵$z$上从$L^+$到$V''$模$\mathfrak M_\eta$，使用函数

$$
\Psi_i^+(z)
   =1_{\{z_{\mathrm{off}\ C}\text{ 为指定的包含映射}\}}
       \sum_{A\in\mathrm{GL}_{3m}(R)}
             f_i(\overline{z_C}A).
$$

规定的包含将$I_{3m-j}$和$I^\flat$放在各自的块中，$\overline{z_C}$中的横线表示减少到$R$。对于$c'\in U(C)(\mathbb A_f)$，令$\Xi_\eta(c')$为$c'$处$\mathcal K^{I_m,C}_{\chi_\eta^{\rm glob},1}[1,1]$的$U(I_m)$的最大级别类别总和，模数为1。线乘器的坐标为

<a id="grh-eq-comparison-line-def"></a>

$$
\begin{aligned}
Y_{\eta,i,\lambda}(h)
  ={}& \mathcal K^{I_j^-,V''}_{\upsilon_1^j,b_\eta''}
                     [1_{\mathrm{inc}},1](1,h) \\[-2pt]
  &{}\times
   \sum_{[c']}\frac{\Xi_\eta(c')}{|\operatorname{Aut}(c')|}
   \mathcal K^{L^+,V''}_{b_\eta'',b_\eta''}
       [\Psi_i^+,Q_{i,\lambda}]\big((1,c_i^\flat,c'),h\big) .
\end{aligned}
\tag{80}
$$

显示的两个内核具有模数$\mathfrak M_\eta$。$c'$以上班级总和达到最高水平。在第一个内核中，规定的列是$I_j^-$填充。

放入$w_i=(s_i,\pi_{\mathfrak m}1_{n''})^{\mathsf t}$，其中符号表示垂直堆栈，并令$J_{\eta,i}$为矩阵的标准紧凑子群中的逆图像，该矩阵固定$J$之外的列以$\mathfrak M_\eta$为模，其中$w_i\overline D=w_i$超过$R$。下面几行的同余意味着$D\equiv1\pmod{\mathfrak m}$。为下面构建的划分格写下$\gamma_i$，独立于$\eta$。

对于级别$J_{\eta,i}$的$h$、一个小类$c$和一个 Weyl 向量$v$，令$\delta_{h,c,i}(v)$为点形式，其特征为

$$
\langle \delta_{h,c,i}(v),H\rangle
   =\langle v,H(\mathop{\mathrm{diag}}(h,c)\gamma_i A)\rangle_{\rm Weyl}
$$

对于所有接收表格$H$。两个乘积在第二个变量中都是线性的，并且形式上的乘积是类和乘积。这里$A$是有限紧凑翻译，其$S_g$处的列给出原始包含$(0,Z)^{\mathsf t}$，其$Q$处的转置将$J$携带至原始包含。在$Q$处进行排列并在其他地方进行恒等式。根据该平移的分裂振荡器公式，其在$Q$处的留数函数为$\prod_{w\in Q}\chi_{\eta,w}(\det(T_w|_J))$，其中$T_w|_J$是$T_w$指定行的$r$×$r$块。这定义了具有原始驯服级别字符和规定的类别权重的点形式。取$\overline{\beta Y_{\eta,i}(h)}$和$\zeta_{i,c}$的嘉当积作为其值，将最高的次多项式送至两个最高的次多项式的乘积。非零标量$\beta$是所有扭曲所共有的。在$J_{\eta,i}$级将$(i,c)$和$h$上的点形态相加，将结果乘以$g^\Lambda$。这是$B_\eta\zeta$，

<a id="grh-eq-cartan-scale"></a>

$$
\Lambda=\sum_{v\in\Phi}\left(
 3m\sum_{a<r+9m+1} k^+_a(v) +
 (t-9m-1)\sum_{a<t-9m-1} k^-_a(v) \right).
\tag{81}
$$

点形式包括残基决定性特征。它在相关单位行列式上的值是单位根。

我们构造了划分格并验证了其剩余条件。计算在选定的分裂位处进行局部计算。将$\mathfrak m$的局部生成器写为$\pi$，将两个被加数中的行的固定坐标嵌入写为$J$和$Z$。在这些坐标中，原始光线条件使用嵌入$(0,Z)^{\mathsf T}$，写为块列。将$s_i$提升至估价环，将$D_0$行作为$s_i$、$\pi I$生成的行格的基础。那么$U_0=\pi D_0^{-1}$是积分。在第二个被加数上输入$A_0=ZZ^{\mathsf T}+\pi(I-ZZ^{\mathsf T})$和$A_1=\pi ZZ^{\mathsf T}+I-ZZ^{\mathsf T}$。两个整矩阵

$$
C_0=\begin{pmatrix}U_0&JZ^{\mathsf T}\\0&A_0\end{pmatrix},
 \qquad
 G_0=\begin{pmatrix}D_0&-D_0JZ^{\mathsf T}\\0&A_1\end{pmatrix}
$$

有产品$\pi I$。将$\gamma_i$中所选位置的分量取为$C_0$，在其共轭位置处取共轭反转置，其他地方取恒等式。这是单一的，所选位置的$\pi\gamma_i^{-1}$减少为$G_0$。

令$X=(X_+,X_-)^{\mathsf T}$为余数矩阵对$\pi^2$取模的分块列。如果$G_0X=\pi(0,Z)^{\mathsf T}$，则下式给出$X_-=ZT$和$T=Z^{\mathsf T}X_-\equiv I\pmod\pi$。上式为$D_0(X_+-JT)=0$。对于$Y=T^{-1}$来说，这相当于

$$
X_-Y=Z,\qquad
 \begin{pmatrix}s_i\\\pi I\end{pmatrix}X_+Y
      =\begin{pmatrix}s_i\\\pi I\end{pmatrix}J .
$$

事实上，堆叠的行和 $D_0$ 生成相同的行格，并且较低的方程强制这个独特的 $Y$。相反，任何满足两个块条件的 $Y\equiv I\pmod\pi$ 乘以 $Y^{-1}$ 都会得到 $G_0X=\pi(0,Z)^{\mathsf T}$。这证明了指标的同一性。此外， $\pi D_0\bmod\pi^2$ 具有行空间，除以 $\pi$ 后，包含在 $s_i\bmod\pi$ 的行空间中。因此其等级最多为$3m$。选择适合其内核的列基数，并将基差更改提升到估值环。第一个被加数中的 $\pi G_0$ 的最多 $3m$ 列可以在结果坐标中保留。

<a id="grh-heading-86"></a>

##### 线乘数的比例。

令$s_v=\sum_{a<n''}k_a^+(v)$为$v$处堆积的行列式的数量。行参数的相邻差值伸缩至

$$
s_v+j+(t+k-1)/2=w_j(v),\qquad
 s_v\le b_1+b_2+(m+1)h .
$$

只有单位间隙块的最后几行及其之后的行才起作用，因此每当形状具有高度为$a$的列时$n''+2m-a\le31m$。套装

$$
D_+=\sum_v\sum_{a<n''}(n''-a) k_a^+(v).
$$

$Q_{i,\lambda}$是$D_+$程度的同质。存在一个正整数$H_+\le D_+^{3D_+}$，其所有$H_+Q_{i,\lambda}$都在由短基矩阵的条目生成的环中具有系数。要看到这一点，请使用坐标的积分变化，以相反的顺序用高度的补色小数$n''-a$替换高度的小数$a$。雅可比次恒等式在提取行列式因子后给出了该映射及其积分逆，并通过同余识别两个格拉姆矩阵。互补Weyl表示的逆格拉姆矩阵是其积分Fischer矩阵除以其钩整数，如推论[10.5](#grh-cor-original-level-gram)的证明。取$H_+$为该整数。通过对称外幂张量，总次数$D_+$次次乘积的费希尔范数以$\sqrt{D_+!}$为界。这给出了$H_+$的规定界限，并表明它适用于所有选择。

如果短基数和$L^+$-变量的条目最多具有$g^4$模，则专用坐标向量在每个复嵌入处满足，

<a id="grh-eq-comparison-line-poly-bound"></a>

$$
\|Q_i(z)\|_{\rm Weyl}^2\le
       g^{279m\sum_v s_v}.
\tag{82}
$$

对于高度因子$a$，通过列操作去除正块中规定的上行。其余变量中的行列式采用$\det[X,Z]$形式，具有$a$个变量列，并且$Z$的固定列来自$L^+$变量和短基的指定行。如果$Z$有从属列，则行列式为零。否则将$X$正交投影到它们的补集。行列式成为身高的单一 Weyl 评估$a$，其平方范数为$\det(Z^*Z)$。使用实际列高和$n''=k+10m$个行列式中最多有$n''+2m-a\le31m$个固定列。阿达玛不等式将该范数限制为$((n''+2m)g^8)^{31m}\le g^{279m}$。嘉当积的范数至多是其输入范数的乘积，因为最高向量归一化是到最高权重被加数的正交投影。乘法得到[(82)](#grh-eq-comparison-line-poly-bound)。短基条目的共轭上的界限$g^4$来自于定格的短基估计。

对于两个确定的秩空间$a,b'$和一个齐次多项式$D'$的核，使用标量

$$
s(a,b',D')=(g^2)^{2fab'}\,\kappa_0^{ab'}
                    (g^2 d\,c_{\rm jet})^{D'} .
$$

它适用于以下情况：$qg^2$属于模数，余数值远离$q$进行积分，并且阿代尔的参数和多项式的系数在$\ell\nmid q$之上且在指定的嵌入处进行积分。事实上，有限加性正交性将命名向量写为真空位移的组合。乘以$(g^2)^{2fab'}$使得系数在$\ell$处积分，因为剩余环的大小除以$(qg^2)^{2f}$。在$\ell$，班次在$(g^2)^{-1}\widehat{\mathcal O}_E$。积分等距保留了这些位移，并且它们的有限韦伊乘子是单位。第[A.5](#grh-sec-standard-theta-products)部分的归一化真空$\kappa_0^{ab'}$和尺度$g^2 d\,c_{\rm jet}$处的积分射流估计给出了结果，包括$D'$级的因子。

当$q=1$时，两个等级最多为$40k$、$D'\le g$，所有残差值的共轭体最多具有$M$的模数，而$|\sigma z_i|\le g^4$为$|\sigma P(z)|\le B$时，缩放后的内核的共轭体最多具有$e^{x_1} M B$的模数。对于界限，命名公式的系数模之和最多为剩余环大小的$ab'$次方乘以$M$。将[(114)](#grh-eq-conjugate-vacuum-bound)应用到它的平移上，并将实多项式积分到高斯中。在共轭尺度$g^2 d\,c_{\rm jet}$处，阶数$D'$的高斯估计的平方半径为

$$
(g^4 d^2/\Omega)(2D'+2)R_0,\qquad R_0\ge0 .
$$

最多是$g^8 e^{2R_0}$。因此，齐次性将多项式限制为$B e^{D'R_0}$。剩下的高斯积分贡献$(2D'+2)^{fab'}$。连同命名因子和真空因子以及$(g^2)^{2fab'}$，其对数的界限为

$$
O_d\bigl((N_1ab'+1)^2+fab'\log(g(2D'+2))\bigr)<x_1 .
$$

该论证适用于坐标多项式的每个线性函数。使用[(82)](#grh-eq-comparison-line-poly-bound)中的 Weyl 对偶的单位球给出了 Weyl 范数中相同的界限。

[(80)](#grh-eq-comparison-line-def)中的负填充核通过共轭转换为定值核。对于等级$j,n''$的标准空间，令$\xi_-$为本次转换中的固定相位。定核具有字符$1,(b_\eta'')^{-1}\upsilon_1^{n''}$，其指示符是矩阵乘以固定有限积分伊代尔$v_-$与$v_-\overline{v_-}=-1$的余数的共轭指示符。通过在未分支的非分裂位置上的单位范数的满射性并在分裂对处使用$(-1,1)$来选择一次。按照这种约定，定核的共轭是负填充核的$\xi_-$倍。改变源厄米形式的符号与真实的 Fock 模型共轭。将有限坐标乘以$v_-$可以得到有限海森堡配对的相同变化，因为它的范数是$-1$。由此产生的阶段与角色和关卡无关。采取

<a id="grh-eq-comparison-beta"></a>

$$
\beta=M_g^2 H_+\,s(3m-j+6m+1+3m,n'',D_+)\,
             s(m,3m,0)\,\overline{s(j,n'',0)}\,\xi_- .
\tag{83}
$$

两个因素$M_g$清除了[(80)](#grh-eq-comparison-line-def)中两个最大水平总和中的稳定器。

要检查线规，请对未共轭的内核使用嵌入$\phi\circ\mathrm{conj}$，其中$\mathrm{conj}$表示复共轭。每个有限论证都承认在$\ell$以上的每个地方都有一个有理酉左传输进入积分图中。前两个标量内核的字符因子在传输参数上的指数为零。在最后一个内核中，让$\delta_h$为$V''$上的传输，$\delta_L$为$L^+$上的块传输。它作用于行列式多项式$X\mapsto\delta_h^{-\mathsf t}X\delta_L^{\mathsf t}$。按$D_i^\flat\mapsto D_i^\flat\delta_\flat^{\mathsf t}$输送短排。这些行在图表中是完整的，因为原始行属于$c_i^\flat$代表的格。将变换后的上行与变换后的变量行堆叠起来给出因子

$$
\prod_v\det(\delta_h^{-1}\delta_L)_v^{s_v}.
$$

Weil 核中参数的有限变化给出了相反的指数，因为$b_\eta''$具有权重$-s_v$。在第一列展开，剩下的坐标变化就是$\delta_h^{-1}$处的Schur动作。共轭后，这正是韦伊规中的传输。因此，该仪表中线值的每个坐标都是刚刚考虑的三个缩放积分内核的总和。这证明

<a id="grh-eq-comparison-line-integrality"></a>

$$
\big\|\overline{\beta Y_{\eta,i}(h)}\big\|_{\phi,h}\le1
                \quad(\ell\nmid \operatorname{N}Q),
\tag{84}
$$

其中$\|\cdot\|_{\phi,h}$是$h$处积分图中Weyl坐标的最大范数。

在$\eta=1$处，所有相关等级最多为$40k$。在应用任何嵌入之前，$\beta$中的阶段在负填充内核的转换下取消。除了三个核边界$e^{x_1}$之外，$\Psi_i^+$中的有限字符和、两类计数和$M_g^2$中的有限字符和的对数成本还受到$x$中的多项式的限制。事实上，$\Psi_i^+$中的总和最多有$|R|^{9m^2}$项，包括共轭，并且通过计算短碱基及其减少，两个类计数都以$\exp(x^{29}(1+\log g^2))$为界。标量$H_+$和边界[(82)](#grh-eq-comparison-line-poly-bound)具有对数成本$O(fmb\log b)$。自从

$$
fmb\log b+x_1+x^{O(1)}=o(rB_0),
$$

[(84)](#grh-eq-comparison-line-integrality)中的线值的每个共轭的平方Weyl范数最多为$\exp(rB_0)$。

<a id="grh-heading-87"></a>

##### 积分表图。

将$G_0$正列的基变化提升为积分可逆矩阵。除了特殊的$3m$列之外，$G_0$的那些列可以被$\pi$整除。因此第一个块上的$\gamma_i^{-1}$在那里有整数列，并且将其余的乘以$g$使它们也成为整数。正外尔格中的每个小数最多使用$3m$个校正列。在第二个块上使用相反权重的逆转置。该运算与有限嵌入共轭，并将其$n^\circ$列乘以$g$清除其反分母。在 Schur 坐标中，这给出

<a id="grh-eq-comparison-cartan-gauge"></a>

$$
\|\operatorname{Cartan}(y,\zeta)\|_{\phi,\mathop{\mathrm{diag}}(h,c)\gamma_i}
 \le |g|_\ell^{-\Lambda}
       \|y\|_{\phi,h}\,\|\overline\zeta\|_{\phi\circ\mathrm{conj},c}.
\tag{85}
$$

[(81)](#grh-eq-cartan-scale)中的两个指数计算的是所有小调中校正列的最大数量。混合权重的行列式指数是对偶性中使用的指数，因此不再给出分母。点形式的紧凑平移保留了规范，并且其驯服标量在$\phi$处具有绝对值一。最后$J_{\eta,i}$包含在主要标记级别中。通过在标记处进行还原以及第[5](#grh-sec-hermitian-spaces)节的迹论证，它的类稳定剂是微不足道的。结合[(84)](#grh-eq-comparison-line-integrality)和[(85)](#grh-eq-comparison-cartan-gauge)证明了满足推论[10.5](#grh-cor-original-level-gram)的共轭完整性检验的每个表的积分性质。

在$\eta=1$处，缩放线值的平方共轭Weyl范数以$\exp(rB_0)$为界。嘉当积的算子范数最多为具有最高向量归一化的一个。总和的平方范数中的其余因素由项数的平方、接收组中的类计数、$g^{2\Lambda}$和钩整数界定。为了限制这些，所有级别都包含在选定位置划分$\mathfrak m^2$的主同余层。通过计算整格的短碱基及其模数$\mathfrak m^2$的减少，类计数的界限如第[8](#grh-sec-short-comparison)节中所述。表索引在$\mathcal O_E/\mathfrak m^2$之上添加了积分框架和矩阵的选择，因此它们的对数计数受到固定的$x$幂的限制。负权重以$h$为界，这也使得钩整数多项式的对数在$x$中。正形状最多贡献$O(fmb)$到$\Lambda$，最多为$x$的固定幂：其行参数唯一可能较大的差异是从$k-1$行的长块到剩余$m$行的变化，这个差异是$O(b)$。因此，对于固定的$C$，超出线值的对数成本是$O(fmb\log g)+O(x^C)$。最多是$rB_0$，因为$r/k$趋向于1、$a\ge xb$、$m^2\le4x$和$\log g=O(\log b)$。这给出[(97)](#grh-eq-comparison-arch-table)。

<a id="grh-heading-88"></a>

##### 有限匹配。

将$U'=W_j\oplus I_j^-\oplus I_{3m-j}\oplus I^\flat$及其签名表格放入其中，并让

$$
b_{\rm car}=\mu^\flat
       \upsilon_1^{\,m+j+(t+k-1)/2-jh}.
$$

在$U(C^\pm)$上，在模数一处从$U(I_m^-)$取$1$的提升，在两个负块上使用字符$\upsilon_1^m,1$和多项式$\prod_v\det(X_{--,v})^{2m}$。用$\mathcal F$表示这个固定形式。定义

<a id="grh-eq-comparison-natural-def"></a>

$$
F_i^\natural(g')=
 \int_{[U(C^\pm)]}\mathcal F(x)\,
 \mathcal K^{C^\pm,U'}_{\upsilon_1^m,b_{\rm car}}
       [f_i,P_i^\natural]\bigl(x,(g',1,c_i^\flat)\bigr)\,dx .
\tag{86}
$$

模数为$\mathfrak m^2$。在$P_i^\natural$中，负行列式首先使用$j$负填充行，然后按递增索引顺序使用$W_j$的$m-j$负行，以及$C^\pm$的负$m$列。它在$v$处的指数是$s_v+n''+m$。每个堆叠行列式使用一个正行列式$\det(E'X_+)$，其中$E'$是其$2m$指定行的矩阵，$X_+$是正-正变量块。有序列表中的因子在其自己的块中使用$D_i^\flat$的行。这是命题[11.8](#grh-thm-comparison-theta-exchange)行列式配对右边的多项式，省略$I_{3m}$行。

令$K_{\eta,i}(g')$为$\mathcal K^{W_j,V''}_{a_j,b_\eta''}$与正Weyl向量$Y_{\eta,i}(h)$的多项式的$J_{\eta,i}$级和。其$T$上的残差函数为

<a id="grh-eq-comparison-column-datum"></a>

$$
1_{\{w_i\overline T=w_iJ\}}\,
       \chi_\eta\bigl(\det(T|_{J\times\{1,\ldots,r\}})\bigr).
\tag{87}
$$

条形再次表示减少到$R$，并且字符在非单位上扩展为零。

<a id="grh-lem-comparison-classwise-match"></a>

**引理 11.9**. 有标量$\kappa_\eta$和$C_j$这样

<a id="grh-eq-comparison-classwise-match"></a>

$$
F_i^\natural(g')=\kappa_\eta K_{\eta,i}(g'),
 \qquad |\kappa_\eta|^2\Gamma_j(\eta)=C_j .
\tag{88}
$$

每个$i,g'$使用相同的标量，$C_j$独立于$\eta$。

*证明。* 放$\alpha=b_\eta''\upsilon_1^m=\chi_\eta^{\rm glob} b_{\rm car}$。第一次交换时，小空格为$3m$级$C^\pm$，大签名空格为$3m+n''$级$C\oplus U'$，确定接收者为$n''=3m+2d_0$级，$d_0=(k+7m)/2$级。两个带符号的空间都有$m$个负坐标。$\alpha$的$v$权重是$m-s_v$，大等级至少是$2m+2$。使用$s_v$堆叠的$i$和$b_\eta''$行列式作为交换中的第二个分割字符。它给出一个标量$c_0(\eta)$，其平方模数是一个固定常数除以

$$
\Pi_{S_g\cup Q}\bigl(\alpha^{-1}\upsilon_1^{\,3m+d_0},d_0\bigr)
$$

如[(73)](#grh-eq-exchange-normalized-values)。本品中的字符为$\alpha^{-1}\upsilon_1^{3m+d_0}=(\nu_{j,0}\eta)^{-1}$，$\nu_{j,0}$为[11.4](#grh-sec-rank-one-height)节表中的第一个特征。

我们记录另外两次指定$\mathcal F$的交换。在等确定秩$m$处，使用小秩零、$d=m/2$、字符$(\chi_\eta^{\rm glob})^{-1}$和空行列式数据的交换。它给出了一个标量$c_-(\eta)$，除以零阶组的质量后，将行列式核的相应最大级别和变成$1$。其平方模的分母为$\Pi_{S_g\cup Q}(\chi_\eta^{\rm glob}\upsilon_1^{m/2},m/2)$。改变其源的符号并共轭给出$\mathcal F$中的负块因子。在交换另一个因素时，使用小签名空间$I_m^-$，大签名空间$I_m\oplus C^\pm$，以及等级$3m=m+2m$的明确接收者$C$。大空间上的分裂特征是$\chi_\eta^{\rm glob}\upsilon_1^m$，权重是$m$，具有零堆叠行列式。匹配的负行列式的指数为$4m-2m=2m$。标量$c_+(\eta)$的模平方有分母$\Pi_{S_g\cup Q}((\chi_\eta^{\rm glob})^{-1}\upsilon_1^m,m)$。将排名$m$中最大级别的第一个因子相加，并将两个匹配因子乘以 Weil 核的乘积公式。这给出了

<a id="grh-eq-comparison-carrier-average"></a>

$$
c_{\rm car}(\eta)\sum_{[c']}
  \frac{\Xi_\eta(c')}{|\operatorname{Aut}(c')|}
  \mathcal K^{C^\pm,C}_{\upsilon_1^m,\chi_\eta^{\rm glob}}
                       [\chi_\eta\circ\det,1](x,c')
       =\mathcal F(x).
\tag{89}
$$

这里左边的模是$\mathfrak M_\eta$。如果$\xi_C$是用于否定等级$m$源的固定相，而$v_-$是该变化中使用的有限积分伊代尔，则

$$
c_{\rm car}(\eta)=
  c_+(\eta)\overline{c_-(\eta)}\,\xi_C/
                      \chi_\eta(v_-)^m .
$$

在两个列块中，行列式基准位于$3m$级块中，另一个有限基准是真空。等级$m$块中的积分两侧使用相同的类别权重。因此，$\eta$级的音量不会进入$|c_{\rm car}(\eta)|$。

为了进行分类比较，让$A'$范围超过$\mathrm{GL}_{3m}(R)$。在第一次交换中使用残差函数

$$
\begin{aligned}
\Phi_i(M',M'')&=
       \chi_\eta(\det M'')
             \sum_{A'} f_i(\overline{(M'')^{-1}M'}A'),\\
 \Psi_i(N_C,N_U)&=
       \chi_\eta(\det N_C)\sum_{A'} f_i(\overline{N_U}A').
\end{aligned}
$$

当相应的行列式是非单位时，这些函数为零。对于可逆矩阵$D$及其逆矩阵的互补行和列，正方形块在固定块排序中满足$\det M''\det D=\det N_C$。它们的正交性给出$(M'')^{-1}M'=-N_U N_C^{-1}$。通过减少$-N_C^{-1}$重新索引$A'$，得到角色$\chi_\eta^{-1}$的伙伴身份。每个单位方块都提供所需的满秩支持。

在积分方面，$C$-核与$U'$-核的乘积是$C\oplus U'$上的核。对于每个$A'$，将其提升到载体组中标记的压块处，并通过该提升平移$x$。更明确地说，用$\Psi_{i,0}(N)=\chi_\eta(\det N_C)f_i(\overline{N_U})$，

$$
\Psi_i(N)=\sum_{A'}\chi_\eta(\det\widetilde A')^{-1}
                   \Psi_{i,0}(N\widetilde A').
$$

变量变化的决定因素抵消了每次平移的系数。因此，[(89)](#grh-eq-comparison-carrier-average)中对$c'$求和后的各积分是相同的。平均得出$|\mathrm{GL}_{3m}(R)|$。行列式数据的满秩支持使载体群快速衰减，因此积分和有限类和可以互换。

在类和一侧，为大小为$n''$的第二个正方形残差块写下$D$。函数$F(M')=\sum_{A'} f_i(\overline{M'}A')$通过左乘$J_{\eta,i}$的留数子群中的矩阵而不变，因为$s_i\overline D=s_i$在那里。因此，$\chi_\eta(\det D)F(D^{-1}M')$的最大级和是$1_{J_{\eta,i}}(D)\chi_\eta(\det D)F(M')$的$J_{\eta,i}$级和。事实上，由残差子组的陪集索引的翻译划分了单位正方形块，并且每个翻译都通过有限紧致动作翻译回来。将商积分除以子群的体积，将最大级别的类和乘以这些陪集的数量。真正的紧凑动作通过$\alpha$的权重恒等式来固定右侧的堆叠行列式向量。

$J$中的$D$列是身份的列，$J$中的列是[(87)](#grh-eq-comparison-column-datum)。展开其前$p_j$列中的正行列式乘积给出系数$Q_{i,\lambda}$。负填充具有多项式$1$。剩下的数据为$\Psi_i^+$，其$C$栏平均值为$F$，其他栏为规定夹杂物。这三个块上的核相乘并在$c'$上求和得到$K_{\eta,i}$。积分的正填充平行给出了因子$\det(E'X_+)$或$P_i^\natural$，而负指数则为$s_v+\dim(C\oplus U')-2m=s_v+n''+m$。

由此可知[(88)](#grh-eq-comparison-classwise-match)中的标量为$\kappa_\eta=c_0(\eta)c_{\rm car}(\eta)/ |\mathrm{GL}_{3m}(R)|$。三个赫克产品正是那些定义$\Gamma_j(\eta)$的产品，包括与$d=m/2$配对的符号$-1$。两个初始类和使用最大级别，并且$\kappa_\eta$分母中的组阶与$Q$无关。 ◻

定义小表 theta 函数为

$$
\theta_i^\circ(\zeta)(g')=
  \sum_c \overline{
   \mathcal K^{W_j,V^\circ}_{a_j,b^\circ}
         [1_{\{T=Z\}},P^-_{\overline{\zeta_{i,c}}}](g',c)} .
$$

其模为$\mathfrak m^2$，$P^-_\xi$为规定振子变量中的负Weyl多项式。小级别的稳定器是微不足道的。令$\mathcal E$为从$\mathrm{GL}_r(R)$到$\mathrm{GL}_r(\mathcal O_E/\mathfrak m)$约简的核，并令$\Delta_i$为$\gamma_i$在选定地点和其他地方的行列式伊代尔。分割格的有限 Weil 标量为

$$
\beta_i=\frac{(a_j)_{\rm bc}(\Delta_i)
                    \upsilon(\Delta_i)^{-r}}
                   {|\Delta_i|_{\mathbb A_f}^{r/2}} .
$$

这就是有限偏振中的行列式特征和$r$柱测度因子。特别是它是非零的并且独立于$\eta$。附加内容如下

<a id="grh-eq-comparison-adjunction"></a>

$$
\overline{\kappa_\eta}\langle F,u_\eta^* B_\eta\zeta\rangle
   =\sum_i a_i\int_{[U(W_j)]}
       \overline{F(g')F_i^\natural(g')}\,
       \theta_i^\circ(\zeta)(g')\,dg'.
\tag{90}
$$

这里$a_i=|\mathcal E|g^\Lambda\overline{\beta\beta_i}$。要获得附加，首先通过在其定义类展开来评估一点形式的 theta 积分。$\gamma_i$的有限平移贡献了它的Weil乘数。在选定的位置，其支撑条件为上面$G_0X$的方程。在指标总和的每一项上，变量在排名$r$组上提升$Y$。自$Y\equiv I$模$\mathfrak m$以来，所选位置的行列式字符不变；在扭曲的地方，提升就是身份。嘉当积的多项式是两个块上的正多项式和负多项式的乘积。因此，每个项在同一翻译参数处都带有一个大块内核和一个小块内核。对$h'$上的点形式求和，用带有行乘法器的陪集核代替大块核。在与$F$的配对中，$Y$每次提升的右平移保留了尺寸并固定了$F$。因此，每一项都给出相同的积分。乘以$\overline{\kappa_\eta}$将共轭陪集核替换为$\overline{F_i^\natural}$，并且与其他类索引相加得到$\theta_i^\circ(\zeta)$。这从陪集核比较证明了[(90)](#grh-eq-comparison-adjunction)。

<a id="grh-heading-89"></a>

##### 繁殖和分离。

我们在原来标记的地方记录等方差。令$\theta_\eta$为接收形式空间的完全下降。它对$e_0$部分的限制采用良好源形式中的值，并且在那里是$u_\eta^*$。事实上，对于$s=(s_w)_{w\in S_g}$来说，接收表格的显着动作是通过$\mathop{\mathrm{diag}}(s_w,1)$次$\prod_{w\in S_g}\chi_{\eta,w}(\det s_w)$的提升进行正确翻译。在源形式上，它是右译，提升了$s_w$。在分割矩阵模型中，同时源和接收器翻译保留了$S_g$处规定的包含。 Weil 行列式乘数是取共轭核之前显示的字符的倒数。这使得$\theta_\eta$下的两个动作相等，并且扭曲位置数据不受影响。特别是$\theta_\eta(e_0H)=e_0\theta_\eta(H)$。图像$Z_\eta$通过标记动作的附属性和单一性而位于$e_0$部分。

我们首先指定在两个不定群上使用的有限再现参数。令$S,T$为核中的两个空间，$T$为定值，$\dim T>2\dim S$，并使用未分支的分裂特征和有限向量$1_{\{X=e\}}$模$\mathfrak m^2$作为坐标嵌入$e\colon S\to T$。假设非零全纯 Fock 向量$v_0$在$U(S)$上具有归一化实矩阵系数$M_{\mathbf u}$，并且该系数是可积的。在主同余层$\mathfrak m^2$的每个确定类$c$处，取有限多个其福克向量跨越第二组上的实紧轨道$v_0$的多项式。然后在每$x$个功能

<a id="grh-eq-comparison-reproducing"></a>

$$
\psi\longmapsto
        \int_{U(S)(F_\infty)}\psi(xh)M_{\mathbf u}(h)\,dh
\tag{91}
$$

是对应θ 核配对的线性组合。这里$\psi$涵盖了主能级$\mathfrak m^2$的快速递减形式。

实际上，从任意目标参数中减去有理和紧凑有限转换，以将其简化为选定的类代表和真正的紧凑转换。紧凑有限因子固定命名向量和未分支的行列式特征。因此，这些有限多个配对的公共核包含在$v_0\otimes 1_{\{X=e\}}$的整个提升的核中。有了这个数据，标记位置处的分割有限范数系数就是一个正标量乘以主同余层的指标$\mathfrak m^2$。在分裂 Schrödinger 模型中，两个夹杂物必须满足$eD=e$模$\mathfrak m^2$，以便它们的内积非零，因此$D=1$，并且该值是$e$纤维的正质量。在剩余的有限位处使用真空。推论[11.2](#grh-lem-comparison-rallis-real-convolution)中稳定范围范数计算的混合形式则表明，对于每个快速减小的$\psi'$，零提升给出，

$$
\int M_{\mathbf u}(h)\,
           \langle \psi',R(h)\psi\rangle\,dh=0.
$$

在此计算中，混合测试消除了积分紧子群之外的有限平移，因此仅保留恒等陪集和正标记质量。$M_{\mathbf u}$的可积性和快速函数的有界性证明了与彼得松乘积的互换是合理的。卷积是连续且有界的。针对快速下降的测试函数的相同计算表明，它首先作为分布消失，然后逐点消失。这证明了[(91)](#grh-eq-comparison-reproducing)的内核包含。通过它们的联合线性映射，在有限多个线性函数因子的公共核上函数消失，给出断言的线性组合。

将其应用于具有负最高次向量的 $S=W_j,T=V^\circ$，其紧凑平移位于负 Weyl 表示中。这就是实际的小表功能。这里是$n^\circ>2r$。也将其应用于 $S=C^\pm,T=I^\flat$，与 $2m$ 列正最高行列式 $h'$ 在每个位置的乘积。自 $6m+1>2(3m)$ 以来，再现保持在这个等级。其多项式的实紧凑转换由 $D_i^\flat$ 的指定行的行列式跨越。对于每个类，将每个翻译行展开为该可逆短基的行的线性组合。行列式的多重线性和乘积的展开准确地给出了 $i$ 定义中的有序列表。此应用程序中的实际系数为 $M_{\boldsymbol\varsigma}$，其中 $\boldsymbol\varsigma$ 在正 $2m$ 行上具有值 $-h'$，在负行上具有 $6m+1$。所有规定的重量包括真空位移。

写$F_{\mathrm{hol}}=\overline F$。由引理[11.1](#grh-lem-comparison-rallis-injective)，良伴随词$u_1^*$成立。因此，通过刚刚证明的标记等变性，任何$F$都是$H\in Z_1$的完整后代。该下降中的联合最高多项式给出了行参数负数的最低紧凑权重$\mathbf k$的全纯$F_{\mathrm{hol}}$。写下$\mathbf w$作为未结合小粒的重量。其在符号$s$行和该符号中索引$o$处的值为

$$
j-m/2+n^\circ 1_{\{s=-1\}}
       +1_{\{s=-1\}}\sum_{o<a<n^\circ}k^-_a(v).
$$

对正行使用顺序$-1-o$，对负行使用顺序$o$。$K_{1,i}$中的正核有权重

$$
s_v+n''1_{\{s=-1\}}
     -1_{\{s=1\}}\sum_{o<a<n''}k^+_a(v).
$$

事实上，每个尺寸$a$的小数在$a>o$时恰好使用这一行，并且真空给出了前两项。$V$上的联合谐波中的相同计数使用这两个真空位移和两个次要列表的总和。因此$\mathbf k=\mathbf w+\operatorname{wt}(F_i^\natural)$。这些和按指定的顺序具有所需的紧凑优势。移动根的半和后，行参数的界限给出$|\mathbf k|\le 2b+r\le5b$。

对于符号相反的间隙，输入$a_-=m-j$。若为$a_->0$，则$p_j-1$加$w_j(v)$处的行参数至少为$h_2$，$p_j$加$w_j(v)$处的行参数至多为$-h_2$。在负图中，高度$a_-$的列在$-w_j(v)-\lfloor t/2\rfloor$处剪辑第一个参数，然后减去第二个参数和 1。因此它至少具有多重性$h_2-\lfloor t/2\rfloor-1$。每个负行都位于每个这样的列中。因此$\mathbf w$中任何负权重和正权重之间的差异至少为$h_2-t$。添加正核权重可以保留该下限。这里$h_2-t\ge300\nu$和$\nu=2ft^3$。当$a_-=0$时，不存在相反符号对。 θ 核有适度增长。产品$F F_i^\natural$快速且具有主要水平$\mathfrak m^2$，由[(88)](#grh-eq-comparison-classwise-match)在琐碎的扭曲处。

对于这些权重中的任何一个，$M_{\mathbf u}$是其全纯主次系数，在$1$处归一化。放$I_{\mathbf k}=\int |M_{\mathbf k}|^2>0$。圆参数中使用的界限是

<a id="grh-eq-carrier-moment-bound"></a>

$$
\int \|h\|^{6\nu}|M_{\mathbf w}(h)|\,dh
       \le (5b)^{7\nu} I_{\mathbf k},
\tag{92}
$$

其中$\|h\|$是最大阿基米德个算子范数。要将时刻限制在等级$n$的实位，请在两个符号块中写入$P,N$并设置$e=|\det h_{PP}|=|\det h_{NN}|$。等式由雅可比恒等式和$h^{-1}=Jh^*J$得出。根据符号酉方程，$h_{PP}$和$h_{NN}$的每个奇异值都至少为一。相同的方程将每个非对角线块与对角线块绑定，因此$\|h\|\le 2e$。一个符号块内的每个主小调的模数最多为$e$，由该块压缩上的外部功率限制。全部$P$和部分$N$上的小数与$N$内的补小数具有相同的模数，同样根据雅可比恒等式。

对于具有相反符号间隙$c$的权重，从所有条目中减去$P$上的最大权重。这通过模一的行列式改变系数。$P$上的新权重最多为零，而$N$上的新权重至少为$c$。主次公式中$P$上的权重加上一个大整数$L_0$，使这些平移后的权重全部超过$N$上的权重，然后除以$\det(h_{PP})^{L_0}$。分子是在整数阈值$a>0$上，权重移动至少$a$的指数上主要次要因素的乘积。对于$1\le a\le c$，次数是模一的整个行列式。在剩下的$a\le L_0$处，它的模数最多为$e$，由上面的两个次要界限决定。对于$a>L_0$，索引集为空。因此$|M_{\mathbf u,v}(h)|\le e^{-c}\le (2/\|h\|)^c$。对于一个确定的群体，使用$\|h\|=1$和与$e=1$相同的外部力量。

要限制标准球相对于$I_v=\int |M_{\mathbf k,v}|^2$的体积，请在恒等式附近使用相同的小公式，现在使用移位$2\sum_i |k_i|$。如果$\|h-1\|\le 1/2$，则主次式模数的对数以$2n\|h-1\|$为界。从$|k_i|\le5b$个起，最多有$20(n+1)b+2$个分子和分母因子。因此$|M_{\mathbf k,v}|\ge1/2$在半径$(200(n+10b+2)^5)^{-1}$的球上。半径为$R_0\ge 1$的标准球最多被该球的$(2000(n+10b+2)^6 R_0^2)^{2n^2}$个平移所覆盖。实际上，在真实的$2n^2$矩阵坐标和$\|h^{-1}\|=\|h\|$中使用欧几里得网络将环境网络距离转换为距身份的距离。这将其体积限制为覆盖数的$4 I_v$倍。在每个位置处以衰减指数$10n^3$积分到壳中，并在达到最大范数处的指数上加上$6\nu$。这些指数低于$300\nu$。对于$I_{\mathbf k}=\prod_v I_v$，界内因子的对数至多为

$$
6\nu\log 2+
  f\bigl(O(n^3)+2n^2\log(2000(n+10b+2)^6)\bigr).
$$

对于$n=r$来说，对于大的$x$来说，最多是$7\nu\log(5b)$，因为$t=5r$和$\nu=2ft^3$。对于下面使用的权重，等级为$3m$且相反符号间隙至少为$300\nu$，同样的界限也适用于$C^\pm$。

<a id="grh-heading-90"></a>

##### 通过载体核进行近似。

对于由主能级$(\tau_0)$固定的非零全纯快速递减形式$G$，其中$\tau_0$是纯虚数，假设其权重以模数为界以$B\ge2$为界，相反符号间隙至少为1，并且$0<\operatorname{Im}(\tau_0)_v\le L$与$L\ge1$。在具有$|G(x)|>\sup|G|/2$的点处，移动的格具有至少$(BL)^{-1/2}$的第一最小值。事实上，通过取其积分厄米平方的范数，较短的格向量$v$是各向同性的。将一阶单能沿$v$扩展到每个实数位置的复数参数$z$：

$$
U_v(z)=1-(\tau_0)_v(z-\mathrm i) v_vv_v^*J_v .
$$

其全纯评价具有理性单能和水平第一阶段。在$z=\mathrm i$处等于原始值。放$a_v=\operatorname{Im}(\tau_0)_v\|v_v\|^2$。每个$a_v$都是正的，因为非零有理向量的嵌入是非零的并且$\operatorname{Im}(\tau_0)_v>0$。又$\sum_v a_v<1/B$。在$U_v(z)$的三角分解中，平方对角线比率由以下的连续比率给出

$$
p_i(z)=1-2\operatorname{Re}\big((\tau_0)_v(z-\mathrm i)\big)
                       \sum_{l<i}s_l|(v_v)_l|^2 .
$$

接下来是$U_v(z)^*J_v U_v(z)$的主要未成年人。$p_i$为阳性。写$L_i=\log(p_{i+1}/p_i)$，它们的和为零，它们在正数块上的和是$\log(1+(\operatorname{Im}z-1)a_v)$。当$\operatorname{Im}z\ge1$时，$L_i$在正块上为非负，在负块上为非正。权重差距通过减去正块和来限制加权和。当$0<\operatorname{Im}z<1$时，反转这些符号并使用权重上的界限$B$将加权和限制为$-2B\log(1+(\operatorname{Im}z-1)a_v)$。这些界限最多给出模数$e^{2B a_v}/\sqrt{1+a_v\operatorname{Im}z}$的三角形特征。因此，全纯评估以$e^2\sup|G|$为界，并在$+\mathrm i\infty$处趋于零。它定义了$q=e^{2\pi\mathrm i z}$的有界全纯函数，其消失为零。施瓦茨在$q=e^{-2\pi}$处的束缚与$|G(x)|>\sup|G|/2$相矛盾。对于$F_{\mathrm{hol}}$，取$B=5b$、$\tau_0=\sqrt{-d}\,g$、$L=b^{23}$，得到$(5b^{24})^{-1/2}$。

载波$\mathcal F$非零。它的源是秩$m$的紧凑型，其接收器的秩是$3m>2m$，并且实数行列式向量在源上是不变的且非零。如果它的提升为零，最大真空的推论[11.2](#grh-lem-comparison-rallis-real-convolution)将迫使该系数对恒定源形式的积分为零。该积分是 Fock 范数的平方乘以紧凑实数源的体积。公式[(89)](#grh-eq-comparison-carrier-average)与$\eta=1$以及可逆行列式支持给出快速衰减。模数为 1 的定义核给出了最大有限级别，计算其负次数给出了正行上的全纯权重$0$和负行上的全纯权重$3m$。选择$x_0$和$|\mathcal F(x_0)|>\sup|\mathcal F|/2$。第一个最小值至少有$(5bx_1)^{-1/2}$，与$\tau_0=\sqrt{-d}$和$L=x_1$相同。

让$T'=W_j\oplus I_j^-\oplus I_{3m-j}$。在$P_i^\natural$中省略平坦行列式因子，令$v_0$为$\operatorname{Hom}(C^\pm,T')$上的$D_0$次多项式的福克向量。它是非零且独立于$i$。对于真实的$u$放在$C^\pm$上，$y$放在$W_j$上

$$
C(u,y)=\langle v_0,\omega(u,\mathop{\mathrm{diag}}(y,1))v_0\rangle .
$$

它以$C(1,1)=\|v_0\|^2$为界。放入$c_v=s_v+n''+m$，并让$\mathbf k_0$在正载波行上有条目$-(c_v+m)$，在负载波行上有零。$y=1$处的巴格曼积分给出

$$
C(u,1)=C(1,1)M_{\mathbf v}(u)
                            \overline{M_{\mathbf k_0}(u)},
 \qquad
 \mathbf v+\boldsymbol\varsigma+(0,3m)=\mathbf k_0 .
$$

正、负未成年人具有多重性$s_v-h'$和$c_v$。作用于这些列的$u^{-1}$的主要次要给出$\mathbf v$的条目$-(s_v-h')-c_v-(m-s_v)$和$\dim T'-m-c_v-(m-s_v)$。将雅可比恒等式应用于高斯行列式中的两个互补符号块可在显示中给出共轭系数。添加平面权重和$(0,3m)$给出所断言的相等。自$s_v\ge h'=h_2-(t+1)/2$和$s_v+n''+2m\le5b$以来，矩估计所需的系数至少具有$300\nu$和$|\mathbf k_0|\le5b$的相反符号间隙。

套装

$$
K(y)=\int \mathcal F(x_0u)M_{\boldsymbol\varsigma}(u)
                         C(u,y)\,du .
$$

束缚的时刻使$K$成为有界的。产品

$$
\mathcal F(x_0u)M_{\boldsymbol\varsigma}(u)M_{\mathbf v}(u)
$$

是重量的全纯$\mathbf k_0$。在$y=1$处，这是定义$K$的被积函数中的全纯因子。其均值乘以补偿对角圆字符后提取其在复数单能坐标原点处的值。因此，根据$I_0=\int |M_{\mathbf k_0}|^2$，

$$
K(1)=C(1,1)\mathcal F(x_0) I_0\ne0 .
$$

接下来我们通过模数$\mathfrak m^2$的核来近似$C(u,y)$。对于移动的对$(x_0,(x_{\mathrm{pt}},1))$，Hom 格的第一个最小值至少为

$$
\frac{\lambda(C^\pm_{x_0})\lambda(T'_{(x_{\mathrm{pt}},1)})}
      {6N_1(f\dim C^\pm)^2\dim C^\pm\dim T'} .
$$

事实上，非零积分同态在其域的某些短基向量上具有非零值。这些向量的长度受短基常数除以域最小值的限制。通过系数帧中同态的算子范数来估计该图像的范数。固定填充最少有 1 个。如果$\lambda(W_{j,x_{\mathrm{pt}}})\ge(5b^{24})^{-1/2}$，则傅里叶对中的非零位移具有至少$M_0=b^7 x$的实欧几里得长度。事实上，乘以$N_1/\overline{\pi_g}^{\,2}$会在霍姆格中产生位移，因为$\mathfrak m^2=(\overline{\pi_g}^{\,2})$和$N_1\alpha_{\rm Weil}$在有限韦伊坐标中是积分。有限分裂伊代尔在[5](#grh-sec-hermitian-spaces)节中定义，Weil 尺度在[11.7](#grh-sec-exchange-top)节中指定。在无穷大时，乘数的模数为$N_1/g$。实偏振虚参数的实坐标因子为$\sqrt{2\pi\operatorname{Im}\jmath_v}$。两个最小界限$g\ge b^{20-o(1)}$和$x_1=b^{o(1)}$给出了所断言的$M_0$，包括排名和不同因素。

令$N_*=2\nu$，并为$C^\pm\times T'$上的数据对偶的余数Hom矩阵空间写出$\mathcal X_R$。对于$t\in\mathcal X_R$，输入$\Psi_t(X)=\mathbf e_R(\mathop{\mathrm{tr}}(tX))$。使用残留数据

$$
\frac{1}{|\mathcal X_R|}\sum_{t\in\mathcal X_R}
 \overline{\mathcal K^{C^\pm,T'}_{\upsilon_1^m,b_{\rm car}}
           [\Psi_t,P_0](x_0,(x_{\mathrm{pt}},1))}\,\Psi_t ,
$$

其中$P_0$是$v_0$的多项式。泊松求和扩展了所得的核，因为与海森堡的配对之和通过移动的霍姆格坐标中的有理位移进行平移。在$\Psi_t$的配对中，有限真空迫使位移在Weil坐标中积分，并将其真实配对乘以其余数的$\Psi_t$。这是由分裂模型中的平移作用得出的，具有阶段$\mathbf e_R(\mathop{\mathrm{tr}}(tX))$，并且所有其他地方都是真空。显示的平均值通过加法正交性精确地保持零残差项。零位移的系数为1，给出$C(u,y)$。所有其他项都在刚刚估计的分离格上。如果$a$是复数 Fock 变量的数量，$D$是多项式次数，$w$是实数位移，$G$是有符号模型中的诱导实数等距，则一项的 Fock 估计为

$$
|\langle v,\rho(w)\omega(G)v\rangle|
 \le \|v\|^2\|G\|^{a+2N_*}
       \left(\frac{4(D+a+N_*)}{\|w\|^2}\right)^{N_*}.
$$

在高斯积分中，使用柯西-施瓦茨 (Cauchy--Schwarz) 以及由$(1+N_* /(D+a))^{-1/2}$扩张的两个高斯参数。同质性给出了$L^2$成本$(1+N_* /(D+a))^{D+a}\|v\|^2$。剩余的高斯以$\exp(-N_*\|w\|^2/[4(D+a+N_*)\|G\|^2])$为界，因为线性变化$G$后参数相差$w$。使用$e^{-z}\le(N_*/(ez))^{N_*}$和行列式界限$\|G\|^a$。这里$a<N_*$。半径为$M_0/2$的不相交球最多给出$(1+2R/M_0)^{2a}$个长度为$R$的点。将此计数范围与$R^{-2N_*}$积分，将$(M_0/\|w\|)^{2N_*}$的分隔总和限制为$9^{N_*}N_*$。因此，存在一个残差函数$\Psi_{x_{\mathrm{pt}}}$，其核与$C(u,y)$最多相差

$$
\|v_0\|^2\delta_0\,\|u\|^{6\nu}\|y\|^{6\nu},
 \qquad
 \delta_0=\left(\frac{100(D_0+4\nu)}{(b^7x)^2}\right)^{2\nu}.
$$

这里填充的嵌入不会增加算子范数。

在积分定义$K$中使用该核。$C^\pm$的再现将整表示为针对扁平核的周期之和。它的输入是$\mathcal F$与刚刚构建的内核的乘积，是$\mathfrak m^2$级的快速形式。在所得周期中，有限数据是$\Psi_{x_{\mathrm{pt}}}$和平坦包含指标的乘积，并且多项式添加了有序平坦行列式。留数矩阵空间的完美迹配对将此数据写为$f_i$的线性组合。类和行列表选择跨越上述平坦紧凑的轨道。因此得到的$K_{x_{\mathrm{pt}}}(y)$是$F_i^\natural(x_{\mathrm{pt}}y)$的线性组合。束缚在$C^\pm$上的时刻给出

$$
|K_{x_{\mathrm{pt}}}(y)-K(y)|\le\epsilon\|y\|^{6\nu},\qquad
 \epsilon=2|\mathcal F(x_0)|\,\|v_0\|^2
                           I_0(5b)^{7\nu}\delta_0.
$$

从$D_0=O(fmb)$开始，我们有$\delta_0\le b^{-24\nu}$代表大$x$。因此$|K(1)|>(4(5b)^{7\nu}+1)\epsilon$。

假设[(90)](#grh-eq-comparison-adjunction)右边的积分全部为零。如果是$F_{\mathrm{hol}}\ne0$，则将$z$与$|F_{\mathrm{hol}}(z)|>\sup |F_{\mathrm{hol}}|/2$一起取。该级别和权重的全纯形式的尖点估计给出了第一个最小值至少$(5b^{24})^{-1/2}$、$x_{\mathrm{pt}}$和$|F_{\mathrm{hol}}(x_{\mathrm{pt}})|\ge |F_{\mathrm{hol}}(z)|$。向右旋转$z$对角圆$a_\theta$，其所选顺序的条目为$e^{2\pi i\theta o_i}$。这些点具有相同的绝对值$F_{\mathrm{hol}}$，因此承认$K_{za_\theta}$。通过再现公式和假设消失，

$$
\int \overline{F_{\mathrm{hol}}(za_\theta h)} K_{za_\theta}(h)
                    M_{\mathbf w}(h)\,dh=0.
$$

将$K_{za_\theta}$替换为$K_z$。由[(92)](#grh-eq-carrier-moment-bound)绝对误差最大为

$$
4\epsilon|F_{\mathrm{hol}}(z)|(5b)^{7\nu}I_{\mathbf k}.
$$

乘以$a_\theta$处的权重-$\mathbf k$环面特征并求平均值。全纯圆均值用$\overline{F_{\mathrm{hol}}(z)M_{\mathbf k}(h)}$代替加权$\overline{F_{\mathrm{hol}}(za_\theta h)}$。函数$K_z M_{\mathbf w}$是权重$\mathbf k$的全纯。根据相同的圆均值和哈尔不变性，将其与$\overline{M_{\mathbf k}}$积分得出$I_{\mathbf k}K_z(1)$。因此$|K_z(1)|\le4\epsilon (5b)^{7\nu}$与$|K(1)|$的界限相矛盾。这证明了与所述近似和再现输入的分离。

<a id="grh-heading-91"></a>

##### 正交度为 1分裂位。

放入$V=I_{r+t}$、$n=r+t$，并在[(40)](#grh-eq-fit-split-test)的分裂位处取$\Xi\in\mathop{\mathrm{im}}e_0\cap Z_\eta^\perp\cap\ker H_w(s_w)$。由于下降与标记的投影仪交织在一起，因此其在$\Xi$上的价值在于良好的空间。将此值与每种良好形式配对表明下降为零。在取$\Xi$的每个共轭坐标时，这个结论对于原始有限数据的每个实数福克多项式都成立。事实上，联合最高多项式给出了显示的下降。它的右实数平移给出了确定接收器的循环最低 Weyl 向量上的恒等式，其平移跨越了接收器 Weyl 表示。针对这些矢量的真实振荡器配对是到相同联合谐波分量的投影。

在标记处，行$l\ne0$的反射和是该形状的可逆矩阵上的$\psi_w(\det(1+ul))^{-1}(1+ul)$之和。它消灭了$\mathop{\mathrm{im}}e_0$。事实上，在选择了对$\ker l$的补集之后，这是在对单能根和一级列维因子的限制中投影到$\psi_w$线上，乘以子群阶。抛物线归纳的格林特征图\[[12](#grh-bib-green), Theorems 13 and 14\]用具有$\psi_w$标记的线性因子的系数来识别重数。$e_0$的每个标签都排除该因素，因为$\psi_w=\omega_w^j$具有除$M_\omega$的顺序。这证明了张量在其他标记位置具有任意反射和的断言。

标记的反射恒等式和$\psi_w$在每个扭曲位置的非平凡性将下降消失扩展到所有远离原始能级及其共轭的真空的有限数据。在本地，对于本地参数$t_0\ne0$来说，处理残差框$X+t_0\operatorname{Mat}_{n,r}(\mathcal O_w)$就足够了。在标记处写下$D=1$；在扭曲的地方让$D$将规定块外的行乘以均匀器。通过改变局部场的基础，将$\binom{DX}{t_0 I_r}$的列置于原始形式。如果它们的跨度的减少包含上块中指定的$r$-框架，则进一步进行积分基改变，使得减少就是包含。用$A$表示列的总变化。那么$DXA$有减少$e$，$t_0 A$有减少零。在扭曲位置，$e$之外的$XA$行是整数，因为$DXA$在那里的减少量为零。故$XA$是积分，位于原基准的支撑处，其盒格$t_0\operatorname{Mat}_{n,r}(\mathcal O_w)A$包含在原同余格中。在这些框中展开原始数据的翻译。对于其支撑中的另一个整体框架$X'$，$1+(X'-e)e^{\mathsf t}$采用$e$至$X'$并保留箱格。在一个标记的地方，它简化为身份。在一个扭曲的地方，它在指定行上的块是$e^{\mathsf t}X'$，并且它的转置保留了指定行的跨度。插入行列式权重后，等方差在每个被加数上给出相同的下降值。因此，旧的下降是给定框上的值的非零倍数。

否则，积分左零化子的一行$(l_0,l_1)$有$l_0 e\ne0$对均匀化器取模，其中$e$是坐标包含。关系$l_0DX=-t_0l_1$表明$1+eul_0D$保留了盒子。在标记处，它在第一个块中的作用为$1+u(l_0e)$。与逆行列式权重相加得到反射和。因此，该框的下降值为零。在一个扭曲的地方$l_0D$在减少时从标记的行中消失；改变$u$使得第一块行列式成为任何指定的非零残基。选择其中$\psi_w\ne1$一项。盒子上的值等于其自身乘以该重要字符值，因此消失。零因数和允许的基变化存在于$\mathcal O_w$以上的初等因数；下面的块$t_0I_r$确保完整的列排名。盒子的有限线性组合给出了所要求的扩展。

将$p$双曲平面与$W_j$相邻，其分裂特征乘以$\upsilon_1^p$，写出$d_p=r+2p$。我们声称，对于相同的允许有限支撑，$\Xi$的共轭坐标下降到这些空间对于$0\le p\le n''$消失。在$p=0$这就是我们所证明的。对于$p>0$，通过沿一条新的各向同性线平均振荡器而获得的项是带有平移基准的下降到$d_{p-1}$并且为零。通过在混合模型中写入线坐标可以看出这一点。沿各向同性方向积分平移将双坐标设置为零；剩余的振子是平面的正交补集的振子。该平面上的岩泽分解仅给出列维行列式乘子和同一真空离开水平面的紧凑平移。归纳假设适用于所有这些。

剩余的下降是有界的。将 $H_{\min}$ 写入移动源格的第一个最小值的倒数。当 $H_{\min}>2$ 时，它包含长度最多为 $2/H_{\min}$ 的非零向量 $\xi$。它的埃尔米特平方是积分的，并且在每个实数处的模数都小于 1，因此它消失了。通过有理等距将新的各向同性线传输到 $E\xi$。使用 $d$ 移动定格的短基和 $c=\xi$，将它们在内核的两个参数处的坐标写为 $d',c'$。移动的 Hom 空间中的各向同性海森堡平移现在具有用于 adelic 列 $z$ 的形式 $\rho(d'z(c')^*J)$，其中 $J$ 为源符号形式。自 $(c')^*Jc'=0$ 以来，他们的产品没有阶段。有理翻译对 theta 泛函的作用微不足道。通过将基础从 $d$ 更改为有理接收器坐标，$z\bmod E^{\dim V}$ 上的平均值与以前相同的零项投影。

令$L$为参数两次平移后的 theta 评估，减去该平均值。那么对于每个测试向量$u$，$L(\rho(d'z(c')^*J)u)$的平均值为零。因此$L(u)$是$L((1-\rho(d'z(c')^*J))u)$的平均值，并且这个等式可以迭代。选择加商的紧凑代表，然后乘以一个固定的非零整数$M$。乘以$M$保留其概率测度。$d'$和$c'$的有限坐标是整数，因此可以选择$M$将所有这些有限平移放在固定有限基准的子组中。这个选择在两个论点中是一致的。真实平移向量的长度为$O(H_{\min}^{-1})$，因为定格具有第一个最小值，因此是有界短基。因此，用$A$个因子迭代平均值，根据实海森堡参数中的微积分基本定理给出施瓦茨半范数$O(H_{\min}^{-A})$。选择$A$上面的多项式适度增长指数 theta 评估。有界高度具有紧凑的减少，因此这限制了各处剩余的下降。另一个参数的范围是一个紧凑的定商，并且对其有界系数的积分保留了界限。

仍然使用 $H_w(s_w)$。将秩 $d$ 和字符 $\xi$ 的均匀器标量写为 $\mathsf F_d(\xi,v)=q_v^{d/2}\xi_{\rm bc}(\varpi_v) \upsilon(\varpi_v)^{-d}$。$\Xi$ 坐标的共轭将 $s_w$ 更改为 $X=\overline{s_w}$。然后，theta 积分中的配对将 $H_w(X)$ 移动到 $H_{\bar w}(X)$，因为不变双线性配对将每个格陪集发送到其逆陪集。在 $\bar w$ 处，测试矢量为真空。放入$A_p=\mathsf F_{d_p}(a_j\upsilon_1^p,\bar w)$、$A_T=\mathsf F_n(1,\bar w)$和$q=\operatorname{N}w$。可以通过计算有限振子模型中的基本格陪集来读取分裂赫克传递。在简化为秩为 $a$ 的矩阵时，目标多项式的项给出 $\prod_{l<n-a}(1-q^l A_p X)$。为了查看计数，保留给定残差矩阵的索引 $q^j$ 的陪集是包含其图像的余维 $j$ 的子空间。通过 $q^{j(j-1)/2}(-A_pX)^j$ 对它们进行加权，通过高斯二项式公式得出乘积。$w$ 处的源多项式给出了与标量 $A_T X'$ 的秩 $d_p-a$ 乘积。对于$X'=q^{n-d_p}A_p X/A_T$，这是$n-d_p\le l<n-a$的目标产品的一部分。因此，传输中的附加标量是 $\prod_{l<n-d_p}(1-q^l A_pX)$。

此处进行测试$|X|=q^{1+r/2-n}$。自$|A_p|=q^{d_p/2}$和$|A_T|=q^{n/2}$以来，在$p>0$处，每个附加标量因子均非零，自$|q^l A_pX|\le q^{-p}$以来，以及自$n>2r+2n''+3$以来的$q^{d_p+1}|X'|\le1$。因此，有界球面下降被具有该大小参数的阶$d_p$赫克多项式所终止。它的常数系数就是恒等式。其陪集展开中所有非常数项的模之和的边界为

$$
\prod_{l<d_p}(1+q^l|X'|)-1
 \le \exp(1/(q(q-1)))-1<1 .
$$

满足该关系的有界函数的最高范数至多是该因子乘以自身。因此下降消失了。这通过给定分割测试位置的归纳证明了该主张。

为了从这个下降语句传递到一个周期，让$V=V''\oplus V^\circ$并考虑$U(V)$上的连续自守函数$Y$，由远离原始水平的积分紧群固定。如果它下降到$n''$平面的分裂双曲空间对于离开该水平的数据真空消失，那么

<a id="grh-eq-comparison-complementary-period"></a>

$$
\int_{[U(V^\circ)]}Y(\mathop{\mathrm{diag}}(h_1,h))\,dh=0
\tag{93}
$$

对于每个$h_1$。在双曲空间的混合模型中，取Siegel单能中心上的傅里叶系数作为$V''$坐标嵌入的格拉姆矩阵。对中心进行积分可以准确地保留有理框架与该 格拉姆 矩阵。维特延伸使它们成为一个轨道，带有稳定器$U(V^\circ)$。展开将系数表示为$U(V^\circ)$周期相对于框架$k^{-1}e_{V''}$的测试函数的积分。这里的傅里叶测度是单能商的概率测度。

按$\mathop{\mathrm{diag}}(h_1,1)$平移测试帧，使所需帧为平移测试的坐标系。离开水平面时，真空强加了单位格拉姆矩阵的积分框架。这些框架处于一个完整的紧轨道中：在分裂位处将单模列和双行延伸到逆基，并且在非分裂位置将单模厄米格中的正交列延伸。后者的归约和提升使用未分支二次扩展单位上的范数和迹。因此，这部分的周期仅取决于无穷远和水平处的帧。使用真空绝对值的平方乘以这些位置处的帧条目的加性特征。这些字符分隔框架。通过有限坐标的傅里叶反演和紧致实数框架集上的 Stone-Weierstrass，它们的跨度在每个紧致子集上都是稠密的。高斯在规定框架附近为正。如果周期非零，则其除以该值的商将在框架轨道上的邻域中具有正实部。插入该邻域中支持的非负函数，通过指定的字符测试对其进行近似。则轨道积分非零。这与傅里叶系数消失相矛盾，证明了[(93)](#grh-eq-comparison-complementary-period)。定商和高斯界的紧致性证明了这种定位和展开。

将此结果应用于$W_j\times V$上的θ 核与$\Xi$的共轭系数（由$\gamma_i$转换）和$Q$处的紧凑排列的乘积。在本乘积中，小振子矢量是固定评价点$\theta_i^\circ$处的负 Weyl 多项式；大振子矢量具有有限真空。将双曲空间中的测试核乘以该核就是$W_j\oplus\mathbb H^{n''}$的振荡器乘积。其分裂字为$a_j\upsilon_1^{n''}$。平移元件在原始水平上受到支撑，因此该产品所需的所有下降都因前面的权利要求而消失。选择在固定$h_1$处θ值非零的大块的实向量。这是可能的，因为有限真空不为零并且真实模型上的分布包括其支撑的有理点。集中在一个这样的点附近的实向量具有非零评估。因此，两个块上的振荡器乘积除以[(93)](#grh-eq-comparison-complementary-period)中的这个非零因子。

在由此产生的时期，小块上的水平是主要的$\mathfrak m^2$。事实上，对于$k\equiv1$模$\mathfrak m^2$，

$$
\gamma_i^{-1}\mathop{\mathrm{diag}}(1,k)\gamma_i\equiv1\pmod{\mathfrak m}
$$

在选定的位置，因为在该共轭中最多出现一个倒数分母$\pi^{-1}$。在绞合处$\gamma_i=1$处，固定绞合行位于大块内。负 Weyl 协方差抵消了该时期的紧凑实际作用。因此，将其除以小级别的体积就恰好是小级别的总和。通过Weyl Gram配对，$\theta_i^\circ$的评估是与共轭小核向量配对。将$B_\eta$应用到这些向量的表中，在每个固定的大类中，只有小类总和显示为零。因此

<a id="grh-eq-comparison-adjoint-table-zero"></a>

$$
\theta_i^\circ(B_\eta^*\Xi)=0
          \qquad\text{对所有 }i.
\tag{94}
$$

<a id="grh-thm-actual-comparison-forms"></a>

**定理 11.10** (比较表格). 对于上面的实际映射$B_\eta\colon \mathcal T_j\to V_\eta$，其中$V_\eta$是$u_\eta$的接收形式空间，有一个满射$A\colon \mathcal T_j\to\mathcal W_j$

$$
A=u_1^*B_1,\qquad
 u_\eta^*B_\eta=\gamma_\eta A,\qquad
 \gamma_\eta=\overline{\kappa_1/\kappa_\eta}\ne0,\qquad
 |\gamma_\eta|^2=\frac{\Gamma_j(\eta)}{\Gamma_j(1)} .
$$

该公式中的标量$\kappa_\eta$是[(88)](#grh-eq-comparison-classwise-match)的标量。对于每个允许的$\eta$，$B_\eta^*|_{Z_\eta}$是单射的，并且$B_\eta B_\eta^*Z_\eta$在其分裂位处满足[(40)](#grh-eq-fit-split-test)。如果$\ell\nmid\operatorname{N}Q$，那么只要共轭表条目位于$\phi\circ\mathrm{conj}$处的传输外尔格中，$B_\eta\zeta$就在$\phi$处积分，对于$\phi\colon \mathbf C\hookrightarrow\mathbf C_\ell$和复共轭$\mathrm{conj}$。所有$\eta$都使用相同的钩整数$h_j$，并且在琐碎的扭曲处

$$
h_j\|B_1\zeta\|_\sigma^2
          \le e^{2rB_0}\sum_{i,c}\|\sigma\zeta_{i,c}\|_{\rm Weyl}^2
          \qquad(\sigma\in\operatorname{Aut}(\mathbf C)).
$$

*证明。* 如果任何$\kappa_\eta$为零，则所有$F_i^\natural$都会消失[(88)](#grh-eq-comparison-classwise-match)。分离和$\dim\mathcal W_j=D>0$排除了这种可能性。这三个特征具有正角权重，因此根据[(73)](#grh-eq-exchange-normalized-values)的非零论证，所有三个赫克乘积均为正。因此$C_j>0$。

设定$A=u_1^*B_1$。若$F$与其像正交，则在[(90)](#grh-eq-comparison-adjunction)中依次取各$i$处支撑的表格。系数$a_i$非零。分离得到$F=0$，所以$A$就到了。比较$\eta$和$1$处的[(90)](#grh-eq-comparison-adjunction)给出规定的伴随恒等式，其平方模数由赫克乘积得出。对于分割测试子空间中的$\Xi$，$\eta=1$处的[(94)](#grh-eq-comparison-adjoint-table-zero)和[(90)](#grh-eq-comparison-adjunction)给出$AB_\eta^*\Xi=0$。取伴随词表明$B_\eta A^*\mathcal W_j$满足分割测试。最后$B_\eta^*u_\eta=\overline{\gamma_\eta}A^*$。$A$的满射性给出了$Z_\eta=\mathop{\mathrm{im}}u_\eta$所要求的单射性以及$B_\eta B_\eta^*Z_\eta$的检验断言。有限和阿基米德界限来自直线和嘉当计算及其类和。 ◻

<a id="grh-sec-actual-finite-gram"></a>

### 11.12 比较形式在有限位的行列式

定理[11.10](#grh-thm-actual-comparison-forms)给出$A=u_1^*B_1$、$\gamma_1=1$、$\gamma_\eta=\overline{\kappa_1/\kappa_\eta}$和$|\gamma_\eta|^2=\Gamma_j(\eta)/\Gamma_j(1)$，每$\eta$有同级产品，相同的钩整数$h=h_j$。放

$$
C_\eta=h\,\operatorname{pr}_{Z_\eta}B_\eta B_\eta^*|_{Z_\eta},
 \qquad c_\eta=\det C_\eta .
$$

<a id="grh-prop-actual-finite-gram"></a>

**命题 11.11** (原格上绑定的有限位). 固定$(\ell,\iota)$。在引理[9.2](#grh-lem-fit-strict-selmer)的支持和严格塞尔默界下取任意$\vartheta_\iota$，并将$\eta=\vartheta_\iota^j$代入$1\le j\le m$。对于每个$j$，原始接收格上的比较形式满足

<a id="grh-eq-comparison-gram-finite"></a>

$$
|\iota(c_{\vartheta_\iota^j})|_\ell\le
  \exp(D r B_\ell\log\ell).
\tag{95}
$$

每个$j$使用相同的$\vartheta_\iota$。

*证明。* 定理[F.1](#grh-thm-actual-galois-rows)提供了命题[10.1](#grh-prop-original-level-denominator)的实际伽罗瓦和辅助位置条件。定理[11.10](#grh-thm-actual-comparison-forms)给出$B_\eta^*|_{Z_\eta}$的单射性和$B_\eta B_\eta^*Z_\eta$的分裂检验。自$\ell\nmid\operatorname{N}Q_\iota$以来，其共轭 Weyl 完整性断言适用于$\ell$以上的每个系数嵌入。这是推论[10.5](#grh-cor-original-level-gram)中的三个条件。根据引理[11.1](#grh-lem-comparison-rallis-injective)，$\dim Z_\eta=D$，因此推论给出行等级$r_{\rm in}=r$的界限。 ◻

<a id="grh-heading-93"></a>

### 11.13 单次提升的行列式

对于命题[9.1](#grh-prop-fit-twists)中的族，第[11.4](#grh-sec-rank-one-height)节的值比较将平方反比标量比的高度限制为

<a id="grh-eq-scalar-height-one"></a>

$$
10m x^{999}+k(6B_0-\mathfrak U).
\tag{96}
$$

在平凡扭曲定理[11.10](#grh-thm-actual-comparison-forms)给出

<a id="grh-eq-comparison-arch-table"></a>

$$
h\|B_1\zeta\|_\sigma^2\le e^{2rB_0}\|\zeta\|_\sigma^2 .
\tag{97}
$$

对于阿基米德的估计，重要的是复共轭不需要与$\sigma$交换。输入$\sigma'=c\sigma c$，其中$c$表示复共轭。对于类总和积，

$$
|\sigma\langle v,w\rangle|\le\|v\|_{\sigma'}\|w\|_\sigma.
$$

这是关于有限类值的柯西-施瓦茨，因为 Weyl 格拉姆 矩阵和类权重是有理数。

投影到$Z_1$上会减少测试向量上的$\|\cdot\|_\sigma$。为了验证这一点，在水平面外选择一个分裂的未分支位置$w$，放置$T=H_w(s_w)$，并让$P$成为辅助定形上的良好幂等。提升有$Z_1\subset\mathop{\mathrm{im}}P\cap\ker T$。共轭类产物保留了$P$的自共轭性。$\sigma$-共轭积中$T$的伴随物是参数$\sigma^{-1}(\overline{\sigma(s_w)})$的$\bar w$处的赫克算子。接下来是反转有限卷积中的平移元素并共轭其系数。两个运算符在无分支的赫克代数中可交换，因此$T$对于该乘积是正规的。因此，对于共轭产物来说，$\ker P+\mathop{\mathrm{im}}T$也与$Z_1$正交。在$\sigma=1$处，通过采用正交补集，测试条件恰好是$Z_1+(\ker P+\mathop{\mathrm{im}}T)$中的隶属度。因此，测试向量的$Z_1$分量是其对每个共轭范数的正交投影。

将$C_1 z=\alpha z$与$z\ne0$一起取出，然后放入$\zeta=B_1^*z$。它是非零的。在表坐标中选择$\xi$与$\sigma'\xi=\sigma\zeta$。将$\sigma$应用到$\langle B_1\xi,C_1z\rangle=\alpha\langle \xi,\zeta\rangle$给出

$$
|\sigma(\alpha)|\|\zeta\|_\sigma^2
  \le h\|B_1\xi\|_{\sigma'}\|
             \operatorname{pr}_{Z_1}B_1\zeta\|_\sigma
  \le e^{2rB_0}\|\zeta\|_\sigma^2 .
$$

将乘积与多重特征值相乘得出$|\sigma(c_1)|\le e^{2DrB_0}$。第[10](#grh-sec-denominators)节的行列式恒等式变为

$$
\lambda_j(\vartheta)c_{\vartheta^j}
 =h^D|\gamma_{\vartheta^j}|^{2D}\det(AA^*).
$$

特别是，比率中出现的所有决定因素都不为零。用$c_1$作为$c_{\vartheta_\iota^j}/c_1$的见证人。按[(95)](#grh-eq-comparison-gram-finite)和$\sum_\ell B_\ell\log\ell\le B_0$，其高度最多为$3DrB_0$。将两个行列式恒等式相除，并加上界限[(96)](#grh-eq-scalar-height-one)$D$次，得到

<a id="grh-eq-single-volume-height"></a>

$$
\operatorname{ht}\left(\frac{\lambda_j(1)}{\lambda_j(\vartheta_\iota)}\right)
 \le Dk(B_0\log b-\mathfrak U).
\tag{98}
$$

确实$3rB_0+10m x^{999}+6kB_0\le k B_0\log b$为大$x$。这里$r/k=1+o(1)$、$x^{1001}=o(B_0)$、$\log b$趋于无穷大。

<a id="grh-sec-weighted-triangle"></a>

### 11.14 加权 θ 三角形

在三角形的一行中，深度$n$处的组的排名为$r+nt$。将初始坐标按$Y_0$参数中的顺序编号。在编号为$a+k-1$的继承坐标上，从零开始并在下方将$a$截断为零，行$i$中深度$n$处的符号为$(-1)^{i+a+\min((a-i)_+,n)}$。添加的区块有积极的迹象。在深度为零时，改变行会否定所有迹象。继承的双倍参数是$Y_0$减去$n\bmod2$的参数，第$l$个添加的块有条目

$$
t-1-2(w_{i+l}(v)+u)-(n\bmod2),\qquad 0\le u<t .
$$

这些是从行$i$应用的[5](#grh-sec-hermitian-spaces)节的参数。从深度$n$到$n+1$，遗传迹象与$a>i+n$完全一致。减去两个 Weil 权重，将继承的条目集中在$\pm 2(\lambda_v+w_{i+n+1}(v))$处。由于$r+nt$与$n$具有相反的奇偶校验，所以奇偶校验校正被取消。表达式$\lambda_v+w_{i+n+1}(v)$对于$a\le i+n$为正，对于$a>i+n$为负，其绝对值超过$t/2$。旧添加的块符号不变，其居中参数的绝对值大于$t$，相差连续$w_j$之间的差距。新的区块是$t-1-2u$。这正是[7.2](#grh-sec-seesaw-projections)节的联合谐波条件。对于$(i,n+1)$和$(i+1,n)$之间的交叉下降，使用第$r'$级中的反字符乘$\upsilon_1^{r'}$和共轭类型。继承的条目以$\mp 2(\lambda_v+w_{i+1}(v))$为中心。$a\le i$符号相反，$a\ge i+1$符号相等。后一行中的块$l$与前一行中的块$l+1$匹配，按要求留下居中连续块的负数。

以夹杂基体为余数基准的提升写$a_{i,n}$，写$w_n=|\mathrm{GL}_{r+nt}(R)|$，其中$R$是标记处和扭曲处的剩余环。令$\epsilon_R$为所选范数减一有限单元的余数。对于$d_{i,0}$，将包含指示符$\Psi$替换为标量乘以$X\mapsto\overline{\Psi(\epsilon_R^{-1}X)}$。该标量由恒等式确定

$$
\langle z,a_{i,0}j_i x\rangle
   =\langle d_{i,0}z,j_{i+1}x\rangle ,
$$

其中$j_i$经过$i$次到达对面的空间。事实上，将相反组上的积分拉回范数负一框架。共轭其内核与残差值共轭，并通过真空位移将两个分裂权重更改为其相反数。其相位的绝对值为一，与模数无关。通过固定标量投影到边缘类型后，该对的两个联合谐波不同。将包含数据乘以共轭实标量和相位即可得出 Fubini 显示的恒等式。

对于通往下一个路口的通道，请输入$s=r+nt$。使用行尺寸$(s+t,t)$和列尺寸$(s,t)$，将$d_{i,n}$的数据$p$替换为

$$
p^+\begin{pmatrix}Y&C\\D_{21}&B\end{pmatrix}
   =|R|^{-(s+t)t}\,p(-Y)\mathbf1_{D_{21}=0,\,B=1}.
$$

无限制的$(s+t)$×$t$块$C$有$|R|^{(s+t)t}$个选择。这定义了$d_{i,n+1}$的数据。中间两个组的排名为$s+2t,s$，两个角落的排名之和为$2(s+t)$。它们的负指数与角的负指数相加。为了在继承坐标上检查这一点，两个符号多重集分别与$a\le i+n+1$一致。对于$a>i+n+1$，每一种都有一个符号。所有其他坐标均为正。角上的两个分割字符乘以$\nu^{-1}\upsilon_1^{s+t}$

$$
\nu=(\upsilon_1^{-h}\chi_g\vartheta)^{-(n+1)} .
$$

这里$\chi_g$是$\mu_j^0$定义中的权重零字符。接下来将$\mu_{i+n+2}^0\vartheta^{i+n+2}$除以$\mu_{i+1}^0\vartheta^{i+1}$。如果产品中的两个等级都是$r',r''$，那么它们的奇偶性是相同的，所以$\lfloor r'/2\rfloor+\lceil r''/2\rceil=s+t$。$\nu$的重量是$(n+1)h$，超过了$s+t$。中间的两个排名相差$2t$。标记特征和精确扭转支撑处的幂的非平凡性给出了定理[11.7](#grh-thm-comparison-normalized-exchange)所需的驯服特征。

我们描述彼得松配对中的平方比较，包括用于其伴随的傅里叶比较。首先将两个角形与投影核在其联合谐波处配对。通过附加和绝对积分，左逆的两个残基通过引理[11.3](#grh-lem-exchange-finite-partners)的两个互补柱块进行测试。角空间总和上的大核是两个核到中间大空间的乘积。对于交易所提供的一般实数向量，通过多项式向量乘积的有限和以加权施瓦茨半范数对其进行近似。通过局部 theta 对应和第[7.2](#grh-sec-seesaw-projections)节中的系数投影，在多项式向量上对两种边缘类型的投影是固定边缘提升的实数卷积。第[11.3](#grh-sec-comparison-rallis)部分的嘉当计算给出了两个边缘上的非零投影谐波。它们的实数翻译生成相应的一对离散序列。在有限紧凑类型上，实数平移的矩阵系数通过不可约性跨越其对偶。平移的小邻域上的积分给出了具有相同跨越属性的紧凑支持的卷积。在彼得松乘积中，两个实际卷积可以移到一侧。在最低向量的重数空间上，它们通过一个标量、实数处的 Schur 正交性起作用。该标量与有限残差基准和扭曲无关。快速角形式的乘积主导了组合核的多项式增长，如[11.7](#grh-sec-exchange-top)节。对于这些半范数，相应的彼得松积分是连续的。因此，极限也给出一个常数，因为所有配对形成固定配对的标量倍数的一行。如果测试的固定配对为零，则该测试的所有近似配对都为零。

将此计算应用于具有中间等级$s+2t,s$的正方形。如果$c_{i,n}$是归一化交换的标量，$k'_{i,n}$是刚刚描述的固定实标量，则小侧周期是大侧周期的$k'_{i,n}/c_{i,n}$倍。为了计算有限的和，首先固定空闲块$Y$。在小边上，互补块的基范围在小边上超过$\mathrm{GL}_{s}(R)$，在大边上超过$\mathrm{GL}_{s+2t}(R)$。大边还有空闲块$C$，在$p^+$中平均$|R|^{-(s+t)t}$。对于每个这样的基础，配对恒等式中的决定因素抵消了其核心的决定因素。在行$(s+t,s,t)$的块中，改变基础之前的小矩阵是$(Y,1_s,0)^{\mathsf t}$。在这些列中，消灭它的大矩阵具有上行块$(1_{s+t},-Y,C)$和下行块$(0,0,1_t)$。这给出了两个加权和中的$p(-Y)$和免费的$C$。因此，这些总和给出了算子恒等式

$$
w_n a_{i+1,n}d_{i,n}
   =\frac{k'_{i,n}}{c_{i,n}},
                 w_{n+2}d_{i,n+1}a_{i,n+1}.
$$

对于伴随恒等式，转置两个交叉点。对于大小为$u$×$v$的块，该对的共轭和反转将数据$F$替换为

$$
\widehat{\bar F}(X)=\sum_Y\overline{F(Y)}
                                  \psi(\mathop{\mathrm{tr}}(XY)).
$$

在内核中，乘数表示为$f_{u,v}$，是自对偶测度中非归一化傅里叶和的系数。源点按模翻转标量进行平移。每个转置实变量的符号减去其两个坐标符号的乘积。薛定谔坐标的变化及其逆给出了普通的加性傅里叶变换。关于残留数据，Plancherel给出了$|f_{u,v}|^2=|R|^{-uv}$。这包括$f_{u,v}$中的实帧阶段和有限帧阶段。相邻包含物上的点平移在其矩阵参数中取消。我们保留配对中的决定性阶段。

反转后，交换中的两个中间等级相等，因此其标量绝对值恒定，为$\Pi_S(\nu,0)=1$。剩余的有限乘数为

$$
f_G=|R|^{-(s+t)t}
          \overline{\sum_{B\in M_t(R)}
                      \chi_0(\det B)\psi(\mathop{\mathrm{tr}}B)},
$$

其中$\chi_0$是方块的驯服特征。事实上，$p^+$的无限制块中的傅里叶和在其零化子处为零，并在其上给出$|R|^{(s+t)t}$，从而消除了$p^+$的系数。在双块顺序中剩余值为$\widehat{\bar p}(-X_{11})\psi(\mathop{\mathrm{tr}}X_{22})$。在右下块中，行列式高斯和在奇异索引上消失。在可逆指数上，其值是其值乘以逆行列式特征的$1$倍。将这两个和代入伙伴关系中，留下显示的乘数，其中$|R|^{(s+t)t}$是剩余矩阵块的大小。对$R$、$|f_G|^2=|R|^{-t(2s+t)}$因子进行高斯和计算。对于$x=a_{i,n+1}^*z$这个计算，然后撤消较小交叉点的反转，给出

$$
\langle d_{i,n}x,y\rangle
   =k''_{i,n}\langle d_{i,n+1}z,a_{i+1,n}y\rangle .
$$

写下$f_{\mathrm s}=f_{s,s+t}$和$f_{\mathrm l}=f_{s+t,s+2t}$。设$\rho_{\mathrm s}$为反向小交叉点的固定实卷积标量，$\rho_{\mathrm l}$为原始大交叉点的固定实卷积标量。在小交汇处，从逆翻转标量平移$y$开始。然后共轭贡献$f_{\mathrm s}\overline{\rho_{\mathrm s}}$。

等秩平方和有限和贡献$f_G k_{\mathrm e}/c_{\mathrm e}$，其中$k_{\mathrm e}/c_{\mathrm e}$是平方标量。扭转大逆转有助于$\rho_{\mathrm l}/f_{\mathrm l}$。通过$a_{i+1,n}$对翻译进行通勤，在接收等级中留下相同的中心元素，并具有边缘的单一行列式相位$\epsilon$。因此

$$
k''_{i,n}=
 \overline{\rho_{mathrm s}}\rho_{mathrm l}\epsilon
       \frac{k_{mathrm e}}{c_{mathrm e}}\,
       f_G\frac{f_{mathrm s}}{f_{mathrm l}} .
$$

在其平方模数中，$|R|$的有限指数是$-t(2s+t)-s(s+t)+(s+t)(s+2t)=t^2$。这使得$(\operatorname N Q)^{-t^2}$处于相对于微不足道的扭曲的平方反比中。

当在另一个方向上求解时，普通正方形具有标量$c_{i,n}/k'_{i,n}$，具有$|c_{i,n}|^2=C\Pi_S(\nu,t)$。它的平方反比在同时选择的族上的高度最多为$2t x^{999}$。事实上，导体功率是一个单位，其他因素是该特征的值与功率$\vartheta^{n+1}$的$t$比率的平方。每个比例的高度界限是命题[9.1](#grh-prop-fit-twists)的$x^{999}$。对于伴随正方形，相应的高度为零。得到的恒等式可以在除以标量之前使用：普通比较中的任何零实投影都会迫使其配对的左侧消失。在加权行上，这对于非零输入是不可能的，因为下降到第一个 格拉姆 形式是单射的。

<a id="grh-heading-95"></a>

### 11.15 由单次提升过渡到提升链

链条式升降机与单式升降机的比较是

<a id="grh-eq-chain-volume-factor"></a>

$$
\mathfrak z(\vartheta)=|c(\vartheta)|^D
      \prod_{j=1}^m\lambda_j(\vartheta),\qquad
 \operatorname{ht}\bigl(|c(\vartheta_\iota)/c(1)|^{-2}\bigr)
     \le 2m^2t\,x^{999}.
\tag{99}
$$

在升降机三角形中，取$a_{i,n}$为$i$行中$n$步后的上升箭头，$d_{i,n}$从目标到$i+1$行的交叉下降，$w_n$用于加权步骤$n$的剩余顺序，以及$j_i$行$i$中初始形式的相反空间等距。如果$U_{i,n}$表示应用于$j_i$的前$n$个加权提升，则第一个箭头的格拉姆公式为

$$
w_0\langle a_{i,0}j_i x,a_{i,0}j_i y\rangle=\langle x,S_i y\rangle.
$$

因此$d_{i,0}a_{i,0}j_i x=j_{i+1}S_i x/w_0$。利用$b_{i,n}$和$k_{i,n}$由加权平方和伴随恒等式提供的标量在$n$步之后，这些恒等式给出

$$
\begin{aligned}
 d_{i,n}U_{i,n+1}x
   &=\frac{w_1\overline{b_{i,n}}}{w_{n+1}}\,U_{i+1,n}S_i x,\\
 \langle z,a_{i,n}U_{i,n}y\rangle
   &=k_{i,n}\langle d_{i,n}z,U_{i+1,n}y\rangle.
 \end{aligned}
$$

在$n=0$处，将两个标量取为一。对于$n>0$处的第一个恒等式，将$n-1$处的普通平方乘以$w_n$并将其应用于$U_{i,n}x$。通过较短链和第一个箭头 Gram 的单射性，前面的第一个恒等式将其左侧变为$x\ne0$的$U_{i+1,n}S_i x$的非零倍数。由此可见，平方标量非零，并且长度$n+1$的链是单射的。求解右侧是将$\overline{b_{i,n-1}}$乘以$c_{i,n-1}/k'_{i,n-1}$。对于第二个恒等式，将$x=a_{i,n}^*z$放入其长度-$n$的前身中，并在$n-1$处应用伴随平方。将$k_{i,n-1}$乘以$k''_{i,n-1}$。将第二个恒等式应用于$z=U_{i,n+1}x$，然后第一个恒等式给出

$$
\langle U_{i,n+1}x,U_{i,n+1}y\rangle
 =\frac{w_nw_1}{w_{n+1}}\,
      k_{i,n}b_{i,n}\,\langle U_{i+1,n}S_i x,U_{i+1,n}y\rangle.
$$

每个$S_i$都是自伴的。迭代，权重伸缩至$w_0w_1^m/w_m$。原始配对中剩下的标量和运算符是

$$
\prod_{i=0}^{m-1}k_{i,m-1-i}b_{i,m-1-i},
 \qquad S_0\cdots S_{m-1}.
$$

写上$R=\mathcal O_E/(\mathcal M Q(\vartheta))$，其中理想中的$\mathcal M$表示其标记素数的乘积，并写出$w_n=|\mathrm{GL}_{r+nt}(R)|$。在第一个箭头中，有限数据是一个残差矩阵，即标准包含。它的矩阵系数给出模量处的质量$|R|^{-r(r+t)}/w_0$。事实上，支持上的相同左逆要求每个平移矩阵都是积分的并简化为恒等式。加性质量为$|R|^{-r(r+t)}$，同余群的质量为$w_0^{-1}$。因此，$w_0\langle a_{i,0}j_i x,a_{i,0}j_i y\rangle$是赫克运算符与$x,y$的彼得松配对，标量$C_i$独立于$\vartheta$。对于实标量，使用[11.3](#grh-sec-comparison-rallis)节的加倍计算，以及$i$行第一个箭头的联合谐波和$j_i$传输的相反符号。接收器现在的等级为$r+t$并且可以是非紧凑的。收敛的西格尔-韦伊公式自$r+t>2r$起适用，并且支持检验仍然排除标记为分裂位处的非图项。真正的积分仅取决于两个签名和最低类型。那里的紧凑平均和Cartan计算是正的，它在降低方程中使用接收器的签名矩阵。为了证明该接收器上的二重积分的合理性，请使用二重薛定谔模型。对于固定的有限源代表，支撑位于固定的分数矩阵格中。用直径为 1 的立方体覆盖半径为$R_0$的真实球，通过在每个非空立方体中减去一个格点，将其格数限制为单位球中计数的$O((1+R_0)^{2fr(r+t)})$倍。该单位球的正施瓦茨主色具有可积的接收器 θ 和\[[42](#grh-bib-weilsiegel), §51, Proposition 8\]。在二元壳上应用此界限使得接收器积分受到源平移的加权施瓦茨半范数的限制。它的多项式增长被两种源形式的快速减少所吸收。这允许与定值计算中相同的积分互换。

对于$j=i+1$处的辅助提升，引理[11.1](#grh-lem-comparison-rallis-injective)中的归一化给出了同一算子前面的标量$A_{i+1}\delta_{\vartheta^{i+1}}$。在有限位处，两个接收者的等级为$r+t$，两种情况下该等级上的分裂特征为$\mu^0_{i+1}\vartheta^{i+1}\upsilon_1^{(r+t)/2}$，并且支持度和分母$|R|^{r(r+t)}$相同。源上的符号变化将其有限标识与固定范数减一单位共轭。它保留真空系数和选定的主空间。设$K$为规定的主同余层，$\gamma$为翻译代表。放$H=K\cap\gamma K\gamma^{-1}$。将翻译压缩为$K$-固定形式是

$$
\frac{1}{[K:H]}\sum_{k\in K/H} R(k\gamma k^{-1}).
$$

对于任何代表选择，该表达式在$K$固定向量上给出相同的运算符，并保留该子空间。在其两个$K$固定向量之间的矩阵系数中，每一项都是$R(\gamma)$的原始系数。这将每个被加数实现为一个公共有限卷积，因为$\gamma$是在远离选定位置的情况下得到支持的。这些卷积的同时图像位于两个自同态空间的乘积的一个线性子空间中。它是封闭的，因为两个空间都是有限维的。子空间可以由两个好空间上的同时图像组成，因为总和中的每个平移都支持远离标记位置并与好投影仪进行交换。[6.3](#grh-sec-principal-traces)节中的轨迹比较给出了公共卷积及其每个幂的相同轨迹。牛顿在维度$D$中的恒等式给出了相同的行列式。自同态空间乘积的闭合和矩阵系数的收敛对于公共范数算子也给出了这个断言。第一个箭头 Gram 保留了主同余层。通过接收者的互补坐标上的恒等式来扩展基的任何主体级残差变化。然后，包含基准通过其单一行列式特征进行变换，从而抵消两个提升向量之间的关系。右译保留彼得松乘积。第一个变量中产生的不变性证明了 Gram 运算符对级别的保留。好的被加数被保留，因为它的投影仪通过标记的位置起作用。由于$S_i$是其对$W$的作用的$C_i$倍，因此可以得出：

$$
\det S_i=
 \left(\frac{C_i}{A_{i+1}\delta_{\vartheta^{i+1}}}\right)^D
 \lambda_{i+1}(\vartheta).
$$

写出$d_{\rm Weyl}$作为最终 Weyl 表示的维度，写出$J_m$作为最终水平。根据第[5](#grh-sec-hermitian-spaces)节，加权复合的类和语法形式是其标量彼得松语法形式的$d_{\rm Weyl}[K_0:J_m]$倍。这使用了每个$J_m$级的商质量$1/([K_0:J_m]|\operatorname{Aut}_{J_m}|)$。在标记的地方$J_m$有身份减少。在扭曲位置，它减少为具有对角块大小的上三角矩阵$r,t,\ldots,t$。他们对$k_w$的顺序是

$$
|\mathrm{GL}_r(k_w)|\,|\mathrm{GL}_t(k_w)|^m
 (Nw)^{p_m},\qquad p_m=mrt+\tbinom{m}{2}t^2 .
$$

事实上，对角线块是独立可逆的，并且非对角线块具有$p_m$个自由条目。在$w\in Q$的辅助层中，对应的块的大小为$r,t$，所以那里的索引为

$$
\frac{|\mathrm{GL}_{r+t}(k_w)|}
 {|\mathrm{GL}_r(k_w)|\,|\mathrm{GL}_t(k_w)|(Nw)^{rt}}.
$$

在 [(64)](#grh-eq-rallis-comparison-mass) 中，剩下 $\delta_{\eta,w}=|\mathrm{GL}_{r+t}(k_w)|/|\mathrm{GL}_t(k_w)|$。显着的贡献与包含和 $j$ 无关，因为所有辅助接收格具有相同的等级和块大小。因此 $\delta_{\vartheta^j}=\delta_\vartheta$ 为 $1\le j\le m$ 和

$$
[K_0:J_m]=
 w_0(1)\left(\frac{w_1(1)}{\delta_1}\right)^m
 (\operatorname N Q)^{-p_m}\delta_\vartheta^m
             \frac{w_m}{w_0 w_1^m},
$$

其中$w_i(1)$使用空扭支撑。因子$\delta_\vartheta^m$和$w_m/(w_0w_1^m)$分别抵消了单行列式和加权 格拉姆 形式中的因子。因此可以采取

$$
c(\vartheta)=d_{\rm Weyl}w_0(1)
 \left(\frac{w_1(1)}{\delta_1}\right)^m
 (\operatorname N Q)^{-p_m}
 \prod_{i=0}^{m-1}\frac{C_i}{A_{i+1}}\,
                    k_{i,m-1-i}b_{i,m-1-i}.
$$

由于链和单提升是单射的，因此行列式恒等式给出了正结果。固定标量和导体功率的比率高度为零。平方恒等式将第$i$个标量$k_{i,m-1-i}b_{i,m-1-i}$的平方反比的高度限制为$2(m-1-i)t x^{999}$。他们的总和最多是$2m^2t x^{999}$。这些在规定水平上的身份给出[(99)](#grh-eq-chain-volume-factor)。

将[(99)](#grh-eq-chain-volume-factor)的比率平方，并在相同扭曲的每一步中使用[(98)](#grh-eq-single-volume-height)，得出

<a id="grh-eq-chain-inverse-height"></a>

$$
\operatorname{ht}\left(\frac{\mathfrak z(1)^2}
                              {\mathfrak z(\vartheta_\iota)^2}\right)
 \le 2D(2\mathcal B_{\mathrm{cov}}-H).
\tag{100}
$$

事实上，单个提升贡献$2D(\mathcal B_{\mathrm{cov}}-H)$，而标量自$m^2t x^{999}\le \mathcal B_{\mathrm{cov}}$以来最多贡献$2D\mathcal B_{\mathrm{cov}}$。

<a id="grh-sec-completion-rows"></a>

### 11.16 主同余层的互补形式

使用放大组上的主同余层在原始主空间上构造一个映射$r_0$。对于它的测试形式$\phi$和相反的代数形式$\Xi$在原群的主要最终水平上，我们证明了恒等式

<a id="grh-eq-completion-period"></a>

$$
I_\vartheta\int \Xi\,\Theta_\vartheta^{\rm pr}(r_0\phi)\,d\mu
      =\frac{\alpha}{d(\vartheta)}\,T_\vartheta(\Xi,\phi).
\tag{101}
$$

这里$\Theta_\vartheta^{\rm pr}$是所有主同余层形式上的链条，$I_\vartheta$是最终测试的主指标，$\alpha$是所有曲折的共同点。终结表达式$T_\vartheta$是下面描述的两个确定列的配对的有限和。

<a id="grh-heading-97"></a>

##### 限制在某一固定的更深层次上。

令$\mathcal M=(\bar\pi)$为标记处与$\bar\pi\pi=g$的乘积。对于[10](#grh-sec-denominators)节中的$b_1$，取$\mathfrak b=\mathcal M^{b_1}$。在放大组$U(Y_0\oplus\langle1\rangle)$上使用主同余层$K(\mathfrak b)$。在每个无穷位处，令$C_v,C'_v$分别为$Y_0$和扩大组上指定类型的单位向量矩阵系数。较小型号的参数$2\lambda_v$是[5](#grh-sec-hermitian-spaces)部分的两倍。放大型与参数$2\lambda_v+1$相反，包含最后一个坐标。

有一个单一的真实点$\omega=(\omega_v)_v$，其限制$y\mapsto \phi((y\oplus1)\omega)$，针对原始小类型和水平$K(\mathcal M)$的形式进行测试，分隔该空间。我们在规定的有限水平上证明了这一点。放

$$
q_*=(\sqrt g)^{\lceil x\rceil},\quad A_*=r^4,\quad
 d_*=q_*^{20A_*(f+1)},\quad E_*=(2r+1)^2,\quad L_*=\lceil20b\rceil.
$$

对于足够大的$x$，尺度给出

$$
\begin{gathered}
 20E_*<A_*,\qquad 2f(r+1)+2\le A_*,\\
 q_*\ge\max\{10^{12},f,2000(r+L_*+1)^6\},\\
 q_*\ge g\,c_{\rm cusp}^2,\\
 10^{30}(E_*\log q_*)^3\le r^7,\qquad
 |\bar\pi^{b_1}|_v=(\sqrt g)^{b_1}\ge d_*^{3r+2}.
\end{gathered}
$$

这里$c_{\rm cusp}=8fr\operatorname{rd}_E+48r^6 f^2N_{\mathfrak D}+1$是有理主能级短矢量位移的常数。采取$N_{\mathfrak D}=N_1d$。$\mathbf Q(\zeta_{N_1d})$的异数整除$(N_1d)$，因此不同处的传递性使该整数处于$E$的绝对异数中。不等式由$x^5\le r\le3x^5$、$f\le N_1=O(x^{11}\log x)$、$20\log b\le\log g\le22\log b$、$b_1\ge b$得出。这里是$\log q_*=O(x\log b)$和$(\log b)^{100}\le x$。并且$b$支配着$x$的每一个固定的力量。两种类型的差距超过$r^7+500(r+1)^3$。

在每个实数符号基础中，两个正参数$2\lambda_v$和$2\lambda_v+1$的前$k-1$个最低权重在正坐标上为零。事实上，在维度$n=r$或$r+1$中，前$k-1$个权重接受校正$(n-1-2i)/2-(p-1-2i)$，其中$p=n-m/2$。其余的$m$和$m+1$最低权重按其指示的顺序具有符号$(-1)^i$，并且在$[-3w_0(v),-w_0(v)]$中严格递减。缺口$w_{j+1}-w_j=2r^8$主导着$2(r+1)$所界定的修正。为小组中的这些$m$个负权重写下$A_i$，为相反放大类型的$m+1$个正权重写下$B_k$，按降序排列。扩大列表的反转保留了它的符号，因为$m$是偶数。连接$B$-列表和$A$-列表。对于每个节点$t$，放置$D_t=\prod_{s\ne t}|t-s|$，然后放置$P_i(X)=\prod_{a\ne i}(X-A_a)$，$P_A(X)=\prod_a(X-A_a)$。使用带列的实数矩阵

$$
M_{ki}=\frac{\sqrt{D_{A_i}}P_i(B_k)}
                  {P_i(A_i)\sqrt{D_{B_k}}},
 \qquad v_k=\frac{P_A(B_k)}{\sqrt{D_{B_k}}}.
$$

对$2m+1$个降序节点，若$\deg P\le2m$，则拉格朗日插值的首项系数恒等式为$\sum_j(-1)^j P(t_j)/D_{t_j}=[X^{2m}]P$。把它分别用于$P_iP_j$、$XP_iP_j$、$P_iP_A$和$P_A^2$。结合所示符号矩阵，得到

$$
\begin{gathered}
 M^*J_B M=J_A,\qquad M^*J_B\mathop{\mathrm{diag}}(B_k)M=J_A\mathop{\mathrm{diag}}(A_i),\\
 M^*J_Bv=0,\qquad v^*J_Bv=1 .
 \end{gathered}
$$

因此，$U_v=(M\ v)$，通过零权重上的恒等式扩展，对于厄米形式是酉的。采取$\omega_v=U_v^{-1}$。所有不同权重的距离至少为$1$，最多为$6w_0(v)$，因此为$\|\omega_v\|\le(r+1)^2(6w_0(v))^{2m+1}$和$\|\omega_v\|^2\le q_*$。如果$g'=\omega_v^{-1}(g\oplus1)\omega_v$，共轭大的最低权重算子的上块是小的。他们在$(g-1)^k$和$(g'-1)^k$上的加权轨迹对于每个$k\ge1$都是一致的。

当$V_v=\mathop{\mathrm{vol}}\{g:\|g-1\|\le1\}$在固定哈尔测度内时，实数周期满足

<a id="grh-eq-completion-restriction-real"></a>

$$
\left|\int C_v(g)\overline{C'_v(\omega_v^{-1}(g\oplus1)\omega_v)}
          \,dg\right|\ge V_v q_*^{-20E_*}.
\tag{102}
$$

以下是此设置中的估计详细信息。输入$T=E_*\log q_*$和$\epsilon=10^{-13}/T$。对于$Z=g-1$来说，$J$-幺正性的行恒等式是

$$
2\Re Z_{ii}=-\sum_j|Z_{ij}|^2
                  +2\sum_{\epsilon_j\ne\epsilon_i}|Z_{ij}|^2 .
$$

具有相同的列标识。通过减去较小的最低权重和较大的最低权重，对$g,g'$的身份进行加权，然后相加。痕迹消失。如果它们的离号希尔伯特-施密特平方和至多为$\epsilon^2$，则非零权重坐标上的每个行和列投影的范数至多为$\sqrt6\,\epsilon$。对零权重坐标的常见压缩是$D$，并且$D^*D-1$通过相同的酉恒等式最多具有$6\epsilon^2$范数。因此，将左侧的两组乘以该共同正块上的反极性因子，将两个矩阵置于希尔伯特-施密特范数的$5\epsilon$或$1$内。两个系数都不会改变，因为它的向量是由这个零权重块上的紧群固定的。对数相位与所有幂的加权迹等式一致。两者都是想象的。方程[(140)](#grh-eq-real-gaussian-coeff)加上这个$T$，给出了实数$u\ge0$的$\frac14 u+4e^{-100T}$内的乘积。在剩余区域中，自$r^7\ge10^{30}T^3$以来，[(139)](#grh-eq-real-coefficient-decay)中的四次方衰减最多给出$e^{-100T}$的绝对值。独立地绝对值至多$(2/\|g\|)^{16E_*}$。对于被积函数$k(g)$，这在两个区域上都有结果

$$
4|k(g)|\le 8\{\Re k(g)+16q_*^{-50E_*}(2/\|g\|)^{8E_*}\}.
$$

使用实维 $2r^2$ 和 $\|g^{-1}\|=\|g\|$ 中的运算符规范包装，最多通过 $\|g-1\|\le q_*^{-8}$ 的右平移 $q_*^{18E_*}$ 覆盖 $\|g-1\|\le1$。在小球上，自 $\|g'-1\|\le q_*\|g-1\|$ 以来，通过近乎相同的系数估计，两个系数的模数至少为 $1/2$。相同的包装为 $R\ge1$ 提供 $\mathop{\mathrm{vol}}\{\|g\|\le R\}\le(1+4R^2)^{2r^2}V_v$。二进求和将 $(2/\|g\|)^{8E_*}$ 的积分限制为 $16^{8E_*}V_v$。因此 $\Re\int k\ge V_v(q_*^{-18E_*}/8- 16^{8E_*+1}q_*^{-50E_*})\ge V_vq_*^{-20E_*}$，证明了所声称的非零。

要使用这些周期，假设$F$与所有指定的限制正交并输入$S=\sup |F|$。令$e(u)=\prod_v \deg_v\overline{C_v(u_v)}$为较小的幂等实数系数。尾部估计给出

$$
J_*=\int |e(u)|\prod_v\|u_v\|^{2A_*}\,du
        \le(8q_*^{2r^2}2^{2A_*})^f .
$$

确实是$|C_v(u)|\le(2/\|u\|)^{4A_*}$。归一化系数平方的层积分给出 $\int\deg_v(2/\|u\|)^{2A_*}\le8q_*^{2r^2}2^{2A_*}$。这是在 $|C_v|\ge1/2$ 半径处与球约束的算子范数堆积，随后是 Schur 正交性。

在第一个最小值至少为$d_*^{-3r}$的点$p$处，在水平$K(\mathfrak b)$处的放大组上取庞加莱级数，以$(p\oplus1)\alpha$为中心，以实数$\alpha$为中心。其限制期除以$\mathop{\mathrm{vol}}K_{U(Y_0)}(\mathfrak b)$。恒等项是

$$
G_\alpha(p)=\int F(pu)
       \prod_v\overline{C'_v(\alpha_v^{-1}(u_v\oplus1)\omega_v)}\,du .
$$

非对角线项的边界为

$$
\frac{10 S}{d_*}
   \prod_v \left(32\|\alpha_v\|^2\|\omega_v\|^2\right)^{A_*}V_v .
$$

对于此估计，将商上的有理平移展开$U(Y_0)$。它们的最后一列是不同的有理向量。在非空有限支撑的平移中，最后一列的差异在于$\bar\pi^{b_1}$倍移动格$Y_0\oplus\langle1\rangle$。它们的实际长度至少为$d_*^2$，因为该格的第一个最小值至少是$1$和$Y_0$中较小的一个。身份翻译的最后一列长度为$1$。列空间的复维数为$f(r+1)$。对于长度为$\lambda$的非同一性最后一列，实际衰减和前面的范数球估计将其综合贡献限制为$S L_\alpha(d_*/\lambda)^{A_*}$，其中$L_\alpha=\prod_v(32\|\alpha_v\|^2\|\omega_v\|^2)^{A_*}V_v$。对于实际估计，将算子衰减的$2A_*$矩分成两个$A_*$矩。第一个的边界是最后一列的长度除以$d_*$。第二个积分在每个地方都以$16^{A_*}V_v$为界。事实上，如果$\|B( u_0\oplus1)\|\le R$，每个$u$和$\|B(u\oplus1)\|\le R$都满足$\|u_0^{-1}u\|\le R^2$，并且范数球堆积估计和二进求和统一给出$B$中的界限。展开小群上的有限陪集是$K_{U(Y_0)}(\mathfrak b)$的平移，因此有它的精确体积。为了完整起见，将柱子分成壳$2^{k-1}d_*^2\le\lambda<2^kd_*^2$，$k\ge0$。包装半径为$d_*^2/2$的不相交球，在第$k$个球中最多给出$(1+2^{k+1})^{2f(r+1)}$列。因此，使用$d_*\ge\max(f,20)$和$A_*\ge2f(r+1)+2$，$(d_*/\lambda)^{A_*}$之和最多为$10/d_*$。这证明了绝对的展开和所述的错误。

由于正交性，周期为零。插入$\alpha=(u\oplus1)\omega$并与$e(u)$积分。富比尼和第一身份

$$
\int e(u)F(puv)\,du=\prod_w C_w(v_w)\,F(p)
$$

给出$F(p)$乘以[(102)](#grh-eq-completion-restriction-real)中积分的乘积。从$32\|\alpha_v\|^2\|\omega_v\|^2 \le (2q_*)^3\|u_v\|^2$开始，除以该乘积得出

$$
|F(p)|\le \frac{10 S}{d_*}\,
           (2q_*)^{3A_* f}q_*^{20E_* f}J_* < S/2.
$$

<a id="grh-heading-98"></a>

##### 尖点位移界限。

令$F$是在厄米阶$r$空间上规定的离散级数类型的一种形式，由有理主能级$K(M)$固定。在$p$处写下$\lambda(p)$作为其第一个最小值，在$f$无穷位上的组合欧几里得范数中。在$E$的绝对值中选择$N_{\mathfrak D}>0$，并放入$C=8fr\operatorname{rd}_E+48r^6f^2N_{\mathfrak D}+1$。如果$0<\delta\le1$并且

$$
\lambda(p)<(\delta/(MC^2))^r ,
$$

则$|F(p)|$以$|F(pu)-F(p)|$对于$\max_v\|u_v-1\|\le\delta$和$u_f=1$的上界为界。

对于半径估计，闵可夫斯基第二定理给出了移动格的$E$基，其长度最多具有$(8fr\operatorname{rd}_E)^{r/2}$的乘积。事实上，在具有索引$1,2f+1,\ldots,2f(r-1)+1$的真实连续最小值处连续选择一个$E$独立向量。这些最小值提升到$2f$的乘积至多是所有$2fr$个最小值的乘积。将第二定理应用到欧氏球上，并使用余体积$(\operatorname{rd}_E/2)^{fr}$作为自对偶移动格。这甚至给出了断言的上限常数。将最短的非零向量与该基相邻，并逐渐对$r+1$长度$s_0,\ldots,s_r$进行排序。自从

$$
\left(\prod_a s_a\right)^2
 \le \lambda(p)^2 C^r < (\delta/(MC))^{r+1},
$$

有$i\le r-i$和$s_i s_{r-i}<\delta/(MC)$。第一个$i+1$和第一个$r-i+1$向量的有理跨度是正交的，因为每个对应的厄米个乘积都是积分，并且在每次嵌入时都具有绝对值$<1$。它们的维度至少为$i$和$r-i$，因为只有一个向量被添加到基础上。因此，这两个跨度是非零各向同性空间及其正交补。令$A,Y$为其在移动坐标中的列框架，与零列相邻以给出$r$×$r$矩阵。在有限位处两者都是积分。在无穷远处$\|A_v\|\le\sqrt r\,s_i$和$\|Y_v\|\le\sqrt r\,s_{r-i}$。用$J$表示这些坐标中的标准格拉姆矩阵。

对于矩阵$T=YcMA^*$，将

$$
\mathcal E_J(T)=1+2(T-T^*-T^*JT)J .
$$

这种形式的元素正是各向同性子空间的单能根，且$\mathcal E_J(S)\mathcal E_J(T)=\mathcal E_J(S+T-S^*JT)$。对于第一个断言，在维特分解$A\oplus C_0\oplus A^\vee$中写下$T J$。它在$A^\perp$处消失，并在$A^\perp$处出现图像。如果其剩余的两个块在$(1,3),(2,3)$位是$B,D$，则$\mathcal E_J(T)$的非同一块是$2D$、$-2D^*J_{C_0}$和$2(B-B^*-D^*J_{C_0}D)$。这些涵盖了酉部首。从$A^*JY=A^*JA=0$开始，后面的乘积公式相乘。相同的公式适用于参数$T$中的中心分量。

对于每一个阿黛尔，可以选择一个具有积分有限差分且绝对值之差最多阿基米德的有理数$4f^2N_{\mathfrak D}$。首先减去一个有理数进行有限差分积分。然后在$2f$个长度最多为$2fN_{\mathfrak D}$的$\mathcal O_E$个独立向量的实数跨度中舍入。这些向量存在于引理[8.1](#grh-lem-small-columns)中使用的相同欧几里得转移界限：实对偶的第一个最小值至少是$N_{\mathfrak D}^{-1}$。舍入保留积分有限差。通过输入到$c$，选择$c_0$，然后输入到$d=-M c_0^*Y^*JYc$，选择$d_0$来应用此条目。元素$\mathcal E_J((A d_0-Y c_0)MA^*)$在原框架中是有理数。左乘它给出残差参数

$$
T_{\mathrm{res}}=\bigl(Y(c-c_0)-A(d-d_0)\bigr)MA^* .
$$

它的有限项可以被$M$整除。其真实算子规范受$8Mr^2 f^2N_{\mathfrak D}s_i s_{r-i}\le\delta/6$限制。因此，从$\|\mathcal E_J(T_{\mathrm{res}})-1\|\le 4\|T_{\mathrm{res}}\|+2\|T_{\mathrm{res}}\|^2$开始，$\mathcal E_J(T_{\mathrm{res}})$在有限位处属于$K(M)$，并且在无穷远处位于$1$的$\delta$之内。这将根式的每个阿代尔的点以其有理点为模简化为规定的有限水平和实球。

$F$沿该根的常数项为零。可以直接使用一阶卷积$F=R(e)F$：将两个积分互换后，沿共轭实根分解实数哈尔测度。常数项在该根式下是不变的，并且实数离散级数系数沿其每个平移的积分因其尖点为零，如第[7.2](#grh-sec-seesaw-projections)节的论证。两个积分都是绝对积分，因为根式商具有有限体积并且$e$是可积的。使用刚刚证明的约简和$K(M)$不变性，对其概率商的差值$F(pu)-F(p)$进行平均。这就证明了有界。

对于小于$d_*^{-3r}$的第一个最小值，从$g\,c_{\rm cusp}^2\le q_*\le d_*$开始，在$M=g$处应用有理尖点位移，半径为$d_*^{-2}$。该位移将$|F(p)|$限制在$\max_v\|u_v-1\|\le d_*^{-2}$的$|F(pu)-F(p)|$的上界。为了限制差异，用$e$复制$F$并翻译积分变量。对于单位向量系数的乘积，没有形式度数的差异在这里具有全局 Lipschitz 界限$q_*^2d_*^{-2}$，由个体界限$100(r+L_*+1)^5\|u_v-1\|$和$f\le q_*$。它的平方以该界限乘以两个系数乘积的绝对值之和为界。然后，四次方尾部将差值的积分与形式度限制为$2q_* J_*/d_*$。因此$|F(p)|\le(2q_*/d_*)J_* S<S/2$也在这些点上。由此可知$F=0$。

<a id="grh-heading-99"></a>

##### 初始对角线周期。

$z=0,1$两格写$V_{a,b}$、$Z_{a,b}$，分别为$r+(a+b)t$、$r+1+a(t+1)+b(t-1)$。在两个网格中，索引$j$处的路径从$(0,m)$开始，下降到$(0,j)$，然后上升到$(j,j)$。在$(j,j)$处，较大的一组是较小的一组，并添加了一行符号$(-1)^j$。通过双线性积分在$F(y)\Phi((y\oplus u^j)g_\infty)$的较小商上对输出进行配对。这里$u$是公共模数$\mathfrak bQ$的有限翻转标量，$g_\infty$是较大对角群的实点。用$\mathcal P_j$表示该配对。在$v$处，使用[5](#grh-sec-hermitian-spaces)节的$\lambda_v(i)$，将其公式扩展到较大网格上的$i=r$。在网格$z$的$(a,b)$处继承的坐标$i$有符号$(-1)^{A_i+\min(A_i,b)}$，其中$A_i=(i+1-k)_+$，并且所有添加的坐标都有正号。在公共移位之前，三个块中的双倍参数是

$$
\begin{array}{ll}
 2\lambda_v(i),&0\le i<r+z,\\
 2w_l(v)+t-1-2s,&1\le l\le a,\quad 0\le s<t+z,\\
 -2w_l(v)+t-1-2z-2s,&1\le l\le b,\quad 0\le s<t-z.
 \end{array}
$$

班次为$V$上的$-((a+b)\bmod 2)$和$Z$上的$1$。对两条路径上的表单使用此参数的相反值。垂直边缘使用联合谐波来显示参数，而下降则使用相反的类型。水平边缘使用相反参数的联合谐波。在等级$n$中，分裂字符在垂直$V$和水平$Z$边缘为$\mu_l^0\vartheta^l\upsilon_1^{\lfloor n/2\rfloor}$，在其他两种边缘为$\mu_l^0\upsilon_1^{\lceil n/2\rceil}$。这里$l=b+1$在垂直边缘，$l=a+1$在水平边缘。

在[7.2](#grh-sec-seesaw-projections)节的匹配约定中，居中后，要匹配的双重继承条目是垂直边缘上的$2(\lambda_v(i)+w_{b+1}(v))+z$和水平边缘上的$2(w_{a+1}(v)-\lambda_v(i))-z$，并且该对的两侧具有相反的值。在垂直边缘上，继承坐标的符号在$A_i>b$时精确变化，这也是当其中心条目为负时。在水平边缘上，两个符号一致，并且所有继承的居中条目均为正。旧添加块中的条目在每种情况下都具有正的中心值，因为连续的$w_l(v)$与$2h_2$不同。所有匹配条目的绝对值均大于排名增量。新块是连续的双串$d-1,d-3,\ldots,1-d$，按其两个顺序之一，其中$d=t-z$垂直，$d=t+z$水平。相反符号间隙超过了实际系数估计的等级和矩阈值，因为等级最多为$2n_m$，并且未加倍参数中相反符号之间的间隙至少为$h_2/2$。因此，该部分的投影和快速减少参数适用于网格边缘。

写下$R_*=\mathcal O_E/\mathfrak b Q$、$R_0=\mathcal O_E/\mathcal M Q$、$R_1=\mathcal O_E/\mathfrak b$。$V$第一行使用$R_0$。$Z$第一行使用$R_1$，并且使用未扭曲的字符。在节点$(0,i)$处设置

$$
w_{z,i}=|\mathrm{GL}_{n_{z,i}}(R_z)|,\qquad
 I_{0,i}=|\mathrm{GL}_{n_{0,i}}(R_*)|,\qquad
 I_{1,i}=w_{1,i},
$$

其中$n_{z,i}$是该节点的排名。这些$I$是公共残基组中的节点索引：级别是$V$第一行上的同一性，是归约到$Z$第一行上$R_1$的核。约简$R_*\to R_0$反映了可逆性并且适用于矩阵。因此

$$
w_{0,i}=\kappa_i I_{0,i},\qquad
 \kappa_i=\left(\frac{|\mathcal O_E/\mathcal M|}{|\mathcal O_E/\mathfrak b|}
                                      \right)^{n_{0,i}^2}.
$$

特别是$\kappa_i$独立于$Q$。

令$D_z$表示第一行下降，每一步的权重为$w_{z,i}$。在第一行中，双线性附加通过首先在一个变量中积分相同的θ 核，然后在另一个变量中积分，两侧具有完全相同的因子$w_{z,i}$。快速递减形式的核收敛允许 Fubini。扩大群上的加权链通过第[11.14](#grh-sec-weighted-triangle)节的第一个箭头加倍论证和不可分割的平方恒等式在$K(\mathfrak b)$处单射。在放大的三角形中，基本等级为$r+1$，每个添加的块的大小为$t-1$，并且角色在其等级转移中以上限而不是下限来扭转。两个角的行数相等，奇偶数也为偶数。因此，相同的居中列表具有所需的相反符号，以及长度不匹配的连续块$t-1$。第一个接收器的等级为$r+t>2(r+1)$，更深模量的左逆测试给出了其急剧加倍的质量。每个步骤都通过其包含指标和行列式协方差来保留此主同余层。如果一个形式与$D_1$的图像正交，则对其加权提升的共轭进行测试使其平方范数为零。因此$D_1$将较大网格的确定空间映射到$K(\mathfrak b)$处放大的组上。

让$P_{\mathcal M}$表示较小组上$K(\mathcal M)$的概率平均。如果$y$已经被$K(\mathcal M Q)$和$s\in K(\mathcal M)$固定，则将其归约模$\mathfrak b$的倒数提升到由标记对支撑的单元$v$。然后$v\in K(\mathcal M Q)$和$sv\in K(\mathfrak b)$。通过改变积分变量，在两个输入同时平移$sv$和$\operatorname{diag}(sv,1)$的情况下，对角线周期保持不变。较大的输入由后者固定，$y$由$v$固定。因此，它的配对不受$R(s)$和$P_{\mathcal M}$的影响。这证明了对真实点$\omega$的限制，然后是对原始真实类型和级别的彼得松投影，即使对于级别$K(\mathcal M Q)$的较小测试也代表对角线配对。用$D_1$和$r_0$来表示这张图的合成。它是与扭曲无关的并且受到固定深度限制参数的约束。

我们在网格计算开始时给出系数。对于残差矩阵元组$S=(S_e)_e$，将$\Xi,\phi$的两个未加权点下降的周期$\mathcal P_0$写为$F_0(S)$。让$\Phi_0(F)=\sum_S F(S)$，每个第一行边缘有一个选择$S_e$，减少到其坐标包含在$R_z$中。这将每个包含指标替换为$R_*$中其残留指标的总和，而不改变Schwartz函数。特别是

$$
\mathcal P_0(D_0\Xi,D_1\phi)
       =\left(\prod_{i<m} w_{0,i}w_{1,i}\right)\Phi_0(F_0).
$$

给出从$P$到$P'$的边，其决定字$\chi_e$，是相应等级字的驯服部分。在垂直边缘上，它在$V$中带有$\vartheta^{i+1}$，并且在$Z$中未扭曲。在水平边缘上，它在$V$处未扭曲，并在$Z$处带有$\vartheta^{a+1}$。对于碱基元组$a$，将

$$
S(a)_e=a_{P'}^{-1}S_ea_P,\qquad
 \chi_{\mathcal E}(a)=\prod_{e\in\mathcal E}
           \chi_e(\det a_{P'}/\det a_P).
$$

点基准上的有限韦伊作用恰好给出了这个比率。由此可见，通过沿着每次下降改变基数，$F_0(S(a))=\chi_{\mathcal E_0}(a)F_0(S)$当两个最终的基数变化是相同的并且较大的初始基数变化将较小的基数扩展$1$。

选择这样的基$a(\boldsymbol x)$，方法是取两行和所有$i<m$的$I_{z,i}$-索引节点级别的残差陪集的乘积，选择代表，并用较小的初始矩阵的块扩展替换较大的初始矩阵。项数仍为$\prod_{z,i<m}I_{z,i}$。采取

$$
\Lambda_0(F)=\sum_{\boldsymbol x}
     \chi_{\mathcal E_0}(a(\boldsymbol x))
          \Phi_0\bigl(F(S(a(\boldsymbol x)^{-1}))\bigr).
$$

在$F_0$处，每个特征取消其逆，因此$\Lambda_0(F_0)=(\prod_{z,i<m}I_{z,i})\,\Phi_0(F_0)$。对于任意的$F$，通过可接受的碱基族进行翻译会排列陪集。两个代表的区别在于相应的节点级别。原始包含和在这些水平下是等变的，因为它们的减少是$R_z$中的恒等式。较大的一排未扭曲。这证明了$\Lambda_0(F(S(a)))=\chi_{\mathcal E_0}(a)\Lambda_0(F)$对于任何族在对角线和最终节点处都是可允许的。每个非零系数都是单位根，并且扭曲边上的矩阵具有逆矩阵。最多有$q_R^{4m}$个被加数，其中$q_R=|R_*|^{(2n_m)^2}$个。

阶段$j$的网格周期包括来自初始测试$\Xi$中的公模的因子$I_{0,m}$。因此零级恒等式是

$$
w_{0,m}\mathcal P_0(D_0\Xi,D_1\phi)
   =\left(\prod_{i=0}^m\kappa_i\right)
                  I_{0,m}\Lambda_0(F_0).
$$

第一行附加词和$r_0$的定义将左侧标识为

$$
I_\vartheta\int\Xi\,\Theta_\vartheta^{\rm pr}(r_0\phi),
 \qquad I_\vartheta=w_{0,m}=[K_0:K(\mathcal M Q)].
$$

以这个身份测试属于主同余层$K(\mathcal M Q)$。链范数的接收空间具有较大的子群$J_m$，由标记恒等约简和$Q$处的块抛物线给出。它的层次特征在$K(\mathcal M Q)$上是微不足道的，因此相同的链向量是固定的并且可以在该主同余层上进行测试。如果在那里计算其类和范数，则每个$J_m$类给出一个乘以$[J_m:K(\mathcal M Q)]$的组合权重。点检验采用[(101)](#grh-eq-completion-period)中的主要指标。

<a id="grh-heading-100"></a>

##### 从$j$到$j+1$的转变。

每个$j$处的路径索引和允许的碱基变化如上。我们明确了平方交换的点和归一化。对于正方形，将其两个输入分块矩阵连接成$Y$，并使用输出分块矩阵$X$，其行对应于互补坐标块。放

$$
\delta_\chi(X,Y)=\chi(\det h)/|\mathrm{GL}_b(R_*)|
$$

当$X$是$h^{-1}$和$Y$行的最后一个块时，是$h$的前$b$列，否则等于0。正方形的$\chi$是它的两个相邻边字符的乘积的倒数。提升的两个阶数满足伙伴数据的平方律，标量为$\kappa/c_{\square}(\vartheta)$。因此，如果$Y$的一个块有左逆，则其在旧顺序中的提升值是该标量乘以$\delta_\chi(X,Y)$乘以新顺序值的总和（超过$X$）。事实上$Y$可以完成为可逆矩阵，并且核公式中所有基$Yh$的总和给出了其行列式协方差，并用$|\mathrm{GL}_b(R_*)|$抵消。如果一个块支持$Y$的左逆，则将其堆叠在$X$上，与完成矩阵相乘后得到一个可逆矩阵。它的逆给出了$X$的相反块的左逆。

对于加权元组和，该公式可与单位根系数一起使用。在$Y$的每个自由轨道中改变其$b$列，选择一个代表。将图核乘以代表处为$|\mathrm{GL}_b(R_*)|$而其他地方为零的函数。每个轨道上的概率平均值是$1$。图协方差为

$$
\delta_\chi(f^{-1}Xg,g^{-1}Yh)
 =\chi(\det f\,\det h/\det g)\,\delta_\chi(X,Y).
$$

因此，使用$\Lambda(F(S(a)))=\chi_{\mathcal E}(a)\Lambda(F)$对列基进行平均后，插入此函数会在元组总和中给出相同的值。对于带有额外线的正方形，该线上的基础变化为$1$，因此在平均过程中，加性傅里叶因子保持不变。新系数（如果非零）是指示的行列式特征乘以加性傅里叶特征。两者都有有限阶。两个新的矩阵选择最多给出$q_R^2$项。在元组和中替换相同的协方差证明了新路径的等方差，因为两对相对的边具有相同的字符。

在$V$路径上移动一个下降经过$j$个升降机，在$Z$路径上移动另一个下降经过$j$个升降机，每个下降都需要应用$j$次这个平方公式。他们给出标量$\kappa_{j,z}/c_{j,z}(\vartheta)$和$c_{j,z}$成本$j$个方格，并将$2j$个矩阵选择添加到每个网格中的指数。在对角线交叉处再次使用互补秩正方形。一条线有符号$-(-1)^j$，并在下一个对角线处更改为相反的符号。对于这个一阶因子，反转公式为

<a id="grh-eq-completion-grid-flip"></a>

$$
\theta^{\langle-u_0\rangle,V'}[D,P](k,y)
   = c_{j,\mathrm f}(\vartheta)\,
     \theta^{V',\langle u_0\rangle}[\widehat D,P'](y,ku),
 \qquad
 |c_{j,\mathrm f}|^2\,|R_*|^{\operatorname{rk}V'}=1.
\tag{101a}
$$

这里$u_0=(-1)^{j+1}$、$V'=V_{j+1,j}$、$k=(1,u^j)$、$s'=\operatorname{rk}V'=r+(2j+1)t$是偶数。输入的字符为$(1,\mu_{j+1}^0\upsilon_1^{s'/2})$。输出字符为$(\mu_{j+1}^0\vartheta^{j+1}\upsilon_1^{s'/2},\upsilon_1)$。使用非归一化有限傅里叶变换$\widehat D(Y)=\sum_X D(X)\psi(\mathop{\mathrm{tr}}(YX))$。这里$\psi$是相反线偏振传输的原始残差特征，包括该线上坐标的单位变化。下面的傅里叶系数在该交叉处使用相同的特征。取$P'$为相应相反实极化的带符号转置。这是相反对傅里叶反演的线性情况。其模量的平方与未扭曲模量的比值是$\operatorname N Q$的整数次幂。

<a id="grh-heading-101"></a>

##### 实际变量周期的回调。

对于$\mathbf x=(\vartheta,\Xi,\phi)$，令$P_j(g;\mathbf x)$为两个路径输出的周期$\mathcal P_j$，第一个输入为$I_{0,m}\Xi$，由元组泛函$\Lambda_j$组合。这里$g\in U(Z_{j,j})_\infty$。每一步我们通过前面的有限矩阵运算选择$\Lambda_{j+1}$。对于任何数字$\mathcal T(\mathbf x)$，我们将使用蕴涵

<a id="grh-eq-completion-pullback"></a>

$$
\begin{aligned}
 &\bigl[\forall q\in U(Z_{j+1,j+1})_\infty\ \exists b_{j+1}(q)\in\mathbf C\
           \ \forall\mathbf x\quad P_{j+1}(q;\mathbf x)=b_{j+1}(q)\mathcal T(\mathbf x)\bigr]\\
 &\quad\Longrightarrow\quad
  \bigl[\forall g\in U(Z_{j,j})_\infty\ \exists b_j(g)\in\mathbf C\
           \ \forall\mathbf x\quad P_j(g;\mathbf x)=b_j(g)\,\mathcal T(\mathbf x)/d_j(\vartheta)\bigr].
 \end{aligned}
\tag{101b}
$$

我们在实际接收组上使用右卷积，按照约定

$$
R(a)F(y)=\int a(q)F(y(q,1))\,dq .
$$

在任何网格边缘上，让$L_Q$表示具有任意实数多项式$Q$的提升，以及与具有边缘谐波的提升$L$相同的有限数据。真实接收组上有$a_Q\in C_c$，指定源类型上有$L_Q=R(a_Q)L$。函数$a_Q$与有限基准和扭转无关。事实上，源系数幂等投影到用相应的目标序列张量的所选源系数线。[11.3](#grh-sec-comparison-rallis)节的嘉当计算表明投影谐波非零。根据实际对应关系，它跨越了目标最低类型中的最高线。对于投影多项式向量，取其目标紧凑类型的有限和。通过目标序列的不可约性，真实投影的投影联合谐波跨越有限维空间。平均这些有限跨度集根据翻译点的足够小的邻域中支持的平滑概率凹凸进行翻译。它们的紧凑型投影仍然具有跨度。紧凑型投影仪通过维度加权共轭特征的有限和在最大紧凑群上进行卷积。将其与凹凸组合在一起可以在真实组上提供紧凑支持的平滑卷积。这将投影多项式向量精确地表达为对此类卷积的投影联合谐波的作用。在规定的约定中，θ 核的右协方差给出$R(a_Q)$。第[7.2](#grh-sec-seesaw-projections)节的系数矩论证证明了在每条边上插入源幂等的合理性。

我们阐明了两个跷跷板中使用的含义。在具有外部变量$y$和内部变量$z$的二重积分中，将核恒等式写在恒等实数翻译为

$$
N(y)\theta_{-}[p](J(y),z)=M(z)\theta_{+}[Q](y,J'(z)).
$$

两侧的有限数据可能取决于元组。权重$N,M$适中，地图$J,J'$具有多项式高度界限。对于形式$F(y),G(z)$，针对该产品进行整合，并应用$L_Q=R(a_Q)L$，给出准确的身份

<a id="grh-eq-completion-seesaw-convolution"></a>

$$
\begin{aligned}
  &\int N(y)F(y)(D_pG)(J(y))\,dy\\
  &\qquad=\int a_Q(q)\left(\int M(z)G(z)(LF)(J'(z)(q,1))\,dz\right)dq,
 \end{aligned}
\tag{101c}
$$

其中$D_p$是内核在左侧的下降。在这些积分中，形式迅速递减且有界。对于实数 theta 向量$v$和固定的有限数据，核上的界限是$O(\|v\|H_1^A H_2^A)$，在[7.2](#grh-sec-seesaw-projections)部分的振荡范数中，$H_1,H_2$是第一个最小值的倒数在$1$处被截断。对于这个界限，在两个参数中应用第[11.7](#grh-sec-exchange-top)节的高度减少膨胀，然后对有界高度集使用理性重新索引。膨胀及其逆位于一个固定的紧致集合中，并且有$O(1+\log(H_1H_2))$个，给出了由紧致集合上的振荡器算子有界性约束的多项式。具有固定线的块包含最多将高度乘以其固定高度，因为直接和的最小值是两个最小值中较小的一个。重新索引基础可以保留高度。因此，通过两个有限体积商上的可积积，中等权重的$F,G$倍的快速减小支配了内核。在卷积积分中，绝对收敛也遵循

$$
\|a_Q\|_1\|LF\|_\infty\int |M(z)G(z)|\,dz<\infty .
$$

在中间的正方形上，取中间组上两个卷积的彼得松乘积。对于具有系数幂等的相同类型的形式$e_M$，Schur 正交性给出

$$
\langle R(a)F,R(b)G\rangle
 =\langle F,G\rangle
   \int\!\!\int \overline{a(h)}b(k)
       \frac{\overline{e_M(h^{-1}k)}}{e_M(1)}\,dk\,dh.
$$

事实上，右不变性将平移的内积减少了$h^{-1}k$，其在固定向量线上的系数是$\overline{e_M(h^{-1}k)}/e_M(1)$。系数是有界的并且卷积函数是可积的。当中间组上的表格提供快速下降时，点内核使用相同的乘积估计。对于中间组上没有形式的积分，伙伴数据在列侧保持可逆，在行侧保持满射。然后，第[11.7](#grh-sec-exchange-top)节的海森堡差分估计的衰减将核均匀地限制在该变量中，并且两个角变量中的多项式高度增长。它们快速递减的测试形式和有限商体积再次给出了可积界限。因此方阵和[(101c)](#grh-eq-completion-seesaw-convolution)中积分阶次的改变是有效的。

若各实点处的新加权周期均为$b(q)\mathcal T(\mathbf x)$，则[(101c)](#grh-eq-completion-seesaw-convolution)中的原加权周期为$\mathcal T(\mathbf x)\int a_Q(q)b(q)\,dq$。若$\mathcal T$有非零坐标，则以周期的该坐标除以对应的$\mathcal T(\mathbf x)$，定义$b(q)$。由控制收敛定理，该函数连续，且以内层周期的可积界为界。若$\mathcal T\equiv0$，可取$b=0$。有限元组求和可与上述每个积分交换。用任意实点$g$右平移下降的输出，会把核中的$p$替换为其实向量在$(g,1)$作用下的韦伊平移，有限位数据保持不变。由同一可积界，原二重积分关于该向量连续且线性。平移所得的多项式向量属于施瓦茨空间。用谐振子的幂估计系数，可知其厄米特展开在施瓦茨半范数下收敛。高斯系数范数关于这些半范数连续，因而有限多项式向量可在该范数下逼近平移后的向量。因此，在张成用的多项式集合上成立的恒等式，对每次平移给出相同的公共标量关系。将其投影到有限的三元组集合$\mathbf x$。由相应的$\mathcal T$值张成的直线是闭的。在同时包含一个固定非零坐标和任意其他坐标的集合上取极限，可知所有三元组共用同一个系数。

以下是该计算的两个应用。输入$A=V_{j,j}$、$B=Z_{j,j}$、$C'=Z_{j,j+1}$、$C=V_{j+1,j}$、$D=V_{j+1,j+1}$、$E'=Z_{j+1,j+1}$。有一个保号坐标标识$e:U(C')\to U(C)$：它们的等级是$r+(2j+1)t$，它们的负索引都是$\lfloor(m-j)/2\rfloor$。也可以在有限矩阵参数上使用此标识。设$U(B)$中的$J_j(y)=y\oplus u^j$，$U(E')$中的$J_{j+1}(z)=z\oplus u^{j+1}$，理解两条对角线的符号底。

移动两次下降后， $A$ 上的较小输入刚刚从 $V_{j,j+1}$ 下降，较大输入是从 $C'$ 到 $B$ 的下降。将后一个内核的多项式因式分解为 $A$ 列上的 $Q$ 乘以额外列上的 $p$，并将其点矩阵拆分为 $A$ 块和列 $X_L$。此类乘积跨越多项式。沿 $J_j$ 的限制将内核分解为 $(A,C)$ 的内核，在 $(y,e(z))$ 乘以 [(101a)](#grh-eq-completion-grid-flip) 的行内核。在反转行时，在 $(e(z),(1,u^{j+1}))$ 处为 $(C,\langle(-1)^{j+1}\rangle)$ 的内核写入 $W_{p,D_L}(z)$，并带有 $p$ 和行数据 $D_L$ 的有符号转置。这是$z$的一个中等功能。在[(101c)](#grh-eq-completion-seesaw-convolution)中，我们有$N=1$、$J=J_j$、$J'=e$和$M=c_{j,\mathrm f}W_{p,\widehat{\mathbf1}_{X_L}}$。卷积的接收组是 $U(C)_\infty$。这里旧的额外行上的第一个分割字符是微不足道的，并且 $A,B$ 上共享的未扭曲的排名变化一致，因为它们的排名分别是奇数和偶数，并且相差一个。

在此中间阶段将线数据扩展为

$$
\widehat{\mathbf1}_{X_L}=\sum_k\psi(\mathop{\mathrm{tr}}(kX_L))\mathbf1_k.
$$

对于每个$q\in U(C)_\infty$，正方形恒等式将从$V_{j,j+1}$经$A$到$C$的路径更改为经过$D$到$C$的路径。它的标量是$\kappa_{j,\square}/c_{j,\square}(\vartheta)$。新元组在$D$的边缘有一个矩阵，在$E'$的边缘有一个矩阵。在后一个矩阵中，$D$上的行块是下降$D\to C$的剩余数据，剩下的行是新的$k$。具有傅里叶因子的行列式核$\psi(\mathop{\mathrm{tr}}(kX_L))$，以及上面的轨道归一化，精确地给出了$\Lambda_{j+1}$。这些选择独立于实多项式和转换。

对于由此产生的中间周期，请使用跷跷板和$N=W_{p,\mathbf1_k}$、$J=e$、$M=1$和$J'=J_{j+1}$。从$D$到$C$下降的多项式$Q$，乘以额外行上$p$的带符号转置，提供从$C'$到$E'$提升的实数多项式。其核的直和恒等式是这个跷跷板与标量一的匹配恒等式。事实上，大目标分裂角色从额外的行中精确地获得了$\upsilon_1$，因为$D$的排名为奇数，而$E'$的排名又多了一个。现在的卷积组是$U(E')_\infty$。因此，只要[(101b)](#grh-eq-completion-pullback)的假设成立，平方之后的中间周期就具有通过将$b_{j+1}(q)$与该卷积积分而获得的系数，首先对于恒等处的多项式下降数据，然后对于$U(C)_\infty$中通过密度参数的每个实数平移。第一个跷跷板通过相同的参数将这个中间系数拉回到$U(B)$的每个实点。两条路径下降和平方贡献其固定分子$\kappa_{j,0}\kappa_{j,1}\kappa_{j,\square}$至$b_j$。取决于扭转的乘数是

$$
d_j(\vartheta)^{-1}
   =\frac{c_{j,\mathrm f}(\vartheta)}{c_{j,0}(\vartheta)
             c_{j,1}(\vartheta)c_{j,\square}(\vartheta)}.
$$

这就证明了[(101b)](#grh-eq-completion-pullback)。

分子因子具有成本$j,j,1$，分母成本为零。在网格方块$(a,b)$上，互补字符是$(\mu_{a+1}^0\mu_{b+1}^0\vartheta^{h+1})^{-1}$，$h=b$在$V$上，$h=a$在$Z$上。我们可以通过$4j+2$来限制成本，这是元组指数增加的共同津贴。路径积分和这些标量被定义为扭曲正方形上的$\eta=\vartheta^{j+1}$，所有模数都具有相同的$Q$。迭代给出$d(\vartheta)=\prod_{0\le j<m} d_j(\vartheta)$和元组顺序$4m+2m^2$。因此

$$
\operatorname{ht}\bigl(|d(\vartheta_\iota)/d(1)|^{-2}\bigr)
       \le4m^2t x^{999}.
$$

<a id="grh-heading-102"></a>

##### 确定列上的转换。

公共残基组中$(a,m)$处的节点索引写为$I^{\rm end}_{z,a}$。起始值$I^{\rm end}_{0,0}$为$I_{0,m}$。每隔一个$I^{\rm end}_{z,a}$等于其一般线性群在$R_1$之上的阶数并且与扭曲无关。令$n^{\rm end}_{z,a}$为$(a,m)$组的排名。对于这些明确的组中的任何一个，为其节点级别写$K$，$I_K=[K_0:K]$，并设置

<a id="grh-eq-completion-class-average"></a>

$$
\mathcal I_K f=\sum_{c\in\operatorname{Cl}(K)}
    \frac{1}{|\operatorname{Aut}_K(c)|}\int_K f(ck)\,dk_K,
 \qquad dk_K=I_K\,dk|_K .
\tag{101d}
$$

这里$dk$是有限的哈尔测度和$\mathop{\mathrm{vol}}K_0=1$，所以$dk_K$是概率测度。有限商上的被积函数在有理点下是左不变的，在右边是平滑的。对于固定它的子组$K'\subset K$，紧凑平均值是$K/K'$上的平均值。将每个双陪集分解为$K'$类得到$\mathcal I_K f=[K:K']^{-1}\Sigma_{K'}f$，类权重为[(72)](#grh-eq-exchange-class-level)。

对于固定元组，令$E_{z,a}$为从$(0,m)$到$(a,m)$的点提升的代数链，每条边都有缩放的真空。每个点提升被$\mathcal I_{K^{\rm end}_{z,a}}$应用于其多项式矩阵核与源值的乘积。两个最高向量系数的紧凑 Schur 正交性给出了源 Weyl 维数的倒数。它们的联合谐波与多项式矩阵核的系数成正比，在无穷大处具有固定比例。分析测度的有限部分在节点级别具有质量$(I^{\rm end}_{z,a})^{-1}$。因此解析边是代数边解析向量的$\beta_{z,a}/(I^{\rm end}_{z,a} \nu_{\rm vac}^{\,n^{\rm end}_{z,a}n^{\rm end}_{z,a+1}})$倍，其中$\beta_{z,a}$是固定的，$\nu_{\rm vac}$是真空尺度。特别是，通过$a$的未加权分析链是$E_{z,a}$的分析向量的$C_{z,a}I^{\rm end}_{z,a}/I^{\rm end}_{z,0}$倍，其中

$$
C_{z,0}=1,\qquad
 C_{z,a+1}=\frac{\beta_{z,a}C_{z,a}}
 {\nu_{\rm vac}^{\,n^{\rm end}_{z,a}n^{\rm end}_{z,a+1}}
     I^{\rm end}_{z,a+1}(1)} .
$$

即使对于其各个点内核具有较小稳定水平的元组，也会出现有限概率均值。

在最后的对角线上，我们将$V$显示的双倍参数与$Z$的相反参数进行比较。在每个地方，以$2w_l$为中心的$V$的正添加块有$t$个条目。相对的$Z$块之间有$t-1$个条目。陡峭的$Z$条目$2w_{l+1}-2h_2-1$，$1\le l\le m$，每个条目按降序排列在相应的块之前。自$w_{l+1}-w_l=2h_2$以来，它们位于相邻的中心之间。陡峭的$Z$入口$2w_1-2h_2-1$位于每侧剩余的$k-1$有界入口之前。$Z$上的条目是$V$上的条目在否定之前颠倒顺序后向下移动一位。在负方向上，陡峭的$V$入口$2h_2-2w_l$位于以$-2w_l$为中心的区块之前。其中，$Z$的$t+1$个条目围绕$V$的$t$个条目。这些列表从最大的$Z$条目到最小的$Z$条目交替。这使得较大权重的紧凑分支成为较小权重的对偶。扩展额外行中的最高次要给出整数分支图，从连续交错权重的差异中选择满足该行的列数。将其用积分对偶性组合得到矩阵$B_{\rm end}$。它的线外行列式指数$L_v$受到盒子数量加上较大权重的绝对行列式指数的限制。

为标量系数实现中的两个实 Weyl 作用写下$\rho_0,\rho_1$，并具有最高向量泛函$\ell_0,\ell_1$。对于每个$q\in U(Z_{m,m})_\infty$，对$U(V_{m,m})_\infty$进行紧凑平均给出

$$
\begin{aligned}
  &\int \ell_0(\rho_0(a^{-1})v_0)\,
       \ell_1(\rho_1(q^{-1}(a^{-1}\oplus 1))v_1)\,da\\
  &\qquad=\beta(q)\,v_0^{\mathsf t}B_{\rm end}v_1
     \qquad\text{对所有 }v_0,v_1.
 \end{aligned}
$$

事实上，积分将两个泛函投影到它们的一维不变分支空间上。只有较大的实泛函被$q$翻译。因此$\beta(q)$与有限点值和$\vartheta$无关，代数输入的对角线周期是其点值分支对的$\beta(q)/I^{\rm end}_{0,m}$乘以$\mathcal I_{K^{\rm end}_{0,m}}$。如果其较小的参数为$h$，则其较大的参数为$\mathop{\mathrm{diag}}(h,u^m)$。对于两条链，设$T_\vartheta(\Xi,\phi)$为点链$E_{z,m}$的代数类积分，与$\Lambda_m$组合，这是阶段$m$的元组泛函。$P_m$中的因子$I_{0,m}=I^{\rm end}_{0,0}$给出了每个$q$和每个三元组的确切终端身份。

<a id="grh-eq-completion-end-real-period"></a>

$$
P_m(q;\vartheta,\Xi,\phi)
  =\underbrace{\beta(q)\,C_{0,m}C_{1,m}
       \frac{I^{\rm end}_{1,m}}{I^{\rm end}_{1,0}}}_{b_m(q)}
     T_\vartheta(\Xi,\phi).
\tag{101e}
$$

事实上，第一列比率$I^{\rm end}_{0,m}/I^{\rm end}_{0,0}$抵消了针对最终测量因子$(I^{\rm end}_{0,m})^{-1}$的第一个输入索引。另一列的比率出现一次，并且与扭曲无关。[(101d)](#grh-eq-completion-class-average)中的每个紧凑均值的质量为一。

要扩展$T_\vartheta$，请在每个元组内的中间节点和最终对角线上保留紧凑均值，直到对元组求和。在这些节点的有限框架变化下，令$a_P$为紧单元的约简。点核上的有限作用将$S$的数据发送到$S(a^{-1})$的数据，并在边缘$e:P\to P'$处使用标量$\chi_e(\det a_{P'}/\det a_P)$。起始值固定在其水平上。在最后的对角线上，帧变化通过块扩展与线上的$1$配对，这固定了分支配对。因此，边缘标量的乘积被$\Lambda_m(F(S(a^{-1})))=\chi_{\mathcal E_m}(a)^{-1}\Lambda_m(F)$抵消。有理系变化在相邻核之间以及通过 Weyl 等方差配对时相互抵消。因此，对于固定类代表，组合被积函数在所有这些紧凑变量中都是恒定的。其概率平均值等于其在恒等式处的值。根据第[5](#grh-sec-hermitian-spaces)节中的迹论证，剩余的类别权重都是$1$，因为在标记的位置级别处于主同余层，并且等级最多为$2n_m$。这最多给出

$$
q_R^{4m+2m^2}
 \prod_{a=0}^{m}\#\operatorname{Cl}(K_{0,a}^{\rm end})
 \prod_{a=0}^{m-1}\#\operatorname{Cl}(K_{1,a}^{\rm end})
$$

项，仅由元组的单位根系数加权。

对于积分输入，缩放真空上的导数运算符在每一步乘以相同的固定整数后是积分的：

$$
\nu_0=(g^{b_1})^{2f(2n_m)^2}(d\,g^{b_1})^{b_1r^4}.
$$

事实上，在等级对$s,s'$处的指标的有限傅里叶展开需要花费$(g^{b_1})^{2fss'}$才能将其放入远离$\operatorname NQ$的标准积分真空模块中。在该模块中，$B$个盒子的整体喷气机估算成本为$(d\,g^{b_1})^B$。由于$s,s'\le2n_m$和$B\le b_1r^4$，显示的公共整数是这两个因子的倍数。模数除以$\operatorname NQ\,g^{b_1}N_1$生成的有理理想。在与$\operatorname NQ$素数的地方，翻转标量及其逆乘以$g^{b_1}N_1$后都是积分：其有限参数是模数生成器的共轭乘以原量$\alpha$的商，$N_1\alpha,\alpha^{-1}$是积分。因此乘以

$$
N_{\rm end}=\nu_0^{2m}\prod_v
                        (g^{b_1}N_1)^{m|L_v|}
$$

清除任一网格和分支配对中的每个术语。等级最多为$2n_m$，盒子的数量最多为$b_1r^4$，行列式指数以$\lceil20b\rceil$为界。积分真空导数估计和这些界限给出$\log N_{\rm end}\le x^{99}b^2$。对于$\vartheta=1$，每个导数算子和分支对最多有范数$\exp(x^{99}b^2)$。对于终端类计数，请使用最多$2n_m$级的[8](#grh-sec-short-comparison)部分的克和过格计数。在平凡的扭曲中，这些水平包含模数的有理主子群$g^{b_1}$。每次计数的对数是$O(f^2 n_m^2\log x+fn_m^2b_1\log g)$，从$b_1=O(b)$开始最多是$x^{99}b^2$。元组选择的数量是$|R_*|^{(2n_m)^2(4m+2m^2)}$。这些因子，以及长度为$m$的两个网格，在每次共轭后给出

$$
|\sigma T_1(\Xi,\phi)|
       \le\exp(x^{200}b^2)\sqrt{B_\Xi B_\phi},
$$

其中$B_\Xi,B_\phi$将原始两个代数输入的平方点范数限制在显示的嵌入$\sigma$处。

<a id="grh-heading-103"></a>

##### 点测试和互补行。

从[(101e)](#grh-eq-completion-end-real-period)开始，将[(101b)](#grh-eq-completion-pullback)与分母中$d_j$的连续乘积向后应用。得到的函数$b_0$定义在$U(Z_{0,0})_\infty$上并且满足

$$
P_0(g;\vartheta,\Xi,\phi)
   =b_0(g)T_\vartheta(\Xi,\phi)/d(\vartheta)
 \qquad (g\in U(Z_{0,0})_\infty).
$$

在零阶段恒等式的限制点$\omega$处进行评估，给出[(101)](#grh-eq-completion-period)和$\alpha=(\prod_{i=0}^m\kappa_i)b_0(\omega)$。每个$\kappa_i$都是指数的正比值。如果原始空间为零，则补全为空。否则在该空间中采取非零形式并在$r_0$下采用原像$\phi$。在$\vartheta=1$处，链是单射的，因此它的图像在某些确定的类上是非零的。该类别上的相反权重点形式可以通过下面的非简并外尔对偶性来选择非零配对。因此，[(101)](#grh-eq-completion-period)的左边对于这个测试来说是非零的，证明了$\alpha\ne0$。

在$K(\mathfrak b)$处的放大定值输入上使用一组跨度短积分点形式$\phi$。 Weyl 格转移界最多给出平方共轭点范数$\exp(x^{99}b^2)$，因为它使用最多$2n_m$个和最多$b_1r^4$个框的秩。在其主$K(\mathcal M Q)$水平上的较小确定群上采用相反权重点形式$\Xi$，并在类$h$处以值$v$支持。单位最高线的 Schur 正交使得$I_\vartheta\int\Xi\,\Theta_\vartheta^{\rm pr}(r_0\phi)$等于

$$
d_{\rm Weyl}^{-1}v^{\mathsf t}A_{\rm W}
                      \Theta_\vartheta^{\rm pr}(r_0\phi)(h).
$$

这里$A_{\rm W}$是相反权重的整数对偶矩阵。它是由互补次数给出的对偶等距组成的积分Weyl 格拉姆矩阵。有一个整数矩阵$C_{\rm W}$和$C_{\rm W}A_{\rm W}=a_{\rm W}1$，其中$a_{\rm W}$是钩整数，$\log a_{\rm W}\le x^{99}b^2$。这些点测试给出了乘以$a_{\rm W}$后的所有坐标测试。

设定$z=d(1)a_{\rm W}N_{\rm end} r_0\phi/ (\alpha d_{\rm Weyl})$。然后

$$
v^{\mathsf t}A_{\rm W}
  \bigl((d(\vartheta)/d(1))\Theta_\vartheta^{\rm pr}z\bigr)(h)
       =a_{\rm W}N_{\rm end}T_\vartheta(\Xi,\phi).
$$

固定系数素数$\ell\nmid\operatorname NQ$并使用$\ell$上面的$h$积分的代表。这样的代表是通过如[10](#grh-sec-denominators)节中的有理弱近似来获得的。通过有理且紧致的变换定律，该代表处的积分 Weyl 值给出了积分点形式。进行$A_{\rm W}$下行数为坐标测试$a_{\rm W}$倍的整数测试，然后取消$a_{\rm W}$。所得坐标是积分的，有限代表的传输给出了接收 Weyl 格的成员资格。该论证适用于$\ell$以上的每个系数嵌入。对于$\vartheta=1$，对偶等距让我们将相同平方共轭范数的测试向量作为其配对的值，配对等于该平方范数。因此，自$x_1\ge x^{10^6}$以来，阿基米德估计在每个类别中最多给出$\exp(x_1^2b^2)$的平方范数。重新缩放与$\phi$无关，因此这些向量在投影之前跨越整个主空间。

最后应用[8.2](#grh-sec-short-projection)节的积分投影$|\mathsf G|e_0$。标记的翻译在最终等级提升至$\mathop{\mathrm{diag}}(s,1)$，并提升至扭转支撑上的同一性，保留了接收的韦伊格及其原始特征。在平凡的扭曲中，此操作后的类和范数至多为$\exp(x_1^2b^2+x^{99})$：投影在任何共轭后的排列表示上都是收缩的，并且$\mathsf G$的阶数和原始最终类计数一起具有受$x^{99}$余量限制的对数。这些投影向量跨越$W$并满足[(103)](#grh-eq-completion-inputs)。

生成的投影形式的生成集具有以下三个属性，每个元素$z$具有相同的非零$d(\vartheta)$。

<a id="grh-eq-completion-inputs"></a>

$$
\begin{aligned}
 &(d(\vartheta)/d(1))\,\Theta_\vartheta z
       \in\mathcal L_{\vartheta,\phi}
        &&\text{若 }\ell\nmid\operatorname{N}Q(\vartheta),
            \quad \phi\colon \mathbf C\hookrightarrow\mathbf C_\ell,\\
 &\|\Theta_1 z\|_\sigma^2\le
      \exp(x_1^2b^2+x^{99})
        &&(\sigma\in\operatorname{Aut}(\mathbf C)),\\
 &\operatorname{ht}\bigl(|d(\vartheta_\iota)/d(1)|^{-2}\bigr)
       \le 4m^2t x^{999}.&&
 \end{aligned}
\tag{103}
$$

中间线使用类和范数。

<a id="grh-heading-104"></a>

### 11.17 原向量族的补全

从该集合到给定的$y$，邻接$s=D-n$形成$z$，产生$W$的基础$\mathbf v$。令$G_\vartheta$为该基的提升的格拉姆矩阵。然后$\det G_\vartheta/\det G_1=\mathfrak z(\vartheta)/\mathfrak z(1)$。在每$\sigma$处，将$s$个额外向量连接到$y$处，最多会增加$\mathcal V_\sigma$个它们的平方长度的乘积。接下来是远离前面向量的跨度的正交投影。应用$\sigma$后的$G_1$的行列式是$\sigma'$-共轭向量和$\sigma$-共轭向量之间的混合格拉姆行列式。因此柯西-施瓦茨在外力上给出

$$
|\sigma(\det G_1)|\le
 \sqrt{\mathcal V_{\sigma'}(\mathbf v)\mathcal V_\sigma(\mathbf v)}
 \le \exp\{V_{\mathrm{up}}+s(x_1^2b^2+x^{99})\}.
$$

在$\iota$处放置$\vartheta=\vartheta_\iota$和$d_\iota=d(\vartheta)/d(1)$。分别使用$\phi=\iota$、$\phi=\iota\circ c$处的索引条件，与$\mathbf C_\ell$的包含组成。通过对角矩阵$d_\iota I_s$在互补形式上扩展$y$的两个重组。如此获得的两个族在各自的嵌入中是完整的。在两次测试中均使用积分高于$\ell$的同一班级代表。它们的混合 Gram 条目通过有理积分 Weyl 配对和最终类稳定器的平凡性在$\iota$处积分。后者源自[5](#grh-sec-hermitian-spaces)节，因为$J_m$简化为标记位置处的同一性。

$y$上的每个重组在其嵌入处至少具有$e^{-e_\ell}$的大小决定因素。其余表格上的两个对角块贡献了因子$|\iota((d_\iota\overline{d_\iota})^s)|_\ell$。取混合配对的决定因素给出

$$
\left|\iota\left((d_\iota\overline{d_\iota})^s
                    \det G_\vartheta\right)\right|_\ell
 \le e^{2e_\ell}.
$$

因此$\det G_1$见证了体积平方比乘以$(d_\iota\overline{d_\iota})^s$的高度。用[(103)](#grh-eq-completion-inputs)删除该因子给出

$$
\operatorname{ht}\left(\frac{\mathfrak z(\vartheta_\iota)}
                              {\mathfrak z(1)}\right)
 \le V_{\mathrm{up}}+2\delta+s(x_1^2b^2+x^{99}+4m^2t x^{999})
 \le V_{\mathrm{up}}+2\delta+Db.
$$

最后一个不等式用$s\le4D/b^2$和$x_1^2b^2+x^{99}+4m^2t x^{999}\le b^3/4$来表示大$x$。特别是，对于单个 Gram 配对的两侧，索引边界已使用过一次。

这个比率的平方乘以[(100)](#grh-eq-chain-inverse-height)中的家庭就是$1$。因此它的高度是非负的，给出$D(H-2\mathcal B_{\mathrm{cov}}-b)\le V_{\mathrm{up}}+2\delta$。由$b\le \mathcal B_{\mathrm{cov}}$，得出[(10)](#grh-eq-long)，证明命题[3.3](#grh-prop-long)。

<a id="grh-page-derivatives"></a>

<a id="grh-app-coupled-derivatives"></a>

## A 耦合 θ 导数

在素数$p$惰性或分支$K$时，形式 theta 参数的约简对不同的复嵌入进行配对。附在指数$p^j$上的对由$\Phi$中的$-p^j$的类别确定。我们给出了取消 theta 函数乘积中这些配对的计算。

<a id="grh-sec-cm-theta"></a>

### A.1 归一化的复乘 θ 函数

设$\Lambda$是$\mathcal O_K$的同构，并选择$t_0$，其在$\tfrac12\Lambda/\Lambda$中的类别在$\mathcal O_K/2\mathcal O_K$的两个因子上均非零。标度$\Lambda$和$t_0$使得$\wp''(t_0)=2$。这是可能的，因为$\wp(t_0)$是 Weierstrass 三次方的简根。使用西格玛函数$\sigma$和$\pi z\overline w/\operatorname{area}(\Lambda)$的 Appell--Humbert 归一化，并令$\theta$为其平移，在$t_0$处为零，由$\theta(0)=1$归一化。写下$U_y$来翻译带有因子$\exp(-\pi(z\overline y+|y|^2/2)/\operatorname{area}(\Lambda))$的一阶函数。将$\xi=\wp(z+t_0)-\wp(t_0)$放入$\phi=(\xi'-a_1\xi)/2$，其中$a_1^2=12\wp(t_0)$。然后

<a id="grh-eq-cm-cubic"></a>

$$
\phi^2+a_1\xi\phi=\xi^3+\xi,\qquad
 \xi'=2\phi+a_1\xi,\qquad \phi'=1+3\xi^2-a_1\phi .
\tag{104}
$$

接下来将 Weierstrass 方程移动$\wp(t_0)$并使用$\wp''(t_0)=2$。特别是$\xi=z^2+O(z^4)$和$\phi=z+O(z^2)$。

<a id="grh-lem-cm-integral-algebra"></a>

**引理 A.1**. 在每个嵌入$\iota\colon \mathbf C\hookrightarrow\mathbf C_p$处，三次方[(104)](#grh-eq-cm-cubic)与单位判别式积分。代入$R=\mathcal O_{\mathbf C_p}$，将零处的泰勒级数视为经过$\iota$在$\mathbf C_p$上的级数。环$\mathcal A=R[[\phi]]$在$d/dz$下是稳定的。对于$\delta\in\mathcal O_K\setminus\{0\}$、$D=\delta\bar\delta$、$\delta y\in\Lambda$，

<a id="grh-eq-cm-translate-integrality"></a>

$$
(U_y\theta)(\bar\delta z)=\theta(z)^D V_y(z),
 \qquad V_y\in\mathcal A .
\tag{105}
$$

写$\theta=\exp(-L)$，有$L(0)=L'(0)=0$、$L''=L_2+\xi$、$\sqrt{-d}\,L_2\in R$。

*证明。* 复曲线具有代数积分$j$不变，因此具有良好的简化效果\[[36](#grh-bib-silvermanadvanced), Theorem II.6.1\]。在有限扩展上，可以很好地减少并定义自同态，这些自同态作用于平滑模型。标记的二扭转点具有非零减少。在奇数素数处，这是由二挠场的永恒性得出的。在$2$处，$\mathcal O_K/2\mathcal O_K$的两个幂等将有限平二扭转分成二级组。至少有一个是étale。两个连接因子在特殊纤维中各自具有非零切线空间，这与椭圆曲线的一维切线空间相反。标记点在 étale 因子中具有非零分量。将其移至Weierstrass积分方程中的$(0,0)$。然后$a_3=a_6=0$，此时的平滑度给出$a_4\in R^\times$。 Weierstrass 缩放$a_4$的四次根得到$a_4=1$，第二个坐标剪切$s$乘以第一个坐标会去除$a_2$，在缩放方程中得到$s^2+a_1s=a_2$。这些变化在扩展后是不可或缺的。具有相同标记点的两个这样的归一化方程没有坐标平移，并且通过与$a_4$的比较，它们的缩放满足$u^4=1$。由此可见，特定方程[(104)](#grh-eq-cm-cubic)具有整系数和单位判别式$a_1^4-64$。在原点$\xi$处，由$\xi$中的方程及其单位偏导数得到$\phi$中$R$的级数。[(104)](#grh-eq-cm-cubic)中的最后一个恒等式现在证明了分化下的稳定性。

对于积分估计集$h(z)=\max(|\sigma(z)|_p,|\theta(z)|_p)$，通过$\iota$求绝对值。这两个部分具有不相交的零集。西格玛加法公式给出$\sigma^2/\theta^2=\xi$和$\theta^2/\sigma^2=\wp(z)-\wp(t_0)$。$\sigma$的乘法公式得到$\sigma(2z)^2=\wp'(z)^2\sigma(z)^8$。使用平移后的三次方和$\wp(z)-\wp(t_0)=1/\xi$，然后使用第一个坐标的复制公式，给出

$$
\begin{aligned}
 \sigma(2z)^2&=\sigma^2\theta^2
         (4\theta^4+a_1^2\sigma^2\theta^2+4\sigma^4),\\
 \theta(2z)^2&=(\theta^4-\sigma^4)^2 .
 \end{aligned}
$$

右侧所有因素均处于$z$。这些八次齐次多项式在非零约简$(\sigma,\theta)/h$处没有公共零，其中除法意味着按绝对值元素重新缩放$h$。事实上，在第二个多项式消失的情况下，两个归一化坐标都是单位，并且剩余域中的$\xi=\pm1$。剩下的因子是$a_1^2\pm8$，最多一个单位。两者都是单位，因为它们的乘积是判别式。因此$h(2z)=h(z)^4$。由整条曲线上的[(104)](#grh-eq-cm-cubic)、$|\phi\theta^3|_p\le h^3$求出$\phi\theta^3$的一元方程。$u$度的部分由$\theta^{u-2i-3j}(\sigma^2)^i(\phi\theta^3)^j$、$j=0,1$和$2i+3j\le u$跨越，按$t_0$处的极序。每个这样的部分都以常数倍为界$h^u$。

对于度数$D=a\bar a$的自同态$a\ne0$，写

$$
R_{a,y}(z)=
   \frac{|\exp(-\pi(az\bar y+|y|^2/2)/
                     \operatorname{area}(\Lambda))|_p\,h(az+y)}
        {h(z)^D}.
$$

若$y$为挠率，则其上界有限。事实上，将分子中的每个平移部分提高到扭转阶数的两倍，使其成为度$D$丛的相应幂的部分。这是根据扭转平移的乘数定律和回拉的度数公式得出的。对于后者，$\lambda\in\Lambda$处的符号乘数是$\exp(\pi i E(\bar\omega\lambda,\lambda))$，其中$E$是格和$\omega=(1+\sqrt{-d})/2$的积分交替形式。厄米形式和$E$都是在$a$下乘以$D$。刚刚证明的部分边界适用。重复恒等式和平移指数给出

$$
R_{a,y}(z)^4=R_{a,y}(2z) R_{1,y}(2az+y).
$$

首先在$a=1$处取至上，然后在任意$a$处取至上，得到$R_{a,y}\le1$。

对于$a=\bar\delta$和$\delta y\in\Lambda$来说，翻译后的回调本身就是$D$度的一段。它的乘数与$D(y/\bar\delta)=\delta y$处字符的未翻译拉回的乘数不同，这在$\Lambda$上是微不足道的。因此，对于多项式$P,Q$，[(105)](#grh-eq-cm-translate-integrality)中的商是$P(\xi)+\phi Q(\xi)$。在积分值为$\xi$时，有$h=|\theta|_p$，因此在$\xi$以上的两点，商的绝对值最多为1。对于$4\xi^3+a_1^2\xi^2+4\xi$零点之外的每个残差$\xi$，它们的$\phi$坐标相差一个单位。这里排除的多项式在每个特征中都是非零的，因为$a_1$是$2$处的单位。在这些纤维上将两个评估值相减$Q$，然后$P$。剩余域是无穷大，所以每个多项式的高斯范数最多为1。这就证明了[(105)](#grh-eq-cm-translate-integrality)。

θ 加法恒等式为

$$
\theta(z+w)\theta(z-w)
  =\theta(z)^2\bigl(\theta(w)^2-\xi(z)\sigma(w)^2\bigr).
$$

取$w^2$的系数得出$L''=L_2+\xi$。对于$a\in\mathcal O_K$、[(105)](#grh-eq-cm-translate-integrality)和$y=0$证明$\exp(a\bar a L(z)-L(az))$是常数系数为1的$\mathcal A$-单位。其对数导数在$\mathcal A$中。$\omega$和$\bar\omega$的导数之差具有线性系数$\pm\sqrt{-d}\,L_2$，因为它们的范数与$\omega^2-\bar\omega^2=\sqrt{-d}$一致。$\mathcal A$的元素的线性系数从$\phi'(0)=1$开始是积分。这就证明了最后一个界限。 ◻

在分裂素数处使用的一个结果是以下普通积分射流计算。对于扭转$y_i$和$\delta y_i\in\Lambda$，考虑$U_{y_i}\theta$在线性形式$\sum_j c_{ij}z_j$和$c_{ij}/(\bar\delta d)\in R$处的乘积。它的所有零导数都是积分。事实上，由$\mathcal A,L'$和$\theta$生成的代数在$d\,d/dz$、$dL_2\in R$下是稳定的，并且其所有元素都有积分常数项。该断言源自[(105)](#grh-eq-cm-translate-integrality)和链式法则，在每个线性形式上使用该代数的副本除以$\bar\delta$。

<a id="grh-lem-cm-nonsplit-parameter"></a>

**引理 A.2**. 令$p\ge13$在$K$中不可分割。输入$q=p^e$，其中$e=2$表示惰性素数，$e=1$表示$p=d$，并写出$\nu=e/2$、$Q=q-1$。分别有$\varpi,\pi\in R$个估值$\nu/Q,\nu$个和$S,\psi\in XR[[X]]$个

<a id="grh-eq-cm-parameter-congruence"></a>

$$
S-S^q\equiv X,\qquad
 \psi\equiv u_0X^2+u_1S^{p+1}+u_2S^{p+q}\pmod{\pi}.
\tag{106}
$$

在惰性情况下$u_0=0$和$u_1\in R^\times$。对于每个正的$n$素数到$p$，有$1/(p-1)-\nu$的$N_p\in R^\times$和$\kappa$个估值，这样对于每个$ny\in\Lambda$，在$\varpi X$处的展开式为

<a id="grh-eq-cm-normal-form"></a>

$$
(U_y\theta)(\varpi X)
       =\exp(\kappa\psi(N_pX))V_y(N_pX),
       \qquad V_y\in R[[X]] .
\tag{107}
$$

*证明。* 好模型的自同态作用于其恒等式的完整局部环。在参数曲线上的坐标$\phi(z)$处，它们按$z\mapsto az$作用。该坐标在$z=0$处消失，对应[(104)](#grh-eq-cm-cubic)中的标记点；到此为止的平移识别出两个完整的本地环。同样的稳定性也适用于极限$a\in\mathcal O_{K,p}$。对于这些极限，指数$\exp((a\bar a)L(z)-L(az))$属于$\mathcal A$，因为每个系数在$a$和$a\bar a$中都是连续的。特别是对于$\zeta^Q=1$，该指数的范数是$\zeta^{p+1}$。在惰性情况下，这是无限制的规范。在分支情况中，$\zeta$位于$\mathbf Q_p$和$\zeta^{p+1}=\zeta^2$中。

取$T=Q^{-1}\sum_{\zeta^Q=1}\zeta^{-1}\phi(\zeta z)$。它生成$\mathcal A$，因为$\phi$中的线性项是$\phi$。它的逆元$Z$有形式

$$
Z(T)=T+\sum_{j\ge1} z_{1+jQ}T^{1+jQ},\qquad Z'\in R[[T]].
$$

幂通过$\mu_Q$-等方差发生，并且导数是积分，因为$dT/dz$是$\mathcal A$-单位。在惰性情况下设$\alpha=p$，在分支情况下设$\alpha=\sqrt{-d}$。它的还原是纯粹不可分割的程度同源性$q$。在分支情况下，其切线图为零，次数为$p$。在惰性情况下，étale$p$-扭转分量将在$p$阶循环群上产生$\mathbf F_{p^2}$的统一作用；因此$[p]$的还原没有可分离的部分。如果$F_\alpha(T)$是$T$坐标上的积分自同态，那么它在$T^q$处的系数就是一个单位。比较$Z(F_\alpha(T))=\alpha Z(T)$中的这个度数得出$v_p(z_q)=-\nu$。选择$\varpi^Q=-1/z_q=\pi$。对于$j\ge2$，有$v_p(1+jQ)\le(j-1)\nu$。对于$e=2$，这遵循$1+jQ<p^j$中的$j\ge3$，其中$j=2$是一个单位。对于$e=1$，事例$j=2,3$是单位，对于$j\ge4$是$1+jQ<p^{1+\lfloor(j-1)/2\rfloor}$。由积分导数得出，$\varpi^{-1}Z(\varpi X)$是积分且与$X-X^q$模$\pi$全等。它的逆元是$S$。

设置$\kappa_0=\varpi^{p+1}/p$，让$\mathcal P$仅保留度数$p+1\bmod Q$。我们声称$\psi=\kappa_0^{-1}(\mathcal P L)(\varpi X)$有[(106)](#grh-eq-cm-parameter-congruence)。要检查两个可能的非二次项，请输入$M=(L-L_2 z^2/2)\circ Z$。然后将$M'=A Z'$与$A(0)=0$、$A'=(\xi\circ Z)Z'$积分。对于$D_j=p+1+jQ$，$D_j-1$度的$M'$的系数中的一项使用$i=p+(j-h)Q>0$度的$A$的系数和$hQ$度的$Z'$的系数。对$[T^{D_j}]\kappa_0^{-1}M(\varpi T)$的贡献至少有估值

$$
1+j\nu-v_p(D_j)-v_p(i)+v_p([T^{hQ}]Z').
$$

这里最后一项是非负的，是$\nu$和$h=1$。对于$j=0$，界限是非负的。对于$j=1$、$v_p(D_j)=1$、$i$只有在$h=1$、$i=p$时才能被$p$整除。界限同样是非负的。对于$2\le j\le7$，$D_j$与$p$互质，$i=p$是唯一具有正值的可能性。对于$j\ge8$，两个索引最多为$(j+2)q$，对于$p\ge13$和$e=1,2$，两个索引最多为$1+j\nu-2\log_p((j+2)q)\ge\nu$。因此，所有带有$j\ge2$的项对$\pi$取模后消失。系列$M$至少从四度开始。仅当$e=1$、$v_p(\kappa_0^{-1}\varpi^2L_2/2)\ge0$时保留二次项。$Z$的等变使得投影与$Z$的代入可交换；重新缩放后代入$S$因此证明了[(106)](#grh-eq-cm-parameter-congruence)。

在惰性情况下，$T^{p+1}$系数给出

$$
u_1=\frac{[z^{p-1}]\xi}{p+1}.
$$

看它是一个单位，对于$f\in\mathcal A$来说，$[z^{p-1}]f'$的减少量为零。确实度数最多$p$、$Z=T$、$f\circ Z$有整系数，所以导数引入了一个因子$p$。对于$a\ge0$，三次方给出，

$$
(\xi^a\xi')'=(4a+6)\xi^{a+2}
                +(a+1)a_1^2\xi^{a+1}+(4a+2)\xi^a .
$$

这里微分的所有功能都在$\mathcal A$中。如果剩余域中的$[z^{p-1}]\xi$为零，那么用$0\le a\le(p-5)/2$归纳就会得到$\xi^{(p-1)/2}$的相同结果，其系数为1。这证明了关于$u_1$的断言。

最后放$n_0=nQ$，取$N_p=n_0^{-1}$、$\kappa=-n_0^2\kappa_0$。产品

$$
\prod_{\zeta^Q=1}
     \exp\bigl(\zeta^{-(p+1)}L(\zeta z)-L(z)\bigr)
       =\exp\bigl(Q(\mathcal P L-L)(z)\bigr)
$$

是一个$\mathcal A$-单位。对于每个因素，使用自同态的积分指数$\zeta^{-1}$，在$\zeta z$处进行评估。应用[(105)](#grh-eq-cm-translate-integrality)至$\delta=n_0$，并将乘积提升至$n_0^2/Q$，将$\theta(z)^{n_0^2}$替换为$\mathcal A$元素的$\exp(-n_0^2(\mathcal P L)(z))$倍。自$T(\varpi X)=\varpi S(X)$起，$\mathcal A$的元素成为$z=\varpi X$处的整数级数。这给出了[(107)](#grh-eq-cm-normal-form)，所有翻译都有相同的$N_p,\kappa$。$\kappa_0$的估值为$(p+1)\nu/(q-1)-1=1/(p-1)-\nu$。 ◻

<a id="grh-heading-107"></a>

### A.2 各位的耦合

写出$R=\mathcal O_{\mathbf C_p}$，让$\iota\colon \mathbf C\hookrightarrow\mathbf C_p$，归一化$v_p(p)=1$。我们使用

$$
(e,\nu)=
 \begin{cases}
 (2,1),&p\ \text{在下列域中惰性 }K,\\
 (1,\tfrac12),&p=d.
 \end{cases}
$$

选择估价$\nu$的$\pi\in R$。令$u_a\in E$为有限多个向量，其中$N_1u_a\in\mathcal O_E$且

$$
\sum_a v(u_a)\overline{v'(u_a)}=M\,\mathbf 1_{v=v'},
 \qquad M\in\mathbf Z_{>0},\quad p\nmid M .
$$

对于$\beta\in R$，输入$z_{v,a}=\beta\iota(\overline{v(u_a)})$。这些位于$p\nmid N_1$以来的$R$中。

<a id="grh-lem-coupling"></a>

**引理 A.3**. 在$R/(\pi)$中，对于惰性情况下的奇数$j$和分支情况下的$j\ge0$，有

<a id="grh-eq-frame-coupling"></a>

$$
\sum_a z_{v,a}^{p^j}z_{v',a}
   =\beta^{p^j+1}M\,\mathbf 1_{v'=[-p^j]v}.
\tag{108}
$$

假设$S,\psi\in R[[X]]$为零并满足

$$
S-S^{p^e}\equiv X,\qquad
 \psi\equiv u_0X^2+u_1S^{p+1}+u_2S^{p+p^e}\pmod{\pi},
$$

其中$u_0=0$和$u_1\in R^\times$在惰性情况下。对于有限多个索引$c$，写出$L_{a,c}(X)=\sum_v z_{v,a}X_{v,c}$和$\Psi(X)=\sum_{a,c}\psi(L_{a,c}(X))$。设$Z_{v,c}$是$R$的幂级数，常数项为零，$B\ge1$。假设关系

<a id="grh-eq-null-couplings"></a>

$$
\sum_{v,c}Z_{v,c}^{p^j}Z_{[-p^j]v,c}=0
\tag{109}
$$

对于用$p^j\le B$指定的指数，保留模$\pi$和次数$>B$项。如果$v_p(\kappa)=1/(p-1)-\nu$，那么$\exp(\kappa\Psi(Z))$是经过$B$次的积分。对于惰性$p$和单位$\beta$，以$R$的最大理想为模的$\partial_{X_{v',c}}\Psi$的约简在$j$奇数和$v'=[-p^j]v$的$X_{v,c}^{p^j}$处具有非零系数。

*证明。* 在$\overline{v(u_a)}$上，应用弗罗贝尼乌斯$j$乘以$\pi$的模数来应用嵌入$[-p^j]v$至$u_a$。在分圆生成器上，这是类$s=v$的恒等式$(\zeta^{-s})^{p^j} =\zeta^{-sp^j}$。在$\mathcal O_K$上，当$p$惰性时，弗罗贝尼乌斯与$p$模共轭，因此其奇次幂抵消了共轭。当$p=d$时，共轭在$\mathcal O_K$上模$\pi$已经是平凡的，其像是素域。这两个恒等式延伸到$\mathcal O_K[\zeta]$和分母$N_1$，它们都是单位。帧配对给出[(108)](#grh-eq-frame-coupling)。

在特征$p$的截断环中，正序级数是幂零的。有了$L=L_{a,c}(Z)$，通过迭代$S(L)-S(L)^{p^e}=L$就可以得到$S(L)=\sum_{i\ge0}L^{p^{ei}}$。该和在截断环中是有限的。按[(108)](#grh-eq-frame-coupling)和[(109)](#grh-eq-null-couplings)、$\sum_{a,c}L_{a,c}(Z)^{p^j+1}=0$对应每个指定的$j$；对于较大的$j$，该术语有度数$>B$。在$\sum_{a,c}S(L_{a,c}(Z))^{p+1}$中，每一项具有弗罗贝尼乌斯次指数$b,b'$的项都是$\sum_{a,c} L_{a,c}(Z)^{p^{|b-b'|}+1}$的弗罗贝尼乌斯次方。这里如果$e=2$是奇数，那么$b-b'$是奇数，因为两个指数来自$ei+1$和$ei'$。在幂$p+p^e$的表达式中，两个指数是$ei+1$和$ei'+e$，具有相同的奇偶性。两笔钱都消失了。当$e=1$时，具有幂$2$的表达式根据$j=0$关系消失；当$e=2$时，其系数$u_0$为零。因此$\Psi(Z)$到$B$阶的系数属于$\pi R$。在度数最多$B$的情况下，第$n$个指数项的估值至少为$n/(p-1)-v_p(n!)\ge0$，因为$\kappa\pi$有估值$1/(p-1)$。只有有限多个项对每个度有贡献。

在惰性情况下，还原到剩余域后的分化会杀死$u_2 S^{p+p^2}$，并且从$S-S^{p^2}=X$得出$S'=1$。因此导数为

$$
u_1\sum_a z_{v',a}S(L_{a,c}(X))^p
   =u_1\sum_{\substack{j\ge1,\ j\ {\rm odd}\\v\in\Phi}}
       \left(\sum_a z_{v',a}z_{v,a}^{p^j}\right)X_{v,c}^{p^j}.
$$

这里的单项式是不同的。$v'=[-p^j]v$的系数是[(108)](#grh-eq-frame-coupling)的单位，因为$\beta,u_1,M$是单位。所有其他系数均为零。 ◻

应用引理[A.2](#grh-lem-cm-nonsplit-parameter)和普通素数到$p$的扭转顺序，并吸收$\beta$中的$N_p$。代入线性形式后，平移的 theta 函数的乘积具有指数部分$\exp(\kappa\Psi)$和积分幂级数因子。因此，它是定标变量中引理[A.3](#grh-lem-coupling)的替换的积分。

<a id="grh-heading-108"></a>

### A.3 舒尔导数的整除性

固定 Frobenius 指数列表$J$，如引理[A.3](#grh-lem-coupling)中所示。在$v\in\Phi$处，令$\kappa_{v,h}$为杨氏图中高度为$h<n'$的列数，并令$B=\sum_{v,h} h\kappa_{v,h}$为其框的总数，在$v$上求和。对于一组地点$V_0$定义

$$
t_v=\mathbf 1_{v\notin V_0}\kappa_{v,1},\qquad
 r_v=\sum_{h\ge2}\kappa_{v,h},\qquad
 B_v=\sum_{h\ge2}h\kappa_{v,h}.
$$

集合$V_0$标记高度为一的列，其整除性将由指定行上的标量提供。取消所有其他配对的成本为

<a id="grh-eq-coupling-cost"></a>

$$
C=\sum_{\substack{j\in J,\ v\in\Phi\\v'=[-p^j]v}}
 \left\{\min\left(\frac{t_v}{p^j},r_{v'}+t_{v'}\right)
       +\frac{r_v}{p^j}
       +\min\left(\frac{B_v}{p^j},B_{v'}\right)\right\}.
\tag{110}
$$

为了看到这一点，让$Y_{v,a,i}\in R$是任意的，$a$是行索引，$0\le i<n'$。在每个$v,h$处，我们可以用$R$上的单个$h\times h$矩阵$M_{v,h}$的乘积来替换坐标$(Y_{v,a,i})_{i<h}$的长度$h$列。该产品的坐标写$m_a$，$v',h'$处的坐标写$m'_a$。我们施加$\sum_a m_a^{p^j}m'_a=0\bmod\pi$，除非$h=1$以及$v\in V_0$或$h'=1,\ v'\in V_0$。

矩阵允许行上的$R$-线性函数可以以行列式成本$v_p(c)$整除$c\in R\setminus\{0\}$。事实上，在任何先前施加的条件之后，所选行上的值的向量具有$R$中的条目。单模行运算通过选择估值最小的非零条目并消除其他条目，将其所有值集中在一个条目中。将该行乘以$c$。如果向量为零，则限制是空的。结果行仍然是先前行的$R$-线性组合。

对于一对$v,v'$和指数$j$，写下$P=p^j$并选择$\pi_j^P=\pi$。有三个限制。

1.  对于$v$和$v\notin V_0$处的高度一，我们可以将源坐标乘以$\pi_j$。或者，除了$V_0$中的高度一之外，在$v'$处的每个高度，要求系数$Y_{v,a,0}^P$的线性函数在变换后的坐标上取$\pi R$中的值。计算所有列的决定因素后，成本分别为$\nu t_v/P$和$\nu(r_{v'}+t_{v'})$。选择较小的。

2.  对于$v$处的高度至少为 2 且与$v'$处的高度 1 配对，请使用其系数为$Y_{v',a,0}$的$P$次根的泛函。在$v$处的每个高度$h\ge2$处强制被$\pi_j$整除。它的$P$次方模$\pi$给出了与$v'$处原始坐标的所需配对。$v'$处高度一坐标的任何变化都是标量，因此这也会终止与变化的坐标的配对。成本最多$\nu r_v/P$。

3.  对于两个位置至少为 2 的高度，将较便宜一侧的每个坐标乘以源上的$\pi_j$或目标上的$\pi$。费用为$\nu\min(B_v/P,B_{v'})$。

这些计算在$R/(\pi)$中使用弗罗贝尼乌斯，它具有特征$p$。每个约束在进一步的整行操作中仍然存在。因此，可以将它们强加于所有对

<a id="grh-eq-tilt-determinant"></a>

$$
\sum_{v,h}\kappa_{v,h}\,v_p(\det M_{v,h})\le\nu C .
\tag{111}
$$

现在让$\Theta$是矩阵变量$z_{v,b,a}$的级数，还有$1\le b\le n'$和$1\le a\le n$。假设$\Theta(\varpi_p Z)$是满足[(109)](#grh-eq-null-couplings)对$j\in J$的替换，通过$B$次积分，其中$v_p(\varpi_p)=\rho_p$。这是引理[A.3](#grh-lem-coupling)对于重新调整的 theta 乘积的结论。在目标处选择未成年人$F_T$的产品，由画面$T$索引。每列高度$h$使用其列出的$h$行和前$h$个辅助列。为每个目标行$b$和高度$h$分配一个非负整数$g_{v,h,b}$。要求每对豁免高度的一端带正电荷，在$v,v'$处具有相同的行索引$b$。令$m_T$为$T$箱的费用之和。

对于$B\ge1$，该目标行中 Schur 矩阵的条目的导数至少具有估值

<a id="grh-eq-schur-derivative-val"></a>

$$
\left(\frac{1}{p-1}-\rho_p\right)B
    -\nu C - f(n')^3(1+\lfloor\log_p B\rfloor)-m_T .
\tag{112}
$$

这里的图表在源中最多具有$n$的高度，其中高度$n$作为决定因素。

计算时，固定$Y$并使用变量$X_{v,b,h,i}$作为$i<h<n'$。套装

$$
Z_{v,b,a}
   =\sum_{h,\,i<h}X_{v,b,h,i}\,
        p^{g_{v,h,b}}(M_{v,h}Y_{v,a,\bullet})_i .
$$

$Z_{v,b,a}^{p^j} Z_{v',b,a}$除以$v,b,a$的和为零模$\pi$。每个系数要么是取消的配对，要么可以被电荷条件整除$p$。因此，替换级数$\Theta(\varpi_p Z)$是所需程度的积分。在$X$上取$T$中的次数的乘积，其中第$h$个变量族用于高度$h$的列，并应用其微分算子。对于次数为$B$的单项式，射流将其级数系数乘以$\prod_u d_u!$，其中$\sum_u d_u=B$。变量个数最多为$f(n')^3$个，$v_p(d_u!)$个数位求和公式给出

$$
\sum_u v_p(d_u!)\ge
 \frac{B}{p-1}-f(n')^3(1+\lfloor\log_p B\rfloor).
$$

行列式的展开使用整系数，因此相同的下界适用于次数乘积的微分算子。

根据链式法则，该射流是$F_T(zY)$对$\Theta$次的射流

$$
\varpi_p^B p^{m_T}
       \prod_{v,h}(\det M_{v,h})^{\kappa_{v,h}} .
$$

事实上，对于每一列，其第一个$h$坐标之间的变化是$M_{v,h}$，并且每个选定的行贡献一个$p^{g_{v,h,b}}$。即使多个列使用相同的辅助变量，该恒等式也成立，因为常系数微分运算符是可交换的。除以显示的因子和[(111)](#grh-eq-tilt-determinant)，证明每个积分$Y$的$F_T(zY)$射流的界限。

如果$R$中的所有评估都满足，则$Y$中多项式的系数满足相同的评估界限。否则，除以最小估值系数，非零归约在无穷大剩余域上的某个点上是非零的。在$Y$中标准表格多项式中$F_T(zY)$的展开中，系数是$z$中Schur矩阵的指示项。从单项式系数传递到它们不需要任何估价。对于取每个小数对角线的项阶，标准表格产品具有系数一的明显领先单项式。它们的行条目沿着表的每一行微弱地增加，因此前导单项式的每个辅助列中的重数恢复该行。连续减去前导项即可得出各个 Schur 导数的系数。

<a id="grh-page-theta-products"></a>

<a id="grh-sec-theta-period"></a>

### A.4 标准 θ 函数的周期

将[A.1](#grh-sec-cm-theta)节的归一化格写为$\Lambda=\Omega_0\mathcal O_K$。对于固定$K$的自同构$\sigma$，让$\Lambda^\sigma$表示共轭三次方的格，具有共轭不变量微分和标记的二阶扭转。其$\mathcal O_K$-作用是共轭作用。每个自同态$a\in\mathcal O_K$的微分仍然是$a$，所以这个格是分数$\mathcal O_K$-理想的同伦。

有一个标量$u$，它是每个有限嵌入的一个单位并且满足

<a id="grh-eq-cm-period"></a>

$$
|\sigma u|^2\operatorname{area}(\Lambda^\sigma)
   =\frac{2\pi^2}{\sqrt d}
        \exp\!\left(\gamma-\frac{L'(1,\chi_d)}{L(1,\chi_d)}\right).
\tag{113}
$$

$K$的类群顺序为奇数。等于其共轭的类具有共轭不变代表，通过希尔伯特定理 90 应用于将理想与其共轭相关的标量。每一个这样的理想都是主要的。分裂因子以共轭对出现，惰性因子是有理数，唯一的分支素数是$(\sqrt{-d})$。因此，代表类别的理想$I_c$的方格$I_c^2$代表所有类别，而$\prod_c I_c^2=(a_0)$是主要的。将$\Lambda_c=u_c I_c^2\Lambda$代入相同的归一化三次形式，并用$\Delta_c$表示其判别式。$u_c I_c^2$和$u_c^{-1}I_c^{-2}$都由这两条曲线在各自方向上的同源差异组成。这种微分是引理[A.1](#grh-lem-cm-integral-algebra)的良好模型的组成部分。由在每个有限位嵌入处可知$v_p(u_c)$是$I_c^2$的值的负数。因此$a_0\prod_c u_c$和每个$\Delta_c$都是每个有限嵌入的单位。

令$h_K$为理想类别的数量。选择$u$通过

$$
u^{12h_K}=(a_0\textstyle\prod_c u_c)^{12}\prod_c\Delta_c.
$$

将两个方向的同基因共轭得到$\Lambda_c^\sigma=\sigma(u_c)I_c^2\Lambda^\sigma$。写出$A_c=\operatorname{area}(\Lambda_c^\sigma)$，这些面积的乘法给出

$$
(|\sigma u|^2\operatorname{area}(\Lambda^\sigma))^{6h_K}
  = \prod_c A_c^6|\sigma\Delta_c|.
$$

为了评估乘积，对格 zeta 函数求和$\sum_{z\in\Lambda_c^\sigma\setminus\{0\}}(A_c/|z|^2)^s$。将理想的非零元素与其逆类中的积分理想进行匹配，其和为$2(\sqrt d/2)^s\zeta(s)L(s,\chi_d)$。因子$2$计算$K$的单位。对于面积$A_c$的格，$s=1$处的留数是$\pi$，常数项是$\pi(2\gamma-\log(A_c/\pi^2)-\tfrac16\log|\sigma\Delta_c|)$。这是克罗内克极限公式\[[9](#grh-bib-chamizolimit), Proposition 1\]，具有二次形式$|z|^2/A_c$和判别式$4$。等留余数得到$\sqrt d L(1,\chi_d)=\pi h_K$。将常数项等同得出[(113)](#grh-eq-cm-period)。

使用[5](#grh-sec-hermitian-spaces)节的字符，在有限的伊代尔上写$\chi_f(z)=\upsilon(z)|z|_{\mathbb A_f}^{-1/2}$。有限伊代尔$z$的$h$次幂具有对某些$h\ge1$的主伊代尔$a$的估值。由于$\upsilon$在有限位上是无分支的，并且在伊代尔上是微不足道的，

$$
\chi_f(z)^h=\prod_{v\in\Phi}v(\bar a).
$$

因此，$|\sigma(\chi_f(z))|^2=|z|_{\mathbb A_f}^{-1}$对于$\sigma$固定$K$，其$p$-adic尺寸是$z$在嵌入$\iota\circ\bar v$处的组件尺寸的乘积。令$s_0$为主$\chi_f(\alpha)^{-1}$的$f$次根。设置$s_1=s_0/u$并放置

$$
A_*=(2\pi/\sqrt d)^{1/2},\qquad
 c_{\rm jet}=s_1 A_*/\Omega_0 .
$$

$\alpha\bar\alpha$的分量产生逆相对异，故$|\sigma(s_0)|^2=\operatorname{rd}_E/\sqrt d$。$s_1$的$p$-adic大小与$\alpha$在任何$\iota\circ\bar v$处的大小相反。$\alpha$的这些大小与$v$无关，因为$\alpha$是$1$或者在诱导$K$位上方的整个一半上具有不同的逆分圆估值。

<a id="grh-sec-standard-theta-products"></a>

### A.5 乘积、真空向量与有限位导数

让$I=E\cap\alpha\widehat{\mathcal O}_E$。$I$上的绝对迹线配对，具有交替因子$1/\sqrt{-d}$，是完美的，因为$I\bar I=\mathfrak D_{E/K}^{-1}$。我们使用有限族$w_a\in I$满足

$$
\sum_a v(w_a)\overline{v'(w_a)}=M^2\mathbf 1_{v=v'} .
$$

这样的族在任何给定的素数处都存在$p\nmid M$。若$p\nmid N_1$，取$\zeta$的幂，每次重复$N_1$次，得$M=N_1$。对于其他素数，以下修改删除了平方框架大小中的因子$p$。

放入$L_0=N_1$、$n_0=(d+1)/4$，将$0\le z<L_0$与$n_0z^2+z+1=0\bmod L_0$一起取出。事实上，$z\mapsto n_0z^2+z$是模$L_0$的排列，因为$n_0$可以被每个素数整除$L_0$。设$t_0'=1-C_0+n_0z$，则$t_0'\bar t_0'=n_0(1+z+n_0z^2)$。对于$\ell^e\Vert L_0$，写下$m_\ell=L_0/\ell^e$、$r_\ell=L_0/\ell$、$\eta_\ell=\zeta^{r_\ell}$和$\tau_\ell=t_0'/\ell^e$。使用向量

$$
\zeta^j
   \bigl(\mathbf 1_{k=0}\eta_\ell^i+
           \tau_\ell(\eta_\ell^i-\eta_\ell^k)\bigr),
 \quad 0\le j<r_\ell,\quad 0\le k,i<\ell .
$$

他们属于$I$。在$\ell$上的素数处，其中$C_0$是一个单位，$v_\ell(t_0')\ge e$由$t_0'$的显示范数决定。在$K$的另一个素数上，将$(\eta_\ell^i-\eta_\ell^k)/\ell^e$乘以相对差使其成为积分。这里使用的估值是$v_\ell(\eta_\ell-1)=1/(\ell-1)$和$v_\ell(\Phi'_{L_0}(\zeta))=e-1/(\ell-1)$。后者通过在完全分枝扩展中求第$\ell^e$个根的导数，在未分枝扩展中将质数到第$\ell$个根求导。

对于两个嵌入，$i,k$上的总和消失，除非它们的$\eta_\ell$的图像重合。在后一种情况下，通过对$\eta_\ell$的幂求和，总和为$\ell(1+\tau_\ell+\bar\tau_\ell+2\ell\tau_\ell\bar\tau_\ell)$。除非嵌入一致，否则$j$上的总和现在消失。对角线上每个嵌入的贡献是正整数

$$
C_\ell=L_0+m_\ell\bigl(1+2n_0(z+\ell m_\ell D_0)\bigr),
 \qquad D_0=(1+z+n_0z^2)/L_0 .
$$

对于$p\mid L_0$，只取这个家族作为$\ell=p$。自$C_p\equiv m_p\bmod p$以来，它的对角权重$C_p$与$p$互质。重复$C_p$次，得到$M^2$与$M=C_p$的平方权重。

对于等级$h'$的标准正空间，用实坐标$z_{vc}$、$v\in\Phi$、$1\le c\le h'$，用厄米形式$\sum|z_{vc}|^2$。对于实高斯振子中的有限向量$F$，令$\Theta_F(z)$为其在实向量$z$处的 theta 值除以$e^{-\|z\|^2/2}$。这完全由高斯再现积分完成。该图是由阿代尔的平移定律和有理有限坐标密度单射的。对于$\gamma\in E^{h'}$，设$x_\gamma=\alpha^{-1}\gamma$在有限坐标中。翻译$\rho_f(x_\gamma)$对应于该图下的归一化 theta 偏移$-A_* (v(\gamma_c))_{vc}$。事实上，有理点的两部分的实数和有限海森堡平移抵消了 theta 评估。有限格使用半字符$\psi_0(C_0 x^*x/2)$进行自对偶加性配对$\psi_0$；在实坐标中，乘积公式在相同的位移处用规范乘数来识别其倒数。等效地，格特征是$\pi i E(\overline{C_0}\lambda,\lambda)$与$E$的指数的积分交替形式。接下来使用$C_0+\overline{C_0}=1$将$\lambda$与$\overline{C_0}\lambda$配对。平移中的标量相位因子是单位根。

对于尺寸参数$M$系列的放

$$
S(z)=\prod_{a,c}
   \theta\!\left(\frac{\Omega_0}{M A_*}
                     \sum_v\overline{v(w_a)}z_{vc}\right).
$$

其厄米乘数乘以给定实数厄米形式的帧恒等式。对于$\gamma\in I^{h'}$，自$\operatorname{Tr}_{E/K}(\gamma_c\bar w_a) \in\mathcal O_K$以来，每个 theta 参数中的$MA_*(v(\gamma_c))_{vc}$移位位于$\Lambda$中。符号乘数也正确地相乘，因为回调与$\overline{C_0}$交换。因此$S$属于有限格能级$M$的theta函数空间，在该能级上具有标准真空的乘数。实格是原格的$M$倍，其对偶是原格的$M^{-1}$倍。格对偶的商的阶数为$M^{4fh'}$。有限theta群通过两个对偶最大各向同性子群的平移和乘法表示不可约地作用于这些theta函数\[[29](#grh-bib-mumfordtheta), Section 1, Theorems 1 and 2\]。特别是标准真空的平移跨越空间，因此$S=\Theta_F$对于有限振动矢量$F$。它的零值是一。对于任何理性翻译，翻译函数与因子$U_{y_{ac}}\theta$和$y_{ac}=-\Omega_0\operatorname{Tr}_{E/K}(\gamma_c\bar w_a)/M$是相同的乘积。

将$\Theta_F(cz)$的泰勒级数写成$T_c(F)$。如果对于有限平移$x$和$\delta\in\mathcal O_K\setminus\{0\}$，$\delta x$是$p$之上的积分，则$F$的$x$平移的泰勒级数可以在$x=x_\gamma$处通过密度和局部常数进行评估。可以用$\delta\gamma\in I$局部高于$p$来进行近似。因此，对应的扭点被$n\delta$和$p\nmid n$对$\Lambda$取模：清除其他分母，并将因子$M$包含在$n$中。进一步有限 theta 群指数的平移项（分母除以$M$）具有相同的性质。在尺度$c\,c_{\rm jet}$时，该产品的线性系数为$c s_1\overline{v(w_a)}/M$。

为了完整性，从$F$到真空的通道使用有限正交恒等式。让$A$遍历$M^{4fh'}$双格翻译类，并写入$D=M^{2fh'}$。对于这个有限空间上的任何线性泛函$\lambda$，

$$
D\sum_{a\in A}\lambda(\rho_f(a)\phi^0)\rho_f(-a)F
     = |A|\lambda(F)\phi^0 .
$$

通过翻译对共轭上的一级运算符$u\mapsto\lambda(u)F$进行平均。平移索引会抵消相反的相位，因此共轭之和是不可约性标量。其踪迹为$|A|\lambda(F)$。对$\phi^0$进行评估给出了显示的身份。首先选择排名第一的$\zeta$次方框架。有一个翻译$\phi^0$与$F$具有非零内积，因为它们翻译跨度。以其矩阵系数为$\lambda$；系数$\lambda(\rho_f(a)\phi^0)$为零或单位根。那么$\kappa_0=|A|\lambda(F)/D$是非零的，而$\kappa_0\phi^0$在每次嵌入的有限向量上都有积分 theta 值。要查看完整性，请评估这些向量的右侧和左侧。每个这样的$F$值都是$(U_y\theta)(0)$在扭转$y$处的乘积，由有理平移公式和局部常数决定。它的完整性遵循引理[A.1](#grh-lem-cm-integral-algebra)中的估计$R_{1,y}\le1$。在等级$h'$中，通过获取产品来使用$\kappa_0^{h'}\phi^0$。现在，对于任何质数$p$，使用具有$p\nmid M$的框架，具有相同的正交性恒等式，与$\lambda(F)=\Theta_F(0)=1$。作为$F$的平移副本的缩放真空的结果表达式在$p$处具有整系数。

这证明了[8.4](#grh-sec-short-integral-columns)节中平移的真空射流的两个结果。首先，在尺度$\bar\delta d\,c_{\rm jet}$处，具有整系数的所示平移尺度真空的每个有限线性组合的射流都是积分的。每个产品均采用普通积分射流计算，因为$s_1\overline{v(w_a)}$是积分，$M,n$是单位。第二个是非分裂素数，位移积分高于$p$，按$c\,c_{\rm jet}$缩放，得到$p$-adic单位$c$。每个乘积的公共剩余线性系数如引理[A.3](#grh-lem-coupling)，带有单位乘数$\beta=c s_1N_p/M$。这里$p\nmid N_1$和扭转湮灭子与$p$互质。因此，该引理中条件替换的确切假设适用于这些实际的喷流。

<a id="grh-sec-arch-theta-conjugates"></a>

### A.6 θ 导数的共轭

我们首先跟踪 CM theta 函数的扭转平移。[(104)](#grh-eq-cm-cubic)中的形式坐标$\xi,\phi$通过它们的微分方程与共轭标记点处的坐标进行系数共轭。函数$\theta(az)/\theta(z)^{a\bar a}$、$a\in\mathcal O_K\setminus\{0\}$是椭圆曲线上的有理函数。它的除数由同源$[a]$和$t_0$规定，零时的值为1。这两个条件确定了其在$\Lambda^\sigma$上的共轭。如果$\sigma\theta$与$\Lambda^\sigma$上的 theta 级数之比在$h$次有第一个非常数项，则对于每个$a\in\mathcal O_K$，该恒等式将为$a^h=a\bar a$给出。值$a=2$强制$h=2$和$a=C_0$排除该程度。因此两个 θ 级数一致。

对于$K$的有限子集，取$n$清除其分母，选择代表扭点$\Omega_0/(2n^2)$的图像的$v_\sigma\in\Lambda^\sigma$作为$v_\sigma/(2n^2)$。对于平移子集中的$y=x\Omega_0$和$y'=xv_\sigma$，椭圆函数$(U_y\theta)(nz)/\theta(nz)$有除数$[n]^*([t_0-y]-[t_0])$。它的共轭与$y'$对应的商有相同的约数。通过评估$-y/(2n)$及其共轭扭转点，常数一致。使用$\theta$的均匀性和平移指数，两个值都是一。如果是$y/2=t_0\bmod\Lambda$，则两个翻译后的零值按符号字符是$-1$，因此商仍然一致。由此可见，翻译后的 θ 级数完全共轭。由于类群的阶数为奇数，因此分数理想$J$写为$\Lambda^\sigma=\Omega_\sigma J^2/\operatorname{N}J$，则其面积为$|\Omega_\sigma|^2\sqrt d/2$。变化的有限子集的标量$v_\sigma/\Omega_\sigma$位于固定的分数理想中。通过包含对有限子集进行排序，并在其紧凑的阿代尔的闭包中采用收敛子网，限制为$b_\sigma$。从某个点开始，每个固定的有限子集都包含在子网的索引中。

在$\Lambda$上使用$\zeta$框$M=N_1$的电源。在$\Lambda^\sigma$上，用$\Omega_\sigma$代替$\Omega_0$的相同乘积与有限向量$F^\sigma$相关联。事实上，将$M$和格元素$\Omega_\sigma$乘以一个整数，将后者放入$\Lambda^\sigma$并应用相同的theta群构造。对于每个有限平移，$\sigma$下的$F$的平移级数是$F^\sigma$平移后的级数乘以$b_\sigma$。对于有理位移，这是根据产品中有限迹值集的等式得出的，取$F^\sigma$的局部常数平移中的簇点。然后密度给出了所有班次的标识。变量通过$\sigma$对$\Phi$的作用进行排列，与$T_{c_{\rm jet}}(F)$共轭的级数中$F^\sigma$上的尺度为

$$
t_\sigma=\sigma(s_1)A_*/\Omega_\sigma,\qquad
 |t_\sigma|^2=1/\Omega .
$$

最后一个身份是[(113)](#grh-eq-cm-period)和$|\sigma(s_0)|^2=\operatorname{rd}_E/\sqrt d$。

有限海森堡将非零有限向量平移到有限振荡器上。因此，平移上的恒等式定义了一个$\sigma$-半线性映射$L_\sigma$，其中$T_{t_\sigma}(L_\sigma F)$等于$T_{c_{\rm jet}}(F)$的置换共轭。泰勒级数的单射性确保了翻译之间的关系得到尊重。采用翻译的交换子表明，中心加性特征是通过其参数乘以$b_\sigma\bar b_\sigma$而共轭的。从它的指挥者可以看出，这个规范在任何地方都是一个单位。利用局部单位范数的满射性，将$b_\sigma=zu$与$z\bar z=1$、$u\in\widehat{\mathcal O}_E^\times$一起写出。则$L_\sigma\phi^0=c_\sigma\omega(z)\phi^0$为标量$c_\sigma$，由一维真空线为积分海森堡格。

如果$\Delta(g_f)$是等距$g_f$的有限韦伊乘子，则交织关系为

$$
L_\sigma\omega(g_f)=
    \frac{\sigma(\Delta(g_f))}{\Delta(g_f)}\omega(g_f)L_\sigma .
$$

标量之前的两侧都交织着相同的翻译。要确定标量，请使用真空矩阵系数$\langle\phi^0,\omega(g_f)\phi^0\rangle =1/\overline{\Delta(g_f)}$。与平移真空的配对通过$\sigma$在整格的单位根上共轭，并且在该格之外为零。标量$z$与$g_f$交换。这证明了该比率，因为$|\Delta(g_f)|^2$是有理数。详细来说$\Delta(g_f)=\chi_f(\det U)$，其中$U$是$\mathbb A_f^{h'}$中$\widehat{\mathcal O}_E^{h'}\cap g_f^{-1}\widehat{\mathcal O}_E^{h'}$的基矩阵。投影到真空线上给出倒数矩阵系数，$\Delta$的平方大小是其格指数。上面$\chi_f$的主力描述显示$|\sigma(\Delta(g_f))/\Delta(g_f)|=1$。

这些恒等式给出了有限平移和等轴测图的边界一致$g_f$：

<a id="grh-eq-conjugate-vacuum-bound"></a>

$$
\bigl|(L_\sigma\rho_f(x)\omega(g_f)
                  (\kappa_0^{h'}\phi^0))(y)\bigr|
       \le \exp\!\bigl(C_d(N_1h'+1)^2\bigr).
\tag{114}
$$

为了证明这一点，绝对值$e^{-\pi|z'|^2/(2\operatorname{area}(\Lambda^\sigma))} |\theta_{\Lambda^\sigma}(z')|$在紧凑 CM 环面上受到一个仅取决于$d$的常数的限制。共轭归一化曲线的有限多种可能性使得该常数均匀。相同的界限适用于该部分的每次移位。乘积框架和高斯函数在所有阿代尔的个点处给出了$F^\sigma$的$N_1^2h'$次方常数。定义缩放真空的正交性和最多使用$N_1^{4fh'}$项单位绝对系数，因此$L_\sigma(\kappa_0^{h'}\phi^0)$的希尔伯特范数受$\exp(O_d((N_1h'+1)^2))$限制。这将其标量限制在单位平移真空上。对于移动的真空，其绝对评估受到平移有限格中有理点上的高斯和的限制。那里的不同点至少有$c_d/N_1$个真实距离。事实上，它们的差异在于根据有限框架的幺正性，具有$N_1$乘以厄米平方积分的格。非零积分厄米平方具有绝对值至少为 1 的实共轭。将半径为$c_d/(2N_1)$的不相交球包装在实维度$2fh'$中，并对整数壳上的高斯求和，将总和限制为$(C_d N_1(2fh'+1))^{C(2fh'+1)}$。这是$\exp(O_d((N_1h'+1)^2))$，证明[(114)](#grh-eq-conjugate-vacuum-bound)。

<a id="grh-page-sieve"></a>

<a id="grh-app-poisson"></a>

## B 开胞腔及其局部估计

<a id="grh-sec-open-cell-coordinates"></a>

### B.1 标架坐标与局部测度分解

写出$n=\varrho+1$和$F=(e_0,\ldots,e_{\varrho-1},z)$，将$h(z,z)=-N$写在有理数框中。将厄米矩阵写成$J$，将$Z=F^*J\gamma F$的前导$j$-小写写成$D_j$，并加上$D_0=1$。对开胞腔，消元法给出

$$
Z=L_-^*\mathop{\mathrm{diag}}(p_0,\ldots,p_{\varrho-1},t)L_+,
 \qquad p_a=D_{a+1}/D_a,\qquad t=D_n/D_\varrho,
$$

与单位三角形$L_-,L_+$。让$w_a(c)$用$e_a\mapsto ce_a^*$、$e_a^*\mapsto e_a/\bar c$交换第$a$个双曲对。对于长度为$j$的头$p$，放置$w_p=\prod_{a<j}w_a(p_a)$。在每个双曲线步骤中，非零枢轴固定这种交换。单能的变化清除了它的行和列，留下了正交的剩余空间。因此，全头给出了对两个幺幂群取模的相对元素$w_p\sigma$，其中$\sigma$位于固定所有双曲对的群中。剩余元素是唯一的，因为相反的幺幂子群平凡地相交$\mathsf U G^{(\varrho)}$。链接是$(X+\gamma X)^\perp$的图片，对于$X=\langle e_0,\ldots,e_{\varrho-1}\rangle$，在$y\mapsto([y],[\gamma^{-1}y])$下的$(X^\perp/X)^2$。对于$w_p\sigma$，链接是$\sigma^{-1}$在残差空间上的图，因为$w_p X$是相反的各向同性跨度。幺幂因子对$X^\perp/X$的作用微不足道。最后的配对是$t=h(z,\sigma z)$。$X_0\oplus Ez$中的范数方程表明，当$\sigma z$的正分量非零时，$t\bar t-N^2$在每无穷位处为正。

在无穷远处，帧通过对角矩阵$S_v$和$|(S_v)_{aa}|^2=l_{v,a}$进行缩放，其中$l_{v,a}=|\kappa_v|^{2(\varrho-a)}/N$。因此$Z_v=S_v^*v(Z)S_v$有枢轴$l_{v,a}v(p_a)$和$v(t)/N$，其中

$$
|\det Z_v|^2-|D_\varrho(Z_v)|^2
   =\Bigl(\prod_a l_{v,a}^2\Bigr)v(D_n\bar D_n-N^2D_\varrho\bar D_\varrho).
$$

在有限位处使用运输的整体框架。类传输固定$z$并与头部通勤，因此该框架中的中间元素具有相同的最后配对$t$。

我们在任一框架中都给出局部分解。为固定第一个$a$个双曲对、$G^{(n)}=H_0$和$\mathsf Q_a=\mathsf U_{<a}G^{(a)}$的组写下$G^{(a)}$，并加上$\mathsf U_{<n}=\mathsf U_{<\varrho}=\mathsf U$。对$a<\varrho$之后的剩余空间具有维度$d_a=k-1+2(\varrho-a)$。在该对的海森堡群中，该空间中的向量$v$和偏斜标量$\beta$的作用为

<a id="grh-eq-real-heis"></a>

$$
n_a(v,\beta)w=w+c v+
            ((\beta-h(v,v)/2)c-h(v,w))e_a,\qquad c=h(e_a,w).
\tag{115}
$$

其哈尔测度$\eta_a=dv\,d\beta$在无穷远处使用勒贝格测度，在有限位处使用整数体积一。坐标与雅可比一进行三角乘积，因此它们的升积$\eta_{<a}$是$\mathsf U_{<a}$上的哈尔测度。对于$a\ge\varrho$，取$\eta_a=\delta_1$。

让$\operatorname{md}(c)$表示加性模量，等于$|c|^2$除以$\mathbf C$。令$\theta_a$对于$a<\varrho$而言，是$\operatorname{md}(c)^{d_a}\,dc\,d\eta_a(u)$下的$w_a(c)^{-1}u$的定律。轨道图$s\mapsto s^{-1}e_a$将其发送至各向同性二次测度。图中中间坐标为$cv$，范数方程中的迹导数抵消了相反项的雅可比行列式。这正好剩下$\operatorname{md}(c)^{d_a}$。零枢轴集的测量为零，也在分裂位处。对于$a=\varrho$，令$\theta_\varrho$通过轨道图$s\mapsto s^{-1}z$提升$z$的范数纤维，并取$\theta_n$为$H_0$上的哈尔测度。余数哈尔测度为$M^{\rm mid}=\theta_n*\theta_\varrho$。在指定索引上进行降序卷积$\theta_{<j}$和$\theta_{\ge j}$，输入$M_j=\eta_{<j}*\theta_{<j}$和$M=M_{n+1}$。残余等距归一化较低的单能基团并保留其坐标测量，给出$M_{j+1}=(\eta_j*\theta_j)*M_j$。在每一步右平移都会保留轨道测量并通过下一个稳定器的元件更改截面。对该稳定器进行积分可得到$M$的正确不变性。将此度量与紧凑对偶 Haar 相关的实标量在[(157)](#grh-eq-real-haar-ratio)中计算。

对于对角项中变量的变化，使用局部贝塞尔向量$V$，令$K_l^d(y,y')$为$\langle V(\sigma y),V(d\sigma y')\rangle$的$\theta_{\ge l}$平均值，并写为$d=w_q^{-1}w_p$。该配对在第二个参数中是线性的。$j\le\varrho$套用

<a id="grh-eq-open-cell-floor-form"></a>

$$
\begin{aligned}
 \mathcal F_j^\phi(x,y)
  &=\iint \phi(\sigma\tau^{-1})K_{j+1}^1(\sigma y,\sigma yx)\\
 &\hspace{3em}\times
 \overline{K_{j+1}^d(\tau w_p^{-1}y,\tau w_p^{-1}yx)}
 \,d\theta_j(\sigma)d\theta_j(\tau),\\
 \mathcal I_j^{\rm loc}(p,q;\phi)
  &=\prod_{a<j}\operatorname{md}(p_aq_a)^{d_a/2}
       \iint\mathcal F_j^\phi(x,y)\,dM_j(y)dM(x).
\end{aligned}
\tag{116}
$$

用$\phi(s)=\psi(\xi h(e_j,s e_j))$，用$e_\varrho=z$。在双曲线步骤中，$\tau$-被积函数在$G^{(j)}$中$e_j$的左稳定子下保持不变。它的轨道测度是右不变的，所以写$\tau=w_j(c)^{-1}u\sigma$。阶段变为$\psi(\xi c)$，因为$u$固定$e_j$。将第一对移动$u$使其内积因协方差而保持不变。则$u\sigma y$有规律$M_{j+1}$，头变为$(p,c),(q,c)$，其比值相同$d$，其头因数的商为$\operatorname{md}(c)^{d_j}$。这将公共主元中的下一个形式与字符$\psi(\xi c)$集成。

对于最后一个转换

$$
C_p(l)=\prod_{a<\varrho}\operatorname{md}(p_a)^{d_a/2}
 \int V(y)\otimes\overline{V(lw_p^{-1}y)}\,dM(y).
$$

展开$\langle C_p(l),C_q(l)\rangle$，将两个变量写为$h\sigma y,h\sigma yx$，测量值$\theta_n,\theta_\varrho,M_\varrho,M$。在$l$上的积分中使用$lh\sigma=h'\tau$，用$(h',\tau)$测量$\theta_n,\theta_\varrho$。中间组与头通勤，$h,h'$固定$z$，所以阶段$\psi(\xi h(z,l^{-1}z))$变成$\psi(\xi h(z,\sigma\tau^{-1}z))$。两个稳定器积分给出[(116)](#grh-eq-open-cell-floor-form)中的两个$K_n$。因此$\mathcal I_\varrho^{\rm loc}$是与该相相对于$M^{\rm mid}$的格拉姆积分。这些替换适用于绝对可积形式。下面的有限和实数边界给出了这种可积性并指定了最后一个枢轴测量。

<a id="grh-heading-114"></a>

### B.2 沿旗的加法求和

对$\mathbf C^\Phi$使用勒贝格测度，对$\widehat{\mathcal O}_E$使用有限加性体积$v_E=2^f/\sqrt{|D_E|}$。在有限位处的近似使余体积$v_E^{-1}$的格$\mathcal O_E$处于无穷远，因此$\mathbb A_E/E$的体积为一。其特点是

$$
\psi_E(z)=e^{-4\pi i\sum_{v\in\Phi}\Re z_v}\,\psi_f(z_f),
 \qquad \psi_f(a+\widehat{\mathcal O}_E)=e^{2\pi i\operatorname{Tr}_{E/\mathbf Q} a}
 \quad(a\in E).
$$

有限定义使用清除分母后的中国余数定理，并通过迹完整性与$a$无关。字符$\psi_E(y\,\cdot)$、$y\in E$，分开点。事实上，减去一个有理点即可使有限分量积分。如果所有配对都是微不足道的，则用$\mathcal O_E$进行测试将无限分量置于逆差中。也减去它。有限阿黛尔中的密度$E$和局部迹对偶性随后迫使有限分量消失。

假设$F\ge0$在$\mathbb A_E$上可积，在有限集$V\subset E$处下半连续，并且$\widehat F(y)=\int F(z)\psi_E(-yz)\,dz$在$E$上可按绝对值求和。周期化通过展开而具有这些系数。通过特征代数的分离和密度，它几乎处处都与其傅里叶级数的连续和一致。接近恒等式时，周期化至少为下半连续$\sum_{t\in V}F(t)-\delta$。令$\delta\downarrow0$得

<a id="grh-eq-one-sided-poisson"></a>

$$
\sum_{t\in V}F(t)\le \sum_{y\in E}|\widehat F(y)|.
\tag{117}
$$

设$S_f$包含$g$上的所有有限位，并放入$\mathcal P=\mathbf C^\Phi\times\prod_{w\in S_f}E_w$，有限整数体积为一。写$z_{S_f}$加零并使用$\eta(z)=\prod_v e^{z_v-\overline{z_v}}\psi_f(-z_{S_f}/\varpi)$。令$A_f$为非零$S_f$单位的有限集，$h_i(p,t)$表示头部$p\in A_f^i$，后跟$t$，然后是1，在$n+1$项处截断。将无穷远处的条目$a$乘以$l_{v,a}>0$，保留有限坐标。写$c_i=v_E/\prod_v l_{v,i}^2$。

令$J_i$为通过对公共条目$i$进行积分而从$J_{i+1}$获得的核，其中坐标为零的空集上具有任意值。假设连续顶部核$J_{n+1}$在每个共同的最后一个条目上是半正定的。因此，在步骤$i$，公共条目上的头对的总和是非负的，并且在单位样本点处，通过应用于积分顶部二次形式的法图引理，下半连续。假设$|J_0|\le E_*$并且对于非零频率积分收敛并满足

$$
\left|\int_{\mathcal P}\eta(\xi z)
 J_{i+1}\bigl(P[i\leftarrow z],Q[i\leftarrow z]\bigr)\,dz\right|
 \le \beta(\xi)\Lambda_i(P)\Lambda_i(Q).
$$

这里$[i\leftarrow z]$替换了条目$i$，并且头重$\Lambda_i$和主调$\beta$是非负的。还假设$i<n$处的不同$t,u\in A_f$

$$
|J_{i+1}(h_i(p,t),h_i(q,u))|
 \le \varepsilon_0\Lambda_{i+1}(h_i(p,t))\Lambda_{i+1}(h_i(q,u)).
$$

不等主元的局部计算在$g^{-1}(t^{-1}-u^{-1})$处使用相同的傅里叶主函数，具有无限尺度$g/l_{v,i}$。

要应用[(117)](#grh-eq-one-sided-poisson)，请通过$z_v\mapsto l_{v,i}z_v$提升公共条目的函数，并将其从$S_f$之外的有限阿德勒积分设置为零。它的积分乘以$c_i$，因为受限有限测度将$v_E$分配给整数环的乘积。傅里叶和中的字符按$y/\varpi$、$y\in E$索引。在$S_f$之外的整数平移下的不变性迫使$y$在那里成为积分，因为$\varpi$产生不同的结果。$S_f$处的字符是$\psi_f(-y z_{S_f}/\varpi)$，无穷远处的字符是$\exp(\xi_v z_v-\overline{\xi_v z_v})$，其中$\xi_v=2\pi i\,v(y)/(v(\varpi)l_{v,i})$。这是从复杂的轨迹$2\Re$得出的。

假设这些非零频率处的$\beta$之和在每个$i$处至多为$\varepsilon_0$。如果

$$
H_i=\sum_{p\in A_f^i}\Lambda_i(h_i(p,1)),\qquad
                  H_i^2\le\Gamma\prod_{a<i}c_a ,
$$

那么对于$V\subset A_f$来说，界限是

<a id="grh-eq-iterated-poisson"></a>

$$
\Re\sum_{t\in V}\sum_{p,q\in A_f^i}
       J_{i+1}(h_i(p,t),h_i(q,t))
 \le\left(\prod_{a\le i}c_a\right)
          \bigl(E_*+(2i+1)\Gamma\varepsilon_0\bigr).
\tag{118}
$$

事实上，将[(117)](#grh-eq-one-sided-poisson)应用于总和。非零频率的成本至多$c_i\varepsilon_0 H_i^2$。零频率为$c_i\sum_{p,q}J_i(P,Q)$、$P=h_i(p,1)$、$Q=h_i(q,1)$。在$i=0$处最多是$c_0 E_*$。对于$i>0$，相同的最后条目给出$V=A_f$上$i-1$处的总和。不平等条款最多花费$c_i\varepsilon_0 H_i^2$，给出$2(i-1)+1+2=2i+1$。

<a id="grh-heading-115"></a>

### B.3 频率的加权计数

对于$y\ne0$在$S_f$之外的积分，写

$$
\begin{aligned}
I(y)&=\prod_{w\in S_f}|y|_w^{-1},&
 D(y)&=N\bigl(\mathcal O_E\cap y^{-1}\mathcal O_E\bigr),\\
 \mathcal H(y)&=D(y)\prod_{v\in\Phi}(1+|v(y)|^2).
\end{aligned}
$$

有限绝对值使用留数基数和$D(0)=1$。$E(1,y)$的整向量构成实维数$2f$和余体积$2^{-f}\sqrt{|D_E|}\mathcal H(y)$的格：参数格为$\mathcal O_E\cap y^{-1}\mathcal O_E$，$v$处的复长度因子为$(1+|v(y)|^2)^{1/2}$。体积超过$2^{2f}$倍这个余体积的球通过以格为模堆积半半径球而包含一个非零点。单位球的体积为$\pi^f/f!$，因此存在满足$\|X_y\|^{2f}\le (8f\operatorname{rd}_E)^f\mathcal H(y)$的范数的非零$X_y$。$X_y$是不同的，并且$\mathcal O_E^2$中的非零向量与乘积公式的范数至少为一。堆积半径-$1/2$个球表明，对于$j\ge0$来说，最多有$(5\cdot 2^j)^{4f}$个范数小于$2^{j+1}$的向量。因此二进和给出

$$
\sum_{y\in E}\mathcal H(y)^{-3}
 \le (8f\operatorname{rd}_E)^{3f}
       \sum_{X\in\mathcal O_E^2\setminus\{0\}}\|X\|^{-6f}
 \le (200f\operatorname{rd}_E)^{3f}.
$$

将$\ell_K(u)=u^K\min(1,u)^6$设置为$u>0$，并设置$K\ge0$。若$B_0\ge1$和$|c_v|^{-1}\le|x_v|\le B_0$分别为复数$c_v\ne0$和实数$x_v$，则

<a id="grh-eq-weighted-frequency"></a>

$$
\sum_{\substack{0\ne y\in E\\y\ {\rm integral\ off}\ S_f}}
   \frac{I(y)^{K/2}}{D(y)^6}
               \prod_{v\in\Phi}\ell_K\bigl(|c_v v(y)|^{-1}\bigr)
 \le (b\operatorname{rd}_E)^{3f}
            \prod_{v\in\Phi}|x_v|^K(bB_0^2)^3 .
\tag{119}
$$

事实上，$I(y)^{1/2}\le\prod_v |v(y)|$因为$y$是$S_f$的积分。也适用于$u\ge0$、$\min(1,B_0/u)^6\le(2B_0^2/(1+u^2))^3$，左侧在$u=0$处解释为$1$。因此每个被加数最多是$\mathcal H(y)^{-3}(2B_0^2)^{3f}\prod_v|x_v|^K$。用高度总和和$b\ge\max(200f,2)$得出结论。

<a id="grh-app-unipotent-measure"></a>

### B.4 幺幂商的测度

使用$l_{v,a}=|\kappa_v|^{2(\varrho-a)}/N$作为方形框架刻度，使用$d_U=\varrho(k+\varrho)$。对于实数和复数自由坐标给出的哈尔测度，$h_c$类中的余体积是

<a id="grh-eq-unipotent-covolume"></a>

$$
\nu=\frac{(g^{2d_U+\varrho}/N^k)^f\,v_E^{-d_U}
                |D_E|^{\varrho/4}}
              {\displaystyle\prod_{v\in\Phi}\prod_{a=0}^{\varrho}
                  l_{v,a}^{\,k+2(\varrho-a)}}.
\tag{120}
$$

从第一条各向同性线开始，依次删除双曲对。它的单能根式在较小的中间空间有一个自由行，在相反的位置有一个条目。后一个条目的倾斜部分是自由的，其轨迹由行的厄米格规定。在整格坐标中，迹方程通过乘以迹一的元素而具有积分特解。这样的元素局部存在于各处，因为$E/E^+$是无分支的，因此微量理想是单位理想。这些坐标具有雅可比一的三角平移。他们给出乘积哈尔测度和通过减少每一行然后按顺序减少其倾斜条目而获得的基本框。

对于$a$、$0\le a<\varrho$对，空闲行有$d_a=k+1+2(\varrho-a-1)$个坐标。如果$B_c$表示这个较小的中间空间上的有限基，则主同余层中的有理行就是带有$xB_c\in g\widehat{\mathcal O}_E^{d_a}$的行。事实上，积分艾希勒变换给出了这些行，并由迹方程选择了相反的条目。$B_c$的行列式有有限的绝对值$N^f$。格用$\bar\pi_N^{-1}e+N^{-1}u_0z$代替定向量，范一框架和类传输具有绝对行列式一。未缩放的行格有余体积$N^f g^{2fd_a}v_E^{-d_a}$。实标度将其乘以$\prod_v N^{-1}l_{v,a}^{-d_a}$，因为后面的双曲对具有倒数标度，正空间的标度为1，负向量的标度为$N^{-1/2}$。

对于倾斜入口，缩放前的格是$g\mathcal O_E$的迹零部分。它在虚坐标中的余体积是$g^f|D_E|^{1/4}$。事实上，对于$E/E^+$的虚数发生器$u$，对于$E^+$的分数理想，$\mathcal O_E$的零迹格是$u\mathfrak a$。在每有限位处，零迹格由虚数单位、无分支性（也在残差特征二处）生成。因此$\mathfrak a^2=(u^2)^{-1}\mathcal O_{E^+}$。这个理想的余体积乘以$\prod_v|v(u)|$就是$|D_{E^+}|^{1/2}=|D_E|^{1/4}$。对$a$中的倾斜条目贡献了附加因素$\prod_v l_{v,a}^{-1}$。最后$\sum_a d_a=d_U$和$d_a+1=k+2(\varrho-a)$。分母中包含因子$l_{v,\varrho}^k =N^{-k}$，得出[(120)](#grh-eq-unipotent-covolume)。

<a id="grh-heading-117"></a>

### B.5 子空间计数与同余计数

在等级为$k$的完全定的厄米空间中，令$\Lambda$为自对偶$\mathcal O_E$格，并使用其无穷大厄米平方和的欧几里得范数。每个非零向量的范数至少为 1，即其厄米方格上的乘积公式。对于$E$-子空间$T$放

$$
d(T)=[(\Lambda\cap T)^\vee:\Lambda\cap T]^{1/2}.
$$

这里的对偶是针对受限的厄米形式。若$T$有余维$s$，则

<a id="grh-eq-subspace-sum"></a>

$$
\sum_{\operatorname{codim}_E T=s}d(T)^{-k-1}
 \le (200fk\operatorname{rd}_E)^{fs(k+1)} .
\tag{121}
$$

$\Lambda$到$T$的投影是$(\Lambda\cap T)^\vee$。这可以在有限位处检查，其中饱和格$\Lambda\cap T$是整个空间上格的直接求和，并且其上的每个泛函都延伸。因此$\Lambda/((\Lambda\cap T)\oplus(\Lambda\cap T^\perp))$与双格商和$d(T)=d(T^\perp)$相同。对于维度$s$的子空间$U$，$\Lambda\cap U$的实数余体积是$v_E^{-s}d(U)$。在$E$基础上，复杂位置处的欧几里得面积因子是厄米格拉姆 矩阵的决定因素。将这些因子乘以格行列式的有限变化，得到$[\left(\Lambda\cap U\right)^\vee:\Lambda\cap U]^{1/2}$乘以乘积公式。

将闵可夫斯基第二定理应用于$\Lambda\cap T^\perp$\[[8](#grh-bib-casselsgeometry), Chapter VIII, §2, Theorem I\]实数范围内的欧几里得球。从其连续的最小值$\lambda_i$中，在前面的$E$-跨度之外依次选择$s$个向量，用$\|v_a\|\le\lambda_{2f(a-1)+1}$。这样的选择是可能的，因为该跨度具有实际尺寸$2f(a-1)$。它们的范数的$2f$次方的乘积最多是$\prod_{i=1}^{2fs}\lambda_i$，因此最多是$(8fs\operatorname{rd}_E)^{fs}d(T)$。有序向量确定$T$，因为它们跨越$T^\perp$。从至少有一个格的球数来看，

$$
\sum_{v\in\Lambda\setminus\{0\}}\|v\|^{-2f(k+1)}
 \le 5^{2f(k+1)} .
$$

事实上，在壳$[2^j,2^{j+1})$中，点数最多为$(5\cdot2^j)^{2fk}$，而$2^{-2fj}$中的其余级数收敛。对所有有序的$s$-元组求和，以$(8fs\operatorname{rd}_E)^{fs(k+1)}5^{2fs(k+1)}$为边界$\sum_T d(T)^{-k-1}$，从而证明[(121)](#grh-eq-subspace-sum)。案例$s=0$只有一个值。

对于全等计数，请输入$O=\widehat{\mathcal O}_E$并让$c\in O\cap\mathbb A_{E,f}^\times$。假设$A_\gamma$是大小为$u\times(v+s)$的整矩阵族，并在$O$上固定大小为$(v+s)\times v$的原矩阵$m$。这里原语的意思是它的列延伸到超过$O$的基。设$K\supset cO^u$是$O^u$和$M_\gamma=A_\gamma m O^v$的子模。如果$[M_\gamma:M_\gamma\cap K]\mid n_\gamma$和全矩阵$A_\gamma$模$K$的每个同余类最多包含$X$个索引$\gamma$，则

<a id="grh-eq-matrix-count"></a>

$$
\sum_\gamma n_\gamma^{-l}\le[O:cO]^{u(u+s)}X
 \qquad(l\ge v,\ n_\gamma\ge1).
\tag{122}
$$

为了证明这一点，请完成$m$作为基础，并且对于每个$\gamma$，选择$M_\gamma$的$u$个生成器，必要时使用零生成器。它们通过对每个局部离散估值环进行对角化而存在。首先固定它们的模$cO^u$的残基和$s$图像列的互补基的残基。这样的选择最多有$[O:cO]^{u(u+s)}$个。对于固定选择，所有$M_\gamma$在$O^u/K$中具有相同的图像，具有某种顺序$d'$。$A_\gamma m$的$v$列最多有$(d')^v$个对$K$取模的可能性。由于其他$s$列具有固定残基，这些可能性决定了$A_\gamma\bmod K$。每个权重最多为$(d')^{-l}$。因此，固定选择的贡献最多为$(d')^{v-l}X\le X$。

<a id="grh-sec-link-discriminant"></a>

### B.6 链节对的判别式

写$F=(f_0,\ldots,f_\varrho)$。假设$F$和$\gamma F$的幺幂群交集中的两个特征一致。如果它们的第$a$个标志的公共向量在位置$a$处具有系数$c,c'$，则列表在每个后面的位置处也具有这样的系数$c,c'$的向量。对于$a<\varrho$，采用各向同性矢量$u$和垂直于两个$a$个标志的矢量$v$进行艾希勒横断。在任一框架上，简单根上的平移的唯一重要项是$(a,a+1)$-条目。第一帧是$c\langle v,f_{a+1}\rangle$，第二帧是$c'\langle v,\gamma f_{a+1}\rangle$。事实上，在垂直于$u$的坐标系向量$w$上，它的增量是$u\langle v,w\rangle$。改变加性参数并使用加性特征的非简并性给出

$$
c f_{a+1}-c'\gamma f_{a+1}
           \in \operatorname{span}(F_{\le a},\gamma F_{\le a}).
$$

这给出了下一个公共向量。在最终位置，范数恒等式给出$c\bar c=c'\bar c'$，因为只有负向量在框架中具有非零范数。

取最小的$j\le\varrho+1$，其中标志在每个位置$\ge j$处具有范数一的固定比率的公共向量。位置$<j$支持其第二系数列表的公共向量必须为零。要看到这一点，首先通过降序归纳消除其第一个列表的较高位置：仅一侧的最高非零系数被前面参数的范数恒等式排除。如果保留非零系数，则两侧的最高位置相同，并且公共向量给出所有后续位置的公共向量。这与$j$的极简性相矛盾。

对于$Z=F^*J\gamma F$，如果$Zy=D e_\varrho$和$v=\gamma Fy$，则$v$与各向同性框架正交。其$z$坐标为$-D/N$，其$X_0$分量$v_0$满足

$$
N\|v_0\|^2=|D|^2-N^2|y_\varrho|^2
$$

在每一个真实的地方。$Z$的助词最后一列给出$D=\det Z$、$y_\varrho=D_\varrho$。这证明了$\Delta_\gamma$在每个地方的非负性。当$\Delta_\gamma=0$和$\det Z\ne0$时，它给出一个非零公共向量，自$v_0=0$以来。如果是$\det Z=0$，则在同一恒等式中使用非零$y\in\ker Z$，与$D=0$。那么$v$属于各向同性坐标系，又是一个非零公共向量。在这两种情况下$j\le\varrho$。前导$j$-小调非零。否则，位置$<j$上支持非零$y$，使得前$j$行上的$Zy$为零。$\ge j$位置的公共向量与$\gamma Fy$正交，其在$\gamma z$处的系数为零。它们的三角系数列表迫使$Zy$的所有其他行消失。范数恒等式使得$\gamma Fy$成为一个公共向量，其第二个列表支持在第一个$j$位置，这与前面的结论相反。在非零$\Delta_\gamma$处，取$j=\varrho+1$，非零前导小调具有相同的非负恒等式。

使用全自对偶类格$\Lambda_c$及其正部分$L_c=\Lambda_c\cap X_0$。放置$F=(F_X,z)$、$F_X$各向同性框架，以及$Z=F^*J\gamma F$。在$j$、$j_0=\min(j,\varrho)$级的主调小调写上$D_j$，然后

$$
\begin{aligned}
d_\gamma&=\frac{|N_{E/\mathbf Q}D_j|}{N^{2f(j-\varrho)_+}},
 &
 B_\gamma&=\max\left(\prod_v |v(\Delta_\gamma)|,\ N^f d_\gamma\right),\\
 \Delta_\gamma&=D_{\varrho+1}\bar D_{\varrho+1}-N^2D_\varrho\bar D_\varrho .
\end{aligned}
$$

令$R_\gamma$表示有限积分坐标中$(\gamma F)^*JF_X$的列的跨度，$i_\gamma$表示$R_\gamma$中其前$j_0$个生成元的索引。因此$F_\gamma=B_\gamma/(i_\gamma i_{\gamma^{-1}})$是附录[C](#grh-app-local)的规格，$i_{\gamma^{-1}}$的类别相反。

令$\mathcal L_\gamma$为链接中$\Lambda_c\cap(X+\gamma X)^\perp$的图像。核是$X\cap\gamma X$，因为两个中间坐标消失的提升位于两个各向同性空间中。中间的两个空格取正形$Q=\tfrac12\mathop{\mathrm{diag}}(1_k,N,1_k,N)$。对于非整数格拉姆矩阵，使用有限余体积的比率，用$\delta_Q$表示形式$Q$的格的行列式指数的平方根。我们首先展示

<a id="grh-eq-link-disc"></a>

$$
\delta_Q(\mathcal L_\gamma)\,i_\gamma i_{\gamma^{-1}}s_\gamma
 \le d_\gamma .
\tag{123}
$$

放$d'=\varrho-j_0$。使用原始各向同性框架作为列$U$，然后使用第一个$j_0$传输的各向同性列。共享标志通过消除较早的共享列，给出了$X\cap\gamma X$的基础，其最后$d'$各向同性坐标是恒等式。$j\le\varrho$处的非零前导块确保这些都是常见的各向同性方向。在完整水平上，$Z$的可逆性给出$X\cap\gamma X=0$。因此$U$跨越$X+\gamma X$。令$p$为最后$d'$双各向同性列的列表，后跟$z,\gamma z$。

通过减去核向量，选择有理链接基础的提升，最后$d'$各向同性坐标为零。该有理框架中正交格的有限基是块三角形，其对角块$a$位于核上，$e$位于连杆上。将$U$的饱和度指数写为$I$。将两个框架的积分跨度与$F$配对，将其映射到反向行模块上，并将$U$映射到第一个$j_0$生成器上。因此$s_\gamma i_{\gamma^{-1}}$除$I$。将积分核格与$\gamma F$配对给出零。由于其最后的$d'$坐标范围超过$a\widehat{\mathcal O}_E^{d'}$，并且其较早的坐标在类基础中是完整的，因此前导生成器的索引$i_\gamma$除以这些最后坐标的索引$[a]$。

将$N1_{d'+2}$添加到$\operatorname{Gram}(U,p)$的$p$块中。按照原始各向同性列和$z$第一的顺序，前导对角线块为零。直到符号为止的行列式是$\det B\,\overline{\det B}$，其中$B$是$Z$，省略的各向同性列由相应的单位列代替。如果$j\le\varrho$，则在传输帧和原始帧上取前导系数$1,c$的公共最后帧向量，用$c\bar c=1$。通过减去共同的各向同性矢量，可以使省略位置中的传输坐标为零。使用此组合作为最后一列，将$B$的最后一列替换为$-Nc$乘以最后一个单位列，得到$\det B=-NcD_j$。在$j=\varrho+1$、$B=Z$。因此有界矩阵的行列式索引为$(N^{2f}d_\gamma)^2$。

对于相同的行列式，使用$U$的饱和度的有限基$U_0$和其正交格的基$m_0$。幺模性赋予列$a_0$和$U_0^*Ja_0=1$，所以$C_0'=(a_0,m_0)$是一个积分基。输入$A_0'=(C_0')^*JC_0'$和$p_0=(C_0')^{-1}p$。分块矩阵

$$
\begin{pmatrix}
 (A_0')^{-1}&p_0\\ p_0^*&p_0^*A_0'p_0+N1
 \end{pmatrix}
$$

有行列式$N^{d'+2}/\det A_0'$，其逆矩阵的左上角块是$A_0'+N^{-1}A_0'p_0p_0^*A_0'$。互补次等式给出$U_0,p$的有界决定因素为$N^{d'+2}/\det A_0'$乘以$m_0^*(J+N^{-1}Jpp^*J)m_0$的决定因素。在有理核和所选提升上，新形式为$N^{-1}1_{d'}\oplus Q$：对偶评估最后的$d'$核坐标，并且与$z,\gamma z$的配对反转原始中间形式均值中的两个负平方。其$m_0$的行列式指数为$N^{-2fd'}[a]^2\delta_Q(\mathcal L_\gamma)^2$。从$U_0$返回到$U$引入$I^2$，而$\det A_0'$是一个单位。使指数相等给出

$$
(N^{2f}d_\gamma)^2
     =N^{4f}I^2[a]^2\delta_Q(\mathcal L_\gamma)^2 ,
$$

这就证明了[(123)](#grh-eq-link-disc)。

对于第二项$\gamma'$，令$H$为两个链接的交集，$H_0\subset H$为两个负坐标消失的子空间。第一个投影将$H_0$与$T^\circ$等距地标识为$Q$，因为两个正正方形在链接上一致。在$H$中使用$Q$-正交补$H_0$的$A_1$，在第一个链接中使用$H$的$B_1$。适应格过滤的碱基给出判别式$\delta_0,\delta_A,\delta_B$和乘积$\delta_Q(\mathcal L_\gamma)$，最后两个在投影格上。$\mathcal L_\gamma\cap H_0$元素的积分提升具有$F_X\beta+x$的形式，在各向同性坐标中积分$x\in L_c\cap T^\circ$和$\beta$。由于它与$\gamma X$正交并且具有零秒负坐标，因此$(\gamma F)^*Jx\in R_\gamma$。这给出$\delta_0\ge D_T o_\gamma$。

该链接包含两个向量$\epsilon_1=(u,-1;0,a)$、$\epsilon_2=(0,\bar a;u',-1)$、$\Delta_\gamma=D_j\bar D_j(1-a\bar a)$。对于退化标志使用共同的最后一个向量，带有$u=0$和$a\bar a=1$；要到达全层，请使用提升$\gamma F(NZ^{-1}e_\varrho)$，然后乘坐$a=ND_\varrho/D_j$。交换两个投影得到第二个向量。两种形式之差的各向同性给出$\epsilon_i^*Qw=-N z_i(w)$和$z_i(w)$两个负坐标。特别是$\epsilon_1,\epsilon_2$的 格拉姆 矩阵具有对角线$N$和非对角线元素$-N\bar a,-Na$。负坐标图的等级为$j\le\varrho$为一，$j=\varrho+1$为二。其对$H$的限制有内核$H_0$。用$i$表示$\gamma$链接中$H$的余维，从而证明$k-\dim T^\circ\le i+(j-\varrho)_+$。

在$A_1$的投影格上，与$\epsilon_1,\epsilon_2$的配对是积分提升负坐标的$-N$倍。它们是不可或缺的，是投影前与$z,\gamma z$的配对。如果$A_1$的等级为零，则$\delta_A=1$；在第一级中，非零配对和柯西-施瓦茨给出$\delta_A\ge N^{-f}$。在第二级中，两个比较向量的判别式是$\prod_v|v(\Delta_\gamma)|/d_\gamma$。行列式柯西-施瓦茨得出$\delta_A\ge d_\gamma/\prod_v|v(\Delta_\gamma)|$。当$i=0,\ j=\varrho+1$时，该界限得到标记范数积$X_0$，如下。

在显着的剩余因子$w$处，表示有限位置减少$k_w$。来自积分提升的两个协向量消灭了两个框架的各向同性柱。如果它们在$z,k_wz$上的$2\times2$行列式是可逆的，则每个公共关系$Fx=k_wFy$两边的最后一个坐标都为零。在框架索引$a$中下降，假设每个关系中的$b>a$都是$x_b=0$。令$m$为通过$a$消灭原始列和传输的各向同性列的任何行。将行和系数提升到积分阿黛尔，留数在$w$处得到支持。对于$w$处的任何标量$r$，与$(rFx,m)$和$(rFy,mk_w)$相关的艾希勒变换减少为$1+rFx\,m$和$1+rFy\,mk_w$。在艾希勒公式中，具有共轭框架系数的项在$w$处消失，并给出其共轭因子处的逆伴随。前缀湮灭将这两种变换都置于单能状态。他们因为$Fx=k_wFy$而交织在一起$k_w$。两个变换的简单根和是对向量的评估，其框架系数向最后一个坐标移动一步。因此，通过在剩余域上完美的加法配对，所有$r$的字符的一致性给出$m(Fx^+-k_wFy^+)=0$。移位的区别在于两个被湮灭的前缀。减去前缀项得到一个新的关系，其左边的坐标$a+1$是$x_a$。它也必须通过感应而消失。因此不可能有公共的非零帧向量。这与标记相矛盾。共轭因子的论证使用逆伴随并证明每个标记因子的行列式整除性。正如声称的那样，他们的产品给出了增益$X_0$。

因此，在所有情况下，$\delta_A\ge X'd_\gamma/B_\gamma$，其中$X'=X_0$与$i=0$处于同一水平，否则为 1。由[(123)](#grh-eq-link-disc)得出$P_\gamma X'\delta_B\le F_\gamma$。两个中间形式的不定差异通过每个链接的最大各向同性非简并地配对互补空间$B_1,B_1'$。在积分提升$t,t'$上，这对配对是$t^*J(1-\gamma(\gamma')^{-1})t'$，可以被$g$整除，因为两项的约减相等。远离$H$的投影使配对保持不变。其相对于$Q$的算子范数最多为2。配对的行列式除以$g$是整数且非零，所以

$$
1\le (2/g)^{2if}\delta_B\delta'_B .
$$

将两个界限相乘证明[(170)](#grh-eq-pair-input)。这也证明了$F_\gamma F_{\gamma'}\ge D_T^2$，因为两个帧索引和$X'$至少是1和$g\ge2$。

<a id="grh-sec-link-count"></a>

### B.7 双链节和中的类格

附录[C](#grh-app-local)的对权值所使用的正格是与艾希勒格在中间空间上的交集，因此它的判别式不必是单独的自对偶类格的判别式。令$K_X$为$X_0$上的完整稳定器，$K_\pi\subset K_X$为最后一排稳定器模$\pi_N$，$K_g$其与标记水平的交点。[5](#grh-sec-hermitian-spaces)节的依据$e'$表明，在传输之前，中间格的正值部分为

$$
\{x\in\widehat{\mathcal O}_E^{\,k}:x_k\in
          \pi_N\widehat{\mathcal O}_E\}.
$$

在$K_X$级的$u$所代表的粗级，$ua$、$a\in K_X$所代表的细级，具有$ua$该格的传输。对于子空间$T\subset X_0$，其精细判别式是$T$中饱和粗格上$e_k^{\mathsf t}a^{-1}u^{-1}$图像基数的粗$d(T)$倍，模$\pi_N$。这是因为传递到该行图的内核会将实际余体积乘以图像顺序。

行 $e_k^{\mathsf t}a^{-1}\bmod\pi_N$ 单射地标识陪集 $aK_\pi$。它们遍历 $f$ 残差字段上的所有非零行元组 $\pi_N$，因为减少是在这些分割位置进行的。特别是$[K_X:K_\pi]=(N^k-1)^f$。在 [(122)](#grh-eq-matrix-count) 中取一行，粗格中 $T$ 的本原格基，$s$ 的互补方向为 $\operatorname{codim}T=s$ 和 $K=\pi_N O$。行计数给出了 $K_X/K_\pi$ 上精细判别式的逆幂总和的上限 $N^{f(s+1)}d(T)^{-k-1}$。粗级理性稳定器以标记级自由度自由地作用于$K_X/K_g$。因此，其精细类别的判别和是 $[K_\pi:K_g]$ 乘以行和除以稳定器的阶数。在重新索引 $T$ 时，我们使用有理等距来识别粗类中选定的代表。以这种方式计算所有精细类别并应用 [(121)](#grh-eq-subspace-sum) 给出

$$
\begin{aligned}
\sum_c\sum_{\operatorname{codim}T=s} d_c(T)^{-k-1}
 &\le \frac{\#\{c\}}{(N^k-1)^f}
              N^{f(s+1)}(200fk\operatorname{rd}_E)^{fs(k+1)}
 \\
 &\le \#\{c\}N^{-kf}\tau^{s+1}.
\end{aligned}
$$

对于最后一个不等式，$\tau=b^{kf/4}$、$\log N\le30m\log b$和$\log(200fk\operatorname{rd}_E)=O(\log x)$。因子$(1-N^{-k})^{-f}$被吸收到$\tau^{s+1}$中，因为它的对数是$O(f/N^k)$。

对和中的两个矩阵索引相关如下。设$X$为各向同性框架$F_X$的跨度，写出$F=(F_X,z)$和$F_\gamma=\gamma F$。在全空间内工作于公共类格$\Lambda_c$，并保持其与$X_0$的交集为$d_c(T)$。帧配对值的格$R_\gamma=F_\gamma^*J F_X O^\varrho$在级别$j$处具有等级$\min(j,\varrho)$。若$M=F_\gamma^*J(T\cap\Lambda_c)$在有限坐标系中，则

$$
[M:M\cap gR_\gamma]\ \mid\
    [M:M\cap R_\gamma]\,g^{2f\min(j,\varrho)}.
$$

确实$(M\cap R_\gamma)/(M\cap gR_\gamma)$注入了$R_\gamma/gR_\gamma$。

对于具有相同残基数据的第二项$\gamma'$，令$T$为其公共链接的正投影，如附录[C](#grh-app-local)和$T_0=\{x\in T:F_\gamma^*Jx=0\}$中所示。它的余维数最多为$s+n$，其中$n=\varrho+1$。通过定义两个中间商的等距，具有$X_0$中两个条目的链接对具有相等的厄米长度。特别是，在给定其左坐标的情况下，此类对的右坐标是唯一的。对于$x\in T_0$，该右坐标是$\gamma^{-1}x$的中间投影：条件$F_\gamma^*Jx=0$在应用$\gamma^{-1}$后给出零$z$坐标并与$X$正交。它出现$\gamma'$意味着$\delta=\gamma'\gamma^{-1}x-x\in X+\gamma'X$。事实上，存在$a,a'\in X$，使得$(\gamma')^{-1}(x+a)$是正确的坐标加上$a'$，而$\gamma^{-1}x$与同一坐标相差$X$的向量。对于$x\in\Lambda_c$，$g$级的同余给出$\delta/g\in\Lambda_c$。又$F_{\gamma'}^*J\gamma'\gamma^{-1}x=0$，所以

$$
F_{\gamma'}^*Jx=-g F_{\gamma'}^*J(\delta/g).
$$

在两个各向同性框架的积分跨度上$F_X,\gamma'F_X$，从$F_{\gamma'}^*J\gamma'F_X=F^*JF_X=0$开始，右侧的配对取$gR_{\gamma'}$中的值。因此，$F_{\gamma'}^*J(T_0\cap\Lambda_c)$模$gR_{\gamma'}$的图像索引除以积分跨度的饱和度索引$s_{\gamma'}$。

对于单个和，固定$c$，减少的贝塞尔子群分量，以及最多$l$余维的子空间$U$。以下计数是对邻近代表以逐点固定框架的两类单能子组为模进行的计数。放$Z=F^*J\gamma F$。它的条目是积分的，从两个类框架中的积分项矩阵以及框架列在这些框架中是积分的事实可以看出。将$Z$的前$\varrho$行写为$P$，让$Y$由其前$j$行和后面的$1_n$的剩余行组成。在$j$级的术语中，$D'=\det Y\ne0$和$\gamma F Y^{-1}e_b$位于$F$至$b\ge j$的跨度内。对于$j=n$，不存在共享列条件。固定$Z$并放置

$$
M'=g_0^{n^4},\qquad d'=M'gD'\overline{D'}.
$$

我们计算左类原始中格中$\gamma F$的中坐标矩阵的伴随数。对于[(122)](#grh-eq-matrix-count)，输出秩为$n$，原始列是$U$与该格的交集的基础。剩余列数最多为$l+1$个，包括中间负方向。取同余子模块$g(P^*O^\varrho+Y^*O^n)$，其中由佐词恒等式包含$d'O^n$。该同余的图像索引除以$gR_\gamma$处的帧值索引。

要绑定中间同余的纤维，请固定一个代表。对于任何其他代表，模该子模的伴随词相等表示它们的中间矩阵的差除以$g$，可以写成$B'P+C'Y$，在中间格中积分$B',C'$。由于$Z$固定，$z$坐标已经相等。它与$X_0$的交点是饱和的，因此对该交点的局部积分投影允许在正格中取$B',C'$。用有理矩阵$B''$近似$B'$，将$B''$和$L'=(\Delta_{X_0}/g-B''P)Y^{-1}$保留在有限位处的正格中。这可以通过开放有限阿代尔的完整性条件下的加法近似来实现。对于$b\ge j$、$PY^{-1}e_b=0$和两个共享列，其正部分为零。因此$L'e_b=0$。第一个$\varrho$之外唯一的$L'$列可能出现在$b=\varrho<j=n$处。对于这个列$ZY^{-1}e_\varrho=e_\varrho$，所以矢量$\gamma FY^{-1}e_\varrho$没有相反各向同性部分，并且有$z$-坐标$-1/N$。它的厄米平方等于$FY^{-1}e_\varrho$的平方，是非正数。其正数部分的长度平方在每个实数处至多为$1/N$。对于其他术语也同样如此。因此$L'e_\varrho$，它们的正数部分之差除以$g$，在每个实数位置上有一个完全实数积分厄米平方，其上界为$4/(Ng^2)<1$。被乘积公式消失了。我们得出原正格中的$\Delta_{X_0}=gU'P$和$U'$。事实上$L'Y$是$Z$前$\min(j,\varrho)$行的组合。

积分艾希勒变换消除了这种差异。各向同性柱写出$F_X$，写出$S'=(U')^*JU'$，并选择$\eta$和$\eta+\bar\eta=1$的积分。矩阵变换

$$
1+g(F_X(U')^*J-U'F_X^*J)-g^2\eta F_XS'F_X^*J
$$

通过展开以及$F_X$至$U'$及其自身的正交性，保留$J$。它固定$F$，是类格上的恒等模$g$，并从传输框架的正部分减去$gU'P$，而不改变其$z$或相反各向同性坐标。应用这样的变换，使纤维中的所有中间部分都一致。这些转变在于左类单能固定$F$。

其余的顶部块是完整的。通过它们的余数对$d'$取模来赋予它们颜色。对于两个相同颜色的块，它们的差异是$d'B$。框架格拉姆矩阵的等式意味着$B^*P=-P^*B$。为了表明每种颜色都有一个术语，首先考虑实位的原始近帧。写下$\Lambda=\mathop{\mathrm{diag}}(\kappa_v^{\varrho-a}/\sqrt N)_a$并使用[6](#grh-sec-spanning)部分的实际缩放基础。邻近条件给出$y,y'=\gamma_v^{-1}y$，其逆框架柱的长度最多为$b^{2n^2}$。由于$y$在切口中，因此选择真正单能的$u$和$\|uy\|\le b^{6n+2}$。对于$x=y,y'$，$n$行矩阵$\Lambda F^{\mathsf t}uy x^{-1}F\Lambda^{-1}$的条目以$b^{5n^2}$为界：缩放比例最多为$b^{23\varrho}$。$x=y$的矩阵是单位三角矩阵。如果$\gamma FY^{-1}e_b=Fw$，$b\ge j$，那么这两个矩阵将$w$和$Y^{-1}e_b$发送到同一个向量，在各自的$y,y'$坐标中。所得到的$2n$方程组中的克拉默规则将$D'w$的每个条目限制在$(\sqrt{2n}b^{5n^2})^{2n}$之间。对于大的$x$，这个数量小于$g_0^{n^4}$的两倍。上面的左侧变换固定$Fw$，因此边界仍然适用于它们之后。对于$b\ge j$，差倍$\operatorname{adj}Y$对应的列，除以$M'$，有积分项，因为$d'/M'=gD'\overline{D'}$。它的所有实共轭的绝对值都小于一，因此为零。因此，从$j$开始，$B\operatorname{adj}Y$的列为零。

令$\alpha'$为$\operatorname{adj}Y$的前$\varrho$列，并放入$Q'=B\alpha'$。矩阵

$$
S''=M'\bigl(\overline{D'}Q'-D'(Q')^*
                      -(P\alpha')^*Q'\bigr)
$$

是积分且斜厄米除以$B^*P=-P^*B$。又$gS''P=d'B$。如果$j\le\varrho$，则$Q'P=D'B$由刚刚证明的零列组成。如果$j=n$，则$P\alpha'=D'1_\varrho$。在任何一种情况下，替换都给出相等。单能斜块$gS''$对齐顶部块，仍处于主同余层。调整后的两个术语现在具有相同的框架。右边它们的比是$F$的点稳定子，它包含在贝塞尔子群中。它们的归约因该子群的归约右乘而不同，并且固定陪集分解中所选子群分量的相等性迫使归约一致。在主要水平上，通过标记水平稳定器论证，它们的比率的确定部分是微不足道的，并且它们的正确类别一致。因此该比率属于右类单能固定$F$。所选择的双陪集代表是相等的。

由此可见，纤维最多具有$|N_{E/\mathbf Q}(d')|^{\varrho n}$个元素，每个顶部块颜色都有一个。方程[(122)](#grh-eq-matrix-count)至多加上因子$|N_{E/\mathbf Q}(d')|^{n(n+l+1)}$。通过将两个逆框架列配对并撤消正尺度，$Z$的条目在每个实位最多具有绝对值$N b^{4n^2}\le b^{5n^2}$。因此，通过球堆积，可能的积分数量$Z$个最多为$b^{12fn^4}$个。阿达玛的界限给出$|v(D')|^2\le b^{11n^3}$。与$g_0\le b^{11}$和$g\le b^{23}$一起，得出

$$
|N_{E/\mathbf Q}(d')|\le b^{2f(11n^4+23+11n^3)} .
$$

总界以$b$为底的对数最多为$12fn^4+2f(11n^4+23+11n^3)n(2n+l)$，即最多为$2000n^6(l+1)f$。

这些整除性指定在$\gamma$和$\gamma'$上的两个单独的和中使用哪个模。对于固定的$c$和$\overline{\mathsf S}$中的分量，最多$l$个余维子空间上的单个和所需的估计为$b^{2000 n^6(l+1)f}$，权重为$gR_\gamma$处相应帧值索引的任意倍数的倒数$k$次方。先在$l=s$然后在$l=s+n$应用它最多花费$\tau^{s+1}$，因为$2000n^6(2s+n+2)\le k(s+1)/4$对于大$x$。类判别和提供第二个$\tau^{s+1}$； $\#\{c\}N^{-kf}$和$\overline{\mathsf S}$的基数取消了对权重的归一化$M_0$。因此，对于单和界限，余维$s$处的对和至多为$2^{-s}\tau^2$，给出附录[C](#grh-app-local)中使用的界限$2\tau^2$。

<a id="grh-heading-120"></a>

### B.8 开胞腔估计的尺度

使用框标尺$l_{v,i}=|\kappa_v|^{2(\varrho-i)}/N$、$0\le i\le\varrho$，并放置$n=\varrho+1=m/2$、$K_*=k-n^7$、$K_h=n^6$。写

$$
c_{\rm b}=\frac{\prod_{a=1}^k(2\pi^a/(a-1)!)}
                 {\prod_{a=1}^r(2\pi^a/(a-1)!)}\pi^{(r-k)k}.
$$

对于具有实数主数$c_{\rm b} b^{2000 n^9}\ell_{K_*}(|\xi_v|^{-1})$和有限主数$b^{n^9f}I(\xi_f)^{K_*/2}/D(\xi_f)^6$的局部估计，我们计算[(118)](#grh-eq-iterated-poisson)中的误差。这里$I$是局部绝对值的反积，$D$是清除有限分母的理想指数。对于$p=(p_a)_{a<i}$，使用的头部重量是实际重量$\prod_v\ell_{K_h}(|L_{v,j}v(P_j)|^{-1})$和有限重量$I(P_j)^{K_h/2}\mathbf 1_{P_j\in\mathcal O_E}$的$j<i$的乘积，其中$P_j=\prod_{a\le j}p_a$和$L_{v,j}=\prod_{a\le j}l_{v,a}$。

统一在$v$、$\log|v(\varpi)|=O(\log x)$。事实上，$\Phi_{N_1}(z)=\Phi_{R_0}(z^{N_1/R_0})$对应$R_0=\operatorname{rad}(N_1)$，并且$\Phi'_{R_0}$在其根处的绝对值有界于上方且远离零，因为$R_0$是固定的。因此$\log|\kappa_v|=G+O(\log x)$。选择$N$为大$x$给出$N^{-1}\le l_{v,i}\le b^{-m/2}$，使用$\overline w=(1+o(1))\log b$。特别是$c_i\ge1$。在非零频率处，$v(y)$的实数系数的逆绝对值在傅里叶和中为$|\kappa_v|l_{v,i}/g$，对于不等主元而言为$l_{v,i}/g$。两者都以$X_v=|\kappa_v|^{m-1}/(gN)\le1$为界。根据$\prod_v|v(\varpi)|=\operatorname{rd}_E^f$和$g\ge b^{20}$，

$$
\sum_v\log X_v=f((m-1)G-\log N-\log g)
 \le -mf\overline w-\tfrac{25}{2}f\log b.
$$

又$|\log X_v|=O(m\log b)$。将[(119)](#grh-eq-weighted-frequency)与$B_0=1$和$x_v=X_v$一起应用。单个不等枢轴频率处的频率和和主频最多为$c_{\rm b}^f b^{O(fn^9)}\prod_v X_v^{K_*}$。

部分积$P_j$决定元组$p$。放弃它们之间的所有关系，将头和$H_i$与指数$K_h$的频率和$i$的乘积限制在一起。将[(119)](#grh-eq-weighted-frequency)与$x_v=L_{v,j}^{-1}$和$B_0=\max_v L_{v,j}^{-1}$一起使用。在积分$P_j$上，分母指数为1，$B_0\le N^i\le b^{30mi}$。因此$H_i^2\le b^{O(fn^9)}$，所以$c_i\ge1$允许[(118)](#grh-eq-iterated-poisson)中有一个共同的$\Gamma=b^{O(fn^9)}$。

对于紧对偶测量中的离散级数$d_v=\prod_{a<b}|\lambda_v(a)-\lambda_v(b)| /\prod_{a=0}^{r-1}a!$，前$k-1$个条目的差异贡献$\prod_{a=0}^{k-2}a!$。这些阶乘与$c_{\rm b}d_v$中的阶乘相消，留下$1/(k-1)!$和$\pi$的非正幂。最终条目内的$m$个差异最多为$mh$个，两个块之间的差异最多为$m(k-1)$个$w(v)+O(mh+N_1+k)$个。由于$w(v)$超过了$x$的每个固定幂，

$$
\log(c_{\rm b}^f d_\infty)
 \le m(k-1)f\overline w+o(fk\log b),
 \qquad d_\infty=\prod_v d_v .
$$

这里最后一个区块贡献$O(fm^2\log x)$。在$\prod_v X_v^k$中用$K_*$替换$k$需要花费$O(fmn^7\log b)=o(fk\log b)$。主常数和主常数有贡献$O(fn^9\log b)=o(fk\log b)$。因此[(118)](#grh-eq-iterated-poisson)中的误差因子除以$\prod_{a\le i}c_a$再乘以$d_\infty$后最多为$b^{-(25/2-o(1))fk}$。对于大的$x$，最多是$b^{-6kf-10}$。结论使用局部核界限和所述度量中的度公式。

<a id="grh-page-finite-cell"></a>

<a id="grh-sec-finite-cell-measures"></a>

### B.9 开胞腔的有限位测度

放$n=\varrho+1$。在本小节和下小节中，写下$A_f^0=\prod_{w\in S_f}E_w$，其中$S_f$在共轭下是闭合的，并且包含$g$以上的所有位置。我们可以将其放大，使所考虑的有限多个有理枢轴单元关闭$S_f$，并使格基积分的所有指定变化关闭$S_f$。在$A_f^0$上写下$R=\prod_{w\in S_f}\mathcal O_w$、$I(a)=\operatorname{md}(a)^{-1}$作为逆加性模量，并且

$$
D(a)=[R:R\cap a^{-1}R].
$$

$A_f^0$上的哈尔测度及其倾斜子空间给出了它们的整数环体积一。在有限格框架中，字符$\psi(z)=\psi_f(-z/\varpi)$与$z$扩展为零，对于该测度来说是自对偶的。事实上，$\varpi$产生了不同。局部整数环上的迹配对是满射的，在两个以上的地方也是如此，因为$E/E^+$在那里是无分支的。

使用[B.1](#grh-sec-open-cell-coordinates)节的分解，用$\lambda(H_0\cap K)=1$归一化$\theta_n=\lambda$； $K$是$S_f$处的整体稳定器。写下$\Theta_l=\theta_{\ge l}$和$\Theta=\Theta_0$。对于$a<\varrho$标量深度$u=\bar u$的同余球有$\eta_a$-质量$m_a(u)=\operatorname{md}(u)^{d_a+1/2}$；额外的一半来自倾斜坐标。那么$m_g=\prod_{a<\varrho}m_a(g)$就是$\mathsf U\cap K(g)$的质量。

对于$m_f=3n+2$和$k=\iota+2m_f+3$，较小的单模中间格与至少$m_f+1$个双曲平面具有整基础。残差轨迹配对提供了一个单位范数向量，其正交投影将其整体分割。固定环的单位是范数，因此重复分裂给出了对角单位基础和指示的双曲平面。在最后一层，由区分的确定向量和$z$跨越的平面具有通过其$z$坐标与$x$配对的各向同性向量，通过迹一构造。

对于这些具有内容$J$的平面的第一个坐标$u\in R^{m_f+1}$，可变互补坐标$v$最多给出密度$[R:J]$的范数项$\operatorname{Tr}(\bar u\cdot v)$。其图像为$\operatorname{Tr}(J)$，固定整数环中的索引最多为$[R:J]$。$u$的测量值最多为$[R:J]^{-m_f-1}$，给出统一范数密度界限$\zeta_R(m_f)=\sum_{J\ne0}[R:J]^{-m_f}$。这个论点适用于局部环的产物。

$\mathsf U\cap K$的质量为一，$[\mathsf U\cap K:\mathsf U\cap K_1]=1/m_g$的质量为$K_1=K(g)$。展开该子组后，留下$\Theta(\mathsf U K)$和$M(K)$。非空的最后稳定纤维是质量为一的$H_0\cap K$的陪集。通过稳定器平移从$K$点开始每个前面的商，其轨道点是积分的，因此放大到积分范数纤维最多花费$\zeta_R(m_f)$。相反，具有积分剩余坐标的单位枢轴的质量至少为$\mathop{\mathrm{vol}}(R^\times)$，并且在$K$中具有代表。对于最后一步，如果$u$与$h(u,x)$的$z$坐标和$\beta=h(u,e)\in R^\times$各向同性，则地图

$$
x\longmapsto x+u h(e-z,x)
   -\beta^{-1}\bigl(e-z+h(e-z,e)u\bigr)h(u,x)
$$

保留$h(e,e)=h(z,z)$的形式并将$e$发送至$z$。它的逆是幺模积分的。因此

<a id="grh-eq-finite-cell-haar"></a>

$$
\mathop{\mathrm{vol}}(R^\times)^n\le M(K)\le\zeta_R(m_f)^n\le 1+2^{-n}.
\tag{124}
$$

最后一次绑定使用$\zeta_R(s)\le\zeta_E(s)\le \zeta(s)^{[E:\mathbf Q]}$，$\log\zeta(s)\le2^{1-s}$用于$s\ge3$，$n[E:\mathbf Q]\le2^{2\varrho}$用于$m_f=n+2\varrho+4$。

将$K_1=K(g)$设在这个有限群中。为$u\in\mathsf U$和$x\in K_1$定义$\chi_g(ux)=\psi(g^{-1}\sigma(u))$，其他地方设置为零。这里$\sigma$是指定的简单根条目的总和。对于$K_1\subset Z\subset K$，定义

$$
W_Z(y)_a=\chi_g(ya^{-1}),\quad a\in K_1\backslash Z,
 \qquad
 R_Z=\frac{M(Z)M(K_1)}{m_g^2}.
$$

$\mathsf U\cap K_1$上的特征是微不足道的，因此这些公式与代表的选择无关。以下恒等式中的阶段是在同一同余陪集上乘以$\chi_g(uy)$和$\chi_g(uyx)$：

<a id="grh-eq-finite-cell-phase-pair"></a>

$$
m_g\langle W_Z(y),W_Z(yx)\rangle
   =\int_{\mathsf U}1_Z(uy)\chi_g(uyx(uy)^{-1})\,du .
\tag{125}
$$

我们认为厄米配对在第二个参数中是线性的。每个公共非零坐标在右侧贡献一个陪集$\mathsf U\cap K_1$。写$P_Z=\iint|\langle W_Z(y),W_Z(y')\rangle|^2\,d\Theta(y)\,d\Theta(y')$。对于固定$y$和$u_0y\in K$，内积消失，除非$y'\in\mathsf U K_1u_0y$。那组单能陪集有测度$M(K_1)/m_g$。另外，$m_g|\langle W_Z(y),W_Z(y')\rangle|\le\int_{\mathsf U}1_Z(uy)\,du\le1$。平方和展开一次给出

<a id="grh-eq-finite-cell-pairing-norm"></a>

$$
m_g P_Z\le R_Z .
\tag{126}
$$

<a id="grh-sec-finite-cell-fourier"></a>

### B.10 有限位傅里叶估计

将[(116)](#grh-eq-open-cell-floor-form)与$V=W_Z$结合使用。其头部系数写为$\gamma_j(p,q)$，$K_l^\Delta$写为$k_l^\Delta$，其中$\Delta=w_q^{-1}w_p$。对于$\phi=1$或$\phi(s)=\psi(\xi h(e_j,s e_j))$输入

<a id="grh-eq-finite-cell-form"></a>

$$
\mathcal I_j(p,q;\phi)=\mathcal I_j^{\rm loc}(p,q;\phi).
\tag{127}
$$

只有前$j$对进行对角线变化$\Delta$。写$k^\Delta(y,y')=\langle W_Z(y),W_Z(\Delta y')\rangle$。

我们在深度$\alpha$和$\alpha=\bar\alpha\in R\cap(A_f^0)^\times$中给出这些积分的估计。大小$i$表示每个条目中的$\alpha^{-i}R$和$L_\alpha=2/\operatorname{md}(\alpha)$的成员资格。该深度处的两个头具有所有尺寸为一的初始乘积的倒数。在形式的支持上，$x$属于$\mathsf U$乘以$K_1$的共轭。写$B_x=(x-1)/g$。对于一对$(y,yx)$，设$\mathfrak a_a(y,x)$是矢量$u$的$e_a^*$-坐标的理想值，其中早期的双坐标为零，这样

$$
y^{-1}u\in R^r,\qquad
          y^{-1}u-(yx)^{-1}u\in gR^r .
$$

理想是紧凑开放的。设$s_0=\iota-(3n+2+m_f)$和$P_l(y,x)=\prod_{a<l}\mathop{\mathrm{vol}}(\mathfrak a_a(y,x))^{s_0}$。对于任一配对$k$，非负函数$Z_j(k;x)$是$j\le l\le\varrho$的总和

$$
\int P_l(y,x)|k_{l+1}(y,yx)|^2
           \ d(\theta_l*\cdots*\theta_0)(y).
$$

套装

$$
\mathcal D_j(x)=
 L_\alpha^{3\cdot10^6n^3}
 \prod_{a<j}m_a(p_a^{-1})^2
 Z_0(k^1;x)Z_j(k^\Delta;x).
$$

在$\mathcal I_j$的绝对值上界中，表示$y,\sigma,\tau$对$F(x)$积分后得到的被积函数，因此上界为$\gamma_j\int F\,dM$。未加权的主函数是通过将绝对值放入所有这三个积分中获得的。

我们使用以下三个估计。第一次在第二个深度$\alpha'$中取$B_x$尺寸的一个。对于第二个假设，在未加权的大调中的每个贡献对中，一些理想的$\mathfrak a_a$和$a\ge j$的音量最多为$v^2$，$v<1$。对于第三个假设$k\ge t+10^8n^4$。

<a id="grh-eq-finite-cell-weighted-l2"></a>

$$
\begin{aligned}
\gamma_j\int F(x)\,dM(x)&\le
   e R_Z L_\alpha^{1500000n^3+1}L_{\alpha'}^{50000n^2}
   &&\text{若 } F^2\le e^2\mathcal D_j ,
\end{aligned}
\tag{128}
$$

<a id="grh-eq-finite-cell-floor-cap"></a>

$$
\begin{aligned}
F^2&\le v^{2s_0}L_\alpha^{19998n}\mathcal D_j
   &&\text{对截断上界函数},
\end{aligned}
\tag{129}
$$

<a id="grh-eq-finite-cell-shell"></a>

$$
\begin{aligned}
\gamma_j\int F\,dM &\le
    e^t R_Z L_\alpha^{10^9n^4}
   &&\text{若 }F^2\le e^{2s_0}\mathcal D_j,
                         \quad 0<e\le1 .
\end{aligned}
\tag{130}
$$

在[(130)](#grh-eq-finite-cell-shell)中，$F$也受到未加权的大调的限制。当$e=1$时，该界限不加上限。

近对条件包含正交秩-$\iota$空间的饱和子格$Y$，其秩至少为$\iota-3\varrho$，允许为早期的双坐标添加$\varrho$个方程。把$x=h^{-1}uhk_1$写成$u\in\mathsf U$、$k_1\in K_1$，让$B$包含这个坐标空间。在$y_0\in K$处强制$hy_0^{-1}Bw$的双块和$(u^{-1}-1)hy_0^{-1}Bw$的第一个块消失。这些最多是$2\varrho$个方程。前者杀死了单能差异的剩余块，所以$(y_0x)^{-1}Bw=k_1^{-1}y_0^{-1}Bw$。将它们的核与$R^\iota$相交得到一个直接被加数。

在正交坐标$u_0$中，$Y^*u_0$生成的理想值位于$\mathfrak a_a$中作为反权重。对于正权重，下限值$c$给出$cu_0$与$Y$的整数配对，因为$h(z_1,z'_1)\equiv h(z_2,z'_2)\pmod g$对于两个整数紧密对。地板理想体积受内容体积的倒数限制。在扩展$Y$的积分基中，内容理想$J$在单位尺度上的概率最多为$[R:J]^{-\mathop{\mathrm{rank}}Y}$。内容索引在尺寸$i$处对$s_0$次方的积分最多为

$$
\zeta_R(\mathop{\mathrm{rank}}Y-s_0)\operatorname{md}(\alpha)^{-i(\iota-s_0)},
 \qquad \mathop{\mathrm{rank}}Y-s_0\ge m_f+5.
$$

积分互补坐标后，尺寸为$i$的正交坐标之上的常模纤维上的质量最多为$L_\alpha^{99n(i+6)}$。这是[(124)](#grh-eq-finite-cell-haar)的双曲对密度计算，减去每个非空缩放纤维中的一个点。对于体积测量，计算剩余的坐标。 Gram 和逆基矩阵在大小索引中最多花费四。对于超过$\theta_a$满足$\mathsf Q_{a+1}K$的逆权重，从应用框矩阵和逆框矩阵到步骤的固定向量，大小索引最多为7。因此，这个积分成本$L_\alpha^{10^4n}$，在左$\mathsf Q_{a+1}$-陪集下保持不变。

在$u_a(v,\beta)-1$一栏的$e_a^*$处，坐标$v,\beta-\tau_0 h(v,v)$，$\tau_0+\bar\tau_0=1$，不受早期单能的影响。这是[(115)](#grh-eq-real-heis)的斜交光纤起源的整体选择。如果除以$u$的列大小为$i$，则设置$v=uv'$。通过减去公共光纤中的两个斜坐标，质量因子为$m_a(u)$，斜光纤损耗最多为$L_\alpha^{i+2}$。在分割对中，$u$的两个分量的较大估值将偏斜模量限制为$\operatorname{md}(u)^{1/2}$；在非分裂位置，模数正是这个值。对于壳上的正重量，差异

$$
g^{-1}\bigl(y_0x(y_0x')^{-1}-1\bigr)
       =y_0(B_x-B_{x'})(y_0x')^{-1}
$$

大小最多为十四。前一等级、光纤和偏斜边界将在一步中花费$m_a(g)L_{\alpha'}^{4600n}$。

Weyl 更改后，单能柱按 $-1/\bar p_a$ 缩放。由第一个 $a$ 双行和另外一行给出的头列 $0,\ldots,a$ 和行中的次要值是 $(p_0\cdots p_a)$ 乘以帧变化的最后一个双列的相应条目。早期的列具有三角形行列式一。两个盒子代表那些未成年人的尺寸最多为$9n$。然后，头部假设使用连续的前导小数按大小 $10n$ 界定列 $p_a$ 和 $p_a^{-1}$。将逆内容权重积分到每个这样的缩放单能列中。两个盒子和偏斜积分每步的指数成本最多为 $2\cdot99n(20n+10)+20n+2$。迭代 $\eta_{<j}$ 将逆 $P_j$ 权重积分限制为 $L_\alpha^{10^6n^3}\prod_{a<j}m_a(p_a^{-1})$。其他因素由 $\mathsf Q_j$ 固定。

对于上限估计，令$B_l(y)$为$l$中剩余加权平方的总和，并针对$\theta_l$进行第一次积分。它的两个术语是当前的$P_l|k_{l+1}|^2$和延续的$B_{l+1}$。在 Cauchy--Schwarz 之前插入$P_l^{1/2}P_l^{-1/2}$。在第一层封顶楼层，比例$P_{l+1}/P_l=\mathop{\mathrm{vol}}(\mathfrak a_l)^{s_0}$在正方形中给出$v^{2s_0}$。否则使用延拓并积分逆权重，在平方估计中最多给出$L_\alpha^{10^4n\varrho}$。其他配对使用普通地板质量，在平方之前最多花费$L_\alpha^{9999n}$。在$M_j$上的乘积中，将每个$B_j$与另一边的逆$P_j$配对，作者：Cauchy--Schwarz。两个逆积分给出了$m_a(p_a^{-1})$因子和拟合，以及$L_\alpha^{3\cdot10^6 n^3}$和$\mathcal D_j$中的上限损失。这就证明了[(129)](#grh-eq-finite-cell-floor-cap)。

要积分$Z_j$，请将被加数$l$中的$yx$更改为$y'$，然后分解$M=\eta_{<l}*\rho_l$。$k_{l+1}$的模数在这种单能平移下是不变的，因此整合正权重的成本$\prod_{a<l}m_a(g)L_{\alpha'}^{4600n}$。幸存的正方形仅限于与壳相交的$\eta_{<l}$-陪集。使用$\rho_l=\eta_l*\rho_{l+1}$比较连续的方块。下一个稳定器的共轭将海森堡矢量与其轨道点配对。因此，标度为$g$的正交坐标系中的 Plancherel 会删除频率$g^{-1}$。对于一般频率$\xi$、尺度$u$、轨道大小$i+6$和相对列大小$j'$，约束成本$m_l(u)L_{\alpha'}^{100n(i+j'+31)}I(\xi u)^\iota$。事实上，柯西-施瓦茨之后的补充纤维成本是$L_{\alpha'}^{99n(j'+6)}$和$L_{\alpha'}^{99n(i+12)}$，以及倾斜成本$L_{\alpha'}^{j'+2}$。这里$i=1$和$j'\le14$，所以每一步花费$m_l(g)L_{\alpha'}^{4600n}$。最后一个稳定器最多贡献一个。对最多$n$个指数求和得出

$$
\int Z_j(k;x)\,dM(x)
 \le L_{\alpha'}^{50000n^2}m_g
      \iint |k(y,y')|^2\,d\Theta(y)\,d\Theta(y').
$$

对于扭曲配对，由外尔密度$\operatorname{md}(c)^{d_a}\,dc$可知，$y'\mapsto\Delta y'$引入因子$\prod_{a<j}\operatorname{md}(p_a/q_a)^{d_a+1}$。取平方根后，归一化为

$$
\gamma_j(p,q)\prod_{a<j}m_a(p_a^{-1})
       \prod_{a<j}\operatorname{md}(p_a/q_a)^{(d_a+1)/2}
      =\operatorname{md}\biggl(\prod_{a<j}q_a\biggr)^{-1/2}
      \le L_\alpha.
$$

柯西-施瓦茨在两个平方积分中，与[(126)](#grh-eq-finite-cell-pairing-norm)一起，现证明[(128)](#grh-eq-finite-cell-weighted-l2)。

为了对壳求和，令$J=cR$为$(1,B_x)$项的理想分母。其模数为$\operatorname{md}(c)=[R:J]^{-1}$。使用$\alpha'=c\bar c$，所以$L_{\alpha'}=2\operatorname{md}(c)^{-2}$。如果$d_a$在$a\ge j$层生成一个非零对的理想层，则输入$D_0=\prod_{a\ge j}d_a$。近对条件和两个头给出

$$
(\alpha^{10n+1}D_0\bar D_0)^{99n} B_x
                              \in M_r(R).
\tag{*}
$$

在此 shell 计算中，当$j>0$时，$g^{-1}$的条目大小为 1。要检查$(*)$，请使用公共非零坐标$W_Z$，在同一同余陪集中选择该对中两个成员的单能平移。对于$j$之前的每个双列，使用以头小数为界的平移列进行计算。对于后面的列，选择一个接近对向量，其中先前的对偶条目为零和当前条目$d_a$。将此向量除以$d_a$。在深度$\alpha^{10n+1}D_0\bar D_0$中，所有这些向量及其在两个单能函数之差除以$g$下的图像的大小最多为六。事实上，第一行使用头估计并乘以$g^{-1}$，而对于最后一行，向量上的差异是其紧密对差异和两个盒矩阵的差异除以$g$的总和。单能差异的中间块和对偶块在非对偶柱上消失。减去三角对偶向量中较早的行，然后使用酉伴随来恢复其他非对偶列，按大小限制相对单能差$6+4+(2\cdot6+8)\varrho$。乘以盒子矩阵并加上它们的相对差仍然最多给出大小$99n$。这是$(*)$。

取$v^{400n^2}=\operatorname{md}(c) L_\alpha^{(10n+1)99n}$。如果$v<1$，等式$(*)$迫使一些地板体积最多为$v^2$。否则$\prod_{a\ge j}\operatorname{md}(d_a)^{198n} >v^{396n^2}\ge v^{400n^2}$，与理想的最小分母不相容。因此[(129)](#grh-eq-finite-cell-floor-cap)与所述$v$一起适用于该外壳。将其与假定的上限相结合，最多可将[(128)](#grh-eq-finite-cell-weighted-l2)中的$e$替换为$L_\alpha^{9999n}\min(1,e,v)^{s_0}$。从$s_0\ge t+400n^2\cdot200000n^2$开始，这最多是

$$
e^t L_\alpha^{9999n+(10n+1)99n\cdot200000n^2}
           \operatorname{md}(c)^{200000n^2}.
$$

消耗$L_{\alpha'}^{50000n^2}$后，$\operatorname{md}(c)$的剩余电量为$100000n^2$。理想的总和至多为二，并且$L_\alpha$的所有幂，包括因子二，都以$10^9n^4$为界。这就证明了[(130)](#grh-eq-finite-cell-shell)。

傅里叶损失出现在相同的正交坐标空间上。对于[(127)](#grh-eq-finite-cell-form)中的加性因子，其相位是$\sigma^{-1}e_j$和$\tau^{-1}e_j$的配对。在$G^{(j)}$中选择一个共同代表与方框进行两次比较。前面的头柱计算和三角形替换给出两个盒子代表的尺寸最多为$60n^2$和$99n^2$。轨道向量的大小最多还有六个，因此它们的配对的大小最多为$200n^2$。固定补坐标并在第二个向量的正交坐标中应用 Plancherel。通过柯西-施瓦茨对互补坐标进行积分，对于大小为$200n^2$的所有$z$，给出一个平方因子$I(\eta)^\iota$（如果$\psi(\eta z)=\psi(\xi z)$）。两个框中的纤维成本以$L_\alpha^{99n(60n^2+12)+99n(99n^2+12)}$为界，其余部分与给出$\mathcal D_j$的两个逆权重积分相同。因此绝对被积函数满足$F^2\le I(\eta)^\iota\mathcal D_j$。

如果两个头在最后一个条目$j=a+1$中不同，则未加权形式与

$$
\xi=g^{-1}(p_a^{-1}-q_a^{-1}).
$$

事实上，$\Delta=w_q^{-1}w_p$将该步骤中的单根条目缩放$p_a/q_a$，并且该根上的两个相位系数的差是$-\xi p_a$。较早的头因子固定步骤的根组。在海森堡积分中使用标度$p_a^{-1}$，所以测得的频率为$-\xi$。列估计产生相同的纤维绑定，并且因子$m_a(p_a^{-1})$是$\mathcal D_j$中此步骤的因子。因此，这是对最后一个头条目不同后实际未加权积分的估计。在两次傅里叶计算中，当$e=\min(1,\sqrt{I(\eta)})<1$时，从$s_0\le\iota$开始有$F^2\le e^{2s_0}\mathcal D_j$。

对于任一计算，非零主数迫使所有头部决定因素$P_l=\prod_{a<l}p_a$和$Q_l=\prod_{a<l}q_a$在$S_f$处积分。它们是相应积分位置的前导辅音，如在头列计算中一样。输入$B_p=\prod_{l\le j}P_l$、$B_q=\prod_{l\le j}Q_l$、$\alpha=g B_p B_q\overline{B_p B_q}$。这使得两个头部和$g^{-1}$达到所需的深度。头部重量为

$$
H_j(p)=\prod_{l=1}^j I(P_l)^{K_h/2}1_{R}(P_l),
 \qquad K_h=n^6.
$$

在直接傅里叶估计中令$B_0=\alpha^{200n^2}$。在每个局部因子处，如果$\xi/B_0$在那里是非整数，则令$\eta=\xi$，否则令$\eta=B_0$。然后人物们就$B_0^{-1}R$和$\xi/\eta\in R$达成一致。另外，$w=B_0/\eta$和$\xi w$也在$R$中。在不等头的情况下使用$\eta=\xi$和$w=B_0$，因为头部约束确保$B_0\xi\in R$。在这两种情况下

$$
\min(1,I(\eta))\le \operatorname{md}(w)
                            \operatorname{md}(B_0^{-1}),
      \qquad I(\eta)\le I(\xi).
$$

应用[(130)](#grh-eq-finite-cell-shell)和指数$t+12$和$t=K_*=k-n^7$。由于$w$清除了$\xi$、$\operatorname{md}(w)\le D(\xi)^{-1}$的分母。这给出$I(\xi)^{K_*/2}/D(\xi)^6$。剩余深度成本最多为$L_\alpha^{2\cdot10^9n^4}$。对于$4E\le K_h$，

$$
L_\alpha^E
 \le (2/\operatorname{md}(g))^{K_h}H_j(p)H_j(q),
$$

由$\alpha$的公式。这里$n^6\ge8\cdot10^9n^4$和$(2/\operatorname{md}(g))^{K_h}\le b^{fn^9}$，从$\operatorname{md}(g)=g^{-2f}$和$g\le b^{23}$开始。因此在这两种情况下

<a id="grh-eq-finite-cell-frequency"></a>

$$
|\mathcal I_j|
       \le R_Z\,\frac{b^{fn^9}I(\xi)^{K_*/2}}{D(\xi)^6}
                      H_j(p)H_j(q).
\tag{131}
$$

用$e=1$进行的壳估计限制了绝对主数并证明积分阶数的变化是合理的。

<a id="grh-sec-finite-cell-bottom"></a>

### B.11 标记向量的底项

在上面的措施$M$中让

$$
\mathcal K(Z)=\int\left|\int_Z\chi_g(yxy^{-1})\,dM(y)\right|^2
                                                        dM(x),
 \qquad v_0=\mathop{\mathrm{vol}}(R\setminus R^\times).
$$

根据正态性和$K_1$上的$\chi_g$的值，$x\in K_1$上的积分正好是$M(Z)^2M(K_1)$。对于$x\notin K_1$，我们声称每个非零未扭曲内核对都满足一个其理想体积至多$e_0=\min(v_0,1/2)$的底线。

为了证明该主张，取$u,v\in\mathsf U$，使得$A=uy$、$B=vyx$位于$K$和$A\equiv B\pmod g$中，并使用$W_Z$中的公共非零坐标。第$a$个下层值位于$R$中，因为乘以$u$保留了较早的双零和第$a$个坐标，并将近对向量带入$R^r$中。如果理想不包含单位，那么它包含在$R\setminus R^\times$中并且索引至少为2。如果所有楼层理想都包含单位，则将每个向量归一化以获得所需的双项向量。乘以$u$后，这些向量给出一个完整的三角形双框架$w_a$

$$
(V-1)w_a\in gR^r,
                   \qquad V=vu^{-1}.
$$

这就是近对同余和$A\equiv B\pmod g$。向量$Vw_a$是另一个积分三角对偶坐标系，$(V^{-1}-1)Vw_a$位于$gR^r$之上。$V-1$和$V^{-1}-1$中间和最后的块行消失在非对偶列上。通过两个三角框的回代使得这些行可以被$g$整除。单模格拉姆矩阵$J$的伴随恒等式$V^{-1}-1=J^{-1}(V-1)^*J$恢复了剩余的非对偶列。第一帧中的最后一个替换使得剩余的双列也可整除。接下来是$V\in K_1$，然后是$x=A^{-1}V^{-1}B\in K_1$。这证明了这一说法。

共轭平均值是$m_g k_0^1(1,x)$乘[(125)](#grh-eq-finite-cell-phase-pair)和哈尔崩解。刚刚证明的上限，柯西-施瓦茨在第一层上限，给出$1_{G\setminus K_1}|k_0^1(1,x)|^4\le e_0^{2s_0}\mathcal D_0(x)$。在深度$1$处使用[(130)](#grh-eq-finite-cell-shell)，其中$L_\alpha=2$，指数为$t+1+n+10^9n^4$。当$k\ge t+10^{10}n^4$这产生

$$
\int_{G\setminus K_1}|k_0^1(1,x)|^2\,dM(x)
    \le R_Z e_0^{t+1+n+10^9n^4}2^{10^9n^4}
    \le R_Z v_0^{t+1}2^{-n}.
$$

结合$K_1$上的精确积分可得

<a id="grh-eq-finite-cell-conjugacy"></a>

$$
\mathcal K(Z)\le M(Z)M(K_1)
                   \bigl(M(Z)+2^{-n}v_0^{t+1}\bigr).
\tag{132}
$$

对于每对位置$w,\bar w$和$w\in\Sigma$，取$K$的子群，固定给定的非零残差向量在规定的动作中。在$\bar w$处，这是逆伴随动作。在其他地方取全部$K$，并将所得产物称为$Z$。它包含$\Omega_\Sigma$中每个残差元素的投影。在标记对中，减少量为$\mathrm{GL}_r(\mathbf F_{g_0})$。因此$M(Z)/M(K)=(g_0^r-1)^{-1}$在该因子上，通过非零向量的传递性。还有$v_0\le 2/g_0\le b^{-9}$，[(124)](#grh-eq-finite-cell-haar)给出$M(K)\ge2^{-n}$。使用$t=k-10^{10}n^4$，[(132)](#grh-eq-finite-cell-conjugacy)中的两个贡献除以$M(K)$，分别最多为$\tfrac12 b^{-6k}$、$g_0\ge b^{10}$、$r>k$以及$k/n^9$的常设下限。下限$\mathcal K(K)\ge M(K)^2M(K_1)$由$K_1$上的积分得出。因此，标记对上的不等式是

$$
\frac{\mathcal K(Z)}{M(Z)}
         \le b^{-6k}\frac{\mathcal K(K)}{M(K)} .
$$

由于字符和 Haar 积分因子，位置对上的乘积与$b^{-6k|\Sigma|}$具有相同的不等式。一对中哈尔测度的任何公共标量都会从该比较中取消。对于完全有限的$K$，在[(132)](#grh-eq-finite-cell-conjugacy)和[(124)](#grh-eq-finite-cell-haar)中使用$t=0$。自$2^{1-n}\le b^{-6}$以来，归一化底项满足

<a id="grh-eq-finite-cell-bottom"></a>

$$
\frac{\mathcal I_0(1)}{R_Z}
       =\frac{\mathcal K(Z)}{M(Z)M(K_1)}
       \le (1+b^{-6})b^{-6k|\Sigma|}.
\tag{133}
$$

与$Z=K$相同的共轭估计，仅在标记位置对处，是附录[C](#grh-app-local)中用于共轭平均值的界限。

<a id="grh-sec-finite-cell-packets"></a>

### B.12 顶层核与属平均

取[B.1](#grh-sec-open-cell-coordinates)节的$C_p(l)$与$V=W_Z$的相关性，与$M^{\rm top}=M^{\rm mid}=\lambda*\theta_\varrho$。设$L$是$A_f^0$的紧开加法子群。具有共同最后条目$t$的头的顶部有限内核是

$$
J_n(p,q;t,L)=\frac{1}{R_Z\mathop{\mathrm{vol}}(L)}
       \int_{h(z,l^{-1}z)-t\in L}
          \langle C_p(l),C_q(l)\rangle\,dM^{\rm top}(l).
$$

它是此类头上的半正定矩阵。在定义相关性中，两个参数属于$\mathsf U K$，并且区别在于完整的 Weyl 元素和中间群元素。前导次边界和三角形替换将$y$统一限制为$p$附近头的紧凑集。$K_1$下的右不变性给出了$C_p(l)$附近头部的局部恒定性和$l$的小右平移，在$l$中一致。与开板条件一起，这也保证了顶部内核的连续性。

对于$j\le\varrho$，输入$J_j=\mathcal I_j(p,q;1)/R_Z$。第[B.1](#grh-sec-open-cell-coordinates)节的共同枢轴恒等式适用于这些形式。在最后一个中，平板平均值将傅里叶积分乘以$\mathop{\mathrm{vol}}(L)^{-1}\int_L\psi(-\xi u)\,du$，模数最多为1，在$\xi=0$处等于1。这两个相关变量仅限于刚刚描述的全头紧凑集，并且连续的地板质量边界给出了绝对可积性。与[(131)](#grh-eq-finite-cell-frequency)和[(133)](#grh-eq-finite-cell-bottom)一起给出[(118)](#grh-eq-iterated-poisson)的有限因子。

我们记录对有理数据包的有限总和的锐估计。将$t\in E^\times$与$|v(t)|>N$固定在无穷位处，并写入

$$
\beta=(t\bar t-N^2)/N,\qquad
        G_t=\prod_{v\in\Phi}(|v(t)|^2-N^2)^{k-1}.
$$

对于属平均值，假设有限多对$(c,y)$和$y\in E^k$的范数$\beta$，以及$h_c^{-1}y$对$S_f$的积分，被分配较低的权重$a_{c,y}\ge0$。当$S_f$处相应范数$-N$向量的邻域（被$H_0\cap K_1$饱和）对于被积分的非负函数具有至少$a_{c,y}$的值时，权重有效。此功能用$F$表示。取这些饱和紧开邻域上的权重最大值给出一个不变的紧支持局部常数函数$0\le\Psi\le F$。

我们使用 Weil 的单向量属恒等式作为收敛范围$k>2$中$E^k$的范数形式，在厄米类型（I$_2$）和$\epsilon=1/2$\[[42](#grh-bib-weilsiegel), §52, Theorem 5 and §44, Theorem 2\]的情况下。群是确定的，所以阿代尔的商是紧的。实际的列层级是$H_0$中$K_1$的倒像。它的类稳定器是微不足道的。事实上它们是有限的，并且在分裂标记处，根据$1+g_0 M_k(\mathbf Z_{g_0})$的对数，$\mathrm{GL}_k(\mathbf Z_{g_0})$的约简核没有挠率。因此概率哈尔测度的属积分是$\#\{c\}$类的平均值。

该恒等式中标准纤维的度量是$E^k$上的相加体积除以$E^+$上的相加体积的商。在无限坐标中，欧几里得体积在范数$v(\beta)>0$的纤维上引起的测度，作为相对于范数变量的密度，是$\pi^k v(\beta)^{k-1}/(k-1)!$。可以使用径向高斯作为无限测试并取消该光纤上的恒定值。在$E^k$上的有限坐标中给出整数环体积一，公因子$v_E^k$如附录[B](#grh-app-poisson)。使用第一卷来了解共轭固定傅里叶变量中的逆差。对余体积的傅里叶对偶-$E^+$上的一个加法测量给出了反不同质量$|D_{E^+}|^{1/2}=|D_E|^{1/4}$。这就是纤维配方中的公因数$|D_E|^{1/4}$。此式中的字符为$\psi_f(a(Q(y)-\beta)/2)$和$a=\bar a$、$Q(y)=\sum_i y_i\bar y_i$。这是$E^+$的迹特征，因为两个共轭贡献相等。

我们将有限密度的乘积限制在$S_f$之外。其余地方使用整向量检验。如果$J_a$是整数环上配对$(u,v)\mapsto\psi_f(a\bar u v)$的理想零化子，两个向量的差分给出

$$
\left|\int_{\mathcal O} \psi_f(a y\bar y/2)\,dy\right|
                                  \le[\mathcal O:J_a]^{-1/2}.
$$

事实上，代入$y'=y-u$后，$y$中的积分为零，除非$u\in J_a$。对于规定的理想$J$，（a）最多位于实数逆异的$[\mathcal O:J]$个陪集中，由$\mathcal O/J$上的字符表示。因此，通过对$S_f$支持的理想求和，$k$自变量中的绝对傅里叶积分以$\zeta_E(m_f)\le1+2^{-n}$为界。这里$k\ge 2(m_f+1)$，这个论证也建立了密度积分的绝对收敛。

在 $S_f$ 处，在标准中间坐标中写一个点为 $(y,-\tau/N)$，因此 $h(z,e)=\tau$ 和 $Q(y)=\tau\bar\tau/N-N$ 在 $-N$ 二次曲面上。对积分中间坐标的更改将一个正向量替换为 $\bar\pi^{-1}e+N^{-1}z$ 和 $\pi\bar\pi=N$。其逆基矩阵具有行列式 $\bar\pi$。$(y,\tau)$（包括$-\tau/N$）中的完整雅可比行列式是$\operatorname{md}(\bar\pi/N)=\operatorname{md}(\pi)^{-1}$。范数变量不会因基数变化而改变，因此相同的因子适用于面积密度。特别地，$\Psi$ 的板积分等于 $\operatorname{md}(\pi)^{-1}$ 乘以 $\Psi$ 测试的标准光纤在 $y$ 坐标中的 $\tau\in t+L$ 上的积分。根据非零范数纤维上的隐函数定理和紧支撑，后者的纤维积分对于 $\tau$ 在 $t$ 附近是连续的。这里 $\operatorname{md}(\pi)=N^{-f}$，因为 $\pi$ 是 $S_f$ 和 $\pi\bar\pi=N$ 的积分单元。在选择足够小的 $L$ 时，用其邻域平均值替换 $t$ 处光纤的损耗可以通过严格不等式 $1+2^{-n}<1+b^{-6}$ 来吸收。我们得到

<a id="grh-eq-finite-cell-genus"></a>

$$
\sum_{c,y}a_{c,y}\mathop{\mathrm{vol}}(L)
     \le (1+b^{-6})\#\{c\}\,c_* G_t
         \int_{h(z,e)-t\in L}F(e)\,d\theta_\varrho(e),
\tag{134}
$$

其中$c_*=(\pi^k/((k-1)!N^k))^f |D_E|^{1/4}v_E^k$。这里的积分中$\theta_\varrho$表示它向二次方程的推进。$N$的力量来自无穷远的$\beta_v^{k-1}$和$S_f$的$\operatorname{md}(\pi)$。

将[(134)](#grh-eq-finite-cell-genus)应用于第[B.1](#grh-sec-open-cell-coordinates)部分的非退化数据包$w_p\sigma$。他们的最后一项$t=h(z,\sigma z)$满足$|v(t)|>N$。将此包的截幅与规定头$p$、左、右班$c,c'$、减$\bar k_i$写为$\mathcal A_i(p)$，并在左班格中用左单能平移积分关$S_f$。取有限多个具有公共$t=h(z,\sigma_i z)$的不同数据包。放大$S_f$，使得$h_c^{-1}w_p\sigma_i h_{c'}$对于所考虑的有限头集而言是对$S_f$的积分。假设$k_{i,S_f}\in Z$为减少的提升。只要$\bar k_i$出现在$\Omega_\Sigma$中就足够了。

放$l_i=(h_c^{-1}\sigma_i h_{c'})_{S_f}^{-1}$。对于每个$b\in K_1\backslash Z$，都有一个唯一的$a$和$ab^{-1}\equiv k_i\pmod{K_1}$。$C_p(l_i)$的坐标$(a,b)$是$\gamma_\varrho(p,1)$倍

$$
\int \chi_g(x)
   \overline{\chi_g((h_c^{-1}w_p\sigma_i h_{c'})_{S_f}^{-1}
                              x k_{i,S_f})}\,dM(x).
$$

这是定义相关性中的替换$y=xa$。将该坐标乘以$w_p\sigma_i$处的阿基米德割贝塞尔相关性。结果是$\gamma_\varrho(p,1)M(K_1)\mathcal A_i(p)$。要看到这一点，请在实积分上插入单位的两个类单能分区。在有限点$x$，每个非零相位都在其自己的类中的单能平移上固定了一个全等条件。左边的条件是$h_c^{-1}u h_c x\in K_1$。右一项同样适用于$(h_c^{-1}w_p\sigma_i h_{c'})^{-1}x k_i$。将两个同余相乘得到$uw_p\sigma_i v^{-1}$的原始约简。有限单能所需的有理平移通过加法近似存在于[(120)](#grh-eq-unipotent-covolume)的连续自由行和斜坐标中。乘积两边的因子使用相同的单根字符，由乘积公式换成$\psi_E$，所以相位抵消。每个幸存的第一同余都贡献一个质量陪集$M(K_1)$。

对于给定的半正定矩阵$R_{pq}$，定义$e=l^{-1}z$上的纤维函数为

$$
F(e)=\int_{H_0}\sum_{a,b}\sum_{p,q}R_{pq}
    \overline{C_p(hl)_{a,b}}C_q(hl)_{a,b}\,d\lambda(h).
$$

根据 $H_0$ 上的 Haar 不变性，它是非负的且与提升 $l$ 无关。$F$ 在平板上的积分正是非归一化顶部内核的对应 Gram 组合。$\sigma_i z$ 的正坐标 $y_i$ 的范数为 $\beta$。向量$h_c^{-1}y_i$通过位置条件和基的积分变化对$S_f$进行积分。对于固定 $(c,y_i)$，局部二次曲面上的点 $l_i^{-1}z$ 一致。如果 $l_i l_{i'}^{-1}$ 位于 $K_1$ 中，则 $\sigma_i^{-1}\sigma_{i'}$ 位于 $H_0(E)$ 中，并且将两个右侧类代表以原始列级别为模共轭。这里需要 $S_f$ 的完整性，以便 $K_1$ 中的本地成员资格提供完整的 adel 成员资格。因此，正确的阶级同意，他们的稳定器是微不足道的力量 $\sigma_i=\sigma_{i'}$。当 $(a,b)$ 固定时，$k_i$ 的减少也一致。因此，对于每个坐标 $(a,b)$，光纤中 $H_0\cap K_1$ 的相应陪集是不相交的。他们的尺寸分别为 $\lambda(H_0\cap K_1)$。由于相关性在 $l_i$ 与 $H_0\cap K_1$ 的左乘下保持不变，因此它们给出了光纤中非负 Gram 二次形式的下界。边界在二次曲面上的点附近持续存在：使用轨道图的局部部分应用 $l_i$ 的常见小右平移，并在有限头上使用 $C_p$ 的局部恒定性。这给出了 [(134)](#grh-eq-finite-cell-genus) 中所需的邻域。

对于精确因子令$R_{pq}=\langle \rho_{p}B_{p,i},\rho_q B_{q,i}\rangle$，其中$B_{p,i}$是实数割相关，并假设这些 格拉姆 矩阵与给定$t$的中间矩阵$\sigma_i$无关。下面的实际应用程序仅使用这个 Gram 恒等式。若为$\rho_p\gamma_\varrho(p,1)=r_0\sqrt{G_t}$，则以上$(a,b)$项的贡献为$G_t M(K_1)^2 r_0^2\|\sum_p\mathcal A_i(p)\|^2$。对$b$求和并乘以稳定器测量得出系数

$$
\lambda(H_0\cap K_1)[Z:K_1]M(K_1)^2
           =\frac{R_Z}{|\overline{\mathsf S}|\,|\bar U|},
       \qquad |\bar U|=1/m_g .
$$

确实$\lambda(H_0\cap K_1)=1/|\bar H_0|$和$|\overline{\mathsf S}|=|\bar H_0||\bar U|$。对[(134)](#grh-eq-finite-cell-genus)中的纤维下界进行积分，并使用$J_n$中使用的相同分解，现在给出

<a id="grh-eq-finite-cell-packet"></a>

$$
r_0^2\sum_i\left\|\sum_p\mathcal A_i(p)\right\|^2
   \le (1+b^{-6})C_*\Re\sum_{p,q}R_{pq}J_n(p,q;t,L),
\tag{135}
$$

其中$C_*=|\overline{\mathsf S}|\,|\bar U|\,\#\{c\}\,c_*$。

<a id="grh-sec-finite-cell-energy"></a>

### B.13 能量中的有限位因子和实位因子

在$v$处写$B_v$为实贝塞尔坐标的数量，写$B_\infty=\prod_v B_v$，所以$d_c=\#\{c\}B_\infty$。把$V(j)=\prod_{a=1}^j 2\pi^a/(a-1)!$，归一化前的音量改为紧凑双哈尔测度。然后

$$
c_G=\frac{V(k)}{V(r)}
                      \frac{2\pi^k}{(k-1)!},\qquad
 F_{\rm sc}=\prod_{v,a\le\varrho}
                       l_{v,a}^{k+2(\varrho-a)},\qquad
 r_0=\frac{c_G^{f/2}}{B_\infty}\,
                \frac{F_{\rm sc}}{\prod_{v,a\le\varrho}l_{v,a}} .
$$

对于缩放枢轴$l_{v,a}v(p_a)$和$N^{-1}v(t)$，[(167)](#grh-eq-real-top-vector)中$v$处的因子为

$$
\frac{\sqrt{c_G}}{B_v}
 \bigl(|v(t)/N|^2-1\bigr)^{(k-1)/2}
           \prod_{a<\varrho}|l_{v,a}v(p_a)|^{d_a}.
$$

它在$v$上的乘积是[(135)](#grh-eq-finite-cell-packet)中的$\rho_p$。乘以 $\gamma_\varrho(p,1)$ 得到 $r_0\sqrt{G_t}$ 乘以 $S_f$ 单位 $p_a$ 上的乘积公式。格拉姆形式与最后一个枢轴 $t$ 的中间等距的选择无关，如 [(167)](#grh-eq-real-top-vector) 之后证明的那样。其转换、频率和底部为 [(168)](#grh-eq-real-pivot-recurrence) 、 [(166)](#grh-eq-real-band-bound) 和 [(169)](#grh-eq-real-band-bottom)。

我们首先验证质量归一化。$N$处放大格的稳定剂作用于对偶留数表示中的显着非零向量。[5](#grh-sec-hermitian-spaces)节确定了其与该向量的固定的定义一致性。每个$f$因素给出指数$N^k-1$。然后，标记的水平给出索引$|\bar H_0|$，与$N$处的条件无关。有了上面的平凡类稳定器，

$$
\#\{c\}=|\bar H_0|(N^k-1)^f M_k .
$$

使用维度$j+1$中范数一的整向量，可以从同一属同一性中读取两个连续标准质量的比率。轨道稳定器给出$j$维质量：一个积分范一向量从正交单位线分裂出来，它的补码是幺模的。根据上面的积分厄米基论证，所有局部单模补集都属于标准属。固定场的有限阿代尔的个反差上的积分正好贡献$v_E^{j+1}$。事实上，对于给定约定中的每个整向量来说，$(\langle x,x\rangle-1)/2$上的字符是微不足道的。补数在指数$2\varrho+5$处的理想和最多具有绝对积分$2^{-\varrho-1}$倍。确实$8f\le2^\varrho$和$j\ge4\varrho+12$； [(124)](#grh-eq-finite-cell-haar)之后的 zeta 论证适用。这给出了

$$
\log\frac{M_{j+1}}{M_j}
  = f\log\left(
        \frac{\operatorname{rd}_E^{j+1/2} j!}{(2\pi)^{j+1}}
           \right)+\delta_j,qquad
                         |\delta_j|\le2^{1-\varrho}.
$$

这里的所有界限都保持在所选的尺度上，因为$f$是$x$中的多项式，并且$\varrho$至少以正常数乘以$x^{1/2}$的形式增长。

对于$c_a=v_E/(\prod_v l_{v,a}^2)$和$E_0=d_c^2/(d_\infty M_r)$，在[(135)](#grh-eq-finite-cell-packet)中插入[(120)](#grh-eq-unipotent-covolume)和$C_*$的公式。与$d_U=\varrho(k+\varrho)$的商是

$$
\begin{aligned}
 \frac{C_*\prod_a c_a}{r_0^2\nu^2 E_0d_\infty}
  ={}&(1-N^{-k})^{-f}\frac{M_r}{M_k}
     \left(\frac{V(r)}{2V(k)}\right)^f
       v_E^{k+n+2d_U}|D_E|^{1/4-\varrho/2} \\
  ={}&(1-N^{-k})^{-f}\exp\left(\sum_{j=k}^{r-1}\delta_j\right).
 \end{aligned}
$$

使用连续的紧凑卷$V(j+1)/V(j)=2\pi^{j+1}/j!$和$v_E=(2/\operatorname{rd}_E)^f$。$v_E$的总指数比$\sum_{j=k}^{r-1}j=k+n+2d_U-1$多1。最后一行中的两个对数误差在所选尺度上均为$o(b^{-9})$。特别是对于大的$x$，商至多为$1+b^{-9}$。

对于一组有限的有理数据包，在 $t$ 的每个值处应用 [(135)](#grh-eq-finite-cell-packet)，使用适用于所有选定数据包的一个小 $L$。将 [(118)](#grh-eq-iterated-poisson) 与 $i=\varrho$ 应用于顶部形式的乘积，使用 [(131)](#grh-eq-finite-cell-frequency) 进行有限主次运算。有限底为 $(1+b^{-6})b^{-6k|\Sigma|}$ × [(133)](#grh-eq-finite-cell-bottom)。自 $f\le b/1000$ 以来，实际底部最多乘以 $(1+b^{-9})/d_\infty$。附录 [B](#grh-app-poisson) 末尾的界限是频率误差除以 $\prod_a c_a$ 的 $b^{-6kf-10}/d_\infty$。首先通过绝对收敛在每个有限的头和数据包集合上去除 $S_f$ 的截止，然后耗尽头。这些选择中的界限是均匀的，因此结果适用于非简并开单元中保留的单链接平方的总和。除以 $r_0^2\nu^2$，它们的总和为

<a id="grh-eq-finite-cell-single-link"></a>

$$
\begin{aligned}
  &(1+b^{-6})(1+b^{-9})E_0
     \left((1+b^{-6})(1+b^{-9})b^{-6k|\Sigma|}
                          +b^{-6kf-10}\right)\\
  &\hspace{24mm}\le (1+b^{-4})b^{-6k|\Sigma|}E_0 .
 \end{aligned}
\tag{136}
$$

这是输入[(171)](#grh-eq-fixingset)的单链接估计。随后的粗略估计和正型论证均发生在原始有限商$\mathsf G$处。

<a id="grh-page-real-cell"></a>

<a id="grh-app-real-cell"></a>

### B.14 实位的贝塞尔积分

在固定的无穷位处使用[B.1](#grh-sec-open-cell-coordinates)部分的缩放框架，用厄米对$J$进行对合。其逐点稳定器为$\mathsf U^0H_0$和$H_0=U(k)$。使用紧凑对偶归一化，因此$\mathop{\mathrm{vol}}U(d)=\prod_{a=1}^d2\pi^a/(a-1)!$是归一化之前的体积，$H_0$是概率测度。$\mathsf U\backslash G$上的商$d\dot y$在$\mathsf U^0$的自由项和$\mathsf U/\mathsf U^0$的上三角项中使用勒贝格测度。放

$$
R_c=b^{6n+2},\qquad R_B=b^{2n^2},\qquad
 \sigma(y)=\min_{s\in\mathsf U H_0}(1+\|sy\|).
$$

最小值因封闭性和适当性而存在。框框内写$\mathcal B_R=\{y:\|y^{-1}F_a\|\le R\text{ 对任意 }a\}$。

<a id="grh-sec-real-bessel-existence"></a>

#### B.14.1 实贝塞尔函数

设$\lambda$为指定离散级数的Harish--Chandra参数，$l=2\lambda$。按$\lambda$递减对根进行排序，并令$\rho$和$\rho_c$为正根和正紧致根之和的一半。放入$\mu=\lambda+\rho$、$\Lambda=\mu-2\rho_c$。在维度$k-1$的正块$X$中，最低类型的权重为零。在剩余的$2n$坐标上，符号为$(-1)^i$，权重$\Lambda_i$在$[-3B,-B]$中严格递减。$H_0$上的紧凑型重量为$(a,0,\ldots,0)$，重量为$a\ge0$。我们在紧凑类型的 Harish--Chandra 参数的两倍上使用$B\ge1$、$3B+a\le2b^2$、$b\ge8n$、$|l_i|\le L$和相同的$L$绑定。写下$\beta=b^3$和$T_0=(r+k)^2\log\beta$。假设$|\lambda_i-\lambda_j|\ge500r^3+A$对于相反的符号，其中

<a id="grh-eq-real-gap"></a>

$$
A\ge\max(3r^3 f,10^{30} T_0^3).
\tag{137}
$$

以下论证使用$r\ge348$、$r+k+L+1\le b^3$、$b^3\ge10^{12}$。这些不等式指定了实际构造的范围。

<a id="grh-heading-128"></a>

##### 系数公式。

对于积分$w$，令$m_w(A)$为$w_i\ge t$上主次数的整数阈值$t$的乘积，当$t\le0$时将一个因子除以$\det A$。重量范围之外的因素被抵消。对于单位最低类型向量，对角线系数为

<a id="grh-eq-real-fj"></a>

$$
\psi_0(pzq^{-1})=
 c_\Lambda^{-1}\int_K
 \frac{m_\Lambda(pk)\overline{m_\Lambda(qk)}}
      {m_{-\mu}(k^*zk)}\,dk,\qquad
 c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk .
\tag{138}
$$

这里$p,q\in K$、$z>0$属于该群，$dk$是Haar概率。在\[[37](#grh-bib-sunmatrixcoefficients), Theorem 6.3 and (26)\]中使用$\theta$-稳定的Borel，具有指定的根顺序和环面特征$\lambda-\rho$。添加$2(\rho-\rho_c)$得到底部权重$\Lambda$，添加$2\rho$得到积分中的环面指数$\mu$。将(26)代入$z^{1/2}$并求逆紧凑变量。在复数 Iwasawa 分解$k^*z^{1/2}=n a u$中，$k^*zk=n aa^*n^*$的尾随小数给出环面因子$m_{-\mu}(k^*zk)^{-1}$。最高向量上的两个紧因子给出了分子，Schur 正交性给出了维度$c_\Lambda^{-1}$。$v_0=x_0^{\otimes a}$的紧凑系数是$h_{00}^a$。

用于靠近身份集

$$
\Phi(d,z)=c_\Lambda^{-1}\int_K
 \frac{m_\Lambda(dk)\overline{m_\Lambda(k)}}{m_{-\mu}(k^*zk)}\,dk .
$$

对于块对角线$d$，$\Phi(d,d^{-1}g)$在域上独立于$d$，其中$d^{-1}g$具有正厄米部分。根据补余恒等式，其被积函数为

$$
\frac{m_\Lambda(dk)m_\Lambda(k^{-1})}
      {m_\mu(k^{-1}g^{-1}dk)}.
$$

对于块对角导数$d Z$，输入$A=k^{-1}Zk$。$\lambda_i\ge\lambda_j$方向上的三角协方差叶$\sum_i(\Lambda_i-\mu_i)A_{ii}$乘以被积函数。对于同号对$\lambda_i<\lambda_j$，方向$E_{ij}$的变化等于$k$中的右导数，因为额外的左初等矩阵具有三角形对角线一。哈尔分部积分将其移至$A_{ij}$，其导数为$A_{ii}-A_{jj}$。通过分部积分，总和为$\sum_i(2\rho_c)_i A_{ii}$，抵消了对角线的贡献。$d$中的域是凸的，因为$g^{-1}d$的厄米部分的等效正性是线性的。因此$\psi_0(g)=\Phi(1,g)$靠近$1$。对$d=1-u$进行同样的分割，在$\lambda_i<\lambda_j$的符号块中，对$u$给出严格三角形的$\Phi(1,(1-u)g)=\Phi(1,g)$；使用$m_\Lambda$的左三角协方差。从$\Phi(1,z^*)=\overline{\Phi(1,z)}$开始，右移使用相反的三角形。

<a id="grh-heading-129"></a>

##### 衰减和局部高斯估计。

设$D_z$为[(138)](#grh-eq-real-fj)中正因子$z$的符号块对角线。由于$z^{-1}=JzJ$和$\det z=1$，雅可比和费舍尔给出$\Delta_{S^c}(z)=\Delta_S(z)\ge1$。将权重顺序拆分为具有部分并集的等号游程$S_i$。费舍尔（Fischer）通过跑未成年人的产物跳出$\det D_z$。将它应用到一个游程的补语上，它的小数以$\Delta_{S_{i-1}}\Delta_{S_i}$为界。在游程的每个边界处，$\mu$的权重差异至少为$500r^3+A$，因为两个$\rho$条目按递减顺序排列。因此，对于$0\le c\le500r^3+A$，

$$
m_{-\mu}(z)^2=m_\mu(z)^2\ge(\det D_z)^c .
$$

这对于$k^* z k$和$\det D_z$同样成立。柯西-施瓦茨在[(138)](#grh-eq-real-fj)中因此给出$|\psi_0(g)|^2\le(\det D_z)^{-c}$。在参数$t_i\ge0$、$\det D_z=\prod_i\cosh^2(t_i)$的正嘉当块中，最大奇异值为$\exp(\max t_i)$，$g$的异号块的平方希尔伯特-施密特范数为$2\sum_i\sinh^2(t_i)$。由此可见

<a id="grh-eq-real-coefficient-decay"></a>

$$
|\psi_0(g)|\le(2/\|g\|)^c,\qquad
 |\psi_0(g)|^4\le(1+\|g-D_g\|_{\rm HS}^2)^{-c}.
\tag{139}
$$

这里$D_g$是$g$本身的符号块对角线。

对于非紧系数或紧系数，如果$\|g-1\|_{\rm HS}=\delta$和$\delta T_0\le10^{-12}$，那么对于某些$0\le u_g\le1$

<a id="grh-eq-real-gaussian-coeff"></a>

$$
\left|\psi_0(g)
       e^{-\mathop{\mathrm{tr}}(\mathop{\mathrm{diag}}(\Lambda)\log g)}-u_g\right|
 \le u_g/10+e^{-100T_0}.
\tag{140}
$$

对换向器使用希尔伯特-施密特规范。对于$X=g-1$，放入$y=(1-u)g(1-v)$，其中$u,v$是符号内$X$的两个严格的三角形部分，$u$支撑在$\lambda_i<\lambda_j$上。轮班给出$\psi_0(g)=\Phi(1,y)$。对于下段投影仪$P$，请放置$A_P=[P,X]$。

<a id="grh-eq-real-minor-expansion"></a>

$$
\begin{aligned}
 \log\Delta_P(k^*yk)&=\mathop{\mathrm{tr}}(P\log g)+\tfrac14\|A_P\|^2+r_P(k),\\
 |r_P(k)|&\le
 2\cdot10^5\delta\bigl(\|A_P\|^2+\|[P,k]\|^2\bigr).
\end{aligned}
\tag{141}
$$

事实上，对于任何正交投影仪$Q$和$\|H\|_{\rm HS}\le 1/100$，幂级数给出

$$
\begin{aligned}
 \log\det(1+QH)
   &=\mathop{\mathrm{tr}}(Q\log(1+H))-\tfrac14\mathop{\mathrm{tr}}([Q,H]^2)+R,\\
 |R|&\le16\|H\|_{\rm HS}\|[Q,H]\|^2.
\end{aligned}
$$

在度数差异中，$m$迹线每条路径在$Q$和$1-Q$之间交叉两次或更多次。对于$m\ge3$，它的和以$2^m\|H\|_{\rm HS}^{m-2}\|[Q,H]\|^2$为界，二阶给出了交换项。乘法求$H=y-1$、$\|H\|_{\rm HS}\le4\delta$、$\|[P,H]-(A_P)_{\rm off}\|\le7\delta\|A_P\|$。这些转变保留了行列式和上段小调。用行列式展开式减去上段展开式即可得到二次项$\tfrac14\mathop{\mathrm{tr}}(A_P^2)-\tfrac12\mathop{\mathrm{tr}}((A_P)_{\rm off}^2)$。由于$\|A_P^*-JA_PJ\|\le3\delta\|A_P\|$按照幺正性，这是$\|A_P\|^2/4$到$1000\delta\|A_P\|^2$之内。

对于$Q=kPk^*$和$D=Q-P$，$D$的对角块具有总迹范数$\|D\|^2$，因为$PDP=-PD^2P$和$(1-P)D(1-P)=(1-P)D^2(1-P)$。在带有$\log y$的非对角迹中，项$(A_P)_{\rm off}$与$[P,D]$配对为零，因为$D$保留了符号。误差最多为$8\delta\|D\|^2+12\delta\|D\|\|A_P\|$。二次项的变化最多为$20\delta(\|D\|^2+\|A_P\|^2)$乘$[Q,H]-[P,H]=[D,H]$。这在紧凑的情况下也证明了[(141)](#grh-eq-real-minor-expansion)。

将[(141)](#grh-eq-real-minor-expansion)与$-\mu$的阈值相加得出

$$
\begin{aligned}
 \psi_0(g)e^{-\mathop{\mathrm{tr}}(\mathop{\mathrm{diag}}(\Lambda)\log g)}
  &=e^{-q}\,c_\Lambda^{-1}\int_K|m_\Lambda(k)|^2
                                         e^{-r(k)}\,dk,\\
 |r(k)|&\le10^6\delta\bigl(q+H_\Lambda(k)/2+r^2\bigr),
\end{aligned}
$$

其中$H_w(A)=\sum_{i,j}|w_i-w_j||A_{ij}|^2$和$q=H_\mu(X)/4$。总而言之，使用$k$保留符号，$|(\mu_i-\mu_j)-(\Lambda_i-\Lambda_j)|\le2r$在那里。两个线性相位的差值以$2r^2\delta$为界。对于$k$酉，每个平方主小调的音域都是$\det(1-Pk(1-P)k^*P)$。用负迹的指数来限制它，得到$|m_\Lambda(k)|^2\le e^{-H_\Lambda(k)/2}$。在紧Weyl维数公式中每个分子因子至多为$L+r$。因此$c_\Lambda^{-1}\le e^{T_0}$。当$|r(k)|\le1/20$时，用$1$替换$e^{-r(k)}$最多有$1/10$个错误。在补数上，$q+H_\Lambda(k)/2+r^2\ge5\cdot10^4 T_0$，因此指数界限和$|r(k)|$上显示的估计使得即使在维度因子之后也最多产生$e^{-100T_0}$的误差。这就证明了[(140)](#grh-eq-real-gaussian-coeff)和$u_g=e^{-q}$。

<a id="grh-heading-130"></a>

##### 具有未取消贝塞尔积分的点。

设$x_0$表示紧型中的区别正单位向量，并使用非紧群的符号基础。将$t_0=0$、$t_{i+1}=\Lambda_i-a$代入$0\le i<2n$，然后

$$
c_i^2=\prod_{j\ne i}|t_i-t_j|,\quad
 q_0=c_0\sum_{i=0}^{2n-1}c_{i+1}^{-1}e_i,\quad
 q_j=\sum_{i=0}^{2n-1}
            c_{i+1}^{-1}t_{i+1}^{\,j}e_i\quad(j\ge1).
$$

$e_i$是符号基的陡坐标。不同的积分节点给出$c_i\ge1$。拉格朗日插值对$\deg P\le2n$产生$\sum_i(-1)^i P(t_i)/c_i^2=[t^{2n}]P(t)$。由于$e_i$的符号为$-(-1)^{i+1}$，$q_0$为正单位且与$q_1,\ldots,q_n$正交，$h(q_j,q_l)=-\mathbf1_{j+l=2n}$为正$j,l$与$j+l\le2n$正交。通过$q_n$的独立性遵循节点处的多项式评估。维特扩展给出了真实的等距$x$，将$X$发送到其他正坐标，将$q_0$发送到$x_0$，并将$q_1,\ldots,q_n$发送到带有$f_n=z$的有序框架。

为了绑定$\sigma(x)$，让$M_1=\max_{1\le a<2n}\|q_a\|$与$\|q_a\|\le\sqrt{2n}(2b^2)^a$。普通 Gram--Schmidt 在$q_1,\ldots,q_n$上给出$M_1^{-1}$和$M_1$之间范数的残差向量$w_j$，因为$q_{2n-j}$与$w_j$配对，绝对值为 1，并且与前面的列配对为零。三角变化由$\mathsf U$实现。各向同性$w_j$的$Jw_j/\|w_j\|^2$是与最后一个框架柱正交的成对各向同性对偶，范数最多为$M_1$。固定框架的第二个维特延伸在$\sigma$的下确界中实现了它们。得到的逆矩阵$T$有$TT^*=J+T(1-J)T^*$。$n$负单位方向是成对各向同性柱除以$\sqrt2$和最后一个框架柱的差值。通过成对列的正交性，他们的图像最多具有$M_1$范数。因此$\|T\|^2\le1+2nM_1^2$和$\sigma(x)\le8nM_1\le b^{5n}$。

在原始框架中写下$A=x\mathop{\mathrm{diag}}(\Lambda)x^{-1}$，包括从符号基开始的固定正交变化。在$X$上为零，在$x_0$上为$a x_0+c_0 f_1$，在$A f_j=a f_j+f_{j+1}$上为$j<n$。它对于厄米形式是自伴的。对于贝塞尔子群中的$s=uh$，写出它相对于两个各向同性跨度和中间的三个分块：

$$
s=\begin{pmatrix} U&B&C\\0&h\oplus1&D\\0&0&U^{-*}\end{pmatrix}.
$$

然后

<a id="grh-eq-real-peak-phase"></a>

$$
\mathop{\mathrm{tr}}(A(s-1))-a(h_{00}-1)
              =\sigma_{\mathsf U}(u)-\overline{\sigma_{\mathsf U}(u)} .
\tag{142}
$$

迹线的各向同性块给出$\sum_{j<\varrho}(U_{j,j+1}-\overline{U_{j,j+1}})$，中间块给出$a(h_{00}-1)$。剩下的项是$B_{\varrho,z}-D_{z,\varrho}$，$D_{z,\varrho}=\overline{B_{\varrho,z}}$是$U^{-*}$最后一列的幺正性项。另外$\mathop{\mathrm{tr}}(s-1)=\mathop{\mathrm{tr}}(h-1)$和$U(X)$对角嵌入零权重块中。

<a id="grh-heading-131"></a>

##### 非零和峰值的大小。

将$g_s=x^{-1}s x$、$h_s=h$、$\phi(s)=\sigma_{\mathsf U}(u)-\overline{\sigma_{\mathsf U}(u)}$放入标志框内。设置$\vartheta(s)=\psi_0(g_s)\overline{(h_s)_{00}^a}e^{-\phi(s)}$。我们用$R_*=(r+k)^2$表明，

<a id="grh-eq-real-peak-laplace"></a>

$$
ds\{s:\|g_s-1\|\le1\}\le
               \beta^{20R_*}\left|\int\vartheta(s)\,ds\right|.
\tag{143}
$$

设定$e_*=10^{-13}/T_0$。如果$\|g_s-D_{g_s}\|_{\rm HS}\ge e_*$，则[(139)](#grh-eq-real-coefficient-decay)和[(137)](#grh-eq-real-gap)给出$|\vartheta(s)|\le \beta^{-100R_*}$。独立$|\vartheta(s)|\le (2/\|g_s\|)^{16R_*}$。这些界限的几何平均值是$\beta^{-50R_*}(2/\|g_s\|)^{8R_*}$。

在互补区域，我们可以将左侧的$s$翻译成共同的$U(X)$，这样既可以是$\|g_s-1\|_{\rm HS},\|h_s-1\|_{\rm HS}\le10e_*$，又不改变$\vartheta$。以下是详细信息。令$Q$为符号框中零重量块的等距包含，$P=QQ^*$和$c=(1-P)(g_s-1)$。$J$-幺正性的有符号行范数恒等式，按$-\Lambda_i\in[B,3B]$和$X$加权，得到

$$
B\|c\|_{\rm HS}^2 -2\Re\mathop{\mathrm{tr}}(\mathop{\mathrm{diag}}(\Lambda)(g_s-1))
              \le6B e_*^2 .
$$

该迹的实部等于$h_s$的实部及其非负紧凑权重，并且是非正的。所以$\|c\|_{\rm HS}\le\sqrt6 e_*$。设$W_0=(1+c/2)^{-1}$、$N_0=(g_s-1)W_0Q$。$W_0Q=Q-(1-P)N_0/2$栏和$g_s W_0Q=Q+P N_0+(1-P)N_0/2$栏的形式相同；因此$R=1+N_0^*Q$在$X$上是幺正的。在普通紧凑块中使用$R$。对于平移矩阵$g_s'=1+T$，离号范数不变，$(1-P)T=c$和$PTW_0Q=0$。乘以$Q^*$后的迹得到$\mathop{\mathrm{tr}}c-\mathop{\mathrm{tr}}T=\mathop{\mathrm{tr}}((T-c)(W_0-1))$。范数恒等式现在给出$\|T\|^2+2\Re\mathop{\mathrm{tr}}T\le2e_*^2$和$-2\Re\mathop{\mathrm{tr}}c\le\|c\|^2$，以及希尔伯特-施密特范数。从$\|W_0-1\|_{\rm HS}\le\|c\|_{\rm HS}$开始，这些就意味着$(\|T\|-\|c\|)^2\le2e_*^2+4\|c\|^2$。因此$\|T\|<8e_*$。跟踪标识现在给出

$$
\|h_s'-1\|^2=-2\Re\mathop{\mathrm{tr}}T
 \le \|c\|^2+2(\|T\|+\|c\|)\|c\|<100e_*^2 .
$$

由于两个向量在$X$上的权重都为零，所以系数和相位都不会因这种平移而改变。

迹差[(142)](#grh-eq-real-peak-phase)对于$\log g_s',\log h_s'$成立。事实上，相位是可加的，因此其在$s'$的整数次幂处的$m$次有限差分对于$m\ge2$来说为零。因此$(g_s'-1)^m$和$(h_s'-1)^m$的加权迹线是一致的。对对数级数求和并对两个系数应用[(140)](#grh-eq-real-gaussian-coeff)。相位抵消后，它们的乘积是非负实数，达到相对误差$1/4$和绝对误差$4e^{-100T_0}$。因此在这两个地区

$$
4|\vartheta(s)|\le
 8\left(\Re\vartheta(s)+
           16\beta^{-50R_*}(2/\|g_s\|)^{8R_*}\right).
$$

对于第二个区域的绝对误差，可以使用$\|g_s\|\le2$，因为旋转是酉的。

让$\mathfrak b=ds\{\|g_s-1\|\le1\}$。两个矩阵空间中最大$\beta^{-8}/2$个分隔集的基数最多为$(1+8\beta^8)^{2(r^2+k^2)}\le\beta^{18R_*}$。每个覆盖球都位于$\max(\|g_s-1\|,\|h_s-1\|)\le\beta^{-8}$的右平移中，因为其中心的逆范数最多为两个。因此较小的邻域至少有$\beta^{-18R_*}\mathfrak b$的度量。两个系数的模数至少为$1/2$。事实上，对于$\|g-1\|\le(200(r+L+1)^5)^{-1}$，$\Phi(1,g)$中的每个压缩对数都以两倍其维度乘以$\|g-1\|$为界，因此求和的逆小积在$1$的$1/2$内。这也适用于紧凑系数，或者使用$h_{00}^a$。因此$\int|\vartheta|\,ds\ge\beta^{-18R_*}\mathfrak b/4$。相同的包装为$u\ge1$提供$ds\{\|g_s\|\le u\}\le(1+4u^2)^{2r^2}\mathfrak b$，并且层集成将$\int(2/\|g_s\|)^{8R_*}\,ds$边界为$16^{8R_*}\mathfrak b$。前面的逐点界限的积分给出

$$
\Re\int\vartheta\,ds
 \ge \mathfrak b\bigl(\beta^{-18R_*}/8
                    -16^{8R_*+1}\beta^{-50R_*}\bigr)
 \ge\mathfrak b\beta^{-20R_*}>0.
$$

这是[(143)](#grh-eq-real-peak-laplace)。

<a id="grh-prop-real-peak-supplier"></a>

**命题 B.1**. 对于指示的实参数和紧凑类型，有一个再现的$Y$和$\sigma(x)\le b^{5n}$，$Y(x)\ne0$，以及引理[B.2](#grh-lem-real-cutoff)中使用的估计，与$\eta=8r^2+1+60(r+k)^2$。

*证明。* 图中哈尔测度$ds=du\,dh$放入

$$
Y(y)=\int_{\mathsf U H_0}\psi_0(x^{-1}sy)
           e^{-\phi(s)}\operatorname{Sym}^{a}(h_s)^{-1}v_0\,ds .
$$

$ds$ 的右平移给出了规定的变换律。范数以标量系数的绝对值的积分为界，其在 $x$ 与 $v_0$ 处的配对为 $\int\vartheta$。为了完整起见，如果 $\|x^{-1}sy\|\le u$ 有解 $s_0$，则 $s_0^{-1}$ 的右翻译将集合移动到 $\|g_s\|\le u^2$。因此，刚刚证明的体积估计将其体积限制为 $5^{2r^2}u^{8r^2}\mathfrak b$。与 $M=8r^2+1$ 的层集成统一给出 $y$ 、 $\int(2/\|x^{-1}sy\|)^M\,ds\le16^M\mathfrak b \le b^M\beta^{20R_*}\|Y(x)\|$。指数 $M$ 的衰减估计给出绝对收敛，均匀地在 $y$ 中。在 $y$ 的紧集上，使用与绑定 $\|x^{-1}sy\|^{-1}\le \|y^{-1}x\|\|g_s\|^{-1}$ 相同的衰减来通过主导收敛推导连续性。统一界限还证明了通过可积系数 $d\psi_0$ 与卷积交换定义积分是合理的。具体来说，单位向量的 Schur 正交性给出

$$
d\int_G\psi_0(t^{-1})\psi_0(ut)\,dt=\psi_0(u).
$$

将$u=x^{-1}sy$在内积分中得到$Y*(d\psi_0)=Y$。同样，$2M+j\le500r^3+A$对应$j=0,3r^3f$，因此两个衰减指数都来自[(139)](#grh-eq-real-coefficient-decay)。不等式$\eta+99r^2\le r^3$和$b\ge2000$在站立等级范围内。 ◻

<a id="grh-heading-132"></a>

#### B.14.2 贝塞尔截断

用于截止的离散级数系数的假设如下。设$\psi_0$为单位最低类型向量的对角系数，形式度为$d>0$。其卷积的再现幂等性为$e=d\psi_0$。假设$Y$是指定类型$Y*e=Y$的有界连续贝塞尔函数，其点$x$满足$\sigma(x)\le b^{5n}$和$Y(x)\ne0$。右边的卷积是$(Y*e)(y)=\int_G e(t^{-1})Y(yt)\,dt$。放$M=8r^2+1$。对于每个$y$，峰值估计为

<a id="grh-eq-real-peak-input"></a>

$$
\begin{aligned}
 \|Y(y)\|&\le\int_{\mathsf U H_0}|\psi_0(x^{-1}sy)|\,ds,\\
 \int_{\mathsf U H_0}(2/\|x^{-1}sy\|)^M\,ds
       &\le b^\eta\|Y(x)\|.
\end{aligned}
\tag{144}
$$

这里和下面$ds=du\,dh$图中的单一类型和特征。还假设

<a id="grh-eq-real-decay-input"></a>

$$
|\psi_0(t)|\le(2/\|t\|)^{2M+j}\quad(j=0,\ 3r^3 f),\qquad
 \eta+99r^2\le r^3.
\tag{145}
$$

命题[B.1](#grh-prop-real-peak-supplier)提供两个输入。

<a id="grh-lem-real-cutoff"></a>

**引理 B.2**. 设$I$为$Y$的坐标集。在[(144)](#grh-eq-real-peak-input)--[(145)](#grh-eq-real-decay-input)下，系数参数的绝对值以$L$为界，假设$b\ge2000$和$r+L+1\le b^4$。$W=|I|^{1/2}Y/\|Y\|_{L^2(d\dot y)}$的坐标是正交的，其割$V=\min(1,(R_c-\sigma)_+)W$满足

$$
\|W\|_2^2=|I|,\quad
 \|V\|_2^2\le |I|,\quad
 \|W-V\|_2^2\le |I|b^{-10r^2}.
$$

存在左$\mathsf U$不变主音$A$和$G$上的有限测度$\mu_0$，使得

<a id="grh-eq-real-majorant"></a>

$$
\begin{gathered}
 \max(\|W(y)\|,\|V(y)\|)\le A(y)
 \le \mu_0\{t:\sigma(yt)\le R_c\},\\
 \mu_0(G)\int A\,d\dot y\le b^{2r^3}|I|.
\end{gathered}
\tag{146}
$$

在集合$W\ne V$上，第一个不等式改进为$\max(\|W\|,\|V\|)\le b^{-3r^3 f}A$。

*证明。* 输入$\omega_j(g)=(2/\|g\|)^j$、$B=\{g:\|g-1\|\le1\}$、$C=16^M$、

$$
\Phi(y)=\int_{\mathsf U H_0}\omega_{2M}(x^{-1}sy)\,ds,\qquad
 d\mu(g)=\frac{C b^\eta\|Y(x)\|}{\mathop{\mathrm{vol}}B}\omega_M(g)\,dg.
$$

对于$t=x^{-1}sy$，具有$tg\in B$的点满足$\sigma(yg)\le\sigma(x)\|tg\|\le R_c$和$\omega_M(g)\ge C^{-1}\omega_M(t)$。因此$\mu\{\sigma(yg)\le R_c\}\ge b^\eta\|Y(x)\|\omega_M(t)$。乘以$\omega_M(t)$，对$s$积分，并使用[(144)](#grh-eq-real-peak-input)中的第二个不等式。这给出$\Phi(y)\le\mu\{g:\sigma(yg)\le R_c\}$。剩下的估计写$I_0=\int_G\omega_{2M}(g)\,dg$。哈尔展开给出$\int\Phi\,d\dot y=I_0$，因为$dh$的质量为一。设置$D_0=r+L+1$和$\epsilon=(200D_0^5)^{-1}$。对于$\|g-1\|\le\epsilon$，[(143)](#grh-eq-real-peak-laplace)证明中的小球估计给出$|\psi_0(g)|\ge1/2$。 Schur 正交性表明该球最多具有测度$4/d$。盖上标准球$\|g\|\le u$、$u\ge1$，右译为小球。具有间隔的最大集合$\epsilon/u$最多具有基数$(1+2u^2/\epsilon)^{2r^2}$，并且$\|g^{-1}\|=\|g\|$确保覆盖。当半径为一而不是$\epsilon$时，相同的参数使用$B$的平移。将层中的两个体积边界积分得出

<a id="grh-eq-real-volume-inputs"></a>

$$
\int_G\omega_M(g)\,dg\le C\mathop{\mathrm{vol}}B,\qquad
dI_0\le8\bigl(2000(r+L+1)^6\bigr)^{2r^2}2^{2M}.
\tag{147}
$$

因此$\mu(G)\le C^2 b^\eta\|Y(x)\|$。在$x$处进行再现，然后是柯西-施瓦茨并展开，给出

$$
\|Y(x)\|^2
\le d^2 I_0\int_{\mathsf U\backslash G}
           \|Y(y)\|^2\Phi(y)\,d\dot y
\le d^2 I_0\mu(G)\|Y\|_2^2 .
$$

[(144)](#grh-eq-real-peak-input)中的第一个估计和[(145)](#grh-eq-real-decay-input)的情况$j=0$给出$\|Y\|\le\Phi$，因此$Y\in L^1\cap L^2$。$YY^*$的积分通过左$H_0$-$d\dot y$的不变性与不可约紧型交换。它的迹是$\|Y\|_2^2>0$，因为$Y$是连续的并且$Y(x)\ne0$。缩放给出了所要求的正交性。如果$W\ne V$，则$\|x^{-1}sy\|>2b$代表所有$s$，否则$\sigma(y)+1\le R_c$。案例$j=3r^3 f$则产生改进的大调。将$A=a\Phi$和$\mu_0=a\mu$与$a=|I|^{1/2}/\|Y\|_2$一起取。[(146)](#grh-eq-real-majorant)中的乘积最多为$|I|(dI_0 C^2b^\eta)^2\le |I|b^{2r^3}$。最后$\int A^2\le\mu_0(G)\int A$，所以平方误差最多为$|I|b^{2r^3-6r^3 f}\le |I|b^{-10r^2}$。 ◻

<a id="grh-heading-133"></a>

#### B.14.3 类的截断与绝对收敛

对于类$c$，令$\mathsf U_c(g)$为其有理主同余层子群，令$\mathsf U^0_c(g)$为逐点固定框架的子群。实群上有一个可测的$0\le\omega_c\le1$，在无穷远处$\mathsf U^0H_0$下不变，总和大于$\mathsf U^0_c(g)\backslash\mathsf U_c(g)$，因此在$\sigma\le R_c$上，它的支持在每个实数点属于$\mathcal B_{R_B}$。要获得它，请使用帧边界的归一化指示器

<a id="grh-eq-real-frame-indicator"></a>

$$
\bigl\|y_v^{-1}u_v F_a\bigr\|
       \le b^{60\varrho+92}\sigma(y_v)\qquad(v,\ a).
\tag{148}
$$

只有 $u$ 的上三角框架矩阵进入这些边界。它的条目在有理陪集上是离散的，并且边界包含固定 $y$ 的此类矩阵的紧凑集。总是存在一个合格矩阵。为了看到这一点，选择一个实数单能，将 $y$ 放入范数框中，并用有理初等单能依次从下行向上减少其框架矩阵的严格上三角项。在 $(a,d)$ 条目中，主同余层初等变换添加了理想 $gN\mathcal O_E$ 中的元素与实际尺度 $\lambda_{v,d}/\lambda_{v,a}$ 的共轭。迹对偶基础通过 $\varpi$ 、不等式 $g\le b^{23}$ 、 $N\le b^{60n}$ 和框架尺度上的界限给出最多具有实际绝对值 $b^{60\varrho+91}$ 的代表。行 $a$ 中的右基本步骤仅影响 $a$ 处或以上的行，并且不影响该行的其他条目，因此减少继续进行而不更改减少的条目。每列中最多 $n$ 三角形条目的总和产生 [(148)](#grh-eq-real-frame-indicator)。由于 $n$ 满足常设等级界限 $b^{60\varrho+92}R_c\le R_B$。由于左乘 $\mathsf U^0H_0$ 固定了框架列和 $\sigma$，因此不变性如下。将 $\omega_c$ 与离散组 $\mathsf U^0_c(g)$ 的可测量截止值相结合，以获得 $\mathsf U_c(g)$ 的截止值 $\beta_c$。两个截止值均采用 $[0,1]$ 中的值。对于左单能不变函数的乘积 $\prod_v a_v$，展开给出

<a id="grh-eq-real-class-unfold"></a>

$$
\int \beta_c(y)\prod_v a_v(y_v)\,dy
      =\nu\prod_v\int a_v\,d\dot y_v .
\tag{149}
$$

<a id="grh-lem-real-near-packing"></a>

**引理 B.3**. 固定$c,s$、真实点$y,y'$和不同标签$(c'_i,\delta_i)$。假设对于每个正权重的标签，可以选择$\gamma_i\in\delta_i\mathsf U_{c'_i}(g)$而不是$(c,s,c'_i)$，使得$\gamma_{i,v}^{-1}y_v$既在框架框$\mathcal B_{R_B}$中，又在每无穷位处出现在$\sigma\le R_c$中。假设框架$(y_v^{-1}\gamma_{i,v}F)_v$在维度$D$的实数子空间中存在差异。对于$0\le w_i\le a\beta_{c'_i}(\delta_i^{-1}y')$，

<a id="grh-eq-real-near-packing"></a>

$$
\sum_iw_i\le a b^{6n^2 D}.
\tag{150}
$$

*证明。* 最大列范数中距离小于$(NR_B)^{-1}$的两个帧一致。事实上，它们与第一框架的标量积与基础框架的标量积的不同之处在于成为有理框架中的代数整数的量。比例因子最多为$N$，第一帧的列范数最多为$R_B$，因此这些差值的共轭体的模数都小于 1。他们在乘积公式处消失。因此，两个有理系的中间负坐标和相反各向同性坐标一致。它们的 格拉姆 矩阵迫使正中间坐标差异的平方长度消失。因此它们的区别在于第一个各向同性块。

为了控制最后一个块，乘以一个真正的单能，将第一个相对点放入范数框$R_c$中。由此产生的坐标差以$R_c/(NR_B)$为界。在最后各向同性行中，实单能的框架矩阵充当差值上的恒等式。相应的有理项是积分的，并且框架重新缩放的成本最多$b^{23\varrho}$。乘积公式适用，因为$b^{23\varrho}R_c\le R_B$。删除此行会在前一行（一直到第一行）中提供相同的参数。帧的相等性将相对合理的等距置于逐点帧稳定器中。它的紧致成分标识了两个确定的类，并且通过第[6](#grh-sec-spanning)节的稳定器计算在主同余层上是微不足道的。因此相对等距属于$\mathsf U^0_{c'_i}(g)$。

在框架图的任何固定纤维内，根据截止恒等式，权重之和至多为$a$，因为元素$\gamma_i^{-1}\delta_i$位于相应的有理幺幂群中，并且标签是不同的。不同的帧值由$(NR_B)^{-1}$分隔，并位于平移的$D$维空间中半径为$2R_B$的球中。间隔一半的不相交球将其数量限制为$(1+4NR_B^2)^D\le b^{6n^2D}$。 ◻

<a id="grh-cor-real-absolute-tail"></a>

**推论 B.4**. 对于固定的$c,s$，展开式[(17)](#grh-eq-unfold)中的和绝对收敛。对于任何稳定的有理项集合，全粒和切粒之间的范数的积分超过$c'$的总和至多为$\nu b^{-k^3 f}/2$。同样的界限适用于实点和有理项上的任何可测量的非负权重，其在每个左右类单能轨道上的总和为一。

*证明。* 在$v$处写下[(146)](#grh-eq-real-majorant)的$A_v,\mu_v$。对于固定的$y$，按$\prod_v\mu_v$的$t=(t_v)$插入正确的译文后，适用[(150)](#grh-eq-real-near-packing)。如果一个术语有贡献，则其由$t$翻译的相对点在剪切中，并且右类单能代表将其放入[(148)](#grh-eq-real-frame-indicator)的框架框中。框架尺寸最多为$2rnf$。 Tonelli 和[(146)](#grh-eq-real-majorant)中的第二个不等式给出

$$
\sum_{c',\gamma}\beta_{c'}(\gamma^{-1}y)
       \prod_v A_v((\gamma^{-1}y)_v)
 \le b^{12rn^3f}\prod_v\mu_v(G).
$$

乘以$\beta_c(y)\prod_v A_v(y_v)$并使用[(149)](#grh-eq-real-class-unfold)。综合主调最多为$\nu b^{(12rn^3+2r^3)f}\prod_v|I_v|$。在非零核差上，一些局部满因子和割因子不同，因此被积函数具有额外因子$2b^{-3r^3 f}$。使用$\prod_v|I_v|\le b^{2kf}$、$f\ge k$、$r\ge20n^2$。特别是$r^3-k^3=(2n-1)(r^2+rk+k^2)\ge 20rn^3$，所以$2b^{(12rn^3+2r^3)f+2kf-3r^3 f}\le b^{-k^3f}/2$。对于不同的轨道截断，将其分区恒等式插入到原始积分下，利用核和哈尔测度的不变性，并通过 Tonelli 求和。这证明了积分相等和差值界限不变。 ◻

<a id="grh-heading-134"></a>

#### B.14.4 实标架矩阵及其密度

写上$Z(g)=F^*JgF$，并为$\varrho$阶的主小调写上$D_\varrho(Z)$。套装

$$
\Delta(Z)=|\det Z|^2-|D_\varrho(Z)|^2,\qquad
 c_G=\frac{\mathop{\mathrm{vol}}U(k)}{\mathop{\mathrm{vol}}U(r)}\frac{2\pi^k}{(k-1)!}.
$$

对于$\Delta(Z)>0$，设$h=e_n^{\mathsf t}Z^{-1}$，设$d_Z=(1-|h_n|^2)^{1/2}$，然后设$D_Z=\mathop{\mathrm{diag}}(1,\ldots,1,d_Z)$。通过$F'=(e_1^*,\ldots,e_\varrho^*,x_0)$和$x_0$一个固定的正单位向量完成框架。在基$(F,F')$中，在其正交补上具有恒等性，选择具有矩阵$Y_Z X_Z^{-1}$的节$\gamma_Z$，其中

$$
\begin{gathered}
 X_Z=\begin{pmatrix} Z^{-1}&B_{Z^*}D_Z^{-1}\\0&1\end{pmatrix},
 \qquad
 Y_Z=\begin{pmatrix} B_Z&(Z^*)^{-1}D_Z^{-1}\\D_Z&0\end{pmatrix},\\
 B_Z=-\begin{pmatrix}h_{<n}^*h_{<n}/2&h_{<n}^*h_n\\0&1\end{pmatrix}.
\end{gathered}
$$

第一个块列发送$F$至$(FB_Z+F'D_Z)Z$。两种形式的替换给出单一恒等式和$Z(\gamma_Z)=Z$。类似的逆矩阵的下一列是

<a id="grh-eq-real-inverse-section"></a>

$$
\gamma_Z^{-1}F=(FB_{Z^*}+F'D_Z)Z^* .
\tag{151}
$$

应用于两个独立框架的维特扩展给出$g=a_L\gamma_{Z(g)}a_R^{-1}$和$a_L,a_R\in\mathsf U^0H_0$。独立性由$(F,gF)$的块 格拉姆 矩阵得出：当$\Delta(Z(g))>0$时，其行列式非零。

<a id="grh-lem-real-cell-haar"></a>

**引理 B.5**. 在$\Delta(Z)>0$哈尔测度上是

<a id="grh-eq-real-cell-haar"></a>

$$
c_G\Delta(Z)^{k-1}\,dZ\,du_L\,du_R\,dh_R\,d\dot h_L
\tag{152}
$$

在坐标$u_Lh_L\gamma_Z(u_Rh_R)^{-1}$中。这里$d\dot h_L$是$U(k)/U(k-1)$上的不变概率测度，使用$H_0$中的代表。[(152)](#grh-eq-real-cell-haar)中的法律独立于这些代表。

*证明。* $G$到$gF$的地图有稳定器$\mathsf U^0H_0$。在满秩框架轨迹上，格拉姆图$C\mapsto C^*JC$是淹没的，因为$C^*J$是满射的。相对于$C^*JC=F^*JF$的Coarea在$G$下是不变的，其元素具有模1的复杂行列式。在$F$处，框架块上的独立斜厄米坐标给出了面积测量中的因子$2^{-n}$：对角线格拉姆导数是实坐标导数的两倍，并且每个非对角线块都是行列式为1的剪切。其余坐标是自由复数条目。全组和稳定器上的哈尔测度在其对应的斜厄米坐标中的标识处具有密度$(\mathop{\mathrm{vol}}U(r))^{-1}$和$(\mathop{\mathrm{vol}}U(k))^{-1}$。因此，商乘以面积测量值$2^n\mathop{\mathrm{vol}}U(k)/\mathop{\mathrm{vol}}U(r)$。

在坐标$CZ^{-1}=F A+E^*(1_\varrho,0)+P B$中，$A$的最后一行固定为$-e_n^{\mathsf t}$，$P$的列跨越正中间空间，$E^*$在这里表示相反的各向同性框架。在前导的$\varrho$方块中写上$A_0$，在最后一列的顶部写上$A_1$，以及$B=(B_0,B_1)$。格拉姆方程是

$$
\begin{aligned}
 A_0+A_0^*+B_0^*B_0&=-h_{<n}^*h_{<n},\\
 A_1+B_0^* B_1&=-h_{<n}^*h_n,\qquad
 \|B_1\|^2=1-|h_n|^2 .
 \end{aligned}
$$

自由$k+\varrho$行中的列从$CZ^{-1}$变为$C$贡献$|\det Z|^{2(k+\varrho)}$，厄米格拉姆约束上的同余贡献$|\det Z|^{-2n}$。在$A_0$的对称部分和$B_1$的径向变量中的积分分别花费$2^{-\varrho}$和$d_Z^{2k-2}/2$倍的球体面积。这样就取消了$2^n$，剩余电量为$(|\det Z|^2d_Z^2)^{k-1}$。变量$B_0,\operatorname{skew}A_0$具有规定的单能哈尔：$B_0$由自由复合块平移，$\operatorname{skew}A_0$由自由斜块加上剪切平移。$B_1$的方向是$H_0$的概率球定律，其非归一化球面积为$2\pi^k/(k-1)!$。这就证明了[(152)](#grh-eq-real-cell-haar)。 ◻

<a id="grh-heading-135"></a>

#### B.14.5 单个开胞腔上的均方

该证明对与引理[B.2](#grh-lem-real-cutoff)中相同的再现函数使用以下右导数界限。如果$D_w W$是由复数矩阵单位中的单词$w$和$|w|\le2n^2$索引的右导数，则

<a id="grh-eq-real-derivative-schur"></a>

$$
\int_{\mathsf U\backslash G}
   \left\|\int a(y)D_wW(ty)\,dy\right\|^2d\dot t
 \le P^{2|w|}\frac{|I|}{d}\int |a|^2\,dy
\tag{153}
$$

对于$P\ge(r+1)^4(L+r+1+2n^2)$。事实上，在正确的平移表示中，幂等$e$投影到离散系列$\pi$的每个副本中单位最低类型向量$v_0$的线上。因此，这个等型希尔伯特和中的$W$具有$v_0\otimes u$和$\|u\|^2=|I|$的形式。写作$v_w=d\pi(w)v_0$，导数的形式为$v_w\otimes u$。根据 Schur 正交性和 Cauchy--Schwarz，对于离散级数中的任意向量$h$，

$$
\left|\int a(y)\langle\pi(y)v_w,h\rangle\,dy\right|^2
 \le \frac{\|v_w\|^2\|h\|^2}{d}\int |a|^2\,dy.
$$

乘以$\|u\|^2$得到[(153)](#grh-eq-real-derivative-schur)一次$\|v_w\|^2\le P^{2|w|}$。在每个坐标中，程度$j$的紧凑权重与最低类型权重最多相差$j$。因此，紧凑的卡西米尔的边界是$r(L+r+j)(L+2r+j)$，而完整的卡西米尔的边界是下面的$-r^3/4$。使用$E_{ab}^*=\epsilon_a\epsilon_b E_{ba}$，矩阵单位导数的平方范数之和以两倍紧卡西米尔加$r^3/4$为界。 Cauchy--Schwarz 得出一个矩阵单位导数在$j$度向量上的算子范数的界限$(r+1)^4(L+r+1+j)$。迭代证明了这个断言。

<a id="grh-lem-real-cell-contraction"></a>

**引理 B.6**. 设$R\ge b$，设$\Delta=\Delta(Z(\gamma))>0$，并假设$y,\gamma^{-1}y\in\mathcal B_R$对应某些$y$。有一个紧集$A_\gamma$，概率定律$t\in\mathsf U^0H_0$，以及$A_\gamma$上支持的有限测度$m_\gamma$，使得对于每个有界可测标量$a$

<a id="grh-eq-real-cell-mass"></a>

$$
\begin{aligned}
 {\bf E}_t
 \left\|\int_{A_\gamma}a(y)W(\gamma t y)\otimes W(t y)^*\,dy
 \right\|^2&\le\int |a|^2\,dm_\gamma,\\
 m_\gamma(G)&\le
 \left(\frac{R^{9n}}{\Delta}\right)^{10^5n^4}
 \frac{|I|^2}{d\,c_G(\Delta/2)^{k-1}} .
\end{aligned}
\tag{154}
$$

几乎可以肯定，$y\in\mathcal B_R$和$\sigma(\gamma t y)\le R$意味着$y\in A_\gamma$。

*证明。* 写下$M_1=R^{9n}/\Delta$、$Q=M_1^{9n}$、$T=Q^5$、$P=T^n$。由两个有界框架，$|Z_{ab}|\le R^2$；阿达玛给出$\Delta\le R^{6n}$。特别是$M_1\ge R$。在$Z=Z(\gamma)$的$P^{-6}$邻域上，行列式和助词给出$\Delta(Z')\ge\Delta/2$和$\max(\|Z'\|,\|(Z')^{-1}\|,d_{Z'}^{-1})\le P$。例如，每个最后一个或倒数第二个次要词相对于一个条目的导数在整个邻域中以$n!(2M_1^2)^{n-1}$为界。然后，$Y_{Z'},X_{Z'}^{-1}$的公式在每个实坐标中给出$\|\gamma_{Z'}\|\le P^{12}$和$\|\partial\gamma_{Z'}\|\le4P^{18}$。

写$\gamma=a_L\gamma_Za_R^{-1}$。我们使用紧凑管$A_\gamma=\Omega\{\|z\|\le T\}$，其中$\Omega\subset\mathsf U^0$具有正有限测度，其中

$$
\|y\|\le P^{20}\ (y\in A_\gamma),\qquad
 \int_{\mathsf U^0}{\bf1}_{A_\gamma}(uy)\,du\le T|\Omega|.
$$

要构造管子，请使用对角线等轴测图，使各向同性框架相对于其相反的框架膨胀。这给出了$d_0$和$\|d_0\|\le T^{6\varrho}$以及$\|d_0^{-1}ud_0-1\|\le r^2\|u\|/T^6$和$u\in\mathsf U^0$。设置$\Omega_i=\{u:\|d_0^{-1}ud_0\|\le i+2\}$。矩阵群中 Haar 球的堆积估计给出$|\Omega_{10r^2}|\le T^{10r^2}|\Omega_0|$；接下来是单位球在维度$2r^2$的环境实矩阵空间中的打包平移。一些$i<10r^2$因此有$|\Omega_{i+1}|\le T|\Omega_i|$。对于管内的两个分解$u_0y=s_0z_0$、$uy=sz$，元素$s^{-1}uu_0^{-1}s_0=zz_0^{-1}$的范数最多为$T^2$，属于$\mathsf U^0$。然后膨胀将$uu_0^{-1}s_0$放入$\Omega_{i+1}$中。具有$\Omega=\Omega_i$的管子最多具有所需的轨道体积和范数$T^{12\varrho+3}\le P^{20}$。

取$t=a_R(uh)^{-1}$，将$u$统一于$\Omega$，将$h$统一于$H_0$。参见支持断言设置$w=(uh)^{-1}y$。其逆框架以$R$为界。切割条件提供$v\in\mathsf U$和$\|v\gamma_Z w\|\le R$。$F$上的框架矩阵$L_v$是上单三角矩阵，

$$
Z'=Z(v\gamma_Z)=L_v^{-*}Z,\quad
 \Delta(Z')=\Delta,\quad |Z'_{ab}|\le R^2 .
$$

因此$\|(Z')^{-1}\|\le Q$。方程[(151)](#grh-eq-real-inverse-section)和$Z$的变换给出

$$
w^{-1}F'D_Z
  =(v\gamma_Z w)^{-1}F\,(Z'^*)^{-1}
       -w^{-1}F B_{Z^*}.
$$

这将$w^{-1}$的相反各向同性柱限制为$4\sqrt n RQ^2$。操作器$1-J$支撑在框架的跨度及其对面。单一性，以$w^{-1\,*}Jw^{-1}=J$的形式，以这些列之一或框架列的最大范数的$8n$倍为界$\|w\|+1$。因此$\|w\|\le Q^5=T$和$y\in A_\gamma$。

对于均方，将一维索博列夫不等式依次应用到基于$Z$的边$P^{-8}$的立方体的$2n^2$实坐标。立方体位于$P^{-6}/2$球中。为$g(Z')=\gamma_{Z'}(uh)^{-1}$、$P^{40}\|g^{-1}\partial g\|\le P^{112}$时为$\|u\|\le P^{20}$。$W(g y)$的右微分与$y$的导数共轭。其两个进入因子通过管上的$|(y^{-1})_{ad}y_{cb}|/P^{40}\le1$吸收到测试中。每个导数最多有$r^4$个这样的项。包括立方体的倒数边，总的索博列夫因子最多为$P^{482n^2}$。对于每个平均项，在立方体中使用引理[B.5](#grh-lem-real-cell-haar)和$\Delta(Z')\ge\Delta/2$。在以$\mathsf U$求商时，两个轨道点允许的标架条目以$P^2$为界，因为它们的标架格拉姆矩阵最多具有范数和逆范数$P$。因此，商在三角哈尔体积中最多花费$(2P^2)^{2n^2}$。方程[(153)](#grh-eq-real-derivative-schur)对于长度至多$2n^2$的导数现在给出了界限

$$
\begin{aligned}
 &c_G(\Delta/2)^{k-1}\int_{\Omega\times H_0}
       \left\|\int a_0(y)W(\gamma_Z(uh)^{-1}y)\,dy\right\|^2du\,dh
       \\
 &\hspace{4em}\le P^{2000n^2}\frac{|I|}{d}\int |a_0(y)|^2\,dy
\end{aligned}
$$

对于管中支持的任何测试$a_0$。使用每个纤维上具有积分一的可测量函数，商计算除以$\mathsf U^0$-纤维质量。三角形框架条目的界限与此选择无关。

使用$a_0=a\,\overline{W_j}$应用此估计并在$j$中求和。贝塞尔协方差通过两个张量分量上的常数酉因子解释$a_L$和$t$。因此$m_\gamma$有哈尔密度

$$
\frac{P^{2000n^2}|I|}{|\Omega|d\,c_G(\Delta/2)^{k-1}}
                   {\bf1}_{A_\gamma}\|W(y)\|^2 .
$$

管轨道边界和三角形框架边界$(2P^{40})^{2n^2}$给出

$$
\int_{A_\gamma}\|W\|^2\le|\Omega|T(2P^{40})^{2n^2}|I|.
$$

这是[(154)](#grh-eq-real-cell-mass)，自$P^{2000n^2}T(2P^{40})^{2n^2}\le M_1^{10^5n^4}$以来。 ◻

<a id="grh-heading-136"></a>

#### B.14.6 标架判别式较大的类

设$\delta(\gamma)=\prod_v|\Delta_{\rm rat}(\gamma)_v|$，其中$\Delta_{\rm rat}$是附录[C](#grh-app-local)中的有理不变量。非零不变量有$\delta(\gamma)\ge1$，因为它是实子域中代数整数的范数。每个$v$处的实矩阵判别式在此轨迹上为正并满足

$$
\Delta_v=
  \left(\prod_{a=0}^{\varrho}\lambda_{v,a}^2\right)^2
             |\Delta_{\rm rat}(\gamma)_v|,\qquad
 \lambda_{v,a}^2=|\kappa_v|^{2(\varrho-a)}/N.
$$

对于级别$n$和$\delta(\gamma)>N^fN_n^{\min}(\gamma)$的项，$F_\gamma$中的行索引等于 1，因此$F_\gamma=\delta(\gamma)$。这里$N_j^{\min}(\gamma)= |N_{E/\mathbf Q}(D_j)|/N^{2f(j-\varrho)_+}$。

<a id="grh-prop-real-large-class"></a>

**命题 B.7**. 考虑一组稳定的水平$n$项，其判别式大于$N^fN_n^{\min}$。对于固定的$c,s,c'$，其割幅范数最多为$\nu\sum_\gamma\alpha_n(\gamma)$，与附录[C](#grh-app-local)中选取的邻近代表之和。

*证明。* 对于$\mathsf U_c(g)$和$\mathsf U^0_{c'}(g)$下的每个双轨道，选择一个代表$\gamma$，如果存在，则优先选择所选择的邻近代表之一。对所选术语使用权重$\omega_{c'}(\gamma^{-1} y)$，对其他术语使用零。在完整的左右集体诉讼中，该权重总计为 1。事实上，对于每个右陪集模$\mathsf U^0_{c'}(g)$，恰好有一对翻译给出所选术语。可能存在的歧义属于$\mathsf U_c(g)\cap\gamma\mathsf U^0_{c'}(g)\gamma^{-1}$。该交集的一个元素固定$\gamma F$。$\gamma F$的相对各向同性块具有等级$\varrho$，并且固定这些柱的单位三角形等距是恒等式：其中间和顶部剪切块在等级$\varrho$相对投影上相继消失。$\omega_{c'}$的截止恒等式证明了分割主张。

割积分消失，除非其双轨道包含近期项。它的两个剪切参数可以通过类翻译放入两个框架框中，使用现有的右手$\omega_{c'}$边界和左截止构造。在这样的项上，在积分中逐个位置地改变变量$y\mapsto\gamma t y$，用$t$如引理[B.6](#grh-lem-real-cell-contraction)中的$R=R_B$一样。自$\omega_{c'}(ty)=\omega_{c'}(y)$和$R_B\ge R_c$以来，该切口仍然由该引理支持在紧集$A_\gamma$的乘积中。 Fubini 乘积概率测度下的$L^2$收缩张量，包括单个非乘积检验$\omega_{c'}(y)$。这个测试最多一次。因此，翻译的一种选择具有至多[(154)](#grh-eq-real-cell-mass)中大众乘积的平方根的范数的完全紧积分。用完整函数替换切割的误差之和至多是推论[B.4](#grh-cor-real-absolute-tail)的界限，因为变量的变化具有模1并且使用相同的轨道权重。

我们验证了两个必要的尺度不等式。写$d_I=\prod_v|I_v|$、$q=10^5 n^4$、

$$
\begin{gathered}
 S_0=\prod_{v,a}\lambda_{v,a}^2,\quad
 S_1=\prod_{v,a}(\lambda_{v,a}^2)^{k+2(\varrho-a)},\\
 m_E=2/\operatorname{rd}_E,\qquad
 c_*=\left(\frac{\pi^k m_E^k\operatorname{rd}_E^{1/2}}
                  {(k-1)!N^k}\right)^f .
\end{gathered}
$$

数据包的数值假设是

$$
M_0 g^{f\varrho(2k+2\varrho+1)}N^{kf}c_*
 \le (1+b^{-9})E_0d_\infty c_G^f m_E^{-nf}
                     (\nu S_1/d_I)^2 .
$$

将其代入[(154)](#grh-eq-real-cell-mass)中的乘积可得

$$
\frac{4\prod_v m_{\gamma,v}(G)}
      {\nu^2\alpha_n(\gamma)^2}
 \le
 \frac{4(1+b^{-9})2^{(k-1)f}R_B^{9nqf}\,
       \delta^{2-q}S_1^2 S_0^{-2(k-1+q)}N^{-kf}}
      {b^{kf}g^{f\varrho(2\varrho+1)}c_* m_E^{nf}}.
$$

这里$S_1^2S_0^{-2(k-1+q)}\le b^{120qn^2f}$，从$\lambda_{v,a}^2\ge N^{-1}$和$q>2\varrho+1$开始。代入$c_*$后，剩下的阶乘和判别因子最多为$b^{(k+n)f/1000}$，用$(200fk\operatorname{rd}_E)^{1000}\le b$和$2\le\pi$。该比例最多为$8 b^{f(-k+18qn^3+120qn^2+(k+n)/1000)}\le1$。最后$\delta\le b^{11n^3f}$由框框和哈达玛组成。能量比较$E_0\ge \tau^{44}E_1$给出

$$
\alpha_n(\gamma)^2
 \ge b^{-46\varrho kf-11n^3f(k+1)}
 \ge b^{-2k^3f}.
$$

因此，每个选定项的完整紧凑积分受$\nu\alpha_n/2$限制，并且总尾部至多是其他一半的总和。如果没有近项，则割积分直接为零。 ◻

<a id="grh-heading-137"></a>

#### B.14.7 其余各类的界

对于$y\in G$定义框架体积

$$
v(y)=|\det(((1-J)F)^* y^{-1}F)|.
$$

它是正的，因为$y^{-1}F$范围内的非零向量具有非正的厄米平方，因此在最大负子空间上的非零投影。左乘$\mathsf U^0$不变。我们需要商$(v(y)/v(\gamma^{-1}y))^{k+n}$的可积实数。

<a id="grh-lem-real-volume-kernel"></a>

**引理 B.8**. 让$\sigma(y)\le\theta$与$\theta\ge1$。固定框架格拉姆矩阵$Z$和级别$j$的范式，如附录[C](#grh-app-local)。写$z_0=Z_{\le j,\le j}$。设$E_\sigma\colon \mathbf C^a\longrightarrow\mathbf C^j$为坐标包含，$D\in{\rm GL}_a(\mathbf C)$。假设$\gamma F$的前$j$列的正中间块的形式为$V_0 + A D E_\sigma^* z_0$和$A\in\mathbf C^{k\times a}$。有一个非负函数$A$的$K$，使所有这些$\gamma$的体积商最大化，其中

<a id="grh-eq-real-volume-kernel"></a>

$$
\int K(A)\,dA\le
 \left(\frac{(2\theta^2)^j}{|\det z_0|}\right)^{k+n}
 \left(\frac{\pi^a}{a!\,\theta^{2a}|\det D|^2}\right)^k .
\tag{155}
$$

*证明。* 令$F_j$为$F$的前$j$列，$E_j$为其坐标包含，$B=((1-J)F)^*y^{-1}$在左侧归一化，以便得到$BF=1$。放

$$
t=\gamma F_j z_0^{-1},\quad P_0=Z_{*,\le j}z_0^{-1},
  \quad T=\theta L_{\le j,\le j},\quad C=T P_0^* B,
$$

其中$L$是$\omega$与$\|\omega y\|\le\theta$的单位三角框架矩阵。范式给出了$b>j$的三角柱关系$\gamma F Y_b=F X_b$，两个对角线系数都模一。由于$P_0^*X_b=0$与$\gamma F_j$正交，这些关系与前$j$列一起显示

$$
|\det(B\gamma F)|
   =|\det(1+(Bt z_0-E_j)P_0^*)|
   =|\det z_0|\,\theta^{-2j}|\det(CtT^*)|.
$$

对$j=n$进行相同的计算仅使用前$j$列。案例$j=0$的体积商为1。

设定$Y=JtT^*-C^*$。然后$F^*Y=0$，所以如果$Y_+$是它的正中投影，$Y^*JY=Y_+^*Y_+$。还有$(Cy)(Cy)^*=-CJC^*$，因为$(1-J)F$是负数。矩阵$Q_0=\theta^{-1}(\omega y)^{-1}F_j$是$(Cy)Q_0=1$的缩写。因此$-CJC^*\succeq1$。展开$Y^*JY$并使用$t^*Jt\preceq0$得到$-CtT^*-(CtT^*)^*\succeq1+Y_+^*Y_+$。具有正厄米部分的复矩阵的行列式的模数至少是该部分的行列式：对于$S$斜厄米，通过正平方根共轭将其减少到$|\det(1+S)|\ge1$。因此$|\det(CtT^*)|\ge2^{-j}\det(1+G_0^*G_0)$，其中$G_0=Y_+E_\sigma=A D E_\sigma^*T^*E_\sigma+C_0$和$C_0$是固定的。$A$的系数决定模数$|\det D|\theta^a$。这供应了少校。求积分时，一次对$G_0$行进行积分。如果累加的正矩阵为$B_0$，则下一行将其行列式改变$1+xB_0^{-1}x^*$。更改为$xB_0^{-1/2}$会贡献雅可比行列式$\det B_0$。单行积分的指数为$k+n,k+n-1,\ldots,n+1$；全部至少是$a+1$。$(1+\|x\|^2)^{-a-1}$在$\mathbf C^a$上的每个积分在极坐标下等于$\pi^a/a!$。矩阵变量从$A$到$G_0$的变化给出了[(155)](#grh-eq-real-volume-kernel)的决定因素。 ◻

<a id="grh-prop-real-thin-class"></a>

**命题 B.9**. 令$\gamma$为级别$j$的近项，其判别式至多为$N^fN_j^{\min}(\gamma)$。$\mathsf U^0_c(g),\mathsf U^0_{c'}(g)$下其双陪集的绝对割积分之和至多为附录[C](#grh-app-local)的$\nu\alpha_j(\gamma)$。

*证明。* 将$\beta_c$写为$\beta_c^0$，仅限于框架框中和剪切中的点。令$m=\min(j,\varrho)$、$D_j^*=N_j^{\min}(\gamma)$和$i_L$为全各向同性行格中前$m$个共轭行的索引。对于班级中的术语$\delta$，输入

$$
\mathcal S(\delta)=\int
  \beta_c^0(y)\beta_{c'}^0(\delta^{-1}y)
  \prod_v\left(
      \|V_v(y_v)\|^2
      \left(\frac{v(y_v)}{v(\delta_v^{-1}y_v)}\right)^{k+n}
          \right)dy.
$$

$\mathcal S(\delta)$之和的界限为

<a id="grh-eq-real-one-sided-thin"></a>

$$
\nu d_I\,\tau^2(b^4g)^{-mkf}
                       (i_L/\sqrt{D_j^*})^{k+1}.
\tag{156}
$$

为了证明这一点，请按中间块对项进行划分。它们的 格拉姆 矩阵和约简一致，并且它们的中间块相差$g$倍公共框架矩阵的完全各向同性行的整数倍。接下来在左侧乘以一个固定框架的单能，其中间剪切力是原始类格上$g$的整数倍。右侧的乘法固定所有框架列。以前$m$行的跨度为模对中间的$k+1$行进行着色，最多花费$i_L^{k+1}$种颜色。在一种颜色中，中间的差异具有$gL P_j$的形式，其中$P_j$由前$m$行组成，而$L$的列在其正分量中是正类格的整体。

对单位多盘中的$A_v$和$D_v=\mathop{\mathrm{diag}}(\pi g/(b\lambda_{v,a}))_{a<m}$的形式$A_vD_v$的$v$处具有正剪切的左真实框架固定单能体的舒尔权重的总和进行平均。这种平均成本不考虑$\mathcal S$。事实上，Schur 权重之和保持$\mathsf U_c^0(g)$不变，并且$\beta_c=\omega_c\chi_c$和$\chi_c$是该组的截止值。在通过所选剪切右移哈尔积分之前，在每个实数$\mathsf U^0$轨道上插入其和一恒等式。轨道上的其他因素不变，平均多圆盘至少有一个测量值。在限制内部平均值后，[(149)](#grh-eq-real-class-unfold)给出$\nu d_I$。

在固定颜色中，根据艾希勒剪切下中间块的公式，平均变量的偏移为$(b/\pi)v(L)$，其中帧缩放消除了$D_v$中的$\lambda_{v,a}^{-1}$。翻译每个积分变量后，引理[B.8](#grh-lem-real-volume-kernel)中的主色在整个颜色中都是相同的，即$a=m$、$\theta=R_c$和$D=D_v$。在平移变量的固定点处，最多有一个正值$L$做出贡献。事实上，在每个实位，它们中的两个的差异在每列中最多有厄米平方长度$k(2\pi/b)^2<1$。类格上这个长度的完整性迫使它消失。帧向量的剩余差异在于第一个各向同性块，一个维度最多$2\varrho n f$的实数子空间。因此，引理[B.3](#grh-lem-real-near-packing)的代价最多为$b^{12\varrho n^3 f}\le\tau$。

缩放主导决定因素的局部绝对值的乘积为

$$
\sqrt{D_j^*}\prod_{v,a<m}\lambda_{v,a}^2.
$$

因此[(155)](#grh-eq-real-volume-kernel)右边的乘积的边界为

$$
(D_j^*)^{-(k+n)/2}
 \left(\prod_{v,a<m}\lambda_{v,a}^2\right)^{-n}
 \left(\frac{(2\theta^2)^{j(k+n)}}{\theta^{2mk}}
                  \left(\frac{b^2}{\pi g^2}\right)^{mk}\right)^f.
$$

使用$\lambda_{v,a}^2\ge N^{-1}$、$D_j^*\ge N^{-2f(j-m)}$、$N\le b^{60n}$。指数与$k$无关的因素，去掉$(D_j^*)^{-(k+1)/2}$后，最多花费$b^{140fn^3}$。若$j=m$，则剩余的$2^{jk}$被$(g/b^6)^{mk}$吸收。如果是$j=m+1=n$，则附加因素$\theta^{2k}=b^{(12n+4)k}$也被吸收，因为$g/b^6\ge b^{14}$和$n$满足站立等级界限。因子$b^{140fn^3}$至多为$\tau$。通过颜色和包装的结合，这证明了[(156)](#grh-eq-real-one-sided-thin)。

柯西-施瓦茨 (Cauchy--Schwarz) 认为，项$\delta$的绝对割积分的平方至多是$\mathcal S(\delta)\mathcal S'(\delta^{-1})$，其中素数互换两个类别。体积重量在相同变量中是倒数的。再次对总和应用柯西-施瓦茨，并在两侧使用[(156)](#grh-eq-real-one-sided-thin)，另一侧使用右行索引$i_R$。结果是

$$
\nu d_I\tau^2(b^4g)^{-mkf}
                (i_Li_R/D_j^*)^{(k+1)/2}.
$$

这里$F_\gamma=N^fD_j^*/(i_Li_R)$。由于$b^{kf}=\tau^4$和$M_0N^{kf}d_I=E_1$，替换将与$\nu\alpha_j$的比较减少到$N^f\tau^{8-32m}E_1\le V_j$。从$N^f\le\tau^5$得出$j\le\varrho$，从$E_0\ge\tau^{44}E_1$得出$j=n$。这证明了这一说法。 ◻

<a id="grh-heading-138"></a>

#### B.14.8 沿实旗的傅里叶界

使用[B.1](#grh-sec-open-cell-coordinates)部分，配合$G_a=G^{(a)}$、$Q_a=\mathsf Q_a$和$m_j=M_j$。为$a$的海森堡群写出$N_{<j}=\mathsf U_{<j}$和$N_a$。真正的角色是$\psi(z)=\exp(z-\bar z)$。$u^{-1}(n_a(v,\beta)-1)e_a^*$上的边界按$u^{-1}$重新缩放矢量变量，并与仿射斜线相交半径与$|u|$成比例的圆盘。其坐标测量因子为

$$
\operatorname{fl}_a(u)=|u|^{2d_a+1}.
$$

最后一个商$\theta_\varrho$是$t(c)^{-1}h$与$h$的紧致哈尔概率和密度$2\pi^k(|c|^2-1)_+^{k-1}/(k-1)!$对$dc$的定律，通过正$k$空间中的极积分。

为了固定其归一化，将底积写为左右单能定律乘以$\gamma_c=(\prod_{a<\varrho}w_a(c_a))t(c_\varrho)$的倒数和紧致概率。将两个单能分解为其框架固定部分和上三角框架矩阵。在高斯坐标$Z=L_-^*\mathop{\mathrm{diag}}(c)L_+$中，通过连续消除第一行和第一列，复数矩阵项的雅可比行列式为$\prod_{a<\varrho}|c_a|^{4(\varrho-a)}$，以及$\Delta(Z)=\prod_{a<\varrho}|c_a|^2(|c_\varrho|^2-1)$。因此$(\mathop{\mathrm{vol}}U(k)/\mathop{\mathrm{vol}}U(r))m_{n+1}$具有[(152)](#grh-eq-real-cell-haar)中的$Z$密度。为了比较剩余的积分，测试一个紧致范数球就足够了，它是双$H_0$不变的并且在反演下不变。用维特扩展将高斯部分替换为$\gamma_Z$。$H_0$的单能平移和共轭保留了点稳定器的单能 Haar，并且紧致概率在移位下保持不变。按[(152)](#grh-eq-real-cell-haar)，该标准球上的积分乘以$\mathop{\mathrm{vol}}U(k)/\mathop{\mathrm{vol}}U(r)$后至多为哈尔测度。因此$m_{n+1}$是局部有限的，并且它是非零的，因为地板密度具有正质量。由此可见$m_{n+1}=\lambda\,dg$，与$\lambda>0$和

<a id="grh-eq-real-haar-ratio"></a>

$$
\lambda\frac{\mathop{\mathrm{vol}}U(k)}{\mathop{\mathrm{vol}}U(r)}\le1 .
\tag{157}
$$

然后恒等式$m_{n+1}=\eta_{<\varrho}*\theta_{<n+1}$给出非负左$\mathsf U$不变$f$的$\int f\,d\theta_{<n+1}=\lambda\int f\,d\dot y$。

对于切割$V$，使用[B.1](#grh-sec-open-cell-coordinates)部分的平均值$K_l^d$，也允许同一字符的第二个有界贝塞尔函数$V'$。当$i\le l$和$d$集中$G_i$时，这些平均值在乘以$Q_l\cap G_i$的普通左乘下是不变的，并且通过两个贝塞尔特征的差异，通过吸收上平均值而在下单能上变换。它们的绝对收敛遵循以下点的二次质量界，这些点的第一个参数被单能带入范数框。当$Q_a y$遇到该框时，在$a$附近拨打$y$。放

<a id="grh-eq-real-floor-form"></a>

$$
\mathcal J_j^\phi(p,q)=
  \frac{\mathop{\mathrm{vol}}U(k)}{\mathop{\mathrm{vol}}U(r)}\,
  \frac{\mathcal I_j^{\rm loc}(p,q;\phi)}{(\lambda |I|)^2},
 \qquad J_j=\mathcal J_j^1.
\tag{158}
$$

其中$\kappa_j=\prod_{a<j}|p_aq_a|^{d_a}$为头部因子，$\mathcal I_j^{\rm loc}$中的群体变量$x$由$\lambda\,dx$测量。

绝对收敛和振荡估计的证明在每层使用紧密对权重。

<a id="grh-heading-139"></a>

##### 权重和一层估计。

固定$L\ge R_c$并使用半径为$L^i$的圆盘来确定尺寸$i$和$\Lambda=L^2$。对于一对$g,gx$，令$U_a(g,x)$为矢量$z'$的$e_a^*$-坐标范围，早期$e_i^*$-坐标为零，这样

$$
\|g^{-1}z'\|<1/4,\qquad
        \|g^{-1}z'-(gx)^{-1}z'\|<1/4.
$$

输入$s=k-3n-2$和$P_j(g,x)=\prod_{a<j}|U_a(g,x)|^s$，其中条形是加体积。每个范围都是开放的、有界的并且包含零。对于内核$K$放

$$
\begin{aligned}
 C_a(g,x)&=P_a(g,x)|K_{a+1}(g,gx)|^2,\\
 B_a(g,x)&=\int(C_a+B_{a+1})(\sigma g,x)\,d\theta_a(\sigma),
            \qquad B_{\varrho+1}=0,\\
 Z_a(K,x)&=\int B_a(g,x)\,d\theta_{<a}(g).
 \end{aligned}
$$

在这些公式中，$U_a,P_j,C_a$用于内部双曲楼层，$P_\varrho$用于最后一层。通过非负和的扩展，可以得到$Z_a\le Z_0$，以及$\int |K_{a+1}(\sigma g,\sigma gx)|^2\,d\theta_a \le B_a(g,x)/P_a(g,x)$，因为早期的范围在$\sigma\in G_a$下是不变的。

我们明确记录真实纤维估计值。在楼层坐标$(a,t,u,w,u')$处，形式为$2\Re(\bar a t+\bar u\cdot u')+\|w\|^2$，其中$w\in\mathbf C^{k-1}$。用基数$(p,w)$、$p=(t,u)$和残差变量$a,u'$进行分解。在二次方程上解$a=\bar t^{-1}(\gamma-h(u,w,u'))/2+it\beta$为实数$\beta$，其中$\gamma$是所需的平方。在半径为$B$的多圆盘上，纤维质量的边界为$(2B/|t|)(\pi B^2)^d$、$|t|,\|u\|_\infty\le B$和$d\le\varrho$。它在$p$上的积分最多为$4\pi B^2(\pi B^2)^{2d}$。定义图中$t=0$组为空。对于环境音量，在$a$中对磁盘进行积分给出边界$(\pi B^2)^{2d+2}$。因此，大小为$i$的向量的两个度量最多具有$\Lambda^{99n(i+6)}$的积分纤维上限，包括用于基变化的至多$L$的四次幂。该估计与其指数中正交块的维数无关。

对于与无量纲指数绑定的反体积，在正正交块中进行处理$e\mathbf C^{k-1}$。最多施加$\varrho$个指定的线性方程，并要求$g^{-1}ew,(gx)^{-1}ew$位于$J$的正特征空间中。负投影的阶为$n$，因此公共零空间包含$(s+1)$平面。就其而言，这两个规范正是$\|w\|$。特别是平面上的所有$\|w\|\le1/9$都给出了接近的对。对于该平面的正交投影$P$，$v^*w$的范围包含半径$\|Pv\|/9$的圆盘。相反，如果$c\,v^*w$是所有此类$w$的两个接近对的厄米对的差异，则$|c|\le3/\|Pv\|$，通过将差异扩展为两项，每项具有一个接近对差异。因此，逆成交量和该上限范围的成交量都受到$\phi(v)=36/\|Pv\|^2$的限制。在尺寸为$i$的多圆盘上，选择一个半径为$L^{i+3/2}$的封闭欧几里得球。极性积分在$(s+1)$平面上给出$\int_{\|w\|\le B} (36/\|w\|^2)^s\,dw =36^s\pi^{s+1}B^2/s!$。互补维度最多为$3n$、$(36\pi)^s/s!\le e^{144}$。由此可知$\int_{\text{大小 }i}\phi^s\le \Lambda^{99n(i+1)}$。

这些估计给出了下面使用的三个加权积分。在靠近下一层的支撑上，$P_a/P_{a+1}$的$\theta_a$-积分最多为$\Lambda^{10^4 n}$。确实用$\sigma ew$测试$U_a(\sigma g,x)$。它的第$a$个对角坐标是$h(\sigma^{-1}e_a,ew)$，所以它的反体积受刚刚证明的反体积估计的限制。轨道矢量$\sigma^{-1}e_a$在其近框内取$g$后，最大尺寸为$7$。二次光纤贡献$\Lambda^{99n(13)}$和光束积分$\Lambda^{99n(12)}$。

其次，对于固定在$a$附近的$g$，$P_a(g,g^{-1}vy)$对$v\in N_{<a}$与尺寸为一的$g^{-1}vy-1$的积分至多为$\prod_{i<a}( \pi^{2(k-1)}\Lambda^{4600n})$。在附近的框中选择$s\in Q_a$和$sg$，并将$(g,y,v)$替换为$(sg,sy,svs^{-1})$。$g^{-1}vy$位置不变。$Q_a$的三角作用使每个较早的相对坐标在其连续商上保持不变，因此它保留了$P_a$。通过较低的单能与$N_{<a}$结合，剩余的等距保留哈尔测度。因此我们可以将$g$装箱。在第$i$次积分中，利用哈尔测度的右不变性将一个支撑点$\nu_0$吸收到$y_0=\nu_0 y$中。将另一点写为$\nu n_i(v',\beta)y_0$，加上$\nu\in N_{<i}$。对于位置$x_0=g^{-1}y_0$和$x'=g^{-1}\nu n_i(v',\beta)y_0$，相对矩阵$(gx_0)(gx')^{-1}=n_i(v',\beta)^{-1}\nu^{-1}$是下单能倍$n_i(v',\beta)^{-1}$。对于新的紧密对中的相反坐标$c$的向量和原始紧密对中的光束向量，[(115)](#grh-eq-real-heis)给出它们配对的差异为$\bar c (v')^*ew$：下单能通过较早的各向同性向量改变第一个向量，这些向量与光束配对为零。因此$U_i$的上限是$\phi(e^*v')$。两个位置的相对矩阵以大小$14$界定移位的相关相对列。然后中心坐标花费$\Lambda^{16}$，体积纤维$\Lambda^{99n(20)}$，以及梁积分$\Lambda^{99n(19)}$。迭代证明了这个断言，并为因子$\pi^{2(k-1)}$留出了空间。

第三，在$j$处取一个头$w_p$和一个点$g$。将$P_j(w_p v g,x)^{-1}$积分到$v\in N_{<j}$上，其中$w_pvg$在$j$附近。结果最多就是

<a id="grh-eq-real-inverse-weight"></a>

$$
\Lambda^{10^6n^3}\prod_{a<j}\operatorname{fl}_a(p_a^{-1}).
\tag{159}
$$

在每一层将平移光束的早期各向同性条目设置为零。这最多施加$\varrho$个线性条件。 Weyl 步骤之后的第$a$个相对条目是$-p_a(v')^*ew$乘[(115)](#grh-eq-real-heis)。这给出了缩放梁$-\bar p_a e^*v'$和柱测量因子$\operatorname{fl}_a(p_a^{-1})$的倒数界限。要限制缩放后的相对列，请首先将基点放入框中。近点平移因子作为残余等距，随后是较低的单能。残余等距与头部交换，其共轭保留了下哈尔，因此允许这种基数变化。在$a$层，让$y=(n_a(v',\beta)\nu)g$和$\nu\in N_{<a}$，并取$s=(n_a(v',\beta)\nu)^{-1}$，所以$sy=g$被装箱。通过$a$为共轭头写上$\bar p$。第二个方框点是$s'\in Q_{a+1}$的$s'w_{\bar p}^{-1}y$，因为$w_{\bar p}^{-1}$是穿过该楼层的原始头部。设置$C=(sy)(s'w_{\bar p}^{-1}y)^{-1}$。它的第一个$a+1$帧列是$s e_i^*$列乘以$\mathop{\mathrm{diag}}(\bar p_0,\ldots,\bar p_a)$，然后是上单位三角矩阵。对于最后一列的每个条目$u$，相对行至$a-1$和行$u$的小调等于

$$
\left(\prod_{i\le a}\bar p_i\right)(s e_a^*)_u .
$$

实际上，$s e_i^*$ 列的第一 $a$ 相对行是下单三角形，最后一列为零。$C$ 的条目的大小最多为 $7$，因此这些次要产品和主要产品的大小最多为 $9n$。除以前面的主积（其逆的大小为 1），将 $\bar p_a s e_a^*$ 和 $\bar p_a$ 限制为大小 $10n$。减去单位列得出 $-\bar p_a(s-1)e_a^*$ 的大小 $10n+1$。这里的 $s=\nu^{-1}n_a(v',\beta)^{-1}$ 是列估计中允许的较早的较低翻译。该尺寸的中心坐标、体积光纤和光束估计的总指数小于 $10^6n^2$。早期的因子在当前残差组下是不变的。乘法证明[(159)](#grh-eq-real-inverse-weight)。

<a id="grh-heading-140"></a>

##### Plancherel 和两个不同的阶段。

在用于纤维绑定的坐标中，考虑

$$
T(v)=\int\psi(\xi h(v+y,z))F(z)\,d\delta(z).
$$

测度$\delta$是地板实际轨道点的二次定律，并且标量幅度$F(z)$是明确定义的，因为平均核在该点的稳定器下是不变的。在坐标$(a,t,u,w,u')$的两个副本中，保持固定变量$p=(t,u)$和$p'$固定。涉及$v$的残差变量$a,u'$的相位项仅取决于第二个副本中的$p'$，并且可以在积分$p'$之前去除绝对值。对$w$的剩余依赖正是$z$的正交坐标中的欧几里得傅里叶变换。 Cauchy--Schwarz 首先在残差$z$-变量中，然后在$p'$中，以纤维帽作为权重，给出

<a id="grh-eq-real-floor-plancherel"></a>

$$
\int |T(v)|^2 d\nu_0(v)
 \le M_{\nu_0}M_\delta
       (\pi^2/|\xi|^2)^{k-1}\int |F(z)|^2d\delta(z)
\tag{160}
$$

在相应的盒子上。这里$M_\delta,M_{\nu_0}$是集成光纤帽。自$\psi(z)=\exp(2i\Im z)$以来，每个复坐标的因子是$\pi^2/|\xi|^2$，并且度量是普通的勒贝格度量。如果平移自变量的大小为$i$，则非零被积函数的轨道向量的大小为$i+6$：使用下一个近框中的代表将其写入，并将该代表的逆应用于固定框架向量。因此[(160)](#grh-eq-real-floor-plancherel)中的上限最多为$\Lambda^{99n(i+12)}$。

对于$a$级的海森堡相位，也可以使用

$$
\sigma_{\mathsf U}(h n_a(v,\beta)h^{-1})
          =-h_{\rm Herm}(v,h^{-1}f_{a+2})\qquad(h\in G_{a+1}),
$$

其中$\sigma_{\mathsf U}$是简单上对角线项的总和。这是[(115)](#grh-eq-real-heis)中的第$a$个简单条目；其他简单的条目消失了。将非空支撑置于其中一个点的中心。如果第一个变换后的参数的大小为$i$，并且缩放后相对列的差异为$u^{-1}$，大小为$l$，则上述配对中的字符差异$\xi\sigma_{\mathsf U}$的线性变量在居中后为$-\bar u\xi v$。中心坐标与其列边界整合。在剩余变量中应用[(160)](#grh-eq-real-floor-plancherel)最多花费

<a id="grh-eq-real-heis-plancherel"></a>

$$
(\pi^2/|\xi u|^2)^{k-1}
 \operatorname{fl}_a(u)\Lambda^{100n(i+l+31)}
\tag{161}
$$

乘以针对$\theta_{a+1}$积分的下一个上平均值的平方范数。事实上，矢量光纤帽是$\Lambda^{99n(i+12)}$和$\Lambda^{99n(l+6)}$，中心宽度成本$\Lambda^{l+2}$。所有居中翻译均保留$\eta_a$。

对于$j\le\varrho$，定义

$$
\mathfrak D_j(x)=
 \Lambda^{3\cdot10^6 n^3}
 \left(\prod_{a<j}\operatorname{fl}_a(p_a^{-1})\right)^2
          Z_0(K^1,x)Z_j(K^{w_q^{-1}w_p},x).
$$

对于标量权重$|\omega|\le1$，令$F_j(x)=\int|\mathcal F_j^\omega(x,g)|\,dm_j(g)$；让$F_j^+(x)$具有两个楼层积分内的绝对值。需要时，相同的符号包括混合内核$V,V'$。相关的不等式是

<a id="grh-eq-real-two-phases"></a>

$$
\begin{array}{ll}
 F_j(x)^2\le(\pi^2/|\xi|^2)^{k-1}\mathfrak D_j(x)
   & \omega(z)=\psi(\xi Z(z)_{jj}),\\
 F_j(x)^2\le(\pi^2/|\xi|^2)^{k-1}\mathfrak D_j(x)
   & \omega=1,\quad j=i+1,\quad \xi=p_i^{-1}-q_i^{-1}\ne0 .
 \end{array}
\tag{162}
$$

第一种情况使用$Z(\sigma\tau^{-1})_{jj}=h(\sigma^{-1}f_{j+1},\tau^{-1}f_{j+1})$。当两个上平均值非零时，常见的残差元素分别将$g,w_p^{-1}g$放入尺寸$60n^2,99n^2$中。对于这个断言，写一个近似代表作为剩余等距乘以较低的单能。通过扩展两个盒装矩阵的乘积的相应次要数，主要次要数以$L^{9n}$为界。在这些小数中插入一个其他行也会将每个部分头乘积乘以相应的相对列$L^{9n}$。乘以反偏积的成本$L$。对相反的列进行回代，然后是逆的伴随恒等式，给出两个规定的大小。残差元素作用于两个二次测量而不改变它们的配对。二次估计[(160)](#grh-eq-real-floor-plancherel)和柯西-施瓦茨现在用其两个一层平方范数的乘积和平方因子$(\pi^2/|\xi|^2)^{k-1}\Lambda^{10^6n^3}$来限制双重平均值。针对权重$P_j(g,x)^{-1}$和$P_j(w_p^{-1}g,x)^{-1}$对 Cauchy--Schwarz 的$m_j$进行积分。通过中心词翻译第二个因子后，将[(159)](#grh-eq-real-inverse-weight)应用于两者。翻译通过残差组保留了$m_j$的商：沿着其与头部交换的上部因子分解不变的哈尔$m_{n+1}$。这就证明了第一个不等式。

在第二种情况下，$d=w_q^{-1}w_p$按$p_i/q_i$缩放$e_i$。$N_i$上的字符差异是$-\xi p_i\sigma_{\mathsf U}$。沿$\eta_i$展开$m_j$，将[(161)](#grh-eq-real-heis-plancherel)与$u=p_i^{-1}$套用；频率就有模数$|\xi|$。这是此步骤中的权重。将$w_{p,<i}$作为头部穿过$i-1$。在扭曲的一侧保留

$$
{\bf1}_{\{w_pg\ {\rm near\ at}\ j\}}\,
 \frac{P_j(g,x)}{P_i(w_{p,<i}g,x)}\,
                 |K_j^{d}(g,gx)|^2.
$$

两个权重与当前的$N_i$保持不变。在其支撑上，$g$和$w_pg$均位于$j$附近。为一个支撑点和其他每个支撑点选择上面代表的尺寸$60n^2$。残差矩阵固定$e_i^*$，因此比较两个代表以大小$200n^2$限制居中的第$i$个相对列，包括来自头部的因子$p_i$。因此[(161)](#grh-eq-real-heis-plancherel)中的指数最多为$10^6n^3$。在这个不等式之后，分子$P_j$抵消了一层界限$B_j/P_j$。将$i$处的[(159)](#grh-eq-real-inverse-weight)应用到剩下的分母上。在未扭曲的一侧，柯西-施瓦茨被积函数为$C_i(g,x)/P_j(w_p^{-1}g,x)$，对$\theta_{<j}$积分后，$C_i$项为$Z_0(K^1,x)$。在$j$处涂抹[(159)](#grh-eq-real-inverse-weight)。[(161)](#grh-eq-real-heis-plancherel)中的因子$\operatorname{fl}_i(p_i^{-1})$在扭曲的一侧完成了$a<j$的乘积，证明了第二个不等式。

<a id="grh-heading-141"></a>

##### 融入岗位。

我们在$x$中给出了尾部所需的积分边界，因为单独的有界框估计给出了正中间维度中的不可积分损失。对于未平均的内核放置

$$
\mathfrak N(K)=\iint |K(g,y)|^2
              \,d\theta_{<n+1}(g)d\theta_{<n+1}(y).
$$

对于将$L'\ge R_c$装订在$x-1$上的尺寸，与$\Lambda'=(L')^2$装订，则有

<a id="grh-eq-real-position-self"></a>

$$
\int_{\text{大小}(x-1)\le L'} Z_j(K,x)\,d(\lambda x)
 \le n\,\pi^{2(k-1)\varrho}(\Lambda')^{4600n\varrho}
                     \mathfrak N(K).
\tag{163}
$$

要看到这一点，请按照海森堡乘积的升序顺序设置$M=\lambda dg$、$M=\eta_{<a}*\rho_a$和$\rho_a=\eta_a*\cdots *\eta_{\varrho-1}* \theta_{<n+1}$。在第$a$个加权平方中使用替换$y=g x$并在第二个变量中分解$M$。上述第二个加权积分将其贡献限制为$\prod_{i<a}K_i$，其中$K_i=\pi^{2(k-1)}(\Lambda')^{4600n}$。具体来说，$K_{a+1}(g,\nu y)$与$K_{a+1}(g,y)$的不同之处在于$\nu\in N_{<a}$具有单一特征，并且其非零力$g$接近于$a+1$，因此对于权重估计而言接近于$a$。剩余积分为

$$
D_a=\iint |K_{a+1}(g,y)|^2\,{\bf1}_{\{m_a(g,y)>0\}}\,
                    d\rho_a(y)d\theta_{<a+1}(g),
$$

其中，$m_a(g,y)$ 是$v\in N_{<a}$ 的尺寸，$g^{-1}vy-1$ 的尺寸为 1，位于$L'$ 的底部。对于$a<\varrho$，展开$\rho_a=\eta_a*\rho_{a+1}$。其内积分在$n'\in N_a$以上，有$m_a(g,n'y)>0$、$K_{a+1}(g,n'y)\ne0$。固定其中一个$n_0$，然后选择$\nu_0,\nu'\in N_{<a}$，使$x_0=g^{-1}\nu_0n_0y$和$x'=g^{-1}\nu'n'y$位置在框中。选择$tq\in Q_{a+1}$，将$g_0=tq g$框起来，其中$t\in Q_{a+1}\cap G_a$和$q\in N_{<a}$。然后

$$
(g_0x_0)(g_0x')^{-1}=\nu\,t n_0(t n')^{-1}
                   \qquad\text{对某个 }\nu\in N_{<a},
$$

因为$N_a$和$G_a$归一化了$N_{<a}$。减一得到$g_0(x_0-x')(g_0x')^{-1}$。第一次相乘后，其因子的大小最多为$4$和$8$，因此整个矩阵的大小最多为$4+8+1\le14$。这里$(g_0x')^{-1}$使用了伴随恒等式。这提供了[(161)](#grh-eq-real-heis-plancherel)中的居中列。自$a\ge j$以来，扭曲$d$与$N_a$可交换。因此，第二个参数的移位的字符差异是$\sigma_{\mathsf U}$，并且$\xi=u=1$和大小$1,14$处的成本恰好是$K_a$。

结果具有指标$m_{a+1}(g,y)>0$，当前面的$N_a$支撑具有正测度时该指标成立。由$\sigma\in G_{a+1}$进行的同步翻译保留了该指示符，因为$\sigma$归一化了$N_{<a+1}$并保留了其哈尔。通过该子群分解$M$表明$y\mapsto\sigma y$保留了左$N_{<a+1}$不变函数的$\rho_{a+1}$-积分。这吸收了它对第二个变量的作用。它对$g$的作用将$\theta_{a+1}$添加到$\theta_{<a+1}$，得到$D_a\le K_aD_{a+1}$。在$a=\varrho$处丢弃该指标并使用 Jensen 不等式计算剩余的紧凑组平均值。该组的概率为哈尔测度，并且左不变性吸收了第二个参数中的紧凑平移。所得界限为$D_{\varrho}\le\mathfrak N(K)$。因此，最多$n$个展开的正方形中的每一个都以没有$n$的右侧为界，证明[(163)](#grh-eq-real-position-self)。

让$f_0(x)\le F_j^+(x)$并假设$f_0^2\le e_0^2\mathfrak D_j$位于$x-1$中给定的尺寸-$L'$带上。应用柯西-施瓦茨和[(163)](#grh-eq-real-position-self)。上测度$w_q^{-1}w_p$下第二个核的变化具有因子$\prod_{a<j}|p_a/q_a|^{2(k+2(\varrho-a))}$：在Weyl定律中，它恰恰是密度和$dc$中标量枢轴的变化。在平方根中，该因子乘以$\kappa_j\prod_{a<j}\operatorname{fl}_a(p_a^{-1})$等于$\prod_{a<j}|q_a|^{-1}\le L$。由此可见

<a id="grh-eq-real-position-band"></a>

$$
\begin{aligned}
 &\kappa_j\int_{\mathrm{band}}f_0\,d(\lambda x)\\
 &\qquad
 \le e_0\pi^{2(k-1)\varrho} L^{3\cdot10^6n^3+2}
    (L')^{10^5n^2}
                 \sqrt{\mathfrak N(K^1)\mathfrak N(K^{1}_{V,V'})}.
\end{aligned}
\tag{164}
$$

在第二个因子中，右侧的内核未扭曲，因为其变量变化因子包含在左侧。

要获得所有职位的可积专业，请输入$T_i=tL^{11ni}$，$t\ge1$。外壳$i$是$\max |(x-1)_{ab}|\le T_{i+1}^{99n}$，去掉前面的外壳尺寸。如果是$i\ge1$，则该壳上的非零平均值要求处于或高于$j$的紧密对范围之一的面积最多为$\pi/T_i^2$。事实上，否则在每个这样的范围内选择模数至少为$1/T_i$的相反坐标$c$，将其接近的对重新缩放$c^{-1}$，并将两个实际参数移入范数框。所得向量在基数$T_i$中给出大小最多为$6$的归一化相反列，并将它们的差异限制在该大小的相对单能性下。对于较早的专栏，从$T_i\ge L^{11n}$开始，从头小调中可以得出相同的断言。三角顺序的反向替换限制了相对单能负$1$，及其由伴随恒等式的逆，大小为$6+4+(12+8)\varrho$。然后，两个盒装矩阵的大小为$99n$和$x-1$，这是矛盾的。

加权柯西-施瓦茨在面积上限为$\sigma_0$的地板上，通过积分$P_a/P_{a+1}$和加权平方$C_a$，给出其平方范围内的因子$\sigma_0^s$。如果上限出现较晚，则展开$B_a$并将此不等式应用到后面的楼层。中间的反体积积分最多花费$\Lambda^{10^4n\varrho}$，已经包含在$\mathfrak D_j$中。没有反体积的地板质量边界，通过大小-$7$二次估计和$k-1$梁坐标至多为$R_c^{24(k-1)+2574n}$。因此$F_j^+(x)^2\le e_i^2\mathfrak D_j(x)$在壳$i$上，

$$
e_i=(\pi R_c^{24})^k R_c^{9999n}T_i^{-s}.
$$

在$t=1,i=0$处，相同的界限不使用上限。对于$t>1,i=0$，假定与$e_0=(\pi R_c^{24})^k t^{-s}$有界。在[(164)](#grh-eq-real-position-band)中插入$L'=T_{i+1}^{99n}$会产生一个几何和，其边界是其第一项的两倍，因为$s>10^9 n^3$。若$\|V'\|_2\le\epsilon |I|^{1/2}$，则$\sqrt{\mathfrak N(K^1)\mathfrak N(K^{1}_{V,V'})} \le \epsilon(\lambda |I|)^2$由商测度恒等式与柯西-施瓦茨。因此归一化界限是

<a id="grh-eq-real-shell-estimate"></a>

$$
\frac{\mathop{\mathrm{vol}}U(k)}{\mathop{\mathrm{vol}}U(r)}
 \frac{\kappa_j\int f_0\,d(\lambda x)}{(\lambda |I|)^2}
 \le \Theta L^{10^9n^4} R_c^{24k}
       t^{9.9\cdot10^6n^3-s}\epsilon.
\tag{165}
$$

这里$\Theta=(\mathop{\mathrm{vol}}U(k)/\mathop{\mathrm{vol}}U(r))\pi^{(2\varrho+1)k}$。第一壳半径、地板质量和几何和的损失包含在$L^{10^9n^4}$中：它们的指数最多为$3\cdot10^6n^3+2+11n(9.9\cdot10^6n^3)+9999n+1$。取$t=1$证明了正主数的绝对可积性，包括混合核的正主数。

将[(165)](#grh-eq-real-shell-estimate)应用于[(162)](#grh-eq-real-two-phases)中的任一阶段，并与$t=\max(1,R_c^{24}|\xi|)$一起。如果$t>1$，则第一层假设由$(\pi/|\xi|)^{k-1}\le (\pi R_c^{24})^k t^{-s}$得出。除非$p,q$的所有头部部分乘积的绝对值至多为$R_c^{9n}$，否则该形式将消失，由支撑上的次界所限制。选择$L$作为$R_c$与头部分积的绝对值倒数中的最大值。输入$\ell_K(a)=a^K\min(1,a^6)$和$H_j(p)=\prod_{i<j}\ell_{n^6}(|p_0\cdots p_i|^{-1})$。然后$L^{10^9n^4}\le L^{n^6} \le R_c^{9n(n^6+6)(2j+1)}H_j(p)H_j(q)$。由于$s-9.9\cdot10^6n^3\ge k-n^7+6$和$R_c^{24}/t\le|\xi|^{-1}$，估计给出

<a id="grh-eq-real-band-bound"></a>

$$
|\mathcal J_j^\omega(p,q)|\le
   \Theta b^{2000n^9}\ell_{k-n^7}(|\xi|^{-1})H_j(p)H_j(q)
\tag{166}
$$

在这两种情况下。指数$2000n^9$包含$(6n+2)(24n^7+9n(n^6+6)(2j+1))$，且与$k$无关。

<a id="grh-heading-142"></a>

##### 共同枢轴和底部能量。

对于绝对值大于一组的公共最终条目

<a id="grh-eq-real-top-vector"></a>

$$
\begin{aligned}
 \mathcal C_V(g)&=\int_G V(y)\otimes V(g^{-1}y)^*\,dy,\\
 \Xi(p)&=
 \frac{\sqrt{c_G}}{|I|}
 (|p_\varrho|^2-1)_+^{(k-1)/2}
 \prod_{a<\varrho}|p_a|^{k-1+2(\varrho-a)}
                  \mathcal C_V(w_p t(p_\varrho)).
\end{aligned}
\tag{167}
$$

当$|p_\varrho|\le1$时设定$\Xi(p)=0$。在$|c|>1$上，在$x_0,z$所跨越的平面上取$t(c)$，有对角项$-\bar c,-c$和非对角项$\sqrt{|c|^2-1}$，作为其正交补上的恒等式。因此它的最后一帧配对是$c$。顶部形式是$J_{\varrho+1}(p,q)= \langle\Xi(p),\Xi(q)\rangle$，因此在固定的最后一个枢轴上是半正定的。它是连续的。为了验证$y$中的局部紧凑支撑，通过贝塞尔单能将两个切割点移动到标准球$R_c$中。现在，两个逆框架每列的范数最多为$R_c$。它们的交叉格拉姆矩阵是$L^*\mathop{\mathrm{diag}}(p_0,\ldots,p_{\varrho-1},c)L'$，其中$L,L'$是上面两个单位三角框架矩阵。前导$\varrho$方块中的消除限制了前导块$L,L'$，因为枢轴$p_a$局部限制在远离零的位置。交叉格拉姆矩阵的最后一行和一列通过两个具有相同枢轴的三角形系统将$L,L'$的最后一列限制起来。因此原来的两个逆框架是有界的。它们的各向同性列包括$y^{-1}e_a$和$y^{-1}e_a^*$的非零倍数，因为$t(c)$固定了这些坐标。第一帧包括$y^{-1}z$。对负方向使用的范数估计超出了这些列的界限$\|y\|$。该论证仅使用前$\varrho$个主元，因此它也限制了积分，因为$|c|$趋于 1。然后前因子趋于零。如果将$t(c)$替换为最后一帧配对$c$的任意$t\in G_\varrho$，则顶部内积不变。当$|c|>1$时，紧致嘉当分解将$t=h\,t(c)\,h'$写成$h,h'\in H_0$。它们与头部交换，并且$V$的协方差和变量的哈尔变化统一地作用在两个槽中的张量上。当$|c|\le1$前因消失时。

[B.1](#grh-sec-open-cell-coordinates)节中的替换适用于[(165)](#grh-eq-real-shell-estimate)。在最后一步，紧凑平移统一作用于两个相关张量。在他们的格拉姆乘积中，两个哈尔因子$\lambda$取消了[(158)](#grh-eq-real-floor-form)中的$\lambda^2$。最后的商密度乘以$\mathop{\mathrm{vol}}U(k)/\mathop{\mathrm{vol}}U(r)$是$c_G(|c|^2-1)_+^{k-1}$，精确地给出[(167)](#grh-eq-real-top-vector)。因此对于$j\le\varrho$，

<a id="grh-eq-real-pivot-recurrence"></a>

$$
\mathcal J_j^{\,\psi(\xi Z_{jj})}(p,q)
 =\int_{\mathbf C}\psi(\xi c) J_{j+1}((p,c),(q,c))\,dc .
\tag{168}
$$

仍有待估计$J_0$。写

$$
\delta_{AB}(x)=\lambda\int_{\mathsf U\backslash G}
                            \langle A(y),B(yx)\rangle\,d\dot y .
$$

对偶和[(153)](#grh-eq-real-derivative-schur)处的空词给出$\int_G|\delta_{VW}(x)|^2\,dx\le \lambda^2 |I|^2/d$。乘以[(158)](#grh-eq-real-floor-form)的归一化和水平测量中的因子$\lambda$，最多给出$1/d$乘以[(157)](#grh-eq-real-haar-ratio)。逐点来说，

$$
|\delta_{VV}|^2\le|\delta_{VW}|^2+
                    2|\delta_{VV}|\,|\delta_{V,V-W}|.
$$

对于错误，使用[(165)](#grh-eq-real-shell-estimate)中的正混合大调，以及来自引理[B.2](#grh-lem-real-cutoff)的$j=0$、$t=1$、$L=R_c$和$\epsilon=b^{-5r^2}$。贡献的界限是

$$
2\Theta R_c^{10^9n^4+24k}b^{-5r^2}\le b^{-10}/d,
$$

从$d\Theta\le b^{4r^2}$和$(6n+2)(10^9n^4+24k)+11\le r^2$开始。这里的次数条件遵循紧对偶次数公式：紧对偶体积之比中的阶乘抵消了$d$的相应因子，而$\pi$的剩余幂为非正。在双参数约定中将权重差异限制为$L$，得到$d\Theta\le L^{r(r-1)/2}\le b^{2r^2}$。我们已经证明

<a id="grh-eq-real-band-bottom"></a>

$$
|J_0|\le (1+b^{-10})/d .
\tag{169}
$$

方程[(166)](#grh-eq-real-band-bound)、[(167)](#grh-eq-real-top-vector)、[(168)](#grh-eq-real-pivot-recurrence)、[(169)](#grh-eq-real-band-bottom)是附录[B](#grh-app-poisson)中加法求和的实位输入。

<a id="grh-page-local"></a>

<a id="grh-app-local"></a>

## C 局部比较

<a id="grh-heading-144"></a>

### C.1 主同余层上的两个矩

让$A^\flat$使用引理[B.2](#grh-lem-real-cutoff)的割贝塞尔函数。由推论[B.4](#grh-cor-real-absolute-tail)，对于每个$c,s$，核差异综合范数超过$c'$的总和至多为$\nu b^{-k^3 f}/2$。对这个总和进行平方可限制其平方和并给出

$$
\mathcal E(A_T-A_T^\flat,\Omega)
 \le \tfrac14|\mathsf G|\cdot\#\{c\}\, b^{-2k^3 f}
 \le b^{-30}E_1 .
$$

这里$|\mathsf G|\le g^{fr^2}$、$g\le b^{23}$、$d_c\ge\#\{c\}$、$r<2k$、$2k^3 f-23fr^2\ge30$。

使用理性判别式$D_n\bar D_n-N^2D_\varrho\bar D_\varrho$和[B.1](#grh-sec-open-cell-coordinates)节的链接。在非零判别式处，让$w$限制保留的单链接平方的总和除以$\nu^2$。取$C_0\ge E_1$，如果可能出现异常标志位置则取$C_0\ge\tau^{20}E_1$。如果省略某些环节，则要求$C_0\ge\tau^{12}E_0/X_0^k$，其中$X_0$是标记的向量固定约束的范数的乘积。对于$j$级，输入$d_j=j-\min(j,\varrho)$并

$$
V_j=
 \begin{cases}
 E_0& j=\varrho+1,\\
 \tau^{13-32j}E_1&0\le j\le\varrho .
 \end{cases}
$$

非零判别项的级别为$j=\varrho+1$。在退化部分，展开类截止并在公共幺幂子群的格商上积分。如果相对特征在那里不平凡，则平移会消除积分。由乘积公式可知，平凡性条件与有限性完全一致。然后第[B.6](#grh-sec-link-discriminant)节给出级别$0\le j\le\varrho$，在每个后续位置中具有非零第$j$个主小调和一个共同的范数一主系数。

选择具有有界实坐标系的两个固定坐标系单能格的模代表。令$F_\gamma$为该术语在$j$级的量规。其分子为框架不变量的实数绝对值与$N^f|N_{E/\mathbf Q}(D_j)|/N^{2fd_j}$的乘积中的较大者。其分母是相应全各向同性行跨度中前$\min(j,\varrho)$个共轭行的跨度的两个有限索引的乘积。命题[B.7](#grh-prop-real-large-class)和[B.9](#grh-prop-real-thin-class)将切割幅度除以$\nu$。在大类界限中，第[B.13](#grh-sec-finite-cell-energy)节的归一化使用$\prod_a c_a=v_E^n/S_0^2$，用$S_0=\prod_{v,a}l_{v,a}$和$S_1=F_{\rm sc}$。因此

$$
r_0^2=\frac{c_G^f S_1^2}{B_\infty^2 S_0^2},\qquad
 C_*=M_0N^{kf}g^{f\varrho(2k+2\varrho+1)}c_* .
$$

对于$d_I=B_\infty$和$v_E=m_E^f$，这给出了大类归一化。在这两种情况下，界限都是

$$
\alpha_j(\gamma)=\tau^2\left(
  \frac{V_j}{M_0 g^{2kf\min(j,\varrho)} F_\gamma^{k+1}}
                        \right)^{1/2},\qquad
 M_0=|\overline{\mathsf S}|\,\#\{c\}\,N^{-kf}.
$$

取两个代表来完成同一个$c,s,c'$。令$T^\circ$为公共链接正中间空间中的图像，要求两个分量都与中间负向量正交。写出$c_T=k-\dim T^\circ$和$D_T$作为它与类格的交集的判别式。对于$\gamma$，用$o_\gamma$表示该交点上的帧配对值的索引，用$s_\gamma$表示两个各向同性帧在一起的饱和度索引。设置$P_\gamma=D_To_\gamma s_\gamma$。附录[B.6](#grh-sec-link-discriminant)中的点阵比较给出

<a id="grh-eq-pair-input"></a>

$$
P_\gamma P_{\gamma'} X'^{\,2}
       \le (2/g)^{2if} F_\gamma F_{\gamma'},\qquad
  c_T\le i+d_j .
\tag{170}
$$

仅对于相等链路，整数 $i\ge0$ 为零。对于 $j=\varrho+1,\ i=0$，因子 $X'$ 为 $X_0$，否则为 1。

两项的可求和权重为

$$
w_{\gamma,\gamma'}=
 \frac{D_T^{-k-1}
     (g^{2f\min(j,\varrho)}o_\gamma s_{\gamma'})^{-k}}
      {M_0(2\tau^2)^{c_T}} .
$$

根据附录[B.7](#grh-sec-link-count)，它们在$j$级的超序对总数最多为$2\tau^2$。在班级人数的乘积中，用$F_\gamma F_{\gamma'}\ge D_T^2$作为指数$-1/2$的因子，用[(170)](#grh-eq-pair-input)作为指数$-k/2$的因子。这给出了

$$
\alpha_j(\gamma)\alpha_j(\gamma')
 \le \frac{\tau^4 V_j(2\tau^2)^{d_j}c_{\rm ind}^{\,i}}{X'^{\,k}}
             (w_{\gamma,\gamma'}w_{\gamma',\gamma})^{1/2}.
$$

这里$(2\tau^2)^{c_T}(2/g)^{ikf}\le (2\tau^2)^{d_j}c_{\rm ind}^{\,i}$。先因子最多为$C_0/\tau^3$。对于$j=\varrho+1,\ i>0$，请使用$\tau^{18}c_{\rm ind} E_0\le E_1$和$c_{\rm ind}\le1$。对于$j=\varrho+1,\ i=0$，只有省略时才会出现此错误，而$\tau^{12}E_0/X_0^k\le C_0$。对于$1\le j\le\varrho$，前因子至多为$\tau^{17-32j}E_1$，而例外位置假设在$j=0$处给出$C_0/\tau^3$。去除保留的平方后，算术几何平均值和权重总和最多给出$j$级误差

$$
2C_0/\tau\le C_0 b^{-30}4^{-(\varrho+1-j)}.
$$

使用$kf/4\ge31+\varrho+1-j$和$b\ge1000$。从零振幅开始按顺序连接简并能级。在每一步中，较低级别的总和和下一个级别的能量最多为显示的界限，因此放大的总和最多花费该界限的四倍。这给出了整个简并幅度的$C_0b^{-30}$。

将加权三角不等式应用于平方范数与$\epsilon=b^{-4}$，首先进行截断，然后进行简并部分。顶层错误给出

$$
\begin{aligned}
\mathcal E(A_T,\Omega)&\le (1+\epsilon)^2 w+
 b^{-30}C_0\bigl((1+\epsilon)^2+(2+\epsilon)(1+\epsilon^{-1})\bigr)\\
 &\le (1+b^{-4})^2w+b^{-12}C_0 ,
\end{aligned}
$$

因为括号最多是$8+4b^4$。用$w=0$代替[(18)](#grh-eq-off-energy)。

对于[(19)](#grh-eq-total-energy)，考虑$g_0$上方标记位置的一组$\Sigma$。在每个$w\in\Sigma$处，在标准动作或双重动作中固定一个非零帧向量。让$\Omega_\Sigma$由固定所有这些向量的元素组成，并附加限制，即在$g_0$上的某个选定位置，所有前导帧次要都是非零的。如果$\Sigma$由$g_0$以上所有选定的位置组成，则省略附加限制。对于$Y_\Sigma=b^{-6k|\Sigma|}E_0$，该集合上的单链二次和以$(1+b^{-4})Y_\Sigma$和[(136)](#grh-eq-finite-cell-single-link)为界，具有相同的标记向量条件。要应用$C_0=Y_\Sigma$的粗略估计，请注意$\tau^{20}E_1\le \tau^{-24}E_0\le Y_\Sigma$。仅当$|\Sigma|=f$、$X_0=g_0^f$和$\tau^{12}g_0^{-kf}\le b^{-7kf}\le b^{-6kf}$时省略链接。因此粗略估计意味着

<a id="grh-eq-fixingset"></a>

$$
\mathcal E(A,\Omega_\Sigma)
 \le (1-b^{-4})(1+9b^{-4})Y_\Sigma .
\tag{171}
$$

事实上$(1+t)^3+t^3\le(1-t)(1+9t)$换$0\le t=b^{-4}\le10^{-12}$。

通过对缺失位置数量的归纳来消除前导小数限制。令$\Theta\ge0$在$\mathsf G$上为正类型，每个子集上的质量至多为那里的能量，并支持固定$\Sigma$的规定向量。当所有$f$个位置固定后，其总质量$M$满足$M\le(1+9b^{-4})Y_\Sigma$，由[(171)](#grh-eq-fixingset)。假设要求更大的$\Sigma$并假设$M>(1+9b^{-4})Y_\Sigma$。在缺失的地方$w$，乘以非零向量的稳定指标，即排列表示的系数。这保留了阳性类型，并且感应在标准或双重作用中将质量限制在$b^{-6k}M$处。

令$w$处的剩余域具有大小$q$，并让$U,V$是定义前导$m'$行次要$V^{\mathsf t}s_w U$的两个矩形矩阵。对于$x=Ua$、$y=Vb$，令$\psi$为有限域的非平凡加性。如果$a,b\ne0$，两个固定向量边界意味着

$$
\left|\sum_s\Theta(s)\psi(y^{\mathsf t}s_w x)\right|
      \le q^{r/2}b^{-6k}M .
$$

将$\Theta$写为向量$v$的系数。其张量乘积与残基排列表示的平均$v\otimes\delta_x$和$v\otimes\widehat\delta_y$超过$\mathsf G$，傅里叶向量已归一化。平均值的内积给出总和除以$|\mathsf G|q^{r/2}$，直至共轭。它们的平方范数是两个稳定器质量除以$|\mathsf G|$，证明了柯西-施瓦茨的估计。如果是$a=0$或$b=0$，请使用$M$。

对$a$求和并对$b$求平均值，通过$\psi$的正交性计算小调的内核。$a=0$和$b=0$的贡献最多为$2M$。单个未成年人对此计数至少贡献了$q$个。由此可见，奇异次集的质量至多为

$$
q^{-1}\bigl(2+q^{m'+r/2}b^{-6k}\bigr)M\le3b^{-10}M .
$$

这里$q\le b^{11}$、$m'\le\varrho+1$和$11(m'+r/2)\le6k$遵循站立等级界限。因此至多$3(\varrho+1)b^{-10}M<b^{-4}M$位于$\Omega_\Sigma$之外，因为外面的每个元素在$w$处都有一个单一的前导小调。在$\Omega_\Sigma$上，质量最多为$(1-b^{-4})(1+9b^{-4})Y_\Sigma<(1-b^{-4})M$。这个矛盾证明了归纳法。

最后取$\Sigma=\varnothing$和$\Theta(s)=\|P^*\rho(s)P\|_{\rm HS}^2$。该函数为正型：即$A\mapsto\rho(s)A\rho(s)^*$下$PP^*$的希尔伯特-施密特系数。它在任何集合上的质量等于该集合上的能量[(17)](#grh-eq-unfold)。该主张正是[(19)](#grh-eq-total-energy)。

<a id="grh-heading-145"></a>

### C.2 层素数处的共轭平均

设$K$为标记处对处的有限积分群，$K_1=K(g)$为此处的归约核，$M$为有限比较的哈尔测度。单能相$\chi_g$由$\mathsf U K_1$支持；它是那里指定的单能字符，在右侧$K_1$下不变。放

$$
\kappa(K)=\int\left|\int_K\chi_g(yxy^{-1})\,dy\right|^2 dx.
$$

在[(132)](#grh-eq-finite-cell-conjugacy)中设置$Z=K$和$t=0$给出

$$
\kappa(K)\le M(K)M(K_1)
          \bigl(M(K)+2^{-\varrho-1}v_{\rm nu}\bigr),
$$

其中$v_{\rm nu}$是标记的整数环的乘积的非单位的加和体积。对于那些环$v_{\rm nu}\le 2f/g_0+2f/g_1\le b^{-9}$，归一化哈尔界限给出$2^{-\varrho-1}\le M(K)$。因此$\kappa(K)\le2M(K_1)M(K)^2$。不同的残差元素$t\in\mathsf G_j$具有不相交的陪集$k_tK_1$。每个陪集的内共轭平均值是恒定的，因为$K_1$在$K$中是正规的。将外积分限制为这些陪集并除以$M(K_1)M(K)^2$得到$\sum_t|\phi_t|^2\le2$，如投影估计中所使用的。

<a id="grh-sec-infinite-tests"></a>

### C.3 阿基米德位上的迹匹配

使用$G=U(p_+,p_-)$上[5](#grh-sec-hermitian-spaces)项的哈尔测度。在该测度中，具有 Harish-Chandra 参数$\lambda$的离散级数的形式度是具有相同参数\[[30](#grh-bib-olbrichdegree), Corollary 5.2\]的紧致表示的维数。对于半简单公式，用$U(1)\times SU(p_+,p_-)\to U(p_+,p_-)$。系数的绝对平方仅取决于$SU$因子，并且覆盖保留了紧群的概率测度和对称空间上的密度。紧凑尺寸同样不受$SU(r)$的限制而改变。因此$v$处的度为

$$
\frac{\prod_{i<j}|\lambda_i-\lambda_j|}
      {\prod_{i=0}^{r-1}i!}.
$$

我们使用\[[10](#grh-bib-clozeldelorme), §5.2\]的迹一伪系数$\phi_\lambda$。除了指定的分立系列之外，其痕迹在基本标准模块上消失。特别是，通过字符的标准模块扩展，它在其他无穷小字符处消失。在相同的正则积分无穷小特征下，不可约酉表示的形式为$A_{\mathfrak q}(\nu)$×\[[34](#grh-bib-salamancariba), Theorem 1.2\]。$SU$上的定理经过限制后适用于此，因为中心圆通过标量起作用，并且使用原始中心字符来扩展诱导字符。在嘉当基本公式\[[41](#grh-bib-voganzuckerman), Proposition 6.4\]中，分子是通过Levi Weyl群和紧Weyl陪集交替得到的。每个 Levi 块中的参数都是$\nu+\rho$的连续条目，因为$\nu$在块上是常数，并且正系统与抛物线兼容排序。它们的直径最多为$r-1$。因此，包含两个符号的块仅给出离散系列交替，最多具有一些相反符号间隙$r-1$，即使在紧凑的 Weyl 排列之后也是如此。它不能贡献指定的离散序列，其相反符号间隙超过$r-1$。如果所有块都是紧致的，则它们的 Weyl 群位于紧致 Weyl 群中，并且公式是具有这些参数的单个离散级数特征。这证明迹线也在单一频谱上读取指定的字符。这里使用伪系数的迹仅取决于椭圆特征，因为其规则的非椭圆轨道积分消失。

环面体积为一时，$\phi_\lambda$的正则椭圆轨道积分是逆元\[[20](#grh-bib-labesseendoscopy), §2.2\]处的离散级数特征。按$\lambda$相同的顺序选取两边的正根。紧嘉当上的特征公式有符号$(-1)^{p_+p_-}$，分子是$S_{p_+}\times S_{p_-}$与全根分母\[[13](#grh-bib-harishchandradsii), Theorem 16\]的交替。在稳定类中，对$p_-$条负特征线的作业求和。排列特征值会根据排列的符号改变分母。因此，交替项的总和是完整的$S_r$交替项，给出了带有符号$(-1)^{p_+p_-}$的逆元素的紧凑特征。这是\[[20](#grh-bib-labesseendoscopy), §§7.1--7.2\]的 Weyl 和，与\[[21](#grh-bib-labessecm), Lemma 4.6\]具有相同的归一化。特别是没有剩余的 Weyl 群因子。因此$(-1)^{p_+p_-}\phi_\lambda$与紧群上的踪迹一字符投影仪相匹配。

<a id="grh-page-crystalline-defect"></a>

<a id="grh-app-crystalline-defect"></a>

## D 行格上的晶体上循环

固定$E$的$v\mid\ell$位置，放$F_v=E_v$，写上$D_v=[F_v:\mathbf Q_\ell]=e_v f_v$。选择足够大的第[10](#grh-sec-denominators)部分的系数环$O$，以包含所有这些位置的局部系数场、$\ell^{f_v}-1$阶 Teichmüller 根，以及奇塞尔默估计所需的根。我们在局部计算和行上的关系中使用相同的积分块格。写$T_b$表示块格，写$P=T_b^\dagger$表示其泰特对偶，写$n_b=\mathop{\mathrm{rank}}_O T_b$。霍奇-泰特跳跃是一个过滤指数，因此$O(1)$具有跳跃$-1$，并且$O(1)$中的值的对偶性将$u$替换为$-u-1$。

令$U_\sigma$为行和字符块的跳转的并集，在与$v$处的系数嵌入相对应的复嵌入$\sigma$处读取。类$\mathcal C_v$由晶体个格组成，如果$\ell\nmid g$则在这些集合中具有跳跃。当为$\ell\mid g$时，它由潜在的晶体个格组成，这些格具有这些跳跃和公共有限标签的惯性歼灭子。这里，惯性消灭器是消灭潜在晶体周期惯性作用的多项式。对于给定的惯性元素，在有限比较中对每一列施加相同的多项式。在选定的特征系统中，列格是选定的行格和字符格的直接和。标记的列具有其跳跃多重集，并且传递到矩阵格进行左乘重复多重性。该类通过有理周期上的相应运算在有限和和稳定子格下封闭。因此，它包含这些矩阵格和每个选定的块，具有相同的惯性歼灭子处方。

对于格$P$，为子模块写$H_v(P)\subset Z_f(P)$，其杯相对于$Z_f(Y)$，对于$Y\in\mathcal C_v$，在[(58)](#grh-eq-local-loss)之前指定的每个配对中消失。更准确地说，我们使用每个$O$-双线性形式进入$O(1)$，其中共边界除以$\ell^a$是一个晶体上循环，并且每个$\mathbf Z_\ell$-线性泛函$O\to\mathbf Z_\ell$来读取杯子模$\ell^a$。该条件适用于每个$a\ge0$。定义$\operatorname{len}_\ell=e(O/\mathbf Z_\ell)^{-1}\mathop{\mathrm{length}}_O$，其中$e(O/\mathbf Z_\ell)$为系数环的分枝指数。特别是$\operatorname{len}_\ell(O/\ell O)=1$。

对于任何潜在的晶体$O$-格$P$，有限条件维数公式\[[6](#grh-bib-blochkato), Corollary 3.8.4\]给出

<a id="grh-eq-crys-defect-rank"></a>

$$
\mathop{\mathrm{rank}}_O Z_f(P)=\mathop{\mathrm{rank}}_O P+
          \sum_{\sigma\text{ 在下列对象上 }v}\#\{\text{下列对象的负跳跃 }P
                                             \text{ 在 }\sigma\}.
\tag{172}
$$

事实上，在有理上同调中，有限子空间的维数是德拉姆过滤的负部分的维数加上不变量的维数。传递给 cocycles 会增加表示的维度减去不变量的维度。系数域中有$D_v$个$F_v$的嵌入。积分有限上循环是有限自由的并且具有这个秩，如[10](#grh-sec-denominators)节中的有限条件计算。因此，对于整数$A\ge0$，

<a id="grh-eq-crys-defect-power"></a>

$$
\ell^A Z_f(P)\subset H_v(P)
 \quad\Longrightarrow\quad
 \operatorname{len}_\ell\bigl(Z_f(P)/H_v(P)\bigr)
       \le 2D_v\,\mathop{\mathrm{rank}}_O(P) A.
\tag{173}
$$

商是$Z_f(P)/\ell^A Z_f(P)$和$1+D_v\le2D_v$的商。

<a id="grh-heading-148"></a>

### D.1 跳跃窗口与剩余域上的弗罗贝尼乌斯

如[10](#grh-sec-denominators)节中那样使用$t_{\max}=5r$，并让$t\le t_{\max}$为实际字符串的长度。放

$$
Q_*=kt_{\max},\qquad \eta=h_2^2+1,\qquad
 W=4t_{\max},\qquad
 \delta_j=(2j+1)h_2-2t_{\max}.
$$

写出$b_2$为$N_1$至少$a/x_1$的最小倍数。在步骤$1\le j\le m$，两个中心是$B_j=b_1+\delta_j$和$G_j=b_2+\delta_j$。将$\varepsilon(\sigma)=1$放在所选的 CM 类型上，将$-1$放在其共轭上。如果$\tau$是$\sigma$的位置，则$\tau\in B$写$b_\tau=B_j$，否则写$b_\tau=G_j$。那么测试类和双块的跳转集分别包含在

<a id="grh-eq-crys-defect-windows"></a>

$$
[-\eta,\eta]\ \cup\ (-\varepsilon(\sigma))[b_\tau,b_\tau+W],
 \qquad
 [-\eta,\eta]\ \cup\ \varepsilon(\sigma)[b_\tau,b_\tau+W].
\tag{174}
$$

对于排名$r$行，具有多重性的跳跃是

$$
u_q(\sigma)=\lfloor t_{\max}/2\rfloor
    -\varepsilon(\sigma)(\varsigma_q(\tau)+w_j(\tau)),
 \qquad 0\le q<r,
$$

其中$\varsigma_q(\tau)=k/2-1-q$代表$q<k-1$，否则$h_2-w_{q+2-k}(\tau)$。这些是转移到接收表示中出现的块之后第[5](#grh-sec-hermitian-spaces)节的行参数。对于$q<k-1$，它们与$-\varepsilon(\sigma)w_j(\tau)$最多相差$t_{\max}$。对于$q\ge k-1$来说，数量$\varsigma_q+w_j$是$h_2$的奇数倍，绝对值最大为$(2m-1)h_2$。这样的条目共有$m$个，其移位绝对值在$[h_2/2,h_2^2]$处。$\sigma,\bar\sigma$处的两个条目的总和为$2\lfloor t_{\max}/2\rfloor$，因此它们一起最多为每个索引提供一次负跳转。在排名一的比较线上，该行具有跳转$z-1-\varepsilon(\sigma)c(\tau)$，其中$2z$是接收排名，$c(\tau)\le w_j(\tau)\le c(\tau)+t_{\max}-r$是接收排名，$z\le r$。它满足同样的大跳跃不等式并且没有小跳跃。该行是行家族的第一成员。字符串块有跳转$c\in\{0,\ldots,t-1\}$，其对偶有跳转$-c-1$。

大跳跃不等式给出了有符号绝对位置的区间$[w_j-t_{\max},w_j+t_{\max}]$。[(174)](#grh-eq-crys-defect-windows)中的下端点是$w_j-2t_{\max}$，所以这个区间及其平移1都符合。低跳及其变化符合$[-\eta,\eta]$。对于测试类和行块的对偶，每次负跳转最多为$-h_2/2$。低窗口中双行的跳跃次数，以每次嵌入的重数来计算，最多为$\lfloor n_bm/k\rfloor$。字符串情况使用更强的条件，其所有双跳转都位于$[-\eta,0]$。这些权重断言使用行权重公式和标记列的常见跳跃规定。

$F_v$处的 Kummer 图有未分支环$W(\mathbf F_{\ell^{f_v}})$、分支参数$e_v$，如果$e_v=1$则有指数$d_v=0$，否则为$d_v=v_\ell(e_v)+1$。当$F_v/\mathbf Q_\ell$无分支时，可取无分支。选择阶$\ell^{f_v}-1$的原根$\zeta\in O$。图表的标签都是未分支域的 Teichmüller 单位。在标签$z_0$处，对发送$\zeta$到$z_0$的系数嵌入求跳跃集的并集，并为每个上循环扩展的平凡商邻接零。这些标签上的图表弗罗贝尼乌斯是$z_0\mapsto z_0^\ell$。

要读取标签，请将嵌入$E\hookrightarrow \overline{\mathbf Q}_\ell$固定在$v$处。作用于系数环的伽罗瓦元素$\gamma$读取$E$的嵌入，该嵌入是通过将$\gamma^{-1}$应用于此嵌入而获得的，然后传输回$\mathbf C$。每个系数嵌入都有这样的提升。如果是$\ell\nmid N_1d$，那么字段$F_v$是未分支的，由$\zeta$生成。$\zeta$上具有相同值的两个提升读取$E$的相同嵌入。因此，非空标签上的中心和符号是单值的。如果是$\ell\mid N_1d$，则$v$处的所有厚嵌入都具有相同的符号。对于$\ell\mid N_1$，这是因为$K$在$\ell$处分裂，因此对$K$的两个限制位于不同的局部位置。对于$\ell=d$，素数到$d$分圆根的作用是$d$-弗罗贝尼乌斯的幂。两个粗的地方的异号，都是$-1$模$q_0$，需要$d$的幂才能得到$-1$模$q_0$。这里$d^2\equiv1\pmod{q_0}$而$1$和$d$都不是$-1$。

分支素数整除$N_1d$，因此对于大$x$来说至多是$Q_*$，因为它们可能的素因数是$q_0d$的固定因数。对于$\ell\le Q_*$，如果至少有$B$处的一个位置，则标记为粗体，当有一个时，使用其粗体标记，并将低窗口放大到$[-2b_2,2b_2]$。这会吸收带有任何标志的标签上的所有细跳跃。在分支情况下，可以在每个标签上使用常量粗符号，或者如果没有粗标签，则可以使用任一常量符号。在$\ell>Q_*$处，图表是未分支的，$\ell\ge7$处，原始的低窗口就足够了。

对于$\ell\le Q_*$，输入$J=\lfloor\log_\ell h_2^3\rfloor$。间距条件不包括弗罗贝尼乌斯位置$0,d_1,d_1+d_2$和$1\le d_1,d_2\le J$处的三个厚标签。为此，$\zeta_{N_1}$的质数到$\ell$部分位于$F_v$的未分支部分。因此，在素数到$\ell$分圆因子上，两个这样的提升读取的位置类别的比率，是它们的两个 CM 符号乘积的$\ell$倍的适当幂。更准确地说，如果$\gamma'\gamma^{-1}$通过幂$\ell^a$作用于这些根，那么比率$\tau_\gamma/\tau_{\gamma'}$在相同的因子上具有类别$\varepsilon(\sigma_\gamma)\varepsilon(\sigma_{\gamma'}) \ell^a$。事实上，$\sigma_\gamma$和$\sigma_{\gamma'}$通过逆伽罗瓦元素起作用，并且当其符号为负时，以CM代表任一嵌入，反转其分圆作用。以最后一个厚的地方为参考。若$\ell$为奇数，则中间位和第一位平方后的比值为$\ell^{2d_2}$和$\ell^{2(d_1+d_2)}$模$2^s$。由[(15)](#grh-eq-three-place)与索引$2d_2$和$2(d_1+d_2)$，中间的比率是恒等模$2^s$。这里$J\le12s$为大$x$，自$h_2=r^8$和$s=22\log_2 m$。但对于奇数$\ell$来说，

$$
2^{v_2(\ell^{2d_2}-1)}
 =2^{v_2(\ell-1)+v_2(\ell+1)+v_2(d_2)}
 \le 2(\ell+1)d_2<2^s .
$$

最后一个边界来自$\ell\le kt_{\max}=O(x^{10})$、$d_2\le J=O(\log x)$和$2^s\ge x^{11}$。如果是$\ell=2$，则中间和最后一位单独给出$4^{d_2}\equiv1\pmod{3^c}$，因为两者都是$-1$模$3^c$。$4$模$3^c$的阶数为$3^{c-1}>27s$，如下对$4^{3^u}-1$取$3$-adic赋值。这与$1\le d_2\le J$相矛盾。

<a id="grh-heading-149"></a>

### D.2 整性条件下的局部周期估计

下面的估计限制了同时在所有模量处定义$H_v(P)$的积分杯。写$B_*>G_*$为两个中心，$V_*$为大窗口的宽度，$\eta_*$为低半径。两侧的每个标签上都有相反的标志。该图表包括其嵌入到$G_{\mathbf Q_\ell}$中的组，并具有开放图像。

1.  *分离的厚标签。* 在晶体的情况下，假设厚标签在$[1,J]$中没有三个连续间隙的位置。假设符号不变或者图表没有$\ell\ge7$分支。设$W_*\ge V_*+4\eta_*$和$\eta_*\ge1$。如果

    $$
    \begin{gathered}
         G_*+V_*\le\eta_*,\qquad
         11(\ell^J+1)W_*\le B_*,\\
         2e_vB_*\le \ell^{J+1}X,\qquad
         8e_v\le\ell^{J+1},\\
         4(J+1+d_v+\lfloor\log_\ell(2B_*)\rfloor)W_*\le X,
       \end{gathered}
    $$

    然后$\ell^{10^4X(J+1)}Z_f(P)\subset H_v(P)$。

2.  *两种窗口尺寸。* 在带有$\ell\ge7$的晶体无分支情况下，假设$\eta_*\ge1$和

    $$
    W_*\ge V_*+4\eta_*,\quad 5W_*\le G_*\le B_*,
         \quad B_*<X\ell^2,\quad 2G_*<X\ell,\quad W_*\le X.
    $$

    然后$\ell^{10^4X(\lfloor\log_\ell(2B_*)\rfloor+1)} Z_f(P)\subset H_v(P)$。

3.  *很少有低跳。* 在晶体无分支的情况下，$\ell\ge5$设$A\ge0$为整数。对于每个中心$C$假设

    $$
    C+V_*+\eta_*\le(\ell-3)A,\qquad
        6(A+\eta_*+V_*)<C,\qquad \eta_*\ge1 ,
    $$

    并假设$0,C,-C$的$6(A+\eta_*+V_*)$内不存在$\ell$的非零倍数。如果$P$的每个嵌入在低窗口中最多有$\mu$次跳跃，则归一化长度最多为

    $$
    11f_v\bigl(\mu(A+1)+\mathop{\mathrm{rank}}_O(P)(V_*+1)\bigr).
    $$

    如果双方的跳跃都避开$[-A,0)$，或者所有双跳跃组都包含在$[-\eta_*,0]$中，则为零。

4.  *驯惯性处层素数。* 在$\mathbf Q_\ell$上，假设符号不变且有一个中心$C$。假设对于每个惯性元，允许的零化子包括$X^{E_0}-1$、$E_0=\operatorname{lcm}_{1\le i\le r}(\ell^i-1)$和一个次数最多为$N_0'$的超过$\mathbf Z_\ell$的一元多项式。对于对偶格，使用逆惯性元素处规定的多项式。放$\kappa=r^2(N_0'+1)^2$。若$C+6(V_*+\eta_*)+\kappa+2<\ell$，则

    $$
    \ell^{3\kappa+150(\eta_*+V_*+1)}Z_f(P)\subset H_v(P).
    $$

<a id="grh-heading-150"></a>

#### 周期格中常数的提升

写$p=\ell$。设$e,f_0$为图表子组$\Gamma'$的局部场$K'$的分枝度和残留度，如果$e=1$则置$\mathfrak d=0$，否则置$\mathfrak d=v_p(e)+1$。对于$F_v$的图表，这些分别是$e_v,f_v,d_v$。下面的驯服图表是在常见的驯服扩展上形成的。设$\mathfrak S=W(\mathbf F_{p^{f_0}})[[z]]\subset A_{\inf}$和$\mathcal E$为其爱森斯坦元素。其图像产生$B_{\rm dR}^+$中的过滤理想。格$D$中的晶体余环定义了平凡格$D$的延展。可以取商中的单个常数，或所有余环的平凡格作为商。标签$i$处的常数下方是$1\otimes c$到该标签的投影，$c$在此微商中。

我们回想一下证明中使用的周期格运算。在标签$i$处写$i-a$，标签$a$在弗罗贝尼乌斯下向后退一步。当$i-a$处类型$u$的每个不变周期泛函时，提升具有指数$o_a(u)$，根据提升的逆$a$倍弗罗贝尼乌斯平移进行评估，属于$\operatorname{Fil}^{o_a(u)}B_{\rm dR}$。这里，类型$u$的泛函将该标签处的原始整格带入$\operatorname{Fil}^{-u}B_{\rm dR}$。提升的深度对于图表子组的所有伽罗瓦个差异给出了相同的界限。$j$级表示$a<j$的标准指数$0$，$a\ge j$的标准指数$-u$。

<a id="grh-heading-151"></a>

##### 图表上的标量运算。

使用$\tau=[\epsilon^{1/p}]-1$和$\mu_\epsilon=[\epsilon]-1=\varphi(\tau)$作为$p$的兼容系统-统一的幂根。对于$K'$的均匀化器$\pi$，使用$\pi$的兼容$p$幂根来形成$z$，与$\theta(z)=\pi$。$\pi$除以$\Lambda=W(\mathbf F_{p^{f_0}})$的爱森斯坦多项式是$X^e+pG(X)$，其中$G(0)$是一个单位。因此$\mathcal E=p+z^e a(z)$和$a(z)=G(z)^{-1}$属于$\ker\theta$。其还原与$\xi=\mu_\epsilon/\tau$的还原具有相同的倾斜估值，因此两者产生相同的理想。对于每个$m\ge0$，都有一个图表元素取$z$至$[\epsilon]^m z$。在每个有限级别上，$X^{p^n}-\pi$的根的两种选择通过爱森斯坦不可约性共轭，紧致性给出了兼容系统上的单个元素。放$\mathcal E_m=\varphi^m(\mathcal E)$。写下$A_{\max}$来完成$A_{\inf}[\xi/p]$、$B^+=A_{\max}[1/p]$和$B=B^+[1/\mu_\epsilon]$的$p$-adic补全。我们在$B_{\rm dR}$中使用他们常用的嵌入。

我们记录了有关这些环的三个基本事实。放$\Xi=\xi/p$。关系式$p\Xi=\xi$给出$A_{\max}/p=(A_{\inf}/(p,\xi))[\bar\Xi]$。事实上，$pX-\xi$的多项式商是$p$-无扭转的，正如通过减少模$p$的关系并使用$\bar\xi\ne0$可以看出的。因此，通过对$n$进行归纳，可以从$A_{\max}$中被$p^n$整除的测试中取消$\Xi$中的一元多项式。包含式$z^e\in pA_{\max}$给出$\varphi(\mathcal E)/p\in1+pA_{\max}$。这样弗罗贝尼乌斯就连续延伸到$A_{\max}$。还有

$$
p^n A_{\max}\cap A_{\inf}=(p,\xi)^n A_{\inf}.
$$

对于该等式的反向包含，取$b\in p^nA_{\max}\cap A_{\inf}$并在$\mathcal O_{\mathbf C_p}$中选择$c\in A_{\inf}$和$\theta(c)=p^{-n}\theta(b)$。然后$b-p^n c=\xi d=p\Xi d$。从$p^{n-1}$整除性检验中取消$\Xi$，对$d$应用归纳法。最后，若$A_{\inf}$中有$\xi=pb+\nu c$，则

$$
p^n A_{\max}\subset A_{\inf}+\nu^n A_{\max}.
$$

对于$n=1$，将$A_{\max}$的元素表示为$\Xi$中多项式在$A_{\inf}$上的$p$进数和。减去$b$处的值并使用$p(\Xi-b)=\nu c$。迭代这个分解给出一般$n$的断言。

从$\theta(\varphi^m\xi)=p$到$m>0$，有一个

$$
\bigcap_{m\ge0}\ker(\theta\varphi^m)=\mu_\epsilon A_{\inf},
 \qquad
 \bigcap_{m\ge1}\ker(\theta\varphi^m)=\tau A_{\inf}.
$$

对于第一个等式，测试强制连续被$\xi,\varphi^{-1}\xi,\ldots$整除。部分产品以$p$为模的估值趋向于$\mu_\epsilon\bmod p$，因为$\bar\xi=\bar\tau^{p-1}$和$\overline{\mu_\epsilon}=\bar\tau^p$。交集是$p$饱和的，因此提升可整除模$p$反复证明了相等性。将其代入$\varphi(b)$即可得到第二个等式。特别是$\xi-p\in\tau A_{\inf}$。测试扩展到$B^+$：通过前面用$\nu=\tau,\xi$和$A_{\inf}[1/p]$的$p$-adic密度进行分解，对于任何$j,n\ge0$，

$$
B^+=A_{\inf}[1/p]+p^j\mu_\epsilon^n A_{\max}.
$$

事实上，首先近似阶$j+2n$，然后将两个分解应用于误差。采用$n=1$将内核测试转移到$B^+$，因为$\mu_\epsilon$在每个正或零弗罗贝尼乌斯测试中消失。与单一测试$\theta$相同的论证给出$\ker(\theta|_{B^+})=\xi B^+$。反复取消会转移这些可分割性的权力。特别是$\varphi(w)\in\mu_\epsilon^h B^+$意味着$w\in\tau^h B^+$。还有$b\in B$的极点标准：如果每$m\ge0$有$\varphi^m(b)\in t^{-H}B_{\rm dR}^+$，则$\mu_\epsilon^H b\in B^+$。将$\mu_\epsilon^H b=\mu_\epsilon^{-n}c$写成$c\in B^+$。如果$n>0$，则$c$上的所有测试都消失，因此取消一个因素$\mu_\epsilon$并重复。

$\mathfrak S$-线性映射$f\colon A_{\inf}\to A_{\inf}$延伸到$B^+$，保留$A_{\max}$。在$A_{\inf}[\mathcal E/p]$上将$f$应用于系数。清除$p$的公共幂并使用$\mathcal E$线性证明这是明确定义的。然后完成并反转$p$。令$\mathfrak S_B$由那些其乘法与$B^+$上的所有$\mathfrak S$-线性算子可交换且保留$A_{\max}$的元素组成。它包含$\mathfrak S[1/p]$并且在$B^+$中的$p$-adic极限下闭合，因为这些算子对于$p$-adic格$p^j A_{\max}$是连续的。

在 $\mathfrak S$ 上使用 $A_{\inf}$ 的 $(p,z)$ 进基 $(b_\alpha)$，坐标为 $\lambda_\alpha$ 和 $b_0=1$。这里的基是通过提升基模 $(p,z)$ 并进行连续的齐次展开来获得的。规则序列 $p,z$ 使得 $n$ 阶系数唯一模 $(p,z)$。确实减少了 $n$ 模 $p$ 的度关系，取消 $z^n$，然后分解 $p$ 并使用归纳法。对于此归纳， $px\in(p,z)^{n+1}M$ 意味着具有该规则序列的任何模块 $M$ 的 $x\in(p,z)^nM$，通过编写 $px=py+z^{n+1}w$ 并首先减少 $w$ 模 $p$。$(p,z)$ 的威特环是完整的，因为此过滤与 $(p,\xi)$ 过滤并列。因此，有限坐标和在二元拓扑中收敛。通过系数构造，扩展 $\widehat\lambda_\alpha$ 在 $\mathfrak S[1/p]$ 的 $p$ -adic 闭包中具有图像。他们的图像位于 $\mathfrak S_B$，而 $\widehat\lambda_0$ 通过换向和 $\widehat\lambda_0(1)=1$ 固定 $\mathfrak S_B$。这将 $\mathfrak S_B$ 与该闭合件标识为 Frobenius 稳定的。

对于$\nu=\mathcal E$或$z$，上面的分解给出

<a id="grh-eq-crys-scalar-reduction"></a>

$$
p^n\widehat\lambda_0(A_{\max})\subset
 \mathfrak S+\nu^n\mathfrak S_B .
\tag{175}
$$

特别是任何$b\in\mathfrak S_B$都是$\Lambda[1/p]$模$z\mathfrak S_B$的常数。其$\theta$-值属于$\theta(\mathfrak S)[1/p]$。对于固定$\Lambda$和$\theta(z)$的图表元素$g$，常量描述给出$(g-1)b\in zB^+$，因为$g(z)/z$是 Teichmüller 单位。如$\varphi^m b\in\mathfrak S_B$，$\varphi^m b$的$\theta$值由$g$固定。正弗罗贝尼乌斯测试因此在$(g-1)b/z$上消失并给出

$$
(g-1)\mathfrak S_B\subset z\tau B^+ .
$$

环$B^+$被$z$的幂分开。事实上$z^{e}$是$p(\Xi-\xi/\mathcal E)$的单位倍数。如果$y\in B^+$可被所有$z^n$整除，则通过$p$的幂归一化为$A_{\max}$的元素，并具有非零归约。使用一元多项式$(\Xi-\xi/\mathcal E)^m$从每个商中消去$p$。该约简可以被任意大次数的多项式整除，这是不可能的。由此可见$A_{\inf}\cap zB^+=zA_{\inf}$。事实上，该交集的元素的所有$\lambda_\alpha(r)$都位于$zB^+\cap\mathfrak S$中，因此位于$\mathfrak S$的最大理想$(p,z)$中。副词展开给出$r\in(p,z)A_{\inf}$。减去$z$的倍数，除以$p$，并在$p$饱和交点处迭代。自$B^+$中的$\mathcal E\equiv p\bmod z$，这证明了图表下降测试

<a id="grh-eq-crys-chart-descent"></a>

$$
\begin{aligned}
 z^n\mid\mathcal E^h r\ \text{在 }B^+
       &\ \Longrightarrow\ z^n\mid r\ \text{在 }A_{\inf},\\
 \tau z^n\mid\mathcal E^h r\ \text{在 }B^+
       &\ \Longrightarrow\ \tau z^n\mid r\ \text{在 }A_{\inf}
       \qquad(r\in A_{\inf}).
 \end{aligned}
\tag{176}
$$

对于第二个含义，首先对$r$应用正弗罗贝尼乌斯检验，对$m>0$使用$\varphi^m(\mathcal E)$的非零残基，并取消$\tau$。然后$z$的力量通过感应而下降。

<a id="grh-heading-152"></a>

##### 标量过滤和固定周期。

图表子组字段填写$K'=\theta(\mathfrak S)[1/p]$。如果一个周期的所有伽罗瓦个差值都在$\operatorname{Fil}^n$内，则它与$K'$模$\operatorname{Fil}^n$的元素全等。事实上，低于该顺序的任何主要术语都固定在分级部分中$\mathbf C_p(j)$。根据 Tate--Sen 的说法，这只能发生在$j=0$处，其中固定标量属于$K'$处。减去该标量就证明了这一说法。对于精确不变周期的相同论证给出$B_{\rm dR}^{\Gamma'}=K'$。

对于$c_j\in K'$和$y_j\in B^+$，$B^+$上保留$A_{\max}$的$\mathfrak S$-线性算子在应用于$y_j$时不能降低$\sum_j c_j y_j$的阶数。为了证明这一点，将$c_j$到$\mathfrak S[1/p]$的残数分别提升。若$m_j$为其最小多项式，则选择$q_j\in\mathbf Q_p[X]$和$q_jm_j'\equiv 1\bmod m_j$。在提升上迭代$X-q_j(X)m_j(X)$给出对$t$的每一次幂取模的近似值，因为多项式固定$c_j$并且那里的导数为零。近似值在$\mathfrak S_B$中。通过对$\theta$进行核测试并消去，所得和能被$B_{\rm dR}^+$中的$t^n$整除，可以被$B^+$中的$\mathcal E^n$整除。运算符与近似和中的标量以及$\mathcal E$进行交换。

特别是$B^{\Gamma'}=\Lambda[1/p]$。如果是$b\in B^{\Gamma'}$，则其所有弗罗贝尼乌斯次迭代都固定在$B_{\rm dR}$中，因此位于$K'$中。与$H=0$的极点测试给出$b\in B^+$。对$by-by=0$应用标量过滤守恒，将第二个$b$视为固定系数，表明每个这样的算子都与$b$可交换。因此$b\in\mathfrak S_B$，所以$b=b_0\bmod z B^+$为$b_0\in\Lambda[1/p]$。非零$b-b_0$是$\mathbf Q_p$上的代数，它的逆是其中的多项式。这将使$z$成为$B^+$中的一个单位。因此$b=b_0$。

将$\varphi^{-a}$写为$\iota_a$，然后写$A_{\inf}\to B_{\rm dR}$和$\mathcal K_a=K'(\iota_a(\mathfrak S),\mathfrak S_B)$。对于$v_j\in\mathcal K_a$，将$\sum_j\iota_a(r_j)v_j$中的$r_j$替换为$\lambda_\alpha(r_j)$，不能降低其德拉姆阶数。清除$\mathcal K_a$内$v_j$的公分母，将分子展开为$K'$、$\mathfrak S_B$、$\iota_a(\mathfrak S)$的乘积。共轭坐标$\varphi^{-a}\lambda_\alpha\varphi^a$与$\varphi^{-a}(\mathfrak S)$在$A_{\inf}$上交换；它的延伸与$\mathfrak S_B$交换。应用前面的标量过滤参数并取消公分母。在$a=0$这证明所有这些坐标都保留了值场点之间的关系，因为晶体泛函分隔了格的分数跨度。

<a id="grh-heading-153"></a>

##### 周期发生器。

令$T$为扩张格或微商，并让$H$以绝对值限制其跳跃。在固定基$T$中使用$B$上的不变晶体周期矩阵$P$。在每个弗罗贝尼乌斯索引$m$处，其霍奇形式为$P_m C_m=W_m\operatorname{diag}(t^{k_{m,s}})$，其中$P_m=\varphi^m(P)$、$C_m$对于$K'$可逆，$W_m$对于$B_{\rm dR}^+$和$|k_{m,s}|\le H$可逆。事实上，取$C_m$和整数$k_{m,s}$与$W_m$积分及其最小阶行列式。如果$\theta(W_m)$有核，则用$a_j=1$归一化最小支持向量$(a_s)$。$W_m$列的伽罗瓦方程意味着$(\chi(g)^{k_{m,j}-k_{m,s}}g(a_s))_s$再次位于内核中，具有相同的支持度和相同的第$j$个坐标。极小值使其等于$(a_s)_s$。$\mathbf C_p$的非零扭曲的塔特-森消失意味着$a_s=0$，除非$k_{m,s}=k_{m,j}$，而另一个$a_s$位于$K'$中。用这个组合替换第$j$列，然后除以$t$，增加$k_{m,j}$。这与最小决定性顺序相矛盾。由此产生的帧减少读出了霍奇-泰特跳跃，这给出了$H$的界限。所有这些索引处的$P_m$和$P_m^{-1}$的极点边界

$$
U=(\mathcal E\tau)^H P,\qquad U_*=(\mathcal E\tau)^H P^{-1}
$$

在矩阵环上$B^+$。特别是$UU_*=(\mathcal E\tau)^{2H}I$。以$\mu_\epsilon=u_0\mathcal E\tau$为单位$u_0$，弗罗贝尼乌斯关系为$\varphi(U)=u_0^H U F$，其中$F=\varphi(\mathcal E)^H P^{-1}\varphi(P)$。商$P^{-1}\varphi(P)$由图表子组按条目固定，因为两个基满足相同的伽罗瓦方程。因此它在$\Lambda[1/p]$上是可逆的，并且$\varphi(\mathcal E)$是$\mathfrak S_B$通过$p/\varphi(\mathcal E)$的$p$进数几何级数的单位。$U$的积分伽罗瓦关系由$P$的不变性以及$g(\mathcal E\tau)$和$\mathcal E\tau$的关联得出。通过在$y$的系数上扩展$\mathfrak S$-线性标量运算符，可以保留条件$Uy\in\mathcal E^{2H}(B^+)^d$（其中$d=\mathop{\mathrm{rank}}_{\mathbf Z_p}T$）。事实上，$m=0$处的霍奇形式将其表达为$C_0^{-1}y$行上的过滤条件，并且这些行的系数位于固定字段中。因此，标量过滤参数适用于这些行。

输入$h=2H$和$v=u_0^H$。定义$P_U=\{x\in A_{\inf}^d:\mathcal E^h x\in U\mathfrak S_B^d\}$和$P_U^+=\{x\in A_{\inf}^d:\mathcal E^h x\in U(B^+)^d\}$。自$p^{-1}\in\mathfrak S_B$以来，模块$P_U$在$A_{\inf}^d$中处于$p$饱和状态。它被分离为$(p,z)$，$z$是$p$-饱和度对$p P_U$进行单射模以及$A_{\inf}$的相应性质。具有代表$Uy_j=\mathcal E^h x_j$的$\mathfrak S$独立家庭$x_j\in P_U$是独立于$A_{\inf}$的。事实上，$x_j$之间的关系给出了$y_j$之间相同的关系，因为$U$是单射的。将每个扩展坐标$\widehat\lambda_\alpha$应用于它会给出与$\mathfrak S$中系数的关系，因为$y_j$在$\mathfrak S_B$中有条目。因此，原始系数的所有坐标都消失了。因此$P_U$的排名最多是$d$。正则序列$p,z$的齐次展开论证表明$P_U/(p,z)P_U$基的提升是独立的。这给出了模$(p,z)$的有限基。依次展开并取$\mathfrak S$中系数的极限，通过分离得到$P_U$的基。用$Q$表示其列，用$Z$表示其代表，如果排名低于$d$则添加零列。因此$UZ=\mathcal E^h Q$。

接下来我们将$P_U^+$与相同的基础进行比较。存在整数$k_1,k_2$，使得$Uy=\mathcal E^h x$、$x\in A_{\inf}^d$暗示$p^{k_1}y\in A_{\max}^d$，$Uw=\mathcal E^h b$、$w\in A_{\max}^d$暗示$p^{k_2}b\in A_{\max}^d$。第一个界限使用$\tau^h y=U_*x$，第二个界限清除$U$的分母。在这两种情况下，因子$a^h$、$a\mid\mu_\epsilon$均以成本$p^{2h}$清除。确实，$\xi(\xi-p)=p^2\Xi(\Xi-1)$是$\mu_\epsilon$的倍数，如$\xi-p\in\tau A_{\inf}$。多项式$\Xi^h(\Xi-1)^h$可以从$p$-完整性检验中消去。

对于这样的$x,y$和$\mathfrak S$-线性$f$，设$w_f=\mathcal E^{-h}U\widehat f(y)\in(B^+)^d$。采取$w=U_*\varphi^{-1}(v\mathcal E^h x)$。$U,U_*$的关系式给出$F\varphi(w)=\varphi(\mathcal E\tau)^h y$。由于$F$对于$B^+$是可逆的，所以正弗罗贝尼乌斯测试在$(B^+)^d$中给出$w=\tau^h y'$。因此

$$
Uy'=\mathcal E^h\varphi^{-1}(v\mathcal E^h x),
 \qquad F\varphi(y')=\varphi(\mathcal E)^h y .
$$

$A_{\inf}$上的图$f'=\varphi^{-1}f\varphi$是$\mathfrak S$-线性的。它的外延通过$A_{\inf}[1/p]$的连续性和一致性满足$\varphi\widehat f'=\widehat f\varphi$。应用扩展并使用$F$和$\varphi(\mathcal E)$在$\mathfrak S_B$中的条目给出$\varphi(w'_{f'})=v\mathcal E^h w_f$，其中$w'_{f'}=\mathcal E^{-h}U\widehat f'(y')$。

因此，所有$p^{k_1+k_2}w_f$的条目都位于$A_{\max}$中，并满足该集合内的递归$\xi^h b=\alpha\varphi(b')$，并具有$\alpha=(\xi/\mathcal E)^h v^{-1}$。对于$A_{\max}$、$p^{h+1}b\in A_{\inf}$中的任何此类设置。为了证明这一点，从$p^{h+1}b\in A_{\inf}+\tau^{h+1}A_{\max}$开始。如果是$p^{h+1}b'=c+p^n\tau^{h+1}d$，则应用$\alpha\varphi$并除以$\xi^h$。项$\alpha\varphi(c)$在$B^+$中具有$\xi^h$整除性，因此在$A_{\inf}$中被$\theta$检验并消去。除法后的另一项在$p^{n+1}\tau^{h+1}A_{\max}$中，因为$\varphi(\tau)=\xi\tau$和$\xi\in pA_{\max}$。近似值在$A_{\inf}$处收敛于$p^n A_{\max}\cap A_{\inf}=(p,\xi)^n A_{\inf}$。这证明了这一说法。有了$J=k_1+k_2+h+1$，我们统一得到$p^J w_f\in A_{\inf}^d$。

因此，对于每个坐标图$f=\lambda_\alpha$，我们有$p^J w_f=Q s_\alpha$和$s_\alpha\in\mathfrak S^d$。这里代表$p^J\widehat\lambda_\alpha(y)$在$\mathfrak S_B$中有条目。有限和$\sum_\alpha b_\alpha\widehat\lambda_\alpha(y)$近似$y$对任意$p^n A_{\max}^d$取模。首先对于$y$超过$A_{\inf}[1/p]$通过adic展开，然后对于一般的$y$通过$p$-adic近似，因为有限和中的算子保留$A_{\max}$。使用误差上的界限$k_2$，我们可以每$(p,\xi)^n A_{\inf}^d$对$\sum_\alpha b_\alpha Qs_\alpha$取模得到$p^J x$的近似值。如果行$L$满足$\Delta\mid LQ$和$p\nmid\Delta$，这些近似值给出$\Delta\mid p^J Lx$。事实上，$(\Delta,p^m)$对于每个$m$都包含$(p,\xi)$的幂，正如使用第一级估值模$p$所看到的那样。理想的$(\Delta)$是$p$-绝对封闭，因为它是$p$-饱和，而$A_{\inf}$是$p$-绝对完全。取消$p^J$给出

<a id="grh-eq-crys-row-descent"></a>

$$
x\in P_U^+,\quad \Delta\mid LQ,\quad p\nmid\Delta
 \quad\Longrightarrow\quad \Delta\mid Lx.
\tag{177}
$$

矩阵$Q$具有满秩。否则选择非零行$L$消灭其列，并将[(177)](#grh-eq-crys-row-descent)和$\Delta=z^n$应用到每个$\tau^h e_s\in P_U^+$，由$U_*$对应的列表示。将$z$的幂分离得到$L=0$。

在此基础上我们证明$p\nmid\det Q$。$\varphi(U)$的方程给出

$$
\varphi(Q)=vQ B_\varphi,\qquad
 B_\varphi\in M_d(\mathfrak S).
$$

确实，$(\mathcal E/\varphi(\mathcal E))^h F\varphi(Z)$代表$P_U$中的$v^{-1}\varphi(Q)$。这里$\varphi(\mathcal E)/p$位于$1+pA_{\max}$与$\mathcal E=p+z^{e}a(z)$和$z^{e}\in pA_{\max}$之间。它的逆是$\mathfrak S_B$乘$p$进数展开。取行列式并比较$p$的最大幂除以两侧得到$p\nmid\det B_\varphi$。矩阵$\lambda_\alpha(Q)$的行对$p$进行模缩减，跨越了$\operatorname{Frac}(\mathfrak S/p\mathfrak S)$上的整个行空间。事实上，一个常见的核向量模$p$，提升到$t\in\mathfrak S^d$，通过adic展开可以得到$Qt\in p A_{\inf}^d$，因此可以通过饱和度和基属性得到$t\in p\mathfrak S^d$。选择这些行中的$d$，形成一个具有非零行列式模$p$的矩阵$D$。

假设 $\bar Q$ 在倾斜上是奇异的。选择 $(A_{\inf}/p)^d$ 中支持度最小的核向量 $a$，将最大绝对值的坐标归一化为 $1$。固定 $\mathfrak S$ 的伽罗瓦群通过交换逐点固定 $\mathfrak S_B$ 的每个元素。$U$ 的积分伽罗瓦关系表明，对于每个这样的 $g$， $ga$ 再次位于内核中。应用于 $ga-a$ 的最小支持证明了 $ga=a$。让$\theta_j=\theta\varphi^{-j}$。组固定$\mathfrak S$是由$\theta_j(z)$生成的域$\operatorname{Frac}\theta_j(\mathfrak S)$和未分支系数的并集的固定器。通过减少倾斜模 $p$ 的分量并连续除以 $p$，映射 $\theta_j$ 一起将 $A_{\inf}$ 分开。这些字段随$j$增加，其估价环为$\theta_j(\mathfrak S)$。对于最后一个断言，积分商 $\theta_j(s)/\theta_j(r)$ 在 $\theta_j$ 下具有 $A_{\inf}$ 提升 $w$。将 $\lambda_0$ 应用于 $s-rw\in\mathcal E_j A_{\inf}$ 以获得 $\mathfrak S$ 中该商的提升。根据 Ax--Sen--Tate 固定场定理 \[[2](#grh-bib-axzeros), main theorem\]，对于倾斜的每个分量 $m$ 和所有足够大的 $n$，存在一个列 $s\in\mathfrak S^d$，其归约分量 $m+n$ 等于 $a$ 的分量 $m$。实际上，通过这个递增联合的元素来近似 $\theta_m([a_j])$ 到精度 $p$ 的每个坐标。

设$B_n=\prod_{j=0}^{n-1}\varphi^j(B_\varphi)$，因素按升序排列。弗罗贝尼乌斯等式给出$\bar Q\bar B_n a^{p^n}=0$。在成分$m+n$处，前面的选择给出$\theta_{m+n}(QB_n s)=0\bmod p$。每个标量坐标都保留理想的$(p,\mathcal E_{m+n})$，因此$\theta_{m+n}(DB_n s)=0\bmod p$也是如此。所选元件$s$的坐标为$1$。辅助恒等式给出$\det(\bar D\bar B_n)_{m+n}=0$。自$1+p+\cdots+p^{n-1}\le p^n$以来，非零元素$K=\overline{\det D\,\det B_\varphi}$满足$\det(\bar D\bar B_n)\mid K^{p^n}$。因此，$K_m=(K^{p^n})_{m+n}=0$对于每一个$m$都是矛盾的。

将[(177)](#grh-eq-crys-row-descent)应用于$\operatorname{adj}Q$的行现在给出$P_U^+=QA_{\inf}^d$。$U_*$栏给出$QQ'=\tau^h I$。近似地写出$U=p^{-n}R+\mu_\epsilon^h V$，$R$超过$A_{\inf}$，$V$超过$B^+$。从$\mu_\epsilon^h I=u_0^h UU_*$开始，$R$的列属于$P_U^+$。在误差项中使用$QQ'=\tau^h I$现在可以得到$U=QY$而不是$B^+$和$YZ=\mathcal E^h I$。同样，如果$g$固定$\Lambda$和$\theta(z)$，则$U$的伽罗瓦方程以及$g(\mathcal E)$与$\mathcal E$的关联将$\mathcal E^{-h}U g(Z)$的列放在$P_U^+$中。将它们写在$Q$的基础上，消去$U$，得到$g(Z)=ZG_g$，$G_g$超过$A_{\inf}$。

对于系数列$b$，为固定基中的向量写$[b]_T$并设置

$$
\nu_m(b)=\varphi^m(\tau)^{-H}[\varphi^m(Q)b]_T,
 \qquad n_s=\nu_0(e_s).
$$

这里$e_s$是第$s$个坐标列。对于不变周期泛函$\lambda$，矩阵恒等式给出

$$
\mathcal E_m^H\lambda(\nu_m(b))
     =(\lambda|_T P_m)\,\varphi^m(Z)b.
$$

第$\lambda|_T P_m$行由图表子组固定。环$\mathfrak S_B$是弗罗贝尼乌斯稳定的，因此每个$\varphi^m(n_s)$在图表值字段中索引为零处都有值。每$m>0$、$\mathcal E_m$都是一个 de Rham 单位。因此，坐标系向量属于零级格，在$m>0$处由$\lambda(\varphi^m x)\in B_{\rm dR}^+$在$(A_{\inf}\otimes T)[1/\tau]$内定义。

将$P_m^{-1}$的行作为泛函$\lambda_{m,s}$并乘以$\varphi^m(Y)$恢复系数列：

$$
\varphi^m(Y)\bigl(\lambda_{m,s}(\nu_m(b))\bigr)_{s}
      =\mathcal E_m^H b .
$$

如果$x$在零级格中，则选择$N_0$和$\tau^{N_0}x=[a]_T$。$QQ'$的恒等式给出$\tau^{N_0+H}x=\nu_0(Q'a)$。每当$\tau^k x=\nu_0(b)$和$k>0$时，应用正弗罗贝尼乌斯次幂和系数恒等式。定义测试将$\varphi^m x$的评估放在$B_{\rm dR}^+$中，将$\theta(\varphi^m\tau)=0$的评估放在$m>0$中。因此$\theta(\varphi^m b_s)=0$对于每一个正数$m$。上面的内核测试为每个$s$给出了$\tau\mid b_s$。这样我们就可以一次取消一个$\tau$，得到$x\in\sum_s A_{\inf}n_s$。在除以任何定位分母后，定位在$\mathcal E_m$处使这些生成器保持在值域点中。因此，局部格是由这些点在$A_{\inf}$上生成的。此外，$\varphi(Q)$的方程给出

$$
\varphi(n_s)=\mathcal E^{-H}
                  \sum_r(B_\varphi)_{rs}n_r .
$$

因此零级格的正弗罗贝尼乌斯平移位于局域格中。

<a id="grh-heading-154"></a>

##### 等级弗罗贝尼乌斯。

在局域格上，标签$i$处的级别$l$的标准边界表征了零级格的$\varphi^l$平移的标签$i$部分。对于这种等价性，人们可以在相关标签上采用霍奇框架。 Teichmüller 特征空间的投影在$B_{\rm dR}^+$上积分，并与图子群交换。在每个被加数上，不变霍奇框架在整基础上是$W\operatorname{diag}(t^{k_s})$，如上所述。它的双行具有类型$k_s$。任何不变泛函都是这些行与$K'$中系数的组合。普通积分坐标泛函是与$\operatorname{Fil}^{k_s}$中类型$k_s$行上的系数的组合。因此标准界限$-u$在指定地点使普通坐标在那里积分，而边界$0$使所有不变评估在那里积分。

如果$x=\varphi^l y$和$y$处于零级，则$y$上的正弗罗贝尼乌斯测试适用于$a<l$。在$a\ge l$处，$y$的分母$\tau^n$计算为一个单位，给出界限$-u$。相反，使用分母$\tau^n$和$\mathcal E_a$的有限乘积写出具有标准级别$l$边界的局部$x$。$a<l$和$\tau$的因数除以$\varphi^l(\tau)$的幂。在$a\ge l$处，标准边界在测试$\theta_a$处使每个普通坐标积分。所有其他$\mathcal E_b$和$\varphi^l(\tau)$都是该测试的单元，还有$\ker\theta_a=(\mathcal E_a)$。因此，在$A_{\inf}$中重复取消，就会在每$a\ge l$处从分母中删除$\mathcal E_a$。由此可见，$\varphi^{-l}x$在$(A_{\inf}\otimes T)[1/\tau]$中。所需的阳性弗罗贝尼乌斯测试到$l$恰好是$0$和$a<l$处的边界。后面的那些来自局部格上的那些，因为所有$\mathcal E_b$在正弗罗贝尼乌斯之后仍然是德拉姆单位。这证明了特征。

<a id="grh-heading-155"></a>

##### 过滤跨越。

对于$3e\le p^l$和$e A\le p^l\delta$，我们证明$p^{4\delta}$乘以$l$级格的每个值域点属于$\mathfrak S$-跨度的点，其伽罗瓦个差异在$\mathcal E$处的所有不变泛函下具有至少$A$阶。

在带有$\gamma z=q z$、$q=[\epsilon]$的图表子组中选择$\gamma$，并写入$\gamma Z=ZG$。将$\widehat\lambda_0$应用到$YZ=\mathcal E^hI$并取消$Z$，显示$Y$在$\mathfrak S_B$中有条目。将$p^{-h}Y$对$z\mathfrak S_B$取模，得到矩阵$B_0$除以$\Lambda[1/p]$除以[(175)](#grh-eq-crys-scalar-reduction)。然后将$D=B_0Z=I+zW_1$和$W_1$放在$\mathfrak S_B$上。从$\mathcal E^h(G-I)=Y(\gamma Z-Z)$开始，图表同余和[(176)](#grh-eq-crys-chart-descent)意味着$G-I\in z\tau M_d(A_{\inf})$。

我们构造$p^{c_n}D=A_n+z^nW_n$，其中$c_n=n-1+v_p((n-1)!)$、$A_n$对$A_{\inf}$积分，$W_n$对$\mathfrak S_B$积分。初始矩阵为$A_1=I$。等式$\gamma D=DG$给出

$$
A_n G-\gamma A_n
   =z^n(q^n\gamma W_n-W_nG)
   =z^n\bigl((q^n-1)W_n+z\tau R_n\bigr),
$$

根据图表一致性，其中$R_n$高于$B^+$。从标量恒等式[(178)](#grh-eq-crys-z-step)中选择$\alpha,\beta$。从$\mathcal E=p\bmod z$开始，乘以$\alpha$将右侧变成$z^n\tau(p^{1+v_p(n)}W_n+zR_n')$，并且$R_n'$除以$B^+$。左边在$A_{\inf}$，所以除以$z^n\tau$再除以[(176)](#grh-eq-crys-chart-descent)。将$\widehat\lambda_0$应用到所得的等式上。它给出$p^{1+v_p(n)}W_n=s_n+zW_{n+1}$，$s_n$超过$\mathfrak S$，$W_{n+1}$超过$\mathfrak S_B$。这给出了下一个近似$A_{n+1}=p^{1+v_p(n)}A_n+z^n s_n$。

输入$M=p^l$和$x_l=z^M/p^2$。由于$z^{e}\in p A_{\max}$，条件$M\ge3e$给出$x_l\in p A_{\max}$。将$\varphi^l$应用于近似值，得出

$$
\varphi^l(D)=V_0(x_l),\qquad
 V_0(X)=I+\sum_{n\ge1}p^{n-v_p(n!)}\varphi^l(s_n)X^n .
$$

这些系数是积分的。级数收敛于$x_l$，其$n$项比较通过递推误差在$x_l^n B^+$处。分离$z$的幂即可确定总和。级数$V_0$有常数项$I$，所以$\varphi^l(D)$在$A_{\max}$上可逆，$B_0$在$\Lambda[1/p]$上可逆。写出$\mathcal E=p+z L(z)$给出$\mathcal E_l=p(1+p\varphi^l(L)x_l)$。因此

$$
\begin{gathered}
 \varphi^l(Z)=\mathcal E_l^H C\,V(x_l),\qquad
 C=p^{-H}\varphi^l(B_0)^{-1},\\
 V=(1+p\varphi^l(L)X)^{-H}V_0\in
       \mathrm{GL}_d(\mathfrak S[[X]]) .
 \end{gathered}
$$

图表子组固定$C$。

对于$F\in\mathfrak S[[X]]$，在$\delta$次截断得到$p^{2\delta}F(x_l)=s+z^{M\delta}w$和$s\in\mathfrak S$、$w\in A_{\max}$。这里是$F(x_l)\in\mathfrak S_B$，因为它的部分和位于$\mathfrak S[1/p]$中。自$M\delta\ge e A$起，第二项在$p^A A_{\max}$中。因此应用$\widehat\lambda_0$和[(175)](#grh-eq-crys-scalar-reduction)给出$p^{2\delta}F(x_l)\in\mathfrak S+\mathcal E^A\mathfrak S_B$。将其应用到$V$和$V^{-1}$，得到$\mathfrak S$上的矩阵$N_+$和$N_-$，与$B^+$中的$p^{2\delta}V(x_l)$和$p^{2\delta}V(x_l)^{-1}$模$\mathcal E^A$一致。$N_-$和$p^{4\delta}I-N_-N_+$的列由$V(x_l)$携带到模$\mathcal E^A$的常量列，分别是$p^{2\delta}I$和零的列。他们通过$p^{4\delta}I=(p^{4\delta}I-N_-N_+)+N_-N_+$生成了一个包含$p^{4\delta}\mathfrak S^d$的模块。

评价公式中为$\nu_l$、$\lambda(\nu_l(b))=(\lambda|_T P_l)C V(x_l)b$。对于前面的列，右侧由图表子组模$t^A B_{\rm dR}^+$固定。矢量$\nu_l(e_s)$是$l$级值域点，并在$A_{\inf}$上生成该格。给定任何其他值域点$x=\nu_l(b)$，将坐标$\lambda_0$应用于该关系中的系数。关系保持和$\lambda_0(1)=1$给出$x=\nu_l(\lambda_0(b))$，系数在$\mathfrak S$中。这证明了具有两个$2\delta$损失的过滤跨越断言。

<a id="grh-heading-156"></a>

##### 共同修正。

在$j$级为$A_{\inf}$-扩展布勒伊-基辛格写$\mathcal M^{(j)}$。令$I_{j,i}\subset A_{\inf}$为乘数的理想值，将常量的$A_{\inf}$-跨度带入$A_{\inf}$-扩展的Breuil-Kisin格的$j$级和标签$i$的图像中。写$I_{j,i}^{[q]}=I_{j,i}+p^qA_{\inf}$。

让$N$表示局部周期格中值场点的$\mathfrak S$-模。通过将$\lambda_0$应用于从局部生成获得的关系，$N$的每个点都是$\mathfrak S[\mathcal E_j^{-1}:j\ge0]$上零级生成器的线性组合。特别是$\varphi(N)\subset N$。如果是$x\in N$，则清除分母写$r\varphi^{-a}x=\sum_s t_s x_s$和$0\ne r\in A_{\inf}$、$x_s\in N$。这样的分母存在，因为$\tau^H(A_{\inf}\otimes T)$位于$QQ'=\tau^{2H}I$的零级格中。应用$\varphi^a$给出$N$点之间的关系。在$\varphi^a(r)$上使用非零坐标$\lambda_\alpha$并将其应用于该关系的系数。应用$\varphi^{-a}$并按$\mu$进行评估。现在所有系数都在$\iota_a(\mathfrak S)$中，右侧值在$\mathcal K_0\subset\mathcal K_a$中，$\mu(\varphi^{-a}x)$的系数非零。因此这个值就在$\mathcal K_a$中。因此

$$
R\Bigl(\sum_s a_s n_s\Bigr)=\sum_s\lambda_0(a_s)n_s
$$

是一个撤回并保留每个标准指数。该公式与商图和系数环的作用进行交换。特别是它保留了标签$i$，其定义的 Teichmüller 特征值属于$\mathfrak S$。

现在让$f\in\mathfrak S\cap I_{j,i}^{[q]}$。与$f-p^q u\in I_{j,i}$选择单个$u\in A_{\inf}$。对于每个$c_i$，在$j$层乘坐$(f-p^q u)c_i$号提升，然后乘$R$号投影。元素$c_i$属于值域点的商模。因此，投影提升的图像是$(f-p^q\lambda_0(u))c_i$。这对所有常数给出了相同的校正$v=\lambda_0(u)$，包括当$f$属于精确理想时的零校正。同样的论点适用于$j$级商的任何值域点。商格是平凡的，因此其框架中的边界$H=0$将每个级别标识为$A_{\inf}\otimes C$，其中$C$表示平凡商。当跳跃最多为$H$时，乘以$\mathcal E^H$会从零级到一级。在另一个方向上，弗罗贝尼乌斯将$i$处的零级传输至$i+1$处的一级，将$z^a$发送至$z^{pa}$。

<a id="grh-heading-157"></a>

##### 积分除差。

令$g$属于图表子组并写入$\delta=z\tau$。 Teichmüller 比$g(z)/z$有直到$1$，所以$g(z)/z-1$可以被$\mu_\epsilon$整除。由于$g$固定了维特向量的系数，因此从$z$到幂级数可以得到$v\in\mathfrak S$的$\delta\mathcal E\mid (g-1)v$。

对于非定域格的值场点$x$，晶体泛函有$\mathcal E^H\lambda(x)\in\mathfrak S_B$。使用图表同余$(g-1)\mathfrak S_B\subset\delta B^+$。由于$g\mathcal E-\mathcal E$可以被$\delta\mathcal E$整除，这意味着

$$
\mathcal E^{2H}\lambda((g-1)x)\in\delta B^+ .
$$

与$P^{-1}$行的系数一致意味着每个帧坐标的$\mathcal E$次幂具有相同的整除性。对于$r\in A_{\inf}$，在$A_{\inf}$中的$B^+\Rightarrow \delta\mid r$中进行图的整除性检验$\delta\mid\mathcal E^k r$，然后给出在非定域格中被$\delta$整除的结果。对于饱和度，若$y=\mathcal E_a x$，则

$$
\frac{(g-1)y}{\delta}
  =\mathcal E_a\frac{(g-1)x}{\delta}
     +\frac{g\mathcal E_a-\mathcal E_a}{\delta}\,gx.
$$

最后一个标量从$\delta\mid\varphi^a(\delta)$开始是积分的，饱和模在$g$下稳定。这将可分性传播到局部值域点。

上述除法保留了 Hodge 指数，因为$\varphi^{-a}(\delta)$是每个索引$a$处的 de Rham 单位。对于第一级的值域提升，$a=0$处的所有测试都具有非负顺序。对于这样的值$v\in\mathcal K_0$，对于某些$k\ge0$，用$r\in A_{\inf}$近似$p^k v\bmod\operatorname{Fil}^1$。$\lambda_0$的标量过滤保留给出了与$r$替换为$\lambda_0(r)\in\mathfrak S$相同的近似值。标量同余显示$gv-v\in\operatorname{Fil}^1$。除以$\mathcal E$会将索引零处的指数减一并保留所有其他指数。因此$(g-1)/(\delta\mathcal E)$将第一层的值域提升映射到扩展的第一层格，保留标签。由此可见，如果$f\in I_{1,i}^{[q]}$并且

$$
z\tau\mathcal E(s+\beta f)=\alpha(gf-f),
$$

然后$s\in I_{1,i}^{[q]}$。将$\alpha(g-1)/(z\tau\mathcal E)-\beta$应用到$(f-p^q v)c_i$的提升上。它的投影是$\bigl(s-p^q(\alpha(gv-v)/(\delta\mathcal E)-\beta v)\bigr)c_i$，对每个常数进行相同的校正。

<a id="grh-heading-158"></a>

##### 两个标量步骤。

选择$g$由$g(z)=[\epsilon]z$代理。对于$n>0$，第一个关系是

<a id="grh-eq-crys-z-step"></a>

$$
\tau\mathcal E(p^{v_p(n)}+\beta z)
       =\alpha([\epsilon]^n-1)
\tag{178}
$$

适合$\alpha,\beta\in A_{\inf}$。工作模$z\mu_\epsilon$。由于$\xi\in(p,z)$和$\mu_\epsilon=\tau\xi$，元素$p\mu_\epsilon\tau$在那里整除$\mu_\epsilon^2$。从$b=\mu_\epsilon$开始，$(1+b)^p-1$的二项式展开依次得到$(1+\mu_\epsilon)^{p^j}-1=p^j\mu_\epsilon V_j$和$V_j\equiv1\bmod\tau$。事实上，对于$b=p^j\mu_\epsilon V_j$来说，$pb$之后的每一项都是$pb\tau$的倍数，包括$b^p$。取$n$的剩余素数到$p$次方会贡献另一个单位，因为它的几何和与该指数模$\tau$一致。提升单位并利用$\mu_\epsilon$和$\tau\mathcal E$的关联给出显示的关系。应用于$z^n$，给出一级理想中的步骤$z^n\mapsto p^{v_p(n)}z^{n-1}$。因此，将指数$n$降低到$pa$会花费$v_p(n!)-v_p((pa)!)$，然后弗罗贝尼乌斯会在零级上提前给出$z^a$一个标签。对于其他步骤，请使用$\mathcal E_b=\varphi^b(\mathcal E)$并选择$g(z)=[\epsilon]^{p^b}z$。写下$\omega=g(\mathcal E)/\mathcal E$、$\omega_b=\varphi^b(\omega)$、$\theta_b=\theta\varphi^{-b}$。然后$g(\mathcal E_b)=\omega_b\mathcal E_b$和$(g-1)\mathfrak S\subset\mathcal E_b A_{\inf}$，从$\theta_b(g(z))=\theta_b(z)$开始。序列$\mathcal E$在$z$和$g(z)$处的除差具有$\theta$-值$\theta(\mathcal E'(z))$。因此

$$
\theta(\omega-1)
 =\theta(z\tau)\theta(u_0)\,p^b\,\theta(\mathcal E'(z)).
$$

几何和$([\epsilon]^{p^b}-1)/\mu_\epsilon$有余数$p^b$。该衍生品最多具有估值$\mathfrak d$。事实上$\mathcal E$是$\theta(z)$的爱森斯坦多项式$F$的单位倍。在$F'(\theta(z))$中，其非零项的估值与$\mathbf Z$不同，因此最小值最多为$v_p(e)+(e-1)/e$，当$e=1$时为零。因此$\theta(\omega-1)$的估值严格大于$1/(p-1)$。对于每个非零整数$n$，二项式公式将$v_p(n)$添加到$\theta(\omega^n-1)$中的该评估中。把$X=(\omega_b^n-1)/(z\tau)$作为一个整元素，因为$z\tau\mid\varphi^b(z\tau)$。自$v_p(\theta_b(z\tau))=p^{-b}(1/e+1/(p-1))$以来，我们有

$$
v_p(\theta_b(X))
 \le v_p(n)+\mathfrak d+b+(1-p^{-b})(1/e+1/(p-1))
 \le v_p(n)+\mathfrak d+3b .
$$

提升$\theta_b$下的余数商得出$\upsilon X\equiv p^{v_p(n)+\mathfrak d+3b}\bmod\mathcal E_b$。特别是，对于$b=0$，它给出$\upsilon X=p^C+\mathcal E B$，$C=\mathfrak d+v_p(n)$。写下$g(z)/z=1+\tau\mathcal E v_1$和$(g(z)/z)^a-1=\tau\mathcal E v_1T_1$。对于$f=z^a\mathcal E^n$，用$\alpha=z\upsilon$和$\beta=zB+\upsilon v_1T_1\omega^n$相除的差正好给出$p^C z^{a+1}\mathcal E^{n-1}$。迭代以$\mathfrak d n+v_p(n!)$的成本将$\mathcal E^n$替换为$z^n$。

这些操作为每个标签提供了一个起始乘数。将$\tau^H(A_{\inf}\otimes T)$包含在零级格中，然后是标签投影仪，将所有常数提升乘以$\tau^H$。在倾斜的一级估值环中，$z\bmod p$的某些幂可以被$\tau\bmod p$整除。因此，$z$位于每个$I_{0,i}^{[q]}$的部首中。设$\nu$是使$z^\nu$满足所有这些理想的最小整数。从$z^{e}\in(\mathcal E,p)$开始，收容$(\mathcal E,p)^{H+q}\subset(\mathcal E^H,p^q)$在每个标签处给出$z^{\nu+e(H+q)}\in I_{1,i}^{[q]}$。将最后一个指数降低到前面的$p$倍数的成本为零。将其运回弗罗贝尼乌斯并使用$\nu$的极小产量

<a id="grh-eq-crys-defect-seed"></a>

$$
(p-1)\nu\le e(H+q).
\tag{179}
$$

<a id="grh-heading-159"></a>

##### 未分枝的焦仁。

这里$e=1$和$\mathcal E=z+p$。如果最多跳跃$(p-3)(s+t)$次，其中$p\ge5$次，则每$i$次跳跃$p^s\mathcal E^t\in I_{0,i}$次。代入$K=s+t$，取模$p^{K+1}$，并使用[(179)](#grh-eq-crys-defect-seed)和$H=(p-3)K$。它给出$\nu+v_p(\nu!)\le K$：对于$\nu>0$使用$v_p(\nu!)\le(\nu-1)/(p-1)$和$(p-1)\nu\le(p-2)K+1$。对于$0\le a\le t$，从$z^{p\max(\nu,a)}$开始第一级。达到零级$z^a$的成本为

$$
v_p\big((p\max(\nu,a))!\big)-v_p((pa)!)\le K-a.
$$

因此$p^{K-a}z^a\in I_{0,i}^{[K+1]}$。在该理想情况下，与二项式系数相加得出$p^s(z+p)^t$。在同一理想中，术语$a=0$也给出了$p^K$。如果是$p^K\in I_{0,i}+(p^{K+1})$，那么一个单位$1-pv$乘以$p^K$就属于$I_{0,i}$。因此$p^{K+1}$属于精确理想，可以去掉模数。

<a id="grh-heading-160"></a>

##### 温顺的可内核。

普通驯服延伸包含$p$的$E_0$次根，超过$r!$次未分支的延伸。自$p>r$和$E_0\mid p^{r!}-1$以来，它的次数与$p$互为素数。该图的衍生参数为$E_0$。此扩展中的惯性对潜在的晶体个周期的作用微不足道，因为规定的惯性特征值被$X^{E_0}-1$杀死了。因此三个格在其上方晶体。配对本身用张量积的对偶系数和泰特因子定义了第三个上循环。它的跳跃是$-u-u'-1$，加上其外延的微商上的$0$。张量积的零化子通过乘以两个一元多项式代数的张量积中的通用根的乘积并取该乘法的特征多项式来获得。取双用逆惯量。这使得第三边的度数最多为$(N_0')^2$。

对于三边之一，设$q$为其惯性作用的一元多项式，并设$Q(X)=(X-1)q(X)$。额外的因子消除了上循环扩展的微商。在$\Lambda$中选择一个原$E_0$次单位根。通过兼容的驯服均匀器的$p$次方根，惯性将$n$次方根发送到其与$\mu_{E_0}$中该单位的$p^n$次方根的乘积。事实上，两个根在爱森斯坦多项式$X^{E_0p^n}-p$的最大无分支扩张上共轭，并且不同$n$上的条件是兼容的。紧致性给出了惯性元素$s$和$s(z)=\zeta z$，其中$\zeta$的减少具有阶数$E_0$。对于零级值场提升$y$，我们验证$Q(s)y\in z\mathcal M^{(0)}$。生成器对图表子组进行归一化并固定$\Lambda$，因此它保留了前向弗罗贝尼乌斯测试和标签。设$\lambda$为晶体泛函且$\lambda_k=s^{-k}\lambda s^k$。在图表子组的不变$B$基础上，$\lambda(s^k\,\cdot)$在晶体个周期的未分支固定字段中具有值。惯性在这个领域中的作用微不足道。因此，消灭关系给出$\sum_k Q_k\lambda_k=0$，其中$Q_k$是$Q$的系数。由于不变向量的跨度超过$B$，因此该关系在整格的分数跨度上成立。因此

$$
\lambda(Q(s)y)=\sum_k Q_k(s^k-1)\lambda_k(y).
$$

零级框架和系数投影用$\mathfrak S$中的系数表达$y$。因此，评估公式给出$\mathcal E^H\lambda_k(y)\in\mathfrak S_B$，使用不变行的未分支固定字段。每个$s^k$通过常数项描述将$b\bmod zB^+$固定为$b\in\mathfrak S_B$。将其应用到$\mathcal E^H\lambda_k(y)$和$\mathcal E^H$，并使用$s^k\mathcal E$与$\mathcal E$的关联，给出$\mathcal E^{2H}\lambda(Q(s)y)\in z B^+$。系数测试和[(176)](#grh-eq-crys-chart-descent)将$Q(s)y$的各帧系数放入$z A_{\inf}$中。

使用模数$p^{\kappa+1}$并在[(179)](#grh-eq-crys-defect-seed)中取$H=C+6(V_*+\eta_*)$。三边的跳跃都在$H$下方，$H+\kappa+2<p$给出$\nu<E_0$。假设$p^c z^a$是下降一步的乘数，与$1\le a\le\nu$。将其提升写为$y$，投影为$(p^c z^a-p^{\kappa+1}v)c_i$，在无分支系数环中写上$v=v_0+zv_1$、$v_0$。应用$Q(s)$并除以$z$可以提升

$$
p^c Q(\zeta^a)z^{a-1}c_i
 \quad\bmod p^{\kappa+1}\ \text{乘以相应常数}.
$$

常数系数$Q(1)v_0$抵消。如果$Q(\zeta^a)$是一个单位，则会免费掉落$z$的一次幂。否则使用弗罗贝尼乌斯，然后进行一级降级操作，以成本降一级力量

$$
v_p((pa)!)-v_p((p(a-1))!)=1+v_p(a)\le r^2.
$$

至多有$\deg Q$个这样的步骤，因为$\zeta^a$的约简是不同的，而$Q$是单调的。总数最多为$r^2\deg Q\le\kappa$个。这就证明了$p^\kappa\in I_{0,i}^{[\kappa+1]}$，并且未分支证明中的单位论证删除了模数。

驯服估计中的剩余深度步骤发生在$0,C,-C$附近，并且不包含$p$的非零倍数。图表中有$\mathfrak d\le1$。下面所述的三个 cokernel 乘数$p^\kappa$的局部杯准则给出指数$3(\kappa+48(\eta_*+V_*)+4)$，该指数至多是温和估计中声称的指数。

<a id="grh-heading-161"></a>

##### 提高深度就整格。

在位置$b$处，将深度从$n$提升到$n+1$需要$c=v_p(n)+\mathfrak d+3b$，费用$v_p(0)=0$。我们使用标量过滤保存的以下结果。对于$v\in\mathcal K_b\cap B_{\rm dR}^+$来说，其$p$次方后的余数等于$\iota_b(\mathfrak S)$元素的余数。事实上，将$p^jv$的积分余数提升到$\theta_b$下的$A_{\inf}$，并应用$\lambda_0$的标量过滤论证。因此，在取消$p^j$之后，伽罗瓦运算符的加和下的$\iota_b(\mathfrak S)$的残基恒等式也适用于这些值。

假设$n\ne0$，$x$在$b$处的提升测试值为$v_0+\iota_b(\mathcal E_b)^n v_1$，$v_0\in K'$和$v_1\in\mathcal K_b\cap B_{\rm dR}^+$。根据$B_{\rm dR}/\operatorname{Fil}^n$的固定场代表性质，当差异的阶数至少为$n$时，存在这样的$v_0$。从前面的计算中取$g,\upsilon,X$。该$g$固定了$\iota_b(\mathfrak S)$的残基。因此$(g-1)v_1\in\operatorname{Fil}^1$。申请后

$$
p^c x-\upsilon\,(g-1)x/(z\tau),
$$

该值为$p^c v_0$模$\operatorname{Fil}^{n+1}$。在$\iota_b(\mathcal E_b)^n v_1$的系数中，修正为$-\iota_b(\upsilon X)$，取消$p^c$模$\operatorname{Fil}^1$。

对于$n=0$，取$p^{\mathfrak d+3b}$个图表元素$g_m$和$g_m(z)=[\epsilon]^m z$，$m$从零开始。在$\theta_b$下，这个平移之和杀死了次数不能被$p^b$整除的单项式，即原$p^b$次单位根的幂之和。剩下的单项式自$\theta_b(z)^{p^b}=\theta(z)$以来都有固定的残差。 Weierstrass 除模$\mathcal E_b$给出对所有$\mathfrak S$相同的留数陈述。因此$\sum_m g_m x$具有所需的模$\operatorname{Fil}^1$的值。

在这两种情况下都应用坐标回缩$R$。它通过应用附加系数项$1$的标量过滤参数来保留与固定标量的同余性。新的提升是$p^c x$加上投影核中的一个向量，以先前的深度边界作为内在边界。事实上，它的校正是除差的积分组合$(g-1)x/(z\tau)$，而$z\tau$是每个测试位置的 de Rham 单位。商常数由图表组固定。因此，早期的边界被保留，并且按深度阈值增加的顺序组合给出了成本的总和，使用每对$(b,n)$一次。

<a id="grh-heading-162"></a>

#### 有限模数下杯积的下降

对于模数$p^m$的配对，将配对扩展到$W(\mathbf C_p^\flat)$，值在$M=W(\mathbf C_p^\flat)\otimes_{\mathbf Z_p}\mathbf Z/p^m(1)$中。为该配对写下$B$，包含分配给第三次提升的任何标量。令$M_{\mathfrak m}\subset M$为倾斜最大理想的维特向量的图像。在$M$上，算子$\varphi-1$是满射的，其模$M_{\mathfrak m}$的固定类是常数$\mathbf Z/p^m(1)$的图像。这些断言遵循$m$坐标中的 Artin--Schreier--Witt 递归。如果$(\varphi-1)v$很小，则坐标的完整性按顺序遵循，因为当$x$具有负值时，$x^p-x$具有负值。然后将残差坐标固定为弗罗贝尼乌斯。将常数包含到$M/M_{\mathfrak m}$中是单射的。

两个完整的循环写$r(g),s(g)$，其中$p$的权力分配给它们的提升。令$x,y$为两个扩展的常数提升的核分量，并用核分量$w$对第一个常数进行第二次提升。因此，扩展中的伽罗瓦个差异具有分量

$$
X(g)=gx-x+r(g),\quad
  X_w(g)=gw-w+r(g),\quad
  Y(g)=gy-y+s(g).
$$

弗罗贝尼乌斯固定上循环常数。假设以下四个值属于图表子组上的$M_{\mathfrak m}$，对于所有$g,h$：

$$
\begin{gathered}
   B(X(g),gY(h)),\qquad B(w-x,Y(g)),\\
   B(X_w(g),g(\varphi y-y)),\qquad
   B(\varphi x-w,(\varphi Y)(g)).
 \end{gathered}
$$

选择$U\in M$和$(\varphi-1)U=B(w,\varphi y-y)$并定义

$$
F(g)=B(r(g),gy)-B(x,Y(g))+gU-U.
$$

为了计算$(\varphi-1)F(g)$，$g(\varphi y-y)$中的项合并为$B(X_w(g),g(\varphi y-y))$。其余条款为$-B(w-x,Y(g))-B(\varphi x-w,(\varphi Y)(g))$。因此$F(g)$是固定模$M_{\mathfrak m}$的，并且在$\mathbf Z/p^m(1)$中有一个唯一的代表$F_0(g)$。$r$和$Y$的上循环方程给出

$$
dF(g,h)=B(r(g),g s(h))-B(X(g),gY(h)).
$$

约简和第一个小条件表明$dF_0$是带刻度的杯子。上链是连续的，因为有限长度的维特运算是连续的，并且小理想在这些坐标中是开放的。当图表子组的索引素数为$p$时，限制和互限制在原始组上给出相同的消失。

对商核的过滤是对原始核格的过滤。为了证明严格性，请考虑内核格上的不变函数，其值位于相关标签上的指定过滤中。首先用投影仪将其预合成到该标签。在晶体扩展中，选择不变的 $B$ - 提升 $\mathbf Z_p$ - 平凡商的基础的 $(v_j,c_j)$。如果泛函为 $\lambda$，则 $\lambda(v_j)$ 的差异在于指定的过滤：它们是 $c_j$ 上上循环的值。在该过滤中选择 $b_j\in K'$ 和 $\lambda(v_j)-b_j$，并通过在 $(0,c_j)$ 上赋予它值 $b_j-\lambda(v_j)$ 来扩展 $\lambda$。这是在原始整格上具有相同界限的不变扩展。将其应用于每个测试，包括没有过滤约束的测试，证明了局部格、其值域点及其规定指数的严格性。

对于四个小性检验，为原始积分配对写下$b_0$，并让第三个扩展由其双线性形式格上的余环$(g b_0-b_0)/p^m$给出。地图

$$
((b,c),x,y)\longmapsto p^m b(x,y)+c b_0(x,y)
$$

从该扩展到 Tate 格的两个原始核格是等变的。对$p^m$取模，对第三边上$p^\kappa$上的点进行求值，给出按$p^\kappa$缩放的配对。在固定标签处，对三个输入和 Tate 目标使用不变的 Hodge 框架。该图在跳跃的三个帧列上的系数$u,v,w$属于不变泰特坐标系中的$K'$。三线性映射的积分给出系数的阶数至少为$u+v+w+1$，因为泰特跳跃为$-1$。因此非零系数需要$w\le-u-v-1$。如果第三个指数$z_a(w)$在$w$中不增加，则所有非零项的阶数至少为$o_a(u)+o'_a(v)+z_a(-u-v-1)$。因此，无论何时，泰特输出都有标准指数

$$
o_a(u)+o'_a(v)+z_a(-u-v-1)>0
$$

在每个标签和过滤位置。输出位于局部周期格中。其有限分母源自输入的分母，其正弗罗贝尼乌斯检验遵循在不变框架中扩展等变图，其标量系数在$K'$中。清除爱森斯坦分母可以保留这些检验，因为它们是正弗罗贝尼乌斯之后的德拉姆单位。因此，标准指数将输出放入零级泰特格中。由于泰特跳跃具有绝对值$1$，乘以$\tau$将其放入原始$A_{\inf}$格中。因此，伽罗瓦差中的一个因子$z\tau$将配对置于小维特理想状态，在模数归约后$p^m$。这三个乘数对杯子指数有累加作用。

一步弗罗贝尼乌斯传输给出$a=0$处的内在顺序$0$，并将剩余的内在界限移动 1。对于深度，$a=0$处的新界限为$1$：将旧伽罗瓦差值除以$z\tau$，将商与新位置处的内在界限$0$传送，然后乘以$\varphi(z\tau)$，它可被$\mathcal E$整除。在$a\ge1$处，旧边界移动了一位。对于第三次提升，仅其内在指数进入测试。

指数中有间隙的局部杯准则采用以下形式。假设所有三个cokernel乘数都是$p^\kappa\mathcal E^A$和$p$，不除$0$和$n=6(A+\eta_*+V_*)$内的非零整数以及每个标签处的两个带符号的中心。假设双方的跳跃都避开$[-A,0)$。人们可以改为使用$p\ge5$中的未分支图表以及$[-\eta_*,0]$中的所有双跳，以及$\eta_*\ge1$。设置$D=2A+\eta_*$，在$\mathcal E$处加深$-u-A$至$D-u$各普通提升。所有其他位置保留其标准范围。每一步都在$\mathcal E$，阈值$-u+j$为$-A\le j<D$。对于低跳来说，这最多具有绝对值$2A+2\eta_*$。对于大跳跃，其距相反符号中心的距离最多为$2A+\eta_*+V_*$。因此，台阶位于半径$n$关于$0$的两组间隔和一个带符号的中心的并集处。计算四个区间最多给出$8n+4$个整数阈值。每个费用最多为图表的$\mathfrak d$，包括阈值零。普通提升的指数最多为$\kappa+(8n+4)\mathfrak d$。由此产生的内在界限$I_a(u)$和深度$d_a(u)$是

$$
\begin{gathered}
 I_0(u)=
 \begin{cases}
   D-u,&u<-A,\\
   \min(D-u,0),&u\ge-A,
 \end{cases}
 \qquad d_0(u)=D-u,\\
 I_a(u)=d_a(u)=-u\quad(a\ge1).
 \end{gathered}
$$

事实上，一个积极的内在秩序时期继承了其差异的更深层次的界限。第三部提升直接使用$p^\kappa$；其内在指数为$z_a(w)=-w-A\mathbf1_{\{a=0\}}$。

对于四杯测试，在每个标签$i$处为第一面和第二面的提升写上$x_i,y_i$，并写上$\bar x_i=\varphi x_{i-1}$、$\bar y_i=\varphi y_{i-1}$。受限制的点与不受限制的点具有相同的标签，并且位于相同的常数上。指定的一侧将至少具有一级的标准内指数。如果这是第一面则取$w_i=x_i$，否则取$w_i=\bar x_i$。将这些选择与标签相加。不同标签之间的配对消失：两个因子的 Teichmüller 特征值必须一致$O$-双线性，并且不同的特征值相差一个单位。

对于第一个杯子测试，使用未平移的第三个提升、$x_i$的深度以及$y_i$的内在界限作为其伽罗瓦的差异。对于第二个测试，当$w_i=x_i$时贡献为零。否则使用$y_i$的深度和$x_i,\bar x_i$的固有边界的最小值，并从$i-r$传输第三个提升至下面指定的$r$。对于$w_i=x_i$时的第三次测试，使用$x_i$的深度和$y_i,\bar y_i$的固有边界的最小值，以及未移动的第三提升。当$w_i=\bar x_i$时，本次测试使用$x_{i-1}$的输送深度和$\bar y_i-y_i$的差值。在$a\ge1$处，它的边界遵循$i-1$处的未平移不等式，第二边具有内在边界$\min(-v,o'_{i-1,a-1}(v))$，其中$o'_{j,b}$是$y_j$在位置$b$处的内在边界。这是对$\bar y_i-y_i$的限制，因为指定边$y_i$具有标准的一级指数。使用$i-1$的第三部提升，同样是运输的。在$a=0$处，新的传输深度为$1$，另外两个边界为$0$。第四个测试在$w_i=\bar x_i$时消失。否则，与交换边相同的传输计算适用于$\bar x_i-x_i$和$y_{i-1}$的传输伽罗瓦差。由此可见，未移位的比较只需要以任一顺序测试第二侧的固有边界及其标准零级边界的最小值，并且附加比较是指定侧的深度相对于另一侧的两个固有边界的最小值。

当两组跳跃均避开$[-A,0)$时，两侧均使用普通升降机。这里$I_0(u)\ge-u$：对于$u<-A$使用$D-u$，对于$u\ge0$，$\min(D-u,0)$中的两项至少是$-u$。因此，未平移的比较在$a=0$处给出$D-A+1$，在$a\ge1$处给出$1$。指定具有负大窗口的一侧。它在$a=0$处的跳跃最多是$\eta_*$，所以它的界限$I_0$是非负的。在该地点的另一侧跳跃$v_0$满足$v_0\ge-\eta_*$。如需额外比较，请使用$r=0$。在$a=0$处，其下界为

$$
D-A+1+v_0+\min(I_0(v_0),0)\ \ge\ A+1 ,
$$

自$I_0(v_0)\ge-v_0$以来。在$a=1$处，另一侧的固有最小值至少是标准边界，因为传输边界是$I_0$。在$a\ge2$处，两个边界都是标准的。因此，每$a\ge1$次的额外比较至少是$1$次。

在全低双箱中保留普通的第一升。具有零指数的未分支核估计在具有标准内在和深度界限的$i-1$处给出了第二次提升，因为它的所有跳跃都是非正的。加深其对$D-v$的爱森斯坦束缚并传送一步，然后加深对$D-v$的新爱森斯坦束缚。两组阈值均位于$[0,2A+2\eta_*]$，与$\mathfrak d=0$的差距成本为零。将提升调整到所需功率$p$以上。其在$a=0$处的内在界限是$0$，其在$a=1$处的内在界限对于$v<0$而言是$D-v$，对于$v=0$而言其在$0$处的界限是$-v$。其深度为$D-v$、$0,1$和$-v$。特别是这是每个标签的指定面。

对于$a=0$处的第一个未移位比较，第二侧的固有最小值为$0$，因此总和为$D-A+1+v\ge A+1$。对于反向比较，请使用$I_0(u)\ge-u-A$，它也可从显示的公式得出$-A\le u<0$。因此其总和至少为$D-2A+1=\eta_*+1$。在$a\ge1$处，内在最小值是标准界限，并且总和至少为$1$。令$\epsilon_i$为第二面在标签$i$处的规定窗口的符号。对于附加比较，如果$\epsilon_i=-1$则取$r=0$，如果$\epsilon_i=1$则取$r=1$。对于$r=0$，第一面在$a=0$处有$u\ge-\eta_*$。对于$u<0$，$I_0(u)\ge0$，对于$u\ge0$，$I_0(u)\ge-u$。因此$D-A+1+u+\min(I_0(u),0)\ge A+1$。对于$r=1$，第一边在$a=0$处有$u\le\eta_*$，所以$I_0(u)\ge0$。第三个界限是$0$，总和是$D-v\ge1$。在$a=1$处，第一侧的固有最小值至少为$-u-A$，而深度为$D-v$。总和至少是$D+1-A-A\mathbf1_{\{r=1\}}\ge\eta_*+1$。在$a\ge2$处是$1$。

现在，所有四个检验都给出指数最多$3(\kappa+(48(A+\eta_*+V_*)+4)\mathfrak d)$的缩放共界。

<a id="grh-heading-163"></a>

#### 低跳跃较少时的余长度

使用未分类的图表并在此计算中写入$W_*=V_*$。在$\mathcal E_a$处的单个台阶，从深度$n$到$n+1$，之前的施工需要花费$v_p(n)+3a$。

多重数$m_{i-a}(u)$的一次跳跃的深度增量的余长至多是其成本乘以$f_v m_{i-a}(u)$。在起始标签处固定深度系统$c\ge -u$，并让$c'$在$(a,u)$处增加一个条目，其中$u$在$i-a$处读取。选择仍需要提高界限的最小跳跃。所需的界限在跳跃中是不增加的，因此每次跳跃都是$c_a(v)>c_a(u)$$v<u$。

分别为具有内在界限$c$和$c'$的核点写$K_c$和$K_{c'}$。$t^u$乘以$u$型不变泛函的残基是该标签处的 Hodge--Tate 泛函。较低类型的模泛函，通过 Hodge--Tate 分解，它们的残基最多具有维数跨度$m_{i-a}(u)$。在这些留数的基础上，另一个此类留数的系数由图表组固定，因为泛函通过相同的扭曲进行变换。在跳跃集中不存在的类型中，该剩余空间消失。因此，可以在允许的较低跳跃处测试较低类型的错误，或者在标签上消失。无论哪种情况，它在指数测试中都具有严格的更高阶。

取$K_c$的$f_vm_{i-a}(u)+1$个元素。根据所选残基，在$(a,u)$处读取其主值。满秩行中最大绝对值的小数将行表示为根据克拉默规则所选择的行的整数组合。提升$\theta_a$处的系数并将$R$应用于$K_{c'}$中得到的线性组合。这会将每个点对$K_{c'}$取模，作为所选点与$\mathfrak S$中系数的组合。减少系数模$\mathcal E$。它们现在位于一个自由的$\mathbf Z_p$-阶最多$f_vm_{i-a}(u)$的模块中，因此存在一个系数等于$1$的关系。原始点的组合结果属于$\mathcal E K_c+K_{c'}$。

令$L_c$为具有标准内在界限和深度$c$的常数的提升模，并以相同的方式定义$L_{c'}$。商$L_c/(L_{c'}+K_c)$投影到两个提升常数模的商上。深度步算子以$p$的成本次方杀死了前者，因为它的修正属于$K_c$。对于$L_c/(L_{c'}+K_c)$中被$p$杀死的班级，选择代表$x_j$，写$p x_j=x_j'+r_j$，其中$x_j'\in L_{c'}$和$r_j\in K_c$。选择$r_j$上的本原关系。对于相应的组合$x$，对于某些$y\in K_c$来说，具有$p x-\mathcal E y$的深度$c'$。

假设对于任何跳转$v$，$p$的倍数都不严格位于$c_0(v)$和$c_0(v)+p^a$之间。在这些开区间中组成$\mathcal E$处的零成本步骤，并用$D_0$表示算子。它保留先验界限并充当商常数的恒等式。由于$\mathcal E y$在$\mathcal E$处有一个额外的阶，因此$D_0(\mathcal E y)$在那里的深度至少为$c_0(v)+p^a$。这也是一个内在的界限。如果初始顺序为正，则应用固定场代表参数。否则目标顺序为非正，因为开区间避免$0$。因此$D_0(\mathcal E y)=\mathcal E^{p^a}y'$与$y'\in K_c$。在未分支的图表中写下$\mathcal E^{p^a}=\mathcal E_a+p r$。然后

$$
p(D_0(x)-r y')=D_0(p x-\mathcal E y)+\mathcal E_a y'
$$

有深度$c'$。在周期测试中取消$p$表明该组合在深度$c'$处上升，因为其修正位于$K_c$处。自$D_0(x)-x\in K_c$以来，这将$p$-扭矩的尺寸限制为$f_v m_{i-a}(u)$。通过$p$次幂的连续核进行过滤最多给出成本乘以$f_v m_{i-a}(u)$的长度。界限对跳跃和深度的连续变化进行求和。

在标签$i$处，让$n_i$和$r_i$分别是低位和总双跳次数的$f_v$倍，对$i$处的系数嵌入进行计数并具有多重性。使用未分支的焦核乘数$p^s\mathcal E^{A-s}$作为$0\le s\le A$。该间隙允许在$\mathcal E$至$2A+\eta_*-u$处自由深度增量，在其他地方具有标准界限。对于整数$t\in[-\eta_*,0]$，要求$\mathcal E$处的内蕴指数至少为$t-u$。对于$s=0$，每个常数都会提升$t=-\eta_*$。对于$s=A$，任意$t$处的商被$p^A$杀死。将$t$提高到$t+1$时，单一可能的损失发生在$u=t$处。对于$u<t$，现有的内在指数是正的，深度迫使指数更大。对于$u>t$，新界限至多为零，并且再次与旧界限一起从深度开始。前导系数关系给出了这一步最多的长度$A f_v m_i(t)$。因此，施加标准内在指数$-u$至多花费$A n_i$。

当双通道的大窗口位于正侧时，这就是所需的深度。以其大窗口在负侧，在其中心写$C_i$，并令$M_i$是$p$的最小倍数至少$C_i+W_*+2A$。使用$M_i$作为$\mathcal E$处的共同所需深度，仅提升当前边界较小的条目。在低跳时，每次跳跃的费用最多为$v_p((M_i-1)!)\le A+1$，自$C_i+W_*+\eta_*\le(p-3)A$起。对于负大跳跃，步长间隔从$2A+\eta_*-u$开始，并严格在$M_i$之前结束。其中的倍数位于$C_i+2A+\eta_*$和$M_i-p<C_i+W_*+2A$之间，与间隙相反。这些大跳跃的成本为零。现在将$\varphi\mathcal E$处的深度提高到

$$
-u+W_*+1+2A\,\mathbf1_{\{|u|\le\eta_*\}} .
$$

$\mathcal E$深度$M_i$留下所需的宽度$p$的开区间，且不为$p$的倍数。在$\varphi\mathcal E$处，所有步骤都位于给定的间隙内，并且每个步骤最多花费$3$。因此$i$处常数的总长度为

$$
(2A+1)n_i+3(W_*+1)r_{i-1}+6A n_{i-1}.
$$

在所有标签处与这些常量子格的逆像相交。固定交点处的对偶常数、具有相反窗口的任何测试格以及任何测试常数。测试提升上面有普通界限$I_a(u)$和深度$d_a(u)$，还有$D=2A+\eta_*$。双提升具有至少$-v$的内在指数，因为它的起始内在指数是标准的，并且它的深度被提高了。在负大窗口中，其爱森斯坦深度满足$M_i\ge2A-v$，因为$-v\le C_i+W_*$用于大跳跃，$-v\le\eta_*<C_i$用于低跳跃。因此，在任一星座中，双重深度在$a=0$处至少为$2A-v$，在其他地方至少为$-v$。

对于第三次提升，从乘数$\mathcal E^A$开始，并在$\mathcal E$处自由加深至$A-w$，使用相同的间隙。对于$x=-w$，其内在界限有

$$
Z(x)=
 \begin{cases}
 x+A,&x>A,\\
 \min(x+A,0),&x\le A.
 \end{cases}
$$

其他界限是$-w$。特别是$Z(x)\ge x-A$和$Z(x)\ge\min(x,0)$。这些提升都超过了原始常数。

使用上面的四个测试，指定具有负大窗口的一侧。对于$a=0$处的两个未移位测试，第三个边界是$Z(u+v+1)$。第一侧贡献深度$D-u$，或者至少具有内在最小值$-u-A$。双侧具有内在最小值$-v$，或者至少贡献深度$2A-v$。各自的总和至少为$D-A+1$和$1$。对于$a\ge1$，它们的总和至少为$1$。

如果指定了第一面，则在附加测试中使用$r=0$。第一面双面有$I_0(u)\ge0$和$v\ge-\eta_*$。在$a=0$处，总和至少为$D-A+1+v+\min(-v,0)\ge A+1$。在$a\ge1$处，另一个因素的两个内在界限至少是标准的，因此总和至少为$1$。

如果指定对偶边，则其爱森斯坦深度至少为$M_i$，因此其改进的内在界限在那里是非负的。采取$r=1$。在$a=0$处，传输的第三界为零。另一个内在最小值是$\min(I_0(u),0)$和$u\le C_i+W_*$，得到$M_i+\min(I_0(u),0)>0$。在$a=1$、$u,v$处有相对的窗口在$i-1$处。第一面供给$-u$和$I_0(u)$中的最小值，输送的第三面供给$Z(u+v+1)$。如果$v$较低，其额外深度$2A$将补偿在这些范围内至多$A$的两个损失，给出至少$W_*+2$的总和。如果$v$大而$u$低，那么$u+v+1>A$或$u+v+1\le-A$，以中心为界。因此$Z(u+v+1)=u+v+1+A$，再次给出至少$W_*+2$。如果两者都很大，则为$|u+v|\le W_*$，而第一个内在最小值为$-u$。现在

$$
W_*+1-u-v+\min(u+v+1,0)\ge1.
$$

对于$a\ge2$，第三个界限和两个内在界限都是标准的，总和是$1$。在爱森斯坦新地点进行的运输测试具有上面建立的额外深度$1$。这些不等式证明了每个配对测试格和常数的杯断言，并且在交点上没有标量损失。

交集的余长至多是各个余长的总和。对$i$求和后，$\sum_i n_i$的系数为$8A+1$，$\sum_i r_i$的系数为$3(W_*+1)$。除以$[\operatorname{Frac}(O):\mathbf Q_p]$，从$\mathbf Z_p$长度得到归一化长度。$n_i$和$r_i$除以该次数的总和分别以$f_v\mu$和$f_v\operatorname{rank}_O P$为界。这给出了系数$11$的断言界限。如果两组跳跃避开$[-A,0)$，或者双跳跃都在$[-\eta_*,0]$，则乘数$\mathcal E^A$的差距标准适用$d_v=\kappa=0$。它给出了零缺陷断言。

<a id="grh-heading-164"></a>

#### 标签分离时余核与深度的界

我们使用以下版本的提升计算来进行前两个估计。本段中$i$的中心写$\beta_i=B_*$或$G_*$，放大的宽度写$W_*\ge V_*+4\eta_*$，$j$为正整数。为每个选定的标签分配一个非负整数$s_i$，称为剪切。取整数$n,G,X_0,\kappa$满足

$$
\begin{gathered}
   W_*\le n,\qquad W_*\le G\le(p-1)n,\\
   s_i+W_*\le pn,\qquad \beta_i+s_i+W_*\le2B_*,\\
   2e_v B_*\le p^{j+1}X_0,\\
   X_0\ge(j+1+d_v+\lfloor\log_p(2B_*)\rfloor)n+d_vG,\\
   \kappa>12(j+1)X_0 .
 \end{gathered}
$$

当$p\ge5$时，我们在所有标签上也选择$s_0$和$\beta_i+W_*\le(p-3)s_0$。在第一种切割中，取$s_i=0$和$\beta_{i+a}+W_*\le G$为$1\le a\le j$，其中$i+a$在弗罗贝尼乌斯下向前。要求$8e_v\le p^{j+1}$。在第二种切割中，使用带有$p\ge5$、$s_i<\beta_i$和$s_0\le\kappa+s_i$的未分支图表。

边界 $\beta_i+W_*$ 也适用于第三个扩展，因为两个大窗口具有相反的符号 和 $W_*\ge V_*+4\eta_*$。常见的一次削减乘数是 $p^\kappa\mathcal E^{s_i}$。对于第二种，这是自 $\beta_i+W_*\le (p-3)(\kappa+s_i)$ 以来的未分支的 cokernel 边界。对于第一种，使用种子 $z^\nu$ 从 [(179)](#grh-eq-crys-defect-seed) 在 $H=2B_*$ 模 $p^{\kappa+1}$。每当$p\nu\le p^{j+1}a$时，$j$瘦后继者在$i$时给予$p^{jX_0}z^{a+n}$。事实上，稍后会使用 $z^{p^j a+n}$ 开始 $j$ 标签。在每个中间标签乘以 $\mathcal E^G$ 以传递到第一级，以 $d_v G+v_p(G!)\le X_0$ 成本用 $z^G$ 替换该因子，并在将乘数带回 Frobenius 下之前使用 $n+G\le pn$。以$a=2X_0+\lfloor\kappa/4\rfloor+1$为例。$e_v$ 上的界限确保 $p\nu\le p^{j+1}a$。最后一级降低步骤至多 $v_p((p(a+n))!)<2(a+n)$ 指数为零成本。从 $jX_0+2(a+n)\le\kappa$ 开始，结果是 $p^\kappa$ 模 $p^{\kappa+1}$。单位参数使其成为精确的乘数。

假设每个标签$i$在$2j+1$步内都有一个严格较早的剪切。令$L_i$为返回到最近的此类切割的正距离。对于$0\le a<L_i$，计算中使用了两种配置：

1.  此范围内所有带有$\beta_{i-a}+V_*>\eta_*$的窗口都有相同的标志。

2.  该图表与$p\ge5$无关。与$t+j+1=L_i$、$s_{i-L_i}=0$、$s_i=0$或$t=0$有区别的位置$t$。它满足

    $$
    s_0+G\sum_{a=0}^j p^a<\beta_{i-t}.
    $$

    延伸段中的每个其他大窗口都有相反的符号，$\beta_{i-a}+W_*\le G$对应$t<a<L_i$。

这些条件允许余环与指数$51\kappa$配对。以下是此计算的提升范围。将$a\le2j$填入$A_a=\eta_*$，否则填入$A_a=0$。在指定大窗符号为负的一侧，在判别位置处，至少取内指数$\max(-u-A_a,S_{L_i}(a,u))$，其中$a<L$为$S_L(a,u)$为$0$，$a\ge L$为$-u$。另一侧使用$-u-A_a$。第三边以指数$-w-s_i\mathbf1_{\{a=0\}}$开始。对于切口处的普通提升，将其深度提高到

$$
-u+s_i\mathbf1_{\{a=0\}}+A_{\lfloor a/2\rfloor}.
$$

在第二种配置中，杰出的一侧改为使用无分支的长间隙提升。它从位置$t$开始，深度$2B_*$位于$\mathcal E$。在进行$t$步之前，它的内蕴指数至少有$\min(2B_*,-u-N)$个，其中$N=s_0+G\sum_{a=0}^j p^a$个。其常数的指数是$\kappa+4X_0$。运输后的其他位置可加深至$S_{L_i}(a,u)+3A_{\lfloor a/2\rfloor}$。固定场代表性论证给出了所要求的内在界限。在普通切割中，负大跳跃在$a=0$和$-u>0$处有$-u-s_i>0$，因此其内在界限上升到新的深度。在其他跳跃中，界限遵循的是该深度和零的最小值。对于指定的普通侧，该最小值在$a<L_i$处为零，因为$u\le\eta_*$在那里。对于$a=t$处的长间隙提升，负大跳跃满足$-u\ge\beta_{i-t}>N$，因此其内在界限上升至$2B_*\ge-u$。在低跳时，界限至少为零。在$a<L_i$和$a\ne t$处，传输边界为零且$u\ge-\eta_*$。在$a\ge L_i$处保留$-u$。

用于此提升的周期断言如下。在无分支的图表中，如果$p^\kappa$提前提升常数$l>0$个位置，$\mathcal E^s$在当前位置提升它们，则每个向后位置$0\le a<l$的跳跃最多为$g$个，并且

$$
N=s+g\sum_{a=0}^{l-1}p^a < A',\qquad
 3\le p^l,\qquad A'\le p^l\delta,
$$

那么$p^{\kappa+4\delta}$乘以一个常数，在$\mathcal E$处具有$A'$级的$l$级提升，在那里具有内在指数$\min(A',-u-N)$，在其他地方具有标准界限。申请中$l=j+1$、$s=s_0$、$g=G$、$A'=2B_*$、$\delta=X_0$。令$\pi$为商图，让$y$为局部格中$\mathcal E^s c_i$除以$\mathcal E^s$的零级提升。它的指数是$-u-s\mathbf1_{\{a=0\}}$。使用单调多项式

$$
F(\mathcal E)=\mathcal E^s\prod_{a=0}^{l-1}
             \big((\mathcal E-p)^{p^a}+p\big)^g
$$

的次数为$N$，所以$F(\mathcal E)y$有指数$g\mathbf1_{\{a<l\}}-u$。因此它是$l$级格中的一个值域点。过滤后的帧跨越半径$A'$处的估计，然后投影到标签$i$，给出

$$
p^{4\delta}F(\mathcal E)y=\sum_b r_b v_b,\qquad
 r_b\in\mathfrak S,
$$

其中每个$v_b$位于级别$l$，其伽罗瓦个差异在$\mathcal E$处具有深度$A'$，并且在其他地方具有标准边界。通过拉回不变测试泛函，这些属性也适用于它们在商中的图像。

对于系数提取，在未分支系数环和其余系列$T(r)$中为常数系数$w(r)$写入$r=w(r)+\mathcal E T(r)$。考虑一个和$\sum_b r_b v_b-f(\mathcal E)c$，其内在指数在$\mathcal E$处至少为$o(u)\le A'$，其中$c$与$v_b$具有相同的界限。用常数系数替换$r_b$和$f$可以保持深度$A'$，因为这些标量是由图表组固定的。它还在每次使用$o(u)>0$进行测试时保持正的内在顺序，因为丢弃的项可以被$\mathcal E$和$l>0$整除。阶数至少为$A'$的伽罗瓦差的正阶周期本身的阶数至少为$A'$。事实上，它与模第$A'$次过滤的固定场标量一致，并且每个非零固定场标量的阶数为零。减去常数系数表达式并除以$\mathcal E$。那里的内在界限减少一，而在其他地方保持标准。迭代表明，度$n$表达式对于$o(u)>n$具有至少$A'$的内在顺序，否则至少为零，并且始终具有深度$A'$。

将其在$N$次应用到具有目标多项式零和$o(u)=\min(A',g-u)$的扩展。所得系数向量$b_N$至少具有内在阶数$\min(A',-u-N)$和深度$A'$。在商上使用精确的多项式$p^{4\delta}F(\mathcal E)c_i$和$o(u)=A'$。因为$N<A'$和$F$是单调的，$\pi b_N-p^{4\delta}c_i=\mathcal E^{A'}d$和$d$是同一个标号的局部级-$l$商点。将较早的精确焦核乘数$p^\kappa$乘以弗罗贝尼乌斯。坐标投影以相同的乘数提升任意这样的商点，因此取$p^\kappa d$的$l$级提升$v$。然后$p^\kappa b_N-\mathcal E^{A'}v$投影到$p^{\kappa+4\delta}c_i$。校正在$\mathcal E$处至少具有$A'$的内在顺序和深度，并保留其他界限。

对于任一配置，所有增量都位于位置$a\le4j+1$处，半径至多为$W_*+s_i\mathbf1_{\{a=0\}}$的两个整数间隔，大约为零和有符号中心。在长间隙提升中，$t$处的深度已经是$2B_*$了。通过计算两个区间中$p$的倍数，某一位置的估值项之和以$(4n+2)\lfloor\log_p(2B_*)\rfloor$为界。剩余成本为步数乘以$d_v+3a$。在$a=0$处有$s_i=0$或$d_v=0$。在$1\le a\le4j+1$处最多有$4W_*+2$步。因此每个位置最多花费$72X_0$。包括初始指数和长间隙提升的$4X_0$，前两次提升每次最多花费$25\kappa$；第三个成本$\kappa$。

在未平移的小度比较中，第二个输入的指数至少为$\min(-v,o_i'(a,v))$，其中$o_i'$是其内在界限。这个最小值至少是$-v-A_a$。第三个指数是$u+v+1-s_i\mathbf1_{\{a=0\}}$。因此，对于普通提升，三个指数的总和至少为$1+A_{\lfloor a/2\rfloor}-A_a$。

对于切割处的附加比较，取$i$处相对点和$i-L_i$处的点的内在边界的最小值。在第一种配置中，使用$i$中的第三个提升。如果是$a<L_i$，则进位点具有内在边界零、$v\ge-\eta_*$和$A_{\lfloor a/2\rfloor}=A_a=\eta_*$。三个指数之和至少为

$$
1+v+\eta_*+\min(-v-\eta_*,0)=1.
$$

如果$a\ge L_i$，则内在最小值至少为$-v-\max(A_a,A_{a-L_i})$。由于$L_i\le2j+1$，$A_{\lfloor a/2\rfloor}$支配$A_a$和$A_{a-L_i}$，并且总和又至少为$1$。

在第二种配置中，尊贵的一侧使用长间隙提升。对于$a<L_i$和$a\ne t$，一个有$u\ge-\eta_*$，$v\le\eta_*$和$s_i\mathbf1_{\{a=0\}}=0$。因此未移位的总和至少为$2\eta_*+u+1\ge\eta_*+1$。为了进行额外的比较，使用从$i-L_i$运输的第三部提升。当$a<L_i$时它的指数为零。对于$a\ne t$，相反的内在最小值至少为$\min(-v-\eta_*,0)\ge-2\eta_*$，因此附加总和至少为$\eta_*$。在$a=t$处，两个总和的界限如下：

$$
2B_*+u+1-s_i\mathbf1_{\{t=0\}}-\eta_*,
 \qquad
 2B_*+\min(-v-\eta_*,0),
$$

分别。两者都是正数，因为$\beta_{i-t}+s_{i-t}+W_*\le2B_*$、$W_*\ge V_*+4\eta_*$，并且跳跃位于$i-t$处的规定窗口内。在$a\ge L_i$处，上一次切割有$s_{i-L_i}=0$，所以附加的总和至少为$1+3A_{\lfloor a/2\rfloor}-\max(A_a,A_{a-L_i})\ge1$。这里未移动的总和至少是$1+3A_{\lfloor a/2\rfloor}-A_a\ge1$。

要组装升降机，如果每个标签是切口，则在每个标签处使用其自己的点，否则将前一个切口点前进$L_i$。这个和的弗罗贝尼乌斯是每个标签处$L_i$结转的总和。接下来是重新索引标签，如果前面的标签是剪切，则从$L_i=1$开始，否则为$L_i=L_{i-1}+1$。在第二个升降机$w$中，第一侧根据哪一侧具有可区分的符号来选择自己的或前一个切割点。因此，杯子测试中的差异是与刚刚检查的边界的相同标签差异，或者是与移动的边界的弗罗贝尼乌斯平移。不同的标签通过 Teichmüller 幂等配对为零。有限模杯下降现在使用三个指数之和，即$51\kappa$。

<a id="grh-heading-165"></a>

##### 适用于分离的厚标签。

取$j=J$、$n=G=2W_*$、$s_i=0$、$s_0=\lfloor3B_*/5\rfloor$、$X_0=X$、$\kappa=12(J+1)X+1$。切口是接下来的$J$标签较薄的位置。不是切割的厚标签前面有$J$个薄标签，因为该间隔中的厚前任标签会在禁止的间隙处给出三个厚标签。因此，较前一步的位置$J+1$是一个切口。如果距离$1,\ldots,2J+1$处没有切割，距离$J+1$处的位置将在此范围内有一个厚的后继，从而产生这样的切割。在最近的前一个切割和$i$之间，严格位于$i$之前的粗位置必须位于距离$L_i-J-1$处：其早先的第一个切割$J+1$步必须是最近的，因为在该粗位置之前任何更近的切割都会将其包含在其下一个$J$标签内。因此，拉伸中的符号变化涉及该位置和$i$。较早的厚位置和前一个切割之间仅存在薄位置，因此如果符号不同，则应用第二种配置。其最后的尺寸条件如下

$$
s_0+2W_*\sum_{a=0}^Jp^a
       <\tfrac35 B_*+4W_*p^J<B_* .
$$

这里假设的界限是$11(p^J+1)W_*\le B_*$。其他切割不等式源自估计的大小假设，以及$51\kappa\le10^4X(J+1)$。

<a id="grh-heading-166"></a>

##### 适用于两种窗口尺寸。

如果后继者较厚，则取$q_0'=\lfloor B_*/p\rfloor$，否则取$s_i=(q_0'-7X)_+$，否则为零。取$j=1$、$n=X$、$G=G_*+W_*$、$s_0=q_0'+12X$、

$$
X_0=(\lfloor\log_p(2B_*)\rfloor+2)X,\qquad
 \kappa=24X_0+1 .
$$

剪切是带有$s_i<\beta_i$的位置。不切其位，后继者厚，则薄；它前面有一个带有$s_i=0$的剪切。因此$L_i\le2$。如果两个位置的符号和$L_i=2$不同，则使用第二种配置$t=0$。确实$q_0'\ge G_*+7X$在这种情况下，并且

$$
\begin{aligned}
 p q_0' - \bigl(s_0+(G_*+W_*)(1+p)\bigr)
   &\ge -2G_*+(7p-19)X-(p+1)W_*\\
   &>0
 \end{aligned}
$$

通过$2G_*<pX$和$W_*\le X$。对于具有厚后继项的切割，使用$s_0-s_i\le19X$和$B_*+W_*\le(p-3)s_0$，使用$q_0'<pX$和$p\ge7$。对于后续较薄的切割，请使用第一种，如$2B_*<p^2X_0$。还有$G\le(p-1)n$和$s_i+W_*\le pn$。因此尺寸条件成立，且$51\kappa\le10^4X(\lfloor\log_p(2B_*)\rfloor+1)$。

<a id="grh-heading-167"></a>

### D.3 局部损失的界

我们使用刚才所述的期间估计来证明局部损失估计。将$x_b=1$放在行上，将$x_b=t_{\max}$放在字符串块上。然后

<a id="grh-eq-crys-defect-one-place"></a>

$$
\operatorname{len}_\ell\bigl(Z_f(T_b^\dagger)/H_v(T_b^\dagger)\bigr)
 \le D_v n_b\,\frac{L_\ell}{x_b}.
\tag{180}
$$

选择足够大的$x$

<a id="grh-eq-crys-defect-size"></a>

$$
\begin{gathered}
  99(Q_*^2+(W+1)Q_*+Q_*+W+m)\le h_2,\\
  99h_2^3\le b_2,\qquad 99b_2(h_2^3+1)\le b_1,\\
  2\log(4b_1)<m,\qquad
  99((\eta+W)Q_*+\eta+h_2)\le h_2^3 .
 \end{gathered}
\tag{181}
$$

确实是[4](#grh-sec-parameter-choice)部分的$k\asymp r\asymp x^5$、$h_2=r^8$、$m\asymp x^{1/2}$、$b_1\sim b$和$b_2\sim xb/x_1$。因此还有$0\le\delta_j<\eta$、$\delta_j+W\le b_2$和$e_v\le D_v\le2f\le h_2$。

<a id="grh-heading-168"></a>

##### 驯服层素数。

如果是$\ell=g_i$，那么$F_v=\mathbf Q_\ell$，所以符号和中心固定在$v$。有限标签提供了最多$r+t_{\max}$个惯性根的列表，每个惯性根被$X^{\ell^i-1}-1$个杀死了$1\le i\le r$个。这使用带有字符串因子的翻译标签的根的规定列表，包括相反位置的逆共轭列表。这个列表中的一个根在于$i$次的无分支扩展，因为它的顺序与$\ell$素数并整除$\ell^i-1$。因此，它的单调最小多项式的乘积在列表中给出了最多次数$N_0'=(r+t_{\max})r$的公共积分零子。另一种常见的消灭因子是$X^{E_0}-1$，正如温和的估计一样。行和字符块通过所选直接和的限制而具有这些消灭符。在泰特对偶中，惯性元素处的湮没子是使用原始块上的逆来读取的。

温和的估计适用于$V_*=W$和$\eta_*=\eta$，因为中心至多是$B_j$、$\ell\ge b^{10}$和$\kappa,\eta,W$是$x$中的多项式。它的指数$3\kappa+150(\eta+W+1)$同样是$x$中的多项式。自$v_\ell(g)\ge1$以来，

$$
2\bigl(3\kappa+150(\eta+W+1)\bigr)
 \le 10^6\frac{m}{k t_{\max}}\,b_1 v_\ell(g)
 \le \frac{L_\ell}{x_b}
$$

对于大$x$。方程[(173)](#grh-eq-crys-defect-power)现在给出[(180)](#grh-eq-crys-defect-one-place)。

<a id="grh-heading-169"></a>

##### 晶体素数。

假设$\ell\nmid g$。放

$$
\lambda=\lambda_\ell,\qquad X=\left\lfloor
                          \frac{2\lambda}{Q_*}\right\rfloor,
 \qquad \mu=\left\lfloor\frac{n_bm}{kx_b}\right\rfloor .
$$

$\lambda$中的阶乘项给出$2b_1<\ell(\lambda+1)$。又$\lfloor\log_\ell(2B_j)\rfloor+1\le m$乘[(181)](#grh-eq-crys-defect-size)。

若为$\ell\le Q_*$，则同上取$J=\lfloor\log_\ell h_2^3\rfloor$。使用$\eta_*=2b_2$、$V_*=W$、$W_*=9b_2$。不等式$W_*\ge V_*+4\eta_*$和$G_j+W\le2b_2$由大小界限得出。由于$\lambda\ge Q_*$在此范围内，$X\ge\lambda/Q_*$。因此

$$
2B_j\le4b_1<4Q_*\lambda\le4Q_*^2X\le h_2^2X .
$$

由此得出$2e_vB_j\le\ell^{J+1}X$，并且从$8h_2<h_2^3<\ell^{J+1}$得出$8e_v\le\ell^{J+1}$。又$11(\ell^J+1)9b_2\le b_1$。使用$e_v\le h_2$和$m=o(h_2)$，和$J+1+d_v+\lfloor\log_\ell(2B_j)\rfloor$最多为$h_2$。从$h_2^2X>2b_1\ge198b_2h_2^3$我们得到剩余的界限$4(J+1+d_v+\lfloor\log_\ell(2B_j)\rfloor)9b_2\le X$。稀疏-粗界给出了至多指数的毁灭力$10^4 Xm$。

如果是$\ell>Q_*$和$\lambda\ge h_2^3$，请使用$V_*=W$、$\eta_*=\eta$、$W_*=W+4\eta$两种尺寸装订。该图表是无分支的。按[(181)](#grh-eq-crys-defect-size)、$5W_*\le G_j$、$W_*\le X$。从$\lambda\ge2Q_*$开始，就有$X\ge3\lambda/(2Q_*)$，因此

$$
X\ell^2>\ell(\lambda+1)>2b_1\ge B_j,qquad
 X\ell\ge\frac{\ell(\lambda+1)}{2Q_*}>
             \frac{b_1}{Q_*}>2G_j.
$$

指数又最多为$10^4 Xm$。在这两种情况下，[(173)](#grh-eq-crys-defect-power)都以$2\cdot10^4D_v n_b Xm$为归一化长度的界限。

最后假设$\ell>Q_*$和$\lambda<h_2^3$。取第三次估算中的$A=2(\lambda+1)$。然后$A\le2h_2^3$和$\ell>2b_1/h_2^3\ge198b_2$。对于任一中心$C\in\{B_j,G_j\}$，

$$
C+W+\eta\le2b_1
   <2\ell(\lambda+1)-6(\lambda+1)=(\ell-3)A.
$$

对于中间不等式，使用 $2\ell(\lambda+1)>4b_1$ 和 $6h_2^3<2b_1$。禁止半径$6(A+\eta+W)$至多为$18h_2^3<C$。在零和薄中心附近，绝对值小于 $\ell$。在粗中心周围，$\ell$ 的非零倍数将在 $(b_1-30h_2^3,b_1+30h_2^3]$ 中具有绝对值，通过 $\lambda_\ell$ 定义中的乘积给出 $\lambda\ge h_2^3$。因此所需的间隙成立。通过双跳组，弦块上的缺陷为零。当 $\lambda<\lfloor h_2/5\rfloor$ 时，该行上的值也为零，此后 $A<h_2/2$ 且双方都避免 $[-A,0)$。否则 $W+1\le X$，由 [(181)](#grh-eq-crys-defect-size) 和 $A+1\le6\lambda$ 中的第一个不等式得到。由于未分支情况下的 $D_v=f_v$，第三个估计将归一化长度限制为 $11D_v(6\mu\lambda+n_b X)$。

在所有三种晶体种情况下，归一化长度最多为

$$
10^5D_v(n_bXm+\mu\lambda)
 \le 3\cdot10^5D_v\frac{n_bm}{kx_b}\lambda
 \le D_v n_b\frac{L_\ell}{x_b}.
$$

这里第一个被加数使用$X\le2\lambda/(kt_{\max})$和$x_b\le t_{\max}$。这就证明了[(180)](#grh-eq-crys-defect-one-place)。

<a id="grh-heading-170"></a>

### D.4 损失总和

$\ell$以上所有地方的有限条件关系是通过取它们的逆像的交集来强加的。该交集的商注入到各个商的直接和中。将[(58)](#grh-eq-local-loss)应用到每个区块和位置，与原来的整体行或字符格。用于行的辅助伽罗瓦扭曲对于上面$\ell$的分解群来说是微不足道的，因此参考行和扭曲行对这些格具有相同的限制。这是块损失比较中使用的本地标识。对于$n$实际行的排名，归一化损失之和最多为

<a id="grh-eq-crys-defect-all-blocks"></a>

$$
\sum_{v\mid\ell}D_v\left(n+\frac{t}{t_{\max}}\right)L_\ell
 =2f\left(n+\frac{t}{t_{\max}}\right)L_\ell
 \le4rfL_\ell .
\tag{182}
$$

这适用于每个块上的任何模数。如果选择的行是一级比较行，则算术比较是相同的，此时公式中的$n=1$。这是[10](#grh-sec-denominators)节中使用的术语。

有理素数之和在[9.7](#grh-sec-fit-summation)节中估计。有$t=5r=t_{\max}$，所以相同的$M_g$和覆盖$t_{\max}$以下所有指数的奇数因子与相同的$b_1,\lambda_\ell,L_\ell$一起适用。在有限素数集上一致，对于大的$x$，$4fL_\ell\log\ell$项和$h_2^{27}(c_\ell+v_\ell(X_{\rm odd}))\log\ell$项的总和最多为$\mathcal B/(2mk)$。因此$\sum_\ell B_\ell\log\ell\le\mathcal B/(mk)$。

<a id="grh-page-first-order-return"></a>

<a id="grh-app-first-order-return"></a>

## E 回到原有层的一阶计算

让$\mathcal O=\mathcal O_{\overline{\mathbf Q}_\ell}$，在形式上的动作中理解所选择的嵌入。固定一剪的有限标签和辅助主同余层级。本附录中$t=t_{\rm in}$为其实际字符串长度。令$\mathcal H$为其积分对角线赫克代数，作用于形式的周围空间，并令$\mathcal R$为那些保留整数类值格的形式的自同态环。$\mathcal H$的动作在$\mathcal R$中。写出$m_\nu=\ell^\nu$、$c=M_g$和$\Delta=\prod_{j\in J}\Delta_j$，其中$\Delta_j=\mathrm{GL}_{n'}(\mathbf F_{w_j})$和$n'$是列表示的等级。当写出算子的和或积时，我们用它们的算子来识别残基组元素$\rho(g)$。通过减少每个添加的紧子群，原始级形式正是$\Delta$-固定形式。在这个子空间上，辅助类值格与原始格相交。辅助水平细化了类别集，并且原始代表的提升因远离$\ell$支持的水平翻译而不同，这给出了相同的局部韦伊测试。

对于$\Delta$的每个子群$D$，有一个整算子$\Psi_D$，其中

<a id="grh-eq-fo-higman"></a>

$$
\sum_{g\in D}\rho(g^{-1})\Psi_D\rho(g)=c\,1 .
\tag{183}
$$

事实上，在辅助主同余层形成标量类集，在其他地方具有完全积分紧致。为每个$D$轨道选择一个代表。它的稳定子是辅助残基群中原类稳定子像的子群，所以它的阶数$s$除以$c$。分配所选择的代表权重$c/s$并将剩余点权重分配为零。将此标量乘数拉回标记的类集。它与标记的级别动作进行交换并保留类值格。在轨道的每个点，精确地对[(183)](#grh-eq-fo-higman)进行$s$次加法应用非零权重。翻译引起的纤维作用在结合中被抵消。

<a id="grh-subsec-fo-local-operator"></a>

### E.1 分裂辅助素数处的局部算子

写下$Q_j=\#\mathbf F_{w_j}$并在指定的局部组中选择驯惯性和几何弗罗贝尼乌斯的生成元$\tau_j,\phi_j$。因此$Q_j\equiv1\pmod{m_\nu}$。令$U_x$为特征系统$x$的归一化伽罗瓦表示，由单位值字符$a$从其附加表示获得。在这些质数$a(\tau_j)=1$。对于伽罗瓦组中的$g$，让

$$
\begin{aligned}
R_j(g)(x)&=\mathop{\mathrm{tr}}\bigl((U_x(\tau_j)-1)U_x(g)\bigr),\\
 S_j(g)(x)&=\mathop{\mathrm{tr}}\bigl((U_x(\phi_j)-1)e_j(U_x(\phi_j))U_x(g)\bigr).
\end{aligned}
$$

这里$e_j\in\mathcal O[X]$有$e_j(1)=1$。$g$处的特征系数是归一化球面赫克系数的极限，由[9.1](#grh-sec-fit-galois)部分的弗罗贝尼乌斯近似和连续性决定。归一化因子是所用素数的单位。类值格的保留是有限多个对角特征值上的闭条件，因此这些限制属于$\mathcal H$。特别是$R_j(g)$和$S_j(g)$通过展开成族元素的痕迹属于它。

让$T\in\mathcal H$。对于这个局部构造，假设在每个原始级系统$x$（其中$T(x)\ne0$）上，其单调球面赫克多项式$P_{j,x}$满足

<a id="grh-eq-fo-root-string"></a>

$$
P_{j,x}(\iota^{-1}(a(\phi_j))^{-1}X)
   = \prod_{i=0}^{t-1}(X-Q_j^i)\,C_{j,x}(X),
 \qquad C_{j,x}\mid \iota^{-1}(e_j)(X) .
\tag{184}
$$

商$C_{j,x}$包括因变量变化而产生的前导标量。输入$N_j=\sum_{g\in\Delta_j}\rho(g)$、$N_J=\prod_{j\in J}N_j$、$\kappa=2n'!$。

对于下面的使用，请考虑其归一化列矩阵始终具有特征值 1 且与最大理想模$\pi$处的归一化列系数一致的系统。在分裂球素数$w\nmid\ell$处，引理[10.3](#grh-lem-denominator-hecke-string)给出完整的单子赫克字符串，从几何弗罗贝尼乌斯处规范化字符的逆开始。

选择辅助 Frobenii，其中 $\pi$ 处的归一化行具有单位值为 1 的特征多项式。这个条件是开放的。在任何伽罗瓦元素附近，对于一些平凡分圆特征的 $\delta$，可以通过在左侧乘以 $\delta^{m_\nu}$ 来达到具有此属性的留数类。事实上，使用所选行上标量惯性元素的幂。其标量的余数的阶数大于行秩，并且采用 $m_\nu$ 次幂保留该阶数。多项式 $\det(1-ZU_{\rm row}(g))$ 在这些不同的残差标量中最多具有多个根。相同的弗罗贝尼乌斯限制可以包括球形局部兼容性和避免旧位置。在选定的素数处，将每个此类系统的归一化一元多项式除以 $\prod_{i<t}(X-Q_w^i)$。精确的整除性来自根字符串。$\eta<1$ 的近似和行加串迹恒等式给出归一化多项式与所选提升上的特征多项式的同余。分圆弦一致，因为 $\epsilon(\phi_w)^{-1}=Q_w$ 为几何 Frobenius。因此，模数除法给出了剩余因子与所选行多项式的同余。它的价值是一个单位。将剩余的每个因子除以它的值 1，并取它们的乘积为 $e_j$。这将在所有此类系统上使用 $e_j(1)=1$ 验证 [(184)](#grh-eq-fo-root-string)。

<a id="grh-heading-173"></a>

##### 线算子的正交性。

令$q$为局部残差基数，并放入$N=n'$、$n=N-1$。令$\varphi$为具有赫克个特征值$t_i$的球形特征向量，其中第$i$个算子对$\varpi\mathcal O_w^N$和$\mathcal O_w^N$之间索引$q^i$的格求和。将$\varphi$在包含第一个基向量的相同格上的平移之和写为$v_i$。因此$v_0=\varphi$和$v_N=0$。在亲$p$Iwahori 不变量上，$U$是$\beta=\mathop{\mathrm{diag}}(\varpi,1,\ldots,1)$作用的紧凑均值的$q^n$倍。事实上，其双陪集的陪集由第一行中具有自由残基条目的$q^n$上部单能表示。写出$U^*$作为它的伴随词，由与$\beta^{-1}$相同的紧凑均值给出。

乘以$\beta$，然后进行第一行平移，给出其残差子空间省略第一个向量的格。索引$q^{i+1}$格上的纤维是在其残差子空间上消失并在第一个向量上取值 1 的泛函集合。它的尺寸为$q^i$。对偶性给出了伴随计数，其约定如下。

<a id="grh-eq-fo-line-recurrences"></a>

$$
\begin{aligned}
 Uv_i &=q^i(t_{i+1}\varphi-v_{i+1}) &&(0\le i\le n),\\
 U^*v_i&=q^{-i}t_i U^*\varphi-q^{n-i}v_{i-1} &&(1\le i\le n),\\
 U^*\varphi&=(q^n/t_N)v_n .
\end{aligned}
\tag{185}
$$

事实上，$D=\mathop{\mathrm{diag}}(1,\varpi^{-1},\ldots,\varpi^{-1})$采用包含第一个向量的索引$q^{n-i}$格到索引$q^i$这样的格的对偶。对偶满球面和具有由标量$\varpi^{-1}1$表示的特征值$t_{N-i}/t_N$。在$D^{-1}$共轭下，转置的第一行单能函数在对角线下方获得一个因子$\varpi$，并在亲$p$Iwahori均值中消失。这给出了自$D^{-1}=\varpi\beta^{-1}$以来的第二个恒等式。最后使用$v_n=\rho(D^{-1})\varphi$（单个翻译）和$t_N\ne0$。

写出$a_i=(-1)^iq^{i(i-1)/2}$、$P_0=1$，并让$P_{i+1}(X)=XP_i(X)+a_{i+1}t_{i+1}$。模数赫克多项式是$P_N$。第一次重复给出$P_i(U)\varphi=a_i v_i$和$P_N(U)\varphi=0$。$\varphi$的循环$U$-空间在另外两个递推的$U^*$下是稳定的。对于$P_N$中的任何根$\alpha\ne0$，输入$D_\alpha=P_N/(X-\alpha)$。恒等式$D_\alpha=\sum_{i=0}^{N-1}\alpha^{N-1-i}P_i$，后跟[(185)](#grh-eq-fo-line-recurrences)，得出

$$
\alpha U^*D_\alpha(U)\varphi
   =q^{-N}P_N(q\alpha)U^*\varphi
             +q^{n-1}D_\alpha(U)\varphi .
$$

假设$q\alpha$也是根，则放入$z=D_\alpha(U)\varphi$。如果是$z\ne0$，则$Uz=\alpha z$和$U^*z=q^{n-1}z/\alpha$。这些恒等式与$z$的内积给出$|\alpha|^2=q^{n-1}$，因此得出$U^*z=\bar\alpha z$。将$U^*\varphi$与$z$配对给出

$$
\alpha\langle\varphi,z\rangle
  =\overline{\frac{q^nP_n(\alpha)}{t_N a_n}}\,
       \langle\varphi,z\rangle
  =\frac{q^{2n}}{\bar\alpha}\,\langle\varphi,z\rangle ,
$$

使用$P_N(\alpha)=0$。两个标量不同，因此$z$与$\varphi$正交。由于它是一个$U^*$-特征向量，因此它与整个循环$U$-空间正交，与其在那里的隶属关系相矛盾。因此$D_\alpha(U)\varphi=0$。对于长度为$t$的字符串，将此取消应用于每个非终结根。获得的多项式的最大公约数是去除每个非终结根的一份副本的赫克多项式。它消灭了循环空间。由于该空间的正交补是$U$-稳定的，因此每当$P_N(d^{-1}X)=\prod_{i<t}(X-q^i)C(X)$和$y$亲$p$Iwahori固定时，这证明了$\varphi$到$((dU-q^{t-1})C(dU))y$的正交性。对于$t=1$，请使用$P_N(U)\varphi=0$。

<a id="grh-lem-fo-aux-local"></a>

**引理 E.1**. 对于每个$j$，在局部群代数$w_j$处都有一个保格算子$F_j$。它与$\mathcal H$以及在其他辅助素数处构造的算子可交换。对于每个$u\in\Delta_j$有$Z_{j,u}\in\mathcal R$使得

<a id="grh-eq-fo-local-tie"></a>

$$
\begin{aligned}
 cF_j(\rho(u)-1)&\equiv N_j Z_{j,u}\pmod{m_\nu},&
                 T N_J Z_{j,u}&=0,\\
 \kappa F_j R_j(g)&\equiv\kappa N_j S_j(g)\pmod{m_\nu},&
                 N_jR_j(g)&=0 .
\end{aligned}
\tag{186}
$$

同余位于积分自同态环中。这两个等式在特征为零的形式空间上成立。

*证明。* 固定$j$，将$\Delta_j$缩短为$D$，将$N_j$缩短为$N$，让$H\le D$稳定第一条坐标线。$H$上的第一个对角线条目通过对 Artin 图像为$\tau_j$的残差生成器取离散对数给出字符$b_H\colon H\to\mathbf Z/m_\nu$。$b_H$及其传递$b_D\colon D\to\mathbf Z/m_\nu$都消失在上单位三角形群上。对于转移来说，这是因为它通过行列式进行分解。事实上，平移产生特殊的线性群并且具有素数阶$\ell$。令$\gamma$为对角矩阵，其中残差生成器位于第一个条目和其他位置。矩阵$\gamma^{n'}$和该生成器的标量矩阵具有相同的行列式。对于标量矩阵，传输是值$1$的$[D:H]$个副本的总和。该索引为$1+Q_j+\cdots+Q_j^{n'-1}\equiv n'\pmod{m_\nu}$。由此可见

<a id="grh-eq-fo-transfer-scale"></a>

$$
n'!\,b_D(\gamma)=n'!\quad\text{在 }\mathbf Z/m_\nu .
\tag{187}
$$

对于$\mathbf Z/m_\nu$上的整数值函数$f$，写

$$
W_H(f)=\sum_{h\in H}f(b_H(h))\rho(h),
$$

并使用$b_D$定义$W_D(f)$。令$U$为未归一化的亲$p$Iwahori算子，附加到第一个条目$\varpi_j$且所有其他条目均为对角矩阵。它对双陪集的右陪集求和。这里$p$是$w_j$的残基特征。放

$$
E_j(X)=(X-Q_j^{t-1})e_j(X),\qquad
   B(f)=\iota^{-1}(E_j)(\iota^{-1}(a(\phi_j))U) W_H(f).
$$

$W_H(f)$的图像被亲$p$岩堀固定，因为它的残基子群有$b_H=0$。$U$中的多项式在那里起作用，并且是局部平移的积分和。结果值再次是亲$p$Iwahori 固定的，因此属于主同余层空间。此外，$U$保留了线斜线通过其第一个对角线条目的字符所作用的子空间。人们可以通过在与$\mathop{\mathrm{diag}}(\varpi_j,1,\ldots,1)^{-1}$共轭之前使用亲$p$Iwahori元素清除对角线的第一行来看到这一点。这种共轭保留了已清除矩阵上的旁角字符和第一个对角字符。亲$p$Iwahori 的紧凑均值给出了所断言的等方差。特别是$\rho(h)B(1)=B(1)$对应$h\in H$，重新索引后给出$B(f)\rho(h)=B(f(\cdot-b_H(h)))$。

在原始级系统上，其中$T\ne0$，根串[(184)](#grh-eq-fo-root-string)和上面的线算子计算在缩放算子中给出了与$E_j$的图像正交。事实上，剩下的因子$C_{j,x}$除以$e_j$，并且$U$中的所有多项式都保留了亲$p$Iwahori 不变量。由于$N_J$与原始层中的图像自伴，因此得到$T N_J B(1)=0$。

选择左陪集代表$x_i$为$D/H$，写$u x_i=x_{ui}h_{u,i}$，带$h_{u,i}\in H$。令$C_+=\sum_i\rho(x_i)$、$C_-=\sum_i\rho(x_i^{-1})$，并选择一个整数提升$v\colon \mathbf Z/m_\nu\to\mathbf Z$的恒等式。定义

<a id="grh-eq-fo-explicit-f"></a>

$$
F_j=C_+ B(-v) C_- .
\tag{188}
$$

对于$u\in D$，在定义$C_-$的和中右乘$\rho(u)$，将索引$i$处的$B(-v)$替换为$B(-v(\cdot-b_H(h_{u,i})))$。其权重之差与常数$v(b_H(h_{u,i}))$一致。由[(183)](#grh-eq-fo-higman)换取$H$，并在$H$、$N\Psi_H B(1)=cC_+B(1)$下留下$B(1)$的不变性。因此可以采取

$$
Z_{j,u}=\Psi_H B(1)\sum_i v(b_H(h_{u,i}))\rho(x_i^{-1}).
$$

将左侧$N\Psi_H B(1)$的恒等式乘以$T N_J$。右侧消失，给出$|D|T N_J\Psi_H B(1)=0$。取消特征零中的$|D|$即可得到精确的湮灭。

对于跟踪标识，请使用

$$
\begin{aligned}
R'_j(g)(x)&=\mathop{\mathrm{tr}}\bigl((U_x(\tau_j)-1)E_j(U_x(\phi_j))U_x(g)\bigr),\\
 S'_j(g)(x)&=\mathop{\mathrm{tr}}\bigl(E_j(U_x(\phi_j))U_x(g)\bigr).
\end{aligned}
$$

我们解释这两个角色的评价。考虑具有字符$\chi\circ b_H$和$\chi(n'!)\ne1$的线隐喻类型。在扭曲之前使用所附的表示形式，并为其驯服矩阵写上$M$减去$1$，为其弗罗贝尼乌斯矩阵写上$P_\phi$，并写下$\zeta=\iota(\chi(1))$。对于这种类型的每个非零向量，仿似相容性给出了该向量上的指数泛函$\Lambda$非零。其在$\varpi_j$处的第一个值$\theta_0$的特征是$\Lambda(Uz)=\theta_0\Lambda(z)$。多项式$(X-1)(X-\zeta)$杀死了与$P_\phi$交换的驯服矩阵。$\phi_j\tau_j^d$的消灭多项式有$i>0$的根$\iota(\theta_0)\zeta^d$和$\iota(\theta_i)$。因此，如果$Q(X)=\prod_{i>0}(X-\iota(\theta_i))$，那么

$$
\bigl(P_\phi-\iota(\theta_0)\bigr)
                            Q(\zeta^d P_\phi)M=0 .
$$

取$d=0,\ldots,n'-1$。$\zeta$的权力与$\chi(n'!)\ne1$不同。比较 Vandermonde 的系数并使用$Q(0)\ne0$得出$P_\phi M=\iota(\theta_0)M$。为了获得一阶算子恒等式，将此论证应用于$R_j(g)\,a(\phi_j)Uz$和$\mathop{\mathrm{tr}}(U_x(\phi_j)M U_x(g))z$之间的差，并将标量转移到形式空间。如果该差值非零，则为其获得的泛函也非零，但$P_\phi M$和$\Lambda(Uz)=\theta_0\Lambda(z)$的关系给出零。由于$U$保留了类型，迭代证明了多项式恒等式。在完整残基组的行列式$\chi\circ b_D$上，所有对角线条目都给出相同的旁喻特征。因此，驯服矩阵通过标量$\iota(\chi(b_D(\gamma)))$起作用。

让$k_0=n'!$。移位$k_0$减去权重上的同一性仅留下带有$\chi(k_0)\ne1$的行字符。第一次评估，然后是行列式评估，给出了等式

$$
\begin{aligned}
 B(f(\cdot-k_0)-f)R_j(g)&=W_H(f(\cdot-k_0)-f)R'_j(g),\\
 W_D(f)R'_j(g)&=(\rho(\gamma)-1)W_D(f)S'_j(g).
\end{aligned}
$$

对于多项式$1$和常数权的第二个等式，右侧为零。这给出$NR_j(g)=0$。在$C_+W_H(v)C_-$中，$u$处的系数为$\sum_i v(b_H(h_{u,i}))$。根据传递的陪集公式，这是全等模$m_\nu$到$v(b_D(u))$。采取$f(x)=-v(x)(v(x)+k_0)$。移位后的差是$2k_0 v(x)$模$m_\nu$，所以$\kappa F_jR_j(g)$与$-\kappa(\rho(\gamma)-1)W_D(v)S'_j(g)$全等。将$W_D(v)$平移$\gamma$，每个权重都会改变$-b_D(\gamma)$。因此方程[(187)](#grh-eq-fo-transfer-scale)给出$\kappa N S'_j(g)$。最后$E_j(X)\equiv(X-1)e_j(X)$模$m_\nu$，得到想要的同余。所有局部因子都在指定的分割对上得到支持，因此不相交的支持在不同的素数处给出它们的交换。 ◻

<a id="grh-subsec-fo-ordered-places"></a>

### E.2 有序辅助位的使用

我们指定有序素数选择的互易输入。对于$m_\nu=\ell^\nu$，将$K_\nu=\ker(\epsilon\bmod m_\nu)$放入$E$的伽罗瓦组中。固定正类型$e<t$，$K_\nu$中早期一阶 Frobenii 的列表在不同的实域素数上，以及$K_\nu$中最多指定的点。本原互易断言提供了一个局部常数函数$z\colon G_E\to\mathbf Z/m_\nu$和一组有限的实域素数$D_z$。在$K_\nu$上，该函数是可加的，对于复共轭来说是奇数，并且在$g$至$\epsilon(g)^{e+1}$的共轭下进行变换。它会杀死指定的点并在$K_\nu$上的某个位置取一个单位值。对于$D_z$之外的$K_\nu$中任何新的一阶 Frobenii 的有限列表，其下方有不同的实域素数，请考虑扭曲的偶上循环$-e$，并在该列表及其共轭和$\ell$处允许分枝。要求它在早期的 Frobenii 和上面$\ell$分解群的分圆核上消失。如果新列表中的$z$除了一个弗罗贝尼乌斯之外全部消失，那么其值的两倍就会消除该素数处上循环的驯服值。该断言适用于循环系数，然后适用于通过加性对偶性的所有有限系数扩展。

要在实数子域$K=E^+$上应用分裂素数对偶性，请将分圆特征从$G_E$扩展到$G_K$，以便复共轭在扩展上按 1 起作用。扩展名是乘积$\epsilon\eta_{E/K}$，其中$\eta_{E/K}$是二次特征。使用模块$M=(\mathbf Z/m_\nu)((\epsilon\eta_{E/K})^{-e})$。在无穷位处是微不足道的。设$S_K$由$\ell$以上的位置和较早的实域素数组成，并令$s_\ell$和$s_0$分别为$S_K$这两部分的位置数。在较早的素数处施加零局部条件。上述$\ell$对分解群中扩展分圆特征的核施加了消失。两个条件都包含局部共边界。对于第二个条件，通过在扩展字符的原循环图像的生成器处进行评估，允许的$\ell$-扭转局部上循环的空间最多具有基数$\ell$。

输入$F=E(\mu_{m_\nu})$和$G=\operatorname{Gal}(F/K)$。将$S_K$扩大到一个有限集$S^+$，其中包含$F$中衍生的位置，以及足够的位置以通过它们在$S^+$之上的素数来生成中间域的类群。这是可能的，因为中间字段的数量是有限的，并且每个类组都是有限的。在本段中，原$S_K$中塞尔默小组的条件仍然有效。与$F$的$S^+$个单位的$m_\nu$个根相邻。这通过单位定理给出了$K$的有限伽罗瓦扩展。对于其伽罗瓦群中超过$F$的每个元素，选择一个具有算术弗罗贝尼乌斯作用和驯服生成器的分割测试素数。 Chebotarev 允许质数不同且在外部$S^+$。用$d$表示它们的数量，并用$i(u)$表示对这些根具有$u\in G_F$作用的索引。检验索引$i$处的算术 Frobenius 给出$F$的$S^+$-单元上的幂-留数同态$b_i$。

设$Y$为$M$的余环群，局部条件为$S_K$，实共轭处为零值，测试素数处允许有分枝。对于有界指数和固定分枝集的特征，受分裂域和类域论的限制，它是有限的。对于超过$F$的上循环，在$S^+$以上的分解群上是微不足道的，并且在测试素数之外无分支，类域互易给出了其驯服值的以下描述。使用测试发生器的共轭体$\sigma^{-1}\tau_i\sigma$、$\sigma\in G$，它们的符号由相同的元素共轭。值$f_{i,\sigma}\in\mathbf Z/m_\nu$的元组恰好在以下情况下发生超过$F$的同态：

<a id="grh-eq-fo-sunit-annihilator"></a>

$$
\sum_{i,\sigma} f_{i,\sigma}\, b_i(\sigma u)=0
                \qquad (u\in\mathcal O_{F,S^+}^{\times}).
\tag{189}
$$

事实上，在伊代尔上，在$S^+$之上的完整本地组上使用琐碎字符，在测试单元上使用指示的功率残基字符，在其他单元上使用琐碎字符。这些子群与主伊代尔一起生成伊代尔，因为$S^+$类群是平凡的。它们与主伊代尔的交点正是$S^+$-单位。因此，本地字符延伸到恰好位于[(189)](#grh-eq-fo-sunit-annihilator)下的伊代尔类组。 Artin互惠实现了扩展特性。通过剩余电量符号定向驯服的发电机会给出显示的符号。在添加进一步的分割测试素数后，该论点也适用。

给定[(189)](#grh-eq-fo-sunit-annihilator)，将其与$F$的同态乘以任意$a'\in M$，并限制为$K$。循环在测试$i$时具有驯服值$\sum_{\sigma}\sigma(f_{i,\sigma}a')$。$S^+$以上各处的限制都是局部共限制公式的共界，因此结果满足$S_K$的条件。它在实共轭处也会消失，因为它的限制存在共界并且系数作用微不足道。这构建了比较测试指数所需的平衡循环。如果单位根上的弗罗贝尼乌斯作用是另外两个作用的乘积，则在[(189)](#grh-eq-fo-sunit-annihilator)中使用它们的幂余数相等。平衡向量在三个索引处都有条目$a',-a',-a'$。对于共轭作用，单位根上的恒等式$b_{gug^{-1}}(y)=\epsilon(g)b_u(g^{-1}y)$给出第三个条目$-\epsilon(g)g^{-1}a'$。因此，$Y$上的驯服评估的任何消灭子$n=(n_i)$都会给出$G_F$上的加性等变图$u\mapsto n_{i(u)}$，其值在$M^*(1)$中。在例外集之外的新分裂素数处，将其符号与$i(u)$处相等的旧符号进行比较。扩大集上的平衡上循环在新素数处具有规定的驯服值，在旧素数处具有负值。从给定的塞尔默上循环中减去所有新素数处的上循环。结果在新素数处是未分支的，因为那里的驯服值消失了。在旧测试集上应用$n$证明了弗罗贝尼乌斯的断言之和------驯服配对。

计数时，输入$W=M[\ell]$，让$G_{F'}$固定$W$和$\mu_\ell$。它包含$G_F$，并且$[F':K]$与$\ell$互质，因为这两个动作取$\mathbf F_\ell^\times$中的值。添加两个素数，其 Frobenii 代表$\operatorname{Gal}(F/F')$的生成元。这个商最多需要两个生成器：它嵌入由修改的分圆特征模$m_\nu$和二次符号生成的群的乘积中。修改后的分圆图像是循环的，当它位于$1+4\mathbf Z_2$时，也在$\ell=2$处。对于$F'$的$S^+$单位的$\ell$次根，旧测试 Frobenii 检测$G_F$的作用，因为$m_\nu$可以被$\ell$整除。然后两个新的 Frobenii 检测到$G_{F'}$的其余部分。因此，$F'$模$\ell$的$S^+$-单元上的联合幂余数图是内射的。目标是常规$\mathbf F_\ell[\operatorname{Gal}(F'/K)]$模块的$d+2$个副本的总和，使用素数的所有共轭处的符号。

其单元模块写$G'=\operatorname{Gal}(F'/K)$、$U_{S^+}$。在$S^+$和无穷大处选择局部共边界平凡化的上循环给出$W^{d+2}$中的驯服向量。到[(189)](#grh-eq-fo-sunit-annihilator)的前进方向，其与单位符号的联合配对消失。地图

$$
W^{d+2}\oplus W^{G'}\longrightarrow
 \operatorname{Hom}_{G'}(U_{S^+}\oplus\mathbf Z,W)
$$

由这些配对给出，并且$\mathbf Z$的副本上的值是onon。通过对素数到$\ell$组$G'$上的线性扩展进行平均，单位上的任何等变函数都可以在常规模上扩展。因此，可能的驯服向量的数量最多是该内核的大小。当驯服向量为零时，上循环在$F'$上限制为零：其受限特征到处都是无分支的，并且在$S^+$以上为零，从而生成类群。它下降到$G'$并且是一个共边界。这些共边界的数量是$\#W/\#W^{G'}$。每个局部平凡化的选择由$\operatorname{Hom}_{G'}(\mathbf Z[\mathcal P],W)$来计数，其中$\mathcal P$是$F'$在$S^+$之上和无穷大的位置的集合。等变狄利克雷单位定理给出了$U_{S^+}\oplus\mathbf Z$和$\mathbf Z[\mathcal P]$相同的有理特征。它们的自由部分在$\ell$处约简后具有与$W$相同的特征重数，通过与分母$|G'|$的特征幂等。单元模块中的扭转只会增加坎数。将三个界限相乘可知，平庸上循环的数量最多为$\#W^{d+3}$。

对于局部计数，将任意局部常数附加到塞尔默共循环的$S^+$和无穷位处。将其发送到其本地限制减去$S_K$每个位置处指示的共边界，并发送到$S^+\setminus S_K$处调整后的弗罗贝尼乌斯值。内核由刚刚计算的平凡的循环组成。这是因为在$S_K$之外，上循环在$S^+$的选定位置处未分支，因此单个弗罗贝尼乌斯值决定了每个调整后的限制。在真实的地方，循环车根据定义消失了。该图像在局部范围内最多有$\ell^{s_\ell+|S^+\setminus S_K|}$个元素。两个额外的质数被允许产生这个计数，这也限制了原始的$\ell$-扭矩。消去$S^+\setminus S_K$处任意常数的个数，得到

<a id="grh-eq-fo-split-count"></a>

$$
\#Y[\ell]\;\ell^{s_0+s_\ell+[K:\mathbf Q]}
       \le \ell^{d+3+s_\ell}.
\tag{190}
$$

由于$[K:\mathbf Q]\ge4$，[(190)](#grh-eq-fo-split-count)给出$\#Y[\ell]\ell^{s_0+1}\le\ell^d$。消灭驯服评价和至多$s_0$个指定点规定的坐标。保留了一个原始向量。否则，该联合歼灭子位于$\ell(\mathbf Z/m_\nu)^d$处，并且对应于$Y^\vee\times(\mathbf Z/m_\nu)^{s_0}$的映射的图像具有大小为$\ell^d$的模$\ell$的商。其$\ell$-扭力的大小最多为$\#Y[\ell]\ell^{s_0}<\ell^d$，矛盾。向量的单位坐标是通过测试弗罗贝尼乌斯实现的。将对偶同态限制为$G_E$，取逆来读取几何Frobenii。双字符$\epsilon(\epsilon\eta_{E/K})^e$仅限于$\epsilon^{e+1}$，对于复杂的词形变化是奇数。

$G_E$ 上的偶上循环通过将其在复共轭处的值设置为零来扩展到 $G_K$。均匀性和扩展分圆特征的使用赋予了上循环特性。加倍扩展使其在实共轭处和 $\ell$ 之上的分圆核上消失。$G_E$ 之外的此类内核的元素与 $E$ 上的相应内核相平方，并且其平方的值是其值的两倍。由于无分支性和弗罗贝尼乌斯条件，在早期素数处扩展已经为零。在分裂素数时，$E$ 上所选生成器的驯服值是 $K$ 上使用的生成器值的倍数。对加倍的延伸应用温和的互惠。当只有一个弗罗贝尼乌斯项幸存时，其系数乘以原始驯服值的两倍为零，如原始断言中所声称的那样。

对于辅助素数的有序选择，首先选择一个分圆分隔元素$\gamma$，使得$\epsilon(\gamma)^d-1$除以$\ell^h$对于每个$0<d<t$，还有$h\le v_\ell(c)$。对于$\ell>h_2^2$，在$G_E$上取原始残差分圆值，这是可能的，因为$E$的分圆导体小于$h_2$。然后$h=0$。否则，在远离$\ell$的任一原始标记分裂素数处选择弗罗贝尼乌斯。各相关阶差除$c$。输入$a_0=\gamma^{-1}$和$C=\ell^{h_2h}$。对于固定类型，与其他类型的分圆差异的乘积，乘以附加$(\ell^h)^3$，除以$C$。这包括互易和共边界计算中的因子 2。在$\ell=2$处，$G_E$处的分圆值是一模四。

取索引集$J$为正类型与检测集$S_0$中的一个点的对，按字典顺序排列。检测器是有限列表，它恢复 Tate-twist 模块上$\ell$之外未分支的上循环。其对$\ell\le h_2^2$的绑定$|S_0|\le h_2^{20}$给出$(|J|+|S_0|)v(C)\le h_2^{22}h$。对于$h=0$来说，成本为零。选择$\nu$之前列表已固定。

在步骤$j=(e,s)$，将$K_\nu$上可能的规律值的整数提升子群投影到$e$类型的早期规律的坐标。它是自由阿贝尔群的一个子群，其秩为这些定律的数量。$K_\nu$提升整基础值的选择要点。应用原始断言来消除这些点。使用$K_\nu$上的可加性，从新定律为单位的点减去基提升的组合。所有早期类型$e$的定律现在都在结果点消失。将标量对$m_\nu$取模提升为整数，并应用于$K_\nu$运算符的阿贝尔化

$$
\prod_{b\ne e}\bigl(\operatorname{Ad}(\gamma)
                              -\epsilon(\gamma)^{b+1}\bigr).
$$

这消除了不同类型的早期定律，并将新值乘以规定的分圆差异的乘积直至一个单位。选择结果中具有代表性的$u\in K_\nu$。让$g_s=(a_0s)^{-1}(sa_0)$。选择$\delta^{m_\nu}g_s g_s^c u(u^c)^{-1}$附近的下一个几何弗罗贝尼乌斯，并通过$\delta$达到上述允许的弗罗贝尼乌斯限制。这个弗罗贝尼乌斯可以避免早期的特殊场景和真实的地方。它杀死了所有早期的法则，并且它的新法则值是$u$处数值的两倍。因此，新法值的两倍将$C$除以$\mathbf Z/m_\nu$。在同一点上，任何类型为$e$的无枝偶上循环的值都是$g_s$处的值的两倍。这些有限多个循环条件可以包含在弗罗贝尼乌斯邻域中，并且加法对偶性在每个有限系数扩展上给出它们。

在较早的驯服值消失后，较早的位置可能会从允许的分支集中删除。将步骤$j$中的法则应用到剩余的列表中。后来的弗罗贝尼通过构造废除了该定律，证明了所需的三角驯服消灭。如果一个偶上循环$z$在所有这些地方都是未分支的并且在其类型的 Frobenii 上消失，则$2z(g_s)=0$在每个探测器$s$处。有了$d(g)=\xi_e(g)-1$，地图$g\mapsto d(a_0)\,2z(g)-d(g)\,2z(a_0)$是$\ell$之外无分支的余圆。通过$g_s$处的上循环评估，它在探测器上消失，因此到处消失。这是系数计算中使用的偶共界关系。

<a id="grh-subsec-fo-first-order-coefficient"></a>

### E.3 一阶系数

使用包含有限多个表示的系数和稳定格的有限系数环$O\subset\mathcal O$。为了证明这样一个环就足够了，$\overline{\mathbf Q}_\ell$的有限子外延可以通过克拉斯纳引理来计算，通过用$\mathbf Q$上的一个代数来逼近一个本原元素。这些字段上的矩阵组是封闭的。贝尔紧致图像定理给出了其中一个的开子群。相邻的有限多个陪集代表的条目给出了整个图像的定义域。$O$基的平移跨度位于初始格和它的有界倍数之间，并且是不变的。将$O$放大为有限多个分离系数和多项式。写下$v(\ell)=1$并按[9.1](#grh-sec-fit-galois)节中的方法归一化长度。令$\Lambda=O[X_j:j\in J]$和$\mathcal A=\Lambda[\operatorname{Gal}(\overline E/E)]$，群元素用$[g]$表示。写出$\chi_x$作为从整列表示中得到的$\mathcal A$的表示。在切割时，选择其格为扭曲行与字符格$\xi_e=\epsilon^{-e}$，$0\le e<t$的直接和。这种选择可以通过提升和跟踪非简并性的特征相等来实现。用$\psi_x$和$\eta_e$表示对行和字符$\xi_e$的评价。令$x=\pi$为所选提升。

我们使用类型$e$的有序辅助位，每种类型的素数是连续的。输入$J_e=\{j:\text{下列对象的型 }j \text{ 是 }e\}$和$X_I=\prod_{j\in I}X_j$。不存在零类型的素数。在每对的两个共轭处使用$\tau_j,\tau_j'=(\tau_j^c)^{-1}$和$\phi_j,\phi_j'=(\phi_j^c)^{-1}$，每对有一个变量。两个地方的迹线生成器属于同一个迹线理想。事实上，共轭自对偶性将逆共轭处的迹表达为原始位置处的迹，其中组检验$g$替换为$(g^c)^{-1}$，乘以其分圆标量。在驯服的生成器上，标量贡献因子一。弗罗贝尼乌斯的每一次方都是对$m_\nu$取模。展开$(X-1)e_j(X)$仅给出$m_\nu$-差值中迹线的倍数。两个Frobenii的驯化字符值也是对$m_\nu$取模1，所以$e_j(\xi_e(\phi_j))$和$e_j(\xi_e(\phi'_j))$都是对$m_\nu$取模1。

在有序素数结构中选择分隔元素$a_0$和整数$h\le v_\ell(c)$。设置$C=\ell^{h_2h}$。对于每个$e$，所有$\xi_e(a_0)-\xi_b(a_0)$、$b\ne e$的乘积除以$C$。为检测未分支 Tate-twist 上循环的有限集写下$S_0$并设置$S=S_0\cup\{\tau_j,\tau_j':j\in J\}$。构造给出$(|J|+|S_0|)v(C)\le h_2^{22}h$。在归一化器中使用指数$m_0+h_2h$和$m_0=\lfloor rB_\ell\rfloor+1$。更明确地说，如果$\gamma_0$作用于$\pi$至$y_0$处的行，并以$y_0-1$为单位，并且作用于字符，则令$b_x$为$x$处的行列式

<a id="grh-eq-fo-normalizer"></a>

$$
U_x(\gamma_0a_0)-1-y_0(U_x(a_0)-1)
       +\ell^{m_0}C\sum_g\theta_g(U_x(g)-1) .
\tag{191}
$$

这里整数$\theta_g$有有限支持。每个这样的行列式在切割时都是零，因为平凡的字符是一个块。为了一般地选择系数，在$U_x(g)-1$可逆的系统中，改变该矩阵的系数。其行列式作为该系数中的多项式具有非零首项。对系统进行有限归纳，避免每个阶段的有限多个整数根，给出下面使用的同时支持条件。

我们记录这些关系及其决定因素。令$\delta_v$为$\ell$之外扭曲和原始水平位置处的驯服生成器，包括两个逆共轭副本。为每个系统选择多项式$o_v\in O[X]$和$(X-1)o_v(X)$消去$U_x(\delta_v)$。在扭曲的地方使用$o_v=\psi(\delta_v)-X$最多一个单位，其中$\psi$是扭曲的虚拟角色。在原始级别的地方使用$o_v=1+X+\cdots+X^{c-1}$，因为驯服的特征值可以除以$c$。列驯服条件给出多项式湮没，分圆特征在$\delta_v$处均取值1。用$S_1$表示生成元组$(U_x(g)-1)_x$的$O$跨度的有限列表，并令坐标列表为$\delta_v$、$S_1$和$S$的不相交并集。对于每个组元素$g$，在此列表中选择一个表示元组的常量向量$z_g$。令$V$为左$\mathcal A$-线性映射，将其第$i$个基向量发送到$[g_i]-1$。使用向量$z_g$上的[(191)](#grh-eq-fo-normalizer)的系数来定义$\omega$，以便$V(\omega)$在每个系统上计算为该公式中的矩阵。

设$L_{\rm tr}$为元素$A\in\mathcal A$的左理想，其与每个$[g]$的微量积都在$\mathcal J_\nu$中。群代数中迹的循环性和线性给出了左理想性质。使用关系模块

$$
\mathcal N=V^{-1}(L_{\rm tr}+(\ker\eta_0)V(\omega)).
$$

它包含每个向量的$m_\nu$次，从基向量恢复$z_{g_i}$的关系，上循环关系$z_{gg'}-z_g-[g]z_{g'}$，以及列元组之间的恒定线性关系。它还包含每个素数和所有$([g]-1)\omega$处的两个联系关系。最后，每个$\delta_v$坐标上支持的关系包括单个条目$o_v([\delta_v])$。

在$X_j=0$处选定的行上，对关系模$\ell^{m_0}$进行消灭关系的泛函将$z_g$评估为行上循环。在两个驯服的发电机上，平局都为零。$\omega$上的关系在$\gamma_0$处给出零，因为它的评估是在$\gamma_0$处模$\ell^{m_0}$的上循环的值，并且$y_0-1$是一个单位。第[10](#grh-sec-denominators)节将歼灭子的归一化长度限制为

$$
b_0=(10f r_{\rm in}+1)c_\ell+4r_{\rm in}fL_\ell
            \le r_{\rm in}B_\ell<m_0.
$$

评估的关系格在左矩阵单元下闭合，因为行矩阵跨越$O$上的整个矩阵代数。因此，它由矩阵组成，矩阵的各个行位于公共格中。如果该格的史密斯长度为$u_i$，则为$\sum_i\min(u_i,m_0)\le b_0$，缺少枢轴的情况下读作$u_i=\infty$。因此每一个$u_i<m_0$，它们的总和最多是$b_0$。将该格的基础排列为展平方阵的行。矩阵单元将其块行的提升赋予$\mathcal N$，因此矩阵$B_0$

<a id="grh-eq-fo-row-bound"></a>

$$
v(\det\psi_\pi(B_0)(0))\le b_0 .
\tag{192}
$$

左边的行列式是展平分块矩阵的行列式。

对于字符$\xi_e$，将$\eta_e$应用于关系并保留由$S_1$和$S$索引的坐标。剩余常数向量上具有$O/m_\nu$中的值的线性形式，消除所评估的关系，通过$z_g$处的评估给出$O(\xi_e)/m_\nu$中的上循环。他们消失在$\delta_v$处。如果这样的上循环是共界$(\xi_e(g)-1)b'$，那么它在$\omega$处的值为$(\xi_e(a_0)-1)b'$乘以一个单位。要看到这一点，请使用$\gamma_0$对字符来说是微不足道的，然后当该值非零时将[(191)](#grh-eq-fo-normalizer)的最后一项除以$\xi_e(a_0)-1$。其系数可被$\ell^{m_0}$整除。$\omega$的关系表明$\xi_e(a_0)-1$杀死了共界。如果上循环在$S$处消失，则驯服的零点将消除辅助分支。$S_0$上的零给出单射检测。这些断言也适用于通过添加更多行获得的评估关系模块的商。

将字符$e$处的关系投影到$S_1$坐标。他们的歼灭子使$S$上的上循环也为零，因此为零。由于关系式包含$m_\nu O^{S_1}$，所以投影是满射的。每个角色的基础行的同时提升$\nu_i\in\mathcal N$可以通过归纳来选择。对于新字符，将更正行乘以群代数中写入的差异，所有较早的字符的计算结果为零。减去$\nu_i$行，然后在$S$坐标上留下关系$K_e$的格。令$\Phi_e$为常量行上的地图，通过首先丢弃$\delta_v$坐标，然后通过这些行消除$S_1$来定义。

要估计$K_e$的拟合理想值，请输入$\mathfrak q=(X_j^2:j\in J)$并暂时用$K_e'=K_e+(\mathfrak q:X_{\cup_{b<e}J_b})\Lambda^S$替换$K_e$。早期类型的变量在此商中的作用为零。对于关系模块$K\subset\Lambda^S$，令$\operatorname{Fitt}(K)$为$K$中$|S|$行的行列式生成的理想值。如果是$r w\in K$，则相邻行$w$的成本是$r$，即$r\operatorname{Fitt}(K+\Lambda w)\subset \operatorname{Fitt}(K)$。接下来用新行扩展决定因素。另外$\operatorname{Fitt}(K+\mathfrak a\Lambda^S)\subset \operatorname{Fitt}(K)+\mathfrak a$对于任何理想$\mathfrak a$，通过减少每个行列式模$\mathfrak a$。

对于$K_e'$的对偶形式，当$e=0$时，取$L_e$为$\ell$以上惯性群的并集，否则为$\ell$以上分解群中分圆核的并集。有限条件 Tate-twist 循环在该集合上消失。对于$L_e$上的上循环零，$J_e$中早期驯服对和早期弗罗贝尼乌斯对的一致性迫使$j\in J_e$为$C(c(\tau_j)-c(\tau_j'))=0$。当所有驯服值消失并且$J_e$中的弗罗贝尼乌斯对一致后，长度模$C$-扭矩，加上对$L_e$的限制长度，最多为$b_e$。这里$b_e$是局部有限条件缺陷与奇数类群界限之和。偶数和$c+c\circ\mathrm{conj}$满足有序互易关系，并具有指定的驯服和弗罗贝尼乌斯值。当驯服值消失后，这个和在辅助素数处是未分支的。在$c\mapsto c^c-c$的核上，偶共界关系给出$4(\xi_e(a_0)-1)c(g) =4(\xi_e(g)-1)c(a_0)$，为正型。因此，共边界归一化将这个核除以$4(\xi_e(a_0)-1)^2$，从而除以$C$。对于平凡特征，剩余的未分支余环界限是未扭曲的类群界限。这解释了在施加连接后按哪个长度收费。

对对偶形式施加一个条件最多花费其图像长度对该条件的模。每次将其缺失的关系行与关系网格中已存在的新行相连接$\varpi_O$倍。这里$\varpi_O$是$O$的均匀化器。每一步都会花费行列式理想中的因子$\varpi_O$，并将图像的归一化长度至少降低$v_\ell(\varpi_O)$。事实上，双重湮灭适用于$\Phi_e$下当前关系的原像，因为它包含$m_\nu$-倍数。新行与一些剩余的对偶形式非平凡地配对，并且满足强加条件的所有形式都消失在其上。$z_g$处的评估决定了每个对偶形式。迭代给出了所要求的成本。

根据这条规则，第一个力在$L_e$上消失。按顺序遍历$J_e$，与每个素数处的弗罗贝尼乌斯行的差值相邻。在邻接它之前，有序的驯服关系和双重湮没表明，$C$倍的驯服差异已经是一个关系。平局表明该差异是弗罗贝尼乌斯倍差异的$X_j$倍。因此新行的成本是$CX_j$。早期的对同意这种结构，并且不同类型的早期变量在$K'_e$中为零。现在让$K$作为专业化之前的结果关系。对变量取模，所有驯化值在对偶问题中消失。迫使剩余的对偶形式成为$C$-扭转，并按第二个长度界限支付标量因子$c_4$。现在每$C$次标准行就是一个关系。因此，上次扩容前未成年人的特殊理想包含$c_4C^{|S|}$。这个理想的形成通过对变量取模进行归约，因此$K$的次要理想包含一个具有常系数$c_4C^{|S|}$的多项式。将第一个标量条件的成本与有序的弗罗贝尼乌斯行的成本相乘，得到多项式$\Gamma_e$：

<a id="grh-eq-fo-character-bound"></a>

$$
X_{J_e}\Gamma_e\in\operatorname{Fitt}(K'_e),\qquad
 v(\Gamma_e(0))\le b_e+(|J_e|+|S|)v(C).
\tag{193}
$$

写下$X_{J_e}\Gamma_e=d_e+\zeta_e$，其中$d_e\in\operatorname{Fitt}(K_e)$和$\zeta_e\in(\mathfrak q:X_{\cup_{b<e}J_b})$。将$d_e$展开为具有多项式权重的关系矩阵行列式的有限和。订购的产品扩展给出

<a id="grh-eq-fo-squarefree-product"></a>

$$
\prod_e d_e\equiv X_J\prod_e\Gamma_e
                                  \pmod{\mathfrak q}.
\tag{194}
$$

事实上，在伸缩差异的第一个变化因素中，前面的因素提供了$X_{\cup_{b<e}J_b}$。

$\mathcal A$上的展平矩阵的特征系数位于具有多项式系数的积分赫克代数中。使用循环词形式的 Amitsur 行列式\[[33](#grh-bib-reutenauerschutzenberger), Theorem and equation (6)\]。将矩阵展开为字母，每个字母都在一个块中支持，并由一个标量乘以一个组元素给出。一个乘积要么消失，要么被非对角线块支撑（因此其决定因素为$1$），要么被对角线块支撑并具有标量乘以一组元素的特征系数。因此每个词因子都有积分赫克系数。由凯利-汉密尔顿提出，原始展平矩阵的伴随物在具有这些系数的群代数上具有代表。

对于$\mathcal A$中有条目的平方关系矩阵$M$，写为$M\alpha=L+A V(\omega)$，其中$\alpha$是$V$的基值列，$L$是$L_{\rm tr}$中的列，$A$是$\ker\eta_0$中的列。在每个表示中，让$D_M$和$U_M$作为行列式，并在展平$M$后进行佐证。在相同的基础上写出群代数行$\omega$，所以$V(\omega)=\omega\alpha$。乘以辅助因子得出

$$
(D_M-\omega U_M A)V(\omega)=\omega U_M L .
$$

此显示中的所有产品均在表示中读取。右边乘以$V(\omega)$的随子，并取任意群代数元$h'$相乘后的迹。这会产生一个赫克多项式$f_{M,h'}$和$b f_{M,h'}\in\mathcal J_\nu$。如果$A$的所有条目都是$\chi_x(A_i h')=0$，则$f_{M,h'}(x)=D_M(x)\mathop{\mathrm{tr}}\chi_x(h')$。

在切口上选择$k_1\in\mathcal A$和$\psi_x(k_1)=0$，为所有$e$选择$\eta_e(k_1)=1$。$(y_x-1)^{-1}(y_x-[\gamma_x])$切口上方的产品可以做到这一点。将$[a_0]$处的拉格朗日多项式乘以$C$的积分商再乘以适当的差积，得出$q_e\in\mathcal A$，$b=e$为$\eta_b(q_e)=C$，否则为零。对于每个$d_e$中的被加数的选择，构造一个矩阵，其中第一行是对角线$o_v([\delta_v])$，接下来的行是$\nu_i$，最后一行是$K_e$中所选行的$q_e$倍提升之和。在字符$e$上，用恒等块消去$S_1$坐标。其行列式是在$e$次$a_* = C^{|S|}\prod_v o_v(1)$时所选择的行列式。将整个矩阵替换为$B_0+k_1(M-B_0)$，保留所有字符决定因素并在剪切上给出行部分$\psi_x(B_0)$。使用所选被加数中多项式权重的乘积$h'=k_1q_0$。它与$\ker\eta_0$的每个元素的代表乘积在切割上为零。对所得的$f_{M,h'}$求和，得到赫克多项式$f$和$bf\in\mathcal J_\nu$，

$$
f(x)\equiv\det\psi_x(B_0)\, C a_*^t X_J\prod_e\Gamma_e
                     \pmod{\mathfrak q}\quad(x\in\mathcal X).
$$

这就证明了真因数消失，由[(192)](#grh-eq-fo-row-bound)和[(193)](#grh-eq-fo-character-bound)，给出

<a id="grh-eq-fo-raw-coefficient"></a>

$$
v_\ell(d_\pi)\le b_0+\sum_e b_e
       +t\biggl(\sum_v v(o_v(1))+2|S|v(C)\biggr)
       +( |J|+1 )v(C).
\tag{195}
$$

这里的所有标量边界都具有相同的归一化估值。

在应用中，行项贡献了其严格的塞尔默长度$(10f r_{\rm row}+1)c_\ell$和局部缺陷，其中$r_{\rm row}$是其等级。字符项最多贡献$t v_\ell(X_{\rm odd})$及其局部缺陷。缺陷总数最多为$4r_{\rm row}fL_\ell$个。扭曲素数处的两个副本共有$v(o_v(1))\le2c_\ell$。两个原始标记素数及其两个副本最多有$4f$个位置，因此它们的贡献最多为$8f c_\ell$个。使用$|S|\le|S_0|+2|J|$和$(|J|+|S_0|)v(C)$的界限，给出

$$
\begin{aligned}
 v_\ell(c^3d_\pi)\le{}&
  \bigl(4+t_{\max}(2+10f+6h_2^{22})+h_2^{22}+h_2\bigr)c_\ell\\
 &+t_{\max}v_\ell(X_{\rm odd})+4r_{\rm row}fL_\ell .
\end{aligned}
$$

这里$r_{\rm row}=r_{\rm in}$、$t\le t_{\max}$、$1\le r_{\rm in}\le r$。由于$t_{\max},f\le h_2$和$h_2\ge2$，括号和$t_{\max}$至多是$h_2^{27}$。因此

$$
v_\ell(c^3d_\pi)\le r_{\rm in}B_\ell .
$$

特别是，系数估计也使用源等级进行等级一切割。

<a id="grh-subsec-fo-exact-return"></a>

### E.4 原格上的精确算子

令$b\in\mathcal H$为归一化项，$P_{\mathrm{supp}}\in\mathcal O[X]$为$P_{\mathrm{supp}}(0)\ne0$的支持多项式。为剪切写入$\mathcal X$，为所选系统写入$\pi\in\mathcal X$。我们使用具有这些属性的多项式$f\in\mathcal H[X_j:j\in J]$

<a id="grh-eq-fo-coefficient-requirements"></a>

$$
\begin{aligned}
 bf&\in\mathcal J_\nu=(m_\nu\mathop{\mathrm{tr}}U(g),\ R_j(g)-X_jS_j(g): j,g),\\
 b|_{\mathcal X}&=0,\qquad (f_I)|_{\mathcal X}=0\quad(I\subsetneq J),\\
 f_J(\pi)&=d_\pi,\qquad f_I=\left[\prod_{i\in I}X_i\right]f .
\end{aligned}
\tag{196}
$$

迹关系适用于$bf$。$f$的全无平方系数是在原始级别上使用的系数。

对于每个系统，其中某个积分赫克元素消失但在$\pi$处是一个单位，请选择一个这样的元素。设$A$为他们的乘积，并把

$$
k=|J|+1,\qquad T=A P_{\mathrm{supp}}(b),\qquad P=c^2 T,\qquad s=A^k f_J .
$$

在$T\ne0$的原始级系统上，用于获得[(184)](#grh-eq-fo-root-string)的系数同余成立。特征系数与其在该系统中的值的差异是一个积分赫克元素，该元素在那里消失。根据$A$的定义性质，其在$\pi$处的范数小于1，并且$A(\pi)$是一个单位。在以模数$m_\nu$选择辅助素数之前，归一化器、支持多项式和索引数量$J$是固定的。因此，我们可以将$\mathcal O$中的$m_\nu$除以$\kappa(c^2P_{\mathrm{supp}}(0))^k$。写$w_0=m_\nu/(\kappa(c^2P_{\mathrm{supp}}(0))^k)\in\mathcal O$。

<a id="grh-prop-fo-lattice-return"></a>

**命题 E.2**. 设$l,y$为原始级形式。假设$\mathcal X$支持$y$，并且$l,y$在$P_{\mathrm{supp}}(b)\ne0$所在的系统上具有相同的组件。存在一个积分自同态$V'\in\mathcal R$，其中

<a id="grh-eq-fo-exact-identity"></a>

$$
V'l = c\,s y .
\tag{197}
$$

因此，如果$d l$对于某个正整数$d$是积分，那么$d c\,s y$是原始水平上的积分。又$v_\ell(s(\pi))=v_\ell(d_\pi)$。

*证明。* 在模块$\mathcal R l/m_\nu\mathcal R l$中放入$z=[\Psi_\Delta l]$，因此$N_Jz=[cl]$由[(183)](#grh-eq-fo-higman)乘以$l$的不变性。对于任何能被$T$整除的$D\in\mathcal H$，有$Dl=Dy$。因此

<a id="grh-eq-fo-cyclic-test"></a>

$$
D N_Jz=0\quad\Longleftrightarrow\quad
 c D y=m_\nu V l\text{ 对某个 }V\in\mathcal R .
\tag{198}
$$

这是循环模中的等式，右侧是特征零的形式等式。

对于$I\subseteq J$令$\Theta_I=\prod_{j\notin I}F_j\prod_{j\in I}N_j$，并将零运算符分配给非平方自由单项式。对于我们声称的模块中的所有$u$

<a id="grh-eq-fo-kernel-induction"></a>

$$
N_JT u=0,\qquad a+|I|>|J|\quad\Longrightarrow\quad
 P^a\Theta_I u=0 .
\tag{199}
$$

案例$a=0$没有这样的无方$I$。对于归纳法，让$W=cP^{a-1}\Theta_I$。如果$j\in I$，则在$j$处右乘一个留数运算符，使$W$固定。如果是$j\notin I$，这样乘法下的差就是$u'\in\Delta_j$乘以$P^{a-1}\Theta_{I\cup\{j\}}Z_{j,u'}$乘以[(186)](#grh-eq-fo-local-tie)。归纳起来其作用为零，如$N_JT Z_{j,u'}=0$。因此$W$在右乘$\Delta$下不变。将左侧的[(183)](#grh-eq-fo-higman)乘以$W$，在模块上得到$cW=W\Psi_\Delta N_J$。将这个等式代入$Tu$得到[(199)](#grh-eq-fo-kernel-induction)。

替换$\mathcal L(f)=\sum_I\Theta_I f_I$是可加的。迹线生成器与任何单项式的乘法都会被模块上的$\kappa\mathcal L$消除。根据模块的定义，可被$m_\nu$整除的迹线生成器消失。对于平局生成器，其素数处的零度替换被[(186)](#grh-eq-fo-local-tie)抵消。在一级使用$N_j R_j(g)=0$，在二级使用零替换。较高学位自始至终都是零替代。由于赫克个系数与每个$\Theta_I$可交换，这证明了$\kappa\mathcal L(bf)=0$。展开$P^k$为

$$
P^k=(c^2P_{\mathrm{supp}}(0))^k A^k+b B\qquad (B\in\mathcal H).
$$

这里$w_0\kappa(c^2P_{\mathrm{supp}}(0))^k=m_\nu$消灭了模块，所以$w_0\kappa P^k\mathcal L(f)=0$。

将这个等式应用到$z$中。如果$I\subsetneq J$，则$f_I y=0$和[(198)](#grh-eq-fo-cyclic-test)加上$D=T f_I$得出$N_J T f_I z=0$。方程[(199)](#grh-eq-fo-kernel-induction)取消了这个术语。自$\Theta_J=N_J$以来，唯一剩下的方程是$w_0\kappa P^k f_J N_J z=0$。它的赫克因子可以被$T$整除。再次使用[(198)](#grh-eq-fo-cyclic-test)即可得到$m_\nu V'l=cw_0\kappa P^k f_J y$。因为$by=0$，右边就是$m_\nu c A^k f_J y$。取消$m_\nu$证明[(197)](#grh-eq-fo-exact-identity)。左侧与右侧相等，仍然是原始级别的形式，完整性是同一形式上的类值条件。最后$A(\pi)$是一个单位，$f_J(\pi)=d_\pi$则证明了估值断言。 ◻

<a id="grh-page-galois-rows"></a>

<a id="grh-app-galois-rows"></a>

## F 行系统和列系统的伽罗瓦表示

使用几何弗罗贝尼乌斯和 Artin 贴图将均匀器发送到几何弗罗贝尼乌斯。范数一组的字符写$\operatorname{bc}(\nu)(x)=\nu(x/\bar x)$，伊代尔范数写$|\cdot|_E$。我们保留第[9.1](#grh-sec-fit-galois)节的$\iota$。具有有限部分$\lambda_f$和无限指数$m_\sigma$的代数赫克字符在由$\iota(\lambda_f(x))\prod_\sigma (\iota\circ\sigma)(x_\ell)^{m_\sigma}$给出的有限伊代尔$x$的Artin图像上具有化身，每个嵌入应用于它产生的局部分量。局部单位的代数因子是标记的 Lubin--Tate 字符的乘积。它给出递减过滤跳跃$-m_\sigma$，而平滑因子给出惯性类型。特别是，未分支的有限部分在$\ell$处给出晶体字符。\[[31](#grh-bib-ozekilubintate), Proposition 2.2\]

<a id="grh-heading-178"></a>

### F.1 在定号成员处附接表示

令$f\ne0$是此处使用的等级$N$的确定酉群上的形式，在其指定的有限级别上。它的权重在每个位置$v\in\Phi$由最高权重$\lambda_1(v)\ge\cdots\ge\lambda_N(v)$组成，包括行列式指数。因此，有了差值$\kappa_i(v)$和行列式指数$e(v)$，就有了$\lambda_j=e+\sum_{j\le i<N}\kappa_i$。在选定的嵌入及其共轭处，所需的跳跃分别为：

<a id="grh-eq-galois-unshifted-jumps"></a>

$$
\{\!\{j-1-\lambda_j(v): 1\le j\le N\}\!\},\qquad
 \{\!\{N-j+\lambda_j(v):1\le j\le N\}\!\}.
\tag{200}
$$

所选嵌入处的无穷小参数为$\lambda_j+(N+1)/2-j$，共轭嵌入处的无穷小参数为它们的负值。从$(N-1)/2$中减去这些参数得到[(200)](#grh-eq-galois-unshifted-jumps)。

定群的离散自同构谱分解了给定权重和层的形式的有限维空间。投影到出现的不可约被加数保留了水平、有限特征和赫克个特征值。 Labesse 的基数变化推论适用于该被加数。该域具有全实度$[E^+:\mathbf Q]\ge2$，无穷远紧性提供了伪系数迹上的离散级数和符号条件。推论给出了由离散共轭自对偶因子组成的传递。它给出了分裂位处的局部碱基变化，其中该组用$\mathrm{GL}_N(E_w)$标识，以及在未分支的球形位置处。它比较无穷远的无穷小字符\[[21](#grh-bib-labessecm), Corollary 5.3\]。

通过残差谱分类，每个因素都由等级$a$的单一尖头表示$\pi$和长度$d$来描述。对于$0\le j<d$来说，它的尖支撑是$\pi$的中心扭曲线，其范数的幂$(d-1)/2-j$。这就是残差谱分类\[[27](#grh-bib-moeglinwaldspurger), §§I.10--I.11 and II.3\]。在有限位处，$\pi$的局部成分是通用的。在单一分类中，长度大于 1 的 Speh 因子具有链接段，并且不会出现在通用表示中。其余的单一部分被调和或与$(-1/2,1/2)$\[[38](#grh-bib-tadicunitary), Theorem D\]\[[43](#grh-bib-zelevinskysegments), Theorem 9.7\]中的指数成互补对。连续扭转琴弦后的间隔按降序排列。因此，局部商的参数是移位项的总和。离散酉因子的归一化抛物线乘积加上它们的朗兰兹数据\[[38](#grh-bib-tadicunitary), Corollary A.7(i)\]。中心尖牙支撑的独特性给出了$\pi^c\simeq\pi^\vee$。在无穷大处，转移的无穷小多重集是具有这些相同移位的字符串的并集。

对于字符串项，输入$u=(d-1)/2-j-(N-1)/2$。它对秩$N$传递的归一化局部朗兰兹参数的贡献是$\operatorname{rec}(\pi_w)|\cdot|_w^u$，在几何约定中具有局部互易性。其在移位之前的无穷项是不同的，并且在该移位积分之后，因为整个无穷小多重集给出[(200)](#grh-eq-galois-unshifted-jumps)。放$b=u+(a-1)/2$。如果$b$是完整的，则将尖头附件应用到$\pi$上，并通过$|\cdot|_E^b$的化身扭转它。如果$b$是半积分且非整数，则将其应用到$\pi\otimes(\upsilon\circ\det)$并按$\upsilon^{-1}|\cdot|_E^b$的化身扭曲结果。完整性标准是$\pi$的无穷大指数在$a$阶代数性的每个嵌入处位于$(a-1)/2+\mathbf Z$中。事实上，$z+u\in\mathbf Z$给出了$z-(a-1)/2\in\mathbf Z-b$。对于第二种情况，$\upsilon$的指数是$1/2,-1/2$，因此校正的尖角表示和补偿特征都是代数的，后者的指数是$b-1/2,b+1/2$。[5](#grh-sec-hermitian-spaces)节的性质$\upsilon$在有限单位上是共轭自对偶且无枝的，包括上面的$\ell$。两种尖角表示都是正则和共轭自对偶，因此与$F$上的字符$\delta_{E/F}^a$极化。它在常态下的回调是微不足道的，并且在每个实际位置上的$-1$处的值是$(-1)^a$，即等级$a$所需的奇偶性。对于$a=1$直接使用对应的代数头像。

对于每个尖端项，附件是 de Rham，带有从其无穷小字符读取的标记跳跃，并且其 Weil--Deligne 参数远离$\ell$，在弗罗贝尼乌斯半简化之后，等于归一化局部对应。上面$\ell$，如果局部自同构表示是球形的，则为晶体。补偿项的直和的标记跳跃是[(200)](#grh-eq-galois-unshifted-jumps)。事实上，补偿会在给定的嵌入处添加字符的跳跃。对于$\pi$的无限条目$z$，在$b$的两个奇偶校验中，结果跳转是$-z-u$。在$\ell$以上的地方，一般比较给出了底层的弗罗贝尼乌斯-半简化的 Weil 表示，并通过局部自同构参数的单性划分来限制单性划分。如果后者具有零单性，则前者也具有零单性，因为零运算符的划分由 1 组成，并且对于支配性来说是最小的。球形位置处的潜在未分支参数使得那里的每个尖项都未分支。在这种情况下，球形结晶度断言适用于每一项。在零单性的分支情况下，在消除其有限惯性类型后，表示变为晶体。德拉姆定理和比较定理适用于任意系数素数，并包括上述有理素数的完成$E$。\[[5](#grh-bib-blggtpotential), Theorem 2.1.1\]\[[4](#grh-bib-blggtlocalglobal), Theorem 1.1 and §3\]

在分裂球面$w\nmid\ell$处，局部分量的 Satake 根乘以$q_w^{(N-1)/2}$，就是格计数归一化中的单调赫克多项式$P_{w,f}$的根。事实上，次数系数$N-j$是$\mathop{\mathrm{diag}}(\varpi_w1_j,1_{N-j})$双陪集特征值的$(-1)^j q_w^{\binom j2}$倍。该陪集的归一化佐竹变换是$q_w^{j(N-j)/2}$次基本对称函数$j$次，给出了所断言的因子。直和$V_f$因此满足

<a id="grh-eq-galois-actually-spherical"></a>

$$
\det(X-V_f(\phi_w))=\iota(P_{w,f})(X)
\tag{201}
$$

在每一个这样的地方和每一个延长线。这里和下面的多项式上的标量嵌入是按系数应用的。

任意规定有限集外素范数的分裂Frobenii满足$G_E$的每个非空开子集。要看到这一点，请选择包含$E$的$\mathbf Q$的有限伽罗瓦扩展以及测试开路条件的有限商。对$G_E$图像中的元素使用$\mathbf Q$上的切博塔列夫（Chebotarev），并使用延长将该元素作为几何弗罗贝尼乌斯。它对$E$的限制是恒等式，所以有理素数在伽罗瓦域$E$完全分裂。由此产生的$E$素数具有素数范数。因此，由具有相同质范数分裂赫克系统的不同被加数构造的半简单表示具有相同的特征并且是同构的。这也为存在于多个级别的系统提供了单一表示。特别是[(201)](#grh-eq-galois-actually-spherical)在分裂位处成立，其中任何实现向量都是球形的。在基数变化下，$w,\bar w$处的分量是对立的，因此它们的归一化根由$\alpha\mapsto q_w^{N-1}/\alpha$配对。密度给出

<a id="grh-eq-galois-column-duality"></a>

$$
V_f^c\simeq V_f^\vee\otimes\epsilon^{1-N}.
\tag{202}
$$

图像代数上的迹配对是非简并的。在传递到代数闭系数域之后，该代数是矩阵代数以其独特的简单成分以其正积分重数作用的乘积。迹配对是每个因子乘以其重数的普通矩阵迹配对。

<a id="grh-heading-179"></a>

### F.2 标记型与扭曲型

将$w$拆分为剩余域$k_w$。将$\mathrm{GL}_N(\mathcal O_w)$的约简核写成$K(1)$。具有非零常数系数的无平方模数标签$c$是不同不可约因子的产物。不可约因子$d$指定与$\mathbf F_{q_w^d}^{\times}$相应正则特征相关的$\mathrm{GL}_d(k_w)$的格林尖头表示。这个性格是由剩余域的根源和忠实的性格所指定的。产品标签的有限表示是这些尖点表示的抛物线乘积。我们还允许大小为$t_l$的块携带$\chi_l\circ\det$，其中$\chi_l$是不同的，并且它们的一级标签与$c$的根不相交。

深度零对应关系决定了这些局部表示的惯性。对于$d$度的每个格林尖尖，对应的$\mathrm{GL}_d(E_w)$度的零深度超尖尖具有由相同有限特征指定的$d$度无分支延伸的特征导出的参数。矫正扭转是无分支的，因此其惯量由$d$弗罗贝尼乌斯共轭组成，并且具有零单性。使用这些惯性轨道，并为每个$\chi_l$、$t_l$个其惯性特征的副本。将每个单一性分区视为单个分区。该惯性参数的 Schneider--Zink 紧凑类型是刚刚描述的有限表示的$\mathrm{GL}_N(k_w)$的膨胀。在深度零结构中，简单的特征是微不足道的，因此紧凑类型的结构是不同尖头支撑上的有限抛物线积。为了支持多样性，它给出了尖牙本身。对于$k_w^\times$字符的$t_l$个副本，划分为个会选择被$\chi_l\circ\det$扭曲的$\mathrm{GL}_{t_l}(k_w)$的平凡表示。平凡的表示出现在 Borel 归纳法中，并且在涉及由弗罗贝尼乌斯互易性决定的非平凡有限 Steinberg 因子的抛物线归纳法中没有这种类型的不变量。不同尖顶支撑上的抛物线积是不可约的。紧凑类型蕴涵将任何包含表示的局部参数的分区限制为该类型的局部参数的分区，具有相同的惯性支持。由于每个选定的分区都是最小的，因此界限是相等的。得到的局部参数是温和的并且具有零单一性。特征零紧凑型定理的这种使用与全局系数素数无关。对于常规的零深度字符，整流器是无分支的，因此对惯性具有微不足道的限制\[[1](#grh-bib-adrianroerectifiers), Proposition 3.4 and Theorem 9.5\]\[[35](#grh-bib-shottontypes), Theorem 3.7<span class="upright">(1)</span>, §§6.3, 6.9 and Corollary 6.21\]。

设 $D_w$ 为无平方块的阶乘，当该块为空时为 $D_w=1$。$c$ 的所有非零根都属于 $\mathbf F_{q_w^{D_w}}$，因为每个不可约因子都有除 $D_w$ 的度数。在此字段上使用定义绿色标签的代数闭包上相同忠实字符 $T_w$ 的限制。选择 $u^{q_w^{D_w}-1} =\varpi_w$ 而不是度数 $D_w$ 无分支扩展。对于惯量 $s$，令 $d_s$ 为 $T_w(\overline{s(u)/u})$ 相对于 $\exp(2\pi i/(q_w^{D_w}-1))$ 的指数。对于度数 $d\mid D_w$ 的子字段，将 $u$ 提高到 $(q_w^{D_w}-1)/(q_w^d-1)$。该根的驯服互易符号是 $\overline{s(u)/u}$ 的 $\mathbf F_{q_w^d}$ 的范数，其中 $T_w$ 取值 $\exp(2\pi i d_s/(q_w^d-1))$。带有 $T_w(x)=\exp(2\pi i a/(q_w^d-1))$ 的根 $x$ 在该字段上标记字符 $T_w^a$。它在符号上的值为 $T_w(x)^{d_s}$。因此，度数 $d$ 因子对 $\iota(T_w(x)^{d_s})$ 做出贡献，因为 $x$ 贯穿其根源。行列式块贡献相同公式的 $t_l$ 副本，其一阶根对应于 $\chi_l$。在 $\ell$ 之外，零单性比较通过实际有限惯性算子的多项式来识别这一点。在 $\ell$ 之上，它识别了每个标记嵌入的潜在结晶周期的惯性算子多项式。事实上，弗罗贝尼乌斯半简化使惯性作用保持不变，一旦单一性消失，有限扩展上的半稳定比较就是晶体比较。改变延长使分解群和对周期的作用共轭。分圆特征在 $\ell$ 上方的位置是结晶的，而在远离 $\ell$ 的地方则没有分支。因此，方程 [(202)](#grh-eq-galois-column-duality) 与 $\bar w$ 处的共轭逆元具有相同的惯性多项式。

这里消耗的有限类型来自给定的关卡操作。在一个标记的地方，parahoric 保留了第一个块，并且它的有限单能根固定了形式。在第一个块上，其对标签的作用乘以规定行列式字符$\omega_w^j$的倒数。对具有行列式特征的绿色尖瓣进行张紧，会将其根轨道乘以标记该特征的$k_w^\times$元素。互补块的作用微不足道。将有限弗罗贝尼乌斯倒易应用到这个似幻动作，给出了上面的乘积类型，即度数$n_i$的缩放标签和大小$t_i$的平凡行列式块。在等级$r$的确定源处，有限标签是未缩放的。一级常数源有标签$X-1$。良好标签条件在等级$r$中的每个标记有理素数之上给出一个原始标签；排除一级禁止因素意味着缩放标签没有根$1$。因此，缩放根和互补平凡块具有不相交的支撑，如紧凑类型计算所需。在扭曲位置，两个行列式块带有平凡特征和逆扭曲特征。驯服的互易性给出了惯性的特征值$1$和$\psi(s)$。这些地方是关闭的$\ell$，并且扭曲字符在那里是不平凡的。因此$(X-1)(X-\psi(s))$杀死了矩阵。共轭位置之后是逆共轭。

<a id="grh-heading-180"></a>

### F.3 截断系统及其归一化

固定索引$j$和$\mathcal W_j$上的良好联合特征系统。它发生在具有相同有限标签和权重参数的确定成员$\mathcal W_m$处。事实上[6](#grh-sec-spanning)节的迹线比较也适用于$\mathcal W_j$和$\mathcal W_m$。带有尖头标签的两个标记因子在每个好元组中仍然可用。远离水平的测试在已识别的有限群上是相同的。阿基米德个检验具有相同的无穷小参数、指定间隙以及乘积为 1 的恒定特征迹因子。对于两个空间上系统的有限并集，单个系统由公共分裂赫克算子中的多项式切除。对于每个其他系统，选择一个不同的算子，并取线性因子的乘积，该线性因子在单个系统中为 1，在相应的其他系统中为零。该乘积在每个好标签被加数上的踪迹就是它的重数。迹线比较证实了$\mathcal W_m$处同一标签的出现。我们在那里应用明确的附件。排名一出现是具有平凡表示的常量系统，并且在归一化之前跳零。

对于论证的其余部分，请为其中一个切口写上$n=n_i$、$t'=t_i$和$N=n+t'$。将$\mu_0=\mu_j^0$放在$r$和$\mu_0=\nu$中进行一级测试。整数$n$和$t'$是奇数，$1\le n\le r$和$t'\le 5r$。设$a=\upsilon_1^{r_-}$和$b=(\mu_0\xi)\upsilon_1^{N/2}$为局部Weil动作中的两个角色。定义代数字符

<a id="grh-eq-galois-row-avatar"></a>

$$
\alpha=\operatorname{bc}(a^{-1})\upsilon^n|\cdot|_E^{n/2},
 \qquad
 \beta=\operatorname{bc}(\mu_0^{-1})|\cdot|_E^{(n-t')/2}.
\tag{203}
$$

我们用下标$\ell$来表示头像。$\upsilon^n$的角度指数和$|\cdot|_E^{n/2}$的角度指数在两个嵌入处组合成积分指数。应用$\operatorname{bc}$的字符具有整体权重。特别是$\alpha_\ell$与$\ell$之上的$\ell$和晶体是无分支的。在标记位置的局部单位上，$\beta$是所选一侧的逆行列式字符$\omega_w^{-j}$，而另一侧是其共轭逆行列式。其剩余的有限组件是无分支的。放置$R_i=\beta_\ell V_i$，其中$V_i$是刚刚构建的确定源的表示，并在每个接收系统上放置$U_x=\alpha_\ell V_x$。这些定义对所有的曲折都使用相同的$R_i$。根据[9](#grh-sec-fit-twists)节$a_w$的公式，在几何弗罗贝尼乌斯上距$\ell$、$\alpha_\ell(\phi_w)=\iota(a_w)^{-1}$。对[(201)](#grh-eq-galois-actually-spherical)中的一元多项式重新缩放，并将$\iota$应用于其系数，得到

<a id="grh-eq-galois-normalized-spherical"></a>

$$
\det(X-U_x(\phi_w))=\iota\bigl(a_w^{-N}P_{w,x}(a_wX)\bigr)
                    =\iota(Q_{w,x}).
\tag{204}
$$

由于$\alpha\alpha^c=|\cdot|_E^n$和$\beta\beta^c=|\cdot|_E^{n-t'}$，[(202)](#grh-eq-galois-column-duality)给出了两种归一化的指数为$1-t'$的迹定律。特别是，标记惯性算子的逆共轭条件对于两种归一化表示仍然有效。

对于分裂位处升降机上的赫克动作，写下$q=q_w$和$b_w=q^{N/2}\operatorname{bc}(b)(\varpi_w) \upsilon(\varpi_w)^{-N}$，其中$w,\bar w$远离标记和扭曲水平。在混合模型中，$w$处的局部核是积分同态的指标$\mathcal O_w^n\to\mathcal O_w^N$。在矩阵变量$Z$上，$(g,h)$的分裂韦伊作用替代$h^{-1}Zg$。标量是

$$
\frac{(\operatorname{bc}(a)\upsilon^{-n})(\det h)}
      {(\operatorname{bc}(b)\upsilon^{-N})(\det g)}
       |\det g|_w^{N/2}|\det h|_w^{-n/2},
$$

其中范数因子是替换中雅可比行列式的平方根。索引$q^i$的基本双陪集由余维-$i$残基子空间索引。在接收端，每个被加数是$Z$的图像缩小到指定子空间的指示符的$a_w^i$倍。源侧的逆操作为$Z$的转置提供了$b_w^i$倍相同的指示符。对于残基等级$h$，这两个计数是维度$N-h$和$n-h$中余维度$i$子空间的数量。有限二项式恒等式是

$$
\sum_i \genfrac{[}{]}{0pt}{}{d}{i}_q q^{\binom i2}(-Z)^i
       =\prod_{u=0}^{d-1}(1-q^uZ).
$$

接下来是对$d$的归纳，将包含固定线的子空间与沿该线单射投影的子空间分开。$T$处的接收方总和是$q^{t'}a_wT/b_w$处的源总和乘以$\prod_{i<t'}(1-q^ia_wT)$，通过最后$n-h$个因子的抵消。该等式适用于每个残差矩阵，因此也适用于内核。通过不变配对移动源和可得到$w$处的源赫克算子；内核中的逆翻译成为源形式上的直接翻译。这也适用于一级类和，其中源特征值是平凡的。因此，发生提升的倒数接收多项式为

$$
H_{w,x}(T)=\prod_{i<t'}(1-q^ia_wT)\,
            H_{w,i}\bigl(q^{t'}a_w T/b_w\bigr),
$$

其中$H_{w,i}$是实际发生系统的倒数源多项式。由于有限 Weil 核将第一个块中的平移与其扭曲的超幻动作交织在一起，因此有限标签投影仪与此提升进行通勤。

恒等式$\operatorname{bc}(\upsilon_1)=\upsilon^2$源自$\upsilon(\bar x)=\upsilon(x)^{-1}$。由于$N$是偶数，因此给出$b_w=q^{N/2}\operatorname{bc}(\mu_0\xi)(\varpi_w)$。因此$q^{t'}/b_w$是均匀器处$\beta\operatorname{bc}(\xi^{-1})$的值。倒数恒等式中的系数$T$除以$-a_w$并通过$\iota$求值，就是分裂几何Frobenii处的迹恒等式[(41)](#grh-eq-fit-row-string)。密度和连续性为每个$\gamma\in G_E$提供了它。布劳尔-内斯比特 (Brauer--Nesbitt) 确定了半简单归一化提升

$$
\psi R_i\ \oplus\ \bigoplus_{0\le b<t'}\epsilon^{-b}.
$$

特别是在$\gamma$处，其特征多项式是$\psi(\gamma)R_i(\gamma)$处的特征多项式与分圆弦多项式的乘积。该论证使用实际提升的跟踪标识，包括每当同一级别的不同形式实现其系统时。

源在扭曲之前跳转到$\sigma$，在等级$r$中为$(n-1)/2-s_\sigma\varsigma_i(v)$，因为确定源的 Harish--Chandra 条目恰好是第[5](#grh-sec-hermitian-spaces)节的$\varsigma_i(v)$。这里$v$是$\sigma$的实位。$\beta$中的加权逆字符加上$-(n-t')/2-s_\sigma w_j(v)$。因此，归一化跳跃是

<a id="grh-eq-galois-row-jumps"></a>

$$
\frac{t'-1}{2}-s_\sigma(\varsigma_i(v)+w_j(v)),\qquad 0\le i<r.
\tag{205}
$$

对于前$k-1$个条目，数量$s_\sigma u+w_j(v)$为$s_\sigma(t'-1)/2-\varsigma_i(v)$，绝对值最多为$5r$。这些条目的大小为$|u|>2h_2^2$和$w_j(v)$。剩余的$m=r-k+1$个条目使用$\varsigma_i(v)+w_j(v)=h_2(1+2(j-i-2+k))$，即$h_2$的奇数倍。其绝对值在$h_2$和$(2m+1)h_2$之间。添加移位$(t'-1)/2$就剩下$h_2/2\le |u|\le h_2^2$。较低的计数最多为$m$和$mk\le rm$。在共轭嵌入中，跳转对到$t'-1$，因此每对中最多有一个为负。

对于一级切割，归一化跳跃为$u=z-1-s_\sigma c(v)$。限制$m<z\le r$和$w_j(v)+r-5r\le c(v)\le w_j(v)$给出

$$
-(z-1)\le s_\sigma u+w_j(v)\le 4r+z-1<5r.
$$

$w_j(v)$的大小再次给出$|u|>2h_2^2$，两次共轭跳跃的总和是$2z-2$。因此，跳跃多重集在相同的范围内。在每个接收器重量下，归一化跳跃仅取决于重量和$\alpha$。通过显示的直接和以及$\psi$具有有限阶的事实，发生的提升具有行跳跃和$0,\ldots,t'-1$。即使在改变辅助水平之后，该重量的竞争系统也具有相同的跳跃多重组。这里的每条语句都适用于所有诱导嵌入。如果$e$在$\overline{\mathbf Q}_\ell$中识别出一个延伸，则在$\sigma=\iota^{-1}\circ g^{-1}\circ e|_E$处读取标记嵌入$g^{-1}\circ e|_E$的跳转。替换$e$可以使局部动作共轭并重新标记嵌入。周期不变量及其滤波部分都与系数域的有限扩展进行交换。

对于一个元组$c_0$，在接收者权重处取其在光滑定空间中的有限幂等图像。远离有限多个辅助位置的水平面保持固定。在后面的地方施加主要同余条件，然后施加指示的有限字符空间。他们的群体在不同的地方行动，因此相同的幂等行为在每一级上。$d$次的不可约有限表示$\tau$的中心幂等是$(d/|G|)\sum_{g\in G}\operatorname{tr}(\tau(g^{-1}))g$。其系数乘以$|G|$后积分。标记组的乘积的阶可除$M_g$，行列式乘数是单位根。这给出了原始类格和每个辅助切割处的整算子$M_g\mathcal P_{c_0}$。

本地类型计算适用于这些空间上出现的每个系统。在远离$g$的系数位置处，矢量是球形的，因为扭曲和辅助位置避开了$\ell$。在非分裂处，$E/F$中完成的扩展是无分支的。在估价环的有限 etale 扩展之后，自对偶格的积分酉群变成$\mathrm{GL}_N$。因此，它是一个具有超特殊点组的还原模型。拉贝斯对未分支球面赫克代数的局部比较给出了该处的球面底变化。这些条件与$E/F$相关，因此它们在每个非分裂系数位置都成立，包括当$F_v/\mathbf Q_\ell$被分支时。\[[21](#grh-bib-labessecm), Theorem 4.2, §4.10 and Corollary 5.3\]因此，在$\ell$和$g$之上的所有位置，归一化的行和列都是晶体。远离$\ell$和指示的水平，相同的计算给出了无分支的表示。如果$\ell\mid g$，$\ell$上的标记位置在$E$中完全分裂，并且标记类型处的精确零单性计算以其温和的多项式给出了潜在的结晶度。然后另一个标记的素数就关闭了$\ell$。当$\ell\nmid g$时，两个标记的素数都处于有限惯性情况。这些论点包括$\ell=2$和划分$E$导子的素数，因为球形比较和一级构造没有无分支基场限制。乘以规范化字符不会改变任何这些断言。在选定的标记位置，它将行标签缩放$\omega_w^{-j}$，并使接收者标签等于缩放后的标签，并邻接$t'$根$1$，如上所述。

<a id="grh-heading-181"></a>

### F.4 两个辅助局部算子

设$w\nmid\ell$为附加分割处。在行情况下，将块大小 $(1,N-1)$ 的抛物线写为 $P$，将 $\mathrm{GL}_N(\mathcal O_w)$ 中 $P(k_w)$ 的逆像写为 $J$。类型是第一个条目的剩余字符 $\chi$，在其他块上微不足道。[9.1](#grh-sec-fit-galois) 节中 $\zeta$ 的条件使得 $\chi$ 变得不平凡。与有限型计算一样，局部参数具有零单性和精确的一条分支线。该行上的 Weil 字符是一个温和的分支字符，根据几何倒易写成 $\chi_0$。其余参数是无分支的。当使用公共秩 $N$ 范数扭曲之前的局部对应时，存在具有该未分支参数的 $\mathrm{GL}_{N-1}(E_w)$ 的独特球形表示 $\pi'$。原始局部表示是 $\chi_0\boxtimes\pi'$ 从 $P$ 的归一化归纳。事实上，分叉线和未分叉尖牙支撑位于不同的尖牙线上，因此它们的线段无法连接。分段分类给出了与该局部参数 \[[43](#grh-bib-zelevinskysegments), §§4, 6 and 9\] 的不可约抛物线积。

在此归纳中取$K(1)$-不变量，通过岩泽分解和有限平均，从$P(k_w)$得出$\chi\boxtimes (\pi')^{K_{N-1}(1)}$的归纳。$\chi$的有限抛物线乘积和$\mathrm{GL}_{N-1}(k_w)$的平凡表示是不可约的。$(\pi')^{K_{N-1}(1)}$的有限被加数都具有无枝尖角支持，正如将球面$\pi'$放入无枝主同余层数并取$K_{N-1}(1)$-不变量所看到的那样。因此，有限字符环中不同尖角支撑的分解可以用$\dim (\pi')^{\mathrm{GL}_{N-1}(\mathcal O_w)}=1$来识别线型的多重性。归纳模型中的生成器是$P(E_w)J$上支持的函数，其在$1$处的值是非零球面向量。$P(E_w)\cap J$的变换律与$J$的规定性质一致，因此指定了一个函数。

$\pi'$在归一化未分支主同余层数中的嵌入是通过对其同余的标准商表示进行对偶化而获得的。为嵌入表示中的诱导字符写下$\chi_1,\ldots,\chi_{N-1}$。阶段归纳现在将局部表示嵌入具有字符$\chi_0,\chi_1,\ldots,\chi_{N-1}$的归一化主序列中。令$L_0$为$1$的评估，令$L$为$L_0$，对亲单能的岩堀$I_1$进行平均。在平行线上，平均值充当恒等式。它在第二个因子中的球向量给出了那里最大紧群上的非零函数常数，其在$1$处的值是非零的。对于主对角线$h'=\mathop{\mathrm{diag}}(t_0,\ldots,t_{N-1})$，将$I_1$的元素写为上三角因子和下幺幂因子。上面的因素具有微不足道的诱导特征。将较低的因子移动到$h'$，使其保持在$I_1$，因为$|t_i|\le |t_j|$是$i\le j$。因此，在每个$I_1$固定向量上，$L$在$h'$下变换为$\delta_B^{1/2}(h')\prod_i\chi_i(t_i)$，并具有$\delta_B$Borel 模量。这就是指数关系，指数字符为$\chi_i|\cdot|^{(1-N)/2}$。同时赫克空间中的非零向量对至少一个携带该类型的自同构被数具有非零投影。将泛函应用于该投影可以得到向量上所需的泛函。即使对于重复的未分枝的佐竹根，这种结构也是有效的。

将$\theta_i=\chi_i(\varpi_w)q_w^{(N-1)/2}$替换为$0\le i<N$。$h=\mathop{\mathrm{diag}}(\varpi_w,1,\ldots,1)$的单能Iwahori双陪集有$q_w^{N-1}$个单边陪集，由右上行模$w$的元素对$h$的平移表示。这些代表也适用于$J/(J\cap hJh^{-1})$，因为与$hJh^{-1}$相交使得右上行对$w$取模为零。类型字符与其共轭$h$在该交点上一致。因此，这些陪集的总和将类型空间映射到其自身。上部单能翻译修正$L_0$。在$h$上，该评估通过$\chi_0(\varpi_w)q_w^{-(N-1)/2}$进行变换，后者的幂是 Borel 模量的平方根。因此，对于由陪集总和给出的行赫克运算符$U$，$L(Uy)=\theta_0 L(y)$。通过局部兼容性，乘以$\alpha_\ell$之前的附加表示具有驯服的特征值$\zeta,1,\ldots,1$，其中$\zeta=\iota(\chi(\bar u))$为所选局部单位$u$。弗罗贝尼乌斯通过这种惯性动作进行通勤，因为这些驯服的角色具有划分$q_w-1$的顺序。在分支线上，几何弗罗贝尼乌斯特征值为$\iota(\theta_0)$，在剩余块上，其特征根为$\iota(\theta_i)$，对$i>0$。因此，对于每个整数$d$，$\phi\tau^d$的根是$\iota(\theta_0)\zeta^d$和$\iota(\theta_i)$，$i>0$。凯利-汉密尔顿对实际操作员给出了所需的消灭器。对于完整的行列式类型，通过其逆扭曲使局部表示成为球形。撤消扭曲给出驯惯性上指定的标量。$\alpha_\ell$的归一化在$w$处是无分支的，因此其惯性值为 1。

<a id="grh-heading-182"></a>

### F.5 有序辅助位的弗罗贝尼乌斯条件

固定好标签并在该标签上选择选定的切割系统$\pi$。令$T=\psi R_i$为其扭曲行，$n$为其阶。选择第[9.2](#grh-sec-fit-pencils)部分的行标量惯性元素$\gamma_*$，位于$\ell$旁的标记位置。该结构使用与$\ell$不同的标记素数处的原始标签，或一级标签和$\omega^j$。它表现出标量为$R_i(\gamma_*)$，剩余阶数大于$4n+2$。扭曲在这个地方是无分支的，并且分圆特征在其惯性方面是微不足道的。因此$T(\gamma_*)=sI$与$\epsilon(\gamma_*)=1$具有相同的标量。

令$m_\nu=\ell^\nu$为附录[E](#grh-app-first-order-return)中有序位置构造的模数。对于每个$g\in G_E$和每个$\nu\ge1$，都有一些$0\le i\le n$使得

$$
\det\bigl(1-T(\gamma_*^{i m_\nu}g)\bigr)
       \quad\text{为单位。}
$$

应用引理[10.4](#grh-lem-denominator-cofactor)和$\gamma_*^{m_\nu}$的单位翻译断言。将残差标量提高到$\ell$次方$m_\nu$可以保留其阶数，超过$n$。引理给出了所需的开邻域$\delta=\gamma_*^i$和$\epsilon(\delta)=1$。如果$g$在固定$\mu_{m_\nu}$的子群中，则翻译的元素也位于该子群中。有序素数归纳法中的所有其他有限上循环和分圆条件都可以施加在与第[E.2](#grh-subsec-fo-ordered-places)节中相同的邻域中。

所选择的地方避免$\ell$、旧级别和较早的特殊集。因此，方程[(204)](#grh-eq-galois-normalized-spherical)对于每个选定位置的整个有限集合成立。在这些系统中，[E.4](#grh-subsec-fo-exact-return)节的支持多项式仅保留那些每伽罗瓦个元素特征值为1的系统。另一个分离器只保留特征系数与$\pi$模最大理想值一致的系统。引理[10.4](#grh-lem-denominator-cofactor)给出了所有这些系统在每个选定位置的字符串和积分辅因子。归一化为值$1$的辅因子的乘积在公共有限系数域上给出单个$e_j$。$P_{w,x}(a_wX)$的前导标量是一个单位，因此[(184)](#grh-eq-fo-root-string)也能被整除。

对于命题[10.1](#grh-prop-original-level-denominator)的单独正交性检验，在有限集合的层外取分裂素数。在这个素数处，根弦由持久系统上的球度和特征值 1 得出。

<a id="grh-thm-actual-galois-rows"></a>

**定理 F.1**. 对于每个$(\ell,\iota)$，指定权重和级别的良好特征系统、一级测试和竞争系统满足[9.1](#grh-sec-fit-galois)节的伽罗瓦条件。附录[E](#grh-app-first-order-return)的有序辅助位承认[(184)](#grh-eq-fo-root-string)的公共字符串和辅因子。

*证明。* 使用[(203)](#grh-eq-galois-row-avatar)中构造的行和列以及上面的局部比较。弗罗贝尼乌斯邻域在有序选择的每一步施加共同的辅因子条件。 ◻

<a id="grh-page-bibliography"></a>

## 参考文献

<a id="grh-bib-adrianroerectifiers"></a>

**[1]** Moshe Adrian and David Roe, *Rectifiers and the local Langlands correspondence: the unramified case*, Math. Res. Lett. **23** (2016), no. 3, 593--619.

<a id="grh-bib-axzeros"></a>

**[2]** James Ax, *Zeros of polynomials over local fields---the Galois action*, Journal of Algebra **15** (1970), 417--428.

<a id="grh-bib-banaszczyktransference"></a>

**[3]** Wojciech Banaszczyk, *New bounds in some transference theorems in the geometry of numbers*, Mathematische Annalen **296** (1993), 625--635.

<a id="grh-bib-blggtlocalglobal"></a>

**[4]** Thomas Barnet-Lamb, Toby Gee, David Geraghty, and Richard Taylor, *Local-global compatibility for $l=p$, II*, Ann. Sci. Éc. Norm. Supér. (4) **47** (2014), 165--179.

<a id="grh-bib-blggtpotential"></a>

**[5]** ---------, *Potential automorphy and change of weight*, Ann. of Math. (2) **179** (2014), 501--609.

<a id="grh-bib-blochkato"></a>

**[6]** Spencer Bloch and Kazuya Kato, *$L$-functions and tamagawa numbers of motives*, The Grothendieck Festschrift, Progress in Mathematics, vol. 86, Birkhäuser, 1990, pp. 333--400.

<a id="grh-bib-borelreductive"></a>

**[7]** Armand Borel, *Automorphic forms on reductive groups*, Automorphic Forms and Applications (Peter Sarnak and Freydoon Shahidi, eds.), IAS/Park City Mathematics Series, vol. 12, American Mathematical Society, 2007, [Author's notes](https://homepages.math.uic.edu/~rtakloo/papers/borel/borel3.pdf), pp. 5--39.

<a id="grh-bib-casselsgeometry"></a>

**[8]** J. W. S. Cassels, *An introduction to the geometry of numbers*, Grundlehren der mathematischen Wissenschaften, vol. 99, Springer, 1959.

<a id="grh-bib-chamizolimit"></a>

**[9]** Fernando Chamizo, *A simple evaluation of a theta value, the Kronecker limit formula and a formula of Ramanujan*, The Ramanujan Journal **59** (2022), 947--954.

<a id="grh-bib-clozeldelorme"></a>

**[10]** Laurent Clozel and Patrick Delorme, *Le théorème de Paley--Wiener invariant pour les groupes de Lie réductifs. II*, Annales Scientifiques de l'École Normale Supérieure **23** (1990), no. 2, 193--228.

<a id="grh-bib-davenporthassegauss"></a>

**[11]** Harold Davenport and Helmut Hasse, *Die Nullstellen der Kongruenzzetafunktionen in gewissen zyklischen Fällen*, Journal für die reine und angewandte Mathematik **172** (1935), 151--182.

<a id="grh-bib-green"></a>

**[12]** J. A. Green, *The characters of the finite general linear groups*, Transactions of the American Mathematical Society **80** (1955), no. 2, 402--447.

<a id="grh-bib-harishchandradsii"></a>

**[13]** Harish-Chandra, *Discrete series for semisimple lie groups. II. explicit determination of the characters*, Acta Mathematica **116** (1966), 1--111.

<a id="grh-bib-harishchandraautomorphic"></a>

**[14]** ---------, *Automorphic forms on semisimple Lie groups*, Lecture Notes in Mathematics, vol. 62, Springer-Verlag, 1968.

<a id="grh-bib-harishchandracollectedv"></a>

**[15]** ---------, *Collected papers V (posthumous): Harmonic analysis in real semisimple groups*, Springer, 2018, Edited by Ramesh Gangolli and V. S. Varadarajan.

<a id="grh-bib-harrislabesse"></a>

**[16]** Michael Harris and Jean-Pierre Labesse, *Conditional base change for unitary groups*, Asian Journal of Mathematics **8** (2004), no. 4, 653--684.

<a id="grh-bib-howeduality"></a>

**[17]** Roger Howe, *Transcending classical invariant theory*, Journal of the American Mathematical Society **2** (1989), no. 3, 535--552.

<a id="grh-bib-ichinotempered"></a>

**[18]** Atsushi Ichino, *Theta lifting for tempered representations of real unitary groups*, Advances in Mathematics **398** (2022), 108188.

<a id="grh-bib-iyengarkharemanningurban"></a>

**[19]** Srikanth B. Iyengar, Chandrashekhar B. Khare, Jeffrey Manning, and Eric Urban, *Congruence modules in higher codimension and zeta lines in Galois cohomology*, Proceedings of the National Academy of Sciences **121** (2024), no. 17, e2320608121, Preprint arXiv:2311.13070v1.

<a id="grh-bib-labesseendoscopy"></a>

**[20]** Jean-Pierre Labesse, *Introduction to endoscopy*, Representation Theory of Real Reductive Groups, Contemporary Mathematics, vol. 472, American Mathematical Society, 2008, pp. 175--213.

<a id="grh-bib-labessecm"></a>

**[21]** ---------, *Changement de base CM et séries discrètes*, On the Stabilization of the Trace Formula, Stabilization of the Trace Formula, Shimura Varieties, and Arithmetic Applications, vol. 1, International Press, 2011, pp. 429--470.

<a id="grh-bib-landherrhermitian"></a>

**[22]** Walther Landherr, *Äquivalenz hermitescher formen über einem beliebigen algebraischen zahlkörper*, Abh. Math. Sem. Univ. Hamburg **11** (1935), 245--248.

<a id="grh-bib-liuarithmetictheta"></a>

**[23]** Yifeng Liu, *Arithmetic theta lifting and $L$-derivatives for unitary groups, I*, Algebra Number Theory **5** (2011), no. 7, 849--921.

<a id="grh-bib-millerschmiddecay"></a>

**[24]** Stephen D. Miller and Wilfried Schmid, *On the rapid decay of cuspidal automorphic forms*, Advances in Mathematics **231** (2012), 940--964.

<a id="grh-bib-milneadt"></a>

**[25]** James S. Milne, *Arithmetic duality theorems*, 2 ed., BookSurge, 2006.

<a id="grh-bib-milnecft"></a>

**[26]** ---------, *Class field theory*, 2020, Course notes, version 4.03.

<a id="grh-bib-moeglinwaldspurger"></a>

**[27]** Colette Mœglin and Jean-Loup Waldspurger, *Le spectre résiduel de GL($n$)*, Ann. Sci. Éc. Norm. Supér. (4) **22** (1989), 605--674.

<a id="grh-bib-mv"></a>

**[28]** Hugh L. Montgomery and Robert C. Vaughan, *Multiplicative number theory I. classical theory*, Cambridge Studies in Advanced Mathematics, vol. 97, Cambridge University Press, 2007.

<a id="grh-bib-mumfordtheta"></a>

**[29]** David Mumford, *On the equations defining abelian varieties. I*, Inventiones Mathematicae **1** (1966), 287--354.

<a id="grh-bib-olbrichdegree"></a>

**[30]** Martin Olbrich, *$L^2$-invariants of locally symmetric spaces*, Documenta Mathematica **7** (2002), 219--237.

<a id="grh-bib-ozekilubintate"></a>

**[31]** Yoshiyasu Ozeki, *Explicit bounds on torsion of CM abelian varieties over $p$-adic fields with values in Lubin--Tate extensions*, Pacific J. Math. **330** (2024), 171--197.

<a id="grh-bib-platonovrapinchuk"></a>

**[32]** Vladimir Platonov and Andrei Rapinchuk, *Algebraic groups and number theory*, Pure and Applied Mathematics, vol. 139, Academic Press, 1994.

<a id="grh-bib-reutenauerschutzenberger"></a>

**[33]** Christophe Reutenauer and Marcel-Paul Schützenberger, *A formula for the determinant of a sum of matrices*, Letters in Mathematical Physics **13** (1987), 299--302.

<a id="grh-bib-salamancariba"></a>

**[34]** Susana Salamanca Riba, *On the unitary dual of some classical Lie groups*, Compositio Mathematica **68** (1988), no. 3, 251--303.

<a id="grh-bib-shottontypes"></a>

**[35]** Jack Shotton, *The Breuil--Mézard conjecture when $l\ne p$*, Duke Math. J. **167** (2018), 603--678.

<a id="grh-bib-silvermanadvanced"></a>

**[36]** Joseph H. Silverman, *Advanced topics in the arithmetic of elliptic curves*, Graduate Texts in Mathematics, vol. 151, Springer-Verlag, 1994.

<a id="grh-bib-sunmatrixcoefficients"></a>

**[37]** Binyong Sun, *Matrix coefficients of cohomologically induced representations*, Compositio Mathematica **143** (2007), 201--221.

<a id="grh-bib-tadicunitary"></a>

**[38]** Marko Tadić, *Classification of unitary representations in irreducible representations of general linear group (non-archimedean case)*, Ann. Sci. École Norm. Sup. (4) **19** (1986), no. 3, 335--382.

<a id="grh-bib-tadicspherical"></a>

**[39]** ---------, *Spherical unitary dual of general linear group over non-archimedean local field*, Annales de l'Institut Fourier **36** (1986), no. 2, 47--55.

<a id="grh-bib-tatethesis"></a>

**[40]** John T. Tate, *Fourier analysis in number fields and Hecke's zeta-functions*, Algebraic Number Theory (J. W. S. Cassels and A. Fröhlich, eds.), Academic Press, 1967, pp. 305--347.

<a id="grh-bib-voganzuckerman"></a>

**[41]** David A. Vogan and Gregg J. Zuckerman, *Unitary representations with non-zero cohomology*, Compositio Mathematica **53** (1984), no. 1, 51--90.

<a id="grh-bib-weilsiegel"></a>

**[42]** André Weil, *Sur la formule de Siegel dans la théorie des groupes classiques*, Acta Mathematica **113** (1965), 1--87.

<a id="grh-bib-zelevinskysegments"></a>

**[43]** Andrei V. Zelevinsky, *Induced representations of reductive $p$-adic groups II. on irreducible representations of GL($n$)*, Ann. Sci. Éc. Norm. Supér. (4) **13** (1980), 165--210.
