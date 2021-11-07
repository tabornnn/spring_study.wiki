## Spring JDBCとは
* Spring JDBCはJDBCをもっと上手く使えるようにラッピングしたもの
* Spring JDBCがDBの製品ごとの違いを吸収してくれる。

## insert処理
### Daoクラス(UserDaoJdbcImpl.java)
* insertにはupdateメソッドを利用する(updateは更新削除にも使う)
* update(SQL , PreparedStatement)
* updateの返り値は登録したレコード数

```
    // Userテーブルにデータを1件insert.
    @Override
    public int insertOne(User user) throws DataAccessException {

        //１件登録
        int rowNumber = jdbc.update("INSERT INTO m_user(user_id,"
                + " password,"
                + " user_name,"
                + " birthday,"
                + " age,"
                + " marriage,"
                + " role)"
                + " VALUES(?, ?, ?, ?, ?, ?, ?)",
                user.getUserId(),
                user.getPassword(),
                user.getUserName(),
                user.getBirthday(),
                user.getAge(),
                user.isMarriage(),
                user.getRole());

        return rowNumber;
    }
```

### サービスクラス(UserService.java)
１件も更新できなかったら失敗という判定にした。
```
    /**
     * insert用メソッド.
     */
    public boolean insert(User user) {

        // insert実行
        int rowNumber = dao.insertOne(user);

        // 判定用変数
        boolean result = false;

        if (rowNumber > 0) {
            // insert成功
            result = true;
        }

        return result;
    }
```

### コントローラークラス(SignupController.java)
* formから受け取ったデータをdomainクラスにsetする。
```
        // insert用変数
        User user = new User();

        user.setUserId(form.getUserId()); //ユーザーID
        user.setPassword(form.getPassword()); //パスワード
        user.setUserName(form.getUserName()); //ユーザー名
        user.setBirthday(form.getBirthday()); //誕生日
        user.setAge(form.getAge()); //年齢
        user.setMarriage(form.isMarriage()); //結婚ステータス
        user.setRole("ROLE_GENERAL"); //ロール（一般）

        // ユーザー登録処理
        boolean result = userService.insert(user);

        // ユーザー登録結果の判定
        if (result == true) {
            System.out.println("insert成功");
        } else {
            System.out.println("insert失敗");
        }

        // login.htmlにリダイレクト
        return "redirect:/login";
```

## count処理
Daoクラス(UserDaoJdbcImpl.java)
* カウントの結果やカラムを1つだけ取得するような場合は、queryForObjectメソッドを使用する
* 第一引数にSQL,第二引数に戻り値のオブジェクトのclass
```
    // Userテーブルの件数を取得.
    @Override
    public int count() throws DataAccessException {

        // 全件取得してカウント
        int count = jdbc.queryForObject("SELECT COUNT(*) FROM m_user", Integer.class);

        return count;
    }
```