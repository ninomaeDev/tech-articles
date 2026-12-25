---
title: 'ffmpegでPNGをmp4にするとChromeで赤が255,24,0にずれる'
tags:
  - ffmpeg
  - H.264
  - 動画
  - Python
  - Chrome
private: false
updated_at: '2026-12-25T19:17:06+09:00'
id: 57ec067321396ebea3cb
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![左の写真立てにある赤・緑・青の色紙が中央の機械を通り、右の動画の画面では赤がオレンジ寄りに、緑が暗めに映っている絵](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-png-mp4-bt709-color-shift/hero.png)

真っ赤(255,0,0)のPNGをffmpegでH.264のmp4にしてChromeで開くと、赤は255,24,0で表示されました。緑は0,255,0が0,216,0です。

多くの動画は、色をRGBではなくYUV(明るさと色の差)で持ちます。RGBとの変換式にはSD向けのBT.601とHD向けのBT.709があり、ffmpegは601で変換し、Chromeは709で戻していました。

変換の式と、mp4に書く色のタグを両方ともBT.709にそろえると直ります。`in1080.png`を手元のPNGの名前に替えて使います。

```powershell
$vf = "scale=out_color_matrix=bt709:out_range=tv,format=yuv420p,setparams=color_primaries=bt709:color_trc=bt709"
ffmpeg -y -loop 1 -i in1080.png -t 1 -vf $vf -c:v libx264 -crf 12 fixed.mp4
```

タグだけをBT.709にしても色はずれたままです。作り終えたmp4は、再エンコードなしでも直せました。

## 環境

- Windows 11、Windows PowerShell 5.1
- ffmpeg 8.0.1(gyan.devのfull build、H.264のエンコーダーはlibx264)
- Python 3.12.10、Pillow 12.3.0(`pip install pillow`)
- Chrome 159、Edge 159(どちらもヘッドレスで起動)

## 再現手順

6色を縦の帯に並べたPNGを、1920x1080と960x540で作ります。

```python:make_png.py
from PIL import Image

COLORS = [(255, 0, 0), (0, 255, 0), (0, 0, 255), (230, 80, 40), (0, 120, 200), (128, 128, 128)]

for w, h in [(1920, 1080), (960, 540)]:
    im = Image.new("RGB", (w, h))
    for i, c in enumerate(COLORS):
        im.paste(c, (w * i // 6, 0, w * (i + 1) // 6, h))
    im.save(f"in{h}.png")
```

1秒のmp4にします。`-pix_fmt yuv420p`は、画素の形式を配信用の動画で広く使われる4:2:0にする指定です。

```powershell
python make_png.py
ffmpeg -v error -y -loop 1 -i in1080.png -t 1 -c:v libx264 -crf 12 -pix_fmt yuv420p default.mp4
```

mp4に書かれた色のタグを読むスクリプトも用意します。

```python:tags.py
import json
import subprocess
import sys

KEYS = ["color_space", "color_primaries", "color_transfer"]

for name in sys.argv[1:]:
    p = subprocess.run(
        ["ffprobe", "-v", "error", "-select_streams", "v:0",
         "-show_entries", "stream=" + ",".join(KEYS), "-of", "json", name],
        check=True, stdout=subprocess.PIPE,
    )
    s = json.loads(p.stdout)["streams"][0]
    print(f"{name:14}", *[s.get(k, "なし") for k in KEYS])
```

`color_space`がRGBとYUVを行き来する式(行列)、`color_primaries`が三原色の色度、`color_transfer`が明るさのカーブを表します。

ブラウザーが戻した色は、再生したフレームをcanvasに描いて読みます。

```html:check.html
<!doctype html>
<meta charset="utf-8">
<pre id="out"></pre>
<script>
const files = new URLSearchParams(location.search).get("f").split(",");

(async () => {
  for (const name of files) {
    const v = document.createElement("video");
    v.muted = true;
    v.src = name;
    v.onerror = () => (out.textContent += name + " を読めません\n");
    document.body.append(v);
    const shown = new Promise((ok) => v.requestVideoFrameCallback(ok));
    await v.play();
    await shown;
    v.pause();
    const c = document.createElement("canvas");
    c.width = v.videoWidth;
    c.height = v.videoHeight;
    const g = c.getContext("2d");
    g.drawImage(v, 0, 0);
    const px = [];
    for (let i = 0; i < 6; i++) {
      const x = Math.floor((c.width * (i + 0.5)) / 6);
      px.push(g.getImageData(x, c.height / 2, 1, 1).data.slice(0, 3).join(","));
    }
    out.textContent += name + "\n  " + px.join(" | ") + "\n";
  }
  document.title = "done";
})();
</script>
```

