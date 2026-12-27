# AI が three.js で作った 50 秒の映像 (春の SL・空中都市・滝の達人・深海)

同じ短い文を、7 つの AI に 1 回ずつ渡して、three.js の映像を HTML ファイル 1 枚で作らせた結果です。28 作品あります。動画を作る AI ではなく、AI が書いたコードをブラウザで開いた画面です。

ブラウザで見る: https://satsuki-c6s.github.io/ai-3d-films/

動画 (全 28 作品を 1 本で): https://youtu.be/UEv1tSTYU3o

動画 (春の SL): https://youtu.be/PfBgucIiw5U

動画 (空中都市): https://youtu.be/eN4oFX3t72I

動画 (滝の達人): https://youtu.be/jcpqxAU1_S4

動画 (深海): https://youtu.be/G5VHKREqwHc

作った日: 2026 年 12 月 27 日

## 作品

| お題 | Claude Opus 5.6 | Claude Fable 5.2 | GPT-6.3 Astra | GPT-6.2 Sol | Gemini Helium | Gemini 4 Hydrogen | Claude Sonnet 5.6 | 渡した文 |
|---|---|---|---|---|---|---|---|---|
| 春の SL | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-opus56.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-fable52.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-astra63.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-sol62.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-helium.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-hydrogen4.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-sonnet56.html) | [prompt-sl.txt](prompt-sl.txt) |
| 空中都市 | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-opus56.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-fable52.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-astra63.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-sol62.html) | 置いていません | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-hydrogen4.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sky-sonnet56.html) | [prompt-sky.txt](prompt-sky.txt) |
| 滝の達人 | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-opus56.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-fable52.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-astra63.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-sol62.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-helium.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-hydrogen4.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/taki-sonnet56.html) | [prompt-taki.txt](prompt-taki.txt) |
| 深海 | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-opus56.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-fable52.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-astra63.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-sol62.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-helium.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-hydrogen4.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/umi-sonnet56.html) | [prompt-umi.txt](prompt-umi.txt) |

- 開くと自動で始まり、50 秒でくり返します。音はありません
- 春の SL の Gemini 4 Hydrogen: 黒い四角が、何秒も出たままになる所があります
- 空中都市 の Gemini Helium: 黒い四角が激しく点滅するので、開くページは置いていません
- 深海 の Claude Fable 5.2: 27 秒ごろに、ライトが速く点滅します。光の点滅が苦手な方は開かないでください
- 深海 の Claude Sonnet 5.6: 3 秒ごろに、ライトが速く点滅します。光の点滅が苦手な方は開かないでください
- HTML は、AI が最後に返した `index.html` のままです。書き換えていません (ファイルの名前だけ変えました)
- 滝の達人の Gemini Helium: 返事の始めの囲みの記号が抜けていたので、HTML の始まりから終わりまでを取り出しました
- 滝の達人の Gemini 4 Hydrogen: 完成した HTML の後に、同じ物をもう一度書き始め、返事の長さの上限で切れていました。1 つ目の完成した HTML を置いています
- three.js (0.170.0) は、各ページが jsDelivr から読み込みます。ネットにつながっている必要があります

## 書いた時間・コードの長さ・直した回数

| お題 | AI | 書いた時間 | 行 | 直した回数 |
|---|---|---|---|---|
| 春の SL | Claude Opus 5.6 | 18 分 24 秒 | 1,529 | 0 |
| 春の SL | Claude Fable 5.2 | 43 分 38 秒 | 491 | 0 |
| 春の SL | GPT-6.3 Astra | 15 分 00 秒 | 2,490 | 0 |
| 春の SL | GPT-6.2 Sol | 8 分 15 秒 | 1,522 | 0 |
| 春の SL | Gemini Helium | 5 分 18 秒 | 3,100 | 0 |
| 春の SL | Gemini 4 Hydrogen | 5 分 47 秒 | 2,711 | 0 |
| 春の SL | Claude Sonnet 5.6 | 24 分 39 秒 | 2,482 | 1 |
| 空中都市 | Claude Opus 5.6 | 24 分 27 秒 | 1,563 | 1 |
| 空中都市 | Claude Fable 5.2 | 40 分 19 秒 | 465 | 0 |
| 空中都市 | GPT-6.3 Astra | 14 分 39 秒 | 2,711 | 0 |
| 空中都市 | GPT-6.2 Sol | 7 分 26 秒 | 1,422 | 0 |
| 空中都市 | Gemini Helium | 4 分 31 秒 | 2,928 | 0 |
| 空中都市 | Gemini 4 Hydrogen | 3 分 01 秒 | 2,311 | 0 |
| 空中都市 | Claude Sonnet 5.6 | 11 分 12 秒 | 2,180 | 0 |
| 滝の達人 | Claude Opus 5.6 | 16 分 23 秒 | 1,344 | 0 |
| 滝の達人 | Claude Fable 5.2 | 41 分 49 秒 | 461 | 0 |
| 滝の達人 | GPT-6.3 Astra | 11 分 16 秒 | 2,031 | 0 |
| 滝の達人 | GPT-6.2 Sol | 7 分 14 秒 | 1,419 | 0 |
| 滝の達人 | Gemini Helium | 5 分 46 秒 | 2,596 | 0 |
| 滝の達人 | Gemini 4 Hydrogen | 4 分 56 秒 | 2,355 | 0 |
| 滝の達人 | Claude Sonnet 5.6 | 16 分 23 秒 | 2,032 | 0 |
| 深海 | Claude Opus 5.6 | 15 分 30 秒 | 1,665 | 0 |
| 深海 | Claude Fable 5.2 | 38 分 29 秒 | 693 | 0 |
| 深海 | GPT-6.3 Astra | 11 分 14 秒 | 2,047 | 0 |
| 深海 | GPT-6.2 Sol | 6 分 28 秒 | 1,145 | 0 |
| 深海 | Gemini Helium | 5 分 29 秒 | 2,512 | 0 |
| 深海 | Gemini 4 Hydrogen | 4 分 30 秒 | 2,189 | 0 |
| 深海 | Claude Sonnet 5.6 | 13 分 30 秒 | 1,926 | 0 |

## 作らせ方

- 1 つのお題につき、1 つの AI に 1 回だけ頼みました。良い物を選ぶための作り直しはしていません
- 道具は渡していません。自分の出力を画面で見ずに書いています。考える量は、どれも high です
- 返ってきたページを機械で点検し、動かない時だけ、点検の結果の字を返して直させました (2 回まで)
- GPT の 2 つには、この PC でいつも付けている作業の心得 (約 2KB) も一緒に渡っています
- Gemini の 2 つは、使った分を払う窓口 (OpenRouter) から、同じ文を 1 回ずつ頼みました

## 知っておいてほしい事

- 1 回ずつの結果です。もう一度作らせれば別の物が出ます。順位や、AI の力の差は言えません
- 作品の中には、カメラが地面や岩の中に入る所があります。直さずに、そのまま置いています
- 録画は RTX 5090 の PC で行いました。スマホやノート PC での動きは確かめていません
- ここまでは AI だけで作った物です。人が指示を足せば、さらに良くなる可能性があります
- 渡した文と点検は、Claude を使って用意しました。比べる AI の 3 つと同じ会社の AI です

## ライセンス

このリポジトリのファイルは MIT ライセンスです (`LICENSE`)。three.js は MIT ライセンスで、jsDelivr から読み込みます。
https://github.com/mrdoob/three.js
