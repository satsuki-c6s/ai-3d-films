# AI が three.js で作った 50 秒の映像 (春の SL)

同じ短い文を 4 つの AI に 1 回ずつ渡して、three.js の映像を HTML ファイル 1 枚で作らせた結果です。4 作品あります。動画を作る AI ではなく、AI が書いたコードをブラウザで開いた画面です。

ブラウザで見る: https://satsuki-c6s.github.io/ai-3d-films/


作った日: 2026 年 12 月 27 日

## 作品

| お題 | Claude Opus 5.6 | Claude Fable 5.2 | GPT-6.3 Astra | GPT-6.2 Sol | 渡した文 |
|---|---|---|---|---|---|
| 春の SL | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-opus56.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-fable52.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-astra63.html) | [見る](https://satsuki-c6s.github.io/ai-3d-films/sl-sol62.html) | [prompt-sl.txt](prompt-sl.txt) |

- 開くと自動で始まり、50 秒でくり返します。音はありません
- HTML は、AI が最後に返した `index.html` のままです。書き換えていません (ファイルの名前だけ変えました)
- three.js (0.170.0) は、各ページが jsDelivr から読み込みます。ネットにつながっている必要があります

## 書いた時間・コードの長さ・直した回数

| お題 | AI | 書いた時間 | 行 | 直した回数 |
|---|---|---|---|---|
| 春の SL | Claude Opus 5.6 | 18 分 24 秒 | 1,529 | 0 |
| 春の SL | Claude Fable 5.2 | 43 分 38 秒 | 491 | 0 |
| 春の SL | GPT-6.3 Astra | 15 分 00 秒 | 2,490 | 0 |
| 春の SL | GPT-6.2 Sol | 8 分 15 秒 | 1,522 | 0 |

## 作らせ方

- 1 つのお題につき、1 つの AI に 1 回だけ頼みました。良い物を選ぶための作り直しはしていません
- 道具は渡していません。自分の出力を画面で見ずに書いています。考える量は、どれも high です
- 返ってきたページを機械で点検し、動かない時だけ、点検の結果の字を返して直させました (2 回まで)
- GPT の 2 つには、この PC でいつも付けている作業の心得 (約 2KB) も一緒に渡っています
- Gemini は、契約で使える量が足りず、入れていません

## 知っておいてほしい事

- 1 回ずつの結果です。もう一度作らせれば別の物が出ます。順位や、AI の力の差は言えません
- 作品の中には、カメラが地面や岩の中に入る所があります。直さずに、そのまま置いています
- 録画は RTX 5090 の PC で行いました。スマホやノート PC での動きは確かめていません
- ここまでは AI だけで作った物です。人が指示を足せば、さらに良くなる可能性があります
- 渡した文と点検は、Claude を使って用意しました。比べる AI の 2 つと同じ会社の AI です

## ライセンス

このリポジトリのファイルは MIT ライセンスです (`LICENSE`)。three.js は MIT ライセンスで、jsDelivr から読み込みます。
https://github.com/mrdoob/three.js
