## Spring JDBCとは
* Spring JDBCはJDBCをもっと上手く使えるようにラッピングしたもの
* Spring JDBCがDBの製品ごとの違いを吸収してくれる。

## insertについて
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