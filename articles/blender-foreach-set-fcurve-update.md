---
title: "Blender 5.2のforeach_setでキーを打つと、update()忘れでキーの間がずれる"
emoji: "🧊"
type: "tech"
topics: ["blender", "python", "bpy", "numpy", "3dcg"]
published: true
---

![紺色の方眼の上で、点をつなぐ青い波の線と、同じ点を通るのに途中で折れてずれる赤い破線](/images/blender-foreach-set-fcurve-update/hero.png)

BlenderのPythonでキーフレームをまとめて打つ`foreach_set`は、あとにカーブの`update()`を呼ばないと、キーとキーの間の動きがずれます。高さ1.0になるはずのフレームが1.71になりました。エラーは出ません。保存して開き直してもずれたままです。

最後に`update()`を足すと直ります。`fc`は動きのカーブ、`co`はフレームと値を交互に並べた配列です。

```python
fc.keyframe_points.add(キーの数)
fc.keyframe_points.foreach_set("co", co)
fc.update()
```

Blender 4系向けのコードにある`action.fcurves`は、5.2では`AttributeError`になります。`action.fcurve_ensure_for_datablock()`に替えると動きます。

## 環境

- Windows 11、Windows PowerShell 5.1
- Blender 5.2.1 LTS(同梱のPython 3.13.13、NumPy 2.3.4)
- CPUは13th Gen Intel(R) Core(TM) i7-13620H

スクリプトを保存したフォルダーでPowerShellを開き、画面を出さずに動かします。`--factory-startup`を付けると初期設定で起動し、最初から置かれている立方体`Cube`を使えます。

```powershell
$blender = "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe"
& $blender -b --factory-startup --python-exit-code 1 --python old.py
```

`--python-exit-code 1`は、スクリプトが例外で止まったときの終了コードを1にする指定です。付けずに例外を起こすと、終了コードは0でした。

## action.fcurvesはAttributeErrorになる

アクションは動きの入れ物で、中には項目ごとのカーブ(FCurve)があり、キーはカーブの上に並びます。4系までの書き方で、立方体の高さ(`location`の3番目、z)のカーブを作ります。

```python:old.py
import bpy

obj = bpy.data.objects["Cube"]
action = bpy.data.actions.new("Move")
obj.animation_data_create().action = action
fc = action.fcurves.new("location", index=2)
```

```text:出力(抜粋)
AttributeError: 'Action' object has no attribute 'fcurves'
```

