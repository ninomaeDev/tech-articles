---
title: Web AudioのlinearRampToValueAtTimeで、フェードアウトが一瞬で落ちる原因と直し方
tags:
  - JavaScript
  - WebAudioAPI
  - 音楽
  - ゲーム制作
  - フロントエンド
private: false
updated_at: '2026-12-31T19:08:47+09:00'
id: 31e21dc1a50d3695bfeb
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![木の板の上を2本の光る線が走る絵。オレンジの線は途中で真下に落ち、青緑の線はなだらかに下りていく](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/web-audio-linear-ramp-fade-out-jump/hero.png)

曲が鳴り始めて5秒のところで、1秒かけて音量を0にする。Web Audio APIで音量を持ってるのは`GainNode`の`gain`で、`gain.gain.value = 1`のあとに`linearRampToValueAtTime(0, ctx.currentTime + 1)`を呼ぶと、呼んだ瞬間に音量が1から0.167まで落ちた。

`linearRampToValueAtTime`が線を引き始めるのは、呼んだ時刻からじゃなくて、1つ前に音量を決めた時刻から。直すときは、残っている予約を消してから、今の音量を`setValueAtTime`で今の時刻に入れておく。`param`には`gain.gain`を渡す。

```js
function fadeOut(param, ctx, seconds) {
  const t = ctx.currentTime;
  const now = param.value;
  param.cancelScheduledValues(t);
  param.setValueAtTime(now, t);
  param.linearRampToValueAtTime(0, t + seconds);
}

fadeOut(gain.gain, ctx, 1);
```

