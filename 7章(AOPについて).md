## AOPについて
### AOPとは
* AOP・・・アスペクト指向プログラミング
* 共通の処理を別で管理して、どのクラス、どのメソッドに適用させるか選択させる。

### メリット
* 本質的なコードだけに集中できる。
* 可読性向上

### 用語
* Advice(共通処理)
* Pointcut(Adiviceを実行する場所)
  * execution(正規表現でクラスやメソッドを指定)
  * bean(DIコンテナのbean名で指定)
  * annotation(指定したアノテーションを使用しているメソッドで指定)
  * within(指定したアノテーションを使用しているクラスの全メソッドが指定)
* JoinPoint(Adviceを実行するタイミング)
  * Before
    * メソッドが実行される前にAOPの処理(Advice)を実行
  * After
    * メソッドが実行された後にAdviceを実行
  * AfterReturning
    * メソッドが正常終了した時だけAdviceを実行
  * Around
    * メソッドの実行前後にAdviceを実行
  * AfterThrowing
    * メソッドが異常終了した時にAdviceを実行
### 仕組み
  * DIからBeanを呼び出すときにProxyが自動生成される。ProxyがAOPを実行。
<img width="688" alt="AOP_png" src="https://user-images.githubusercontent.com/83579449/140604763-7ee0aee8-b832-4644-8e3c-4cfa90599cfd.png">

## 実装
### pom.xmlの修正
```
		<!-- Spring AOP -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-aop</artifactId>
		</dependency>
		<!-- AspectJ -->
		<dependency>
			<groupId>org.aspectj</groupId>
			<artifactId>aspectjweaver</artifactId>
		</dependency>
```

### AOPクラスの作成
```
@Aspect
@Component
public class LogAspct {

	// 全てのコントローラークラスのメソッドを対象
	// "execution(<戻り値><パッケージ名>.<クラス名>.<メソッド名>(<引数>)”
	//	パッケージ名：「∗..∗」と指定することで、全てのパッケージが対象となります。
	//	クラス名：「∗Controller」と指定することで、末尾にControllerと付くクラスが対象になります。
	//	メソッド名：∗（アスタリスク）を指定します。
	//	引数：..（ドット２個）で全ての引数が対象になります。
	@Before("execution(* *..*.*Controller.*(..))")
	public void startLog(JoinPoint jp) {
		System.out.println("メソッド開始：" + jp.getSignature());
	}
	
    /**
     * コントローラークラスのログ出力用アスペクト.
     */
	// @Controllerが付与されているメソッド全てを対象に実行する
	// Aroundの場合、AOP対象のメソッドを直接実行することで、前後に処理を実行する。
	// メソッドを直接実行しているため、returnには実行結果の戻り値を指定する。
    @Around("@within(org.springframework.stereotype.Controller)")
    public Object startLog(ProceedingJoinPoint jp) throws Throwable {

    	//　実行前の共通処理(Before)
        System.out.println("メソッド開始： " + jp.getSignature());

        try {
            // ポイント２：AOP対象のメソッド実行
            Object result = jp.proceed();

            // 実行後の共通処理
            System.out.println("メソッド終了： " + jp.getSignature());

            return result;

        } catch (Exception e) {
            System.out.println("メソッド異常終了： " + jp.getSignature());
            e.printStackTrace();
            throw e;
        }
    }
}
```

PointCutごとのアノテーションの指定方法
```
JoinPoint（実行タイミング）のアノテーション内に、以下のPointcut（実行場所）を指定する
execution(<戻り値><パッケージ名>.<クラス名>.<メソッド名>(<引数>)
bean(<Bean名>)
@annotation(<パッケージ名>.<アノテーション名>)
@within(<パッケージ名>.<アノテーション名>)
```