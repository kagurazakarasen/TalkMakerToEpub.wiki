# 簡単な使い方

まずこれらをインストールしておきます。

* Python 3.5以上
* beautifulsoup4
* Sigil (0.9以上）

[https://github.com/kagurazakarasen/TalkMakerToEpub/archive/master.zip](https://github.com/kagurazakarasen/TalkMakerToEpub/archive/master.zip)をダウンロードし、解凍します。

※ここでは、c:\workに解凍してみました。

中を見てみると

![ファイルの中身](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap1.png)

このようになっています。

試しに単体用のTalkGet.pyを実行してみます。

実行方法は、単純にコマンドプロンプトで

>python TalkGet.py [url] [file]

です。[url]を省略するとデフォルトで『もしも敬虔な女子高生が〈神は死んだ〉のニーチェ作『ツァラトゥストラ』を読んだなら』の『表紙＆おしらせ』ページ（ https://talkmaker.com/works/episode/9880b1ccec9b22606e7b31e29027fafa.html ）を取得します。

コマンドプロンプト（Windowsならば cmd.exe等）を実行し、

>cd C:\work\TalkMakerToEpub-master\TalkMaker

で解凍先のTalkMakerフォルダへ移動。

つづけて、

>python TalkGet.py

とだけ打ってみます。すると、

![実行結果](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap2.png)

だらだらっと実行され、なにか動いたようです。

フォルダを見てみると

![フォルダ内容](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap3.png)

なにか増えていますね。

Imageフォルダには

![Imageフォルダ](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap4.png)

使用されている画像データが、

Textフォルダには

![Textフォルダ](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap5.png)

取り込んだテキストがxhtml形式に変換されて保存されています。

### Sigilさん登場！

ここで、Sigilさんを起動しましょう。

![Sigilさま](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap6.png)

Sigilはこの画面でEpubファイルを編集できるえらい子です。

![ファイル追加](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap7.png)

この＋ボタンでファイル追加を選び、

![ファイル追加2](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap8.png)

先ほどのTextフォルダの text01.xhtml を読み込んでみます。

すると……

![Sigil2](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap9.png)

でました！ 変換されたトークエピソードが表示されます。

スクロールしてみましょう

![Sigil3](https://github.com/kagurazakarasen/TalkMakerToEpub/blob/master/Doc/cap10.png)

ぶじ、吹き出し部分も処理されています。

