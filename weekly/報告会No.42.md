---
date: 2026-09-09
tags: [週次, MoonLifter, 議事録]
source: 週報LaTeX 260909/Report_Template.tex
report_no: 42
aliases: [No.42, 報告書No.42, 2026-09-09]
---
# 報告会No.42(2026-09-09)

前: [[報告会No.41]] / 次: [[報告会No.43]] / [[週報_索引]]

## 前回の報告

- シュミレーションモデルの作成(回転速度の上昇を再現)
- モデルを簡素化してシュミレーション
- 角度伝達誤差と7角形の滑車の振動モデル

## 今回の報告項目

- モデルを簡素化してシュミレーション
- シュミレーションモデルの修正(モータ粘性摩擦Dmを回転角度に依存)
- 角度伝達誤差と7角形の滑車の振動モデル（修正）

## モデルを簡素化してシュミレーション

### モデル図
モータの回転速度が上昇する原因を探すため、モデルの簡易化を行った。
モータの回転トルク、減速機、滑車、チェーンの荷重変動、荷重に絞り、運動方程式を立式し、状態方程式を基にシュミレーションを行う予定である。図をFig.にしめす。

> [図] 簡易化モデル（kaniban.png）

### 運動方程式
ロータ・滑車・荷重の 3 つだけである．

(C) ロータは、

$$
J_m \dot{\omega}_m = K_t i_q - \frac{1}{R_g}\tau_s - D_m \omega_m
$$

(A) 滑車は、

$$
J_l \dot{\omega}_l = \tau_s - r f_l - D_l \omega_l
$$

(F) 荷重は、

$$
m_L \ddot{x}_l = \left(m_L - \rho r\,\theta_p\right) g - f_l
$$

となる．$\tau_s$ は減速機から滑車へ伝わるトルク，$f_l$ はチェーン張力，
$m_L = m_l + m_{h0}$ はチェーンと荷重の総質量 (定数) である．
式 () の重力項が $\theta_p$ に依存するのは，巻き上げた分だけ
垂下チェーンが軽くなるためで，$m_h = m_{h0} - \rho r\theta_p$ に対応する．

チェーンが伸びないことと，荷が上がる向きを正にとることから，

$$
\omega_l = \frac{\omega_m}{R_g},
  \qquad
  x_L \equiv -x_l = r\,\theta_p,
  \qquad
  v_L = r\,\omega_l = \frac{r}{R_g}\,\omega_m
$$

である．$x_L$ はチェーンの巻き取り長さである。

### 内部変数の消去
未知の内部変数は $\tau_s$ と $f_l$ の 2 つである．次の順に消す．

**手順 1**　式 () を $f_l$ について解く ($\ddot{x}_l = -\dot{v}_L$ に注意)：

$$
f_l = m_L \dot{v}_L + \left(m_L - \rho r\,\theta_p\right) g
$$

**手順 2**　式 () を $\tau_s$ について解く：

$$
\tau_s = J_l \dot{\omega}_l + r f_l + D_l \omega_l
$$

**手順 3**　式 () を式 () に代入する：

$$
J_m \dot{\omega}_m
  = K_t i_q - D_m \omega_m
  - \frac{1}{R_g}\Bigl( J_l \dot{\omega}_l + r f_l + D_l \omega_l \Bigr)
$$

**手順 4**　式 () で $\omega_l = \omega_m/R_g$，
$\dot{v}_L = (r/R_g)\dot{\omega}_m$ と置き，式 () も代入する：

$$
J_m \dot{\omega}_m
  = K_t i_q - D_m \omega_m
  - \frac{J_l}{R_g^2}\dot{\omega}_m
  - \frac{D_l}{R_g^2}\omega_m
  - \frac{r}{R_g}\left\{ m_L \frac{r}{R_g}\dot{\omega}_m
      + \left(m_L - \rho r\,\theta_p\right) g \right\}
$$

**手順 5**　$\dot{\omega}_m$ の項を左辺に集める：

