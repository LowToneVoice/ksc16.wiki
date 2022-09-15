# めっちゃ使える機能・web サイト

管理者が過去も含めて執筆・編集に当たって重宝したコンテンツを備忘録的に書いていきます。
参考にしてもらって結構ですが、割と個人的な備忘録としての色彩が強いので雑に書きます。

# GitHub 関連

## git のしくみ

- サル先生の Git 入門 <https://backlog.com/ja/git-tutorial/>

こいつは強い。
友人に勧められたときここから始めた。

- SAMURAI ENGINEER blog "【絶対理解できる】Gitとは？特徴やできることまとめ！" <https://www.sejuku.net/blog/5756>

これも安パイ。

## GitHub 入門

- Hatena blog "【超入門】初心者のためのGitとGitHubの使い方" itoken1013 <https://tech-blog.rakus.co.jp/entry/20200529/git>

git の仕組みが分かってればこれ1つでも十分な気はする。

- Zenn "GitHub Actions で論文 PDF を生成・配信する" Jun Kato <https://zenn.dev/junkato/articles/github-actions-to-generate-pdfs-for-pages>
- Qiita "GitHub Actions で TeX をコンパイル・PDF 化してタグ付きリリースする話" @denkiuo604 <https://qiita.com/denkiuo604/items/137a1b3fc1955cfb9c58>

ちょっと驚くくらいに高機能になってる。
どうやらGitHubで $\LaTeX$ コンパイルができるらしい。
ヤバい。

## VS Code 対応

- note "VSCodeをgitとGitHubと連携してみる for Mac" 游貴 <https://note.com/cd_ss_829/n/n4e7d80723381>

VS Code ってそこまでやるん！？となったきっかけのようなもの。

### 個別事象

VS Code で pLaTeX を実行すると空の out ディレクトリができて `.aux` なんかが cwd にばら撒かれる問題について。
- Yahoo! 知恵袋 "vscode を使って wsl上でlatexをコンパイルしたいのですが" <https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q10247040555>

# $\LaTeX$ のソースコード

## 図の作成

### 一般のお絵描き

- あーるえぬ "LaTeXで図を直接描けるTikZの使い方１ 基本的な描線" <https://math-note.xyz/latex/tikz/tikz-line/>

他にも色々見た気がするけど、必要に迫られてるならさっさとチュートリアルをやった方がいい。

### 回路図 (circuitikz)

英語だがマニュアルなだけあって載ってないことはない。
- CircuiTikz manual <https://texdoc.org/serve/circuitikzmanual.pdf/0>

日本語はここら辺かなと。
- 天地有情 "[LaTeX] circuitikz --- TikZで電気回路図を描く" <https://konoyonohana.blog.fc2.com/blog-entry-479.html>
- つれづれなる備忘録 "Texによる文書作成31 ～電気回路の作図" <https://atatat.hatenablog.com/entry/cloud_latex31_circuitikz>
- Qiita "LaTeXで回路図の作図をする" @moeki17 <https://qiita.com/moeki17/items/517876cb293116d73b81>
- Mad Chemiker "LaTeX で論理回路 (1)" <https://aprikose.sumomo.ne.jp/madchemiker/latex/circuit/circuit1/>

要は検索の上位ヒット。
日本語の情報が薄いのでマニュアルを適宜見ながら手を動かすのが最短経路な気がする。

### 分子構造

- TeX Alchemist Online "chemfigパッケージによる構造式描画" <https://doratex.hatenablog.jp/entry/20141212/1418393703>

自分の場合は割とこいつ一つでなんとかなった。
一応 TeX Wiki に簡単な記載があるので紹介。

- TeX Wiki "TeXと化学" https://texwiki.texjp.org/?TeX%20と化学

## 式入力

- MyScript math <https://webdemo.myscript.com/views/math/index.html>

手書きの式を $\LaTeX$ ソースコードにしてくれる。
一時は「めっちゃ便利じゃん」と思ってたけど、最近は結局使わない。

## パッケージ

お作法
- "使ってはいけない LaTeX のコマンド・パッケージ・作法" 丸田一郎 <https://ichiro-maruta.blogspot.com/2013/03/latex.html>

pdf統合
- Qiita "TeXだけでpdfファイルを結合する" @BOACK <https://qiita.com/BOACK/items/b4d2287e84c781e7f9e1>

綺麗な表の作り方
- 天地有情 [LaTeX] booktabs --- テーブルに横罫線を引く <https://konoyonohana.blog.fc2.com/blog-entry-339.html>

# $\TeX$ ファイルのコンパイル

## thebibliography

`\begin{thebibliography}{}` の**2個目の括弧**絶対に忘れるな！！！

## BibTeX

- 数学の景色 "【LaTeX】BibTeXにおけるbibファイルのかき方" <https://mathlandscape.com/latex-bib/>
- Yamamoto's Laboratory "LaTeX参考文献処理(BibTeX)" <http://www.yamamo10.jp/yamamoto/comp/latex/bibtex/bibtex.html>

# その他

## 複数ファイルの統合

複数の $\LaTeX$ 文書を統合するときに参考文献ってどうすりゃええの？となったときに。
- Qiita "Latexで複数の参考文献 (reference) セクションを作成する" @nabenabe0928 <https://qiita.com/nabenabe0928/items/6243ba6cf47c15dc2210>

`maketitle` ってどうすりゃええの？となったときに。
結論、`titling` パッケージが全て解決してくれる。
- StackExchange "To have two titles in the document at different pages with the same style" <https://tex.stackexchange.com/questions/161112/to-have-two-titles-in-the-document-at-different-pages-with-the-same-style>

## 