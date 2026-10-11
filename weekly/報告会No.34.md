---
date: 2026-07-01
tags: [週次, MoonLifter]
source: 週報LaTeX 260701/Report_Template.tex
report_no: 34
aliases: [No.34, 報告書No.34, 2026-07-01]
---
# 報告会No.34(2026-07-01)

前: [[報告会No.33]] / 次: [[報告会No.35]] / [[週報_索引]]

## 前回の報告

- 共同研究MTの振り返り
- 制御対象とロードセルの位置関係(MoonLifter)
- FRAの実施

## 今回の報告項目

- 無負荷のFRA結果
- 荷重ありのFRA結果
- 状態方程式の導出

## 無負荷のFRA結果
1～100[Hz]の周波数で行った。各周波数ごとに10周期を測定した。q軸電流指令値は$i_q = 1.5[A]$で動作させた。

> [図] 無負荷：周波数、電流指令値、回転速度（DATA2_ARCS.eps, DATA2_FRA.eps）

> [図] 無負荷：周波数、電流指令値、ロードセル（DATA2_ARCS_roadsell.eps, DATA2_FRA_roadsell.eps）

## 荷重ありのFRA結果
5[Kg]の荷重を用いてFRAをとった。1～100[Hz]の周波数で行った。各周波数ごとに5周期を測定した。q軸電流指令値は$i_q = 2.0[A]$で動作させた。

> [図] 荷重5[Kg]：周波数、電流指令値、回転速度（FRA_kajyuuari_arcs_v.eps, FRA_kajyuuari_v.eps）

> [図] 荷重5[Kg]：周波数、電流指令値、ロードセル（FRA_kajyuuari_arcs.eps, FRA_kajyuuari_roadsell.eps）

## 状態方程式の導出

> [図] 制御対象とロードセルの位置関係（MoonLifter_sensor.png）

### 状態変数、入力変数、出力変数
まず、運動方程式を立式する前段階として、状態変数と入力変数と出力変数について考えた。

天井支持部分の振動も考慮した状態方程式を作りたいので、$K_f,D_f$を追加した。
なお、$K_f,D_f$は並進自由度であり上下方向である。
ロードセルの変位を$x_f$とすると、MoonLifter本体の上下変位となる。速度は$v_f$である。
状態方程式を以下のように定める。

$$
\mathbf{x}_{prop}
=
\begin{bmatrix}
x_f &
v_f &
\omega_{l} &
\tau_{s} &
\omega_{m} &
\tau_{b} &
\omega_{b}
\end{bmatrix}^{\mathrm T}
$$

人が荷重へ加える力を$f_h$とする。入力変数を以下のように定める。

$$
\mathbf{u}_{prop} =
\begin{bmatrix}
i_{q}^{ref} &
f_h
\end{bmatrix}^{\mathrm{T}}
$$

出力変数は、ロードセル$f$をフィードバックして制御するので、以下のように定義する。

$$
y_{prop} =
\begin{bmatrix}
f
\end{bmatrix}
$$

### 運動方程式の立式

#### (A)滑車の慣性

$$
J_{l} (\alpha_{l} + \alpha_{b}) = \tau_{s} - \tau_{l} = \tau_{s} - f_lr
$$

#### (B)ロータと歯車の回転運動

$$
J_{b} \alpha_{b} = \tau_{b} - K_{t} i_{q} + D_{m} \omega_{m} - \left(1 - \frac{1}{R_{g}}\right) \tau_{s}

$$

#### (C)モータと歯車の回転運動

$$
J_{m} (\alpha_{m} + \alpha_{b}) = K_{t} i_{q} - \frac{1}{R_{g}} \tau_{s} - D_{m} \omega_{m}

$$

#### (D)ねじれトルク$\tau_{s}$

$$
\tau_{s} = K_{s} \left(\frac{1}{R_{g}} \theta_{m} - \theta_{l}\right) + D_{s} \left(\frac{1}{R_{g}} \omega_{m} - \omega_{l}\right)

$$