$$
\boxed{\;
  J_{eq}\,\dot{\omega}_m = K_t i_q - D_{eq}\,\omega_m - \tau_{load}
  \;}
$$

$$
J_{eq} = J_m + \frac{J_l + m_L r^2}{R_g^2},
  \qquad
  D_{eq} = D_m + \frac{D_l}{R_g^2},
  \qquad
  \tau_{load} = \left(m_L - \rho r\,\theta_p\right)\frac{g r}{R_g}
$$

モーター動力学運動方程式の
$J_{eq}\dot{\omega}_m = K_t i_q - T_{load} - F_{clmb} - D_m \omega_m$ と同じ形になった．
**滑車側の $J_l$ と $D_l$ はどちらも $1/R_g^2$ で縮小されて効く**のが要点である．

## 状態方程式の立式
状態変数は、

$$
\bm{x} =
\begin{bmatrix} \theta_p & \omega_m \end{bmatrix}^{\mathrm{T}},
\qquad
\bm{u} = \begin{bmatrix} i_q\end{bmatrix},
\qquad
\bm{y} = \begin{bmatrix} f
 \omega_m \end{bmatrix}
$$

とおいた。$\dot{\theta}_p = \omega_l = \omega_m/R_g$ である。
状態方程式にすると、

$$
\dot{\bm{x}} =
  \underbrace{\begin{bmatrix}
    0 & \dfrac{1}{R_g}
[8pt]
    \dfrac{k_g}{R_g J_{eq}} & -\dfrac{D_{eq}}{J_{eq}}
  \end{bmatrix}}_{A}\bm{x}
  + \underbrace{\begin{bmatrix} 0
[6pt] \dfrac{K_t}{J_{eq}} \end{bmatrix}}_{B} \bm{u}
  + \underbrace{\begin{bmatrix} 0
[6pt] -\dfrac{m_L g r}{R_g J_{eq}} \end{bmatrix}}_{\bm{e}}
$$

を得る．ここで重力 $\bm{e}$ は State-Space が直接持てないので，既存モデルと同様に
「常に 1 の入力」として $\dot{\bm{x}} = A\bm{x} + [\,B\ \ \bm{e}\,][\,i_q\ \ 1\,]^T$
と拡張する．

### 出力方程式
出力は 8 次モデルと同じ 2 出力構成 $\bm{y} = [\,f_l\ \ \omega_m\,]^T$ とする．
$\omega_m$ は状態そのものなので第 2 行は $[\,0\ \ 1\,]$ でよい．問題は $f_l$ である．

手順 1 で得た

$$
f_l = m_L \dot{v}_L + \left(m_L - \rho r\,\theta_p\right) g
  \tag{\ref{eq:step1}}
$$

に残っている $\dot{v}_L$ を，$\theta_p,\ \omega_m,\ i_q$ だけで書き直せばよい．

まず式 () の $v_L = (r/R_g)\omega_m$ を微分して

$$
\dot{v}_L = \frac{r}{R_g}\,\dot{\omega}_m
$$

とし，その $\dot{\omega}_m$ を運動方程式 () から求める：

$$
\dot{\omega}_m
  = \frac{1}{J_{eq}}\left\{ K_t i_q - D_{eq}\,\omega_m
    - \left(m_L - \rho r\,\theta_p\right)\frac{g r}{R_g} \right\}
$$

これを式 () にそのまま代入する：

$$
f_l = \frac{m_L r}{R_g J_{eq}}
    \left\{ K_t i_q - D_{eq}\,\omega_m
    - \left(m_L - \rho r\,\theta_p\right)\frac{g r}{R_g} \right\}
    + \left(m_L - \rho r\,\theta_p\right) g
$$

あとは展開して整理する．$\kappa \equiv m_L r/(R_g J_{eq})$ とおくと

$$
\begin{aligned}
f_l &= \kappa K_t i_q - \kappa D_{eq}\,\omega_m
     - \kappa\frac{g r}{R_g}\left(m_L - \rho r\,\theta_p\right)
     + \left(m_L - \rho r\,\theta_p\right) g \notag
