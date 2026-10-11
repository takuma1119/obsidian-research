---
date: 2026-07-29
tags: [週次, MoonLifter]
source: 週報LaTeX 260729/Report_Template.tex
report_no: 38
aliases: [No.38, 報告書No.38, 2026-07-29]
---
# 報告会No.38(2026-07-29)

前: [[報告会No.37]] / 次: [[報告会No.39]] / [[週報_索引]]

## 前回の報告

- 共同研究MTのまとめ
- Simulinkでのシミュレーション構築

## 今回の報告項目

- Simlinkモデルの作成
- 検証
- 荷重について

## Simlinkモデルの作成

> [図] Simulinkモデル（Simlink.png）

### 重力項の Simulink 実装

前回で導出した状態方程式は,重力加速度 $g$ を含む:

$$
\dot{\bm x} = \bm A\bm x + \bm B\bm u + \bm e,
\qquad
\bm e = \begin{bmatrix} 0 & g & 0 & 0 & 0 & 0 & 0\end{bmatrix}^{\mathrm T}
$$

一方,Simulink の State-Space ブロックが表現できるのは

$$
\dot{\bm x} = \bm A\bm x + \bm B\bm u,
\qquad
\bm y = \bm C\bm x + \bm D\bm u
$$

だけであり,定数ベクトル $\bm e$ を書き込む欄が存在しない。

は $\bm x=\bm 0,\ \bm u=\bm 0$ を代入すると必ず $\dot{\bm x}=\bm 0$ となる,すなわち**「入力を加えなければ何も起こらない」**系しか表せない。しかし実機の MoonLifter は,電流指令を $0$ にし変位も $0$ である瞬間に**自由落下を開始する**。事実に $\bm x=\bm 0,\ \bm u=\bm 0$ を代入すると

$$
\dot v_f = g \neq 0
$$

となる。したがって、State-Spaceモデルの枠組みには収まらない。

### \rm 拡張入力による解決

定数 $g$ を**「係数 $g$ に,常に $1$ をとる入力を乗じたもの」**と読み替える:

$$
g \;=\; \underbrace{g}_{\text{入力行列の要素}} \times \underbrace{1}_{\text{入力}}
$$

こうすれば重力項は「第3の入力に対する応答」となり,の形式に収まる。すなわち入力ベクトルと入力行列を次のように拡張する:

$$
\bm u_{aug} = \begin{bmatrix} i_q^{ref}
 f_h
 1 \end{bmatrix},
\qquad
\bm B_{aug} = \begin{bmatrix} \bm B & \bm e \end{bmatrix} \in \mathbb{R}^{7\times3},
\qquad
\bm D_{aug} = \begin{bmatrix} \bm D & \bm 0 \end{bmatrix} \in \mathbb{R}^{2\times3}
$$

このとき

$$
\bm B_{aug}\,\bm u_{aug}
= \begin{bmatrix} \bm B & \bm e \end{bmatrix}
  \begin{bmatrix} \bm u
 1 \end{bmatrix}
= \bm B\bm u + \bm e\cdot 1
= \bm B\bm u + \bm e
$$

となり,と**厳密に一致**する。近似や線形化を伴わない等価変形である。

したがって Simulink 上では

$$
\dot{\bm x} = \bm A\bm x + \bm B_{aug}\bm u_{aug},
\qquad
\bm y = \bm C\bm x + \bm D_{aug}\bm u_{aug}
$$

という通常の3入力2出力の線形系として扱える。

### \rm Simulink 上の構成

State-Space ブロックには $\bm A,\ \bm B_{aug},\ \bm C,\ \bm D_{aug}$ および初期状態 $\bm x_0$ を設定し,入力端子に3入力の Mux を接続する。各チャネルの割り当てを Table  に示す。

> [表] Mux の各チャネルへの割り当て
```latex
\begin{tabular}{clll}

ch & 信号 & ブロック & 備考

1 & $i_q^{ref}$ & Step        & q軸電流指令値

2 & $f_h$       & Constant    & 作業者が加える力。無操作なら $0$

3 & $1$         & Constant    & **重力を有効にする定数。値は必ず $1$**

\end{tabular}
```

