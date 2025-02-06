Build@MercariのTrainingに参加する前に理解しておいてほしい内容をリストアップしています。  
リストのコンテンツを参考に自分でも調べたりしながらできる限り理解しておきましょう。 

このドキュメントの読み終えるのにかかる想定時間は約3時間です。

> [!TIP] 
> 実際の開発では、基本的に公式のドキュメントを参照しますが、ここではわかりやすさを重視して個人のブログ記事など公式以外のサイトも多く紹介しています。
> それらは公式ドキュメントよりも理解しやすく役に立つものも多いですが、一方で情報が間違っていることもあるので注意が必要です。  
> 読みやすいサイトで概要を理解したあと、最終的には公式ドキュメントで確認するのがおすすめです。  
> ※公式ドキュメントとは、その技術を開発している団体が公表しているドキュメントのこと。例. https://docs.python.org/3/ 



## このドキュメントのゴール

このドキュメントは以下の5つの項目ができるようになることをゴールとしています。

1. **Linuxコマンドの基本操作**  
   TerminalまたはWSL（Windows Subsystem for Linux）を使って基本的なLinuxコマンドを実行できる

2. **Go言語の環境構築**  
   自分のパソコンにGoプログラミング言語をインストールし、実行できる  
     
3. **テキストエディタの使用**  
   何かしらのプログラミング用テキストエディタ（例: VSCode）が使える

4. **基本的なプログラミング構文の理解**  
   If文やfor文を使って簡単なプログラムが書ける

5. **GitHubのアカウント作成**  
   自分のGitHubアカウントを所持している

こちらの項目すべてに自信がある方は、このドキュメントを閉じていただいて問題ありません。  
もしわからない言葉や苦手な項目がある場合は、このドキュメントを最後までお読みください。

> [!NOTE]
> 理解できなかった点はフォローアップセッションで質問できますので、心配はいりません。  
> また、すでに知っている内容についてはスキップしても問題ありません。



## プログラミング未経験の方へ

### ブラウザでプログラミングしてみよう！

プログラミングを始めるには、通常自分のコンピュータに開発環境をセットアップする必要があります。しかし、最近では様々なウェブサイトが、プログラミングをウェブブラウザ上で体験できる環境を提供しているため、ちょっと試してみる場合にはそれだけで十分です。

ソフトウェアエンジニアの慣例として、新しいプログラミング言語に初めて触れる際には、"Hello, World\!" という文字列を画面に表示するプログラムを書くことから始めます。このシンプルなプログラムは、基本的な文法に慣れるための最初のステップとしてよく用いられます。

以下のサイトを使用して、"Hello, World\!"を出力するプログラムを書いて実行してみましょう

