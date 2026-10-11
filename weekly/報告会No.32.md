---
date: 2026-06-17
tags: [週次, MoonLifter]
source: 週報LaTeX 260617/Report_Template.tex
report_no: 32
aliases: [No.32, 報告書No.32, 2026-06-17]
---
# 報告会No.32(2026-06-17)

前: [[報告会No.31]] / 次: [[報告会No.33]] / [[週報_索引]]

## 前回の報告

- 制御対象とロードセルの位置関係

## 今回の報告項目

- 制御対象とロードセルの位置関係(篠崎さん)
- 制御対象とロードセルの位置関係(MoonLifter)

## 制御対象とロードセルの位置関係(篠崎さん)
篠崎さんの卒業論文「剛体モード対称型3慣性系に基づく垂直多関節ロボットの負荷側加速度制御」
の図5.3における制御対象とロードセルの位置関係を解く。

> [図] 制御対象とロードセルの位置関係（sinozaki.png）

### 運動方程式の立式
運動方程式は、

$$
\begin{aligned}
J_{l3} (\alpha_{l3} + \alpha_{b2}) &= \tau_{s3} - \tau_{l3} \tag{5.1a}

J_{b2} \alpha_{b2} &= \tau_{b2} - K_{t3} i_{q3} + D_{m3} \omega_{m3} - \left(1 - \frac{1}{R_{g3}}\right) \tau_{s3} \tag{5.1b}

J_{m3} (\alpha_{m3} + \alpha_{b2}) &= K_{t3} i_{q3} - \frac{1}{R_{g3}} \tau_{s3} - D_{m3} \omega_{m3} \tag{5.1c}

\tau_{s3} &= K_{s3} \left(\frac{1}{R_{g3}} \theta_{m3} - \theta_{l3}\right) + D_{s3} \left(\frac{1}{R_{g3}} \omega_{m3} - \omega_{l3}\right) \tag{5.1d}

\tau_{b2} &= -K_{b2} \theta_{b2} - D_{b2} \omega_{b2} \tag{5.1e}
\end{aligned}
$$

### 運動方程式から状態方程式への導出

#### 状態変数の定義
状態変数を

$$
x_{prop}
=
\begin{bmatrix}
\omega_{l3} &
\tau_{s3} &
\omega_{m3} &
\tau_{b2} &
\omega_{b2}
\end{bmatrix}^{\mathrm T}
$$

と定義する。
したがって，状態方程式は

$$
\dot{x}_{prop}
=
\begin{bmatrix}
\dot{\omega}_{l3} &
\dot{\tau}_{s3} &
\dot{\omega}_{m3} &
\dot{\tau}_{b2} &
\dot{\omega}_{b2}
\end{bmatrix}^{\mathrm T}
$$

を求めることで導出できる。

#### $\omega_{b2}$ の微分
式(5.1b)の

$$
J_{b2}\alpha_{b2}
=
\tau_{b2}
-K_{t3}i_{q3}
+D_{m3}\omega_{m3}
-\left(
1-\frac{1}{R_g}
\right)\tau_{s3}
$$

より，

$$
\dot{\omega}_{b2}
=
\frac{1}{J_{b2}}\tau_{b2}
-\frac{K_{t3}}{J_{b2}}i_{q3}
+\frac{D_{m3}}{J_{b2}}\omega_{m3}
-\frac{1}{J_{b2}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s3}
$$

となる。

#### $\omega_{l3}$ の微分
式(5.1a)の

$$
J_{l3}(\alpha_{l3}+\alpha_{b2})
=
\tau_{s3}-\tau_l
$$

を変形して、

$$
\alpha_{l3}
=
\frac{\tau_{s3}-\tau_l}{J_{l3}}
-\alpha_{b2}
$$

となる。
ここで

$$
\alpha_{l3}
=
\dot{\omega}_{l3}
$$

であるため，

$$
\dot{\omega}_{l3}
=
\frac{\tau_{s3}}{J_{l3}}
-\frac{\tau_l}{J_{l3}}
-\dot{\omega}_{b2}
$$

を得る。式()を代入すると，

$$
\begin{aligned}
\dot{\omega}_{l3}
&=
\frac{\tau_{s3}}{J_{l3}}
-\frac{\tau_l}{J_{l3}}
-\left[
\frac{1}{J_{b2}}\tau_{b2}
-\frac{K_{t3}}{J_{b2}}i_{q3}
+\frac{D_{m3}}{J_{b2}}\omega_{m3}
-\frac{1}{J_{b2}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s3}
\right]