#### (E)ねじれトルク$\tau_{b}$

$$
\tau_{b} = -K_{b}\theta_{b} - D_{b}\omega_{b}

$$

#### (F) 吊り荷の直線運動
荷重に作用する力は，上向きにチェーン張力 $f_l$ および人が荷重に加える力 $f_h$，下向きに重力 $m_lg$ である。
ニュートンの運動方程式より，

$$
f_l + f_h - m_l g = m_l \ddot{x}_l
$$

となる。吊り荷の絶対変位は，

$$
x_l = x_f + r\theta_{l,\mathrm{abs}}
$$

ここで，

$$
\theta_{l,\mathrm{abs}}=\theta_l+\theta_b
$$

であることから，

$$
x_l=x_f+r(\theta_l+\theta_b)
$$

となる。これを2回微分すると，

$$
\ddot{x}_l=\ddot{x}_f+r(\alpha_l+\alpha_b)
$$

となる。したがって，式()より，

$$
m_l\left(\ddot{x}_f+r(\alpha_l+\alpha_b)\right) = f_l + f_h - m_l g
$$

#### (G) MoonLifter本体の直線運動
MoonLifter本体に作用する力は，上向きにロードセルが発生する反力 $f$，下向きにチェーン張力 $f_l$ および本体重量 $m_b g$ である。
なお，人が荷重に加える力 $f_h$ は荷重に対して作用する外力であり，MoonLifter本体には直接作用しない。
そのため，$f_h$ は本運動方程式には現れず，チェーン張力 $f_l$ を介して間接的にMoonLifter本体へ影響を与える。

したがって，ニュートンの運動方程式より，

$$
f - f_l - m_b g = m_b \ddot{x}_f
$$

となる。したがって，

$$
m_b \ddot{x}_f
=
f - f_l - m_b g
$$

#### (H) ロードセルの反力
ロードセル支持部を，ばね定数 $K_f$，粘性係数 $D_f$ を有するばね・ダンパ系としてモデル化する。
ロードセルが発生する反力 $f$ は

$$
f
=
K_f x_f
+
D_f \dot{x}_f
$$

となる。ここで，

$$
v_f=\dot{x}_f
$$

と定義すると，

$$
f = K_f x_f + D_f v_f
$$

となる。

#### (I)ロードセルの出力$f$
ロードセルの出力を$f$とする。
ロードセルは、荷重[kg]を測定しているのではなく力[N]（天井がMoonLifterを支える反力）を測定している。
ロードセルの出力$f$は筐体重量とチェーンの張力の和である。

MoonLifter本体質量を $m_b$ とすると，本体重量は$m_b g$である。

ロードセルの出力$f$は、

$$
f = m_b g + m_b \ddot{x}_f + f_l
$$

となる。次に、チェーンの張力$f_l$は、吊り荷重の力のつり合いから求めることができる。

$$
m_l \ddot{x}_l = f_l + f_h - m_l g
$$

である。ここで、(F)節で導出した吊り荷の絶対変位の関係

$$
x_l = x_f + r(\theta_l+\theta_b)
$$

を2回微分すると、

$$
\ddot{x}_l = \ddot{x}_f + r(\alpha_l+\alpha_b)
$$

となる。これを式()に代入すると、

$$
\begin{aligned}
m_l\left(\ddot{x}_f + r(\alpha_l+\alpha_b)\right) &= f_l + f_h - m_l g

\Leftrightarrow f_l &= m_l\left(\ddot{x}_f + r(\alpha_l+\alpha_b)\right) - f_h + m_l g
\end{aligned}
$$

を得る。したがって、式()を式()に代入すると、

$$
\begin{aligned}
f &= m_b g + m_b \ddot{x}_f + m_l\left(\ddot{x}_f + r(\alpha_l+\alpha_b)\right) - f_h + m_l g

\Leftrightarrow f &= (m_b + m_l) g + (m_b + m_l) \ddot{x}_f + m_l r(\alpha_l + \alpha_b) - f_h
\end{aligned}
$$

となる。

