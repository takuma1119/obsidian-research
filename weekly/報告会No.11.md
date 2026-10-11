---
date: 2025-07-02
tags: [週次, MoonLifter]
source: 週報LaTeX 250702/Report_Template.tex
report_no: 11
aliases: [No.11, 報告書No.11, 2025-07-02]
---
# 報告会No.11(2025-07-02)

前: [[報告会No.10]] / 次: [[報告会No.12]] / [[週報_索引]]

## 前回の報告

- 非線形オブザーバーのシュミレーション(連続系)

## 今回の報告項目

- 非線形オブザーバーのシュミレーション(離散系)

## 非線形オブザーバーのシュミレーション(離散系)
前回は、非線形オブザーバーのシュミレーションを連続系で行った。今回は離散系で行う。

ねじれトルク制御系と制御対象のブロック線図をFig.に示す。

> [図] ねじれトルク制御系と制御対象のブロック図（block_ttc.pdf）

サンプリング時間$T_s$はARCSに合わせて$10^{-4}$[s]とした。

続いて、連続系におけるオブザーバーの方程式は、

$$
\begin{aligned}
\mathbf{\dot{\hat{x}}_p} = \mathbf{A'_o} \mathbf{\hat{x_p}} + \mathbf{B'_o} u_o

  \mathbf{A'_o} = \mathbf{A_p} - \mathbf{k} \mathbf{C_p}

\end{aligned}
$$

$$
\begin{aligned}
\frac{d}{dt}
\begin{bmatrix}
    \hat{\omega_l}

    \hat{\tau_s}

    \hat{\delta}
\end{bmatrix}
=
\begin{bmatrix}
    -\frac{D_{ln}}{J_{ln}} & \frac{1}{J_{ln}}-k_1 & 0

    -K_{sn} & -k_2 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right)

    0 & -k_3 & 0
\end{bmatrix}
\begin{bmatrix}
    \hat{\omega_l}

    \hat{\tau_s}

    \hat{\delta}
\end{bmatrix}
+
\begin{bmatrix}
    0 & k_1

    \frac{K_{sn}}{R_g} & k_2

    0 & k_3
\end{bmatrix}
\begin{bmatrix}
    \omega_m

    \tau_s
\end{bmatrix}
\end{aligned}
$$

である。しかし、これは連続系であため、双一次変換を行い、離散系の形にした。付録に示す。

双一次変換（Tustin法）とは、連続時間系の伝達関数や状態方程式を離散時間系に変換する手法の一つである。$s$領域（ラプラス変換）から$z$領域（$Z$変換）への変換式は、

$$
\begin{aligned}
s = \frac{2}{T_s} \cdot \frac{1 - z^{-1}}{1 + z^{-1}}
\end{aligned}
$$

で与えられる。

シュミレーションの結果をFig. Fig.に示す。なお、指数減衰オブザーバーによる補償は$t=4$[s]からである。

> [図] 非線形オブザーバーのシュミレーション結果$t=0\sim3$[s]（wl_0-4.eps）

> [図] 非線形オブザーバーのシュミレーション結果$t=3\sim7$[s]（werr_0-4.eps）

> [図] 非線形オブザーバーのシュミレーション結果$t=0\sim3$[s]（wl_3-7.eps）

> [図] 非線形オブザーバーのシュミレーション結果$t=3\sim7$[s]（werr_3-7.eps）

## 今後やること

- $k_2$を変えてより早く目標値に追従する値を探す
- ねじれトルクに$sin+sin$などのひずみ波形を与え、シュミレーションする

## 付録
離散系の状態方程式

$$
\begin{aligned}
\mathbf{A'_o} &=
\begin{bmatrix}
    a_{11} & a_{12} & a_{13}

    a_{21} & a_{22} & a_{23}

    a_{31} & a_{32} & a_{33}
\end{bmatrix},

\mathbf{B'_o} &=
\begin{bmatrix}
    b_{11} & b_{12}

    b_{21} & b_{22}

    b_{31} & b_{32}
\end{bmatrix}
\end{aligned}
$$

となる。ゲイン$k_1,k_2,k_3$は、

$$
\begin{aligned}
k_1 &= \dfrac{1}{J_{ln}} - K_{sn}

  k_2 &= 3\times10^6

  k_3 &= -K_{sn} \sin(t)　　 (t=2\theta_m + \phi)
\end{aligned}
$$

$$
\begin{aligned}
a_{11} &= -\frac{\begin{array}{l}
    2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 -8\,\mathrm{Jln}+4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    -4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 -\sigma_4 +\sigma_2 -\sigma_1
  \end{array}}{
  \begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 -\sigma_4 -\sigma_2 -\sigma_1
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
\sigma_1 &= \mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}

  \sigma_2 &= 2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

  \sigma_3 &= 2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

  \sigma_4 &= \mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}
\end{aligned}
$$

$$
\begin{aligned}
a_{12}&=\frac{8\,\mathrm{Ts}}{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

    -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}-2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

    -\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{13}&=-\frac{4\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,\mathrm{sint}}{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

    -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}-2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

    -\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{21}&=-\frac{8\,\mathrm{Jln}\,\mathrm{Ksn}\,\mathrm{Ts}}{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

    -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}-2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

    -\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{22}&=\frac{\begin{array}{l}
    8\,\mathrm{Jln}-2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    -4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 -2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -\sigma_3 +\sigma_4 +\sigma_2 +\sigma_1
  \end{array}}{
  \begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 -\sigma_4 -\sigma_2 -\sigma_1
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{23}&=-\frac{\begin{array}{l}
    4\,\mathrm{Ksn}\,\mathrm{Ts}\,\mathrm{sint}\,{\left(2\,\mathrm{Jln}+\mathrm{Dln}\,\mathrm{Ts}+\mathrm{Jln}\,\mathrm{Ts}\,k_1 \right)}
  \end{array}}{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

    -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}-2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

    -\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{31}&=\frac{4\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 }{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +2\,\mathrm{Jln}\,{\mathrm{Ts}}^2 \,k_1 \,k_2

    -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,\mathrm{sint}-2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,\mathrm{sint}

    -\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_1 \,k_3 \,\mathrm{sint}
  \end{array}}
\end{aligned}
$$

$$
\begin{aligned}
a_{33}&=\frac{\begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 +\sigma_4 +\sigma_2 +\sigma_1
  \end{array}}{
  \begin{array}{l}
    8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_1

    +4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 -\sigma_4 -\sigma_2 -\sigma_1
  \end{array}}
\end{aligned}
$$

<!--links-->
## 関連ノート
- (該当なし)