&=
\left(
\frac{1}{J_{l3}}
+\frac{1}{J_{b2}}
-\frac{1}{J_{b2}R_g}
\right)\tau_{s3}
-\frac{D_{m3}}{J_{b2}}\omega_{m3}
-\frac{1}{J_{b2}}\tau_{b2}
+\frac{K_{t3}}{J_{b2}}i_{q3}
-\frac{1}{J_{l3}}\tau_l
\end{aligned}
$$

となる。

#### $\tau_{s3}$ の微分
式(5.1d)

$$
\tau_{s3}
=
K_{s3}
\left(
\frac{\theta_{m3}}{R_g}
-\theta_{l3}
\right)
+
D_{s3}
\left(
\frac{\omega_{m3}}{R_g}
-\omega_{l3}
\right)
$$

を時間微分すると，

$$
\dot{\tau}_{s3}
=
K_{s3}
\left(
\frac{\omega_{m3}}{R_g}
-\omega_{l3}
\right)
+
D_{s3}
\left(
\frac{\dot{\omega}_{m3}}{R_g}
-\dot{\omega}_{l3}
\right)
$$

となる。
ここで，$\dot{\omega}_m,\ \dot{\omega}_l$を代入する。

$\dfrac{\dot{\omega}_m}{R_g}-\dot{\omega}_l$ の形を整理すると，

$$
\begin{aligned}
\frac{\dot{\omega}_m}{R_g}-\dot{\omega}_l
&= \frac{1}{R_g}\left(\frac{K_t}{J_m}+\frac{K_t}{J_b}\right) i_q - \frac{K_t}{J_b}\,i_q + \frac{1}{J_l}\,\tau_l
\notag
[1.5ex]
&\quad + \left[-\frac{D_m}{J_mR_g}-\frac{D_m}{J_bR_g}+\frac{D_m}{J_b}\right]\omega_m
\notag
[1.5ex]
&\quad + \left[-\frac{1}{J_mR_g^2}+\frac{1}{J_bR_g}\left(1-\frac{1}{R_g}\right)-\frac{1}{J_l}-\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]\tau_s
\notag
[1.5ex]
&\quad + \left[-\frac{1}{J_bR_g}+\frac{1}{J_b}\right]\tau_b
\end{aligned}
$$

したがって、 $\dot{\tau}_s$ をまとめると次のようになる。

$$
\begin{aligned}
\dot{\tau}_s &= b_{12}\,i_q^{ref} + a_{22}\,\tau_s + a_{23}\,\omega_m + a_{24}\,\tau_b - K_s\,\omega_l
\end{aligned}
$$

ただし，

$$
\begin{aligned}
a_{22} &= D_s\left[-\frac{1}{J_mR_g^2}+\frac{1}{J_bR_g}\left(1-\frac{1}{R_g}\right)-\frac{1}{J_l}-\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]

[2ex]
a_{23} &= \frac{K_s}{R_g} + D_s\left[-\frac{D_m}{J_mR_g}-\frac{D_m}{J_bR_g}+\frac{D_m}{J_b}\right]

[2ex]
a_{24} &= D_s\left[-\frac{1}{J_bR_g}+\frac{1}{J_b}\right]

[2ex]
b_{12} &= D_s\left[\frac{1}{R_g}\left(\frac{K_t}{J_m}+\frac{K_t}{J_b}\right)-\frac{K_t}{J_b}\right]
\end{aligned}
$$

である。

#### $\omega_{m3}$ の微分
式(5.1c)

$$
J_{m3}
(\alpha_{m3}+\alpha_{b2})
=
K_{t3}i_{q3}
-\frac{1}{R_g}\tau_{s3}
-D_{m3}\omega_{m3}
$$

より，

$$
\dot{\omega}_{m3}
=
\frac{K_{t3}}{J_{m3}}i_{q3}
-\frac{1}{J_{m3}R_g}\tau_{s3}
-\frac{D_{m3}}{J_{m3}}\omega_{m3}
-\dot{\omega}_{b2}
$$

となる。
ここで，式(5.1b)より