なお、式()は、(H)節の構成則 $f=K_fx_f+D_fv_f$ および状態方程式の $\dot v_f,\dot\omega_l,\dot\omega_b$ の解と代入して整合することを確認済みである（両式は厳密に一致する）。したがって、出力方程式としては、より簡潔な(H)式

$$
y = f = K_f x_f + D_f v_f
$$

を採用する。

### 運動方程式から状態方程式への導出

#### 状態変数の定義
状態変数を再掲する。

$$
x_{prop}
=
\begin{bmatrix}
x_f &
v_f &
\omega_{l} &
\tau_{s} &
\omega_{m} &
\tau_{b} &
\omega_{b}
\end{bmatrix}^{\mathrm T}
$$

したがって，状態方程式は

$$
\dot{x}_{prop}
=
\begin{bmatrix}
\dot{x}_f &
\dot{v}_f &
\dot{\omega}_{l} &
\dot{\tau}_{s} &
\dot{\omega}_{m} &
\dot{\tau}_{b} &
\dot{\omega}_{b}
\end{bmatrix}^{\mathrm T}
$$

を求めることで導出できる。

#### $x_{f}$ の微分
定義より、

$$
\dot{x}_f = v_f
$$

#### $v_{f}$ の微分
$v_f$の微分は、MoonLifter本体の並進運動方程式(H)と、吊り荷の並進運動方程式(F)を連立させることで求まる。

まず、(H)式より、

$$
m_b \dot{v}_f = f - f_l - m_b g
$$

である。ここで、$f$には(I)式（ロードセルの構成則）

$$
f = K_f x_f + D_f v_f
$$

を用いる。したがって、

$$
m_b \dot{v}_f = K_f x_f + D_f v_f - f_l - m_b g
$$

となる。

次に、$f_l$には(F)式（式()）

$$
f_l = m_l\left(\dot{v}_f + r(\dot\omega_l+\dot\omega_b)\right) - f_h + m_l g
$$

を用いる。式()を式()に代入すると、

$$
\begin{aligned}
m_b \dot{v}_f &= K_f x_f + D_f v_f - m_l\left(\dot{v}_f + r(\dot\omega_l+\dot\omega_b)\right) + f_h - m_l g - m_b g
\end{aligned}
$$

となる。$\dot v_f$を左辺にまとめると、

$$
(m_b+m_l)\dot{v}_f = K_f x_f + D_f v_f - m_l r\,\dot\omega_l - m_l r\,\dot\omega_b + f_h - (m_l+m_b) g
$$

を得る。ここで、$\dot\omega_b$は式()より既に閉じた形（$x_f,v_f$に依存しない）で求まっているが、$\dot\omega_l$は未知数のままである。したがって、式()は $\dot v_f$ と $\dot\omega_l$ を含む連立方程式の一つとなる（もう一つの式は次項で導出する）。

#### $\omega_{b}$ の微分
運動方程式(B)の

$$
J_{b}\alpha_{b}
=
\tau_{b}
-K_{t}i_{q}
+D_{m}\omega_{m}
-\left(
1-\frac{1}{R_g}
\right)\tau_{s}
$$

より，

$$
\dot{\omega}_{b}
=
\frac{1}{J_{b}}\tau_{b}
-\frac{K_{t}}{J_{b}}i_{q}
+\frac{D_{m}}{J_{b}}\omega_{m}
-\frac{1}{J_{b}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s}
$$

となる。

#### $\omega_{l}$ の微分
運動方程式(A)より、

$$
J_l(\alpha_l+\alpha_b) = \tau_s - \tau_l = \tau_s - f_l r
$$

であるから、

$$
\dot\omega_l = \frac{\tau_s - f_l r}{J_l} - \dot\omega_b
$$

となる。ここに、式()の$f_l$を代入すると、

$$
\begin{aligned}
\dot\omega_l &= \frac{\tau_s - r\left[m_l\left(\dot v_f + r(\dot\omega_l+\dot\omega_b)\right) - f_h + m_l g\right]}{J_l} - \dot\omega_b
\end{aligned}
$$

