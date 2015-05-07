##変数
変数は予め任意の名前で定義しておくことで、任意の場所で呼び出すことができるようにする書き方です。  
そうすることで再利用性や管理のしやすさを高めます。
  
具体的には以下のようになります。
```
$color: blue; // $colorという変数を宣言し、$colorはblueであると定義。
$width: 100px; // $widthという変数を宣言し、$widthは100pxであると定義。

.text1 {
    font-color: $color; // text1のfont-colorは$colorを適用
    width: $width; // text1のwidthは$widthを適用
}

.text2 {
    font-color: $color; // text2のfont-colorは$colorを適用
    width: $width; // text2のwidthは$widthを適用
}
```

###補完：#{}
変数に入った文字列は通常は値として認識されてエラーが出てしまいます。  
そのためそのままだとプロパティの値にしか使用できないが、  
`#{}`を使うことでセレクタやプロパティ名にも使うことができるようになります。
  
具体的には以下の通りです。
```
$img_path: "../common/images/hogehoge/";  
.hoge {  
    background-image: url(#{$img_path}mark.gif);  
}  
```

##演算  
演算には以下のルールがあります。  
```
---------------------------
+   加算  数値、色、テキストに使用可
-   減算  数値、色に使用可
*   乗算  数値、色に使用可
/   除算  数値、色に使用可
%   余り  数値、色に使用可
---------------------------
```
  
###数値の演算
加算
```
.hoge {
    width: 100px + 5px;
}
```
減算
```
.hoge {
    width: 100px - 5px;
}
```
乗算
```
.hoge {
    width: (100px / 5px);
}
```
除算
```
.hoge {
    width: 100px * 5px;
}
```
余り
```
.hoge {
    width: 100px % 3px;
}
```
変数での演算も可能
```
$width: 100px;
.hoge {
    width: ($width / 10px);
}
```
  
###テキストの演算
```
.hoge {
    content:"hoge"+"piyo"+"fuga";
}
```

###色の演算
```
.hoge {
    background-color: #333 + #111;
}
```
```
$color : #111;
.hoge {
    background-color: $color + #9926a5;
}
```  
```
.hoge {
    background-color: (#e73562 / 3);
}
```