同じフォルダで`python -m http.server`を動かし、`http://localhost:8000/check.html?f=default.mp4`を開きます。`?f=fixed.mp4,retag.mp4`のようにカンマで区切ると、続けて表示します。サーバーは動かしたままにし、続きのコマンドは同じフォルダで開いた別のPowerShellで打ちます。HTMLファイルを直接開くと、canvasの読み取りがブラウザーに止められます。

```text:python tags.py default.mp4
default.mp4    なし なし なし
```

```text:check.htmlの表示
default.mp4
  255,24,0 | 0,216,0 | 0,15,255 | 244,92,35 | 0,113,205 | 128,128,128
```

灰色は変わらず、色の付いた帯だけがずれました。下の図は、色の付いた5色を並べたものです。

![上段の元のPNG、中段のdefault.mp4、下段のfixed.mp4の5色を並べた図。中段は赤が255,24,0、緑が0,216,0で、下段は元との差が1以内](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/ffmpeg-png-mp4-bt709-color-shift/compare.png)

## 原因は行きと帰りで違う行列

`default.mp4`の中の赤は、YUVで(81,90,240)でした。BT.601の式で255,0,0を変換した値です。BT.709の式なら(63,102,240)になります。

(81,90,240)をBT.709の式で戻すと、緑の成分は次の計算で24になります。

```text
1.164 * (81 - 16) - 0.213 * (90 - 128) - 0.533 * (240 - 128) = 24.1
```

Chromeが返した255,24,0と合います。`default.mp4`には色のタグがなく、再生する側はどちらの式で変換されたのかをファイルから読み取れません。

ffmpegで`default.mp4`をPNGに書き戻すと、赤は253,0,0でした。ffmpegは行きも帰りもBT.601の式を使ったので、このやり方の確認ではずれが見えません。

`-f rawvideo -pix_fmt rgb24`で生のRGBを渡したmp4も、Chromeでは255,24,0でした。Pythonで描いたフレームをffmpegに流し込む場合も同じことが起きます。

## Chromeの解釈は高さ720で変わる

`-vf "scale=1280:718:flags=neighbor"`のように大きさを指定してタグなしのmp4を作り、canvasの赤を読みました。

| 大きさ | 赤 |
|---|---|
| 960x540 | 254,0,0 |
| 1280x718 | 254,0,0 |
| 1920x718 | 254,0,0 |
| 406x720 | 255,24,0 |
| 640x720 | 255,24,0 |
| 540x960 | 255,24,0 |
| 1920x1080 | 255,24,0 |

試した大きさでは、幅によらず高さ718以下がBT.601、720以上がBT.709で戻された値です。Edgeも同じ値を返しました。

ただし960x540は、canvasでは254,0,0でも、ページに表示した動画をヘッドレスのまま撮影すると248,36,0でした。小さい動画にもタグが要ります。1920x1080のほうは、撮影した値もcanvasと同じです。

## 直し方1 変換とタグをまとめて指定する

冒頭のコマンドの`-vf`は、3つのフィルターをつないだものです。

- `scale=out_color_matrix=bt709:out_range=tv`で、BT.709の式を使って変換します。`tv`は明るさを16〜235に収める指定です
- `format=yuv420p`で、画素の形式を決めます
- `setparams=...`で、残りの2つのタグを付けます