となる。展開して$\dot\omega_l$を左辺にまとめると、

$$
\left(1+\frac{m_lr^2}{J_l}\right)\dot\omega_l
= \frac{\tau_s}{J_l} - \frac{m_lr}{J_l}\dot v_f - \frac{m_lr^2}{J_l}\dot\omega_b - \dot\omega_b + \frac{r}{J_l}f_h - \frac{m_lrg}{J_l}
$$

を得る。式()と式()は、$\dot v_f$ と $\dot\omega_l$ を未知数とする連立一次方程式である。$\dot\omega_b$は式()の閉じた形を用いる。

ここで、

$$
M \equiv m_bm_lr^2 + J_l(m_l+m_b)
$$

とおいて連立方程式を解くと、
\begin{empheq}[box=\fbox]{align}
\dot v_f &= \frac{K_f(J_l+m_lr^2)}{M}x_f + \frac{D_f(J_l+m_lr^2)}{M}v_f - \frac{m_lr}{M}\tau_s + \frac{J_l}{M}f_h - g

[6pt]
\dot\omega_l &= -\frac{K_fm_lr}{M}x_f - \frac{D_fm_lr}{M}v_f + a_{34}\,\tau_s - \frac{D_m}{J_b}\omega_m - \frac{1}{J_b}\tau_b + \frac{K_t}{J_b}i_q^{ref} + \frac{m_br}{M}f_h

\end{empheq}
を得る。ただし、

$$
a_{34} = \frac{(R_g-1)m_bm_lr^2 + \big((J_l+J_b)R_g - J_l\big)(m_l+m_b)}{J_bR_g\,M}
$$

である。

なお，式()では，$\dot{\omega}_b$を代入して整理すると，$\omega_m$，$\tau_b$，および $i_q^{ref}$ に関する項は，$\dot{\omega}_b$から生じる寄与と，もともと式中に存在する対応する項が互いに打ち消し合う。
その結果，これらの係数は厳密にゼロとなる。
同様に，式()の重力項についても，同じ相殺により係数はゼロとなる。

#### $\omega_{m}$ の微分
運動方程式(C)の

$$
J_{m}
(\alpha_{m}+\alpha_{b})
=
K_{t}i_{q}
-\frac{1}{R_g}\tau_{s}
-D_{m}\omega_{m}
$$

より，

$$
\dot{\omega}_{m}
=
\frac{K_{t}}{J_{m}}i_{q}
-\frac{1}{J_{m}R_g}\tau_{s}
-\frac{D_{m}}{J_{m}}\omega_{m}
-\dot{\omega}_{b}
$$

となる。
ここで，式()より

$$
\dot{\omega}_{b}
=
\frac{1}{J_{b}}\tau_{b}
-\frac{K_{t}}{J_{b}}i_{q}
+\frac{D_{m}}{J_{b}}\omega_{m}
-\frac{1}{J_{b}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s}
$$

であるから，これを代入すると

$$
\dot{\omega}_{m}
=
\frac{K_{t}}{J_{m}}i_{q}
-\frac{1}{J_{m}R_g}\tau_{s}
-\frac{D_{m}}{J_{m}}\omega_{m}
-\left[
\frac{1}{J_{b}}\tau_{b}
-\frac{K_{t}}{J_{b}}i_{q}
+\frac{D_{m}}{J_{b}}\omega_{m}
-\frac{1}{J_{b}}
\left(
1-\frac{1}{R_g}
\right)\tau_{s}
\right]
$$

となる。
整理すると，

$$
\dot{\omega}_{m}
=
\left(
\frac{1}{J_{b}}
-\frac{1}{J_{b}R_g}
-\frac{1}{J_{m}R_g}
\right)\tau_{s}
-\frac{1}{J_{b}}\tau_{b}
-D_{m}
\left(
\frac{1}{J_{m}}
+
\frac{1}{J_{b}}
\right)\omega_{m}
+
K_{t}
\left(
\frac{1}{J_{m}}
+
\frac{1}{J_{b}}
\right)i_{q}
$$