state-space のパラメータは、以下である。

> [図] State-Space ブロックのパラメータ設定（state-spase.png）

MATLAB 側での行列生成は次のとおりである。

```
Baug = [B, e];
Daug = [D, zeros(2,1)];
x0 = [(mb+ml)*g/Kf; 0; 0; 0; 0; 0; 0];
```

シミュレーションに用いたパラメータを表に示す。上段は報告書で同定・確定済みの値、下段は未同定のため暫定としている。

> [表] シミュレーションパラメータ
```latex
\begin{tabular}{clcc}

    記号 & 説明 & 値 & 単位

    \multicolumn{4}{l}{報告書で同定・確定済み}

    $Kt$ & トルク定数            & 0.3      & Nm/A

    $Dm$ & モータ軸受粘性        & 0.001959 & Nm/(rad/s)

    $Rg$ & 波動歯車減速比        & 30       & --

    $ml$ & 吊り荷質量（現状）    & 5        & kg

    $Jm$ & ロータ慣性 $\approx$ 全慣性同定値 & 1.140e-4 & kg m$^2$

    $g$  & 重力加速度            & 9.81     & m/s$^2$

    $mb$ & MoonLifter 本体質量   & 17       & kg

    $r$  & 滑車半径              & 0.0334   & m

    \multicolumn{4}{l}{未同定 $\rightarrow$ 同定でき次第反映}

    $Jl$ & 滑車慣性モーメント     & 0.1 & kg m$^2$

    $Jb$ & ステータ筐体慣性       & 0.1 & kg m$^2$

    $Kf$ & ロードセル剛性         & $1.0 \times 10^6$ & N/m

    $Df$ & ロードセル粘性         & 1000 & Ns/m

    $Kb$ & ステータ支持ねじり剛性 & $1.0 \times 10^6$ & Nm/rad

    $Db$ & ステータ支持ねじり粘性 & 1000 & Nms/rad

    $Ks$ & 弾性軸ねじり剛性       & $1.0 \times 10^6$ & Nm/rad

    $Ds$ & 弾性軸ねじり粘性       & 1000 & Nms/rad

  \end{tabular}
```

### 補足：行列形式

$$
\dot{\bm{x}}_{prop} = A\,\bm{x}_{prop} + B\,\bm{u}_{prop} + \bm{e},
\qquad
\bm{y}_{prop} = C\,\bm{x}_{prop}
$$

#### 補助係数

$$
\begin{aligned}
\Mdef \equiv m_b m_l r^2 + J_l(m_l + m_b)
[0.4em]
a_{34} \equiv \frac{m_b + m_l}{\Mdef} + \frac{\Rg - 1}{J_b \Rg},
\qquad
c \equiv \frac{J_m \Rg - J_m - J_b}{J_b J_m \Rg},
\qquad
d \equiv \frac{D_b(\Rg - 1)}{J_b \Rg},
\qquad
e_0 \equiv -\frac{\Rg - 1}{J_b \Rg}
\end{aligned}
$$

#### $A$ 行列

$$
A =
\begin{bmatrix}
0 & 1 & 0 & 0 & 0 & 0 & 0
[0.6em]
-\dfrac{K_f(J_l + m_l r^2)}{\Mdef} & -\dfrac{D_f(J_l + m_l r^2)}{\Mdef} & -\dfrac{m_l r D_s}{\Mdef} & \dfrac{m_l r K_s}{\Mdef} & \dfrac{m_l r D_s}{\Mdef \Rg} & 0 & 0
[0.9em]
-\dfrac{K_f m_l r}{\Mdef} & -\dfrac{D_f m_l r}{\Mdef} & -a_{34}D_s & a_{34}K_s & \dfrac{a_{34}D_s}{\Rg} - \dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0
[0.9em]
0 & 0 & -1 & 0 & \dfrac{1}{\Rg} & 0 & 0
[0.9em]
0 & 0 & -c D_s & c K_s & \dfrac{c D_s}{\Rg} - \dfrac{D_m}{J_m} - \dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0
[0.9em]
0 & 0 & -d D_s & d K_s & \dfrac{d D_s}{\Rg} - \dfrac{D_b D_m}{J_b} & -\dfrac{D_b}{J_b} & -K_b
[0.9em]
0 & 0 & -e_0 D_s & e_0 K_s & \dfrac{e_0 D_s}{\Rg} + \dfrac{D_m}{J_b} & \dfrac{1}{J_b} & 0
\end{bmatrix}
$$

