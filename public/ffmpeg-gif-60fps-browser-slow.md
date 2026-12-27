---
title: ffmpegで作った60fpsのGIFがChromeで遅い。1.0秒のはずが2.8秒
tags:
  - ffmpeg
  - GIF
  - Python
  - pillow
  - Chrome
private: false
updated_at: '2026-12-27T19:17:56+09:00'
id: 86b68783c1eec48b9dd5
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![左の紙の束は軽やかにめくれ、右の束は紙におもりが付いて止まりかけている、2つのパラパラ漫画とストップウォッチの絵](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-gif-60fps-browser-slow/hero.png)

連番PNG60枚をffmpegで60fpsのGIFにすると、ファイルに記録された長さは1.0秒なのに、Chromeでは1周に2.8秒かかりました。Pillowに`duration=1000/60`を渡したGIFは6.0秒です。

GIFのコマの間隔は1/100秒単位でしか書けません。60fpsで書き出すと、ffmpegでは2/100秒と1/100秒のコマが混ざり、Pillowでは全部が1/100秒になりました。Chromeは1/100秒以下のコマを0.1秒に延ばして表示します。

50fpsに落とすと60枚が50枚に減り、全部のコマが2/100秒になって1.0秒で回ります。`%03d`は3桁の連番(000、001…)を表します。

```powershell
ffmpeg -y -framerate 60 -i frames/%03d.png -vf fps=50 fps50.gif
```

## 環境

- Windows 11、Windows PowerShell 5.1
- ffmpeg 8.0.1(gyan.devのfull build)
- Python 3.12.10、Pillow 12.3.0(`pip install pillow`)
- Chrome 159、Edge 159(どちらもヘッドレスで起動)

## 再現手順

四角が左から右へ動く60枚のPNGを作ります。

```python:make_frames.py
from pathlib import Path
from PIL import Image, ImageDraw

Path("frames").mkdir(exist_ok=True)
for i in range(60):
    im = Image.new("RGB", (320, 80), (24, 28, 40))
    x = 5 * i
    ImageDraw.Draw(im).rectangle((x, 28, x + 23, 51), fill=(255, 200, 40))
    im.save(f"frames/{i:03}.png")
```

GIFの中の間隔を読むスクリプトも用意します。「記録」はファイルに書かれた間隔の合計、「表示」は1/100秒以下のコマを0.1秒として数え直した計算値です。

```python:delays.py
import sys
from collections import Counter


def delays(data):
    pos = 13
    if data[10] & 0x80:
        pos += 3 * 2 ** ((data[10] & 7) + 1)
    out = []
    while data[pos] != 0x3B:
        if data[pos] == 0x21:
            if data[pos + 1] == 0xF9:
                out.append(int.from_bytes(data[pos + 4:pos + 6], "little"))
            pos += 2
        else:
            flags = data[pos + 9]
            pos += 11
            if flags & 0x80:
                pos += 3 * 2 ** ((flags & 7) + 1)
        while data[pos]:
            pos += data[pos] + 1
        pos += 1
    return out


for name in sys.argv[1:]:
    with open(name, "rb") as f:
        d = delays(f.read())
    file_s = sum(d) / 100
    shown_s = sum(10 if x <= 1 else x for x in d) / 100
    print(f"{name}: {len(d)}コマ 記録{file_s}秒 表示{shown_s}秒 {dict(sorted(Counter(d).items()))}")
```

60fpsのGIFを作って読みます。

```powershell
python make_frames.py
ffmpeg -v error -y -framerate 60 -i frames/%03d.png g60.gif
python delays.py g60.gif
```

```text:出力
g60.gif: 60コマ 記録1.0秒 表示2.8秒 {1: 20, 2: 40}
```

末尾の`{1: 20, 2: 40}`は、1/100秒のコマが20個、2/100秒のコマが40個という意味です。公開済みのGIFも`delays.py`に渡せば調べられます。「表示」が「記録」より長ければ、延ばされるコマが入っています。間隔の指定そのものがないコマは数えないので、コマ数が合わないGIFでは表示の秒数もずれます。

