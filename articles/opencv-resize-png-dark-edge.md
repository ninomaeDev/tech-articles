---
title: "OpenCVのresizeで透明PNGのふちが黒くなる。アルファを掛けてから縮小して直す"
emoji: "🟠"
type: "tech"
topics: ["opencv", "python", "pillow", "numpy", "gamedev"]
published: true
---

![ふちに黒いにじみが付いたオレンジ色の丸と、それを拡大する虫めがね、ふちまできれいなオレンジ色の丸](/images/opencv-resize-png-dark-edge/hero.png)

背景が透明なオレンジの丸を`cv2.resize`で512×512から48×48に縮めると、ふちに黒ずんだ輪が付く。ゲームのスプライトや動画に重ねるロゴを縮めると、絵のまわりにこの輪が見えて困る。

透明な画素に入っている色が混ざってる。黒なら暗い輪、白なら明るい輪になる。縮める前に色へアルファ(不透明度)を掛けて、縮めたあとにアルファで割って戻すと消える。

```python
img = cv2.imread("logo.png", cv2.IMREAD_UNCHANGED)  # アルファも読む
pre = cv2.cvtColor(img, cv2.COLOR_RGBA2mRGBA)
pre = cv2.resize(pre, (48, 48), interpolation=cv2.INTER_AREA)
out = cv2.cvtColor(pre, cv2.COLOR_mRGBA2RGBA)
```

ただ、混ぜ方(補間)に`INTER_CUBIC`や`INTER_LANCZOS4`を使うと、この書き方だと別の縁取りが残ることがある。そっちは、小数のまま計算する`alpha.py`の`resize_rgba`を使う。

## 環境

- Windows 11、Windows PowerShell 5.1
- Python 3.12.10
- opencv-python 5.1.0.95、NumPy 2.6.0、Pillow 13.0.0

ライブラリは版を指定して入れる。

```powershell
python -m pip install opencv-python==5.1.0.95 numpy==2.6.0 pillow==13.0.0
```

コードは1つのフォルダに、コードブロックの左上に出ている名前で保存する。`edge.py`や`alpha.py`はほかの節でも使うので、コマンドもそのフォルダの中で打つ。

## 再現手順

プログラムで、背景が透明なオレンジの丸を2枚作る。見た目は同じで、完全に透明な画素に入れておく色だけが黒と白で違う。

```python:make_png.py
import numpy as np
from PIL import Image, ImageDraw

SIZE = 512
ORANGE = (255, 140, 0)

# 4倍で描いた円を縮めて、ふちのなめらかなアルファを作る
mask = Image.new("L", (SIZE * 4, SIZE * 4), 0)
ImageDraw.Draw(mask).ellipse((200, 200, 1848, 1848), fill=255)
alpha = np.array(mask.resize((SIZE, SIZE), Image.Resampling.BOX))

for name, hidden in (("black", (0, 0, 0)), ("white", (255, 255, 255))):
    rgba = np.zeros((SIZE, SIZE, 4), np.uint8)
    rgba[..., :3] = hidden          # 透明な所に入れておく色
    rgba[alpha > 0, :3] = ORANGE    # 少しでも見える所はオレンジ
    rgba[..., 3] = alpha
    Image.fromarray(rgba).save(f"ball_{name}.png")
```

これをそのまま縮める。`imread`は既定だとアルファを捨てて3チャンネルで読むので、`cv2.IMREAD_UNCHANGED`を付ける。

```python:resize_cv.py
import cv2

for name in ("black", "white"):
    img = cv2.imread(f"ball_{name}.png", cv2.IMREAD_UNCHANGED)
    small = cv2.resize(img, (48, 48), interpolation=cv2.INTER_AREA)
    cv2.imwrite(f"cv_{name}.png", small)
```

ずれを数えるために、縮めた丸を同じオレンジの背景に重ねる。色が合っていれば丸は背景に溶けて、1画素も見えない。

