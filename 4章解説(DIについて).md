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

## @Autowiredを付与できる場所について
@Autowiredを付与できる場所
* フィールド変数
* コンストラクタの引数
* setterの引数


### コンストラクタの引数に@Autowiredを付ける場合
コンストラクタの前に@Autowiredを付けることで、引数にインスタンスが渡されます。
```
@Autowired
public class SampleClass(SampleComponentcomponent){
   super();
   this.component=component;
}
```

### setterの引数に@Autowiredを付ける場合
setterの前に@Autowiredを付けることで、引数にインスタンスが渡されます。
```
@Autowired
public class void setSampleComponent(SampleComponentcomponent){
   this.component=component;
}
```


## 追記(Interfaceをimplementsするクラスが複数存在する場合)
## 前提
* Car.java(Interface)
* HondaCar.java(Car.javaをimplementsするクラス)
* NissanCar.java(Car.javaをimplementsするクラス)

## エラー発生
この場合、main等でインスタンスを以下のように生成すると、エラーが発生する。
```
Consider marking one of the beans as @Primary, updating the consumer to accept multiple beans, or using @Qualifier to identify the bean that should be consumed
```
Carを実装しているクラスが2つあるからどちらかわからないとのこと。

## 対応策
DIに登録する際のアノテーションに引数を設定する.
例：@Component("NissanCar")

利用するときは、@Qualifier("HondaCar")としてあげる。
```
@Component("NissanCar")
public class NissanCar implements Car{
	@Override
	public void speed() {
		System.out.println("NissanCarは結構早い");
	}

}

```
```
@Component("HondaCar")
public class HondaCar implements Car{
	@Override
	public void speed() {
		System.out.println("HondaCarは結構早い");
	}
}
```

```
@Controller
public class HelloController {

    ~~~省略~~~  
    @Qualifier("HondaCar")
    @Autowired
    private Car hondaCarDi;

    ~~~省略~~~
}
```
ただ、この方法を利用すると、@Qualifierの中にインスタンス化するクラス名を記載するから、結局保守性が下がる。

@primaryを利用することで、この問題が解消されそうな気がする。 それはまた今度。