$$
\dot{\omega}_{b2}
=
\frac{1}{J_{b2}}\tau_{b2}
-\frac{K_{t3}}{J_{b2}}i_{q3}
+\frac{D_{m3}}{J_{b2}}\omega_{m3}
-\frac{1}{J_{b2}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s3}
$$

であるから，これを代入すると

$$
\begin{aligned}
\dot{\omega}_{m3}
&=
\frac{K_{t3}}{J_{m3}}i_{q3}
-\frac{1}{J_{m3}R_g}\tau_{s3}
-\frac{D_{m3}}{J_{m3}}\omega_{m3}

&\quad
-\left[
\frac{1}{J_{b2}}\tau_{b2}
-\frac{K_{t3}}{J_{b2}}i_{q3}
+\frac{D_{m3}}{J_{b2}}\omega_{m3}
-\frac{1}{J_{b2}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s3}
\right]
\end{aligned}
$$

となる。
整理すると，

$$
\begin{aligned}
\dot{\omega}_{m3}
&=
\left(
\frac{1}{J_{b2}}
-\frac{1}{J_{b2}R_g}
-\frac{1}{J_{m3}R_g}
\right)\tau_{s3}
-\frac{1}{J_{b2}}\tau_{b2}

&\quad
-D_{m3}
\left(
\frac{1}{J_{m3}}
+
\frac{1}{J_{b2}}
\right)\omega_{m3}
+
K_{t3}
\left(
\frac{1}{J_{m3}}
+
\frac{1}{J_{b2}}
\right)i_{q3}
\end{aligned}
$$

を得る。

#### $\tau_{b2}$ の微分
式(5.1e)

$$
\tau_{b2}
=
-K_{b2}\theta_{b2}
-D_{b2}\omega_{b2}
$$

を時間微分すると，

$$
\dot{\tau}_{b2}
=
-K_{b2}\omega_{b2}
-D_{b2}\dot{\omega}_{b2}
$$

となる。$\dot{\omega}_{b2}$を代入すると、

$$
\begin{aligned}
\dot{\tau}_{b2} &= -K_{b2}\,\omega_{b2} + D_{b2}\frac{K_t}{J_{b2}}\,i_q^{ref} - D_{b2}\frac{D_m}{J_{b2}}\,\omega_m + \frac{D_{b2}}{J_{b2}}\left(1-\frac{1}{R_g}\right)\tau_s - \frac{D_{b2}}{J_{b2}}\,\tau_{b2}
\end{aligned}
$$

となる。

#### 状態方程式
状態変数および入力を次のように定義する。

$$
\mathbf{x}_{prop} =
\begin{bmatrix}
\omega_{l3} & \tau_{s3} & \omega_{m3} & \tau_{b2} & \omega_{b2}
\end{bmatrix}^{\mathrm{T}},
\qquad
\mathbf{u}_{prop} =
\begin{bmatrix}
i_{q}^{ref} & \tau_l
\end{bmatrix}^{\mathrm{T}}
$$

状態方程式は、

$$
\renewcommand{\arraystretch}{2.2}
\dot{\mathbf{x}}_{prop} =
\begin{bmatrix}
\dot{\omega}_{l3}

\dot{\tau}_{s3}

\dot{\omega}_{m3}

\dot{\tau}_{b2}

\dot{\omega}_{b2}
\end{bmatrix}
=
\underbrace{
\begin{bmatrix}
0 & \dfrac{1}{J_{l3}}+\dfrac{1}{J_{b2}}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_{m3}}{J_{b2}} & -\dfrac{1}{J_{b2}} & 0

-K_{s3} & a_{22} & a_{23} & a_{24} & 0

0 & -\dfrac{1}{J_{m3}R_g}+\dfrac{1}{J_{b2}}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_{m3}}{J_{m3}}-\dfrac{D_{m3}}{J_{b2}} & -\dfrac{1}{J_{b2}} & 0

0 & \dfrac{D_{b2}}{J_{b2}}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_{b2}D_{m3}}{J_{b2}} & -\dfrac{D_{b2}}{J_{b2}} & -K_{b2}

0 & -\dfrac{1}{J_{b2}}\!\left(1-\dfrac{1}{R_g}\right) & \dfrac{D_{m3}}{J_{b2}} & \dfrac{1}{J_{b2}} & 0
\end{bmatrix}
}_{A}
\begin{bmatrix}
\omega_{l3}

