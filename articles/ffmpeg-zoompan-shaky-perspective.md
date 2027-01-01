---
title: "ffmpegのzoompanでズームがガタガタ揺れる。5秒で69回、逆向きに動いていた"
emoji: "🔍"
type: "tech"
topics: ["ffmpeg", "python", "powershell", "video"]
published: true
---

![山と湖の写真のまわりに、枠の線が何重にも広がる絵。左半分のオレンジの線は傾いてずれ、右半分の青緑の線は平行に並んでいる](/images/ffmpeg-zoompan-shaky-perspective/hero.png)

写真を動画にするとき、ffmpegの`zoompan`でゆっくりズームすると、絵が小刻みに揺れる。プログラムで白い点を並べた絵を5秒かけて1.2倍まで寄せて、点1つの位置を150フレームぶん測った。左へ進むだけのはずが、149回の動きのうち69回は右へ戻ってた。

`zoompan`は、切り出す位置と大きさの小数を切り捨ててる。代わりに`perspective`で寄ると、同じ点の逆戻りは0回になった。`photo.png`を1920×1080の動画にするなら、PowerShellでこう打つ。

```powershell
$mx = "W/2*(1-1/(1+0.2*(on-1)/149))"
$my = "H/2*(1-1/(1+0.2*(on-1)/149))"
$ps = "perspective=x0='$mx':y0='$my':x1='W-$mx':y1='$my':x2='$mx':y2='H-$my':x3='W-$mx':y3='H-$my':interpolation=cubic:eval=frame"
$fit = "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080"
ffmpeg -framerate 30 -loop 1 -t 5 -i photo.png -vf "$fit,$ps" -c:v libx264 -crf 12 -pix_fmt yuv420p out.mp4
```

寄る量と長さの変え方は「perspectiveで寄る」の節にある。下の図は、点の絵の最初の41フレームで横の位置を比べたもの。

![最初の41フレームの点の横位置のグラフ。zoompanだけの線はのこぎりのように上下しながら下がり、perspectiveの線はまっすぐ下がる](/images/ffmpeg-zoompan-shaky-perspective/graph.png)

## 環境

- Windows 11、Windows PowerShell 5.1
- ffmpeg 8.0.1(gyan.devのfull build)
- Python 3.12.10、NumPy 2.5.2、Pillow 12.3.0(揺れを測るときだけ使う)

## 再現手順

紺色の背景に白い点を並べた、1920×1080のPNGを作る。

```python:make_png.py
from PIL import Image, ImageDraw

W, H = 1920, 1080
S = 4  # 4倍で描いてから縮めて、点のふちをなめらかにする

img = Image.new("RGB", (W * S, H * S), (40, 60, 90))
draw = ImageDraw.Draw(img)
for x in range(160, W, 160):
    for y in range(140, H, 160):
        box = [v * S for v in (x - 8, y - 8, x + 8, y + 8)]
        draw.ellipse(box, fill=(240, 240, 240))
img.resize((W, H), Image.Resampling.BOX).save("dots.png")
```

これを`zoompan`で、30fps、150フレームの動画にする。`on`は出力したフレームの番号で、0から149まで進むと倍率が1から1.2になる。`x`と`y`は、画面の真ん中に向かって寄るための式。

```powershell
python make_png.py

$zp = "zoompan=z='1+0.2*on/149':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=150:s=1920x1080:fps=30"
$enc = "-c:v", "libx264", "-crf", "12", "-pix_fmt", "yuv420p"

ffmpeg -v error -y -i dots.png -vf $zp $enc plain.mp4
```

揺れを数えるために、左上のほうにある点(横480、縦300)の位置を全フレームで測る。真ん中へ寄るので、この点は左上へ動き続ける。下のコードは横の位置だけを見る。

```python:shake.py
import subprocess
import sys

import numpy as np

W, H, N = 1920, 1080, 150
X, Y = 480, 300  # 追いかける点(元の絵での中心)
R = 24           # 点のまわりを切り出す幅


def track(path):
    """点の中心の横位置を、明るさの重心で1フレームずつ求める"""
    cmd = ["ffmpeg", "-v", "error", "-i", path, "-f", "rawvideo", "-pix_fmt", "gray", "-"]
    proc = subprocess.Popen(cmd, stdout=subprocess.PIPE)
    got, want = [], []
    for n in range(N):
        frame = np.frombuffer(proc.stdout.read(W * H), np.uint8).reshape(H, W)
        z = 1 + 0.2 * n / (N - 1)
        cx, cy = (X - W / 2) * z + W / 2, (Y - H / 2) * z + H / 2  # 計算上の位置
        x0, y0 = int(cx) - R, int(cy) - R
        win = frame[y0:y0 + R * 2, x0:x0 + R * 2].astype(float)
        win = np.clip(win - win.min() - 20, 0, None).sum(axis=0)
        got.append((win * (np.arange(R * 2) + x0 + 0.5)).sum() / win.sum())
        want.append(cx)
    proc.communicate()
    return np.array(got), np.array(want)


if __name__ == "__main__":
    for path in sys.argv[1:]:
        got, want = track(path)
        step = np.diff(got)  # 点は左へ進むので、正しければ全部マイナス
        err = got - want
        print(f"{path}  逆戻り={(step > 0).sum()}回"
              f"  動き={step.min():+.2f}..{step.max():+.2f}px"
              f"  ずれの幅={err.max() - err.min():.2f}px")
```

