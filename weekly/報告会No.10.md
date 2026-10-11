---
date: 2025-06-25
tags: [週次, MoonLifter]
source: 週報LaTeX 250625/Report_Template.tex
report_no: 10
aliases: [No.10, 報告書No.10, 2025-06-25]
---
# 報告会No.10(2025-06-25)

前: [[報告会No.9]] / 次: [[報告会No.11]] / [[週報_索引]]

## 前回の報告

- 非線形オブザーバーの勉強

## 今回の報告項目

- 非線形オブザーバーのシュミレーション

## 非線形オブザーバーのシュミレーション
前回で、非線形オブザーバーの設計を行った。今回は、非線形オブザーバーのシュミレーションを行う。

ねじれトルク制御系と制御対象のブロック線図をFig.に示す。

> [図] ねじれトルク制御系と制御対象のブロック図（block_ttc.pdf）

オブザーバーの状態方程式は以下のように表される。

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

したがって、

$$
\begin{aligned}
\mathbf{A'_o} &=
\begin{bmatrix}
    -\frac{D_{ln}}{J_{ln}} & \frac{1}{J_{ln}}-k_1 & 0

    -K_{sn} & -k_2 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right)

    0 & -k_3 & 0
\end{bmatrix},

\mathbf{B'_o} &=
\begin{bmatrix}
    0 & k_1

    \frac{K_{sn}}{R_g} & k_2

    0 & k_3
\end{bmatrix}
\end{aligned}
$$

となる。ゲイン$k_1,k_2,k_3$は、

$$
\begin{aligned}
k_1 &= \dfrac{1}{J_{ln}} - K_{sn}

  k_2 &= 1\times10^6

  k_3 &= -K_{sn} \sin(2\theta_m + \phi)
\end{aligned}
$$

となる。

シュミレーションの結果をFig.とFig.に示す。なお、指数減衰オブザーバーによる補償は$t=4$[s]からである。Fig.に$t=0\sim3$[s]の結果を示し、Fig.に$t=3\sim7$[s]の結果を示す。

> [図] 非線形オブザーバーのシュミレーション結果$t=0\sim3$[s]（untitled.eps）

> [図] 非線形オブザーバーのシュミレーション結果$t=3\sim7$[s]（untitled3-7.eps）

## 今後やること

- 非線形オブザーバーを離散系でシュミレーションする
- 角度伝達誤差の波形を取得する

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