[2pt]
      &= \kappa K_t i_q - \kappa D_{eq}\,\omega_m
     + \left(m_L - \rho r\,\theta_p\right) g
       \underbrace{\left(1 - \frac{\kappa r}{R_g}\right)}_{\textstyle \equiv\, 1-\beta}
\end{aligned}
$$

と，重力の 2 項が $\left(m_L - \rho r\theta_p\right)g$ でくくれる．ここで

$$
\beta \equiv \frac{\kappa r}{R_g} = \frac{m_L r^2/R_g^2}{J_{eq}}
$$

である。最後に $\left(m_L - \rho r\theta_p\right)$ を展開して項ごとに分ければ

$$
f_l = \underbrace{-\rho r g\,(1-\beta)}_{\theta_p\ \text{の係数}}\,\theta_p
      \;\underbrace{-\,\kappa D_{eq}}_{\omega_m\ \text{の係数}}\,\omega_m
      \;+\;\underbrace{\kappa K_t}_{i_q\ \text{の係数}}\,i_q
      \;+\;\underbrace{m_L g\,(1-\beta)}_{\text{定数}}
$$

となる．$\omega_m$ の行は $\omega_m$ そのものだから，並べて

$$
C = \begin{bmatrix} -\rho r g (1-\beta) & -\kappa D_{eq}
 0 & 1 \end{bmatrix},\quad
  D = \begin{bmatrix} \kappa K_t
 0 \end{bmatrix},\quad
  \bm{d}_e = \begin{bmatrix} m_L g (1-\beta)
 0 \end{bmatrix}
$$

を得る．定数項があるので出力側も
$\bm{y} = C\bm{x} + [\,D\ \ \bm{d}_e\,][\,i_q\ \ 1\,]^T$ の拡張系で扱う．

### Simlinkのシュミレーションモデル
シュミレーションモデルをFig.に示す。

> [図] シュミレーションモデル（簡易化）（model_2ji.png）

### シュミレーション結果

> [図] 5kgのシュミレーション結果（SimpleLift_5kg.eps）

> [図] 30kgのシュミレーション結果（SimpleLift_30kg.eps）

## シュミレーションモデルの修正(モータ粘性摩擦Dmを回転角度に依存)
これまでは、モータの粘性摩擦$D_m$を時変的にすることで、シュミレーションの回転速度$\omega_m$を実機と一致させていた。
電流指令値のステップ入力からの経過時間を$\tau$とし、2次式で減らす形である。

$$
D_m(\tau) = D_{m0}\left(1 - c_{D1}\tau - c_{D2}\tau^{2}\right)
$$

ここで $D_{m0}$ は $\tau = 0$ における粘性摩擦係数 $[\mathrm{Nm/(rad/s)}]$、
$c_{D1}\ [\mathrm{s^{-1}}]$ および $c_{D2}\ [\mathrm{s^{-2}}]$ は減少係数、
$\tau$ は電流ステップからの経過時間 $[\mathrm{s}]$ である。

しかし、この式には無理がある。$\tau$は機械の状態ではなく、外から与える時刻でしかない。
実際には、止まっている間に摩擦が減る理由はない。

そこで、時変的ではなく、モータが実際に回った量に依存させた式$D_m(\theta)$に変更した。

$$
D_m(\theta) = D_{m0}\left(1 - c_{\theta 1}\theta - c_{\theta 2}\theta^{2}\right)
$$

ここで$\theta$はステップ入力からの累積モータ回転角$[\mathrm{rad}]$である。

### モデルの構築
状態方程式は既存の8次のままである。

$D_m$は$A$行列の中に埋め込まれているので、State-Spaceブロックに数値を渡した時点で
固定されてしまい、運転中に変化させることができない。
そこで、粘性摩擦を$A$行列から外し、$i_q$ポートへ等価な電流として注入する。

