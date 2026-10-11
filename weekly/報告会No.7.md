---
date: 2025-06-04
tags: [週次, MoonLifter]
source: 週報LaTeX 250604/Report_Template.tex
report_no: 7
aliases: [No.7, 報告書No.7, 2025-06-04]
---
# 報告会No.7(2025-06-04)

前: [[報告会No.6]] / 次: [[報告会No.8]] / [[週報_索引]]

\documentclass[dvipdfmx]{jsarticle}
\usepackage[dvipdfmx]{graphicx}
\usepackage{float}
\usepackage[ppl]{mathcomp}
\usepackage[top=25mm,bottom=5mm,left=10mm, right=10mm,includefoot]{geometry}
\usepackage{subcaption}
\usepackage{setspace}
\usepackage{amsmath,amssymb,bm}
\usepackage{otf}
\usepackage{url}
\usepackage{comment}
\usepackage{ascmac}
\usepackage{fancyhdr}
\usepackage{color}
\usepackage{comment}

\pagestyle{empty}
\pagestyle{fancy}
\renewcommand{\figurename}{Fig.}
\renewcommand{\tablename}{Table.}

\lhead{
	\begin{minipage}{10mm}

		\includegraphics[scale=0.28]{figure/MCLabLogo-Long.eps}
\end{minipage}}

\chead{\large 報告会No.7}
\rhead{\large R7.6.04(Wed)}
\lfoot{\large 長岡技術科学大学 横倉研究室}

\renewcommand{\headrulewidth}{1.5pt}
\renewcommand{\footrulewidth}{1.5pt}

\begin{document}

## 前回の報告

- PI制御の円盤実機検証
- 状態フィードバックと状態オブザーバの円盤実機検証

## 今回の報告項目

- I-P-I-P制御と非線形オブザーバについて勉強

## I-P-I-P制御と非線形オブザーバについて勉強
論文名：「Single Inertialization of a 2-Inertia System Based on Fine Torsional Torque and Sensor-based Resonance Ratio Controllers」

著者：Yuki Yokokura, Kiyoshi Ohishi

I-P制御は、目標値に追従しない。
I-P-I-P制御は、I-P制御にI-P制御を組み合わせたものである。I-P-I-P制御は、目標値に収束する。

I-P-I-P制御のブロック線図をFig.に示す．

> [図] I-P-I-P制御のブロック線図（IPIPブロック線図.png）

シュミレーション結果を、Fig.に示す.パラメータはTable.1に示す論文通りに設計した。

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

$\omega_a$ & 285 rad/s (45.4 Hz)

$\omega_r$ & 341 rad/s (54.3 Hz)

$H_n$ & 1.20

$g_s$ & 400 rad/s

$\omega_1 = \omega_2$ & 400 rad/s

$\zeta_1 = \zeta_2$ & 4.00

$\beta$ & 940

$K_i$ & 31.7

$K_{p1}$ & 0.625

$K_{p2}$ & -0.0278

$J'_m$ & $1.53 \times 10^{-7}\,\mathrm{kgm}^2$

$H$ & 20.1

\end{tabular}
```

> [図] I-P-I-P制御のシュミレーション結果（8-a.eps）

> [図] I-P-I-P制御のシュミレーション結果（8-b.eps）

$t=2.8～3.2$において$\tau_l^{dis}$にステップ信号の外乱を入力したときのI-P-I-P制御のシュミレーション結果をFig.に示す．

> [図] I-P-I-P制御のシュミレーション結果（8-c.eps）

Fig.\ より、I-P-I-P制御では$\tau_l^{dis}$にステップ状の外乱を加えても、目標値へ追従することがわかる。すなわち、外乱の抑圧を確認できた。

## 今後やること

- 陶山さんのユニパルスで発表した共同研究打ち合わせ資料について勉強
- 周期外乱オブザーバーの勉強
- 非線形オブザーバーの勉強
- 考究プレゼンで発表することの内容決め

<!--links-->
## 関連ノート
- (該当なし)