\tau_{s3}

\omega_{m3}

\tau_{b2}

\omega_{b2}
\end{bmatrix}
+
\underbrace{
\begin{bmatrix}
\dfrac{K_t}{J_{b2}} & -\dfrac{1}{J_{l3}}

b_{12} & 0

\dfrac{K_t}{J_{m3}}+\dfrac{K_t}{J_{b2}} & 0

\dfrac{D_{b2}K_t}{J_{b2}} & 0

-\dfrac{K_t}{J_{b2}} & 0
\end{bmatrix}
}_{B}
\begin{bmatrix}
i_q^{ref}

\tau_l
\end{bmatrix}
$$

$$
\begin{aligned}
a_{22} &= D_s\left[-\frac{1}{J_{m3}R_g^2}+\frac{1}{J_{b2}R_g}\left(1-\frac{1}{R_g}\right)-\frac{1}{J_{l3}}-\frac{1}{J_{b2}}\left(1-\frac{1}{R_g}\right)\right]

[2ex]
a_{23} &= \frac{K_{s3}}{R_g} + D_s\left[-\frac{D_{m3}}{J_{m3}R_g}-\frac{D_{m3}}{J_{b2}R_g}+\frac{D_{m3}}{J_{b2}}\right]

[2ex]
a_{24} &= D_s\left[-\frac{1}{J_{b2}R_g}+\frac{1}{J_{b2}}\right]

[2ex]
b_{12} &= D_s\left[\frac{1}{R_g}\left(\frac{K_t}{J_{m3}}+\frac{K_t}{J_{b2}}\right)-\frac{K_t}{J_{b2}}\right]
\end{aligned}
$$

## 制御対象とロードセルの位置関係(MoonLifter)
MoonLifterの制御対象とロードセルの位置関係を解く。

> [図] 制御対象とロードセルの位置関係（MoonLifter.png）

### 運動方程式の立式
図より、回転運動(ロータ、ステータ、減速機、滑車)と直線運動（荷重）の2種類の力学が存在していることが分かる。

荷重の直線運動について、滑車の半径を$r$、回転角度を$\theta_l$とすると、荷重の上下位置$x_l$は、

$$
x_l = r \theta_l
$$

となる。したがって、荷重側の運動は$\theta_l$で表せれる。

#### (A)吊り荷重$m_l$の直線運動
働く力は、重力$m_l g$と、チェーンの張力$T$である。

$$
m_l \ddot{x}_l = T - m_l g
$$

#### (B)滑車の慣性

$$
J_{l} (\alpha_{l} + \alpha_{b}) = \tau_{s} - \tau_{l} = \tau_{s} - Tr
$$

チェーンの張力$T$は、式()から求めることができる。

$$
\begin{aligned}
m_l \ddot{x}_l &= T - m_l g

  m_l r\ddot{\theta}_{l,abs} &= T - m_l g

  m_l r\alpha_{l,abs} &= T - m_l g
\end{aligned}
$$

$\alpha_{l,abs}$は、絶対角度であるので、$\alpha_{l,abs} = \alpha_l + \alpha_b$である。

$$
\begin{aligned}
m_l r(\alpha_l + \alpha_b) &= T - m_l g

  \Leftrightarrow T &= m_l r(\alpha_l + \alpha_b) + m_l g
\end{aligned}
$$

したがって、式()に$T$を代入すると、

$$
\begin{aligned}
J_{l} (\alpha_{l} + \alpha_{b}) &= \tau_{s} - r(m_l r(\alpha_l + \alpha_b) + m_l g)

  J_{l} (\alpha_{l} + \alpha_{b}) &= \tau_{s} - r m_l r^2 (\alpha_l + \alpha_b) - r m_l g

  J_{l} (\alpha_{l} + \alpha_{b}) + r m_l r^2 (\alpha_l + \alpha_b) &= \tau_{s}  - r m_l g

  (J_{l} + m_l r^2) (\alpha_{l} + \alpha_{b}) &= \tau_{s}  - r m_l g
\end{aligned}
$$

となる。荷重にも慣性があり、滑車が加速するとそれに応じた慣性抵抗が返ってくることが分かる。

そこで、滑車の慣性と荷重の慣性を合わせて、

$$
J_{l}^{\text{eq}} = J_{l} + m_l r^2
$$

と定義すると、

