# 経緯
## ファイル形式
jpegやpngを変換することは難しそうなので、ファイルの構造が簡単なppmにした<br>
[jpeg画像](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q14200420959)<br>
[C/C++/C# 画像入出力ライブラリの作成](https://teratail.com/questions/82492)<br>

### jpegやpngを扱うには
OpenCVなどを使用する<br>
[C言語で、写真から特定の色を判定する方法など](https://teratail.com/questions/111277)<br>

# その他
* 323030は200
```
32 : 2
30 : 0
30 : 0
```
* charは-128から+127 <br>
[char の落とし穴](http://funini.com/kei/c/char.shtml)<br>

* pngとppmの変換は[ImageMagick](https://imagemagick.org/index.php)<br>
[インストール参考](https://naotoshisami.com/2021/12/imagemagick-install-win10/)<br>
```
画像表示
magick test.ppm win:
変換
magick convert test.png test.ppm
```


