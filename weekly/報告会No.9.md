---
date: 2025-06-18
tags: [週次, MoonLifter]
source: 週報LaTeX 250618/Report_Template.tex
report_no: 9
aliases: [No.9, 報告書No.9, 2025-06-18]
---
# 報告会No.9(2025-06-18)

前: [[報告会No.8]] / 次: [[報告会No.10]] / [[週報_索引]]

## 前回の報告

- 周期外乱オブザーバー

## 今回の報告項目

- 非線形オブザーバーの勉強

## 周期外乱オブザーバー
陶山さんのユニパルス共同研究打ち合わせ資料(2024年1月15日)で、非線形オブザーバーを勉強した。

ねじれトルク制御系と制御対象のブロック線図をFig.に示す。

> [図] ねじれトルク制御系と制御対象のブロック図（block_ttc.pdf）

入力を$\omega_m$、出力を$\tau_s$とする。状態方程式を導出する。なお、状態変数は$\omega_l,\tau_s,\sigma$とする。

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

    -K_{sn} & 0 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right)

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

    -K_{sn} & 0 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right)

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

となる。
オブザーバゲイン$\mathbf{k}$は、S.R.Kouらが提案した非線形型のシステムに対する指数減数形オブザーバを応用する。システムとオブザーバを以下のように定義する。

$$
\begin{aligned}
\mathbf{\dot{x}} &= f(x, u)

  \mathbf{\dot{z}} &= f(z) + \mathbf{K} \left( h(x) - h(z) \right)
\end{aligned}
$$

$z$は推定状態量、$\mathbf{K}$はオブザーバゲイン、$h$は観測可能な状態量である。これは、実際の出力$\mathbf{h(x)}$と推定の出力$\mathbf{h(z)}$の差を補正項として加えることで、推定誤差が指数的に減少するように設計している。

オブザーバの誤差$e(t)=x(t)-z(t)$が指数的に減少するためには、$\dot{e}(t)$が安定でなくてはいけない。そこで、安定であるか判断するためにLyapunov関数を用いる。

Lyapunov関数を導出する。まず、誤差の定義は、

$$
e(t) = x(t) - (t)
$$

両方の時間微分をとって式(14)と(15)を代入すると、

$$
\dot{e}(t) = \dot{x}(t) - \dot{z}(t) = f(x, u) - \left[ f(z) + \mathbf{K}(h(x) - h(z)) \right]
$$

となる。$f(x)$，$h(x)$ をテイラー級数の1次項で近似すると、

$$
f(x) \approx f(z) + \nabla f(z)(x - z)
$$

$$
h(x) \approx h(z) + \nabla h(z)(x - z)
$$

となる。つまり、式(17)は

$$
\dot{e}(t) \approx \left( \nabla f(z) - \mathbf{K} \nabla h(z) \right) e
$$

となる。この式(20)より、$\left( \nabla f(z) - \mathbf{K} \nabla h(z) \right)$の固有値の実部がすべて負なら、誤差e(t)は指数的に指数減衰するのでオブザーバが成立するということが分かる。

続いて、Kouの手法では式(21)に示すLyapunov-like関数を定義した。$Q$は正定対称行列、$\nabla$は勾配、$\nabla f(x)$はシステムの状態方程式の勾配、$\nabla h(x)$は観測可能な状態量の勾配とすると、

$$
Q \left( \nabla f(x) - \mathbf{K} \nabla h(x) \right)
$$

となる。角度伝達誤差を含む二慣性系モデルについて求めると、

$$
\mathbf{M} = \nabla f(x) - \mathbf{K} \nabla h(x)
=
\begin{bmatrix}
    -\frac{D_{ln}}{J_{ln}} & \frac{1}{J_{ln}}-k_1 & 0

    -K_{sn} & -k_2 & -K_{sn} \sin\left(2\theta_m(t) + \phi\right)

    0 & -k_3 & 0
\end{bmatrix}
$$

となる。行列$\mathbf{M}$が非対称行列なら、二次形式$\mathbf{X}^\top\mathbf{M}\mathbf{X}$は実数とはならない。
そこで任意の正方行列である対象成分(Symmetric-part)を定義する。

$$
\mathbf{M}_{sym}=\frac{1}{2}\left(\mathbf{M}+\mathbf{M}^\top\right)
$$

この意味としては、任意の正方行列$\mathbf{M}$に対して、$\mathbf{X}^\top\mathbf{M}\mathbf{X}=\mathbf{X}\mathbf{M}_{sym}\mathbf{X}$という関係が成り立つから、$\mathbf{M}_{sym}$でよい。

次に、主小行列の行列式の計算をしなくても、$\mathbf{M}$が正定値が負定値か判定できるようにするために$M_{\mathrm{sym}}$ を対角行列(対角成分以外が0となる行列)にする。そこで、以下のように各ゲインを調整して、非対角成分がゼロになるように設計する。
式(23)より、$M + M^\top$ を計算してみる：

$$
M + M^\top =
  \begin{bmatrix}
  -\dfrac{2D_{ln}}{J_{ln}} & \left( \dfrac{1}{J_{ln}} - k_1 \right) - K_{sn} & 0

  \left( \dfrac{1}{J_{ln}} - k_1 \right) - K_{sn} & -2k_2 & -K_{sn} \sin(2\theta_m + \phi) - k_3

  0 & -K_{sn} \sin(2\theta_m + \phi) - k_3 & 0
  \end{bmatrix}
$$

ここで、非対角項を0にするには、

- (1,2)成分：

$$
\dfrac{1}{J_{ln}} - k_1 - K_{sn} = 0 \quad \Rightarrow \quad k_1 = \dfrac{1}{J_{ln}} - K_{sn} \tag{25}
$$

- (2,3)成分：

$$
-K_{sn} \sin(2\theta_m + \phi) - k_3 = 0 \quad \Rightarrow \quad k_3 = -K_{sn} \sin(2\theta_m + \phi) \tag{27}
$$

また、(2,2)成分の $-2k_2$ だけは設計可能な項であり、収束速度やノイズに応じて任意の正の数を設定可能である。なお、陶山さんは、収束速度とノイズ感度から試行錯誤的に$k_2=3\times10^6$と決定していた。したがって、

$$
\mathbf{M}_{sym} =
  \begin{bmatrix}
  -\frac{D_{ln}}{J_{ln}} & 0 & 0

  0 & -k_2 & 0

  0 & 0 & 0
  \end{bmatrix}
$$

したがって、対角成分は0か負の値なので$\mathbf{M}_{sym}$は、半負定値行列(0か負)である。よって、式(25)と(26)のゲイン設計で誤差が指数的に減るような安定なオブザーバを設計できる。

## 今後やること

- 書物「システムのモデリングと非線形制御」でLyapunovの勉強
- 論文「Exponential Observers for Nonlinear Dynamic Systems（1975）」でLyapunov-like関数を勉強
- 非線形オブザーバーのシュミレーション

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