## 原因は1/100秒のコマ

[GIF89aの仕様](https://www.w3.org/Graphics/GIF/spec-gif89a.txt)では、コマの間隔(Delay Time)は1/100秒を単位にした整数です。60fpsの1コマは約1.67/100秒なので、そのままでは書けません。

ffmpegの[GIFの書き出し](https://github.com/FFmpeg/FFmpeg/blob/n8.0.1/libavformat/gif.c#L45)は、時刻の単位を1/100秒に決めていて、次のコマとの差を間隔にします。`g60.gif`の間隔は先頭から2、1、2、2、1、2と並び、合計は1.0秒に合っています。

表示を遅くしているのはブラウザーです。[Chromiumのソース](https://chromium.googlesource.com/chromium/src/+/refs/tags/159.0.8154.113/third_party/blink/renderer/platform/graphics/deferred_image_decoder.cc#306)には、10ミリ秒(1/100秒)以下のコマを100ミリ秒(0.1秒)にする処理があります。注釈によると、間隔を0にして激しく点滅させる広告への対策で、Firefoxの動きに合わせたものです。

`g60.gif`の2.8秒は、この処理で説明がつきます。

```text
40コマ * 0.02秒 + 20コマ * 0.1秒 = 2.8秒
```

3コマに1コマだけが0.1秒止まり、残りの2コマは0.02秒で進みます。

## Chromeで測った1周の長さ

画面を出さずに動かすChrome(ヘッドレス)でGIFを表示し、DevTools Protocolの`Page.captureScreenshot`で7〜20秒撮り続けました。四角が左端に戻る間隔を平均したものが「1周」です。元の60枚は同じで、`-framerate`だけを変えています。

| -framerate | コマの間隔(1/100秒) | 記録 | Chromeの1周 |
|---|---|---|---|
| 100 | 1 | 0.6秒 | 6.0秒 |
| 60 | 1と2 | 1.0秒 | 2.8秒 |
| 50 | 2 | 1.2秒 | 1.2秒 |
| 30 | 3と4 | 2.0秒 | 2.0秒 |

30fpsの間隔にも混ざりはありますが、どちらも2/100秒以上なので延ばされません。Edgeも`g60.gif`の1周が2.8秒でした。

## ffprobeの長さは1.0秒のまま

`g60.gif`をffprobeで見ると、長さは1秒と出ます。

```powershell
ffprobe -v error -show_entries "stream=nb_frames,duration" -of default=nw=1 g60.gif
```

```text:出力
duration=1.000000
nb_frames=60
```

画像をコマごとに取り出すブラウザーの機能`ImageDecoder`で`duration`を読んでも、返る値は20ミリ秒と10ミリ秒のままです。ffprobeに`-show_entries packet=duration_time`を渡すと、1/100秒のコマが20個あることまでは読めます。延ばされた長さは、画面を測るか`delays.py`のように数え直すと分かります。

## 直し方1 連番PNGから作り直す

動きの速さを保つなら、`fps`フィルターでコマを間引きます。コマを1枚も捨てたくないなら、`-framerate 50`で読み込んで全体を1.2倍の長さにします。60fpsのMP4から作るときは、`-framerate 60 -i frames/%03d.png`を`-i in60.mp4`のように替えます。`in60.mp4`でも`-vf fps=50`で50コマ、1.0秒になりました。

```powershell
ffmpeg -v error -y -framerate 60 -i frames/%03d.png -vf fps=50 fps50.gif
ffmpeg -v error -y -framerate 60 -i frames/%03d.png -vf fps=30 fps30.gif
ffmpeg -v error -y -framerate 50 -i frames/%03d.png all50.gif
python delays.py fps50.gif fps30.gif all50.gif
```

```text:出力
fps50.gif: 50コマ 記録1.0秒 表示1.0秒 {2: 50}
fps30.gif: 30コマ 記録1.0秒 表示1.0秒 {3: 20, 4: 10}
all50.gif: 60コマ 記録1.2秒 表示1.2秒 {2: 60}
```

Chromeで測った1周も、順に1.0秒、1.0秒、1.2秒です。

`fps=50`は6コマに1コマを捨てるので、等速で動く物には1秒に10回、移動量が2倍になる所ができます。`fps=30`なら1コマおきに捨てるので、移動量はそろいます。

## 直し方2 できあがったGIFを直す

元のPNGがなくても、GIFを入力にして50fpsへ間引けます。`split`で映像を2つに分け、片方から`palettegen`で256色までの色の表を作り、もう片方に`paletteuse`で当てます。直し方1の`fps=50`の後ろにも、同じ書き方をつなげられます。

```powershell
ffmpeg -v error -y -i g60.gif -vf "fps=50,split[a][b];[a]palettegen[p];[b][p]paletteuse" fix.gif
python delays.py fix.gif
```

```text:出力
fix.gif: 50コマ 記録1.0秒 表示1.0秒 {2: 50}
```

Chromeの1周も1.0秒になりました。

## Pillowの1000/60は全部1/100秒になる

Pillowの`duration`はミリ秒で渡します。60fpsのつもりで`1000 / 60`を渡した`pil60.gif`と、20ミリ秒にした2つを作ります。

```python:pil.py
from PIL import Image

src = [Image.open(f"frames/{i:03}.png") for i in range(60)]


def save(name, ims, ms):
    ims[0].save(name, save_all=True, append_images=ims[1:], duration=ms, loop=0)


save("pil60.gif", src, 1000 / 60)
save("pil_all.gif", src, 20)
save("pil50.gif", [src[i * 60 // 50] for i in range(50)], 20)
```

```powershell
python pil.py
python delays.py pil60.gif pil_all.gif pil50.gif
```

```text:出力
pil60.gif: 60コマ 記録0.6秒 表示6.0秒 {1: 60}
pil_all.gif: 60コマ 記録1.2秒 表示1.2秒 {2: 60}
pil50.gif: 50コマ 記録1.0秒 表示1.0秒 {2: 50}
```

[Pillowのソース](https://github.com/python-pillow/Pillow/blob/12.3.0/src/PIL/GifImagePlugin.py#L835)は、渡された値を10で割って小数を切り捨てます。16.67は1になり、ffmpegのように2が混ざることもありません。Chromeで測った1周は、`pil60.gif`が6.0秒、`pil50.gif`が1.0秒でした。

`pil60.gif`は記録された長さが0.6秒に縮んでいます。`fps=50`だけで直すと、30コマで0.6秒のGIFになりました。`setpts=N/60/TB`で60fpsの時刻を付け直してから間引きます。`N`はコマの番号、`TB`は時刻の単位で、60は元のfpsに合わせて変えます。

```powershell
ffmpeg -v error -y -i pil60.gif -vf "setpts=N/60/TB,fps=50,split[a][b];[a]palettegen[p];[b][p]paletteuse" pilfix.gif
python delays.py pilfix.gif
```

```text:出力
pilfix.gif: 50コマ 記録1.0秒 表示1.0秒 {2: 50}
```

## 長さがずれた書き方

`-vf fps=50`をやめて出力側に`-r 50`を置くと、GIFは52コマになりました。

```powershell
ffmpeg -v error -y -framerate 60 -i frames/%03d.png -r 50 r50.gif
python delays.py r50.gif
```

```text:出力
r50.gif: 52コマ 記録1.04秒 表示1.04秒 {2: 52}
```

間隔は2/100秒にそろいますが、2コマ多い原因は確かめていません。1.0秒ちょうどでループさせたい素材では、4/100秒のずれが残ります。

## 試していない範囲

- Mac、Firefox、Safari、スマートフォンのブラウザー(Safariの土台のWebKitには、[11ミリ秒未満を100ミリ秒にする処理](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/platform/image-decoders/ScalableImageDecoder.cpp)があります)
- SNSやチャットに投稿したGIF(投稿先で変換される場合があります)
- ImageMagick、gifsicle、画像編集ソフトの書き出し
- ffmpeg 8.0.1とPillow 12.3.0以外の版
