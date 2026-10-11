---
date: 2026-08-26
tags: [週次, MoonLifter, 議事録]
source: 週報LaTeX 260826/Report_Template.tex
report_no: 41
aliases: [No.41, 報告書No.41, 2026-08-26]
---
# 報告会No.41(2026-08-26)

前: [[報告会No.40]] / 次: [[報告会No.42]] / [[週報_索引]]

## 前回の報告

- 共同研究MTの振り返り
- 30kgの負荷時のFFT

## 今回の報告項目

- シュミレーションモデルの作成(回転速度の上昇を再現)
- モデルを簡素化してシュミレーション
- 角度伝達誤差と7角形の滑車の振動モデル

## シュミレーションモデルの作成(回転速度の上昇を再現)
実機のモータ回転速度は一定にならず、荷重と電流指令値の組み合わせによって加速の速さも変化する。
これまでのシミュレーションモデルはチェーンの変動分を考慮していたが、実機の挙動を再現できなかった。
そこで、回転速度が上昇し続ける原因はクーロン摩擦または粘性摩擦のいずれかにあると仮定した。
特に粘性摩擦は速度や温度に応じて変化しやすいため、粘性摩擦係数を時間とともに変動させることで、実機とシミュレーションの回転速度を一致させる試みを行った。
なお、状態方程式(8次)自体は変更していない。

### 荷重$m_l=5[kg]$
電流指令値$i_q^{ref}=2.0[A]$,人の力$f_h=0[N]$,角度伝達誤差$\omega_{err}=0$,荷重$m_l=5[kg]$とした場合のシミュレーション結果を図に示す.

クーロン摩擦は,$F_{clmb} = 0.306 [N]$ である.実機の波形は$exp$である.

> [図] 荷重$m_l$を5[kg]とした場合のシミュレーション結果($F_{clmb} = 0.306 [N]$)（ml5kg.eps）

### 荷重$m_l=30[kg]$
電流指令値$i_q^{ref}=2.5[A]$,人の力$f_h=0[N]$,角度伝達誤差$\omega_{err}=0$,荷重$m_l=30[kg]$とした場合のシミュレーション結果を図に示す.

クーロン摩擦は,$F_{clmb} = 0.3326 [N]$ である.

> [図] 荷重$m_l$を30[kg]とした場合のシミュレーション結果($F_{clmb} = 0.3326 [N]$)（ml30kg.eps）

q軸電流指令値を一定でステップ入力すると、ほぼ水平な直線になる。しかし、実機は上がり続ける。
荷重5kg では 6 秒で 118 → 183 rad/s（＋55\%）上がった。荷重30kg では 17 秒かけて 40 → 47 rad/s（＋18\%）上がった。

モータ軸周りの運動方程式は、バネが剛性であると仮定すると

$$
J_{\mathrm{eq}} \frac{d\omega_m}{dt} = K_t i_q - T_{\mathrm{load}} - F_{\mathrm{clmb}} - D_m \omega_m
$$

である。左辺が加速で、右辺が回そうとする力・荷重の重さ・クーロン摩擦・粘性係数である。このうち、粘性摩擦は速度に比例して増える抵抗であり、速度の関数であることが分かる。
そして、式の係数がすべて定数なら、回転速度は加速し続けない。しかし、実機は加速し続けるので、どれかの係数が時間とともに変化しているはずであると考えた。
中でも注目したのは粘性摩擦である。仮に粘性摩擦が低下したとすると、同じトルクを出すのに回転速度$\omega_m$を速くしないといけない。これが実機での加速の原因であると考えた。

もう一つ、5kgと30kgの加速量について、5kgの方が加速量が大きい理由について確認しておく。
5kg は回転速度が速いぶん摩擦で発熱する量が大きく、暖機が速く進むので加速も速い。
30kg は回転速度が遅いぶん発熱が少なく、なかなか温まらないから加速も遅い。
つまり、「荷重が違うと加速が違う」のではなく「速度が違うと発熱が違う」と考える。

### 粘性摩擦の立式とシュミレーションモデルの構築
粘性摩擦の式は、電流指令値のステップ入力からの経過時間を$\tau$とし、2次式で減らす。

$$
D_m(\tau) = D_{m0}\left(1 - c_{D1}\tau - c_{D2}\tau^{2}\right)
$$

