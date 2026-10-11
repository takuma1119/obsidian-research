---
date: 2026-09-30
tags: [週次, MoonLifter]
source: 週報LaTeX 260930/Report_Template.tex
report_no: 44
---
# 報告会No.44(2026-09-30)

前: [[報告会No.43]] / 次: [[報告会No.45]] / [[週報_索引]]

## 前回の報告

- シュミレーションモデルの修正(モータ粘性摩擦Dmを回転速度に依存)
- 摩擦曲線
- 動作時間における回転速度の変化

## 今回の報告項目

- 簡易化モデルでのシュミレーション結果
- 次の項目

## 簡易化モデルでのシュミレーション結果
摩擦曲線は動作状況によって変化するので、動作から3回の摩擦曲線の平均を用いています。
簡易モデルのSimlinkモデルを示す。State-Spaceブロックからブロック線図に書き直しました。

> [図] 簡易モデルのSimlinkモデル（model_cropped.pdf）

評価対象とする30kgのシュミレーション結果を示す。

> [図] 30kgのシュミレーション結果（）

この簡易モデルに、角度伝達誤差と7角形の滑車の振動モデルを組み込む。

> [図] 簡易モデルのSimlinkモデル(振動モデルあり)（）

振動モデルは、角度伝達誤差と7角形の滑車の振動モデルを組み合わせたものである。

$$
\theta_{err} = \delta \sin\left(2\omega_m t + \phi\right)
               + \sum_{k=1}^{K} a_k \sin\left(k\left(\frac{n}{R_g}\omega_m t + \phi_p\right)\right)
$$

実機では、7角形の滑車由来の振動は3次まで明確にピークが立っていたので、3次まで考慮すると、

$$
\begin{aligned}
\theta_{err} &= \theta_{err,ATE} + \theta_{err,poly}

  &= \delta \sin(2\omega_m t + \phi)
  + \delta_{p1} \sin\left(\tfrac{7}{R_g}\omega_m t + \phi_{p1}\right)
  + \delta_{p2} \sin\left(\tfrac{14}{R_g}\omega_m t + \phi_{p2}\right)
  + \delta_{p3} \sin\left(\tfrac{21}{R_g}\omega_m t + \phi_{p3}\right)
\end{aligned}
$$

前半が角度伝達誤差，後半が 7 角形の滑車である．式 () を時間で微分すると式 () になる。

$$
\dot{\theta}_{err} = 2\omega_m\delta \cos\left(2\omega_m t + \phi\right)
    + \sum_{k=1}^{K} a_k\, k\, \frac{n\omega_m}{R_g}
      \cos\left(k\left(\frac{n}{R_g}\omega_m t + \phi_p\right)\right)
$$

この振動式をFRAし、次数で見たものを Fig.に示す．

> [図] 振動モデルをFRAし、次数で見た結果（ATEpoly_order_K3.pdf）

シュミレーション結果を示す。

> [図] 30kgのシュミレーション結果(振動モデルあり)（）

モータの回転速度とロードセルをFRAし、次数で見たものを示す。

> [図] シュミレーション結果をFRAし、次数で見た結果（）

<!--links-->
## 関連ノート
- [[MoonLifterの摩擦同定値まとめ]]
- [[2026-09-01_摩擦の時変を角度依存・テーブル・2次式で表す検討]]
- [[FRA_30kg荷重の測定と共振反共振]]
- [[角度伝達誤差と7角形滑車の次数解析]]
- [[7角形滑車の振動式と報告書の修正]]
- [[MoonLifter8次モデルとSimulink実装のメモ]]
- [[SimpleLift2次モデルの立式とチェーンの影響]]
