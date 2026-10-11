---
date: 2026-04-22
tags: [週次, MoonLifter]
source: 週報LaTeX 260422/Report_Template.tex
report_no: 26
aliases: [No.26, 報告書No.26, 2026-04-22]
---
# 報告会No.26(2026-04-22)

前: [[報告会No.25]] / 次: [[報告会No.27]] / [[週報_索引]]

## 前回の報告

- 巻き取り切った際のエンコーダ値
- CheckAngleSafty の実装
- 門型フレームの追加見積り

## 今回の報告項目

- 共同研究MT
- 門型フレームの組み立て完了
- 安全対策
- P制御
- ロードセルの値を取得

## 共同研究MT
4月15日にユニパルス株式会社と共同研究MTを行った。内容は以下の通りである。

> [図] 写真1（IMG_2364.jpg, IMG_2365.jpg）

7角形のスプロケットと荷重点

チェーンには縦リンクと横リンクがあり、スプロケットのくぼみに横リンクがはまる構造である。
荷重がかかるのは1点であり、その荷重の点が51°回転するごとに変わる.
荷重がかかる角は外接円を通る。
全部慣性モーメントでやれる。F=Mgとトルクの式でできる。三角関数で変動する。

> [図] 7角形のスプロケットの角度遷移（7角形のスプロケットの角度遷移.jpg）

ロードセルの値

MoonLifterはトルクセンサーがない分、ロードセルがついている。
ユニサーボのトルクセンサの値がロードセルの値に置き換わっている。
単位は[Kg]である。GetTorqueを改変することでロードセルの値を取得できるようにする。
また、荷重なしでチェーンをすべて巻き取るとロードセルの値は０になる。
1mあたりのチェーン質量を設定でき、0にするとチェーン重量の補償はなしとなる。
ギアは30:1の波動歯車装置であり、角度伝達誤差が生じている。

研究の目標

ロードセルの値が一定になること。もしくは、荷重に1軸の加速度センサを組み合わせて、加速度の変動を抑えることである。

## 門型フレームの組み立て完了
追加で注文した部品が届き、門型フレームの組み立てが完了した。

前後方向の剛性が高まったので梁のたわみがなくなった。

> [図] 門型フレーム（IMG_9922.jpg）

## 安全対策
先週行った安全対策に加えて、ARCSの電流指令値モードからリモコン制御へ切り替える巻き取り設定を追加した。

> [図] MLの設定によるARCSからリモコン制御へ切り替える設定値（a.png）

- (非常停止)巻き取り長さ上限200mm

- 巻き取りリミット220mm

- ARCSの上限設定231mm
-  　　↑
-  可動範囲
-  　　↓
- ARCSの下限設定1845mm

- 繰り出しリミット1870mm

- (非常停止)繰り出し長さ下限1900mm

## P制御
ARCSにてP制御を行うコードを以下に示す。

```
#include "StepWave.hh"
// 制御用定数設定
constexpr double Kp = 5.0;//比例ゲイン
// 制御用変数宣言
double wlref = 0.0;
// ここに制御アルゴリズムを記述する
wlref = 0.1*StepWave(2,t);//速度指令生成2秒後にステップが出る
iqref[1] = Kp * (wlref - Velocity[1]);// [A,Nm] 電流指令
```

> [図] P制御の波形(Velocity:角速度応答、wlref:角速度目標値、iqref:電流指令値)（seitennhanntennnasi.png）

無荷重で動作させている。
速度指令値はステップで0.2[rad/s],比例ゲインは5.0で設定した。
速度応答が目標値に対して正負が逆になっている。
速度応答の正負を逆にすると、0.2[rad/s]に近づきP制御ができていると考える。

そこで、GetPositionAndVelocity関数のPositionとVelocityの符号を逆にすることで、速度応答の正負を逆にしてみる。

```
void GetPositionAndVelocity(
			ArcsMat<EquipParams::ACTUATOR_NUM, 1>& Position,
			ArcsMat<EquipParams::ACTUATOR_NUM, 1>& Velocity
		){
			// ここにエンコーダ，速度演算結果とPosition，Velocityベクトルとの関係を列記する
			std::array<double, EquipParams::ACTUATOR_NUM> PositionRes, VelocityRes;
			Uniservo.GetFullPosition(PositionRes);
			Uniservo.GetVelocity(VelocityRes);
			Position.LoadArray(PositionRes);
			Velocity.LoadArray(VelocityRes);
			Position=-Position;
			Velocity=-Velocity;
		}
```

> [図] P制御の波形(正負を逆にする)（Kp5wref02.png）

正負を逆にすることで、速度目標値と符合が合うようになった。
しかし、目標値に対して大きめの定常偏差が生じた。電流指令値や回転方向（巻き取り）は正負を逆にする前と同じであった。

MoonLifterのAppを用いて、繰り出しと巻き取りのq電流指令値の正負を確認したところ、ARCSの波形と逆であることが分かった。
ARCSでは、電流指令値が正のときに巻き取り、負のときに繰り出しであった。
つまり、ARCSとMoonLifterでは符号がすべて逆であることが分かった。

> [図] MoonLifterのAppを用いて、繰り出し(青色)と巻き取り(黄色)のq電流指令値の正負を確認（ML-65K_C370112_20260421_trace.png）

## ロードセルの値を取得
ロードセルの値を取得するため、GetLoadCell関数を作成し、値の取得に成功した。荷重は約15[kg]を用いている。

> [図] ロードセルの取得（Screenshot.png）

実装の作業は以下の通りである。

- ARCS6のlibにあるUSV-PCIEをMoonLifterのequipにコピーして、MoonLifter-PCIE7を作成
- USVをMOONLIFTERに変更し、GetTorqueをコメントアウトし、GetLoadCellを実装
- ロードセルの相対要素番号をIDX\_LOAD = 2で定義
- MoonLifterのInterfaceFunctionもGetLoadCellを実装し、Uniservoのクラス名をMoonLifterに変更
- ControlFunctionsでGetLoadCellを呼び出して、ロードセルの値を取得

## 次週やること

- ARCSとMoonLifterの符号を合わせる
- 三角関数的な変動が存在するか、また角度伝達誤差が生じているかを確認するため、電流指令値を用いて一定速度で巻き上げを行う。その際、エンコーダおよびロードセルの値を取得し、得られたデータに対してFFT解析を実施する。
- 慣性モーメントの立式

<!--links-->
## 関連ノート
- [[角度伝達誤差と7角形滑車の次数解析]]
