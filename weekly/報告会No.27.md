---
date: 2026-04-30
tags: [週次, MoonLifter]
source: 週報LaTeX 260430/Report_Template.tex
report_no: 27
aliases: [No.27, 報告書No.27, 2026-04-30]
---
# 報告会No.27(2026-04-30)

前: [[報告会No.26]] / 次: [[報告会No.28]] / [[週報_索引]]

## 前回の報告

- 共同研究MT
- 門型フレームの組み立て完了
- 安全対策
- P制御
- ロードセルの値を取得

## 今回の報告項目

- 速度値の取得について
- ロードセル値をFFT解析

## MoonLifterの速度値について
MoonLifterの速度値を取得する方法が間違っていたことが判明した。

まず、ARCSで表示されている速度値[rad/s]の値が過度に小さい疑問を持った。
そこで、ユニパルス株式会社に問い合わせたところ、
「MLからUNINETで出力する値は、荷重値[kg]・回転位置・q軸電流値で、初期状態では速度は出力されません」
と教えていただいた。つまり、今まで速度値と思っていたのは電流値であった。

電流値の部分を速度に変更する方法を教えてもらった。

電流値の部分を速度に変更する方法

1. MinifilterのAppのメニュータブの機能のあるいろいろを開く。

2. SERVO PARAMETER欄のTYPEを9、FUNCを0、VALUE HEXを100と入力

3. VALUE HEXの右のSETボタンをクリック（VALUE float, VALUE intは変更しなくてよい）

> [図] MoonLifterのAppの画面（aaa.png）

検証

q軸電流指令値を1[A]に設定し、検証する。MoonLifterのAppに表示されている速度値はFig.2より約17[mm/s]であった。

MoonLifterのAppに表示されている速度の単位は[mm/s]であるので、mm/sからrad/sへの変換を行う。

内蔵モーターの回転速度を $\omega$ [rpm]，滑車半径を $r=33.4$ [mm]とする。
このとき，速度 $v$ [mm/s] は以下のように表される。

$$
\begin{aligned}
\omega[\mathrm{rpm}] = \left( \frac{60}{2\pi} \right) \cdot g \cdot \frac{v[\mathrm{mm/s}] }{r[\mathrm{mm}] } = \left( \frac{60}{2\pi} \right) \cdot 30 \cdot \frac{17[\mathrm{mm/s}] }{33.4[\mathrm{mm}] } \approx 145.7\ [\mathrm{rpm}]
\end{aligned}
$$

したがって、速度値を17[mm/s]からrpmに変換すると約145.7[rpm]となる。

Fig.3より、約161[rpm]と近しいため、速度は測定できていると検証できた。

> [図] MoonLifterのAppの画面(速度17[mm/s] $\approx$ 145.7\ [rpm])（a.png）

> [図] MoonLifterのAppの画面(速度161[rpm] $\approx$ 16.86[rad/s] $\approx$ 18.8[mm/s])（Screenshot.png）

## ロードセル値をFFT解析
q軸電流指令値を2[A]に設定し、ロードセルの値をFFT解析した。

> [図] ロードセルの時間波形（roadsell1.eps, FFT1.eps）

周波数解析の結果、0Hz付近に大きなピーク成分が確認された。
この成分はオフセットの影響によるものと考えられ、振動特性の評価に対して不要である。
そこで、低周波成分を除去するためにハイパスフィルタを導入した。

```
// 追加のARCSライブラリをここに記述
#include "HighPassFilter.hh"
// 省略
static HighPassFilter<> hpf_vel(6.28, ConstParams::SAMPLING_TIME[0]*1e-9);
// 省略
double roadcell_hpf = hpf_vel.GetSignal(roadcell[1]);
```

フィルタの遮断周波数は6.28 rad/s（約1 Hz）に設定し、サンプリング周期は制御周期とした。

q軸電流指令値を2[A]に設定し、ロードセルの値をFFT解析した。

> [図] ロードセルの時間波形（roadsell2.eps, FFT2.eps）

q軸電流指令値を2.5[A]に設定し、ロードセルの値をFFT解析した。

> [図] ロードセルの時間波形（roadsell3.eps, FFT3.eps）

q軸電流指令値を3.0[A]に設定し、ロードセルの値をFFT解析した。

> [図] ロードセルの時間波形（roadsell4.eps, FFT4.eps）

## 次週やること

- SpeedCalculatorの導入
- 慣性モーメントの立式

<!--links-->
## 関連ノート
- (該当なし)
