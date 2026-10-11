---
date: 2025-06-11
tags: [週次, MoonLifter]
source: 週報LaTeX 250611/Report_Template.tex
report_no: 8
aliases: [No.8, 報告書No.8, 2025-06-11]
---
# 報告会No.8(2025-06-11)

前: [[報告会No.7]] / 次: [[報告会No.9]] / [[週報_索引]]

## 前回の報告

- I-P-I-P制御と非線形オブザーバについて勉強

## 今回の報告項目

- 周期外乱オブザーバー

## 周期外乱オブザーバー

### 周期外乱オブザーバー
陶山さんのユニパルス共同研究打ち合わせ資料(2023年8月10日)で、ねじれトルクと周期外乱オブザーバーを勉強した。なお、勉強内容は付録に添付する。

ねじれトルク制御系と角度伝達誤差オブザーバのブロック線図をFig.に示す。

> [図] ねじれトルク制御系と角度伝達誤差オブザーバのブロック線図（image.png）

角度伝達誤差は、最も振幅の大きい1次成分の振動（角速度の2倍成分）のみを対象にすると式(1)のように表される。

$$
\theta_{err} = \delta \sin\left(2\omega_m t + \phi\right)
$$

2階微分まで行うと式(2),(3)のように表される。

$$
\begin{aligned}
\dot{\theta}_{err} &= 2\omega_m \delta \cos(2\omega_m t) = \omega_d \delta \cos(2\omega_m t)

    \ddot{\theta}_{err} &= -\omega_d^2 \theta_{err}
\end{aligned}
$$

次に、入力を$\omega_m$、出力を$\tau_s$としたときの状態空間モデルはを求める。なお、$\omega_d=2\omega_m$である。状態変数は、$\omega_L , \tau_s ,\theta_{err} , \dot{\theta}_{err}$である。

$$
\begin{aligned}
\mathbf{\dot{x}} &= \mathbf{Ax} + \mathbf{B}u

    y &= \mathbf{Cx}
\end{aligned}
$$

$$
\begin{aligned}
\frac{d}{dt}
\begin{bmatrix}
    \omega_L

    \tau_s

    \theta_{err}

    \dot{\theta}_{err}
\end{bmatrix}
=
\begin{bmatrix}
    -\dfrac{D_{Ln}}{J_{Ln}} & \dfrac{1}{J_{Ln}} & 0 & 0

    -K_{sn} & 0 & 0 & K_{sn}

    0 & 0 & 0 & 1

    0 & 0 & -\omega_d^2 & 0
\end{bmatrix}
\begin{bmatrix}
    \omega_L

    \tau_s

    \theta_{err}

    \dot{\theta}_{err}
\end{bmatrix}
+
\begin{bmatrix}
    0

    \dfrac{K_{sn}}{R_g}

    0

    0
\end{bmatrix}
\omega_m
\end{aligned}
$$

$$
\begin{aligned}
\tau_s =
  \begin{bmatrix}
    0 & 1 & 0 & 0
  \end{bmatrix}
  \begin{bmatrix}
    \omega_L

    \tau_s

    \theta_{err}

    \dot{\theta}_{err}
  \end{bmatrix}
\end{aligned}
$$

したがって、

$$
\begin{aligned}
\mathbf{A} &=
\begin{bmatrix}
    -\dfrac{D_{Ln}}{J_{Ln}} & \dfrac{1}{J_{Ln}} & 0 & 0

    -K_{sn} & 0 & 0 & K_{sn}

    0 & 0 & 0 & 1

    0 & 0 & -\omega_d^2 & 0
\end{bmatrix},

\mathbf{B} &=
\begin{bmatrix}
    0

    \dfrac{K_{sn}}{R_g}

    0

    0
\end{bmatrix},

\mathbf{C} &=
\begin{bmatrix}
    0 & 1 & 0 & 0
\end{bmatrix}
\end{aligned}
$$