$$
J_{l}^{\text{eq}} (\alpha_{l} + \alpha_{b}) = \tau_{s}  - r m_l g
$$

となり、$\tau_{l} \approx m_l g r$として外乱項とみなすことができる。

#### (C)ロータと歯車の回転運動

$$
J_{b} \alpha_{b} = \tau_{b} - K_{t} i_{q} + D_{m} \omega_{m} - \left(1 - \frac{1}{R_{g}}\right) \tau_{s}

$$

#### (D)モータと歯車の回転運動

$$
J_{m} (\alpha_{m} + \alpha_{b}) = K_{t} i_{q} - \frac{1}{R_{g}} \tau_{s} - D_{m} \omega_{m}

$$

#### (E)ねじれトルク$\tau_{s}$

$$
\tau_{s} = K_{s} \left(\frac{1}{R_{g}} \theta_{m} - \theta_{l}\right) + D_{s} \left(\frac{1}{R_{g}} \omega_{m} - \omega_{l}\right)

$$

#### (F)ねじれトルク$\tau_{b}$

$$
\tau_{b} = -K_{f}\theta_{b} - D_{f}\omega_{b}

$$

#### (G)ロードセルの出力$F$
ロードセルの出力を$F$とする。
ロードセルは、荷重[kg]を測定しているのではなく力[N]（天井がMoonLifterを支える反力）を測定している。
ロードセルの出力$F$は筐体重量とチェーンの張力の和である。

MoonLifter本体質量を $m_b$ とすると，本体重量は$m_b g$である。

ロードセルの出力$F$は、

$$
F = m_b g + T
$$

となる。次にチェーンの張力$T$は、式(34)である。したがって、

$$
\begin{aligned}
F &= m_b g + T = m_b g + m_l r(\alpha_l + \alpha_b) + m_l g

  \Leftrightarrow F &= (m_b + m_l) g + m_l r(\alpha_l + \alpha_b)
\end{aligned}
$$

となる。

### 状態方程式
状態変数および入力を次のように定義する。

$$
\mathbf{x}_{prop} =
\begin{bmatrix}
\omega_l & \tau_s & \omega_m & \tau_b & \omega_b
\end{bmatrix}^{\mathrm{T}},
\qquad
\mathbf{u}_{prop} =
\begin{bmatrix}
i_{q}^{ref} & \tau_l
\end{bmatrix}^{\mathrm{T}}
$$

各状態の微分方程式は，運動方程式(B)(C)(D)(E)(F)より以下のように導出される。

$$
\begin{aligned}
\dot{\omega}_b &= -\frac{K_t}{J_b}\,i_q^{ref} - \frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\tau_s + \frac{D_m}{J_b}\,\omega_m + \frac{1}{J_b}\,\tau_b

[2ex]
\dot{\omega}_l &= \frac{K_t}{J_b}\,i_q^{ref} + \left[\frac{1}{J_l}+\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]\tau_s - \frac{D_m}{J_b}\,\omega_m - \frac{1}{J_b}\,\tau_b - \frac{1}{J_l}\,\tau_l

[2ex]
\dot{\omega}_m &= \left(\frac{K_t}{J_m}+\frac{K_t}{J_b}\right) i_q^{ref} + \left[-\frac{1}{J_mR_g}+\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]\tau_s - \left(\frac{D_m}{J_m}+\frac{D_m}{J_b}\right)\omega_m - \frac{1}{J_b}\,\tau_b

[2ex]
\dot{\tau}_b &= \frac{D_fK_t}{J_b}\,i_q^{ref} + \frac{D_f}{J_b}\left(1-\frac{1}{R_g}\right)\tau_s - \frac{D_fD_m}{J_b}\,\omega_m - \frac{D_f}{J_b}\,\tau_b - K_f\,\omega_b

[2ex]
\dot{\tau}_s &= b_{12}\,i_q^{ref} + a_{22}\,\tau_s + a_{23}\,\omega_m + a_{24}\,\tau_b - K_s\,\omega_l
\end{aligned}
$$

ここで，式()の係数は，式(E)を時間微分し，式()()を代入して得られる。

$$
\begin{aligned}
a_{22} &= D_s\left[-\frac{1}{J_mR_g^2}+\frac{1}{J_bR_g}\left(1-\frac{1}{R_g}\right)-\frac{1}{J_l}-\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]

