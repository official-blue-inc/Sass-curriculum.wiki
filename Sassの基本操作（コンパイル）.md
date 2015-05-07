##Sassのコマンド
  
##コンパイルとは
SassでいうコンパイルとはSassで使用するscssファイルをcssに書き換えることです。  
操作は全てコマンドプロンプトもしくはターミナルで行います。
```
Sass test.scss:test.css
```
これはtest.scssをtest.cssへコンパイルすることを表してます。    
  
また、
```
Sass scss:css
```
このように書くことで、ディレクトリごとコンパイルすることも可能です。  

###コンパイルのオプション
コンパイルする際のオプションを設定することも可能です。  
このコマンドをオプションを使うことでscss→cssへのコンパイル時の書き出され方が変わります。  
（後ほど試してみましょう）
```
Sass test.scss:test.css --style expanded
Sass test.scss:test.css --style nested
Sass test.scss:test.css --style compact
Sass test.scss:test.css --style compressed
```  
このコマンドの`--style expanded/nested/compact/compressed`の部分がオプションです。


###watchコマンド
watchコマンドは指定したファイルやディレクトリに変更があった場合に、自動的にコンパイルをするというものです。
```
Sass --watch scss/style.scss:css/style.css
```
例えば、このコマンドでは、  
scssディレクトリのstyle.scssに変更があった場合（保存したとき）に  
cssディレクトリのstyle.cssとして出力をすることになります。  
  
watchコマンドは停止させるまでずっと動いていることになるので、停止させるときは`Ctrl + C`を押します。