次に、同一次元オブザーバーの設計を行う。オブザーバの極は重根配置とし、$(s+q)^4=0$との係数比較によってオブザーバーゲイン$\mathbf{k}$を求める

$$
\begin{aligned}
\mathbf{k} &=
  \begin{bmatrix}
    k_1

    k_2

    k_3

    k_4
  \end{bmatrix}
\end{aligned}
$$

$$
\begin{aligned}
k_1 &= \frac{
    -J_{Ln}^3 K_{sn} \omega_d^2 + J_{Ln}^4 q^4 - 4 D_{Ln} J_{Ln}^3 q^3 + 6 D_{Ln}^2 J_{Ln}^2 q^2 - 4 D_{Ln}^3 J_{Ln} q - D_{Ln}^2 J_{Ln} K_{sn} + D_{Ln}^4
}{
    J_{Ln}^4 K_{sn} \omega_d^2 + D_{Ln}^2 J_{Ln}^2 K_{sn}
}
[2ex]
k_2 &= \frac{4 J_{Ln} q - D_{Ln}}{J_{Ln}}
[2ex]
k_3 &= \frac{
    -4 J_{Ln}^2 q \omega_d^4 + D_{Ln} J_{Ln} \omega_d^4 + 4 J_{Ln}^2 q^3 \omega_d^2 - 6 D_{Ln} J_{Ln} q^2 \omega_d^2 + D_{Ln} J_{Ln} q^4
}{
    J_{Ln}^2 K_{sn} \omega_d^2 + D_{Ln}^2 K_{sn}
}
[2ex]
k_4 &= \frac{
    -J_{Ln}^2 \omega_d^4 - 6 J_{Ln}^2 q^2 \omega_d^2 + 4 D_{Ln} J_{Ln} q \omega_d^2 + J_{Ln}^2 q^4 - 4 D_{Ln} J_{Ln} q^3
}{
    J_{Ln}^2 K_{sn} \omega_d^2 + D_{Ln}^2 K_{sn}
}
\end{aligned}
$$

次に、オブザーバで推定した$\theta^{err}$から、補償電流$i_{cmp}$を算出するための伝達関数$T_m$を求める。
まず、Fig.の制御系全体の状態方程式は、入力を$i_{cmp},\dot{\theta}_{err}$、出力を$\tau_s$、状態変数を$\omega_m, \tau_s, \omega_l,\alpha_t,\omega_t$としたとき、

$$
\begin{aligned}
\frac{d}{dt}
  \begin{bmatrix}
    \omega_m

    \tau_s

    \omega_l

    \alpha_t

    \omega_t
  \end{bmatrix}
  =
  \begin{bmatrix}
    -\frac{D_{mn}\beta}{J_{mn}} & -\frac{\beta}{R_g J_{mn}} & -\frac{K_{p2}\beta K_{tn}}{J_{mn}} & 0 & \frac{\beta K_{tn}}{J_{mn}} & 0

    \frac{K_{sn}}{R_g} & 0 & 0 & -K_{sn} & 0 & 0

    0 & 0 & \frac{1}{J_{ln}} & 0 & -\frac{D_{ln}}{J_{ln}} & 0

    0 & 0 & 0 & -K_{p1} & 0 & 1

    0 & 0 & 0 & -K_{i} & 0 & 0
  \end{bmatrix}
  \begin{bmatrix}
    \omega_m

    \tau_s

    \omega_l

    \alpha_t

    \omega_t
  \end{bmatrix}
  +
  \begin{bmatrix}
    \frac{K_{tn}}{J_{mn}} & 0

    0 & -K_{sn}

    0 & 0

    0 & 0

    0 & 0
  \end{bmatrix}
  \begin{bmatrix}
    i_{cmp}

    \dot{\theta}_{err}
  \end{bmatrix}
\end{aligned}
$$

$$
\begin{aligned}
\tau_s =
  \begin{bmatrix}
    0 & 1 & 0 & 0 & 0
  \end{bmatrix}
  \begin{bmatrix}
    \omega_m

    \tau_s

    \omega_l

    \alpha_t

    \omega_t
  \end{bmatrix}
