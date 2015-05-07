##Sassとは
CSSのコーディング効率やソースコードの保守性を向上させる技術です。   
(今はCSSのすごいやつとでも思ってていて問題ないです。)

###Sassをインストールしてみよう
流れに沿って、自分のPCにSassを導入してみましょう。  
※WindowsとMacでやり方が変わるので注意してください

###①Rubyをinstallする  

【Windows】  
Windowsの場合はインストーラを利用します。  
[こちらから](http://rubyinstaller.org/downloads)最新版をダウンロードしてください（端末のbit数に注意）  

インストーラを起動させたら  
インストールウィザードで、  
「Rubyの実行ファイルへ環境変数PATHを設定する」  
にチェックを入れてインストールしてください  

インストールが完了したら「コマンドプロンプト」を起動してください。
```
ruby -v // Rubyのバージョンを確認するコマンド
```
このコマンドで最新版がインストールされたかを確認できます。   


【Mac】  
Macの場合はパッケージマネージャのHomebrewを使用してインストールをします。  
※homebrewがインストールされていない場合は[こちらからインストール](http://brew.sh/index_ja.html)してください
```
brew install ruby // Homebrewを利用してRubyをinstall
ruby -v // Rubyのバージョンを確認
```

このコマンドを打つだけでOKです。

###② Sassをinstallする  
RubyのパッケージマネージャのRubyGemsを使用します。  
その際にCompass（Sassのライブラリ）も一緒にインストールします。  
  
インストールでは以下のコマンドを打ってください   
  
【Windows】  
```
gem install sass // SassをRubyGemsからインストール
gem install compass // CompassをRubyGemsからインストール
```
【Mac】  
```
sudo gem install sass // SassをRubyGemsからインストール
sudo gem install compass // CompassをRubyGemsからインストール
```
  
アップデートでは以下のコマンドを打ってください  
【Windows】  
```
gem update sass // SassをRubyGemsからアップデート
gem update compass // CompassをRubyGemsからアップデート
```
【Mac】
```
gem update sass // SassをRubyGemsからアップデート
gem update compass // CompassをRubyGemsからアップデート
```

最後にインストールできたか確認しましょう。  
```
sass -v // Sassのバージョンを確認する
compass -v // Compassのバージョンを確認する
```
ここまで出来たら完了です。
