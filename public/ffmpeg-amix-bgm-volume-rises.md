---
title: ffmpegのamixで声が終わるとBGMが大きくなる。normalize=0で音量を固定する
tags:
  - ffmpeg
  - Python
  - 音声処理
  - 動画編集
  - 動画
private: false
updated_at: '2027-01-02T19:10:04+09:00'
id: bdcdbceed472f7d27f1f
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![切り絵風の絵。左のマイクから出た青緑色の短い波が途中で消え、その下のオレンジ色の波が右のスピーカーへ向かって大きくなっていく](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-amix-bgm-volume-rises/hero.png)

ffmpegの`amix`で声5本とBGM1本を混ぜると、BGMが最初はやたら小さくて、声が1本終わるたびに大きくなっていく。声とBGMに見立てた合成音で測ったら、最後の振幅は最初の6倍になってた。

`amix`は、まだ終わっていない入力の数で音量を割ってる。`normalize=0`を足すと割らなくなって、BGMはずっと元の音量で鳴ってる。

```bash
ffmpeg -i voice.wav -i bgm.wav -filter_complex "amix=inputs=2:normalize=0" out.wav
```

ただ、割らない分だけ合計が大きくなって音割れしやすい。防ぐには、うしろに`alimiter`を足す。

![BGMの振幅のグラフ。amixのままだと0.033から始まり、声が終わるたびに上がって13.5秒で0.2になる。normalize=0を足すと最初から最後まで0.2](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-amix-bgm-volume-rises/curve.png)

## 環境

- Windows 11
- ffmpeg 8.0.1(gyan.devのfull build)
- Python 3.12.10、NumPy 2.5.2(音量を測るのに使う)

## 再現手順

声の代わりに400Hz、BGMの代わりに1000Hzの音を使う。高さを分けておくと、混ぜたあとでも片方ずつ音量を測れる。

```bash
ffmpeg -f lavfi -i "aevalsrc=0.5*sin(2*PI*400*t):s=48000:d=4" voice.wav
ffmpeg -f lavfi -i "aevalsrc=0.5*sin(2*PI*400*t):s=48000:d=1.5" clip.wav
ffmpeg -f lavfi -i "aevalsrc=0.2*sin(2*PI*1000*t):s=48000:d=16" bgm.wav
```

`voice.wav`は4秒、`clip.wav`は1.5秒、`bgm.wav`は16秒。BGMの振幅は0.2にしてある。振幅は波の高さのことで、16ビットのwavだと1.0を超えた分はつぶれて音割れになる。

下のコマンドは`out.wav`を何度も使い回すので、上書きするか聞かれたら`y`と打つ。

下のスクリプトは、指定した時刻から0.1秒ぶんを取り出して、指定した高さの音の振幅を出す。最後の行は全体の最大値と長さ。

```python:measure.py
import subprocess, sys
import numpy as np

SR = 48000
path, freq = sys.argv[1], float(sys.argv[2])
times = [float(t) for t in sys.argv[3:]]

raw = subprocess.run(
    ["ffmpeg", "-v", "error", "-i", path, "-ac", "1", "-ar", str(SR), "-f", "f32le", "-"],
    stdout=subprocess.PIPE, check=True).stdout
x = np.frombuffer(raw, dtype=np.float32)

n = SR // 10
wave = np.exp(-2j * np.pi * freq * np.arange(n) / SR)
for t in times:
    i = round(t * SR)
    amp = 2 * abs(np.dot(x[i:i + n], wave)) / n
    print(f"{t:5.1f}s  {amp:.3f}")
print(f"peak   {np.abs(x).max():.3f}  length {len(x) / SR:.3f}s")
```

### 声1本とBGM

BGMを1つ目、声を2つ目に渡して混ぜ、BGMの高さだけを測る。

```bash
ffmpeg -i bgm.wav -i voice.wav -filter_complex "amix=inputs=2" out.wav
python measure.py out.wav 1000 1 3.8 4 5 5.5 6 8 15
```

```text:出力
  1.0s  0.100
  3.8s  0.100
  4.0s  0.102
  5.0s  0.138
  5.5s  0.166
  6.0s  0.200
  8.0s  0.200
 15.0s  0.200
peak   0.341  length 16.000s
```

声が鳴ってる間のBGMは、元の半分の0.100。4秒で声が終わると、2秒かけて0.200まで戻る。

### 声5本とBGM

動画では、声を何本も時刻をずらして置く。`adelay`で2.5秒おきに並べて混ぜるとこうなる。

`[2]`は3つ目に渡したファイル(0から数える)、`[v2]`は遅らせた音に付けた名前を指す。`inputs`には混ぜる本数を書く。`all=1`は左右とも遅らせる設定。