[2ex]
a_{23} &= \frac{K_s}{R_g} + D_s\left[-\frac{D_m}{J_mR_g}-\frac{D_m}{J_bR_g}+\frac{D_m}{J_b}\right]

[2ex]
a_{24} &= D_s\left[-\frac{1}{J_bR_g}+\frac{1}{J_b}\right]

[2ex]
b_{12} &= D_s\left[\frac{1}{R_g}\left(\frac{K_t}{J_m}+\frac{K_t}{J_b}\right)-\frac{K_t}{J_b}\right]
\end{aligned}
$$

以上を行列形式 $\dot{\mathbf{x}}_{prop}=A\,\mathbf{x}_{prop}+B\,\mathbf{u}_{prop}$ にまとめると，

$$
\renewcommand{\arraystretch}{2.2}
\dot{\mathbf{x}}_{prop} =
\begin{bmatrix}
\dot{\omega}_l

\dot{\tau}_s

\dot{\omega}_m

\dot{\tau}_b

\dot{\omega}_b
\end{bmatrix}
=
\underbrace{
\begin{bmatrix}
0 & \dfrac{1}{J_l}+\dfrac{1}{J_b}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0

-K_s & a_{22} & a_{23} & a_{24} & 0

0 & -\dfrac{1}{J_mR_g}+\dfrac{1}{J_b}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_m}{J_m}-\dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0

0 & \dfrac{D_f}{J_b}\!\left(1-\dfrac{1}{R_g}\right) & -\dfrac{D_fD_m}{J_b} & -\dfrac{D_f}{J_b} & -K_f

0 & -\dfrac{1}{J_b}\!\left(1-\dfrac{1}{R_g}\right) & \dfrac{D_m}{J_b} & \dfrac{1}{J_b} & 0
\end{bmatrix}
}_{A}
\begin{bmatrix}
\omega_l

\tau_s

\omega_m

\tau_b

\omega_b
\end{bmatrix}
+
\underbrace{
\begin{bmatrix}
\dfrac{K_t}{J_b} & -\dfrac{1}{J_l}

b_{12} & 0

\dfrac{K_t}{J_m}+\dfrac{K_t}{J_b} & 0

\dfrac{D_fK_t}{J_b} & 0

-\dfrac{K_t}{J_b} & 0
\end{bmatrix}
}_{B}
\begin{bmatrix}
i_q^{ref}

\tau_l
\end{bmatrix}
$$

### 出力方程式
ロードセルの出力$F$は，式()より

$$
F = (m_b + m_l) g + m_l r (\dot{\omega}_l + \dot{\omega}_b)
$$

となる。ここで，$\dot{\omega}_l$と$\dot{\omega}_b$をそれぞれ状態方程式の対応行から代入すると，

$$
\dot{\omega}_l + \dot{\omega}_b = \frac{1}{J_l}\tau_s - \frac{1}{J_l}\tau_l
$$

となり，$\omega_m,\ \tau_b$ に関する項は相殺される。したがって，ロードセル出力$F$は

$$
F = (m_b + m_l) g + \frac{m_l r}{J_l}\tau_s - \frac{m_l r}{J_l}\tau_l
$$

と簡潔に表される。これを状態方程式の出力形式 $y = Cx + Du$ で表すと，

$$
F =
\begin{bmatrix}
0 & \dfrac{m_l r}{J_l} & 0 & 0 & 0
\end{bmatrix}
\begin{bmatrix}
\omega_l
 \tau_s
 \omega_m
 \tau_b
 \omega_b
\end{bmatrix}
+
\begin{bmatrix}
0 & -\dfrac{m_l r}{J_l}
\end{bmatrix}
\begin{bmatrix}
i_q^{ref}
 \tau_l
\end{bmatrix}
+ (m_b + m_l) g
$$

すなわち，

$$
C_F =
\begin{bmatrix}
0 & \dfrac{m_l r}{J_l} & 0 & 0 & 0
\end{bmatrix},
\qquad
D_F =
\begin{bmatrix}
0 & -\dfrac{m_l r}{J_l}
\end{bmatrix}
$$

であり，$F$は$\tau_s$と$\tau_l$のみに依存し，$\tau_b,\ \omega_b$には依存しないことが分かる。

<!--links-->
## 関連ノート
- [[MoonLifter8次モデルとSimulink実装のメモ]]
