
* `json.dumps({'most_fit_meigen': most_fit_meigen}, ensure_ascii=False) `の意味は？

以下の型をjson 形式の str に変換する．

![fff](https://user-images.githubusercontent.com/63027348/212540850-21165c70-7428-474f-8b9a-74723ac57e04.png)

`ensure_ascii=False` は，非ASCII 文字（日本語など）をそのまま出力するために使う．デフォルトのtrueだと，エスケープ（使用できない文字を表記できるように）されてしまう．

* なぜクラス変数を使う？

インスタンス変数にすると，リクエストごとに値がリセットされてしまうため（∵rails の controller は，リクエストごとにインスタンスがnewされるため）

* なぜ30sかかる？

magnitude 形式の word2Vec （0.8GB）をバケットから取り出すのに，30s かかっているから．

* なぜバケットから取り出そうとしている？

直接 word2Vec を Cloud functions 直下（ソースコードとか書いてある所）に入れることはできない（g1は容量制限で）．
ストリームで，必要なやつだけ順に細切れに利用するようにしたら，ダウンロードしなくて済むから速いのかな？
https://github.com/WorksApplications/chiVe
```
# HTTP上のリモートでのストリーム
vectors = Magnitude("https://sudachi.s3-ap-northeast-1.amazonaws.com/chive/chive-1.1-mc90-aunit.magnitude", stream=True)
vectors.query("徳島") # ローカルにファイルをダウンロードせず、ベクトルをすばやく取得
```
