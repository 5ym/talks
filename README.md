# talks

LT や発表のスライド。1 回の発表につき 1 つのフォルダに置く。

スライドは [Quarkdown](https://github.com/iamgio/quarkdown) の `.doctype {slides}` で書く。
main に push すると [seisho](https://github.com/5ym/seisho) が、発表用の HTML (`pdf/<フォルダ>/<名前>.slides/index.html`) と配る用の A4 の PDF (`pdf/<フォルダ>/<名前>.pdf`) を作る。
公開先は https://5ym.github.io/talks/ (一覧のページ)。
カンペは各スライドの `.speakernote` に書く。発表中は S キーで発表者の画面に出るほか、`pdf/<フォルダ>/<名前>.notes.pdf` (Pages には出ない) で見られる。
デザインは直下の `_seisho-slides.css` (denpa の見た目の決まりに合わせた、塗らない平らなデザイン) で、全部のスライドに効く。

| フォルダ | 内容 |
|---|---|
| [2026-12-zunda-lt](2026-12-zunda-lt/) | ZUNDA の LT「乗用車を貨物にして税金を 4 分の 1 にした話」 |

手元で見るときは `quarkdown c 2026-12-zunda-lt/slides.qd -p` (ブラウザで開く)。