```python:edge.py
import sys

import numpy as np
from PIL import Image

ORANGE = np.array([255, 140, 0])

for path in sys.argv[1:]:
    img = np.array(Image.open(path)).astype(float)
    a = img[..., 3:] / 255
    out = np.rint(img[..., :3] * a + ORANGE * (1 - a)).astype(int)  # オレンジの上に重ねる
    diff = np.abs(out - ORANGE).max(axis=2)
    y, x = np.unravel_index(diff.argmax(), diff.shape)
    print(f"{path}  ずれた画素={(diff > 2).sum()}  最大={diff[y, x]}"
          f"  元のRGBA={img[y, x].astype(int).tolist()}  重ねた色={out[y, x].tolist()}")
```

「ずれた画素」は、赤・緑・青のどれかが背景と3以上違う画素の数。「最大」はいちばん大きい差で、その画素について、「元のRGBA」は渡したPNGに入っている値、「重ねた色」はオレンジの背景に重ねたあとの色を表す。

```powershell
python make_png.py
python resize_cv.py
python edge.py ball_black.png ball_white.png cv_black.png cv_white.png
```

```text:出力
ball_black.png  ずれた画素=0  最大=0  元のRGBA=[0, 0, 0, 0]  重ねた色=[255, 140, 0]
ball_white.png  ずれた画素=0  最大=0  元のRGBA=[255, 255, 255, 0]  重ねた色=[255, 140, 0]
cv_black.png  ずれた画素=132  最大=58  元のRGBA=[140, 77, 0, 129]  重ねた色=[197, 108, 0]
cv_white.png  ずれた画素=132  最大=58  元のRGBA=[255, 192, 115, 129]  重ねた色=[255, 166, 58]
```

縮める前は2枚とも0画素。縮めたあとは132画素が背景から浮いてて、隠しておいた色が黒なら暗く、白なら明るくなってる。完全に透明で見えないはずの色なんやけど。

![縮めた丸のふちの拡大図。上の段は白の上、下の段は同じオレンジの上。そのまま縮小した2枚は、オレンジの背景の上で暗い輪と明るい輪が見える。アルファを掛けて縮小した1枚は背景に溶けている](/images/opencv-resize-png-dark-edge/compare.png)

図の上の段は白い背景に重ねたもの。黒を隠した絵は、ふちが灰色っぽくなってる。

## 原因は透明な画素の色

`INTER_AREA`で縮めると、`cv2.resize`は4つのチャンネルを別々に平均する。アルファが0で見えない画素も、色は同じ重さで平均に入ってる。

オレンジの画素`[255, 140, 0, 255]`と、透明な黒の画素`[0, 0, 0, 0]`を半分ずつ混ぜると`[128, 70, 0, 128]`になる。不透明度が半分なのは合ってるけど、色まで半分の暗さになってる。欲しいのは`[255, 140, 0, 128]`のほう。

色にアルファを掛けた形にしておくと、透明な画素は何色でも0になるので、隠れた色は入ってこない。平均したあとにアルファで割れば、元の明るさに戻る。