{\color{red} →時変ではない！速度依存である。外乱トルク$\tau_{dis}$を定義して、Dmに入れるのはどうか検討}
ここで $D_{m0}$ は $\tau = 0$ における粘性摩擦係数 $[\mathrm{Nm/(rad/s)}]$、
$c_{D1}\ [\mathrm{s^{-1}}]$ および $c_{D2}\ [\mathrm{s^{-2}}]$ は減少係数、
$\tau$ は電流ステップからの経過時間 $[\mathrm{s}]$ である。

$D_m\omega_m^{\text{exp}}$がほぼ平坦であることは、$\omega_m$ が上昇した分だけ $D_m(\tau)$ が低下していることを示している。
同定は、実機の回転速度のデータに対して MATLAB の polyfitを用いて最小二乗法を行い、だいたいの当たりを付けてから、Nelder–Mead 法で最適化を行った。
Nelder–Mead法とは、変数の数より1つ多い点の集まりを作り、いちばん悪い点を良い方向へ折り返しながら少しずつ縮めていく探索法。微分（勾配）を計算しなくてよいのが特徴。
探索する変数は5個であり、最適化を行った。

$$
q = \left[
    D_{m0},\;
    c_{D1}^{(5kg)},\; c_{D2}^{(5kg)},\;
    c_{D1}^{(30kg)},\; c_{D2}^{(30kg)}
  \right]
$$

> [表] 同定された粘性摩擦パラメータ
```latex
\begin{tabular}{lcc}

    & 5\,kg & 30\,kg

    $D_{m0}$ $[\mathrm{Nm/(rad/s)}]$ & \multicolumn{2}{c}{$1.9767 \times 10^{-3}$}

    $c_{D1}$ $[\mathrm{s^{-1}}]$     & $6.7318 \times 10^{-2}$ & $1.2747 \times 10^{-2}$

    $c_{D2}$ $[\mathrm{s^{-2}}]$     & $-1.2851 \times 10^{-3}$ & $-3.0616 \times 10^{-4}$

  \end{tabular}
```

Fig.に同定された粘性摩擦係数と、実機速度から求めた粘性摩擦トルクの時間変化を示す。
上段は同定された粘性摩擦係数 $D_m(\tau)$、中段は実機のモータ回転速度 $\omega_m^{\text{exp}}$、下段はその積である粘性摩擦トルク $D_m\omega_m^{\text{exp}}$。

> [図] 同定された粘性摩擦係数と、実機速度から求めた粘性摩擦トルクの時間変化（MoonLifter_Dm.png）

Fig.にSimlinkモデルを示す。

> [図] simlinkモデル（simlinkmodel.png）

時変的な粘性摩擦はstate-spaceブロックで再現することはできない。そこで、入力変数$i_q$から粘性摩擦ぶんの電流値を引くことにした。
以前、クーロン摩擦をシュミレーションモデルに実装したときは、q軸電流値$i_q$からクーロン摩擦ぶんを引くことを行っていた。今回の粘性摩擦でも同様の手法で実装する。
モータのトルク$\tau_m$の式は、

$$
\tau_m = K_t i_q - F_{\mathrm{clmb}}\omega_m - D_m \omega_m
$$

である。この式において時変的にすると

$$
\tau_m(t) = K_t i_q(t) - F_{\mathrm{clmb}}\omega_m(t) - D_m(\tau)\,\omega_m(t),
$$

となる。そして、$K_t$でくくり直す。

$$
\tau_m = K_t\underbrace{\left(
    i_q - \frac{F_{\mathrm{clmb}}\omega_m}{K_t} - \frac{D_m\omega_m}{K_t}
  \right)}_{\displaystyle i_q^{\mathrm{eff}}}= K_t\, i_q^{\mathrm{eff}}
$$

この式を主にレーションモデルに再現すると、Fig.になる。

次に、状態方程式に含まれいている$D_m$を外に出してもいいのか検証する。状態方程式を示す。

### 行列形式

$$
\dot{\bm{x}} = A\,\bm{x} + B\,\bm{u} + \bm{e},
\qquad
\bm{y} = C\,\bm{x} + D\,\bm{u}
$$

#### 補助係数(再掲)

