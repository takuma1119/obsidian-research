---
date: 2025-07-09
tags: [週次, MoonLifter]
source: 週報LaTeX 250709/Report_Template.tex
report_no: 12
aliases: [No.12, 報告書No.12, 2025-07-09]
---
# 報告会No.12(2025-07-09)

前: [[報告会No.11]] / 次: [[報告会No.13]] / [[週報_索引]]

## 前回の報告

- 非線形オブザーバーのシュミレーション (離散系)

## 今回の報告項目

- $k_2$を変えてより早く目標値に追従する値を探す
- 角度伝達誤差をひずみ波形に変更してシュミレーションする

## $k_2$を変えてより早く目標値に追従する値を探す
非線形オブザーバーゲイン$k_2$を変えて、より早く目標値に追従する値を探す。
$k_2$の値は、$k_2=0.1\times10^6,0.5\times10^6,3\times10^6,10\times10^6,50\times10^6$で比較した。
シュミレーションの結果をFig.に示す。

> [図] 非線形オブザーバーゲイン$k_2$を変えたシュミレーション結果（K2.eps）

Fig.から、$k_2$の値を$3\times10^6$より大きくしたり小さくすると、目標値に追従するまでの時間が長くなり、安定しないことがわかった。

## 角度伝達誤差をひずみ波形に変更してシュミレーションする

###
これまでの角度伝達誤差は、最も振幅の大きい1次成分の振動（角速度の2倍成分）のみを対象にして式(1)のように表していた。

$$
\theta_{err} = \delta \sin\left(2\omega_m t + \phi\right)
$$

今回は、角度伝達誤差をひずみ波形に変更してシュミレーションする。具体的には、1次成分の振動に加え、2次成分の振動を追加した。

$$
\theta_{err} = \delta_1 \sin\left(2\omega_m t + \phi_1\right) + \delta_2 \sin\left(4\omega_m t + \phi_2\right)　(\delta_1=\delta_2=0.006)
$$

ブロック線図をFig.に示す。

> [図] 角度伝達誤差をひずみ波形に変更したブロック線図（block_ttc.pdf）

式(2)の$\omega_{err}$とオブザーバーで推定した角度伝達誤差の波形をFig.に示す。

> [図] オブザーバーで推定した角度伝達誤差の波形（sinsin_werr_hat.eps）

Fig.より、オブザーバーで推定できてないことが分かった。

### オブザーバーで推定できるように再設計する
Fig.のブロック線図をもとに状態方程式を導出する。なお、入力を$\omega_m$、出力を$\tau_s$、状態変数を$\omega_l,\tau_s,\sigma$とする。

$$
\begin{aligned}
\mathbf{\dot{x}_p} &= \mathbf{A_p} \mathbf{x_p} + \mathbf{B_p} u_p

y_p &= \mathbf{C_p} \mathbf{x_p} = \tau_s
\end{aligned}
$$

$$
\begin{aligned}
\frac{d}{dt}
\begin{bmatrix}
    \omega_l

    \tau_s

    \delta
\end{bmatrix}
=
\begin{bmatrix}
    -\frac{D_{ln}}{J_{ln}} & \frac{1}{J_{ln}} & 0

    -K_{sn} & 0 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right)

    0 & 0 & 0
\end{bmatrix}
\begin{bmatrix}
    \omega_l

    \tau_s

    \delta
\end{bmatrix}
+
\begin{bmatrix}
    0

    \frac{K_{sn}}{R_g}

    0
\end{bmatrix}
\omega_m
\end{aligned}
$$

$$
\begin{aligned}
\tau_s =
  \begin{bmatrix}
    0 & 1 & 0
  \end{bmatrix}
  \begin{bmatrix}
    \omega_l

    \tau_s

    \delta
  \end{bmatrix}
\end{aligned}
$$

したがって、

$$
\begin{aligned}
\mathbf{A_p} &=
\begin{bmatrix}
    -\frac{D_{ln}}{J_{ln}} & \frac{1}{J_{ln}} & 0

    -K_{sn} & 0 & -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))

    0 & 0 & 0
\end{bmatrix},

\mathbf{B_p} &=
\begin{bmatrix}
    0

    \frac{K_{sn}}{R_g}

    0
\end{bmatrix},

\mathbf{C_p} &=
\begin{bmatrix}
    0 & 1 & 0
\end{bmatrix}
\end{aligned}
$$

次に求めた状態方程式にオブザーバーゲイン$\mathbf{k}$を掛けて、推定値を求める。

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

  k_2 &= 3\times10^6

  k_3 &= -K_{sn} (\sin\left(2\theta_m(t) + \phi\right) + \sin\left(4\theta_m(t) + \phi\right))
\end{aligned}
$$

となる。

式(14)と(15)を双一次変換で離散化して離散系でシュミレーションしたが、特異点が発生し、失敗した。原因が分からなかったため、連続系で一度シュミレーションをしてみようと思う。

極配置をFig.に示す。

> [図] 極配置（極配置.png）

## 今後やること

- 連続系でシュミレーション
- 考究プレゼンの資料作成
- ユニパルスのMoon Lifterの調査？
- 実務訓練先は何処へ

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