#### $B$ 行列,重力オフセット $\bm{e}$,出力行列 $C$

$$
B =
\begin{bmatrix}
0 & 0
[0.4em]
0 & -\dfrac{J_l}{\Mdef}
[0.7em]
\dfrac{K_t}{J_b} & \dfrac{m_b r}{\Mdef}
[0.7em]
0 & 0
[0.4em]
\dfrac{(J_m + J_b)K_t}{J_b J_m} & 0
[0.7em]
\dfrac{D_b K_t}{J_b} & 0
[0.7em]
-\dfrac{K_t}{J_b} & 0
\end{bmatrix},
\qquad
\bm{e} =
\begin{bmatrix} 0
 g
 0
 0
 0
 0
 0 \end{bmatrix},
\qquad
C =
\begin{bmatrix}
K_f & D_f & 0 & 0 & 0 & 0 & 0

0 & 0 & 0 & 0 & 1 & 0 & 0
\end{bmatrix},
\qquad
D = O_{2\times 2}
$$

## モデル検証
電流指令値$i_q^{ref}=1.5[A]$、人の力$f_h=0[N]$、荷重$m_l=0[kg]$とした場合のシミュレーション結果を図に示す。

> [図] 荷重$m_l$を0[kg]とした場合のシミュレーション結果（ml0kg.eps）

荷重$m_l$を5[kg]とした場合のシミュレーション結果を図に示す。

> [図] 荷重$m_l$を5[kg]とした場合のシミュレーション結果（ml5kg.eps）

Fig.4より回転速度$\omega_m$がシミュレーションと実機で異なることが分かる。ズレは3点ある。

(1) シミュレーションは$t=0$で$\omega_m=-27.9$[rad/s]と既に回転している。
荷重によるトルクは

$$
\tau_l=m_l g r = 5\times9.81\times0.0334 = 0.0546\ \mathrm{[Nm]}
$$

であり、粘性摩擦$D_m=0.001959$[Nm/(rad/s)]とつり合う速度は

$$
\tau_l/D_m = 0.0546/0.001959 = 27.9\ \mathrm{[rad/s]}
$$

である。実機はクーロン摩擦$F_{clmb}=0.273$[Nm]が荷重トルク$0.0546$[Nm]の5倍あるため静止を保つ。

(2) シミュレーションは$278$[rad/s]で飽和する。これは

$$
(K_ti_q-\tau_l)/D_m = (0.6-0.0546)/0.001959 = 278\ \mathrm{[rad/s]}
$$

である。クーロン摩擦を加えれば

$$
(0.6-0.0546-0.273)/0.001959 = 139\ \mathrm{[rad/s]}
$$

となり、実機の約110[rad/s]に近づく。

(3) 実機は飽和せず、約$12.09$[rad/s$^2$]で増加し続ける。

## \rm クーロン摩擦の Simulink 実装

### \rm Simlinkモデル
クーロン摩擦を加えたSimlinkモデルを示す。

> [図] Simulinkモデル(クーロン摩擦を加えた)（Simlink_fclmb.png）

State-Space ブロックが計算できるのは

$$
\dot{\bm x} = \bm A\bm x + \bm B\bm u
$$

の形だけであり,$\bm A,\ \bm B$ は**定数行列**である。一方,クーロン摩擦は

$$
F(\omega_m) = F_{clmb}\,\mathrm{sign}(\omega_m)
$$