$$
\begin{aligned}
\Mdef \equiv m_B m_L r^2 + J_l(m_L + m_B),
\qquad
k_g \equiv \rho r^2 g,
\qquad
a_0 \equiv \frac{m_B + m_L}{\Mdef}
[0.4em]
a_{34} \equiv a_0 + \frac{\Rg - 1}{J_b \Rg},
\qquad
b_0 \equiv a_0 + \frac{1}{J_b},
\qquad
c \equiv \frac{J_m \Rg - J_m - J_b}{J_b J_m \Rg},
\qquad
d \equiv \frac{D_b(\Rg - 1)}{J_b \Rg},
\qquad
e_0 \equiv -\frac{\Rg - 1}{J_b \Rg}
\end{aligned}
$$

#### 状態変数・入力変数・出力変数(再掲)

$$
\bm{x} =
\begin{bmatrix} x_f & v_f & \omega_l & \theta_s & \omega_m & \tau_b & \omega_b & \theta_p\end{bmatrix}^{\mathrm{T}},
\qquad
\bm{u} = \begin{bmatrix} i_q^{ref}
 f_h
 \dot\theta_{err} \end{bmatrix},
\qquad
\bm{y} = \begin{bmatrix} f
 \omega_m \end{bmatrix}
$$

#### $A$ 行列

$$
A =
\resizebox{0.95\linewidth}{!}{$\displaystyle
\left[
\begin{array}{cccccccc}
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0
[0.6em]
-\dfrac{K_f(J_l + m_L r^2)}{\Mdef} & -\dfrac{D_f(J_l + m_L r^2)}{\Mdef} & -\dfrac{m_L r(D_s + D_l)}{\Mdef} & \dfrac{m_L r K_s}{\Mdef} & \dfrac{m_L r D_s}{\Mdef \Rg} & 0 & 0 & \dfrac{k_g m_L r}{\Mdef}
[0.9em]
-\dfrac{K_f m_L r}{\Mdef} & -\dfrac{D_f m_L r}{\Mdef} & -a_{34}D_s - b_0 D_l & a_{34}K_s & \dfrac{a_{34}D_s}{\Rg} - \dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0 & k_g\,a_0
[0.9em]
0 & 0 & -1 & 0 & \dfrac{1}{\Rg} & 0 & 0 & 0
[0.9em]
0 & 0 & -c D_s - \dfrac{D_l}{J_b} & c K_s & \dfrac{c D_s}{\Rg} - \dfrac{D_m}{J_m} - \dfrac{D_m}{J_b} & -\dfrac{1}{J_b} & 0 & 0
[0.9em]
0 & 0 & -d D_s - \dfrac{D_b D_l}{J_b} & d K_s & \dfrac{d D_s}{\Rg} - \dfrac{D_b D_m}{J_b} & -\dfrac{D_b}{J_b} & -K_b & 0
[0.9em]
0 & 0 & -e_0 D_s + \dfrac{D_l}{J_b} & e_0 K_s & \dfrac{e_0 D_s}{\Rg} + \dfrac{D_m}{J_b} & \dfrac{1}{J_b} & 0 & 0
[0.9em]
0 & 0 & 1 & 0 & 0 & 0 & 1 & 0
\end{array}
\right]$}
$$

#### $B$ 行列,重力オフセット $\bm{e}$,出力行列 $C$

$$
B =
\left[
\begin{array}{ccc}
0 & 0 & 0
[0.4em]
0 & -\dfrac{J_l}{\Mdef} & \dfrac{m_L r D_s}{\Mdef}
[0.7em]
\dfrac{K_t}{J_b} & \dfrac{m_B r}{\Mdef} & a_{34}D_s
[0.7em]
0 & 0 & 1
[0.4em]
\dfrac{(J_m + J_b)K_t}{J_b J_m} & 0 & c D_s
[0.7em]
\dfrac{D_b K_t}{J_b} & 0 & d D_s
[0.7em]
-\dfrac{K_t}{J_b} & 0 & e_0 D_s
[0.4em]
0 & 0 & 0
\end{array}
\right],
\qquad
\bm{e} =
\begin{bmatrix} 0
 g
 0
 0
 0
 0
 0
 0 \end{bmatrix},