「逆戻り」は、点が右へ動いた回数。「動き」は1フレームで動いた量の最小と最大で、計算どおりなら毎回-0.64pxになる。「ずれの幅」は、計算上の位置との差がいちばん大きい所といちばん小さい所の開きで、0に近いほど揺れない。

```powershell
python shake.py plain.mp4
```

```text:出力
plain.mp4  逆戻り=69回  動き=-2.17..+0.78px  ずれの幅=2.32px
```

最初の4フレームの横の位置を並べる。

| フレーム | 計算 | 測った値 |
|---:|---:|---:|
| 0 | 480.00 | 480.11 |
| 1 | 479.36 | 480.87 |
| 2 | 478.71 | 479.61 |
| 3 | 478.07 | 480.11 |

3フレーム進んで、元の480.11に戻ってる。左へ行くはずなんやけど。

## 原因は小数の切り捨て

`zoompan`は、元の絵から一部を切り出して、出力の大きさに広げている。[8.0.1のソース](https://github.com/FFmpeg/FFmpeg/blob/n8.0.1/libavfilter/vf_zoompan.c#L161-L194)だと、切り出す幅`w`・高さ`h`と左上の位置`x`・`y`は、どれも整数の変数に入る。`x`に1.29を渡しても、使われるのは1になる。

そのうえ、`x`は下の行でもう一度丸められる。

```c
x &= ~((1 << s->desc->log2_chroma_w) - 1);
```

色の情報を縦横半分に間引くyuv420pだと、`x`と`y`は2の倍数に切り下げられる。`-v verbose`を付けて動かすと、RGBのPNGは`zoompan`に入る前に自動でyuv420pへ変わっていた。

フレーム1で計算すると、幅は1917.43から1917に、左上の`x`は1.29から0になる。左端は動かないまま幅だけ縮むので、広げたときに点が右へずれる。

この揺れはFFmpegのチケット#4298に「zoompan filter creates shaky image」として載っている。[2025年3月の通知メール](https://ffmpeg.org/pipermail/ffmpeg-trac/2025-March/072906.html)でも、状態はopenのまま。

## perspectiveで寄る

`perspective`は、斜めから撮った絵のゆがみを直すフィルター。元の絵のどの4点を、出力の四隅へ持っていくかを式で渡す。4点を長方形のまま内側へ動かしていけば、ズームになる。画素のあいだの位置は[256分の1の細かさ](https://github.com/FFmpeg/FFmpeg/blob/n8.0.1/libavfilter/vf_perspective.c#L32-L33)で計算される。

下の`$enc`は再現手順で決めたものなので、同じPowerShellの画面で続けて打つ。

```powershell
$mx = "W/2*(1-1/(1+0.2*(on-1)/149))"
$my = "H/2*(1-1/(1+0.2*(on-1)/149))"
$ps = "perspective=x0='$mx':y0='$my':x1='W-$mx':y1='$my':x2='$mx':y2='H-$my':x3='W-$mx':y3='H-$my':interpolation=cubic:eval=frame"
ffmpeg -v error -y -framerate 30 -loop 1 -t 5 -i dots.png -vf $ps $enc persp.mp4
python shake.py persp.mp4
```

```text:出力
persp.mp4  逆戻り=0回  動き=-0.71..-0.58px  ずれの幅=0.13px
```

`$mx`と`$my`は、左右と上下をどれだけ内側へ詰めるかを表す。`0.2`が寄る量で、`0.5`にすれば1.5倍まで寄る。`149`は全部のフレーム数から1を引いた数なので、長さを変えるときは`-t`と一緒に直す。10秒なら`-t 10`と`299`になる。

`zoompan`は1枚の絵から`d`の数だけフレームを作る。`perspective`は入ってきた1枚につき1枚しか出さないので、`-loop 1`で同じ絵をくり返し読ませる。

出力の大きさは入力と同じになる。冒頭の`$fit`は、先に1920×1080へそろえる部分で、縦横の比がちがう写真は端が切れる。大きな写真の細かさを残したいなら、16:9の写真は冒頭の`-vf "$fit,$ps"`を`-vf "$ps,scale=1920:1080"`に替えて、寄ったあとに縮める。3840×2160の点の絵でも、逆戻りは出なかった。

## eval=frameが無いと寄らない

`eval`は、式をいつ計算するかの指定。[公式の説明](https://ffmpeg.org/ffmpeg-filters.html#perspective)では、既定の`init`は最初に1回だけ計算する。`eval=frame`を外して作った動画は、エラーも出ずに、5秒間ずっと同じ絵のままだった。

`on`の数え方もちがう。公式の説明はどちらのフィルターも「Output frame count.」なのに、[ソース](https://github.com/FFmpeg/FFmpeg/blob/n8.0.1/libavfilter/vf_perspective.c#L132-L133)では`perspective`だけ1を足している。`zoompan`の式を写すときは`on-1`に直す。

## 引くときと真ん中以外へ寄るとき

1.2倍から始めて元の大きさまで引くなら、`$mx`と`$my`の`(on-1)`を`(150-on)`に替える。`150`は全部のフレーム数。引く動画だと点は右へ進む。`shake.py`の計算位置を引く動きに合わせると、左へ戻ったフレームは無かった。

人の顔のように、真ん中にないものへ寄るときは、その場所を割合で渡す。下の`0.25`は左から25%、`0.28`は上から28%の位置を表す。

```powershell
$z = "(1+0.2*(on-1)/149)"
$l = "W*0.25*(1-1/$z)"
$t = "H*0.28*(1-1/$z)"
$aim = "perspective=x0='$l':y0='$t':x1='$l+W/$z':y1='$t':x2='$l':y2='$t+H/$z':x3='$l+W/$z':y3='$t+H/$z':interpolation=cubic:eval=frame"
ffmpeg -v error -y -framerate 30 -loop 1 -t 5 -i dots.png -vf $aim $enc aim.mp4
```

渡した場所は画面の同じ位置に止まったまま、まわりが広がっていく。左から25%、上から約28%の所にある点を、切り出す窓を止めて測ると、横の位置はずっと480.04〜480.12だった。

自分の写真で使うときは`-vf "$fit,$aim"`にする。割合は端を切ったあとの絵で数える。顔は元の場所のまま大きくなるので、画面の真ん中へは来ない。

## zoompanのまま揺れを減らす

`zoompan`の前に`scale`を置いて先に絵を拡大しておくと、切り捨てる1画素が元の絵では小さくなる。色を間引かない`format=yuv444p`も足すと、2の倍数への切り下げが無くなる。`$zp`と`$enc`は再現手順で決めたものをそのまま使う。

```powershell
ffmpeg -v error -y -i dots.png -vf "format=yuv444p,$zp" $enc z444.mp4
ffmpeg -v error -y -i dots.png -vf "scale=iw*4:-1,$zp" $enc x4.mp4
ffmpeg -v error -y -i dots.png -vf "scale=iw*4:-1,format=yuv444p,$zp" $enc x4_444.mp4
ffmpeg -v error -y -i dots.png -vf "scale=iw*8:-1,$zp" $enc x8.mp4
ffmpeg -v error -y -i dots.png -vf "scale=iw*8:-1,format=yuv444p,$zp" $enc x8_444.mp4
python shake.py z444.mp4 x4.mp4 x4_444.mp4 x8.mp4 x8_444.mp4
```

```text:出力
z444.mp4  逆戻り=2回  動き=-1.61..+0.26px  ずれの幅=1.20px
x4.mp4  逆戻り=0回  動き=-1.14..-0.16px  ずれの幅=0.61px
x4_444.mp4  逆戻り=0回  動き=-0.87..-0.43px  ずれの幅=0.30px
x8.mp4  逆戻り=0回  動き=-0.89..-0.41px  ずれの幅=0.31px
x8_444.mp4  逆戻り=0回  動き=-0.77..-0.52px  ずれの幅=0.17px
```

`format=yuv444p`を足すだけで、逆戻りは69回から2回に減る。ただ、ずれの幅はまだ1.20px残ってる。4倍に`yuv444p`を足したものは、8倍に拡大しただけのものとほぼ同じ揺れ方になった。

5秒の動画を作る時間も3回ずつ測った。表の値は真ん中の値。

| 書き方 | ずれの幅 | 時間 |
|---|---:|---:|
| `zoompan`だけ | 2.32px | 0.7秒 |
| 4倍 + `yuv444p` + `zoompan` | 0.30px | 3.6秒 |
| 8倍 + `yuv444p` + `zoompan` | 0.17px | 10.8秒 |
| `perspective` | 0.13px | 1.5秒 |

`perspective`の時間は、8倍に広げた`zoompan`の7分の1くらい。

## 試していない範囲

- macOSとLinux、ffmpeg 8.0.1以外の版
- 実際の写真での見え方(揺れを測ったのは点を並べた絵だけ)
- 途中で速さを変えるズームと、横に流すだけの動き
- 動画を入力にしたズーム