この掛けた形をpremultiplied alphaと呼ぶ。OpenCVの[定数の一覧](https://github.com/opencv/opencv/blob/5.1.0/modules/imgproc/include/opencv2/imgproc.hpp#L748-L750)では、`COLOR_RGBA2mRGBA`が掛ける変換、`COLOR_mRGBA2RGBA`が割り戻す変換になってる。対応は8ビットの画像だけ。

## アルファを掛けてから縮める

BGRA用の名前の定数は無いけど、赤と青に同じ計算をするので、`imread`で読んだBGRAのまま渡せる。

```python:quick.py
import cv2

for name in ("black", "white"):
    img = cv2.imread(f"ball_{name}.png", cv2.IMREAD_UNCHANGED)
    pre = cv2.cvtColor(img, cv2.COLOR_RGBA2mRGBA)       # 色にアルファを掛ける
    pre = cv2.resize(pre, (48, 48), interpolation=cv2.INTER_AREA)
    out = cv2.cvtColor(pre, cv2.COLOR_mRGBA2RGBA)       # 掛けた分を割り戻す
    cv2.imwrite(f"quick_{name}.png", out)
```

```powershell
python quick.py
python edge.py quick_black.png quick_white.png
```

```text:出力
quick_black.png  ずれた画素=0  最大=1  元のRGBA=[255, 137, 0, 65]  重ねた色=[255, 139, 0]
quick_white.png  ずれた画素=0  最大=1  元のRGBA=[255, 137, 0, 65]  重ねた色=[255, 139, 0]
```

黒を隠した絵も白を隠した絵も、ずれた画素は0になった。140が137になってるのは、掛けた値を整数に丸めた分。

## CUBICで拡大すると縁取りが残る

[resizeの説明](https://github.com/opencv/opencv/blob/5.1.0/modules/imgproc/include/opencv2/imgproc.hpp#L2117-L2119)は、縮小には`INTER_AREA`、拡大には`INTER_CUBIC`か`INTER_LINEAR`を勧めてる。`quick.py`の書き方のまま`INTER_CUBIC`で1024×1024に広げると、ふちの内側に明るい線が残った。縮小でも出ることがあって、128×128だと64画素ずれてる。`INTER_LANCZOS4`も同じで、1024×1024への拡大で3046画素がずれた。

`INTER_CUBIC`は、色が急に変わる所で元の値より大きい値を出すことがある。アルファは255で頭打ちになるのに、緑の140にはまだ上がる余地があるので、割り戻すと色の比がくずれる。

float32で計算して、割り戻してから0〜255に収めると、この線は出ない。

```python:alpha.py
import cv2
import numpy as np


def premultiply(img):
    """uint8のBGRAを、色にアルファを掛けたfloat32にする"""
    out = img.astype(np.float32)
    out[..., :3] *= out[..., 3:] / 255
    return out


def unpremultiply(img):
    """掛けた分を割り戻して、uint8のBGRAにする"""
    out = img.copy()
    a = out[..., 3:].copy()
    # アルファがほぼ0の画素は、割らずに色を0にする
    out[..., :3] = np.divide(out[..., :3] * 255, a,
                             out=np.zeros_like(out[..., :3]), where=a >= 0.5)
    return np.rint(np.clip(out, 0, 255)).astype(np.uint8)


def resize_rgba(img, size, interpolation=cv2.INTER_AREA):
    small = cv2.resize(premultiply(img), size, interpolation=interpolation)
    return unpremultiply(small)
```

```python:enlarge.py
import cv2

from alpha import resize_rgba

img = cv2.imread("ball_black.png", cv2.IMREAD_UNCHANGED)
pre = cv2.cvtColor(img, cv2.COLOR_RGBA2mRGBA)
pre = cv2.resize(pre, (1024, 1024), interpolation=cv2.INTER_CUBIC)
cv2.imwrite("big_uint8.png", cv2.cvtColor(pre, cv2.COLOR_mRGBA2RGBA))
cv2.imwrite("big_float.png", resize_rgba(img, (1024, 1024), cv2.INTER_CUBIC))
```

```powershell
python enlarge.py
python edge.py big_uint8.png big_float.png
```

```text:出力
big_uint8.png  ずれた画素=3467  最大=18  元のRGBA=[255, 158, 0, 255]  重ねた色=[255, 158, 0]
big_float.png  ずれた画素=0  最大=0  元のRGBA=[0, 0, 0, 0]  重ねた色=[255, 140, 0]
```

自分の画像に使うときは、`IMREAD_UNCHANGED`で読んだ4チャンネルの画像を`resize_rgba(img, (幅, 高さ), 補間)`に渡す。アルファの無い3チャンネルの画像には使えない。

`INTER_AREA`で48×48に縮める時間も測った。`cvtColor`の書き方は1回1ミリ秒以下、`alpha.py`は7ミリ秒くらい。大量の画像を`INTER_AREA`で縮めるだけなら、`cvtColor`のほうで足りる。

## 回転とぼかしでも黒ずむ

`cv2.resize`のほかに、`warpAffine`と`GaussianBlur`でも同じことが起きる。17度回した丸と、ぼかした丸を、`alpha.py`の関数あり・なしで比べる。

```python:rotate.py
import cv2

from alpha import premultiply, unpremultiply

img = cv2.imread("ball_black.png", cv2.IMREAD_UNCHANGED)
m = cv2.getRotationMatrix2D((256, 256), 17, 1.0)

cv2.imwrite("rot_cv.png", cv2.warpAffine(img, m, (512, 512)))
rotated = cv2.warpAffine(premultiply(img), m, (512, 512))
cv2.imwrite("rot_fix.png", unpremultiply(rotated))

cv2.imwrite("blur_cv.png", cv2.GaussianBlur(img, (0, 0), 8))
blurred = cv2.GaussianBlur(premultiply(img), (0, 0), 8)
cv2.imwrite("blur_fix.png", unpremultiply(blurred))
```

```powershell
python rotate.py
python edge.py rot_cv.png rot_fix.png blur_cv.png blur_fix.png
```

```text:出力
rot_cv.png  ずれた画素=1444  最大=64  元のRGBA=[123, 67, 0, 123]  重ねた色=[191, 105, 0]
rot_fix.png  ずれた画素=0  最大=0  元のRGBA=[0, 0, 0, 0]  重ねた色=[255, 140, 0]
blur_cv.png  ずれた画素=46689  最大=63  元のRGBA=[121, 66, 0, 119]  重ねた色=[192, 105, 0]
blur_fix.png  ずれた画素=0  最大=0  元のRGBA=[0, 0, 0, 0]  重ねた色=[255, 140, 0]
```

回してから縮めるように処理をつなぐなら、掛けるのは最初の1回、割り戻すのは最後の1回でいい。`warpAffine`で36度ずつ10回まわす処理をこの形で書くと、ずれた画素は0のままだった。アルファを掛けずに10回まわしたほうは、7216画素がずれてる。

## NEARESTは黒ずまないけど段が付く

アルファを掛けずに`ball_black.png`を128×128に縮めると、色がずれないのは`INTER_NEAREST`だけだった。`resize_cv.py`の大きさを`(128, 128)`にして、`interpolation`だけ変えた値を並べる。

| 補間 | ずれた画素 | 最大の差 |
|---|---:|---:|
| `INTER_NEAREST` | 0 | 0 |
| `INTER_LINEAR`(既定) | 136 | 64 |
| `INTER_CUBIC` | 156 | 65 |
| `INTER_AREA` | 306 | 64 |
| `INTER_LANCZOS4` | 262 | 66 |

`INTER_NEAREST`は画素を混ぜないので色は変わらない。かわりに、ふちのなめらかさが減って段が見える。

## Pillowはresizeなら黒ずまない

Pillowの`resize`は、RGBAの画像を[内部でRGBaに変えてから](https://github.com/python-pillow/Pillow/blob/13.0.0/src/PIL/Image.py#L2415-L2418)縮めて、RGBAに戻してる(`NEAREST`のときは変えない)。小文字のaが付いた[RGBa](https://github.com/python-pillow/Pillow/blob/13.0.0/docs/handbook/concepts.rst)は、アルファを掛けた形を指す。`filter`にはこの変換が無い。

```python:pil.py
from PIL import Image, ImageFilter

img = Image.open("ball_black.png")
for f in ("BOX", "BILINEAR", "HAMMING", "BICUBIC", "LANCZOS"):
    img.resize((48, 48), Image.Resampling[f]).save(f"pil_{f}.png")

blur = ImageFilter.GaussianBlur(8)
img.filter(blur).save("pil_blur.png")
img.convert("RGBa").filter(blur).convert("RGBA").save("pil_blur_fix.png")
```

```powershell
python pil.py
python edge.py pil_BOX.png pil_BILINEAR.png pil_HAMMING.png pil_BICUBIC.png pil_LANCZOS.png pil_blur.png pil_blur_fix.png
```

| Pillowの処理 | ずれた画素 | 最大の差 |
|---|---:|---:|
| `resize`の`BOX`・`BILINEAR`・`HAMMING` | 0 | 1 |
| `resize`の`BICUBIC` | 68 | 6 |
| `resize`の`LANCZOS` | 92 | 12 |
| `GaussianBlur` | 46016 | 63 |
| `RGBa`に変えてから`GaussianBlur` | 0 | 2 |

`BICUBIC`と`LANCZOS`のずれは黒ずみとは逆で、緑が140より大きくなってる。OpenCVの`INTER_CUBIC`で残った線と同じ形になる。

## 試していない範囲

- opencv-python 5.1.0.95以外の版、macOSとLinux
- 写真や、色が何色もあるイラスト(使ったのは1色の丸だけ)
- 16ビットのPNG(`alpha.py`は8ビット用で、255で割る形になってる)
- ゲームエンジンに読み込んだあとの縮小やミップマップ
