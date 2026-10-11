---
date: 2026-06-10
tags: [週次, MoonLifter]
source: 週報LaTeX 260610/Report_Template.tex
report_no: 31
aliases: [No.31, 報告書No.31, 2026-06-10]
---
# 報告会No.31(2026-06-10)

前: [[報告会No.30]] / 次: [[報告会No.32]] / [[週報_索引]]

## 前回の報告

- 共同研究MTのまとめ
- 粘性摩擦とクーロン摩擦の同定
- 全慣性の同定

## 今回の報告項目

- 制御対象とロードセルの位置関係

## 制御対象とロードセルの位置関係
　制御対象とロードセルの位置関係の図をFig.1に示す。

> [図] 制御対象とロードセルの位置関係（seigyo.png）

fig.1において、ロードセルのところにバネとダンパがあると考えると、fig.2の図になる。

> [図] 制御対象とロードセルの位置関係\_バネとダンパがある場合（seigyo2.png）

バネ定数$K_f$を、$K_f \rightarrow \infty$とする。バネは剛体となるため、$\theta_b = 0,\omega_b = 0,\alpha_b = 0$となる。

負荷慣性に働くトルクより運動方程式は、

$$
J_l \dot{\omega}_l = \tau_s - \tau_l
$$

モータ慣性に働くトルクより運動方程式は、

$$
J_m \dot{\omega}_m = K_t i_q - \frac{\tau_s}{R_g} - D_m \omega_m
$$

軸のねじれにより運動方程式は、

$$
\tau_s = K_s \left( \frac{\theta_m}{R_g} - \theta_l \right) + D_s \left( \frac{\omega_m}{R_g} - \omega_l \right)
$$

となる。状態変数を

$$
x=
\begin{bmatrix}
\omega_l &
\tau_s &
\omega_m
\end{bmatrix}^{T}
$$

入力を

$$
u=
\begin{bmatrix}
i_q &
\tau_l
\end{bmatrix}^{T}
$$

と定義する。式(1)より、

$$
\dot{\omega}_l = \frac{1}{J_l}\tau_s - \frac{1}{J_l}\tau_l
$$

となる。

また，式(2)より，

$$
\dot{\omega}_m = -\frac{1}{J_mR_g}\tau_s -\frac{D_m}{J_m}\omega_m +\frac{K_t}{J_m}i_q
$$

となる。

式(3)を時間微分すると，

$$
\dot{\tau}_s
=
K_s
\left(
\frac{\omega_m}{R_g}
-\omega_l
\right)
+
D_s
\left(
\frac{\dot{\omega}_m}{R_g}
-\dot{\omega}_l
\right)
$$

となる。

ここで，式()および式()を代入すると，

$$
\dot{\tau}_s
=
K_s
\left(
\frac{\omega_m}{R_g}
-
\omega_l
\right)
+
D_s
\left[
-\frac{\tau_s}{J_mR_g^2}
-\frac{D_m}{J_mR_g}\omega_m
+\frac{K_t}{J_mR_g}i_q
-\frac{\tau_s}{J_l}
+\frac{\tau_l}{J_l}
\right]
$$

整理すると、

$$
\dot{\tau}_s=
-K_s\omega_l
-D_s
\left(
\frac{1}{J_l}
+
\frac{1}{J_mR_g^2}
\right)\tau_s
+\left(
\frac{K_s}{R_g}
-\frac{D_sD_m}{J_mR_g}
\right)\omega_m
+\frac{D_sK_t}{J_mR_g}i_q
+\frac{D_s}{J_l}\tau_l
$$

となる。

以上より，状態方程式

$$
\dot{x}=Ax+Bu
$$

が得られる。

ここで，

$$
A=
\begin{bmatrix}
0 &
\dfrac{1}{J_l} &
0

[8pt]

-K_s &
-D_s\left(
\dfrac{1}{J_l}
+\dfrac{1}{J_mR_g^2}
\right)
&
\dfrac{K_s}{R_g}
-\dfrac{D_sD_m}{J_mR_g}

[10pt]

0 &
-\dfrac{1}{J_mR_g}
&
-\dfrac{D_m}{J_m}
\end{bmatrix}
$$

$$
x=
\begin{bmatrix}
\omega_l

\tau_s

\omega_m
\end{bmatrix}
$$

$$
B=
\begin{bmatrix}
0 &
-\dfrac{1}{J_l}

[8pt]
\dfrac{D_sK_t}{J_mR_g}
&
\dfrac{D_s}{J_l}

[8pt]
\dfrac{K_t}{J_m}
&
0
\end{bmatrix}
$$

$$
u=
\begin{bmatrix}
i_q

\tau_l
\end{bmatrix}
$$

である。

出力方程式を考える。状態空間モデルは、

$$
y=Cx+Du
$$

と表される。ロードセルの出力を$F$とする。
ロードセルは、荷重[kg]を測定しているのではなく力（天井がMoonLifterを支える反力）を測定していると考えると、
ロードセルの出力$F$は本体重量(モータ+チェーン)と負荷重量の和である。

MoonLifter本体質量を $M_b$ とすると，本体重量は$M_b g$である。

負荷質量を$M_l$とすると，負荷重量は$M_l g$である。

したがって、ロードセルの出力$F$は、

$$
F = M_b g + M_l (g + \alpha_l)
$$

となる。次にチェーンの張力を $T$とすると、

$$
T = M_l (g + \alpha_l)
$$

である。したがって、

$$
F = M_b g + T
$$

となる。また、滑車半径を $r$ ,負荷外乱トルクを $\tau_l$ とすると，

$$
\begin{aligned}
\tau_l &= Tr

T &= \frac{\tau_l}{r}
\end{aligned}
$$

となる。
式()を式()へ代入すると，

$$
F = M_b g + \frac{\tau_l}{r}
$$

となる。状態変数は

$$
x=
\begin{bmatrix}
\omega_l &
\tau_s &
\omega_m
\end{bmatrix}^{T}
$$

$$
u=
\begin{bmatrix}
i_q &
\tau_l
\end{bmatrix}^{T}
$$

と定義しているので、出力方程式は

$$
y=Cx+Du
$$

において，

$$
y =
\begin{bmatrix}
0 & 0 & 0
\end{bmatrix}
x
+
\begin{bmatrix}
0 & \dfrac{1}{r}
\end{bmatrix}
u
+
M_b g
$$

となる。

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[2026-08-01_摩擦同定の測定方法]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
