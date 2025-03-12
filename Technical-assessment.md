(English follows Japanese)

## 技術課題の提出

技術課題を提出する際に以下をご確認ください。

* リポジトリがpublicになっている
* STEP1~8のoptional以外のタスクを終え、mainブランチにmergeされている

選考時には以下のコマンドUbuntu環境で実行します。  
ご自身の環境で動くことをご確認ください。

```sh
$ docker run -d -p 9001:9000 <your docker image>
$ sleep 60 
$ curl -X POST --url 'http://localhost:9001/items' -F 'name=jacket' -F 'category=fashion' -F 'image=@<any image file>'"
$ curl -X GET 'http://127.0.0.1:9001/items/1'
$ curl -X GET 'http://127.0.0.1:9001/items'
```

`sleep 60`は、アプリケーションの起動を60秒待つことを意味します。
アプリケーションが60秒以内に起動することご確認ください。


## Submission of Technical Task

Please ensure the following when submitting the technical task:

* The repository is set to public.
* Tasks from STEP1 to STEP8 except for the optional tasks, are completed and merged into the main branch.

During the selection process, the following commands will be executed in an Ubuntu environment.  
Please make sure it works in your own environment:

```sh
$ docker run -d -p 9001:9000 <your docker image>
$ sleep 60 
$ curl -X POST --url 'http://localhost:9001/items' -F 'name=jacket' -F 'category=fashion' -F 'image=@<any image file>'
$ curl -X GET 'http://127.0.0.1:9001/items/1'
$ curl -X GET 'http://127.0.0.1:9001/items'
```

`sleep 60` means waiting 60 seconds for the application to start.
Please make sure that the application starts within 60 seconds.