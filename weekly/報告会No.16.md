---
date: 2025-08-07
tags: [週次, MoonLifter]
source: 週報LaTeX 250807/Report_Template.tex
report_no: 16
aliases: [No.16, 報告書No.16, 2025-08-07]
---
# 報告会No.16(2025-08-07)

前: [[報告会No.15]] / 次: [[報告会No.17]] / [[週報_索引]]

## 前回の報告

- なし

## 今回の報告項目

- 円盤実機のデータ取得
- １次外乱オブザーバの設計
- Nidec行ってきた

## 円盤実機のデータ取得
円盤実機を0.2{A}の電流制御で動かし、$\omega_m$と$\tau_s$のデータを取得した。

## １次外乱オブザーバの設計
Fig.に示す2慣性系のブロック線図を用いて、1次外乱オブザーバを設計した。

> [図] 2慣性系のブロック線図（a.png）

入力を$\i_q$、出力を$\tau_s$としたときの状態空間モデルはを求める。状態変数は、$\tau_s ,\omega_l , \omega_{err} , \dot{\omega}_{err}$である。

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
    \tau_s

    \omega_l

    \omega_{err}

    \dot{\omega}_{err}
\end{bmatrix}
=
\begin{bmatrix}
    -\dfrac{D_{s}}{J_{l}} & -K_s+\dfrac{D_sD_l}{J_{l}} & K_s & 0

    \dfrac{1}{J_{l}} & -\dfrac{D_l}{J_{l}} & 0 & 0

    0 & 0 & 0 & 1

    0 & 0 & 0 & 0
\end{bmatrix}
\begin{bmatrix}
    \tau_s

    \omega_l

    \omega_{err}

    \dot{\omega}_{err}
\end{bmatrix}
+
\begin{bmatrix}
    \dfrac{K_{t}D_{s}}{J_{m}R_{g}} & \dfrac{K_{s}}{R_g}-\dfrac{D_{m}D_{s}}{J_{m}R_{g}}

    0&0

    0&0

    0&0
\end{bmatrix}
\begin{bmatrix}
  i_q

  \omega_m
\end{bmatrix}
\end{aligned}
$$

$$
\begin{aligned}
\tau_s =
  \begin{bmatrix}
    1 & 0 & 0 & 0
  \end{bmatrix}
  \begin{bmatrix}
    \tau_s

    \omega_l

    \omega_{err}

    \dot{\omega}_{err}
  \end{bmatrix}
\end{aligned}
$$

したがって、

$$
\begin{aligned}
\mathbf{A} &=
\begin{bmatrix}
    -\dfrac{D_{s}}{J_{l}} & -K_s+\dfrac{D_sD_l}{J_{l}} & K_s & 0

    \dfrac{1}{J_{l}} & -\dfrac{D_l}{J_{l}} & 0 & 0

    0 & 0 & 0 & 1

    0 & 0 & 0 & 0
\end{bmatrix},

\mathbf{B} &=
\begin{bmatrix}
    \dfrac{K_{t}D_{s}}{J_{m}R_{g}} & \dfrac{K_{s}}{R_g}-\dfrac{D_{m}D_{s}}{J_{m}R_{g}}

    0&0

    0&0

    0&0
\end{bmatrix},

\mathbf{C} &=
\begin{bmatrix}
    1 & 0 & 0 & 0
\end{bmatrix}
\end{aligned}
$$

次に、1次外乱オブザーバの設計を行う。オブザーバの極は重根配置とし、$(s+q)^4=0$との係数比較によってオブザーバーゲイン$\mathbf{k}$を求める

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
k_1 &= \frac{4 J_l q - D_s - D_l}{J_l}

k_2 &= - \frac{
J_l^4 q^4 - 4 D_l J_l^3 q^3 + 6 D_l^2 J_l^2 q^2 - 4 D_l^3 J_l q - D_l^2 J_l K_s + D_l^3 D_s + D_l^4
}{
D_l^2 J_l^2 K_s - D_l^3 D_s J_l
}

k_3 &= - \frac{
J_l^3 q^4 - 4 D_l J_l^2 q^3
}{
D_l^2 K_s
}

k_4 &= \frac{
J_l^2 q^4
}{
D_l K_s
}
\end{aligned}
$$

## Nidec行ってきた
Nidecに行ってきました。
普段はいることのできないクリーンルームや大型液晶を運ぶ大型ロボットをまじかで見ることができてよかった。
部品から検査まで一貫した製造工程を確立することで、他企業よりも早い提供を行えているのかなと思った。
仕事内容や福利厚生などは魅力的であった。

## 今後の予定

- Matlabで1次外乱オブザーバのシミュレーション

<!--links-->
## 関連ノート
- (該当なし)
