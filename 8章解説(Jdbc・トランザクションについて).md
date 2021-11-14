## 修正ファイル
```
inouenoborunoMacBook-puro:SpringStudy tabornn$ git diff --name-status 7_aop 8_jdbc
A       sample.csv
A       src/main/java/com/example/demo/login/controller/HomeController.java
M       src/main/java/com/example/demo/login/controller/LoginController.java
M       src/main/java/com/example/demo/login/controller/SignupController.java
A       src/main/java/com/example/demo/login/domain/model/User.java
A       src/main/java/com/example/demo/login/domain/repository/UserDao.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserDaoJdbcImpl.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserDaoJdbcImpl2.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserDaoJdbcImpl3.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserDaoJdbcImpl4.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserDaoNamedJdbcImpl.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserResultSetExtractor.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserRowCallbackHandler.java
A       src/main/java/com/example/demo/login/domain/repository/jdbc/UserRowMapper.java
A       src/main/java/com/example/demo/login/domain/service/UserService.java
A       src/main/java/com/example/demo/login/domain/service/UserService.java.bak
M       src/main/resources/data.sql
M       src/main/resources/schema.sql
A       src/main/resources/static/css/home.css
A       src/main/resources/templates/login/home.html
A       src/main/resources/templates/login/homeLayout.html
A       src/main/resources/templates/login/userDetail.html
A       src/main/resources/templates/login/userList.html
```

## Spring JDBCとは
* Spring JDBCはJDBCをもっと上手く使えるようにラッピングしたもの
* Spring JDBCがDBの製品ごとの違いを吸収してくれる。

