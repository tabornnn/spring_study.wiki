## 依存性と注入について
保守性を高めるためには、クラス同士の依存性を下げた方が良い。
依存性を下げるには、Interfaceを使うと有効。

インターフェース型の変数にインスタンスを入れることを注入という。
注入時のインスタンスの保守性を高めるために、Factoryクラスを用意してあげる。
![DI](https://user-images.githubusercontent.com/83579449/140460204-c61fde3c-2e76-4436-92b5-e6692c6619b3.png)

## DIの役割について
### インスタンスの生成と変数への代入
![DI_2](https://user-images.githubusercontent.com/83579449/140462266-78f39fca-1bd2-4215-bbd2-97262d9803f1.png)

### ライフサイクルの管理
* 通常
  * インスタンスの生成:newする
  * インスタンスのはき：変数にnullを代入
    * これをしないとメモリに残存されてしまう
* Spring
  * 生成も破棄もDIで管理
  * ライフサイクルはスコープを指定する
* スコープの種類
  * singleton
    * デフォルト設定(@Scopeアノテーションを付けないと全てこれになる)
    * Spring起動時にインスタンスを1つだけ生成
    * 生成後は1つのインスタンスを共有して使う。
    * これが原因でバグることもあるらしい。
  * prototype
    * Beanを取得するたびに毎回インスタンスが生成される
  * session
    * HTTPのセッション単位でインスタンスが生成される
  * request
    * HTTPのリクエスト単位でインスタンスが生成される
  * globalSession
    * ポートレット環境におけるGlobalSession単位でインスタンスが生成される
    * よくわからん。。
  * application
    * サーブレットのコンテキスト単位でインスタンスが生成される
* スコープの注意点
    * スコープが異なるBeanをフィールドとして持つ場合はどちらが反映されるか注意が必要。


## 追記(Interfaceをimplementsするクラスが複数存在する場合)
* Car.java(Interface)
* HondaCar.java(Car.javaをimplementsするクラス)
* NissanCar.java(Car.javaをimplementsするクラス)

