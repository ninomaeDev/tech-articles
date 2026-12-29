---
title: ffmpegのconcatで音ズレする原因はAACの余り。2秒×10本で240ミリ秒遅れた
tags:
  - ffmpeg
  - aac
  - Python
  - 動画編集
  - 音ズレ
private: false
updated_at: '2026-12-29T19:12:42+09:00'
id: 7ec5c05037265db8bcba
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![上にすきまなくつながった映画フィルム、下につなぎ目ごとに白い紙片がはさまって右へはみ出した音の波形のテープが並ぶ絵](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-concat-aac-audio-drift/hero.png)

2秒のMP4を10本、ffmpegのconcatで`-c copy`(圧縮し直さずに写す指定)のままつなぐと、10本目の音が映像より240ミリ秒遅れた。つなぐ前のファイルは1本ずつ見るとずれてない。

つなぐときに、行頭の番号を除くとこういう警告が出る。長さによっては、警告なしでもずれる。

```text
Non-monotonic DTS; previous: 96256, current: 96000; changing to 96257. This may result in incorrect timestamps in the output file.
```

原因は、AACの音声の前と後ろに付いてる短い余り。1本なら再生のときに飛ばされる前の余りも、つなぐと音として残って、つなぎ目のたびに遅れが足されていく。

各クリップの音声をPCM(圧縮なし)に戻して映像の長さで切り、つないでからAACに1回だけ圧縮すると、10本ともずれは0になった。映像は圧縮し直さない。スクリプトは直し方1の`fix.py`に置いた。クリップを自分で書き出しているなら、音声の圧縮が1回で済む直し方2がある。

## 環境

- Windows 11、Windows PowerShell 5.1
- ffmpeg 8.0.1(gyan.devのfull build)
- Python 3.12.10、NumPy 2.5.2(`pip install numpy`)
- Chrome 159(ヘッドレスで起動)

## 再現手順

最初の1コマだけ画面が白くなり、同時に50ミリ秒のビープが鳴るクリップを作る。白と音の時刻を比べれば、ずれが数字で出る。`list.txt`はconcatに渡すファイルの一覧で、`file 'clip00.mp4'`のような行が並ぶ。

```python:make_clips.py
import subprocess
import sys

count, seconds = int(sys.argv[1]), sys.argv[2]
with open("list.txt", "w") as f:
    for i in range(count):
        name = f"clip{i:02}.mp4"
        subprocess.run([
            "ffmpeg", "-v", "error", "-y",
            "-f", "lavfi", "-i", f"color=black:s=320x180:r=30:d={seconds},drawbox=c=white:t=fill:enable='eq(n,0)'",
            "-f", "lavfi", "-i", f"aevalsrc='0.5*sin(2*PI*1000*t)*lt(t,0.05)':s=48000:d={seconds}",
            "-c:v", "libx264", "-pix_fmt", "yuv420p", "-c:a", "aac", name,
        ], check=True)
        f.write(f"file '{name}'\n")
```

```python:check.py
import subprocess
import sys

import numpy as np

SR = 48000


def run(path, *args):
    cmd = ["ffmpeg", "-v", "error", "-i", path, *args, "-"]
    return subprocess.run(cmd, capture_output=True, check=True).stdout


for path in sys.argv[1:]:
    pcm = np.frombuffer(run(path, "-vn", "-ac", "1", "-ar", str(SR), "-f", "f32le"), np.float32)
    on = np.flatnonzero(np.abs(pcm) > 0.1)
    beeps = np.split(on, np.flatnonzero(np.diff(on) > SR // 2) + 1)
    log = run(path, "-an", "-vf", "signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=-",
              "-f", "null").decode().splitlines()
    times = np.array([float(x.split("pts_time:")[1]) for x in log[::2]])
    luma = np.array([float(x.split("=")[1]) for x in log[1::2]])
    flash = times[luma > 128]
    print(path, f"ビープ{len(beeps)}個 白{len(flash)}回")
    if len(beeps) == len(flash):
        print("  ずれ(ms)", *(f"{(b[0] / SR - t) * 1000:.0f}" for b, t in zip(beeps, flash)))
    print("  音の長さ(ms)", *(f"{(b[-1] - b[0]) / SR * 1000:.0f}" for b in beeps))
```

`check.py`の「ずれ」は、ビープの時刻から白いコマの時刻を引いた値を表す。プラスなら音が遅い。このテスト用クリップ専用で、ほかの動画には使えない。

```powershell
python make_clips.py 10 2
ffmpeg -v warning -y -f concat -i list.txt -c copy joined.mp4
python check.py clip00.mp4 joined.mp4
```

```text:check.pyの出力
clip00.mp4 ビープ1個 白1回
  ずれ(ms) 0
  音の長さ(ms) 50
joined.mp4 ビープ10個 白10回
  ずれ(ms) 0 27 54 80 107 134 160 187 214 240
  音の長さ(ms) 50 50 50 50 50 50 50 50 50 50
```