を得る。

#### $\tau_{s}$ の微分
運動方程式(D)の

$$
\tau_s = K_s\left(\frac{\theta_m}{R_g}-\theta_l\right) + D_s\left(\frac{\omega_m}{R_g}-\omega_l\right)
$$

を時間微分すると、

$$
\dot\tau_s = K_s\left(\frac{\omega_m}{R_g}-\omega_l\right) + D_s\left(\frac{\dot\omega_m}{R_g}-\dot\omega_l\right)
$$

となる。ここで、$\dot\omega_m$は式()（$\omega_m$の微分節で導出した閉じた形）を、$\dot\omega_l$は式()（前項で完全な形に導出した式）を代入する。

整理すると、$\dot\tau_s$は状態変数と入力変数のみで閉じた形として次のように得られる。
\begin{empheq}[box=\fbox]{align}
\dot\tau_s = a_{41}x_f + a_{42}v_f - K_s\,\omega_l + a_{44}\tau_s + a_{45}\omega_m + a_{46}\tau_b + b_{41}i_q^{ref} + b_{42}f_h
\end{empheq}
ただし、

$$
\begin{aligned}
a_{41} &= \frac{D_sK_fm_lr}{M}, \qquad
a_{42} = \frac{D_fD_sm_lr}{M}, \qquad
b_{42} = -\frac{D_sm_br}{M}
[6pt]
a_{44} &= -\frac{(D_sJ_mR_g^2-2D_sJ_mR_g+D_sJ_m+D_sJ_b)m_bm_lr^2 + \big((D_sJ_l+D_sJ_b)J_mR_g^2-2D_sJ_lJ_mR_g+D_sJ_lJ_m+D_sJ_bJ_l\big)(m_l+m_b)}{J_bJ_mR_g^2\,M}
[6pt]
a_{45} &= \frac{K_s}{R_g} + D_sD_m\left(\frac{1}{J_b}-\frac{1}{J_bR_g}-\frac{1}{J_mR_g}\right), \qquad
a_{46} = \frac{D_s(R_g-1)}{J_bR_g}
[6pt]
b_{41} &= \frac{D_sK_t(J_b+J_m-J_mR_g)}{J_bJ_mR_g}
\end{aligned}
$$

である。

なお、$\omega_l$の係数が厳密に$-K_s$となることは、式()の比例項$K_s(\omega_m/R_g-\omega_l)$に由来するものであり、$\dot\omega_l$の微分項の置換操作の影響を受けないため妥当である。また、$a_{45},a_{46},b_{41}$は$x_f,v_f,f_h$との連成が生じない項であり、値は従来の(近似的な)導出結果と厳密に一致する。一方、$a_{41},a_{42},b_{42}$（$x_f,v_f,f_h$の項）および$a_{44}$の一部は、$\dot v_f,\dot\omega_l$が完全な形で解かれたことにより初めて導出された項である。

#### $\tau_{b}$ の微分
運動方程式(E)の

$$
\tau_{b}
=
-K_{b}\theta_{b}
-D_{b}\omega_{b}
$$

を時間微分すると，

$$
\dot{\tau}_{b}
=
-K_{b}\omega_{b}
-D_{b}\dot{\omega}_{b}
$$

となる。$\dot{\omega}_{b}$を代入すると、

$$
\begin{aligned}
\dot{\tau}_{b} &= -K_{b}\,\omega_{b} + D_{b}\frac{K_t}{J_{b}}\,i_q^{ref} - D_{b}\frac{D_m}{J_{b}}\,\omega_m + \frac{D_{b}}{J_{b}}\left(1-\frac{1}{R_g}\right)\tau_s - \frac{D_{b}}{J_{b}}\,\tau_{b}
\end{aligned}
$$

となる。

### 状態方程式
状態変数および入力を次のように定義する。

