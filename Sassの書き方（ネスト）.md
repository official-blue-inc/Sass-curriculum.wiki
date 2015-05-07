##Sassのネストについて

Sassではスタイルを階層化して指定することが可能です。  
  
そうすることで
- 要素の親子関係や隣接関係がわかりやすくなる。
- CSSの記述量が減って見やすくなる  
というメリットがあります。  

具体的には以下のようになります。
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
実際にどのように出力されるかは  
上記コードでscssファイル(拡張子を.scssにする)を作成し、コンパイルして確認してみてください。
```
Sass test.scss:test.css --style expanded
```
また補足として、  
* --style のexpand以外のオプションも(nested/compact/compressed）試して、実際にどのように出力されるか確認してみてください。  

* watchコマンドで自動でコンパイルされるようにしてみてください。