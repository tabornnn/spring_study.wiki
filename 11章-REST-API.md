### Get(1件取得)

http://localhost:8080/rest/get/mizuho@xxx.co.jp

### Post(1件挿入)

curl -X POST -H "Content-Type:application/json" -d "
### Put(1件更新、誕生日)

curl -X PUT -H "Content-Type:application/json" -d "
### Delete(1件削除)

curl http://localhost:8080/rest/delete/shigeru@xxx.co.jp -X DELETE