## insert処理
![jdbc](https://user-images.githubusercontent.com/83579449/140642129-e62257c5-975b-43f1-b61c-24d5d465549f.png)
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


## 複数件のselect
* 複数件のselectにはqueryForListを利用する。
* 戻り値の型はList<Map<String,Object>>
```
   // Userテーブルの全データを取得.
    @Override
    public List<User> selectMany() throws DataAccessException {

        // M_USERテーブルのデータを全件取得
        List<Map<String, Object>> getList = jdbc.queryForList("SELECT * FROM m_user");

        // 結果返却用の変数
        List<User> userList = new ArrayList<>();

        // 取得したデータを結果返却用のListに格納していく
        for (Map<String, Object> map : getList) {

            //Userインスタンスの生成
            User user = new User();

            // Userインスタンスに取得したデータをセットする
            user.setUserId((String) map.get("user_id")); //ユーザーID
            user.setPassword((String) map.get("password")); //パスワード
            user.setUserName((String) map.get("user_name")); //ユーザー名
            user.setBirthday((Date) map.get("birthday")); //誕生日
            user.setAge((Integer) map.get("age")); //年齢
            user.setMarriage((Boolean) map.get("marriage")); //結婚ステータス
            user.setRole((String) map.get("role")); //ロール

            //結果返却用のListに追加
            userList.add(user);
        }

        return userList;
    }

```

## 1件のselect
### Daoクラス
* queryForMapクラスを利用する。
* 返り値はMap<String , Object>  (カラム名,select結果のObject)
```

  @Override
    public User selectOne(String userId) throws DataAccessException {

        // １件取得
        Map<String, Object> map = jdbc.queryForMap("SELECT * FROM m_user"
                + " WHERE user_id = ?", userId);

        // 結果返却用の変数
        User user = new User();

        // 取得したデータを結果返却用の変数にセットしていく
        user.setUserId((String) map.get("user_id")); //ユーザーID
        user.setPassword((String) map.get("password")); //パスワード
        user.setUserName((String) map.get("user_name")); //ユーザー名
        user.setBirthday((Date) map.get("birthday")); //誕生日
        user.setAge((Integer) map.get("age")); //年齢
        user.setMarriage((Boolean) map.get("marriage")); //結婚ステータス
        user.setRole((String) map.get("role")); //ロール

        return user;
    }
```

### コントローラクラス
ここではユーザーIDに応じてURLが変化する場合を考える。
* 動的URL：@GetMapping(/{変数名})
  * @GetMapping("/userDetail/{id}")にするとメールアドレスの「~~.co.jp」の「~~.co」までしか取得できないらしい
  * そのため、@GetMapping("/userDetail/{id:.+}")というように正規表現を利用することで全文字を取得できるみたい。
* @PathVariableを利用すると渡されてきたパスの値を引数として受け取れるらしい。
```
   /**
     * ユーザー詳細画面のGETメソッド用処理.
     */
    // 動的URL
    // @GetMapping(/{変数名})
    // 正規表現を利用
    
    @GetMapping("/userDetail/{id:.+}")
    public String getUserDetail(@ModelAttribute SignupForm form,
            Model model,
            @PathVariable("id") String userId) {

        // ユーザーID確認（デバッグ）
        System.out.println("userId = " + userId);

        // コンテンツ部分にユーザー詳細を表示するための文字列を登録
        model.addAttribute("contents", "login/userDetail :: userDetail_contents");

        // 結婚ステータス用ラジオボタンの初期化
        radioMarriage = initRadioMarrige();

        // ラジオボタン用のMapをModelに登録
        model.addAttribute("radioMarriage", radioMarriage);

        // ユーザーIDのチェック
        if (userId != null && userId.length() > 0) {

            // ユーザー情報を取得
            User user = userService.selectOne(userId);

            // Userクラスをフォームクラスに変換
            form.setUserId(user.getUserId()); //ユーザーID
            form.setUserName(user.getUserName()); //ユーザー名
            form.setBirthday(user.getBirthday()); //誕生日
            form.setAge(user.getAge()); //年齢
            form.setMarriage(user.isMarriage()); //結婚ステータス

            // Modelに登録
            model.addAttribute("signupForm", form);
        }

        return "login/homeLayout";
    }

```

## RowMapper
### RowMapperとは
* select結果を自動でインスタンスにsetしてくれる機能。
* ↑のようにselectするたびにUserクラスにselect結果をsetしていると、コード量が増えてきた時に、可読性が落ちることを防ぐメリットがある。

### 実装
**RowMapperクラス(UserRowMapper.java)**
* RowMapperを使用するには、RowMapper<?>インターフェースを継承（implements）する
* ？の部分には、マッピングに使うJavaオブジェクトのクラスを指定する
* RowMapperを継承して、mapRowメソッドをOverrideする。
* 引数のResultSetにはSelect結果が入っている。
* そのため、ResultSetの値をUserクラスにセットします。
* 最後にUserクラスのインスタンスをreturnすれば、RowMapperが完成する。
* このように、RowMapperではSelect結果とUserクラスを、あらかじめマッピングしておくことができる。
```
public class UserRowMapper implements RowMapper<User> {

    @Override
    public User mapRow(ResultSet rs, int rowNum) throws SQLException {

        //戻り値用のUserインスタンスを生成
        User user = new User();
        
        //ResultSetの取得結果をUserインスタンスにセット
        user.setUserId(rs.getString("user_id"));
        user.setPassword(rs.getString("password"));
        user.setUserName(rs.getString("user_name"));
        user.setBirthday(rs.getDate("birthday"));
        user.setAge(rs.getInt("age"));
        user.setMarriage(rs.getBoolean("marriage"));
        user.setRole(rs.getString("role"));

        return user;
    }
}
```

**Daoクラス**
sql実行時にrowmapperを渡してあげることで、返り値の型がrowmapperで定義した型になる。
```
@Repository("UserDaoJdbcImpl2")
public class UserDaoJdbcImpl2 extends UserDaoJdbcImpl {

    @Autowired
    private JdbcTemplate jdbc;

    //ユーザー１件取得
    @Override
    public User selectOne(String userId) {

        //１件取得用SQL
        String sql = "SELECT * FROM m_user WHERE user_id = ?";

        //RowMapperの生成
        UserRowMapper rowMapper = new UserRowMapper();

        //SQL実行
        return jdbc.queryForObject(sql, rowMapper, userId);
    }

    //ユーザー全件取得
    @Override
    public List<User> selectMany() {

        //M_USERテーブルのデータを全件取得するSQL
        String sql = "SELECT * FROM m_user";

        //RowMapperの生成
        RowMapper<User> rowMapper = new UserRowMapper();

        //SQL実行
        return jdbc.query(sql, rowMapper);
    }
}
```

## BeanPropertyRowMapper
### BeanPropertyRowMapperとは
データベースから取得してきたカラム名と同一のフィールド名がクラスにあれば、自動でマッピングをしてくれます。

つまり、RowMapperのようにどのカラムとどのフィールドを一致させるか、いちいち用意する必要がありません。

### 自動マッピングをするためのルール
自動でマッピングするためには、以下のようなカラム名とフィールド名にする必要がある
* カラム名は単語をアンダースコアで区切る（スネークケース）
  * 例：user_id
* フィールド名は２つ目の単語から大文字にする（キャメルケース）
  * 例：StringuserId;
もしも、カラム名がアンダースコアで区切られていなければ、AS句を使用して別名でもマッピングが可能です。

### 実装
Daoクラス(UserDaoJdbcImpl3.java)
```
  //ユーザー１件取得
    @Override
    public User selectOne(String userId) {

        //１件取得用SQL
        String sql = "SELECT * FROM m_user WHERE user_id = ?";

        //RowMapperの生成
        RowMapper<User> rowMapper = new BeanPropertyRowMapper<User>(User.class);

        //SQL実行
        return jdbc.queryForObject(sql, rowMapper, userId);
    }

    //ユーザー全件取得
    @Override
    public List<User> selectMany() {

        //M_USERテーブルのデータを全件取得するSQL
        String sql = "SELECT * FROM m_user";

        //RowMapperの生成
        RowMapper<User> rowMapper = new BeanPropertyRowMapper<User>(User.class);

        //SQL実行
        return jdbc.query(sql, rowMapper);
    }
```

## ResultSetExtractor
### ResultSetExtractorとは
* 複数件取得するパターンのselect文のMappingができる。
* やってることはRowMapperとほぼ同じ
### 実装方法
ResultSetExtractorクラス
```

public class UserResultSetExtractor implements ResultSetExtractor<List<User>> {

    @Override
    public List<User> extractData(ResultSet rs) throws SQLException, DataAccessException {

        //User格納用List
        List<User> userList = new ArrayList<>();

        //取得件数分のloop
        while(rs.next()) {

            //Listに追加するインスタンスを生成する
            User user = new User();

            //取得したレコードをUserインスタンスにセット
            user.setUserId(rs.getString("user_id"));
            user.setPassword(rs.getString("password"));
            user.setUserName(rs.getString("user_name"));
            user.setBirthday(rs.getDate("birthday"));
            user.setAge(rs.getInt("age"));
            user.setMarriage(rs.getBoolean("marriage"));
            user.setRole(rs.getString("role"));

            //ListにUserを追加
            userList.add(user);
        }

        //１件も無かった場合は例外を投げる
        if(userList.size() == 0) {
            throw new EmptyResultDataAccessException(1);
        }

        return userList;
    }
}
```

Daoクラス(UserDaoJdbcImpl4.java)
```
    @Override
    public List<User> selectMany() {

        //M_USERテーブルのデータを全件取得するSQL
        String sql = "SELECT * FROM m_user";

        //ResultSetExtractorの生成
        UserResultSetExtractor extractor = new UserResultSetExtractor();

        //SQL実行
        return jdbc.query(sql, extractor);
    }
```

## コールバック
* 通常、メソッドを呼出したりすると、その処理が完了するまで待って、その処理結果を受け取ります。
* コールバックとは、時間のかかるような処理を依頼して、その処理が終わるまで、他のことができます。そして、処理が終わったら結果を受け取るという動作のことです。


やりたいこと
* ブラウザからUserテーブルの全情報をcsv形式でダウンロードする。
* コールバックだけでなく、ファイルダウンロードの手法も理解できるかなり勉強になる動き。
![コールバック](https://user-images.githubusercontent.com/83579449/140745255-03f855f5-76b2-4252-83da-fa1ad2f4c43c.png)

### コールバック関数の作成
ResultSetを順次ファイルに書き出す。
```
public class UserRowCallbackHandler implements RowCallbackHandler {

    @Override
    public void processRow(ResultSet rs) throws SQLException {

        try {

            //ファイル書き込みの準備
            File file = new File("sample.csv");
            FileWriter fw = new FileWriter(file.getAbsoluteFile());
            BufferedWriter bw = new BufferedWriter(fw);

            //取得件数分loop
            do {

                //ResultSetから値を取得してStringにセット
                String str = rs.getString("user_id") + ","
                        + rs.getString("password") + ","
                        + rs.getString("user_name") + ","
                        + rs.getDate("birthday") + ","
                        + rs.getInt("age") + ","
                        + rs.getBoolean("marriage") + ","
                        + rs.getString("role");

                //ファイルに書き込み＆改行
                bw.write(str);
                bw.newLine();

            } while(rs.next());

            //強制的に書き込み＆ファイルクローズ
            bw.flush();
            bw.close();

        } catch (IOException e) {
            e.printStackTrace();
            throw new SQLException(e);
        }
    }
}
```
Daoクラス
```
   //SQL取得結果をサーバーにCSVで保存する
    @Override
    public void userCsvOut() throws DataAccessException {

        // M_USERテーブルのデータを全件取得するSQL
        String sql = "SELECT * FROM m_user";

        // ResultSetExtractorの生成
        UserRowCallbackHandler handler = new UserRowCallbackHandler();

        //SQL実行＆CSV出力
        jdbc.query(sql, handler);
    }
```

### ブラウザにcsvをダウンロードさせる方法
HTMLレスポンスヘッダーを以下のように設定。
* Content-Type
  * Content-Type ヘッダーはクライアントに返されたコンテンツの実際の種類(メディアタイプ)を伝える。
  * メディアタイプは、MIMEタイプや要素タイプとも言われ、インターネット上で転送されるコンテンツの形式を表現する識別子を表します
  * CSVファイル：text/csv
  * HTMLファイル：text/html
* Content-Disposition
  * サーバーから取得したファイルをどう扱うかを設定する。
    * コンテンツがブラウザーで/インライン/で表示されることを求められているか、つまり、ウェブページとして表示するか
    * ウェブページの一部として表示するか
    * ダウンロードしてローカルに保存する/添付ファイル/とするか

今回レスポンスヘッダーとして返却した値は以下の通り

<img width="398" alt="header" src="https://user-images.githubusercontent.com/83579449/140892764-1c4cc03a-f32a-447c-8732-f1b876558f29.png">


### ファイルダウンロード時のbyte配列変換
サンプルコードでは、サーバー側でcsvファイルの中身をbyte[]に変換してブラウザに送っていた。


### トランザクションについて

 * トランザクショントランザクションには、宣言的トランザクションと、明示的トランザクションがある。
 * 宣言的トランザクションは、サービスクラス（またはメソッド）に@Transactionalを付ける。
 * トランザクションでは、分離レベルと伝播レベルの設定をする。







