---
title: "ffmpegのmp3をpipe:1で受け取ると、ループの継ぎ目に無音の隙間ができる"
emoji: "🔁"
type: "tech"
topics: ["ffmpeg", "mp3", "python", "webaudio"]
published: true
---

![管から出た波形が大きな輪につながり、輪の右上の1か所だけ波形が途切れている絵](/images/ffmpeg-mp3-pipe-loop-gap/hero.png)

ffmpegが標準出力(`pipe:1`)に書いたmp3をPythonで受け取ると、2秒のループ音源に約38ミリ秒の無音が付きました。ループさせると1周ごとにこの隙間が入ります。同じ設定でファイルに直接書かせたmp3には付きません。

標準出力に書いたmp3には、余分なサンプルの数を伝える先頭の「Infoフレーム」が入りません。これから作るならファイルに直接書かせます。手元にあるmp3は、Web Audio APIの`loopStart`と`loopEnd`で隙間を飛ばせます。

## 環境

- Windows 11
- ffmpeg 8.0.1(gyan.devのfull build、mp3のエンコーダーはlibmp3lame)
- Python 3.12.10、NumPy 2.5.2(`pip install numpy`)
- Chrome 159、Edge 159

## 再現手順

元になる2秒のループ音源を、44.1kHzのモノラルで作ります。0.5Hz刻みの正弦波を重ねているので、どの波も2秒でちょうど整数回振れ、終わりと先頭がつながります。

```python:make_loop.py
import wave
import numpy as np

RATE = 44100
N = 88200  # 2秒

rng = np.random.default_rng(1)
t = np.arange(N) / RATE
x = np.zeros(N)
for f in np.arange(100, 4000, 0.5):
    x += np.sin(2 * np.pi * f * t + rng.uniform(0, 2 * np.pi))
x = x / np.abs(x).max() * 0.5

with wave.open("loop.wav", "wb") as w:
    w.setnchannels(1)
    w.setsampwidth(2)
    w.setframerate(RATE)
    w.writeframes((x * 32767).astype("<i2").tobytes())
```

標準出力で受け取る側のスクリプトです。サーバーやバッチ処理で、一時ファイルを作らずにmp3を受け取るときの形にしてあります。

```python:pipe.py
import subprocess

p = subprocess.run(
    ["ffmpeg", "-v", "error", "-i", "loop.wav",
     "-c:a", "libmp3lame", "-b:a", "192k", "-f", "mp3", "pipe:1"],
    check=True, stdout=subprocess.PIPE,
)
with open("pipe.mp3", "wb") as f:
    f.write(p.stdout)
```

mp3を音の波形に戻す(デコードする)と何サンプルになるかを、次のスクリプトで数えます。

```python:count.py
import subprocess
import sys

for name in sys.argv[1:]:
    pcm = subprocess.run(
        ["ffmpeg", "-v", "error", "-i", name, "-f", "s16le", "-ac", "1", "-ar", "44100", "pipe:1"],
        check=True, stdout=subprocess.PIPE,
    ).stdout
    print(f"{name:12} {len(pcm) // 2}")
```

ファイルに直接書く`file.mp3`も作り、3つを並べて数えました。

```powershell
python make_loop.py
ffmpeg -v error -y -i loop.wav -c:a libmp3lame -b:a 192k file.mp3
python pipe.py
python count.py loop.wav file.mp3 pipe.mp3
```

```text:出力
loop.wav     88200
file.mp3     88200
pipe.mp3     89856
```

`pipe.mp3`を作るときにエラーは出ません。`-v error`を外すと`Guessed Channel Layout: mono`という警告が1行出ますが、ファイルに直接書くときも同じ行が出ます。Infoフレームが入らないことを知らせる表示はありませんでした。

増えた1656サンプルが前と後ろのどちらに付いたかは、元の音と波形を重ねて、いちばん合う位置を探すと分かります。

```python:find_head.py
import subprocess
import sys
import numpy as np

def decode(name):
    pcm = subprocess.run(
        ["ffmpeg", "-v", "error", "-i", name, "-f", "f32le", "-ac", "1", "-ar", "44100", "pipe:1"],
        check=True, stdout=subprocess.PIPE,
    ).stdout
    return np.frombuffer(pcm, "<f4")

src, mp3 = decode(sys.argv[1]), decode(sys.argv[2])
size = 2 ** int(np.ceil(np.log2(len(src) + len(mp3))))
corr = np.fft.irfft(np.fft.rfft(mp3, size) * np.conj(np.fft.rfft(src, size)), size)
head = int(np.argmax(corr[:5000]))
print("HEAD", head, "LENGTH", len(src), "後ろ", len(mp3) - len(src) - head)
```