`Non-monotonic DTS`の警告は9回で、つなぎ目の数と同じだった。DTSは、データの順番を決める時刻のこと。

Chromeで再生し、鳴った音の時刻をWeb Audioで取っても、ビープの間隔は9か所とも2.027秒だった。2秒ごとに鳴る音をつないだはずなんやけど。

ffmpegに付いてくるffprobeで`joined.mp4`の長さを見ると、映像は20.000秒、音声は20.021秒と出る。240ミリ秒のずれは、この数字からは読めない。

## 原因はAACの前と後ろの余り

ffmpegのAACは、音を1024サンプルずつの箱(パケット)に詰める。`clip00.mp4`の音声のパケットを見る。

```powershell
ffprobe -v error -select_streams a -show_entries packet=pts,duration,flags -of csv=p=0 clip00.mp4
```

```text:出力(先頭の2行と最後の1行)
-1024,1024,KD_,
0,1024,K__
95232,768,K__
```

左から、時刻、長さ(どちらもサンプル数)、目印。先頭の1024サンプルは時刻がマイナスで、捨てる印の`D`が付いてる。圧縮の都合で頭に入る部分で、Appleの[AACの遅れを説明した文書](https://developer.apple.com/library/archive/technotes/tn2258/_index.html)ではpriming、最後の箱を埋める無音はremainderと呼ばれてる。

2秒は48000Hzで96000サンプル。1024で割り切れないので、最後の箱は768サンプルぶんしか中身がなく、256サンプルが余る。

つないだあとの、1本目と2本目の境目はこうなってる。

```powershell
ffprobe -v error -select_streams a -show_entries packet=pts,duration -of csv=p=0 joined.mp4
```

```text:出力(94行目から97行目)
95232,1024
96256,1
96257,767
97024,1024
```

96256が1本目の最後の箱で、次の96257が、2本目の先頭にあった捨てるはずの箱。

つないだファイルでは1本目の先頭の箱も時刻0から数えるので、1本目の最後の箱は96256から始まる。[concatの説明](https://ffmpeg.org/ffmpeg-formats.html#concat-1)によると、次のファイルは前のファイルが終わる時刻から始まる。2本目の先頭は96000に来るはずで、順番が逆になる。それで[書き出しの処理](https://github.com/FFmpeg/FFmpeg/blob/n8.0.1/fftools/ffmpeg_mux.c#L177-L197)が時刻を96257に書きかえて、警告を出してる。

長さは1や767に詰められても、箱の中身は1024サンプルのまま。順に鳴らすと、つなぎ目ごとに1024+256で1280サンプル、26.7ミリ秒ずつ遅れる。

```text
1か所の遅れ = 1024 + (1024で割り切れるまでの不足分)
```

長さと周波数を変えて測った結果は、計算した遅れにつなぎ目の数を掛けた値と合う。

| クリップ | 1か所の遅れ(計算) | 最後のクリップのずれ(実測) |
|---|---:|---:|
| 1秒を30本、48000Hz | 24.0ミリ秒 | 696ミリ秒 |
| 1.5秒を10本、48000Hz | 36.0ミリ秒 | 324ミリ秒 |
| 2秒を10本、48000Hz | 26.7ミリ秒 | 240ミリ秒 |
| 3.2秒を10本、48000Hz | 21.3ミリ秒 | 192ミリ秒 |
| 2秒を10本、44100Hz | 43.4ミリ秒 | 390ミリ秒 |

3.2秒は1024でちょうど割り切れる長さで、それでも前の余りのぶんは遅れる。この長さでは`Non-monotonic DTS`の警告が1回も出なかった。時刻の食い違いが小さいと、ffmpegは警告を出さない。

遅れはつなぎ目の数だけ足される。同じ1分の動画でも、細かく分けたものほど大きくなりやすい。

## 直し方1 できあがったMP4をつなぐ

`list.txt`の順に、音声をPCMに戻して映像と同じ長さに切り、`pcm`フォルダに置く。`apad`は足りない音を無音で埋めるフィルター、`atrim`は決めた長さで切るフィルター。最後に全部をつなぎ、音声だけをAACにする。

手元のクリップで使うときは、`list.txt`に1行ずつ`file 'ファイル名'`の形で書く。映像の形式と大きさ、音声の周波数がそろっていて、どのクリップにも音声が入っていることが前提になる。下のコマンドで1本ずつ見比べられる。

```powershell
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,sample_rate,channels -of compact clip00.mp4
```

```text:出力
stream|codec_name=h264|width=320|height=180|r_frame_rate=30/1
stream|codec_name=aac|sample_rate=48000|channels=1|r_frame_rate=0/0
```

```python:fix.py
import subprocess
from pathlib import Path

lines = Path("list.txt").read_text(encoding="utf-8-sig").splitlines()
clips = [x.split("'")[1] for x in lines if x.startswith("file ")]
out = Path("pcm")
out.mkdir(exist_ok=True)
with open("list_pcm.txt", "w", encoding="utf-8") as f:
    for i, clip in enumerate(clips):
        length = subprocess.run([
            "ffprobe", "-v", "error", "-select_streams", "v:0",
            "-show_entries", "stream=duration", "-of", "csv=p=0", clip,
        ], capture_output=True, text=True, check=True).stdout.strip()
        mov = out / f"{i:03}.mov"
        subprocess.run([
            "ffmpeg", "-v", "error", "-y", "-i", clip, "-map", "0:v:0", "-map", "0:a:0",
            "-c:v", "copy", "-af", f"apad,atrim=end={length}", "-c:a", "pcm_s16le", mov,
        ], check=True)
        f.write(f"file '{mov.as_posix()}'\n")
subprocess.run([
    "ffmpeg", "-v", "error", "-y", "-f", "concat", "-i", "list_pcm.txt",
    "-c:v", "copy", "-c:a", "aac", "-b:a", "192k", "fixed_pcm.mp4",
], check=True)
```

```powershell
python fix.py
python check.py fixed_pcm.mp4
```

```text:出力
fixed_pcm.mp4 ビープ10個 白10回
  ずれ(ms) 0 0 0 0 0 0 0 0 0 0
  音の長さ(ms) 50 50 50 50 50 50 50 50 50 50
```

表に載せたほかの長さと44100Hzのクリップでも、ずれは全部0。Chromeで測ったビープの間隔も2.000秒に戻った。

映像は`-c:v copy`なので、`joined.mp4`と`fixed_pcm.mp4`から映像だけを取り出したMD5は同じ値になった。音声はAACを一度戻して圧縮し直すので、そのぶんの劣化はある。`pcm`フォルダは、終わったら消してよい。

## 直し方2 書き出すときからPCMにする

クリップを自分のプログラムで書き出しているなら、途中のファイルを`.mov`にして、音声を`-c:a pcm_s16le`で保存する。つなぐときに初めてAACにすると、余りが付くのは最後の1回だけになる。

```powershell
ffmpeg -v error -y -f concat -i list.txt -c:v copy -c:a aac out.mp4
```

`make_clips.py`の`aac`を`pcm_s16le`、`.mp4`を`.mov`に変えて作った10本では、ずれは全部0だった。音声の圧縮も1回で済む。

## aresampleは頭の音を削る

`aresample=async=1`は、時刻の番号に音を合わせる指定。既定では0.1秒ずれるまで音を足し引きしないので([min_hard_compの説明](https://ffmpeg.org/ffmpeg-resampler.html#Resampler-Options))、0.001秒に下げて試した。

```powershell
ffmpeg -v error -y -f concat -i list.txt -c:v copy -af aresample=async=1:min_hard_comp=0.001 -c:a aac fixed.mp4
python check.py fixed.mp4
```

```text:出力
fixed.mp4 ビープ10個 白10回
  ずれ(ms) 0 6 6 6 6 6 6 6 6 6
  音の長さ(ms) 50 45 45 45 45 45 45 45 45 45
```

ずれは増えなくなったけど、50ミリ秒のビープが2本目から45ミリ秒になってる。前のクリップの余りは残したまま、次のクリップの頭を削って時刻を合わせた形。

1.5秒のクリップ10本だと、ビープは35ミリ秒まで短くなった。同じ10本を`min_hard_comp`なしの`async=1`でつなぐと、8個目のビープが丸ごと消えて9個しか残らない。セリフや効果音がクリップの頭から始まる動画では、出だしが欠けることがある。

## ずれが残った書き方

2秒のクリップ10本で、ほかの書き方も測った。`+genpts`は時刻を付け直す指定、`duration`はクリップの長さを一覧に書く行。`concat:`は一覧を使わずにファイルを直接並べる書き方で、最後の行のフィルターとは別のもの。

| 書き方 | 10本目のずれ |
|---|---:|
| `-c copy`に`-fflags +genpts`を足す | 240ミリ秒 |
| `list.txt`に`duration 2`の行を足す | 240ミリ秒 |
| MPEG-TSに変えて`concat:`でつなぐ | 240ミリ秒 |
| `-c:v copy -c:a aac`で音声だけ圧縮し直す | 48ミリ秒 |
| concatフィルターで映像も圧縮し直す | 15ミリ秒 |

音声だけの圧縮し直しでは、前の余りは消えるけど、後ろの256サンプルが残って5ミリ秒ずつたまる。

[concatフィルター](https://ffmpeg.org/ffmpeg-filters.html#concat)は、クリップごとに映像と音声の長い方に合わせてつなぐ。ずれは-12〜16ミリ秒の間を行き来して、10本の中ではたまっていかなかった。

## 試していない範囲

- macOSとLinux、ffmpeg 8.0.1以外の版
- スマートフォンやカメラで撮った動画、ffmpeg以外で書き出したAAC(余りの長さが違うことがあり、Appleの文書では前の余りは2112サンプル)
- 29.97fpsや可変フレームレートのクリップ
- 音声が2本以上あるクリップ、5.1chの音声
- Chrome以外のプレーヤーや動画編集ソフトでの再生