![音量のグラフ。linearRampだけの線は5秒で1.0から0.167に落ち、setValueAtTimeを足した線は5秒から6秒までまっすぐ0に下がる](https://raw.githubusercontent.com/ninomaeDev/tech-articles/main/qiita-images/web-audio-linear-ramp-fade-out-jump/curve.png)

## 環境

- Windows 11
- Chrome 159(ヘッドレスで起動)

ライブラリは使わない。下のHTMLを保存してChromeで開くと、同じ出力が画面に出る。

## 再現手順

値が1のまま続く音(`ConstantSourceNode`)をゲインに通す。出てきた波形の値が、そのまま音量になる。`OfflineAudioContext`は音を鳴らさずに波形だけ計算するもので、`suspend(5)`で5秒の所に止めて、ボタンが押されたときと同じ処理を挟む。

下げるときの書き方には、短い名前を付けた。

| 名前 | `linearRampToValueAtTime`の前に呼ぶもの |
|---|---|
| `only` | なし |
| `set` | `setValueAtTime` |
| `cancel` | `cancelScheduledValues` |
| `cancelSet` | 上の2つの両方。冒頭の`fadeOut`と同じ |
| `hold` | `cancelAndHoldAtTime` |
| `target` | なし(線を引く命令の代わりに`setTargetAtTime`を使う) |

出力の数字は音量で、1行目は下げ始めた時刻からの秒数。右端に、下げる前の準備と、書き方の名前を出す。

```html:fade-test.html
<!doctype html>
<meta charset="utf-8">
<pre id="out"></pre>
<script>
const SR = 48000;

const only = (p, t) => p.linearRampToValueAtTime(0, t + 1);
const set = (p, t) => {
  p.setValueAtTime(p.value, t);
  p.linearRampToValueAtTime(0, t + 1);
};
const hold = (p, t) => {
  p.cancelAndHoldAtTime(t);
  p.linearRampToValueAtTime(0, t + 1);
};
const cancel = (p, t) => {
  p.cancelScheduledValues(t);
  p.linearRampToValueAtTime(0, t + 1);
};
const cancelSet = (p, t) => {
  const now = p.value;
  p.cancelScheduledValues(t);
  p.setValueAtTime(now, t);
  p.linearRampToValueAtTime(0, t + 1);
};
const target = (p, t) => p.setTargetAtTime(0, t, 0.2);

const nothing = () => {};
const value1 = (p) => { p.value = 1; };
const fadeIn = (sec) => (p) => {
  p.setValueAtTime(0, 0);
  p.linearRampToValueAtTime(1, sec);
};

// 1がずっと続く音をゲインに通すので、出てきた波形がそのまま音量になる
async function test(name, setup, press, at) {
  const ctx = new OfflineAudioContext(1, (at + 2) * SR, SR);
  const src = new ConstantSourceNode(ctx);
  const gain = new GainNode(ctx);
  src.connect(gain).connect(ctx.destination);
  src.start();
  setup(gain.gain);
  ctx.suspend(at).then(() => {
    press(gain.gain, ctx.currentTime);
    ctx.resume();
  });
  const wave = (await ctx.startRendering()).getChannelData(0);
  const cols = [-0.01, 0, 0.25, 0.5, 0.75, 0.99, 1.01, 1.5]
    .map((d) => wave[Math.round((at + d) * SR)].toFixed(3));
  out.textContent += `${cols.join("  ")}  ${name}\n`;
}

(async () => {
  out.textContent = "-0.01  0      +0.25  +0.5   +0.75  +0.99  +1.01  +1.5\n";
  out.textContent += "[5秒で押す]\n";
  await test("valueに触らない / only", nothing, only, 5);
  await test("value = 1 / only", value1, only, 5);
  await test("1秒のフェードイン済み / only", fadeIn(1), only, 5);
  await test("value = 1 / hold", value1, hold, 5);
  await test("value = 1 / set", value1, set, 5);
  await test("value = 1 / cancelSet", value1, cancelSet, 5);
  await test("1秒のフェードイン済み / cancelSet", fadeIn(1), cancelSet, 5);
  await test("value = 1 / target", value1, target, 5);
  out.textContent += "[2秒のフェードインの途中、1秒で押す]\n";
  await test("only", fadeIn(2), only, 1);
  await test("set", fadeIn(2), set, 1);
  await test("cancel", fadeIn(2), cancel, 1);
  await test("hold", fadeIn(2), hold, 1);
  await test("cancelSet", fadeIn(2), cancelSet, 1);
  await test("target", fadeIn(2), target, 1);
  out.textContent += "[2秒のフェードインの途中、0.5秒で押す]\n";
  await test("set", fadeIn(2), set, 0.5);
  await test("cancelSet", fadeIn(2), cancelSet, 0.5);
  out.textContent += "[押す時刻を変える、value = 1 / only]\n";
  for (const at of [1, 10, 30, 60]) await test(`${at}秒で押す`, value1, only, at);
  document.title = "done";
})();
</script>
```

```text:出力
-0.01  0      +0.25  +0.5   +0.75  +0.99  +1.01  +1.5
[5秒で押す]
1.000  1.000  0.750  0.500  0.250  0.010  0.000  0.000  valueに触らない / only
1.000  0.167  0.125  0.083  0.042  0.002  0.000  0.000  value = 1 / only
1.000  0.200  0.150  0.100  0.050  0.002  0.000  0.000  1秒のフェードイン済み / only
1.000  0.167  0.125  0.083  0.042  0.002  0.000  0.000  value = 1 / hold
1.000  1.000  0.750  0.500  0.250  0.010  0.000  0.000  value = 1 / set
1.000  1.000  0.750  0.500  0.250  0.010  0.000  0.000  value = 1 / cancelSet
1.000  1.000  0.750  0.500  0.250  0.010  0.000  0.000  1秒のフェードイン済み / cancelSet
1.000  1.000  0.287  0.082  0.024  0.007  0.006  0.001  value = 1 / target
[2秒のフェードインの途中、1秒で押す]
0.495  0.500  0.625  0.750  0.875  0.995  0.000  0.000  only
0.495  0.500  0.625  0.750  0.875  0.995  0.000  0.000  set
0.495  0.000  0.000  0.000  0.000  0.000  0.000  0.000  cancel
0.495  0.500  0.375  0.250  0.125  0.005  0.000  0.000  hold
0.495  0.500  0.375  0.250  0.125  0.005  0.000  0.000  cancelSet
0.495  0.000  0.250  0.500  0.750  0.990  1.000  1.000  target
[2秒のフェードインの途中、0.5秒で押す]
0.245  0.250  0.188  0.126  0.063  0.003  0.017  1.000  set
0.245  0.250  0.188  0.126  0.063  0.003  0.000  0.000  cancelSet
[押す時刻を変える、value = 1 / only]
1.000  0.500  0.375  0.250  0.125  0.005  0.000  0.000  1秒で押す
1.000  0.091  0.068  0.045  0.023  0.001  0.000  0.000  10秒で押す
1.000  0.032  0.024  0.016  0.008  0.000  0.000  0.000  30秒で押す
1.000  0.016  0.012  0.008  0.004  0.000  0.000  0.000  60秒で押す
```

`value = 1`を書いた`only`は、0.01秒前に1.000だった音量が、呼んだ時刻には0.167になってる。残りの0.167を1秒かけて下げる形。フェードインを1秒で終わらせた曲でも0.200まで落ちる。

## 原因は1つ前の予約

「何秒に音量をいくつにする」という予約を、仕様ではイベントと呼ぶ。クリックなどのイベントとは別のもの。[仕様](https://webaudio.github.io/web-audio-api/#dom-audioparam-linearramptovalueattime)では、時刻`t`の音量を下の式で決めている。

```text
v(t) = V0 + (V1 - V0) * (t - T0) / (T1 - T0)
```

`T0`と`V0`は1つ前の予約の時刻と値。`T1`と`V1`は、引数で渡した終わりの時刻と値を表す。呼んだ時刻は式に出てこない。

`gain.value = 1`も、その時刻に`setValueAtTime`を呼ぶのと同じ扱いになる。鳴らし始めに1にして、5秒の所で「6秒までに0」と頼むと、線は0秒から引かれる。呼んだ時点で6分の5まで進んでいるので、1 - 5/6で0.167になる。

```text
1 + (0 - 1) * (5 - 0) / (6 - 0) = 0.167
```

前の予約が遠いほど、落ち方も大きい。出力の下の4行がそれで、60秒鳴らしてから呼ぶと、その瞬間に0.016まで落ちる。1秒のフェードアウトを頼んだはずなんやけど。

`value`に一度も触っていないゲインだと、`only`でも1秒かけて下がる。前の予約が無いときは、呼んだ時刻に今の値を入れたものとして扱うと仕様に書いてある。そこへ`gain.gain.value = 1`の1行を足すと、同じ音量のままなのに0.167まで落ちる。

## 直し方

冒頭の`fadeOut`は、下の順に動く。

1. `param.value`で今の音量を読む
2. `cancelScheduledValues(t)`で、今より後の予約を消す
3. `setValueAtTime(now, t)`で今の時刻に予約を入れ、そこから線を引く

出力の`cancelSet`がこの書き方で、音量を変えていない所で呼んでも、フェードインの途中で呼んでも、呼んだ時点の音量からまっすぐ0に下がった。

音を鳴らして確かめるなら、下のHTMLを開いて「再生」を押し、数秒待って「そのまま下げる」を押す。もう一度「再生」を押すと最初に戻るので、次は「直したほうで下げる」を押す。

```html:button.html
<!doctype html>
<meta charset="utf-8">
<button id="start">再生</button>
<button id="bad">そのまま下げる</button>
<button id="good">直したほうで下げる</button>
<pre id="log"></pre>
<script>
let ctx, gain;

function fadeOut(param, ctx, seconds) {
  const t = ctx.currentTime;
  const now = param.value;
  param.cancelScheduledValues(t);
  param.setValueAtTime(now, t);
  param.linearRampToValueAtTime(0, t + seconds);
}

start.onclick = () => {
  if (ctx) ctx.close();
  ctx = new AudioContext();
  gain = new GainNode(ctx);
  gain.gain.value = 0.2;
  const osc = new OscillatorNode(ctx, { frequency: 440 });
  osc.connect(gain).connect(ctx.destination);
  osc.start();
};
const show = (name) => setTimeout(() => {
  log.textContent += `${name} 0.05秒後の音量 ${gain.gain.value.toFixed(3)}\n`;
}, 50);
bad.onclick = () => {
  gain.gain.linearRampToValueAtTime(0, ctx.currentTime + 1);
  show("そのまま");
};
good.onclick = () => {
  fadeOut(gain.gain, ctx, 1);
  show("直したほう");
};
</script>
```

再生から3秒待って押す操作を、スクリプトで3回ずつくり返した。

```text:出力
そのまま 0.05秒後の音量 0.049
そのまま 0.05秒後の音量 0.047
そのまま 0.05秒後の音量 0.047
直したほう 0.05秒後の音量 0.190
直したほう 0.05秒後の音量 0.190
直したほう 0.05秒後の音量 0.190
```

元の音量は0.2。直したほうの0.190は、1秒かけて0にするときの計算と合う。

曲の終わりに合わせて先に予約しておくときも、同じ理由で始まりの時刻が要る。10秒の曲の最後の1秒で下げるなら、9秒にも予約を入れる。

```js
gain.gain.setValueAtTime(1, 9);
gain.gain.linearRampToValueAtTime(0, 10);
```

`setValueAtTime`の行が無いと、線は曲の頭から引かれて、5秒の時点で音量が0.500まで下がっていた。

## フェードイン中に呼ぶと崩れる書き方

`setValueAtTime`だけを足した`set`は、音量が落ち着いた所では直る。2秒のフェードインの途中、1秒の所で呼ぶと、下がるはずの音量がほぼ1まで上がってから0に落ちた。2秒で1にする予約が残っていて、そっちに向かって線が引かれる。

終わりの時刻がどちらも2秒で重なるとこの形で、0.5秒の所で呼ぶと崩れ方が変わる。1秒かけて0まで下がったあと、残っていた予約に向かって1.000まで上がった。

`cancelScheduledValues`だけを足した`cancel`は、0.500まで上がっていた音量が、呼んだ瞬間に0になった。フェードインの予約ごと消えて、その前の値の0に戻るから。仕様にも、元の値にすぐ戻るので音量が飛ぶことがあると書いてある。

## cancelAndHoldAtTimeでも0.167

`cancelAndHoldAtTime`は、予約を消して、その時刻の値で止める命令。1行で済みそうなんだけど、`value = 1`のあと5秒で呼んだ`hold`は0.167で、何も足さない`only`と同じだった。

[仕様の手順](https://webaudio.github.io/web-audio-api/#dom-audioparam-cancelandholdattime)だと、途中のフェード(linearかexponentialのRamp)があれば、それを今の時刻で終わるように書きかえる。`value = 1`のあとや、フェードインが終わったあとに呼んだときは、書きかえるフェードが無いので、今の時刻には何も足されない。次に引く線は、また古い予約の時刻から始まる。

フェードインの途中で呼んだときは、`cancelSet`と同じ結果になる。[MDNの対応表](https://developer.mozilla.org/ja/docs/Web/API/AudioParam/cancelAndHoldAtTime)では、Firefoxはこの命令に未対応。

## setTargetAtTimeとexponentialRamp

`setTargetAtTime(0, ctx.currentTime, 0.2)`は、始まりの時刻を引数で渡すので、`value = 1`のあと5秒で呼んでも1.000から下がった。3つ目の引数は下がるのにかかる時間の目安で、大きいほどゆっくり下がる。0.2を渡すと、0.2秒後に約37%になる。1秒後に0.007残っていて、きっかり0にはならない。

フェードインの途中だと、これも`cancelScheduledValues`と`setValueAtTime`を先に呼ばないと崩れる。2秒のフェードインの1秒で呼んだら、音量が0に落ちてから1まで上がった。

`exponentialRampToValueAtTime`は0を渡せない。

```text
RangeError: Failed to execute 'exponentialRampToValueAtTime' on 'AudioParam': The float target value provided (0) should not be in the range (-1.4013e-45, 1.4013e-45).
```

## 試していない範囲

- Safariとスマートフォンのブラウザ
- Firefox([MDNの対応表](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam/linearRampToValueAtTime#browser_compatibility)には、Firefoxの`linearRampToValueAtTime`は一気に終わりの値へ飛ぶことがあると書いてある)
- Firefox 68以前([MDNの互換性データ](https://github.com/mdn/browser-compat-data/blob/main/api/AudioParam.json)によると、予約で変わった値が`value`に出ない。冒頭の`fadeOut`は`value`を読むので、フェードインのあとなどで音量がずれると考えられる)
- Tone.jsやHowler.jsなどのライブラリを通したフェード
- 音量以外の`AudioParam`(周波数や再生速度)