$$
\mathbf{x}_{prop} =
\begin{bmatrix}
x_f & v_f & \omega_l & \tau_s & \omega_m & \tau_b & \omega_b
\end{bmatrix}^{\mathrm{T}},
\qquad
\mathbf{u}_{prop} =
\begin{bmatrix}
i_{q}^{ref} & f_h
\end{bmatrix}^{\mathrm{T}}
$$

各状態の微分方程式は、5.3節より以下のように導出した。

$$
M \equiv m_bm_lr^2 + J_l(m_l+m_b)
$$

\begin{flalign}
&\dot{x}_f = v_f&&

[2ex]
&\dot v_f = \frac{K_f(J_l+m_lr^2)}{M}x_f + \frac{D_f(J_l+m_lr^2)}{M}v_f - \frac{m_lr}{M}\tau_s + \frac{J_l}{M}f_h - g&&

[2ex]
&\dot{\omega}_b = -\frac{K_t}{J_b}\,i_q^{ref} - \frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\tau_s + \frac{D_m}{J_b}\,\omega_m + \frac{1}{J_b}\,\tau_b&&

[2ex]
&\dot\omega_l = -\frac{K_fm_lr}{M}x_f - \frac{D_fm_lr}{M}v_f + a_{34}\,\tau_s - \frac{D_m}{J_b}\omega_m - \frac{1}{J_b}\tau_b + \frac{K_t}{J_b}i_q^{ref} + \frac{m_br}{M}f_h&&

[2ex]
&\dot{\omega}_m = \left(\frac{K_t}{J_m}+\frac{K_t}{J_b}\right) i_q^{ref} + \left[-\frac{1}{J_mR_g}+\frac{1}{J_b}\left(1-\frac{1}{R_g}\right)\right]\tau_s - \left(\frac{D_m}{J_m}+\frac{D_m}{J_b}\right)\omega_m - \frac{1}{J_b}\,\tau_b&&

[2ex]
&\dot{\tau}_b = \frac{D_bK_t}{J_b}\,i_q^{ref} + \frac{D_b}{J_b}\left(1-\frac{1}{R_g}\right)\tau_s - \frac{D_bD_m}{J_b}\,\omega_m - \frac{D_b}{J_b}\,\tau_b - K_b\,\omega_b&&

[2ex]
&\dot\tau_s = a_{41}x_f + a_{42}v_f - K_s\,\omega_l + a_{44}\tau_s + a_{45}\omega_m + a_{46}\tau_b + b_{41}i_q^{ref} + b_{42}f_h&&

\end{flalign}

ここで，式()の係数は，以下である。

$$
\begin{aligned}
a_{41} &= \frac{D_sK_fm_lr}{M}, \qquad
a_{42} = \frac{D_fD_sm_lr}{M}, \qquad
b_{42} = -\frac{D_sm_br}{M}
[6pt]
a_{44} &= -\frac{(D_sJ_mR_g^2-2D_sJ_mR_g+D_sJ_m+D_sJ_b)m_bm_lr^2 + \big((D_sJ_l+D_sJ_b)J_mR_g^2-2D_sJ_lJ_mR_g+D_sJ_lJ_m+D_sJ_bJ_l\big)(m_l+m_b)}{J_bJ_mR_g^2\,M}
[6pt]
a_{45} &= \frac{K_s}{R_g} + D_sD_m\left(\frac{1}{J_b}-\frac{1}{J_bR_g}-\frac{1}{J_mR_g}\right), \qquad
a_{46} = \frac{D_s(R_g-1)}{J_bR_g}
[6pt]
b_{41} &= \frac{D_sK_t(J_b+J_m-J_mR_g)}{J_bJ_mR_g}
\end{aligned}
$$

以上を行列形式

$$
\dot{\mathbf{x}}_{prop} = A\,\mathbf{x}_{prop} + B\,\mathbf{u}_{prop} + \mathbf{e}
$$

にまとめると，

#### $A$行列