```bash
ffmpeg -i bgm.wav -i clip.wav -i clip.wav -i clip.wav -i clip.wav -i clip.wav -filter_complex "[2]adelay=2500:all=1[v2];[3]adelay=5000:all=1[v3];[4]adelay=7500:all=1[v4];[5]adelay=10000:all=1[v5];[0][1][v2][v3][v4][v5]amix=inputs=6" five.wav
python measure.py five.wav 1000 0.5 3 5.5 8 10.5 15
python measure.py five.wav 400 0.5 3 5.5 8 10.5
```

| 時刻 | 鳴っている声 | BGMの振幅(元は0.2) | 声の振幅(元は0.5) |
|---|---|---|---|
| 0.5秒 | 1本目 | 0.033 | 0.083 |
| 3秒 | 2本目 | 0.038 | 0.096 |
| 5.5秒 | 3本目 | 0.048 | 0.119 |
| 8秒 | 4本目 | 0.062 | 0.156 |
| 10.5秒 | 5本目 | 0.091 | 0.227 |
| 15秒 | なし | 0.200 | |

大きくなるのはBGMだけじゃない。同じ`clip.wav`を5回並べただけなのに、5本目の声は1本目の2.7倍ある。

## 原因

[公式ドキュメントのamix](https://ffmpeg.org/ffmpeg-filters.html#amix)を見ると、`normalize`っていう設定があって、何も書かないと有効になってる。有効だと、入力の音量を自動で変えてから足す。[ソースコード](https://github.com/FFmpeg/FFmpeg/blob/n8.0/libavfilter/af_amix.c)では、割る数が「まだ終わっていない入力の数」になってる(入力ごとの倍率`weights`を指定しないとき)。

6本を渡した最初の時点では、全部が6分の1になる。BGMは0.2 ÷ 6で0.033。

`adelay`が頭に足した無音も入力の一部なので、まだ鳴っていない声も数に入る。一度に鳴る声が1本だけでも、6本ぶん割られる。声が終わると数が1つ減り、残りの音量が上がる。最後にBGMだけになると、割る数は1になる。

上がるのにかかる時間は`dropout_transition`で決まっていて、既定だと入力が1本終わるごとに2秒。

## 直し方

`normalize=0`を足すと、割らずにそのまま足す。

```bash
ffmpeg -i bgm.wav -i clip.wav -i clip.wav -i clip.wav -i clip.wav -i clip.wav -filter_complex "[2]adelay=2500:all=1[v2];[3]adelay=5000:all=1[v3];[4]adelay=7500:all=1[v4];[5]adelay=10000:all=1[v5];[0][1][v2][v3][v4][v5]amix=inputs=6:normalize=0" five-fix.wav
```

BGMは測った6か所とも0.200、声は5本とも0.500になった。どっちも元の音量と同じ。

BGMを声より小さくしたいときは、`weights`で入力ごとの倍率を渡す。下の例だと、声はそのまま、BGMは0.3倍になる。

```bash
ffmpeg -i voice.wav -i bgm.wav -filter_complex "amix=inputs=2:weights=1 0.3:normalize=0" out.wav
```

BGMは声の途中も、声が終わったあとも0.060だった。`weights`だけで`normalize=0`を付けないと、0.046から0.200まで上がる。

### 動画に入れるときの形

`video.mp4`に、BGMと声2本を入れる。声の2本目は5秒から鳴らす。

```bash
ffmpeg -i video.mp4 -i bgm.wav -i clip.wav -i clip.wav -filter_complex "[1]volume=0.5[bgm];[3]adelay=5000:all=1[v2];[bgm][2][v2]amix=inputs=3:normalize=0,alimiter=limit=0.9:level=0:latency=1[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k out.mp4
```

`adelay`の`all=1`は、ステレオの声を左右とも遅らせるための設定。付けずに`adelay=2500`とだけ書くと、左だけが2.5秒遅れて、右は頭から鳴った。

`video.mp4`にもとから入っている音は、このコマンドだと`out.mp4`に入らない。残すなら`[bgm][2][v2]`のうしろに`[0:a]`を足して、`inputs`を4にする。

BGMのほうが動画より長いと、音だけが動画のあとまで続く。16秒の動画に20秒のBGMを入れたら、音は20秒あった。`out.mp4`の前に`-shortest`を足すと、音も16秒で終わった。

## 音割れの対策

`normalize=0`だと、合計が1.0を超えることがある。16ビットのwavなどに書き出すと、超えた所で波形の頭がつぶれる。公式ドキュメントにも、`normalize`を切るときは激しい音割れに気をつけるよう書いてある。

振幅0.8の声と0.4のBGMを足して、16ビットのwavに書き出した。

```bash
ffmpeg -f lavfi -i "aevalsrc=0.8*sin(2*PI*400*t):s=48000:d=4" loud.wav
ffmpeg -i bgm.wav -af volume=2 bgm-loud.wav
ffmpeg -i loud.wav -i bgm-loud.wav -filter_complex "amix=inputs=2:normalize=0" lim.wav
```

`alimiter`は、決めた大きさを超えそうな所だけ音量を下げるフィルター。`normalize=0`のうしろに、カンマでつないで足す。

| `normalize=0`のうしろ | 全体の最大値 | 声がある所のBGM | 声が終わったあとのBGM |
|---|---|---|---|
| なし | 1.000 | 0.378 | 0.400 |
| `,alimiter=limit=0.9` | 1.000 | 0.342 | 0.444 |
| `,alimiter=limit=0.9:level=0` | 0.900 | 0.308 | 0.400 |

`limit=0.9`って書いたのに、最大値は1.000のままなんやけど。

[alimiterの説明](https://ffmpeg.org/ffmpeg-filters.html#alimiter)を見ると、`level`という設定が既定で有効で、抑えたあとの音を0dB(最大値1.0)まで持ち上げると書いてある。声が無い所のBGMまで0.444に上がるのもこのせい。`level=0`で切ると、最大値は0.900で止まった。

表は`latency=1`を付けずに測った。これは`alimiter`で音が遅れるぶんを詰める設定で、付けないと出だしが5ミリ秒遅れた。付けても、表の3行目の数字は変わらない。全部つなぐとこうなる。

```bash
ffmpeg -i loud.wav -i bgm-loud.wav -filter_complex "amix=inputs=2:normalize=0,alimiter=limit=0.9:level=0:latency=1" lim.wav
```

`alimiter`が働いてる間は、声と一緒にBGMも下がる。3行目だと0.308から0.400で、声が終わるとBGMが大きくなる症状が小さく戻ってくる。先に`volume`か`weights`でBGMを下げて、合計が0.9に届かないようにしておくと、これは出ない。

## volume=2で上がり幅が増える

半分になった分を、うしろの`volume=2`で戻す書き方。

```bash
ffmpeg -i bgm.wav -i voice.wav -filter_complex "amix=inputs=2,volume=2" out.wav
```

声がある間は0.200で、元の音量に戻る。声が終わると0.400まで上がった。割る数が1になっても、2倍は残るから。

## dropout_transition=0だと一瞬で上がる

`dropout_transition=0`は、音量が上がるのを止める設定に見えるけど、切り替えにかける時間が0になるだけ。声が終わった4秒の所で、BGMが0.100から0.200に跳ねた。

反対にとても長くすると、上がるのが遅すぎて、ほぼ止まって見える。

```bash
ffmpeg -i bgm.wav -i voice.wav -filter_complex "amix=inputs=2:dropout_transition=1000,volume=2" out.wav
```

16秒の音だと0.200のままで、15秒の所だけ0.201だった。`volume`の数は入力の本数に合わせる。声5本とBGMの6本で`volume=6`にしたら、BGMは0.200のままだった。

`normalize`が無い古いffmpegだと、この形が代わりの候補になる。ソースコードを見ると、[4.3のamix](https://github.com/FFmpeg/FFmpeg/blob/n4.3/libavfilter/af_amix.c)には`normalize`が無く、[4.4](https://github.com/FFmpeg/FFmpeg/blob/n4.4/libavfilter/af_amix.c)にはある。4.3では動かしていない。

## 入力の順番で変わること

モノラルの声を1つ目、ステレオのBGMを2つ目に渡すと、出力がモノラルになった。BGMを1つ目にすると、ステレオのまま出てくる。声を1つ目にしたいなら、先にステレオにしておく。

```bash
ffmpeg -f lavfi -i "aevalsrc=0.2*sin(2*PI*1000*t)|0.2*sin(2*PI*1500*t):s=48000:d=16" bgm-stereo.wav
ffmpeg -i voice.wav -i bgm-stereo.wav -filter_complex "[0]aformat=channel_layouts=stereo[v];[v][1]amix=inputs=2:normalize=0" out.wav
```

モノラルの声をステレオにすると、声の振幅は0.500から0.354に下がった。BGMを1つ目にして自動で変換させても、同じ0.354になる。下げたくないときは、`aformat`の所を`pan=stereo|c0=c0|c1=c0`に変えると、左右とも0.500のままだった。

あと、`normalize`が有効なまま声を1つ目に渡すと、同じコマンドなのに音量の上がり方がそろわない。`voice.wav`と`bgm.wav`で20回ずつ動かして、声が終わった直後(4秒)のBGMを比べた結果がこれ。

| 1つ目の入力 | 4秒のBGMの振幅 |
|---|---|
| BGM | 20回とも0.102 |
| 声 | 0.102から0.148までばらつく |

`normalize=0`だと、声を1つ目にしても20回とも0.200だった。

## 試していない範囲

- MacとLinux
- ffmpeg 8.0.1以外の版(4.3と4.4はソースコードを読んだだけ)
- 本物の声と曲(ここの数字は全部、合成した音で測った)
- 声に合わせてBGMを自動で下げる`sidechaincompress`