[4.5.0のソース](https://github.com/blender/blender/blob/v4.5.0/source/blender/makesrna/intern/rna_action.cc#L2860-L2869)では、`Action`直下の`fcurves`は「legacy」の機能としてまとめられています。5.0.0のソースには、このまとまりがありません。

最後の1行を書き替えます。

```python
fc = action.fcurve_ensure_for_datablock(obj, "location", index=2)
```

同じカーブがあればそれを返し、無ければ作るメソッドです。[ソースにある説明](https://github.com/blender/blender/blob/v5.2.1/source/blender/makesrna/intern/rna_action.cc#L2537-L2546)によると、5系で必要になるレイヤーやスロットも一緒に用意されます。先にアクションをオブジェクトへ割り当てておくことが条件です。このメソッドは4.4.0のソースにもあります。

## キーの間がずれる再現手順

10フレームおきに、高さ0と2を交互に打ちます。先に`add()`でキーの数だけ枠を作り、`foreach_set`に`[1, 0, 11, 2, 21, 0, ...]`の形の配列を渡します。`fc.evaluate(f)`はfフレームでのカーブの値です。

`animation_data_clear()`は、物体に付いているアニメーションを外します。自分のファイルで試すときは、この行に気をつけてください。

```python:gap.py
import bpy
import numpy as np

obj = bpy.data.objects["Cube"]
frames = np.arange(1, 102, 10, dtype=np.float32)  # 1, 11, 21, ... 101
values = np.tile([0, 2], 6)[:len(frames)].astype(np.float32)


def make(update):
    obj.animation_data_clear()
    action = bpy.data.actions.new("Move")
    obj.animation_data_create().action = action
    fc = action.fcurve_ensure_for_datablock(obj, "location", index=2)
    fc.keyframe_points.add(len(frames))
    fc.keyframe_points.foreach_set("co", np.column_stack((frames, values)).ravel())
    if update:
        fc.update()
    return fc


for update in (False, True):
    fc = make(update)
    key = fc.keyframe_points[1]
    print("update()", "あり" if update else "なし")
    print("  handle_left ", [round(x, 2) for x in key.handle_left])
    print("  handle_right", [round(x, 2) for x in key.handle_right])
    print("  z", [round(fc.evaluate(f), 2) for f in range(41, 52)])
```

```powershell
& $blender -b --factory-startup --python-exit-code 1 --python gap.py
```

```text:出力(Blenderの起動と終了の表示は省略)
update() なし
  handle_left  [0.0, 0.0]
  handle_right [0.0, 0.0]
  z [0.0, 1.34, 1.44, 1.54, 1.63, 1.71, 1.78, 1.85, 1.91, 1.96, 2.0]
update() あり
  handle_left  [7.67, 2.0]
  handle_right [14.33, 2.0]
  z [0.0, 0.06, 0.21, 0.43, 0.7, 1.0, 1.3, 1.57, 1.79, 1.94, 2.0]
```

キーのある41と51は両方で同じです。`update()`なしでは、41の次のフレームでいきなり1.34まで上がります。同じキーを`keyframe_insert`で打ったときの値は、`update()`ありと一致しました。

![update()ありの線は0と2の間をなめらかに往復し、なしの破線は同じキーを通りながら直後に大きく跳ねる図](/images/blender-foreach-set-fcurve-update/curve.png)

`update()`なしのカーブのまま`scene.frame_set(46)`でフレームを移すと、立方体の高さも同じだけずれました。

## 原因はハンドルの位置

キーの間の補間は、既定ではベジェ曲線です。曲がり方は、キーごとに左右1つずつあるハンドルの位置で決まります。`add()`で足したキーのハンドルは(0, 0)に置かれていて、`foreach_set("co", ...)`が書くのはキー本体の位置だけです。上の出力でも、11フレーム目のキーのハンドルが0フレームの位置に残っています。

[`fc.update()`のソース](https://github.com/blender/blender/blob/v5.2.1/source/blender/makesrna/intern/rna_fcurve.cc#L746-L753)は、キーを時間順に並べて重複を消します。そのあとハンドルを計算し直します。

## 順番と重複も直る

`order.py`では、順番が崩れていて、11フレームが2回出てくる4つのキーを渡します。

```python:order.py
import bpy
import numpy as np

co = np.array([[21, 0], [1, 0], [11, 2], [11, 5]], dtype=np.float32)

obj = bpy.data.objects["Cube"]
obj.animation_data_clear()
action = bpy.data.actions.new("Move")
obj.animation_data_create().action = action
fc = action.fcurve_ensure_for_datablock(obj, "location", index=2)
fc.keyframe_points.add(len(co))
fc.keyframe_points.foreach_set("co", co.ravel())
print("前", [tuple(k.co) for k in fc.keyframe_points], fc.evaluate(11))
fc.update()
print("後", [tuple(k.co) for k in fc.keyframe_points], fc.evaluate(11))
```

```text:出力
前 [(21.0, 0.0), (1.0, 0.0), (11.0, 2.0), (11.0, 5.0)] 0.0
後 [(1.0, 0.0), (11.0, 5.0), (21.0, 0.0)] 5.0
```

順番が崩れていると、キーを打った11フレームの値も0.0になっていました。同じフレームに2と5を渡した結果、残ったのは後ろに書いた5です。

## 毎フレーム打つと気づきにくい

全部のフレームに時間順でキーを打つと、整数のフレームの値は`update()`なしでも合います。`sin(フレーム × 0.3) × 2`の波を1万フレーム分打って比べると、整数のフレームの差は0でした。

フレームとフレームの中間(1.5や2.5)では、最大0.27ずれました。モーションブラーのようにフレームの間の位置を使う処理では、毎フレーム打っていてもこのずれが出ると考えられます。

## 1万キーを打つ時間

4つの打ち方を、同じ正弦波で測りました。

```python:keys.py
import statistics
import sys
import time

import bpy
import numpy as np


def new_curve(obj):
    obj.animation_data_clear()
    action = bpy.data.actions.new("Move")
    obj.animation_data_create().action = action
    return action.fcurve_ensure_for_datablock(obj, "location", index=2)


def by_keyframe_insert(obj, frames, values):
    obj.animation_data_clear()
    for f, v in zip(frames.tolist(), values.tolist()):
        obj.location.z = v
        obj.keyframe_insert("location", index=2, frame=f)


def by_points_insert(obj, frames, values):
    fc = new_curve(obj)
    for f, v in zip(frames.tolist(), values.tolist()):
        fc.keyframe_points.insert(f, v)


def by_points_insert_fast(obj, frames, values):
    fc = new_curve(obj)
    for f, v in zip(frames.tolist(), values.tolist()):
        fc.keyframe_points.insert(f, v, options={"FAST"})
    fc.update()


def by_foreach_set(obj, frames, values):
    fc = new_curve(obj)
    fc.keyframe_points.add(len(frames))
    fc.keyframe_points.foreach_set("co", np.column_stack((frames, values)).ravel())
    fc.update()


obj = bpy.data.objects["Cube"]
for n in map(int, sys.argv[sys.argv.index("--") + 1:]):
    frames = np.arange(1, n + 1, dtype=np.float32)
    values = np.sin(frames * 0.3) * 2
    for func in (by_keyframe_insert, by_points_insert, by_points_insert_fast, by_foreach_set):
        times = []
        for _ in range(5):
            start = time.perf_counter()
            func(obj, frames, values)
            times.append((time.perf_counter() - start) * 1000)
        print(f"{n:6} {func.__name__:22} {statistics.median(times):9.1f} ms")
```

`--`の後ろに書いた数が、打つキーの数になります。

```powershell
& $blender -b --factory-startup --python-exit-code 1 --python keys.py -- 1000 10000
```

各5回の中央値です。

| 打ち方 | 1,000キー | 10,000キー |
|---|---:|---:|
| `obj.keyframe_insert` | 34.0 ms | 2365.8 ms |
| `keyframe_points.insert` | 31.4 ms | 2339.4 ms |
| `insert`に`FAST`を付け、最後に`update()` | 2.0 ms | 153.1 ms |
| `add`と`foreach_set`、最後に`update()` | 0.1 ms | 0.9 ms |

キーの数を10倍にすると、`keyframe_insert`の時間は約70倍に伸びました。`FAST`は、キーを足すたびにカーブを計算し直すのを省くオプションです。

## すでにずれたファイルを直す

保存済みの`.blend`は、アクションの中の全部のカーブに`update()`をかけます。同じフレームに重なったキーは1つになります。元のファイルは残り、名前に`_fixed`を付けたファイルができます。

```python:fix_file.py
import bpy

count = 0
for action in bpy.data.actions:
    for layer in action.layers:
        for strip in layer.strips:
            for bag in strip.channelbags:
                for fc in bag.fcurves:
                    fc.update()
                    count += 1
print("updated", count)
bpy.ops.wm.save_as_mainfile(filepath=bpy.data.filepath.replace(".blend", "_fixed.blend"))
```

```powershell
& $blender -b bad.blend --python-exit-code 1 --python fix_file.py
```

`gap.py`の`make(False)`で作ったカーブを`bad.blend`に保存して動かすと、46フレームの高さは1.0に戻りました。

種類を`FREE`にして位置を変えたハンドルは、`update()`をかけてもそのままでした。

## foreach_setで出たエラー

配列の長さが合わないと、次のエラーになります。キーが11個あるカーブに、もう一度`add(11)`してから11個分の配列を渡したときの出力です。`add()`は枠を足すので、キーは22個に増えています。

```text
ERROR Array length mismatch (got 22, expected more)
RuntimeError: internal error setting the array
```

`got 22`は渡した数値の個数(11キー×2)です。22個のキーには44個の数値が要ります。

`fcurve_ensure_for_datablock()`は既存のカーブを返すので、すでにあるアクションを使い回すスクリプトを2回動かすとこの形になります。打ち直すときは、`add()`の前に`fc.keyframe_points.clear()`で空にします。

`np.column_stack`の結果を`.ravel()`で1次元にせず渡したときも、同じ`RuntimeError`でした。

補間の種類を`"LINEAR"`のような文字列の並びで渡すと`TypeError: couldn't access the py sequence`になります。番号に直して渡すと通りました。

```python
linear = bpy.types.Keyframe.bl_rna.properties["interpolation"].enum_items["LINEAR"].value
fc.keyframe_points.foreach_set("interpolation", np.full(len(frames), linear, dtype=np.int32))
fc.update()
```

`gap.py`のキーをこれで直線の補間に変えると、41から51フレームの高さは0.2ずつ増えました。

## 試していない範囲

- 5.2.1以外のBlenderでの実行(4.4.0・4.5.0・5.0.0はソースの記載だけ)
- macOSとLinux
- BlenderのScriptingタブでの実行と、グラフエディターでの表示
- モーションブラーを付けたレンダリング
- ボーンやシェイプキーへのキー打ち
- ドライバーのカーブ(`fix_file.py`の対象にも入っていません)
