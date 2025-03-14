(English follows Japanese)

## 技術課題の提出

技術課題を提出する際に以下をご確認ください。

* リポジトリがpublicになっている
* STEP1~8のoptional以外のタスクを終え、mainブランチにmergeされている

選考時には以下のコマンドUbuntu環境で実行します。  
ご自身の環境で動くことをご確認ください。

```bash session
$ docker run -d -p 9000:9000 <your docker image>

# アプリケーションの起動を60秒待つ
$ sleep 60

# サーバーが起動していることを確認
$ curl -X GET 'http://127.0.0.1:9000/'
{"message":"Hello, world!"}
# Add 3 items
$ curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}' \
curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}' \
curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}'
# postした情報が返ってくる. ここでは内容確認なし

# 3番目のitemを取得してoutputを確認
$ curl -X GET 'http://127.0.0.1:9000/items/3'
{"id":3,"name":"{any string}","category":"{any string}","image_name":"{image hash}.jpg"}


# item全件を取得して3件のpostしたitemのjsonが返ってくることをここで確認.
curl -X GET 'http://127.0.0.1:9000/items'
{"items":[{"id":1, ......}]}
```
※`{any string}`や`{any image file}`は任意の文字列や画像ファイルを示します。`{any string}`という文字をリクエストするという意味ではありません。


## Submission of Technical assessment

Please ensure the following when submitting the technical task:

* The repository is set to public.
* Tasks from STEP1 to STEP8 except for the optional tasks, are completed and merged into the main branch.

During the selection process, the following commands will be executed in an Ubuntu environment.  
Please make sure it works in your own environment:

```bash session
$ docker run -d -p 9000:9000 <your docker image>

# Wait 60 seconds for the application to start
$ sleep 60

# Verify that the server is running
$ curl -X GET 'http://127.0.0.1:9000/'
{"message":"Hello, world!"}
# Add 3 items
$ curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}' \
curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}' \
curl -X POST --url 'http://localhost:9000/items' -F 'name={any string}' -F 'category={any string}' -F 'image=@{any image file}'
# The posted information is returned. No content verification here.

# Retrieve the third item and verify the output
$ curl -X GET 'http://127.0.0.1:9000/items/3'
{"id":3,"name":"{any string}","category":"{any string}","image_name":"{image hash}.jpg"}


# Retrieve all items and verify that the JSON of the 3 posted items is returned here.
curl -X GET 'http://127.0.0.1:9000/items'
{"items":[{"id":1, ......}]}
```

`{any string}` and `{any image file}` indicate any string or image file. It does not mean to request the literal string `{any string}`.


## よくある質問
Q: 手元でBuildしたimageは動くのに、CIでbuildしたimageがローカルで動きません  

CIがマルチビルド（multi-build）に対応するよう3/12に変更されたため、いまお使いのリポジトリが古いままだと、CIでビルドしたコンテナイメージがローカルで動かない可能性があります。最新のリポジトリをpullして、手元のソースコードを最新状態にしましょう。

Q: The image built locally works, but the image built in CI does not work locally.

Since CI was changed to support multi-build on March 12, if your repository is outdated, the container image built in CI may not work locally. Pull the latest repository and update your local source code to the latest version.

