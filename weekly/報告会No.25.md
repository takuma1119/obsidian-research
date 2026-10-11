---
date: 2026-04-08
tags: [週次, MoonLifter]
source: 週報LaTeX 260408/Report_Template.tex
report_no: 25
aliases: [No.25, 報告書No.25, 2026-04-08]
---
# 報告会No.25(2026-04-08)

前: [[報告会No.24]] / 次: [[報告会No.26]] / [[週報_索引]]

## 前回の報告

- ARCSにて電流指令地制御を行う
- 4月購入予定物品リスト

## 今回の報告項目

- 巻き取り切った際のエンコーダ値
- CheckAngleSaftyの実装
- 門型フレームの追加見積り

## 巻き取り切った際のエンコーダ値
巻き取りが完了した際，エンコーダの値が $0\,[\mathrm{rad}]$ となることを確認した．

MLのリモコンを用いて巻き取りを試みたが，巻き取り完了前に停止してしまい，完全に巻き切ることはできなかった．

そこで，巻き取り完了直前の複数のエンコーダ値を取得し，巻き取り完了時のエンコーダ値を推定した．

その結果，巻き取り切った際のエンコーダ値は $0\,[\mathrm{rad}]$ になると予測する。

> [図] MLの設定による非常停止の設定値（1.png）

## CheckAngleSaftyの実装
バランサがチェーンを巻き取り過ぎないように制限を設けた。

まずムーンリフターの設定で、繰り出し長さ上限と下限を設定できるため、設定した。

> [図] MLの設定による非常停止の設定値（a.png）

次に、ARCSのコード上で、繰り出し長さが上限と下限を超えないように制限を設けた。

```
static constexpr double POSITION_LIMTOP  = -1650;		//!< [rad]    緊急停止角度(1845mm)
static constexpr double POSITION_LIMDOWN  = -200;		//!< [rad]    緊急停止角度(231mm)
```

```
//! @brief 可動範囲の安全確認（範囲外になると緊急停止）
//! @param[in]	JointAngle	[rad] 角度ベクトル[th1]
void MoonLifter::CheckAngleSafety(const ArcsMat<N_AX,1>& JointAngle) const
// 可動範囲監視
arcs_assert(POSITION_LIMTOP < JointAngle[1] && JointAngle[1] < POSITION_LIMDOWN);	// 可動範囲チェック 1S軸
```

```
Interface.GetPositionAndVelocity(thm, Velocity);
// 角度安全確認
Robot.CheckAngleSafety(thm);
// ここに制御アルゴリズムを記述する
iqref[1] = -1;	// [A,Nm] 電流指令
```

つまり、バランサの設定とARCSのコードの両方で、安全対策を行った。

- ML本体上限設定200mm

- ARCSの上限設定231mm
-  　　↑
-  可動範囲
-  　　↓
- ARCSの下限設定1845mm

- ML本体下限設定1900mm

動作確認

CheckAngleSaftyが正常に動作することを確認した。

> [図] 上限値制限による非常停止の動作（Top.png）

> [図] 下限値制限による非常停止の動作（Down.png）

## 門型フレームの追加見積り
門型フレームの補強のため、追加で部品の見積りを行った。

## 今後の予定

- 速度P制御の実装
- ロードセルの値を取得する方法をユニパルスに問い合わせる

<!--links-->
## 関連ノート
- (該当なし)
