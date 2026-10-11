---
date: 2026-08-05
tags: [週次, MoonLifter]
source: 週報LaTeX 260805/Report_Template.tex
report_no: 39
aliases: [No.39, 報告書No.39, 2026-08-05]
---
# 報告会No.39(2026-08-05)

前: [[報告会No.38]] / 次: [[報告会No.40]] / [[週報_索引]]

## 前回の報告

- Simlinkモデルの作成
- 検証
- 荷重について

## 今回の報告項目

- 荷重について
- 滑車軸受けの粘性$D_l$を考慮した状態方程式の立式
- 滑車の慣性モーメント$J_l$と粘性$D_m, D_l$の同定
- Simulinkモデルの作成

## 荷重について

## 滑車軸受けの粘性$D_l$を考慮した状態方程式の立式
MoonLifterの制御対象とロードセルの位置関係を解く。

> [図] 制御対象とセンサーの位置関係（MoonLifter_sensor.png）

以前報告した内容から$D_l$を考慮することによる変更点を述べる。

滑車の回転運動の運動方程式Aは、
以前は

$$
J_l(\alpha_l + \alpha_b) = \tau_s - r f_l
$$

であったが、$D_l$を考慮すると
軸受粘性による抵抗トルク $-D_l\,\omega_l$。軸受の支持フレームは筐体側に固定されているので,粘性は筐体に対する**相対**角速度 $\omega_l$ に比例する。

$$
\boxed{\;J_l(\alpha_l + \alpha_b) = \tau_s - r f_l - D_l\,\omega_l\;}
$$

滑車の回転運動の運動方程式Bは、
以前は

$$
J_b\,\alpha_b = \tau_b - K_t i_q + D_m\omega_m - \Bigl(1 - \frac{1}{\Rg}\Bigr)\tau_s
$$

であったが、$D_l$を考慮すると

$$
\boxed{\;J_b\,\alpha_b = \tau_b - K_t i_q + D_m\omega_m + D_l\omega_l - \Bigl(1 - \frac{1}{\Rg}\Bigr)\tau_s\;}
$$

$\dot\omega_b$(ステータ筐体)の導出は、
式を $\alpha_b = \dot\omega_b$ について解くだけである:

$$
\dot\omega_b
= \frac{1}{J_b}\tau_b - \frac{K_t}{J_b}i_q^{ref} + \frac{D_m}{J_b}\omega_m + \frac{D_l}{J_b}\omega_l
- \frac{1}{J_b}\Bigl(1 - \frac{1}{\Rg}\Bigr)\tau_s
$$

ここで

$$
e_0 \equiv -\frac{1}{J_b}\Bigl(1-\frac{1}{\Rg}\Bigr) = -\frac{\Rg - 1}{J_b \Rg}
$$

と定義すると

$$
\dot\omega_b = e_0\,\tau_s + \frac{D_l}{J_b}\omega_l + \frac{D_m}{J_b}\omega_m + \frac{1}{J_b}\tau_b - \frac{K_t}{J_b}i_q^{ref}
$$

と書ける。

$\dot v_f$ と $\dot\omega_l$ の連立

$$
\underbrace{
\begin{bmatrix}
m_b + m_l & -m_l r

-m_l r & J_l + m_l r^2
\end{bmatrix}}_{\text{慣性行列}}
\begin{bmatrix}\dot v_f
 \dot\omega_l\end{bmatrix}
=
\begin{bmatrix}
R_1
 R_2
\end{bmatrix}
$$

$$
\begin{aligned}
R_1 &= (m_b + m_l)g - f_h - K_f x_f - D_f v_f + m_l r\,\dot\omega_b

R_2 &= \tau_s - D_l\omega_l + r f_h - m_l r g - (J_l + m_l r^2)\,\dot\omega_b
\end{aligned}
$$

$v_f$の導出は

$$
\boxed{\;
\dot v_f = -\frac{K_f(J_l + m_l r^2)}{\Mdef}\,x_f
- \frac{D_f(J_l + m_l r^2)}{\Mdef}\,v_f
- \frac{m_l r D_l}{\Mdef}\,\omega_l
+ \frac{m_l r}{\Mdef}\,\tau_s
- \frac{J_l}{\Mdef}\,f_h
+ g \;}
$$

$\dot\omega_l$の導出は

$$
\begin{aligned}
\dot\omega_l
&= -\frac{K_f m_l r}{\Mdef}x_f - \frac{D_f m_l r}{\Mdef}v_f
- \frac{(m_b + m_l)D_l}{\Mdef}\omega_l
+ \frac{m_b + m_l}{\Mdef}\tau_s + \frac{m_b r}{\Mdef}f_h
- \Bigl[e_0\tau_s + \frac{D_l}{J_b}\omega_l + \frac{D_m}{J_b}\omega_m + \frac{1}{J_b}\tau_b - \frac{K_t}{J_b}i_q^{ref}\Bigr]
\notag
[0.3em]
&= -\frac{K_f m_l r}{\Mdef}x_f - \frac{D_f m_l r}{\Mdef}v_f
- \underbrace{\Bigl(\frac{m_b + m_l}{\Mdef} + \frac{1}{J_b}\Bigr)}_{\displaystyle \equiv\, b_0}D_l\,\omega_l
+ \underbrace{\Bigl(\frac{m_b + m_l}{\Mdef} - e_0\Bigr)}_{\displaystyle \equiv\, a_{34}}\tau_s
- \frac{D_m}{J_b}\omega_m - \frac{1}{J_b}\tau_b + \frac{K_t}{J_b}i_q^{ref} + \frac{m_b r}{\Mdef}f_h
\end{aligned}
$$

ここで

$$
\boxed{\;a_{34} \equiv \frac{m_b + m_l}{\Mdef} + \frac{\Rg - 1}{J_b \Rg}\;}
$$

$$
\boxed{\;b_0 \equiv \frac{m_b + m_l}{\Mdef} + \frac{1}{J_b}\;} = a_{34} + \frac{1}{J_b \Rg}
$$

と定義しておく

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
