#ここでやること
* SassをPCに導入する

##Sassとは
CSSのコーディング効率やソースコードの保守性を向上させる技術  
(今はCSSのすごいやつとでも思ってていて問題ないです。)

##実際にやってみよう
下記の流れに沿って、自分のPCにSassを導入してみよう。  
※WindowsとMacでやり方が変わるので注意

###①Rubyのinstall  

* Windows  
インストーラを利用する
```
http://rubyinstaller.org/downloads
```
ここから最新版をダウンロード（端末のbit数に注意）  

インストールウィザードで、  
「Rubyの実行ファイルへ環境変数PATHを設定する」  
にチェックを入れてインストール  

「コマンドプロンプト」を起動する  
```
ruby -v // Rubyのバージョンを確認するコマンド
```
このコマンドで最新版がインストールされたかを確認する  


* Mac  
MacのパッケージマネージャHomebrewを使用してインストールをする
```
brew install ruby // Homebrewを利用してRubyをinstall
ruby -v // Rubyのバージョンを確認
```



###② Sassのinstall  
RubyのパッケージマネージャのRubyGemsを使用する  
Compass（Sassのライブラリ）も一緒にインストールする  
  
インストールでは以下のコマンドを打つ   
※Macの人はsudoで実行をする
```
gem install sass // SassをRubyGemsからインストール
gem install compass // CompassをRubyGemsからインストール
```

アップデートでは以下のコマンドを打つ
※Macの人はsudoで実行をする
```
gem update sass // SassをRubyGemsからアップデート
gem update compass // CompassをRubyGemsからアップデート
```

```
sass -v // Sassのバージョンを確認する
compass -v // Compassのバージョンを確認する
```

---
ここまで出来たら完了。
