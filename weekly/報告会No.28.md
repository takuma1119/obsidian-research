---
date: 2026-05-13
tags: [週次, MoonLifter]
source: 週報LaTeX 260513/Report_Template.tex
report_no: 28
aliases: [No.28, 報告書No.28, 2026-05-13]
---
# 報告会No.28(2026-05-13)

前: [[報告会No.27]] / 次: [[報告会No.29]] / [[週報_索引]]

## 前回の報告

- 速度値の取得について
- ロードセル値をFFT解析

## 今回の報告項目

- ロードセル値をFFT解析
- 速度値をFFT解析
- 滑車周りの振動

## ロードセル値をFFT解析

> [図] 周波数解析結果（roadsell_all.eps, roadsell_all_3.eps）

## 速度値をFFT解析

> [図] 速度値のFFT解析結果（velocity_all.eps）

## 滑車周りの振動
滑車が1回転すると7回角が遷移するので7回の衝撃とトルク変動が発生する。基本周波数は$7\omega_m$である。

角度伝達誤差の近似式は

$$
\theta_{err} = \delta_1 \sin\left(7\omega_m t + \phi_1\right) + \delta_2 \sin\left(14\omega_m t + \phi_2\right)
$$

となる。

7角形の滑車の回転モーメントは、

$$
J(\theta) = J_A + (M_l + \rho (h_1 + 2A -R\theta ) + \rho h_2)R^2
$$

と以前求めた。チェーンの重量を荷重$M_l$に含むと、$M_l(\theta)$となり、

$$
\begin{aligned}
J(\theta) &= J_A + M_l(\theta) R^2

  &= 0.437 M_A R^2 + M_l(\theta) R^2
\end{aligned}
$$

となる。

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
