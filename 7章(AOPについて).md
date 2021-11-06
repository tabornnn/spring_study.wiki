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
* 仕組み
  * DIからBeanを呼び出すときにProxyが自動生成される。ProxyがAOPを実行。
<img width="688" alt="AOP_png" src="https://user-images.githubusercontent.com/83579449/140604763-7ee0aee8-b832-4644-8e3c-4cfa90599cfd.png">