粘性摩擦は$\omega_m$に比例する項なので、$A$行列のうち$\omega_m$の列、
すなわち第5列にしか現れない。$D_m$を含む項だけを取り出すと

$$
\bigl[A(D_m)-A(0)\bigr]_{(:,5)}
  = -D_m
    \begin{bmatrix}
    0 & 0 & \dfrac{1}{J_b} & 0 &
    \dfrac{J_m+J_b}{J_b J_m} & \dfrac{D_b}{J_b} & -\dfrac{1}{J_b} & 0
  \end{bmatrix}^{\mathsf T}
$$

である($A(0)$は$D_m=0$とした$A$行列)。一方、$B$行列で$i_q$にかかるのは第1列なので

$$
B_{(:,1)} = K_t
  \begin{bmatrix}
    0 & 0 & \dfrac{1}{J_b} & 0 &
    \dfrac{J_m+J_b}{J_b J_m} & \dfrac{D_b}{J_b} & -\dfrac{1}{J_b} & 0
  \end{bmatrix}^{\mathsf T}
$$

となる。並びが要素ごとに完全に同じで、$A$側は$-D_m$倍、$B$側は$K_t$倍されているだけである。
したがって

$$
\bigl[A(D_m)-A(0)\bigr]_{(:,5)} = B_{(:,1)}\cdot\left(-\frac{D_m}{K_t}\right)
$$

と書ける。第5列以外は両辺とも0なので、$e_5^{\mathsf T}x = \omega_m$となる単位ベクトル

$$
e_5^{\mathsf T} = \begin{bmatrix} 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \end{bmatrix}
$$

を使って行列全体に書き直すと

$$
\boxed{\;A(D_m)-A(0) = B_{(:,1)}\left(-\frac{D_m}{K_t}\right)e_5^{\mathsf T}\;}
$$

となる。これを状態方程式に代入すると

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

となり、$A$を$D_m=0$で組み直したうえで$i_q$から$D_m\omega_m/K_t$を引くことと、
$D_m$を$A$に入れたままにすることが、まったく同じであることが分かる。
$1/K_t$はトルクを電流に読み替えるための係数である。

ここで重要なのは、この関係が$D_m$の**値**についてのものであり、
$D_m$を何の関数として与えるかには一切関わらないという点である。
したがって引数が経過時間$\tau$であっても累積回転角$\theta$であっても
そのまま成立し、$D_m(\theta)$に差し替えても状態方程式を組み直す必要はない。

$\theta$を作るために状態を1つ増やし、$x_9 = \theta$とする。
8次の物理部分は変えていないので、増えた行は純粋な積分器である。

$$
i_q^{\mathrm{eff}} = i_q - \frac{F_{\mathrm{clmb}}}{K_t}\mathrm{sign}(\omega_m)
    - \frac{D_m(\theta)}{K_t}\omega_m
$$

### Simlinkモデル

> [図] Simlinkのモデル(粘性摩擦$D_m(\theta)$)（simmodel_8ji.png）

### パラメータの同定
同定は、実機の回転速度のデータに対して MATLAB の polyfitを用いて最小二乗法を行い、だいたいの当たりを付けてから、Nelder–Mead 法で最適化を行った。
Nelder–Mead法とは、変数の数より1つ多い点の集まりを作り、いちばん悪い点を良い方向へ折り返しながら少しずつ縮めていく探索法。微分（勾配）を計算しなくてよいのが特徴。
探索する変数は5個であり、最適化を行った。

$$
q = \left[
    D_{m0},\;
    c_{\theta 1}^{(5kg)},\; c_{\theta 2}^{(5kg)},\;
    c_{\theta 1}^{(30kg)},\; c_{\theta 2}^{(30kg)}
  \right]
$$

同定結果をTable.に示す。

