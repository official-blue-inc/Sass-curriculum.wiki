#ここでやること  
* Sassでのコマンドに触れてみる  
* ネスト(階層化)での書き方を知る

##Sassのコマンド
  
###コンパイル
```
Sass test.scss:test.css // test.scssをtest.cssへコンパイルする
```
  
>####コンパイルのオプション
```
Sass test.scss:test.css --style expanded
Sass test.scss:test.css --style nested
Sass test.scss:test.css --style compact
Sass test.scss:test.css --style compressed
```
>このコマンドをオプションを使うことでscss→cssへのコンパイル時の書き出され方が変わる

###watchコマンド
```
Sass --watch scss/style.scss:css/style.css // ファイルを保存したときにscssディレクトリのstyle.scssをstyle.cssに自動的にコンパイル  
Sass --watch scss:css // ディレクトリごと
```


##Sassの記法(nest)

```
.container {
    background-color: #fff;
    p {
        font-size: 14px;
    }
    a {
        color: #000;
        text-decoration: none;
        &:hover {
            color: #333;
            text-decoration: underline;
        }
        &:link{
            color: #fff;
            text-decoration: dotted;
        }
    }
}
```
Sassではこのようにスタイルを階層化して指定することが可能。  
- 要素の親子関係や隣接関係がわかりやすくなる。
- CSSの記述量が減って見やすくなる  

実際にどのように出力されるかは
上記のコードをscssファイルで保存し、cssにコンパイルして確認してみよう。

**■実際にやってみよう**  
* 上記コードでscssファイル(拡張子を.scssにする)を作成し、コマンドでコンパイルしてみよう
```
Sass test.scss:test.css --style expanded
```  
* --style のオプションも(nested/compact/compressed）試して、実際にどのように出力されるか確認してみよう  

* watchコマンドで自動でコンパイルされるようにしてみよう