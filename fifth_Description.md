#ここでやること  
* 関数を作ってみよう

基本的な書き方は以下の通り
```
@function 関数名($引数){
    @return 処理;
}
```
具体的には以下の形
```
@function halfWidth($value){
    @return ($value / 2);
}

.hoge {
    width: halfWidth(300px);
}
```

```
$width:105px;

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
**■実際にやってみよう**  
* 上記のコードを書いてコンパイルしてみる