という**速度の符号による場合分け**を含む。定数行列にこの分岐を書き込むことはできないため,摩擦は State-Space ブロックの内部には入らない。

粘性摩擦とクーロン摩擦の違いを Table  に示す。

> [表] 2種類の摩擦の性質
```latex
\begin{tabular}{lll}

 & 粘性摩擦 $D_m\omega_m$ & クーロン摩擦 $F_{clmb}\mathrm{sign}(\omega_m)$

大きさ         & 速度に比例   & **速度によらず一定**

向き           & 運動と逆     & 運動と逆

$\bm A$ 行列に入るか & 入る   & **入らない**

\end{tabular}
```

### 電流指令への換算

モータ軸まわりのトルクは,モータが発生する $K_t i_q^{ref}$ から摩擦が消費する分を差し引いたものである:

$$
\tau_m = K_t i_q^{ref} - F_{clmb}\,\mathrm{sign}(\omega_m)
$$

右辺を $K_t$ でくくると

$$
\tau_m = K_t\Bigl(\,i_q^{ref} - \frac{F_{clmb}}{K_t}\mathrm{sign}(\omega_m)\Bigr)
$$

となる。したがって

$$
\boxed{\;i_q^{eff} = i_q^{ref} - \frac{F_{clmb}}{K_t}\,\mathrm{sign}(\omega_m)\;}
$$

を State-Space ブロックの入力とすれば,ブロックに与えられるトルクはと**厳密に一致**する。すなわち**「摩擦でトルクを失う」ことを「はじめから電流が少ない」と読み替える**のである。

数値を入れると

$$
\frac{F_{clmb}}{K_t} = \frac{0.273318}{0.3} = 0.9111\ \mathrm{[A]}
$$

であり,$i_q^{ref}=2$[A]のとき

$$
i_q^{eff} = 2 - 0.9111 = 1.089\ \mathrm{[A]}
$$

となる。ここで $i_q^{eff}$ は**モデル内部の等価量**であり,実機に流れる電流は $2$[A]のままである点に注意を要する。

### 電流入力を用いてよい理由

トルクを差し引きたいのに電流の入力端子を用いてよいのは,両者が運動方程式中で同一の位置に現れるためである。式(B)(C)より

$$
\begin{aligned}
\text{ロータ:}\quad  & J_m(\alpha_m+\alpha_b) = +K_t i_q - \frac{1}{\Rg}\tau_s - D_m\omega_m

\text{ステータ:}\quad& J_b\alpha_b = \tau_b - K_t i_q + D_m\omega_m - \Bigl(1-\frac{1}{\Rg}\Bigr)\tau_s
\end{aligned}
$$

であり,$K_t i_q$ はロータに $+$,ステータに $-$ という**作用・反作用の対**を成している。摩擦トルクも軸受で発生する内力であるから,まったく同じ作用・反作用の対を成す。ゆえに $K_t$ で除して電流入力に繰り込む操作は近似ではなく**等価変形**である。

これは重力項を「常に $1$ をとる入力」として $\bm B$ に繰り込んだのと同じ考え方であり,**線形ブロックが表現できない項を,既存の入力端子を経由して表現する**という共通の方針に基づく。

電流指令値$i_q^{ref}=1.5[A]$、人の力$f_h=0[N]$、荷重$m_l=0[kg]$とした場合のシミュレーション結果を図に示す。

### 検証
荷重$m_l$を0[kg]とした場合のシミュレーション結果を図に示す。

> [図] 荷重$m_l$を0[kg]とした場合のシミュレーション結果(クーロン摩擦を加えた)（ml0kg_ku-ronn.eps）

荷重$m_l$を5[kg]とした場合のシミュレーション結果を図に示す。

> [図] 荷重$m_l$を5[kg]とした場合のシミュレーション結果(クーロン摩擦を加えた)（ml5kg_ku-ronn.eps）

## 荷重について

> [図] 荷重（IMG_0496.JPG）

> [図] アイナットの持ちて部分が大きすぎてMoonLifterのフックに引っかからない（IMG_0497.JPG）

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