$$
A =
\begin{bmatrix}
0 & 1 & 0 & 0 & 0 & 0 & 0
[6pt]
\dfrac{K_f(J_l+m_lr^2)}{M} & \dfrac{D_f(J_l+m_lr^2)}{M} & 0 & -\dfrac{m_lr}{M} & 0 & 0 & 0
[10pt]
-\dfrac{K_fm_lr}{M} & -\dfrac{D_fm_lr}{M} & 0 & a_{34} & -\dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0
[10pt]
a_{41} & a_{42} & -K_s & a_{44} & a_{45} & a_{46} & 0
[10pt]
0 & 0 & 0 & \dfrac{J_mR_g-J_m-J_b}{J_bJ_mR_g} & -D_m\!\left(\dfrac{1}{J_b}+\dfrac{1}{J_m}\right) & -\dfrac{1}{J_b} & 0
[10pt]
0 & 0 & 0 & \dfrac{D_b(R_g-1)}{J_bR_g} & -\dfrac{D_bD_m}{J_b} & -\dfrac{D_b}{J_b} & -K_b
[10pt]
0 & 0 & 0 & -\dfrac{R_g-1}{J_bR_g} & \dfrac{D_m}{J_b} & \dfrac{1}{J_b} & 0
\end{bmatrix}
$$

#### $B$行列

$$
B =
\begin{bmatrix}
0 & 0
[4pt]
0 & \dfrac{J_l}{M}
[10pt]
\dfrac{K_t}{J_b} & \dfrac{m_br}{M}
[10pt]
b_{41} & b_{42}
[10pt]
\dfrac{(J_m+J_b)K_t}{J_bJ_m} & 0
[10pt]
\dfrac{D_bK_t}{J_b} & 0
[10pt]
-\dfrac{K_t}{J_b} & 0
\end{bmatrix}
$$

#### 重力オフセットベクトル$\mathbf{e}$

$$
\mathbf{e} =
\begin{bmatrix}
0 & -g & 0 & 0 & 0 & 0 & 0
\end{bmatrix}^{\mathrm T}
$$

重力による影響は$v_f$の行のみに現れ、他の状態変数には現れない。

#### $A,B$の各係数
式(),()中の係数は次のとおりである。

$$
\begin{aligned}
a_{34} &= \frac{(R_g-1)m_bm_lr^2 + \big((J_l+J_b)R_g - J_l\big)(m_l+m_b)}{J_bR_g\,M}

[8pt]
a_{41} &= \frac{D_sK_fm_lr}{M}, \qquad
a_{42} = \frac{D_fD_sm_lr}{M}, \qquad
b_{42} = -\frac{D_sm_br}{M}

[8pt]
a_{44} &= -\frac{(D_sJ_mR_g^2-2D_sJ_mR_g+D_sJ_m+D_sJ_b)m_bm_lr^2 + \big((D_sJ_l+D_sJ_b)J_mR_g^2-2D_sJ_lJ_mR_g+D_sJ_lJ_m+D_sJ_bJ_l\big)(m_l+m_b)}{J_bJ_mR_g^2\,M}

[8pt]
a_{45} &= \frac{K_s}{R_g} + D_sD_m\left(\frac{1}{J_b}-\frac{1}{J_bR_g}-\frac{1}{J_mR_g}\right)

[8pt]
a_{46} &= \frac{D_s(R_g-1)}{J_bR_g}

[8pt]
b_{41} &= \frac{D_sK_t(J_b+J_m-J_mR_g)}{J_bJ_mR_g}
\end{aligned}
$$

#### 出力方程式
出力変数$y_{prop}=[f]$は、(I)式のロードセル構成則より、状態変数のみを用いて次のように表される。

$$
y_{prop} = C\,\mathbf{x}_{prop}, \qquad
C = \begin{bmatrix} K_f & D_f & 0 & 0 & 0 & 0 & 0 \end{bmatrix}
$$

なお、この出力方程式は、ニュートンの運動方程式から積み上げた式()（$(m_b+m_l)g$等を含む式）と代数的に厳密に一致することを確認済みであり、両者は互いに整合する。

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[FRA_30kg荷重の測定と共振反共振]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
