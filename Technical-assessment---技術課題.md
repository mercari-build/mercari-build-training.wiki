
```sh
$ docker run -d -p 9001:9000
$ sleep 60 
$ curl -X POST --url 'http://localhost:9001/items' -F 'name=jacket' -F 'category=fashion' -F 'image=@<any image file>'"
$ curl -X GET 'http://127.0.0.1:9001/items/1'
$ curl -X GET 'http://127.0.0.1:9001/items'
```
`sleep 60`は、アプリケーションの起動を60秒待つために入れています。
アプリケーションが60秒以内に起動することご確認ください。