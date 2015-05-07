##if文  
「もし〜なら」という意味の条件分岐です。

```
$color: blue;

@if $color == blue { // $colorがblueなら以下の処理
    border: 1px #fff solid;
} @else if $color == red { // $colorがredなら以下の処理
    border: 1px #000 solid;
  } @else { // $colorがblueでもredでもなければ以下の処理
    border: none;
}
```

###演算子  
演算子には以下のようなものがあります。覚えておきましょう。
```
----------------------------
<比較演算子>
==  等価  >   大なり
!=  否定  <=  以下
<   小なり >=  以 
----------------------------
<論理演算子>
and かつ
or  または
not 否定
----------------------------
```

##for文  
ある条件の中で1つずつカウントアップしながら何度も処理する繰り返し文です。

```
// 1から3の間処理を繰り返す
@for $i from 1 through 3{
  .padding#{$i} {
    padding: #{$i}px;
  }
}

// 1から2まで処理を繰り返す(3の１つ手前まで)
@for $i from 1 to 3{
  .margin#{$i} {
    margin: #{$i}px;
  }
}
```  
throughとtoで処理される範囲が変わるので気をつけてください。  
* through：指定した終了値まで
* to：指定した終了値の1つ前まで

##while文  
forと似ていますが、増え方を変えられる点で異なります。  
```
// 5ずつ足して20まで(以下)の間で処理を繰り返す
$i: 5;
@while $i <= 20{
  .padding#{$i}{
    padding:#{$i}px;
  }
  $i: $i+5 // 5を足す処理
}
```  

##each文  
指定したリストが存在する間、処理が繰り返される書き方です。
```
@each $color in red, black, blue { //カラーのリスト
  .color-#{$color}{
    color:#{$color};
  }
}
```  