\qquad
C =
\begin{bmatrix}
K_f & D_f & 0 & 0 & 0 & 0 & 0 & 0

0 & 0 & 0 & 0 & 1 & 0 & 0 & 0
\end{bmatrix},
\qquad
D = O_{2\times 3}
$$

粘性摩擦は、状態方程式のA行列に含まれており、$\omega_m$が状態変数の5番目であるので、A行列の第5列の3, 5, 6, 7 行にある。

したがって、差分行列$A(D_m)-A(0)$は、（A(0)=A行列のDm=0）

$$
\bigl[A(D_m)-A(0)\bigr]_{(:,5)}
  = -D_m
    \begin{bmatrix}
    0 & 0 & \dfrac{1}{J_b} & 0 &
    \dfrac{J_m+J_b}{J_b J_m} & \dfrac{D_b}{J_b} & -\dfrac{1}{J_b} & 0
  \end{bmatrix}^{\mathsf T}
$$

となる。続いて、B行列の$i_q$にかかるのは1列目なので、B(:1)は、

$$
B(:1) = K_t \begin{bmatrix}
    0 & 0 & \dfrac{1}{J_b} & 0 &
    \dfrac{J_m+J_b}{J_b J_m} & \dfrac{D_b}{J_b} & -\dfrac{1}{J_b} & 0
  \end{bmatrix}^{\mathsf T}
$$

となる。つまり、A行列の$D_m$の並びと、B行列の$i_q$の並びが要素ごとに完全に同じ形である。A行列は$-D_m$倍、B行列は$K_T$倍されているだけである。

したがって、恒等式にすると

$$
\bigl[A(D_m)-A(0)\bigr]_{(:,5)} = B_{(:,1)}\cdot\left(-\frac{D_m}{K_t}\right)
$$

となり、5列目以外は両辺とも0なので、これを行列全体に書き直すと

$$
e_5^{\mathsf T} = \begin{bmatrix} 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \end{bmatrix},
  \qquad (e_5^{\mathsf T} x = \omega_m)
$$

$$
\boxed{\;A(D_m)-A(0) = B_{(:,1)}\left(-\frac{D_m}{K_t}\right)e_5^{\mathsf T}\;}
$$

となる。最後にDmを含む状態方程式と、粘性摩擦を$i_q$から引く書き方が一致することを示す。

$$
\begin{aligned}
  \dot x &= A(D_m)\,x + Bu + e
[4pt]
  &= \Bigl[A(0) + B_{(:,1)}\left(-\tfrac{D_m}{K_t}\right)e_5^{\mathsf T}\Bigr]x + Bu + e
  &&\text{（恒等式を代入）}
[4pt]
  &= A(0)x + B_{(:,1)}\left(-\tfrac{D_m}{K_t}\right)\underbrace{e_5^{\mathsf T}x}_{=\;\omega_m} + Bu + e
  &&\text{（展開）}
[4pt]
  &= A(0)x + B_{(:,1)}\left(-\tfrac{D_m\omega_m}{K_t}\right) + B_{(:,1)}i_q + B_{(:,2)}f_h + B_{(:,3)}\dot\theta_{\rm err} + e
  &&\text{（}Bu\text{ を列ごとに）}
[4pt]
  &= A(0)x + B_{(:,1)}\underbrace{\left(i_q - \tfrac{D_m}{K_t}\omega_m\right)}_{i_q^{\rm eff}} + B_{(:,2)}f_h + B_{(:,3)}\dot\theta_{\rm err} + e
  &&\text{（}B_{(:,1)}\text{ でくくる）}
[4pt]
  &= A(0)\,x + B\begin{bmatrix} i_q^{\rm eff}
 f_h
 \dot\theta_{\rm err}\end{bmatrix} + e
\end{aligned}
$$

1 行目と最終行は、変形しただけなので同じ式である。

- 1 行目 ＝ $A$ に $D_m$ を入れる書き方（$D_m$ を引数に渡す）
- 最終行 ＝ $A$ は $D_m=0$ で組み、$i_q$ から $\dfrac{D_m \omega_m}{K_t}$ を引く書き方（今の実装）

シュミレーション結果をFig.とFig.に示す。

> [図] 荷重5kgのシュミレーション結果（MoonLifter_5kg.png）

