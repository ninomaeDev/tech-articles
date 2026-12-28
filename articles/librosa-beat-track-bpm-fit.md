---
title: "librosaのbeat_trackで128BPMが129.2になる。拍の時刻に直線を当てて直す"
emoji: "🥁"
type: "tech"
topics: ["librosa", "python", "numpy", "audio", "dtm"]
published: true
---

![机の上のメトロノームと、等間隔の印が並ぶ紙の帯、間隔が少しせまくて右へ行くほどずれていく紙の帯](/images/librosa-beat-track-bpm-fit/hero.png)

128BPMで合成した音源を`librosa.beat.beat_track`に渡すと、返ってくるテンポは129.2。この値で拍を並べると、計算では3分で1.67秒早く終わる。

テンポの値は粗い刻みの上からしか選ばれないんだけど、一緒に返ってくる拍の間隔のほうは全体で見ると合ってる。拍の時刻に直線を当てて傾きからBPMを計算すると、128.00に戻った。足すのは`np.polyfit`の行で、動かせる形の全体は下の`bpm.py`に置いた。

```python
tempo, beats = librosa.beat.beat_track(y=y, sr=sr, units="time")
period, first = np.polyfit(np.arange(len(beats)), beats, 1)
print(60 / period)
```

ただ、140BPMや174BPMの音源だと拍の数え方から違っていて、直線を当てても直らない。こっちは、速さの目安を渡す引数`start_bpm`を変える。

## 環境

- Windows 11、Windows PowerShell 5.1
- Python 3.12.10
- librosa 1.0.0、NumPy 2.5.2、soundfile 0.14.0

下のコマンドで、この3つを同じ版で入れる。

```powershell
python -m pip install librosa==1.0.0 numpy==2.5.2 soundfile==0.14.0
```

このあとの`.py`は全部同じフォルダに置いて、そのフォルダで動かす。

## 再現手順

BPMが分かっている音源をプログラムで合成する。拍ごとにキック、その間にハイハットが入る60秒の4つ打ちで、最初の拍は0.5秒の位置に置く。

```python:make_wav.py
import sys

import numpy as np
import soundfile as sf

SR = 44100
t = np.arange(int(SR * 0.15)) / SR
kick = np.sin(2 * np.pi * (50 * t + 3 * (1 - np.exp(-40 * t)))) * np.exp(-25 * t)
hat = 0.2 * np.random.default_rng(0).standard_normal(len(t)) * np.exp(-120 * t)


def make(bpm, seconds=60, start=0.5):
    y = np.zeros(int(SR * seconds))
    half = 60 / bpm / 2  # 8分音符の長さ(秒)
    for i in range(int((seconds - start - 0.2) / half)):
        s = round((start + i * half) * SR)
        y[s:s + len(t)] += hat if i % 2 else kick + hat
    return y * 0.7


if __name__ == "__main__":
    for bpm in map(float, sys.argv[1:]):
        sf.write(f"click{bpm:g}.wav", make(bpm), SR)
```

```python:default.py
import sys

import librosa

for path in sys.argv[1:]:
    y, sr = librosa.load(path)
    tempo, beats = librosa.beat.beat_track(y=y, sr=sr)
    print(path, sr, tempo, len(beats))
```

```powershell
python make_wav.py 90 120 125 128 130 140 160 174
python default.py click120.wav click125.wav click128.wav click130.wav
```

```text:出力
click120.wav 22050 [117.45383523] 117
click125.wav 22050 [123.046875] 123
click128.wav 22050 [129.19921875] 126
click130.wav 22050 [129.19921875] 125
```

左から、ファイル名、読み込んだあとのサンプリング周波数、テンポ、見つかった拍の数。128と130の音源を分けて作ったのに、同じ数字が返ってきてるんやけど。

テンポは要素が1つの配列で返る。`f"{tempo:.2f}"`と書くと`TypeError: unsupported format string passed to numpy.ndarray.__format__`になるので、数値にするときは`tempo.item()`を使う。

## 原因はテンポの刻み

`beat_track`は音の立ち上がりの強さを512サンプルごと(`hop_length`の既定値)に並べ、その列を1つ、2つとずらして自分自身と比べる。よく重なったずらし幅が1拍の長さになる。`librosa.load`は既定で22050Hzに変換するので、512サンプルは約23ミリ秒。ずらし幅はこの整数倍しか取れない。