```text:python find_head.py loop.wav pipe.mp3
HEAD 1105 LENGTH 88200 後ろ 551
```

前に1105、後ろに551でした。下の図は、同じmp3を2回つないだときの継ぎ目です。

![上段のfile.mp3は継ぎ目でも波形が途切れず、下段のpipe.mp3は中央の約38ミリ秒だけ波形が平らになっている図](/images/ffmpeg-mp3-pipe-loop-gap/seam.png)

ChromeとEdgeの`decodeAudioData`に渡しても、`file.mp3`は88200、`pipe.mp3`は89856でした。ブラウザーのゲームで鳴らすときも、同じ長さの隙間が入ります。

## 原因はInfoフレームの有無

mp3は1152サンプルのフレーム単位で音を記録します。エンコードすると先頭に遅れの分が付き、末尾もフレームの区切りまで埋められます。余分なサンプルの数は、先頭のInfoフレーム(Xing/LAMEフレームとも呼ばれます)に書かれます。`file.mp3`のInfoフレームには遅れ576と埋め草1080が入っていて、合計は1656です。前後の内訳が1105と551に分かれるのは、読む側の処理でも位置が529ずれるためと考えられます。

2つのmp3に、この目印があるかを調べます。

```python:has_info.py
import sys

for name in sys.argv[1:]:
    head = open(name, "rb").read(4096)
    print(f"{name:12} {'あり' if b'Info' in head or b'Xing' in head else 'なし'}")
```

```text:python has_info.py file.mp3 pipe.mp3
file.mp3     あり
pipe.mp3     なし
```