\end{aligned}
$$

したがって、

$$
\begin{aligned}
\mathbf{A} &=
\begin{bmatrix}
    -\frac{D_{mn}\beta}{J_{mn}} & -\frac{\beta}{R_g J_{mn}} & -\frac{K_{p2}\beta K_{tn}}{J_{mn}} & 0 & \frac{\beta K_{tn}}{J_{mn}} & 0

    \frac{K_{sn}}{R_g} & 0 & 0 & -K_{sn} & 0 & 0

    0 & 0 & \frac{1}{J_{ln}} & 0 & -\frac{D_{ln}}{J_{ln}} & 0

    0 & 0 & 0 & -K_{p1} & 0 & 1

    0 & 0 & 0 & -K_{i} & 0 & 0
\end{bmatrix},

\mathbf{B} &=
\begin{bmatrix}
    \frac{K_{tn}}{J_{mn}} & 0

    0 & -K_{sn}

    0 & 0

    0 & 0

    0 & 0
\end{bmatrix},

\mathbf{C} &=
\begin{bmatrix}
    0 & 1 & 0 & 0 & 0
\end{bmatrix}
\end{aligned}
$$

よって、式(18)～(20)より、伝達関数$T_m$は以下のように表される。

$$
\frac{i_{cmp}(s)}{\omega_{err}(s)} = -\frac{\dfrac{\tau_s(s)}{\omega_{err}(s)}}{\dfrac{\tau_s(s)}{i_{cmp}(s)}} = \frac{J_{mn}R_g s + \beta D_{mn} R_g}{K_{tn}}
$$

しかし、式(21)はプロパでないため、実装できない。そこで、$\omega_n$のLPFを用いて、プロパに変換する。

$$
T_m(s) = -\frac{J_{mn}R_g\omega_n s + \beta D_{mn} R_g \omega_n}{K_{tn} s + K_{tn} \omega_n}
$$

### シミュレーション
3.1項で得られた周期外乱オブザーバーを用いて、シミュレーションを行った。シミュレーションの結果をFig.に示す。

> [図] Simulation Results（wm_comp.eps, wl_comp.eps, taus_comp.eps, werr_comp.eps）

シュミレーション結果より、オブザーバーによって補償電流$i_{cmp}$が計算され、角度伝達誤差を抑制できていることがわかる。

(c)より、低速度域では、オブザーバーとの推定値に対してズレが生じている。これは、(d)に示すようにゼロ速度付近（$t=2.8～3.3$）において閾値（$\pm 35\ \mathrm{rad/s}$）を設け、その間は $\omega_d$ を固定値として計算のみを行い、補償電流の注入は行わないようにしているためである。
オブザーバゲイン $k_3$(式14) は、分母に $\omega_d (\omega_d = 2\omega_m)$ を含んでおり、ゼロ速度付近においては、オブザーバゲインが無限大に大きくなるなど、制御が不安定となる可能性があるからである。

## 今後やること

- 非線形オブザーバーの勉強

## {付録：第3.2項シミュレーションのパラメータ}

> [表] Parameters.
```latex
\begin{tabular}{|c|c|}

項目 & 値

$K_t$ & 0.490 Nm/A

$J_m$ & $1.44 \times 10^{-4}$ kgm$^2$

$J_\ell$ & 0.155 kgm$^2$

$D_m$ & $9.80 \times 10^{-4}$ Nms/rad

$K_s$ & $1.26 \times 10^4$ Nm/rad

$R_g$ & 50.0

$\beta$ & 940

$K_i$ & 31.7

$K_{p1}$ & 0.625

$K_{p2}$ & -0.0278

$K_p1$ & 0.625

$K_p2$ & -0.0278

$\omega_n$ & 10000

\end{tabular}
```

## {付録：勉強内容まとめ}
勉強した内容を以下にまとめる。
\includepdf[pages=-]{a.pdf}

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
