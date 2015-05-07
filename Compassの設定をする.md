##Compassとは
-CompassはSassを拡張したオープンソースのフレームワークです  
-要はSassをさらに使いやすくしたものです

まずは作業用ディレクトリに移動し、以下のコマンドを打ってください。
```
compass create hoge
```
  
そうすると以下のようにディレクトリが生成されます。
```
.
└── hoge
    ├── config.rb
    ├── sass
    │   ├── ie.scss
    │   ├── print.scss
    │   └── screen.scss
    └── stylesheets
        ├── ie.css
        ├── print.css
        └── screen.css
```
いろいろと生成されますが、重要なのは  
`config.rb`  
  
これはCompassを使用する際の環境設定のファイルです。  
そのため必要に応じて変更していく必要があります。。  

まずは何が書かれてるのか確認しましょう。
```
vi hoge/config.rb //  "hoge/"の箇所は適宜変更してください
```
とコマンドを打ったら以下の内容が表示されるはずです。  
（日本語のコメントは説明のため挿入しています）
```
require 'compass/import-once/activate'
# Require any additional compass plugins here.
# プラグインがある場合はここに書き出す

# Set this to the root of your project when deployed:
# プロパティのディレクトリを指定
http_path = "/"
css_dir = "stylesheets"
sass_dir = "sass"
images_dir = "images"
javascripts_dir = "javascripts"

# You can select your preferred output style here (can be overridden via the command line):
# output_style = :expanded or :nested or :compact or :compressed
# アウトプットスタイルを指定（コマンドオプションで上書きが可能）

# To enable relative paths to assets via compass helper functions. Uncomment:
# relative_assets = true
# 関数でつかうURLを相対パスにする

# To disable debugging comments that display the original location of your selectors. Uncomment:
# line_comments = false
# Sassファイルの元の行数を表示するコメントを書き出す


# If you prefer the indented syntax, you might want to regenerate this
# project again passing --syntax sass, or you can uncomment this:
# sass記法を使う場合はコメントを外す
# preferred_syntax = :sass
# and then run:
# sass-convert -R --from scss --to sass sass scss && rm -rf sass && mv scss sass
# その他なにかあれば記載
```
現状設定として必要なのは、以下の項目なので、  
これだけは最低限編集しておきましょう。
```
css_dir = "stylesheets"  // ここにはcssのディレクトリ名を入れます。 例：css_dir = "css"
```
```
# relative_assets = true  //  ここでは「#」を削除してコメントをコメント表示を外します。  
```  

ひとまずはこれだけで完了です。
```
compass watch
```
最後に、Compassを使う前にwatchコマンドを打っておくことを忘れないようにしましょう。