[ffmpegのmp3マルチプレクサーの説明](https://ffmpeg.org/ffmpeg-formats.html#mp3)によると、このフレームは既定で有効です。ただし書かれるのは、出力がシークできるとき(書いたあとで前の位置に戻れるとき)だけです。標準出力のパイプは戻れないので、フレームごと省かれます。

このフレームを書かせない`-write_xing 0`を付けて、ファイルに直接出したmp3も作りました。`pipe.mp3`と1バイトも違いませんでした。

## 増えるサンプル数は音の長さで変わる

元の長さを9通りに変えて`pipe:1`で受け取ると、増えた数は1368から2160の間で変わりました。どれも次の式と一致します。Nは元のサンプル数です。

```text
ceil((N + 1105) / 1152) * 1152 - N
```

前に付く1105は、この環境のlibmp3lameで測った値です。残りが後ろの埋め草になります。

| 元のサンプル数 | デコード後 | 増えた数 |
|---:|---:|---:|
| 22050 | 24192 | 2142 |
| 44100 | 46080 | 1980 |
| 47000 | 48384 | 1384 |
| 88200 | 89856 | 1656 |
| 100000 | 101376 | 1376 |
| 123456 | 125568 | 2112 |
| 150000 | 152064 | 2064 |
| 176400 | 178560 | 2160 |
| 441000 | 442368 | 1368 |

44.1kHzなら約31〜49ミリ秒の隙間です。

## 直し方1 ファイルに直接書かせる

出力先を`pipe:1`からファイル名に替えます。Pythonでバイト列が欲しいときは、一時フォルダに書かせてから読みます。

```python:tmpfile.py
import subprocess
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as d:
    out = Path(d) / "out.mp3"
    subprocess.run(
        ["ffmpeg", "-v", "error", "-i", "loop.wav",
         "-c:a", "libmp3lame", "-b:a", "192k", str(out)],
        check=True,
    )
    data = out.read_bytes()  # 欲しかったバイト列

Path("tmp.mp3").write_bytes(data)
```

開いたファイルをPythonから渡したいなら、`pipe:1`を`fd:`に替える方法もあります。[ffmpegのプロトコルの説明](https://ffmpeg.org/ffmpeg-protocols.html#fd)によると、`fd:`はpipeと違い、相手が普通のファイルならシークできます。

```python:fd.py
import subprocess

with open("fd.mp3", "wb") as f:
    subprocess.run(
        ["ffmpeg", "-v", "error", "-i", "loop.wav",
         "-c:a", "libmp3lame", "-b:a", "192k", "-f", "mp3", "fd:"],
        check=True, stdout=f,
    )
```

2つのスクリプトを動かして数えると、どちらも元の長さでした。

```text:python count.py tmp.mp3 fd.mp3
tmp.mp3      88200
fd.mp3       88200
```

`pipe:1`のままで`stdout=f`にしたものは89856のままです。`fd:`でも`stdout=subprocess.PIPE`で受けると89856に戻ります。

## 直し方2 再生範囲を指定する

mp3を作り直せないときは、再生する側で範囲を指定します。`HEAD`と`LENGTH`には、元のwavがあれば`find_head.py`に出た数を入れます。

```html:loop.html
<!doctype html>
<meta charset="utf-8">
<button id="play">再生</button>
<script>
const HEAD = 1105;    // 前に付いたサンプル数
const LENGTH = 88200; // 元の音のサンプル数
const RATE = 44100;

document.getElementById("play").onclick = async () => {
  const ctx = new AudioContext({ sampleRate: RATE });
  const data = await (await fetch("pipe.mp3")).arrayBuffer();
  const src = ctx.createBufferSource();
  src.buffer = await ctx.decodeAudioData(data);
  src.loop = true;
  src.loopStart = HEAD / RATE;
  src.loopEnd = (HEAD + LENGTH) / RATE;
  src.connect(ctx.destination);
  src.start(0, HEAD / RATE);
};
</script>
```

`pipe.mp3`と同じフォルダで`python -m http.server`を動かし、`http://localhost:8000/loop.html`を開きます。HTMLファイルを直接開くと`fetch`でmp3を読めません。`sampleRate`を省くと機器の設定に合わせて変換され、サンプル数が変わることがあります。

[Web Audio APIの仕様](https://webaudio.github.io/web-audio-api/#dom-audiobuffersourcenode-loopstart)では、`loopStart`と`loopEnd`は音の先頭からの秒数です。`start`の2つ目の引数も同じ位置にしないと、最初の1周だけ頭に無音が付きます。

同じ指定を`OfflineAudioContext`に入れて3周分を書き出し、元の音を3回並べたものと比べました。波形の値の範囲は-1から1です。右の列は、10ミリ秒ずつに区切ったうちの、ほぼ無音の区間の数です。ChromeとEdgeの結果は同じでした。

| 鳴らし方 | 元との差の最大 | -40dBを下回る10ミリ秒の区間 |
|---|---:|---:|
| `file.mp3`をそのままループ | 0.015 | 0個 |
| `pipe.mp3`をそのままループ | 0.827 | 8個 |
| `pipe.mp3`に範囲を指定 | 0.015 | 0個 |

範囲を指定した`pipe.mp3`の差は、ファイルに直接書いたmp3と同じ大きさまで下がっています。

## 直し方3 切ってから作り直す

位置を指定して切り、エンコードし直すと88200に戻ります。元の長さと前に付いた数が要ります。mp3への圧縮は2回かかります。

```powershell
ffmpeg -v error -y -i pipe.mp3 -af "atrim=start_sample=1105:end_sample=89305,asetpts=PTS-STARTPTS" -c:a libmp3lame -b:a 192k trimmed.mp3
```

## 直らなかった方法

`-c copy`で入れ直すと、再エンコードはされませんが隙間が残ります。

```powershell
ffmpeg -v error -y -i pipe.mp3 -c copy copied.mp3
python has_info.py copied.mp3
python count.py copied.mp3
```

```text:出力
copied.mp3   あり
copied.mp3   89327
```

Infoフレームは付きましたが、サンプル数は元より1127多いままです。内訳は前が576、後ろが551でした。元のmp3に余分なサンプルの数が残っていないので、入れ直しても正しい値は戻りません。

## ほかの形式で同じ音を数えた結果

ファイルに直接書かせたときの、デコード後のサンプル数です。元は88200です。設定はmp3とAACが192kbps、Vorbisが`-q:a 6`、Opusが160kbps、FLACが既定です。

| 形式 | ffmpegで読む | Chrome・Edgeで読む |
|---|---:|---:|
| mp3 | 88200 | 88200 |
| AAC(.m4a) | 89088 | 88200 |
| AAC(.aac) | 90112 | 90112 |
| Vorbis(.ogg) | 88200 | 88200 |
| Opus(.ogg) | 88200 | 88199 |
| FLAC | 88200 | 88200 |

`.aac`はファイルに直接書いても1912サンプル増えます。同じAACでも、`.m4a`はブラウザーで読むと元の長さで、ffmpegで読むと後ろに888サンプル付きます。Opusは内部が48kHzなので、44.1kHzに戻して数えています。

## 試していない範囲

- FirefoxとSafari、スマートフォンのブラウザー
- `<audio loop>`でのループ再生(測ったのはWeb Audio APIだけです)
- 44.1kHz以外のmp3と、libmp3lame以外のエンコーダー
- UnityやGodotなど、ゲームエンジンへの読み込み

別のエンコーダーで作られたmp3では、前に付く数が1105とは限りません。元のwavが無いと`find_head.py`も使えないので、書き出しに使ったwavはmp3と一緒に残しておきます。