* Go: [A Tour of Go](https://go-tour-jp.appspot.com/welcome/1)

* Python: [Python Playground \- Online Python IDE](https://programiz.pro/ide/python)

> [!NOTE]
> A Tour of GoではGo言語を利用してプログラミングの基礎を学べるとても良いコンテンツです  
> 余裕のある方はできるところまでどんどん進んでみましょう！

### 基本的なプログラミング用語を知ろう！

プログラミングを始めようとすると、わからない言葉がたくさん出てきます。

やみくもに単語を暗記する必要はありません。ドキュメントを読んでいてわからない単語が出てきたらその都度調べて理解するようにしましょう。

最低限どのような用語を知っておくべきか気になる人は、以下のページなどを参考にしてください。

[【プログラミング用語一覧】初心者が覚えるべき用語をわかりやすく解説](https://runteq.jp/blog/programming-school/language/22523/)

## Macのプログラミングの環境を作る 

> [!NOTE]
> Windowsの方は[ここ](#windowsのプログラミングの環境を作る)に飛んでください

### 1. Linuxコマンドを使ってみよう

Linuxコマンドとは、みなさんがやっているPCの操作などををCUI(文字のみのインタフェース)で操作する命令のことです。

例えば、ls コマンドを実行すると、フォルダ内のファイルを表示したり、cdコマンドでディレクトリを移動したりします。Linuxコマンドはシンプルで効率的な操作が可能で、プログラミングやシステム管理の基本となる重要なスキルです。

### 

`アプリケーション` > `ユーティリティ` > `ターミナル`  
から**ターミナル**というアプリを起動することができます。ターミナルを起動して、様々な**コマンド**を打ってみましょう。

以下のサンプルでは以下のコマンドを実行しています

* pwd  
* ls  
* cd  
* open  
* python3

```sh
# 今いる場所を表示する
$ pwd 
/tmp/build-tutorial # ここには皆さんそれぞれのパスが表示されます

# 今いる場所にあるファイルやフォルダを表示する
$ ls
directory1 file1

# 他のディレクトリ(フォルダ)に移動する
$ cd directory1/

# 今いる場所を再度核にする
$ pwd
/tmp/build-tutorial/directory1

# 今いる場所をFinderで表示する
$ open .

# Pythonを起動する
$ python3
Python 3.13.1 (main, Dec  3 2024, 17:59:52) [Clang 16.0.0 (clang-1600.0.26.4)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello, world!")
Hello, world!
※Ctrl + D でPythonコンソールを終了できます
```

### 2. Go をインストールする

GoはMercariの開発でよく使われているプログラミング言語です。  
Training programではGoを使うので、みなさんのパソコンで使えるようにしましょう。

こちらからgoをダウンロードしてください。  
[https://go.dev/doc/install](https://go.dev/doc/install)

```sh
# terminalで以下のコマンドが実行できることを確認する
$ go version
go version go1.23.4 darwin/arm64
```

※普段からbrewを使っている方は `$ brew install go` でもインストールできます

### 3. エディタをダウンロードする

プログラムはエディタとよばれるアプリを使って書きます。  
Build@Mercari TrainingではVSCodeというエディタを紹介します。

![Image](https://github.com/user-attachments/assets/d5ae4d8a-39b3-445e-bd32-301a312e023b)
↑VSCodeやその他エディタを使うとこんな感じに自動で色がつくのでプログラムが書きやすいです。

[https://code.visualstudio.com/](https://code.visualstudio.com/)  
こちらのサイトより、Downloadしてください。

ご自身で既に利用しているエディタがある場合は、VSCodeはDownloadしなくて大丈夫です。

## Windowsのプログラミングの環境を作る

Macの方はここは飛ばして[次の章](#4.アルゴリズムとデータ構造)に行きましょう

### 1\. Linuxコマンドを使ってみよう

Linuxコマンドとは、みなさんがやっているPCの操作などををCUI(文字のみのインタフェース)で操作する命令のことです。

例えば、ls コマンドを実行すると、フォルダ内のファイルを表示したり、cdコマンドでディレクトリを移動したりします。Linuxコマンドはシンプルで効率的な操作が可能で、プログラミングやシステム管理の基本となる重要なスキルです。

**WSLのインストール**

Windowsの方はWSLというアプリケーションを使って環境を用意します。  
TrainingメンターはWSL以外の環境での質問を受け付けるのは難しいため、PowerShellやcmd.exeを普段利用している方もWSLのインストールをお願いします。

WSLをインストールしていきます。

1. PowerShellを**管理者で実行**する  
2. 以下のコマンドを実行する

```sh
wsl --install
```

3. インストールが終わったら、**コンピュータを再起動**する  
4. Ubuntuというアプリが開くので、ユーザ名とパスワードを設定する。  
   ここで入力したパスワードは今後なにかをinstallする際などに何度も利用します。

```sh
Ubuntu は既にインストールされています。
Ubuntu を起動しています...
Installing, this may take a few minutes...
Please create a default UNIX user account. The username does not need to match your Windows username.
For more information visit: https://aka.ms/wslusers
Enter new UNIX username: <your name>   <---ここを入力する
New password:<your password>           <---ここを入力する (打っても表示されません)
```


インストールが終わったらWSL(ubuntuというアプリ)を開いて様々なコマンドを実行して見ましょう。  
サンプルでは以下のコマンドを実行しています

* pwd  
* ls  
* cd  
* explorer.exe .  
* python3

```sh
# 今いる場所を表示する
your-username@XXX:~$ pwd
/home/your-username 

# 今いる場所にあるファイルやフォルダを表示する
your-username@XXX:~$ ls
go  mercari-build-training

# 移動する
your-username@XXX:~$ cd mercari-build-training/

# 今いる場所のパスを表示する 
your-username@XXX:~/mercari-build-training$ pwd
/home/your-username/mercari-build-training

# 今いる場所にあるファイルやフォルダを表示する
your-username@XXX:~/mercari-build-training$ ls
CONTRIBUTING.md  README.md  data  db  document  extra  go  python  typescript

# 今いる場所をエクスプローラーで開く
your-username@XXX: explorer.exe .

# Pythonを起動する
your-username@XXX:~/mercari-build-training$ python3
Python 3.12.3 (main, Nov  6 2024, 18:32:19) [GCC 13.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello, world!")
Hello, world!
※Use exit() or Ctrl-D (i.e. EOF) to exit
```

### 2. Go をインストールする

GoはMercariの開発でよく使われているプログラミング言語です。  
Training programではGoを使うので、みなさんのパソコンで使えるようにしましょう。

```sh
# go コマンドを打ってみると、インストールするように言われる
your-username@XXX:~$ go
Command 'go' not found, but can be installed with:
sudo snap install go         # version 1.23.4, or
sudo apt  install golang-go  # version 2:1.21~2
See 'snap info go' for additional versions.

# installするコマンドを実行する
your-username@XXX:~$ sudo snap install go
[sudo] password for <your name>: (ここにパスワードを打つ)
# installがはじまります

# go version というコマンドを打つことで、goがinstallされていること、goのversionを確認する
your-username@XXX:~$ go version
go version go1.23.4 linux/amd64
# ↑versionが表示されます。1.22以上でしたらOKです
```

### 3. エディタをダウンロードする

プログラムはエディタとよばれるアプリを使って書きます。  
Build@Mercari TrainingではVSCodeというエディタを紹介します。

![Image](https://github.com/user-attachments/assets/d5ae4d8a-39b3-445e-bd32-301a312e023b)
↑VSCodeやその他エディタを使うとこんな感じに自動で色がつくのでプログラムが書きやすいです。

[https://code.visualstudio.com/](https://code.visualstudio.com/)  
こちらのサイトより、Downloadしてください。

ご自身で既に利用しているエディタがある場合は、VSCodeはDownloadしなくて大丈夫です。

Windowsでインストールする方は、全部にチェックを入れると便利です。  
![Image](https://github.com/user-attachments/assets/c89adf00-d5d4-4b24-918a-764ccdf25b8f)

インストールが終わったら、WSL(※Ubuntuというアプリが開くのこと)経由でVS Codeを立ち上げてみましょう。これができると作業フォルダを簡単にテキストエディタで開くことができます。

```shell
# 今いる場所をVS code上で開く ※ . は今いるパスのことです
your-username@XXX:~$ code . 
# install vs code for wsl ....
# VS Codeが立ち上がります
```
## Mac・Windows共通
### 4. 基本的なプログラミング知識・アルゴリズムとデータ構造

プログラミングの基本的な概念として、アルゴリズムとデータ構造というものがあります。  
以下のサイトを参考にして、それらがどういうものなのか理解しましょう。

* [一週間で身につくアルゴリズムとデータ構造](https://sevendays-study.com/algorithm/)   
  * ひとまず入門編３日目までの内容が理解できてればOKですが、興味のある人は、もっと続けて勉強してみましょう！

アルゴリズムとデータ構造がどういうものか理解できたら、LeetCodeというサイトに登録して、以下の問題を解いてみましょう。

* [https://leetcode.com/problems/two-sum/](https://leetcode.com/problems/two-sum/)  
* [https://leetcode.com/problems/length-of-last-word/description/](https://leetcode.com/problems/length-of-last-word/description/)  
* [https://leetcode.com/problems/reshape-the-matrix/description/](https://leetcode.com/problems/reshape-the-matrix/description/)


どのようなプログラムを書くときにもアルゴリズムとデータ構造の知識が基礎になります。

Build@Mercariの選考でもそうだったように、新卒・中途にかかわらず採用試験の際には、最低限のプログラミング能力があるか確認するために、最初のスキルテストとしてこういった課題を課している企業が数多くあります。

**さらに興味がある方は...**  
上記で挙げているのは、LeetCodeのEasyのレベルの中でも簡単な問題です。  
Easyレベルの正答率の低いものや、Midレベルにもぜひ挑戦してみてください。  
また、AtCoderというサイトでは誰でも参加できるアルゴリズムのコンテストが開催されています。興味のある方は以下の問題にトライしたり、余裕があればコンテストにも参加してみてください。

* a x b の偶奇判定: [https://atcoder.jp/contests/abc086/tasks/abc086\_a](https://atcoder.jp/contests/abc086/tasks/abc086_a)   
* stringとfor文: [https://atcoder.jp/contests/abc081/tasks/abc081\_a](https://atcoder.jp/contests/abc081/tasks/abc081_a)   
* 多重for文: [https://atcoder.jp/contests/abc087/tasks/abc087\_b](https://atcoder.jp/contests/abc087/tasks/abc087_b) 

### 5. Web Service と API

メルカリを始めとして、みなさんが普段使っているアプリやwebサイトはインターネットを介してコンテンツをやり取りすることで成り立っています。それらを実装するうえで基本的な知識となるのがWeb ServiceとAPIと呼ばれるものです。

Build@MercariのTrainingでは、実際にAPIを実装してWeb Serviceの開発を経験してもらいますが、Trainingの前にそれらがどういうものなのか以下のサイトを参考にして理解しておきましょう。

* [What is a Web Service & API? - Part 1 Web Services](https://www.youtube.com/watch?v=9HazqiH4Gag)

具体的な実装はTrainingを通して学びますので、ここでは”Web Service”、”API”という言葉の意味を何となく説明できる程度で十分です。