[tempo_frequenciesのソース](https://github.com/librosa/librosa/blob/1.0.0/librosa/core/convert.py#L1543-L1548)では、ずらし幅からBPMを`60.0 * sr / (hop_length * ずらし幅)`の形で計算してる。候補を並べてみる。

```python:bins.py
import librosa

freqs = librosa.tempo_frequencies(30, sr=22050, hop_length=512)
for lag in range(18, 24):
    print(lag, round(float(freqs[lag]), 2))
```

```text:出力
18 143.55
19 136.0
20 129.2
21 123.05
22 117.45
23 112.35
```

123.05の次は129.2で、間の値は無い。128も130も、近いのは129.2になる。[テンポを決めるところ](https://github.com/librosa/librosa/blob/1.0.0/librosa/feature/rhythm.py#L467-L469)は、この候補から1つを選んでそのまま返してる。

拍の時刻も同じ約23ミリ秒の刻みに乗ってる。128BPMの1拍は468.75ミリ秒で、`click128.wav`で返ってきた拍の間隔は464.4ミリ秒と487.6ミリ秒の2種類だけだった。1拍ずつ見ると粗いけど、短い間隔と長い間隔が混ざって、長く並べると元のテンポに沿う。

## 拍の時刻に直線を当てる

拍の番号を横、時刻を縦に取ると、テンポが一定の曲なら点はほぼ直線に並ぶ。`np.polyfit`の1次式で当てた傾きが1拍の秒数、60を傾きで割った値がBPMになる。`units="time"`を付けると、拍の位置が秒で返る。

```python:bpm.py
import argparse

import librosa
import numpy as np

p = argparse.ArgumentParser()
p.add_argument("files", nargs="+")
p.add_argument("--start-bpm", type=float, default=120)
args = p.parse_args()

for path in args.files:
    y, sr = librosa.load(path)
    tempo, beats = librosa.beat.beat_track(
        y=y, sr=sr, start_bpm=args.start_bpm, units="time")
    if len(beats) < 8:
        print(path, "拍が足りない")
        continue
    n = np.arange(len(beats))
    period, first = np.polyfit(n, beats, 1)
    gap = np.abs(beats - (first + period * n)).max()
    print(f"{path}  tempo={tempo.item():.2f}  fit={60 / period:.2f}  gap={gap * 1000:.0f}ms")
```

`tempo`はlibrosaが返したテンポ、`fit`は直線から計算したBPM。`gap`は、直線からいちばん離れた拍のずれを表す。

```powershell
python bpm.py click120.wav click125.wav click128.wav click130.wav
```

```text:出力
click120.wav  tempo=117.45  fit=120.00  gap=11ms
click125.wav  tempo=123.05  fit=125.00  gap=13ms
click128.wav  tempo=129.20  fit=128.00  gap=11ms
click130.wav  tempo=129.20  fit=130.00  gap=12ms
```

4つとも作ったときのBPMに戻った。`gap`の11〜13ミリ秒は、刻みの約23ミリ秒の半分くらい。自分の曲を調べるときは、`python bpm.py 曲.wav`のようにファイル名を渡す。

`first`は直線の始まりの時刻で、曲の頭の拍とは限らない。`click128.wav`の`first`は0.992秒だった。音源の拍は0.5秒、0.969秒と並んでいるので、最初の1拍が抜けたうえに約23ミリ秒遅い。上の4つはどれも23〜24ミリ秒遅れていた。譜面や映像の頭を合わせるときは、BPMだけを使って位置は波形で決める。

## 中央値は129.20のまま

拍の間隔の中央値と平均、それに`hop_length`を小さくする方法も、同じ音源で比べた。下の表は`compare.py`の出力に、`bpm.py`で出した直線の値を足したもの。

```python:compare.py
import librosa
import numpy as np

for path in ("click120.wav", "click128.wav", "click130.wav"):
    y, sr = librosa.load(path)
    for hop in (512, 256, 128, 64):
        tempo, _ = librosa.beat.beat_track(y=y, sr=sr, hop_length=hop)
        print(path, "hop", hop, round(tempo.item(), 2))
    _, beats = librosa.beat.beat_track(y=y, sr=sr, units="time")
    print(path, "中央値", round(60 / np.median(np.diff(beats)), 2))
    print(path, "平均", round(60 / np.diff(beats).mean(), 2))
```

| 計算の仕方 | 120BPM | 128BPM | 130BPM |
|---|---:|---:|---:|
| 既定のテンポ(`hop_length=512`) | 117.45 | 129.20 | 129.20 |
| `hop_length=256` | 120.19 | 129.20 | 129.20 |
| `hop_length=128` | 120.19 | 127.60 | 129.20 |
| `hop_length=64` | 120.19 | 127.60 | 130.01 |
| 間隔の中央値 | 117.45 | 129.20 | 129.20 |
| 間隔の平均 | 119.99 | 128.02 | 129.99 |
| 直線 | 120.00 | 128.00 | 130.00 |

中央値は既定のテンポと同じ値だった。間隔が2種類しか無いので、多いほうの1つがそのまま出てくる。

平均はかなり近い。平均は最初と最後の拍だけで決まり、その2つが刻みでずれた分は残る。

## 140BPMが93.33になる

140BPMと174BPMの音源も、同じ`bpm.py`にかける。

```powershell
python bpm.py click140.wav click174.wav
```

```text:出力
click140.wav  tempo=92.29  fit=93.33  gap=12ms
click174.wav  tempo=117.45  fit=116.00  gap=12ms
```

どちらも元の3分の2の値になってる。拍が3つある所を2つと数えた形で、間隔はそろってるから`gap`も小さいまま。`gap`だけ見ていても、この間違いには気づけない。

候補を選ぶときは、[`start_bpm`に近いテンポほど有利になる重み](https://github.com/librosa/librosa/blob/1.0.0/librosa/feature/rhythm.py#L452-L454)がかかる。既定は120。174BPMの音源だと、重なり具合は172.27のほうが上なのに、この重みで117.45が勝ってる。

140BPMのほうは刻みのせいになる。1拍が18.46コマ(1コマは512サンプル)で刻みの間に落ち、1拍半は27.69コマで28に近い。1拍半ずらしたほうがよく重なって、92.29が選ばれた。`hop_length`を256にすると、`start_bpm`は既定のままでも139.67が返る。

どちらの音源も、`start_bpm`を速めにすると戻る。曲に合わせて手で拍を数えて、だいたいの速さを渡す。

```powershell
python bpm.py --start-bpm 170 click140.wav click174.wav click160.wav click90.wav
```

```text:出力
click140.wav  tempo=143.55  fit=140.00  gap=12ms
click174.wav  tempo=172.27  fit=174.00  gap=12ms
click160.wav  tempo=161.50  fit=160.07  gap=169ms
click90.wav  tempo=184.57  fit=180.00  gap=12ms
```

140と174は戻った。90BPMの音源は、今度は倍の180になってる。170は速い曲にだけ渡す。

160は値だけ見ると近いけど、`gap`が169ミリ秒ある。直線から外れた拍があるので、160.07の.07は当てにならない。`--start-bpm 160`にしても同じ値だった。

## gapが大きいときは15秒ごとに見る

`gap`が大きくなる音源をあと2つ用意する。`change.wav`は30秒で128から134BPMに変わる。`break.wav`は128BPMの3分の音源で、60秒から90秒までを無音にした。

```python:make_test.py
import numpy as np
import soundfile as sf

from make_wav import SR, make

sf.write("change.wav", np.concatenate([make(128, 30), make(134, 30)]), SR)
y = make(128, 180)
y[60 * SR:90 * SR] = 0
sf.write("break.wav", y, SR)
```

```powershell
python make_test.py
python bpm.py change.wav break.wav
```

```text:出力
change.wav  tempo=129.20  fit=130.93  gap=337ms
break.wav  tempo=129.20  fit=128.49  gap=215ms
```

拍を15秒ごとに区切って、区切りごとに直線を当てる。

```python:split.py
import argparse

import librosa
import numpy as np

p = argparse.ArgumentParser()
p.add_argument("file")
p.add_argument("--start-bpm", type=float, default=120)
args = p.parse_args()

y, sr = librosa.load(args.file)
tempo, beats = librosa.beat.beat_track(
    y=y, sr=sr, start_bpm=args.start_bpm, units="time")
step = 15  # 15秒ごとに区切る
for begin in range(0, int(beats[-1]), step):
    part = beats[(beats >= begin) & (beats < begin + step)]
    if len(part) < 8:
        continue
    n = np.arange(len(part))
    period, first = np.polyfit(n, part, 1)
    gap = np.abs(part - (first + period * n)).max()
    print(f"{begin:3}s  fit={60 / period:.2f}  gap={gap * 1000:.0f}ms")
```

```powershell
python split.py change.wav
python split.py break.wav
python split.py click160.wav --start-bpm 170
```

```text:change.wavの出力
  0s  fit=128.00  gap=11ms
 15s  fit=128.00  gap=11ms
 30s  fit=133.95  gap=25ms
 45s  fit=133.99  gap=11ms
```

```text:break.wavの出力(45秒から105秒まで)
 45s  fit=128.00  gap=11ms
 60s  fit=129.20  gap=0ms
 75s  fit=130.10  gap=92ms
 90s  fit=128.00  gap=11ms
105s  fit=128.00  gap=11ms
```

```text:click160.wavの出力
  0s  fit=160.00  gap=11ms
 15s  fit=160.02  gap=11ms
 30s  fit=160.02  gap=11ms
 45s  fit=161.14  gap=118ms
```

`change.wav`は30秒を境に値が変わってる。`break.wav`は無音の区間にも拍が置かれていて、60秒からの区切りは刻みの値の129.2そのもの、`gap`は0だった。音の無い所を129.2の間隔で埋めた形なので、`gap`が小さくても曲のテンポを表してない。75秒からの区切りは、音が戻る手前の86秒あたりで間隔が詰まっていて、`gap`は92ミリ秒ある。

無音の前後はどちらも128.00。曲の途中にドラムの無い所があるなら、鳴っている区切りの値を使う。

`click160.wav`で外れていたのは、最後の15秒だった。中を見ると終わりの5拍だけが裏の位置へずれていて、この5拍を除くと全体の`fit`も160.00に戻る。

## 試していない範囲

- librosa 1.1.0での実行(BPMの計算式と`hop_length`の既定値が1.0.0と同じなのは、[1.1.0のソース](https://github.com/librosa/librosa/blob/1.1.0/librosa/core/convert.py#L1334)で確かめた)
- 市販の曲や生演奏の録音(使ったのは合成した4つ打ちだけ)
- 3拍子や、スウィングのように拍の間が等分でない曲
- 60秒より短い音源での`fit`の精度
- macOSとLinux