> [表] 同定された粘性摩擦パラメータ(角度依存)
```latex
\begin{tabular}{lcc}

    & 5\,kg & 30\,kg

    $D_{m0}$ $[\mathrm{Nm/(rad/s)}]$    & \multicolumn{2}{c}{$1.9733 \times 10^{-3}$}

    $c_{\theta 1}$ $[\mathrm{1/rad}]$   & $5.7845 \times 10^{-4}$ & $3.0461 \times 10^{-4}$

    $c_{\theta 2}$ $[\mathrm{1/rad^2}]$ & $-1.9733 \times 10^{-7}$ & $-1.8121 \times 10^{-7}$

  \end{tabular}
```

### シュミレーション結果
Fig.に同定された粘性摩擦係数と、実機速度から求めた粘性摩擦トルクの時間変化を示す。
上段は同定された粘性摩擦係数 $D_m(\tau)$、中段は実機のモータ回転速度 $\omega_m^{\text{exp}}$、下段はその積である粘性摩擦トルク $D_m\omega_m^{\text{exp}}$。

> [図] 同定された粘性摩擦係数と、実機速度から求めた粘性摩擦トルク(横軸は累積回転角$\theta$)（MoonLifter_Dm.png）

シュミレーション結果をFig.とFig.に示す。

> [図] 荷重5kgのシュミレーション結果（MoonLifter_5kg.png）

> [図] 荷重30kgのシュミレーション結果（MoonLifter_30kg.png）

### 粘性摩擦の違和感
以前、実機をP制御で動作させ、クーロン摩擦と粘性摩擦の同定を行った際の、結果を以下に示す。

> [図] P制御での摩擦曲線(0kgと30kgの荷重)（fricmap.png）

> [図] P制御で測った摩擦曲線と、現モデル Dm(Theta)の摩擦曲線(0kgと30kgの荷重)（fricmap2.png）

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

チェーンが噛み合っている角(頂点)は，滑車の中心から常に同じ距離 $R$ にある．
これは滑車が回転しても変わらない．

一方でチェーンはまっすぐ下に張られているので，チェーンが送り出される速さは，
噛み合い点の動きのうち「まっすぐ下向きの成分」だけで決まる．

噛み合い点が動く速さ自体は「$R \times$ 回転の速さ」でいつも同じである．
ただし動く向きは回転とともに変わっていくので，チェーンの方向(まっすぐ下)と
向きが揃っているとき(角が真横に来たとき)は速さがそのままチェーンに伝わり，
向きが傾く(角と角の間に近づく)につれて，下向きの成分は少しずつ小さくなる．
一番傾いたとき，下向きの成分は真横のときの 0.901 倍まで小さくなる．

つまり変わっているのは「中心からの距離」ではなく，「噛み合い点の速さのうち，
チェーンに伝わる割合」である．滑車が 1 回転する間に，これが 7 回繰り返される．
これが 7 角形の滑車による振動であると考えた．

### 7 角形の滑車の振動の式

#### チェーンに伝わる速さの割合
角の数を $n=7$，滑車の中心から角までの距離を $R$ とする．
噛み合い点の速さのうち，チェーンの方向(下向き)に伝わる割合を，
仮想的な半径 $r_{\mathrm{eff}}$ として表すと式 () になる．

$$
r_{\mathrm{eff}}(\psi) = R\cos\psi
$$

$r_{\mathrm{eff}}$ は実際の距離ではなく，「半径 $r_{\mathrm{eff}}$ の丸い滑車と同じ速さで
チェーンを送る」という意味の，計算上の量である．
$\psi$ は，噛み合っている角が真横の位置からどれだけ回転したかを表す角度である．
角と角の間隔は $360^{\circ} \div 7 = 51.4^{\circ}$ なので，
$\psi$ は $-25.7^{\circ}$ から $+25.7^{\circ}$ までを繰り返す．
$\psi = 0^{\circ}$(角が真横で，噛み合い点の動く向きがチェーンの向きと一致)のとき
$r_{\mathrm{eff}} = R$ で一番速く，
$\psi = \pm25.7^{\circ}$(角と角の間で，次の角に切り替わる直前)のとき
$r_{\mathrm{eff}} = 0.901R$ で一番遅い．