## モデルの簡素化でシュミレーション
モータの回転速度が上昇する原因を探すため、モデルの簡易化を行った。
モータの回転トルク、減速機、滑車、チェーンの荷重変動、荷重に絞り、運動方程式を立式し、状態方程式を基にシュミレーションを行う予定である。図をFig.にしめす。

> [図] 簡易化モデル（kaniban.png）

## 角度伝達誤差と7角形の滑車の振動モデル

> [図] 制御対象とセンサーの位置関係（MoonLifter_sensor.png）

### 角度伝達誤差のモデル式
ハーモニックギアの角度伝達誤差は、最も振幅の大きい1次成分の振動（角速度の2倍成分）のみを対象すると式のようになる。

$$
\theta_{err,ATE} = \delta \sin\left(2\omega_m t + \phi\right)
$$

ここで $\delta$ は角度伝達誤差の振幅 [rad]，$\omega_m$ はモータ角速度 [rad/s]，$\phi$ は位相 [rad] である．

### 7 角形の滑車で振動が起きる理由
7 角形の滑車は円ではないので，回っていくとチェーンが掛かる場所が角から角へ移っていく．
この様子を Fig.に示す．

> [図] 7 角形の滑車の角度遷移（sprocket_transition.jpg）

このとき，滑車の中心からチェーンまでの距離が変わる．
角がちょうど真横に来たときが一番遠く，角と角の間が真横に来たときが一番近い．
一番近いときは一番遠いときの 0.901 倍になる．
滑車が 1 回転する間に，これが 7 回繰り返される．

チェーンの速さは「回転の速さ $\times$ 中心からチェーンまでの距離」で決まる．
つまり，同じ速さで回していても，距離が変わる分だけチェーンの速さが変わってしまう．
これが 7 角形の滑車による振動であると考えた．

### 7 角形の滑車の振動の式

#### 中心からチェーンまでの距離
角の数を $n=7$，滑車の中心から角までの距離を $R$ とすると，
中心からチェーンまでの距離 $r_{\mathrm{eff}}$ は式 () で表せる．

$$
r_{\mathrm{eff}}(\psi) = R\cos\psi
$$

$\psi$ は，チェーンが掛かっている角が真横の位置からどれだけずれているかを表す角度である．
角と角の間隔は $360^{\circ} \div 7 = 51.4^{\circ}$ なので，
$\psi$ は $-25.7^{\circ}$ から $+25.7^{\circ}$ までを繰り返す．
$\psi = 0^{\circ}$ のとき $r_{\mathrm{eff}} = R$ で一番遠く，
$\psi = \pm25.7^{\circ}$ のとき $r_{\mathrm{eff}} = 0.901R$ で一番近い．

#### 平均するとどれだけ送るか
距離は変わり続けるが，1 回転あたりに送るチェーンの長さは決まっている．
そこから逆算した「平均の半径」$\bar{R}$ は式 () になる．

$$
\bar{R} = \frac{R\sin\alpha}{\alpha} = 0.967\,R,
  \qquad \alpha = \frac{180^{\circ}}{n} = 25.7^{\circ}
$$

つまり 7 角形の滑車は，1回転で見れば半径 $0.967R$ の丸い滑車と同じだけチェーンを送る．

#### 回転角のずれ
平均の半径で計算した送り量と，実際の送り量にはずれがある．
このずれを回転角に直したものを $\theta_{poly}$ とすると，式 () になる．

$$
\theta_{poly}(\psi) = \frac{\alpha}{\sin\alpha}\sin\psi - \psi
$$

これが 7 角形の滑車の振動の式である．
大きさは最大で $\pm5.92$ [mrad]，角度でいうと $\pm0.34^{\circ}$ である．

#### フーリエ正弦級数に展開
式 () はきれいな正弦波ではなく，少しゆがんだ波である．
そのままでは扱いにくいので，正弦波の足し合わせに直したものが式 () である．

$$
\theta_{poly} = \sum_{k=1}^{K} a_k \sin\left(k\left(n\theta_p + \phi_p\right)\right),
  \qquad
  a_k = \frac{2(-1)^{k+1}}{k n\left((k n)^2 - 1\right)}
$$

