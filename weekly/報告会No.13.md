---
date: 2025-07-16
tags: [週次, MoonLifter]
source: 週報LaTeX 250716/Report_Template.tex
report_no: 13
aliases: [No.13, 報告書No.13, 2025-07-16]
---
# 報告会No.13(2025-07-16)

前: [[報告会No.12]] / 次: [[報告会No.15]] / [[週報_索引]]

## 前回の報告

- $k_2$を変えてより早く目標値に追従する値を探す
- 角度伝達誤差をひずみ波形に変更してシュミレーションする

## 今回の報告項目

- 連続系でシュミレーション
- 離散系を再設計
- 考究プレゼンの資料を作成中

## 連続系でシュミレーション
前回、角度伝達誤差をひずみ波に変更し、離散系でシュミレーションを行おうとしたところ、上手くいかなかった。なので、原因を探るために、一旦、連続系でシュミレーションを行う。
ブロック線図をFig.に示す。

> [図] 角度伝達誤差をひずみ波形に変更したブロック線図（block_ttc.pdf）

オブザーバーの設計を以下に示す。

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

    -K_{sn} & -k_2 & -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))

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

    -K_{sn} & -k_2 & -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))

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

となる。また、オブザーバーゲイン$\mathbf{k}$は、

$$
\begin{aligned}
k_1 &= \frac{1}{J_{ln}}-K_{sn}

  k_2 &= 0.1\times10^6

  k_3 &= -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))
\end{aligned}
$$

となる。
離散系では、$k_2=3\times10^6$が最適であったが、連続系で$k_2=3\times10^6$にすると、特異点が存在する可能性があることでシュミレーションできなかった。
そこで、連続系では、$k_2$を$0.1\times10^6$に設定してシュミレーションを行った。
結果をFig.に示す。なお、$t=4$[s]から補償をしている。

> [図] 連続系でのシュミレーション結果（sinsin連続系.eps）

## 離散系を再設計
連続系ではシュミレーションが成功したため、離散系を再設計する。
見直したところ、オブザーバーの推定式を双一次変換で離散系にする際に、ミスがあった。

付録に離散系のオブザーバー推定式を示す。

シュミレーションの結果をFig. Fig.に示す。なお、$k_2=3\times10^6$である。
また、$t=4$[s]から補償をしている。

> [図] 非線形オブザーバーのシュミレーション結果$t=0\sim3$[s]（wl.eps）

> [図] 非線形オブザーバーのシュミレーション結果$t=3\sim7$[s]（ts.eps）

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

  k_3 &= -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))
\end{aligned}
$$

$$
\begin{aligned}
a_{11} &= \frac{8\,\mathrm{Jln}-2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 -4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 -2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 +\sigma_5 +\sigma_4 -\sigma_2 -\sigma_1 }{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -\sigma_3 -\sigma_5 -\sigma_4 -\sigma_2 -\sigma_1 }

\end{aligned}
$$

$$
\begin{aligned}
a_{12}&=-\frac{8\,\mathrm{Ts}\,{\left(\mathrm{Jln}\,k_1 -1\right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{13}&=\frac{4\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,{\left({\textrm{sint}}_1 +{\textrm{sint}}_2 \right)}\,{\left(\mathrm{Jln}\,k_1 -1\right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{21}&=-\frac{8\,\mathrm{Jln}\,\mathrm{Ksn}\,\mathrm{Ts}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{22}&=\frac{8\,\mathrm{Jln}-2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}-4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 -2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 +\sigma_3 +\sigma_5 +\sigma_4 +\sigma_2 +\sigma_1 }{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -\sigma_3 -\sigma_5 -\sigma_4 -\sigma_2 -\sigma_1 }

\end{aligned}
$$

$$
\begin{aligned}
a_{23}&=-\frac{4\,\mathrm{Ksn}\,\mathrm{Ts}\,{\left(2\,\mathrm{Jln}+\mathrm{Dln}\,\mathrm{Ts}\right)}\,{\left({\textrm{sint}}_1 +{\textrm{sint}}_2 \right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{31}&=\frac{4\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 }{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{32}&=-\frac{4\,\mathrm{Ts}\,k_3 \,{\left(2\,\mathrm{Jln}+\mathrm{Dln}\,\mathrm{Ts}\right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
a_{33}&=\frac{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -\sigma_3 +\sigma_5 +\sigma_4 +\sigma_2 +\sigma_1 }{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -\sigma_3 -\sigma_5 -\sigma_4 -\sigma_2 -\sigma_1 }

\end{aligned}
$$

$$
\begin{aligned}
\sigma_1 &= 2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2

  \sigma_2 &= 2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1

  \sigma_3 &= 2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1

  \sigma_4 &= \mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2

  \sigma_5 &= \mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1
\end{aligned}
$$

$$
\begin{aligned}
b_{11}&=-\frac{4\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,{\left(\mathrm{Jln}\,k_1 -1\right)}}{\mathrm{Rg}\,{\left(8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 \right)}}
\end{aligned}
$$

$$
\begin{aligned}
b_{12}&=\frac{2\,\mathrm{Ts}\,{\left(4\,\mathrm{Jln}\,k_1 +2\,\mathrm{Ts}\,k_2 -\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 \right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
b_{21}&=\frac{4\,\mathrm{Ksn}\,\mathrm{Ts}\,{\left(2\,\mathrm{Jln}+\mathrm{Dln}\,\mathrm{Ts}\right)}}{\mathrm{Rg}\,{\left(8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 \right)}}
\end{aligned}
$$

$$
\begin{aligned}
b_{22}&=-\frac{2\,\mathrm{Ts}\,{\left(2\,\mathrm{Jln}\,\mathrm{Ksn}\,\mathrm{Ts}\,k_1 -2\,\mathrm{Dln}\,\mathrm{Ts}\,k_2 -4\,\mathrm{Jln}\,k_2 +2\,\mathrm{Jln}\,\mathrm{Ksn}\,\mathrm{Ts}\,k_3 \,{\textrm{sint}}_1 +2\,\mathrm{Jln}\,\mathrm{Ksn}\,\mathrm{Ts}\,k_3 \,{\textrm{sint}}_2 +\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 +\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 \right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

$$
\begin{aligned}
b_{31}&=-\frac{2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\left(2\,\mathrm{Jln}+\mathrm{Dln}\,\mathrm{Ts}\right)}}{\mathrm{Rg}\,{\left(8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 \right)}}
\end{aligned}
$$

$$
\begin{aligned}
b_{32}&=\frac{2\,\mathrm{Ts}\,k_3 \,{\left(\mathrm{Ksn}\,{\mathrm{Ts}}^2 +2\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\right)}}{8\,\mathrm{Jln}+2\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 +4\,\mathrm{Dln}\,\mathrm{Ts}+4\,\mathrm{Jln}\,\mathrm{Ts}\,k_2 +2\,\mathrm{Dln}\,{\mathrm{Ts}}^2 \,k_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_1 -\mathrm{Dln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^3 \,k_3 \,{\textrm{sint}}_2 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_1 -2\,\mathrm{Jln}\,\mathrm{Ksn}\,{\mathrm{Ts}}^2 \,k_3 \,{\textrm{sint}}_2 }
\end{aligned}
$$

## 今後やること

- 考究プレゼンの資料作成

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
