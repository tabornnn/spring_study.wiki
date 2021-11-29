### Get(1件取得)

http://localhost:8080/rest/get/mizuho@xxx.co.jp

### Post(1件挿入)

curl -X POST -H "Content-Type:application/json" -d "{\"userId\":\"shigeru@xxx.co.jp\",\"password\":\"$2a$10$IxTdS7uCNiVeQl3t3oKfIe7mnPhXyoEZti.n1dO.TGE.dmZl60sJO\",\"userName\":\"shigeru shigetyan\",\"birthday\":\"1997-11-22\",\"age\":29,\"marriage\":false,\"role\":\"ROLE_ADMIN\"}" http://localhost:8080/rest/insert

### Put(1件更新、誕生日)

curl -X PUT -H "Content-Type:application/json" -d "{\"userId\":\"shigeru@xxx.co.jp\",\"password\":\"$2a$10$IxTdS7uCNiVeQl3t3oKfIe7mnPhXyoEZti.n1dO.TGE.dmZl60sJO\",\"userName\":\"shigeru shigetyan\",\"birthday\":\"1997-11-30\",\"age\":29,\"marriage\":false,\"role\":\"ROLE_ADMIN\"}" http://localhost:8080/rest/update

### Delete(1件削除)

curl http://localhost:8080/rest/delete/shigeru@xxx.co.jp -X DELETE