図で見ると，噛み合い点は中心から常に同じ距離 $R$ にあるまま円弧の上を動き，
チェーン方向(下向き)に伝わる速さは，角が回った分だけ速度ベクトルが傾くことで
決まる．Fig.にこの様子を示す．

> [図] 滑車上の速度ベクトルの傾き

角が真横($\alpha=0$)のとき，速度ベクトルはチェーンの方向(下向き)とぴったり揃っており，
速さがそのままチェーンに伝わる．角が回転すると，速度ベクトルも同じ角度 $\alpha$ だけ傾く．
これを (b) のように直角三角形にすると，斜辺が噛み合い点の実際の速さ，
鉛直な辺(緑)がチェーンに伝わる速さ，横の辺(茶)が伝わらない分になる．
$\alpha=25.7^{\circ}$ のとき，鉛直な辺の割合は $\cos25.7^{\circ}=0.901$ となり，
これが式 () の $r_{\mathrm{eff}}=R\cos\psi$ が最小になる値 $0.901R$ の正体である．

#### 平均するとどれだけ送るか
チェーンに伝わる速さの割合は変わり続けるが，1 回転あたりに送るチェーンの長さは決まっている．
そこから逆算した「平均の半径」$\bar{R}$ は式 () になる．

$$
\bar{R} = \frac{R\sin\alpha}{\alpha} = 0.967\,R,
  \qquad \alpha = \frac{180^{\circ}}{n} = 25.7^{\circ}
$$

つまり 7 角形の滑車は，1回転で見れば半径 $0.967R$ の丸い滑車と同じだけチェーンを送る．

#### 回転角のずれ
平均の半径で計算した送り量と，実際の送り量にはずれがある．
このずれを回転角に直したものを $\theta_{err,poly}$ とすると，式 () になる．

$$
\theta_{err,poly}(\psi) = \frac{\alpha}{\sin\alpha}\sin\psi - \psi
$$

これが 7 角形の滑車の振動の式である．
大きさは最大で $\pm5.92$ [mrad]，角度でいうと $\pm0.34^{\circ}$ である．

#### フーリエ正弦級数に展開
式 () はきれいな正弦波ではなく，少しゆがんだ波である．
そのままでは扱いにくいので，正弦波の足し合わせに直したものが式 () である．

$$
\theta_{err,poly} = \sum_{k=1}^{K} a_k \sin\left(k\left(n\theta_p + \phi_p\right)\right),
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

なお，7 角形の影響は本当はチェーンに伝わる速さの変化として入るものであり，
滑車の半径そのものが変わるわけではない．それを角度伝達誤差と同じ場所(回転角のずれ)
に足しているので，この式は近似である．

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

## 議事録(先生とのMT、2026-09-09)
- 実機で取得した回転速度とトルクの図からルックアップテーブルを作って、シュミレーションすると回転速度が一致したのは良い発見だ。では、その2次曲線をルックアップテーブルではなく、2次式にしてみよう。
- y=ax^2+bx+cみたいな感じ。おそらく、τ=Dmω^2+Dmω+Fclmbかなと思う。
- また、1つ検討したいことがあって、粘性摩擦とクーロン摩擦はP制御で同定したんだけど、チェーンの巻き取り長さは考慮していないから、縦軸のトルクはKtiqから荷重分を引いているけどチェーンの荷重分も引かないといけないかも。すると二次曲線ではなく、直線になるかもしてない。検討してみて

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[2026-08-01_摩擦同定の測定方法]]
- [[2026-08-19_モータ速度不一致と摩擦の時間変化]]
- [[2026-09-01_摩擦の時変を角度依存・テーブル・2次式で表す検討]]
- [[角度伝達誤差と7角形滑車の次数解析]]
- [[7角形滑車の振動式と報告書の修正]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
- [[SimpleLift2次モデルの立式とチェーンの影響]]