$\theta_p$ は滑車の回転角 [rad]，$\phi_p$ は位相 [rad]，$K$ は正弦波を何個まで足すかを表す．
それぞれの正弦波の大きさ $a_k$ を Table. に示す．

> [表] 正弦波の大きさ ($n=7$，減速比 $R_g=30$)
```latex
\begin{tabular}{ccc}

    $k$ & 大きさ $a_k$ [mrad] & 次数 (モータ 1 回転あたりの振動回数)

    1 & $+5.95$  & $7/30 = 0.233$

    2 & $-0.733$ & $14/30 = 0.467$

    3 & $+0.216$ & $21/30 = 0.700$

  \end{tabular}
```

ここで大事なのは，$a_k$ の式に滑車の半径 $R$ が出てこないことである．
つまり振動の大きさは滑車の大きさによらず，角の数だけで決まる．
実機に合わせ込むときに調整するのは，位相 $\phi_p$ だけである．

### 角度伝達誤差+7角形の滑車の振動
滑車はモータの回転が減速機を通ったものなので，滑車の回転角は $\theta_p = \omega_m t / R_g$ である
($R_g = 30$)．これを式 () に入れて，式 () に足すと式 () になる．

$$
\theta_{err} = \delta \sin\left(2\omega_m t + \phi\right)
               + \sum_{k=1}^{K} a_k \sin\left(k\left(\frac{n}{R_g}\omega_m t + \phi_p\right)\right)
$$

前半が角度伝達誤差，後半が 7 角形の滑車である．式 () を時間で微分すると式 () になる。

$$
\dot{\theta}_{err} = 2\omega_m\delta \cos\left(2\omega_m t + \phi\right)
    + \sum_{k=1}^{K} a_k\, k\, \frac{n\omega_m}{R_g}
      \cos\left(k\left(\frac{n}{R_g}\omega_m t + \phi_p\right)\right)
$$

なお，7 角形の影響は本当はチェーンを巻き取る半径の変化として入るものである．
それを角度伝達誤差と同じ場所に足している

### シュミレーション波形
式 () の波形を Fig.に示す．
条件は荷重 30kg，電流指令値 2.5A ，モータの回転の速さを 46.9 [rad/s] とした．
角度伝達誤差の大きさ $\delta$ は 2.45 [mrad] とした．

> [図] 2 つを足した波形 (上: 角度伝達誤差，中: 7 角形の滑車，下: 足したもの)（ATEpoly_ts.pdf）

角度伝達誤差はモータ 1 回転で 2 回振動するので，細かい波になる．
7 角形の滑車はモータが約 4.3 回転する間に 1 回振動するので，大きくゆっくりした波になる．
角度で比べると，7 角形の滑車の方が大きい．

正弦波を何個まで足すかを変えて，元の式 () と比べたものを Fig.に示す．
1 個だけだと 15.7 [\%] ずれるが，5 個足せば 1.2 [\%] まで合う．
実機では 2 個目・3 個目の振動も測定されているので，k=3まで式に入れたいと考えている。

> [図] 正弦波を何個まで足すかの比較（ATEpoly_series.pdf）

次数で見たものを Fig.に示す．

> [図] 次数で見た結果（ATEpoly_order.pdf）

前回報告した、実機で取得した速度値の周波数解析結果(30kg)をFig.に示す。

> [図] 次数で見た結果（order_velocity_30kg.png）

ピークが立っている次数は実機で測定したのと一致した．

## 議事録(先生とのMT、2026-08-26)
- モデルの簡素化でシュミレーションしよう
- ロードセルではなくて、速度の波形がどうなるか。PPTは修正済み。このPPTでシュミレーションする

- 滑車のチェーンは外接円でチェーンがかかるので、チェーンと滑車の接点と中心の長さは変わらないのではと指摘
- 確かにそのような感じがするので、式の見直し
- 現状の式のFFT結果を確認するとよさそうではある。
- Matlab　simbodyを用いて滑車とチェーンの動作を見てみたいね

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[2026-08-19_モータ速度不一致と摩擦の時間変化]]
- [[2026-09-01_摩擦の時変を角度依存・テーブル・2次式で表す検討]]
- [[角度伝達誤差と7角形滑車の次数解析]]
- [[7角形滑車の振動式と報告書の修正]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
- [[SimpleLift2次モデルの立式とチェーンの影響]]
