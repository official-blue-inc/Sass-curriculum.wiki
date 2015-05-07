Sassではデフォルトで便利な関数が用意されていますが、  
それとはまた別によく使う処理を独自の関数として作ることができます。  

基本的な書き方は以下の通りです。
```
@function 関数名($引数){
    @return 処理;
}
```
具体的には以下の形です。
```
@function halfWidth($value){
    @return ($value / 2);
}

.hoge {
    width: halfWidth(300px);
}
```
ここではhalfWidthという関数を作成し、  
hogeというセレクタの中のwidthで使用していることを表しています。  

変数や引数を工夫することで様々な形の関数を作ることができます。
```
$width: 105px;

@function halfWidth() {
	@return round($width / 2);
}

.fuga { 
	width: halfWidth(); 
}
```

```
$width: 960;

@function s-column($column) {
	@return round($width / $column)+px;
}

.piyo {
	width: s-column(4);
}
```