[scaleの説明](https://ffmpeg.org/ffmpeg-filters.html#scale-1)では、`out_color_matrix`は出力の色空間の種類を決める指定です。`color_space`のタグも、この指定に合わせてbt709になりました。

2つの大きさのPNGを変換して測ります。

```powershell
$vf = "scale=out_color_matrix=bt709:out_range=tv,format=yuv420p,setparams=color_primaries=bt709:color_trc=bt709"
ffmpeg -v error -y -loop 1 -i in1080.png -t 1 -vf $vf -c:v libx264 -crf 12 fixed.mp4
ffmpeg -v error -y -loop 1 -i in540.png -t 1 -vf $vf -c:v libx264 -crf 12 fixed540.mp4
python tags.py fixed.mp4 fixed540.mp4
```

```text:出力
fixed.mp4      bt709 bt709 bt709
fixed540.mp4   bt709 bt709 bt709
```

```text:check.htmlの表示
fixed.mp4
  255,1,0 | 0,255,1 | 1,0,255 | 230,81,40 | 0,120,199 | 128,128,128
fixed540.mp4
  255,1,0 | 0,255,1 | 1,0,255 | 230,81,40 | 0,120,199 | 128,128,128
```

どの色も元との差は1以内で、撮影した画面の値もcanvasと一致しました。

## 直し方2 作り終えたmp4のタグを直す

元のPNGがなくても、`default.mp4`に「BT.601で変換した」と書き足せば正しく戻ります。映像は再エンコードされません。

```powershell
ffmpeg -v error -y -i default.mp4 -c copy -bsf:v "h264_metadata=matrix_coefficients=6:colour_primaries=1:transfer_characteristics=1" retag.mp4
python tags.py retag.mp4
```

```text:出力
retag.mp4      smpte170m bt709 bt709
```

```text:check.htmlの表示
retag.mp4
  254,0,0 | 0,255,0 | 0,0,255 | 230,80,39 | 0,120,200 | 128,128,128
```

`matrix_coefficients=6`がBT.601系の`smpte170m`、残り2つの`1`がbt709です。[h264_metadata](https://ffmpeg.org/ffmpeg-bitstream-filters.html#h264_005fmetadata)は、H.264の中に埋め込まれた情報だけを書き換えます。ffmpegで映像を復号してMD5を比べると、`default.mp4`と同じ値でした。

3つとも書きます。`matrix_coefficients=6`だけでも、残りの片方を足しても、Chromeでは255,24,0でした。

## 直らなかった方法と大きさで外れた方法

### タグだけをBT.709にする

`-x264-params`で3つのタグを付けます。

```powershell
ffmpeg -v error -y -loop 1 -i in1080.png -t 1 -c:v libx264 -crf 12 -pix_fmt yuv420p -x264-params "colormatrix=bt709:colorprim=bt709:transfer=bt709" tagonly.mp4
python tags.py tagonly.mp4
```

```text:出力
tagonly.mp4    bt709 bt709 bt709
```

```text:check.htmlの表示
tagonly.mp4
  255,24,0 | 0,216,0 | 0,15,255 | 244,92,35 | 0,113,205 | 128,128,128
```

画素はBT.601のまま、タグだけがBT.709です。ffprobeでは`fixed.mp4`と見分けられません。

`format=yuv420p`の後ろに`setparams=colorspace=bt709`を置いたmp4も、赤は255,24,0でした。[setparamsの説明](https://ffmpeg.org/ffmpeg-filters.html#setparams-1)にも、入力のフレームは変えずに属性だけを設定するとあります。

### 出力オプションを3つ並べる

`-colorspace`、`-color_primaries`、`-color_trc`を並べる書き方は、1920x1080では合い、960x540では外れました。

```powershell
ffmpeg -v error -y -loop 1 -i in1080.png -t 1 -c:v libx264 -crf 12 -pix_fmt yuv420p -colorspace bt709 -color_primaries bt709 -color_trc bt709 opt.mp4
ffmpeg -v error -y -loop 1 -i in540.png -t 1 -c:v libx264 -crf 12 -pix_fmt yuv420p -colorspace bt709 -color_primaries bt709 -color_trc bt709 opt540.mp4
python tags.py opt.mp4 opt540.mp4
```

```text:出力
opt.mp4        bt709 なし なし
opt540.mp4     bt709 なし なし
```

```text:check.htmlの表示
opt.mp4
  255,1,0 | 0,255,1 | 1,0,255 | 230,81,40 | 0,120,199 | 128,128,128
opt540.mp4
  233,0,2 | 20,255,9 | 3,0,245 | 216,68,43 | 11,127,195 | 128,128,128
```

`-colorspace bt709`は、タグを付けるだけでなく変換の式もBT.709に変えました。[ffmpegの変更履歴](https://github.com/FFmpeg/FFmpeg/blob/master/Changelog)の7.1に、コーデックとフィルターの間でYUVの色空間を取り決める機能が載っています。変換まで変わるのは、この機能によるものと考えられます。

`-color_primaries`と`-color_trc`は、エラーも警告も出ないまま書かれませんでした。足りない2つのタグを`setparams`で付けた`fixed540.mp4`は、960x540でも合っています。

## PNGのsRGBチャンクでタグが変わる

PNGには、sRGBの画像だと示す「sRGBチャンク」が入ったものがあります。`make_png.py`のPNGには入っていません。次のスクリプトでチャンクを足し、`default.mp4`と同じ指定で変換すると、タグが2つ付きました。

```python:add_srgb.py
from PIL import Image, PngImagePlugin

info = PngImagePlugin.PngInfo()
info.add(b"sRGB", b"\x00")
Image.open("in1080.png").save("srgb.png", pnginfo=info)
```

```powershell
python add_srgb.py
ffmpeg -v error -y -loop 1 -i srgb.png -t 1 -c:v libx264 -crf 12 -pix_fmt yuv420p s_default.mp4
```

```text:python tags.py s_default.mp4
s_default.mp4  なし bt709 iec61966-2-1
```

変換の式を示す`color_space`は「なし」で、Chromeの赤は255,24,0です。

## 試していない範囲

- Mac、Firefox、Safari、スマートフォンのブラウザー
- 動画編集ソフトへの読み込みと、YouTubeなどに投稿したあとの色
- ffmpeg 7.1より前の版(`-colorspace`の動きが違う可能性があります)
- libx264以外のエンコーダー、10ビットの動画、HDRの動画

手元の版で`-colorspace`が変換まで変えるかは、`opt.mp4`と`tagonly.mp4`を`check.html`に並べて開くと分かります。変換も変わる版なら、2つの赤が違う値になります。
