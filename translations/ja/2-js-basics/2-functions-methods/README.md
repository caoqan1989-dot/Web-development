<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "71f7d7dafa1c7194d79ddac87f669ff9",
  "translation_date": "2025-10-30T23:10:31+00:00",
  "source_file": "2-js-basics/2-functions-methods/README.md",
  "language_code": "ja"
}
-->
# JavaScriptの基本: メソッドと関数

![JavaScript Basics - Functions](../../../../translated_images/webdev101-js-functions.be049c4726e94f8b7605c36330ac42eeb5cd8ed02bcdd60fdac778174d6cb865.ja.png)
> スケッチノート: [Tomomi Imura](https://twitter.com/girlie_mac)

```mermaid
journey
    title Your JavaScript Functions Adventure
    section Foundation
      Function Syntax: 5: You
      Calling Functions: 4: You
      Parameters & Arguments: 5: You
    section Advanced Concepts
      Return Values: 4: You
      Default Parameters: 5: You
      Function Composition: 4: You
    section Modern JavaScript
      Arrow Functions: 5: You
      Anonymous Functions: 4: You
      Higher-Order Functions: 5: You
```

## 講義前のクイズ
[講義前のクイズ](https://ff-quizzes.netlify.app)

同じコードを何度も書くことは、プログラミングにおける最も一般的なストレスの一つです。関数はコードを再利用可能なブロックにまとめることで、この問題を解決します。関数を、ヘンリー・フォードの組立ラインを革命的にした標準化された部品のようなものだと考えてください。一度信頼できるコンポーネントを作成すれば、必要な場所で再構築することなく使用できます。

関数を使うことで、コードをまとめてプログラム全体で再利用することができます。同じロジックをあちこちにコピー＆ペーストする代わりに、一度関数を作成して必要なときに呼び出すことができます。このアプローチはコードを整理し、更新をはるかに簡単にします。

このレッスンでは、自分自身の関数を作成し、情報を渡し、有用な結果を得る方法を学びます。関数とメソッドの違い、現代的な構文のアプローチ、そして関数が他の関数とどのように連携するかを学びます。これらの概念を段階的に構築していきます。

[![Methods and Functions](https://img.youtube.com/vi/XgKsD6Zwvlc/0.jpg)](https://youtube.com/watch?v=XgKsD6Zwvlc "Methods and Functions")

> 🎥 上の画像をクリックして、メソッドと関数についての動画をご覧ください。

> このレッスンは[Microsoft Learn](https://docs.microsoft.com/learn/modules/web-development-101-functions/?WT.mc_id=academic-77807-sagibbon)で受講できます！

```mermaid
mindmap
  root((JavaScript Functions))
    Basic Concepts
      Declaration
        Traditional syntax
        Arrow function syntax
      Calling
        Using parentheses
        Parentheses required
    Parameters
      Input Values
        Multiple parameters
        Default values
      Arguments
        Values passed in
        Can be any type
    Return Values
      Output Data
        return statement
        Exit function
      Use Results
        Store in variables
        Chain functions
    Advanced Patterns
      Higher-Order
        Functions as parameters
        Callbacks
      Anonymous
        No name needed
        Inline definition
```

## 関数

関数は、特定のタスクを実行する自己完結型のコードブロックです。必要に応じて実行できるロジックをカプセル化します。

プログラム全体で同じコードを何度も書く代わりに、関数にまとめて必要なときに呼び出すことができます。このアプローチはコードをきれいに保ち、更新をはるかに簡単にします。コードベースの20箇所に散らばったロジックを変更する必要がある場合の保守の課題を考えてみてください。

関数にわかりやすい名前を付けることが重要です。適切な名前の関数はその目的を明確に伝えます。例えば、`cancelTimer()`という名前を見れば、その機能がすぐに理解できます。これは、明確にラベル付けされたボタンがクリックしたときに何が起こるかを正確に伝えるのと同じです。

## 関数の作成と呼び出し

関数の作成方法を見てみましょう。構文は一貫したパターンに従います。

```javascript
function nameOfFunction() { // function definition
 // function definition/body
}
```

これを分解してみましょう：
- `function`キーワードはJavaScriptに「これから関数を作成するよ！」と伝えます。
- `nameOfFunction`は関数にわかりやすい名前を付ける場所です。
- 丸括弧`()`はパラメータを追加できる場所です（これについては後で説明します）。
- 波括弧`{}`には、関数を呼び出したときに実行される実際のコードが含まれます。

簡単な挨拶の関数を作成して、これを実際に試してみましょう：

```javascript
function displayGreeting() {
  console.log('Hello, world!');
}
```

この関数はコンソールに「Hello, world!」と表示します。一度定義すれば、必要なだけ何度でも使用できます。

関数を実行（または「呼び出す」）するには、関数名の後に丸括弧を付けて書きます。JavaScriptでは、関数を呼び出す前でも後でも定義することができます。JavaScriptエンジンが実行順序を処理します。

```javascript
// calling our function
displayGreeting();
```

この行を実行すると、`displayGreeting`関数内のすべてのコードが実行され、ブラウザのコンソールに「Hello, world!」が表示されます。この関数は何度でも呼び出すことができます。

### 🧠 **関数の基本チェック: 初めての関数を作成する**

**基本的な関数についての理解を確認しましょう：**
- 関数定義で波括弧`{}`を使用する理由を説明できますか？
- 丸括弧なしで`displayGreeting`を書いた場合、何が起こりますか？
- 同じ関数を複数回呼び出す理由は何ですか？

```mermaid
flowchart TD
    A["✏️ Define Function"] --> B["📦 Package Code"]
    B --> C["🏷️ Give it a Name"]
    C --> D["📞 Call When Needed"]
    D --> E["🔄 Reuse Anywhere"]
    
    F["💡 Benefits"] --> F1["No code repetition"]
    F --> F2["Easy to maintain"]
    F --> F3["Clear organization"]
    F --> F4["Easier testing"]
    
    style A fill:#e3f2fd
    style E fill:#e8f5e8
    style F fill:#fff3e0
```

> **Note:** このレッスンでは**メソッド**を使用してきました。`console.log()`はメソッドです。つまり、`console`オブジェクトに属する関数です。メソッドはオブジェクトに付属しているのに対し、関数は独立しています。多くの開発者はカジュアルな会話でこれらの用語を交換して使用します。

### 関数のベストプラクティス

優れた関数を書くためのいくつかのヒントを紹介します：

- 関数に明確でわかりやすい名前を付けましょう。未来の自分が感謝します！
- 複数の単語を含む名前には**キャメルケース**を使用しましょう（例：`calculateTotal`ではなく`calculate_total`）。
- 各関数は一つのことに集中して行うようにしましょう。

## 関数に情報を渡す

`displayGreeting`関数は制限があります。すべての人に対して「Hello, world!」しか表示できません。パラメータを使用することで、関数をより柔軟で有用にすることができます。

**パラメータ**は、関数を呼び出すたびに異なる値を挿入できるようにするプレースホルダーのようなものです。この方法で、同じ関数が異なる情報で動作することができます。

関数を定義する際に、丸括弧内にパラメータをリストアップします。複数のパラメータを使用する場合は、コンマで区切ります：

```javascript
function name(param, param2, param3) {

}
```

各パラメータはプレースホルダーのような役割を果たします。関数を呼び出す際に、実際の値を提供してこれらの場所に挿入します。

挨拶の関数を更新して、名前を受け取れるようにしてみましょう：

```javascript
function displayGreeting(name) {
  const message = `Hello, ${name}!`;
  console.log(message);
}
```

名前をメッセージに直接挿入するために、バックティック（`` ` ``）と`${}`を使用していることに注目してください。これはテンプレートリテラルと呼ばれ、変数を混ぜて文字列を作成する非常に便利な方法です。

次に、関数を呼び出す際に任意の名前を渡すことができます：

```javascript
displayGreeting('Christopher');
// displays "Hello, Christopher!" when run
```

JavaScriptは文字列`'Christopher'`を取り、それを`name`パラメータに割り当て、個別のメッセージ「Hello, Christopher!」を作成します。

```mermaid
flowchart LR
    A["🎯 Function Call"] --> B["📥 Parameters"]
    B --> C["⚙️ Function Body"]
    C --> D["📤 Result"]
    
    A1["displayGreeting('Alice')"] --> A
    B1["name = 'Alice'"] --> B
    C1["Template literal\n\`Hello, \${name}!\`"] --> C
    D1["'Hello, Alice!'"] --> D
    
    E["🔄 Parameter Types"] --> E1["Strings"]
    E --> E2["Numbers"]
    E --> E3["Booleans"]
    E --> E4["Objects"]
    E --> E5["Functions"]
    
    style A fill:#e3f2fd
    style C fill:#e8f5e8
    style D fill:#fff3e0
    style E fill:#f3e5f5
```

## デフォルト値

一部のパラメータをオプションにしたい場合はどうしますか？その場合、デフォルト値が役立ちます！

例えば、挨拶の言葉をカスタマイズできるようにしたいが、指定がない場合は「Hello」をデフォルトとして使用したいとします。デフォルト値は、変数を設定するのと同じように等号を使用して設定できます：

```javascript
function displayGreeting(name, salutation='Hello') {
  console.log(`${salutation}, ${name}`);
}
```

ここでは、`name`は必須ですが、`salutation`には誰も別の挨拶を指定しない場合のバックアップ値として`'Hello'`が設定されています。

この関数を2つの異なる方法で呼び出すことができます：

```javascript
displayGreeting('Christopher');
// displays "Hello, Christopher"

displayGreeting('Christopher', 'Hi');
// displays "Hi, Christopher"
```

最初の呼び出しでは、挨拶が指定されていないため、JavaScriptはデフォルトの「Hello」を使用します。2回目の呼び出しでは、カスタムの「Hi」を使用します。この柔軟性により、関数はさまざまなシナリオに適応できます。

### 🎛️ **パラメータの理解度チェック: 柔軟な関数を作る**

**パラメータの理解をテストしましょう：**
- パラメータと引数の違いは何ですか？
- デフォルト値が実際のプログラミングで役立つ理由は何ですか？
- パラメータよりも多くの引数を渡した場合、何が起こるか予測できますか？

```mermaid
stateDiagram-v2
    [*] --> NoParams: function greet() {}
    [*] --> WithParams: function greet(name) {}
    [*] --> WithDefaults: function greet(name, greeting='Hi') {}
    
    NoParams --> Static: Same output always
    WithParams --> Dynamic: Changes with input
    WithDefaults --> Flexible: Optional customization
    
    Static --> [*]
    Dynamic --> [*]
    Flexible --> [*]
    
    note right of WithDefaults
        Most flexible approach
        Backwards compatible
    end note
```

> **プロのヒント**: デフォルトパラメータを使用すると、関数がより使いやすくなります。ユーザーは適切なデフォルトで簡単に始めることができますが、必要に応じてカスタマイズすることも可能です！

## 戻り値

これまでの関数はコンソールにメッセージを表示するだけでしたが、計算を行い結果を返す関数が欲しい場合はどうすればよいでしょうか？

その場合に役立つのが**戻り値**です。関数は何かを表示する代わりに、計算結果を返して、それを変数に保存したり、コードの他の部分で使用したりすることができます。

値を返すには、`return`キーワードを使用し、その後に返したいものを記述します：

```javascript
return myVariable;
```

重要な点は、関数が`return`文に到達すると、すぐに実行を停止し、その値を呼び出し元に返すことです。

挨拶の関数を変更して、メッセージを表示する代わりに返すようにしてみましょう：

```javascript
function createGreetingMessage(name) {
  const message = `Hello, ${name}`;
  return message;
}
```

これで、この関数は挨拶を表示する代わりにメッセージを作成し、それを返します。

返された値を使用するには、他の値と同じように変数に保存できます：

```javascript
const greetingMessage = createGreetingMessage('Christopher');
```

これで`greetingMessage`には「Hello, Christopher」が含まれ、コードのどこでも使用できます。ウェブページに表示したり、メールに含めたり、別の関数に渡したりすることができます。

```mermaid
flowchart TD
    A["🔧 Function Processing"] --> B{"return statement?"}
    B -->|Yes| C["📤 Return Value"]
    B -->|No| D["📭 Return undefined"]
    
    C --> E["💾 Store in Variable"]
    C --> F["🔗 Use in Expression"]
    C --> G["📞 Pass to Function"]
    
    D --> H["⚠️ Usually not useful"]
    
    I["📋 Return Value Uses"] --> I1["Calculate results"]
    I --> I2["Validate input"]
    I --> I3["Transform data"]
    I --> I4["Create objects"]
    
    style C fill:#e8f5e8
    style D fill:#ffebee
    style I fill:#e3f2fd
```

### 🔄 **戻り値チェック: 結果を受け取る**

**戻り値の理解を評価しましょう：**
- 関数内で`return`文の後にコードがどうなるか？
- コンソールに表示するだけでなく、値を返す方が良い理由は？
- 関数は異なるタイプの値（文字列、数値、ブール値など）を返すことができますか？

```mermaid
pie title "Common Return Value Types"
    "Strings" : 30
    "Numbers" : 25
    "Objects" : 20
    "Booleans" : 15
    "Arrays" : 10
```

> **重要な洞察**: 戻り値を返す関数は、呼び出し元が結果をどう扱うかを決めることができるため、より汎用性があります。これにより、コードがよりモジュール化され、再利用可能になります！

## 関数を他の関数のパラメータとして使用する

関数は他の関数へのパラメータとして渡すことができます。この概念は最初は複雑に思えるかもしれませんが、柔軟なプログラミングパターンを可能にする強力な機能です。

このパターンは、「何かが起こったときに、別のことをする」という場合に非常に一般的です。例えば、「タイマーが終了したら、このコードを実行する」や「ユーザーがボタンをクリックしたら、この関数を呼び出す」といった場合です。

`setTimeout`を見てみましょう。これは、一定時間待機してからコードを実行する組み込み関数です。どのコードを実行するかを指定する必要があります。関数を渡すのにぴったりのケースです！

次のコードを試してみてください。3秒後にメッセージが表示されます：

```javascript
function displayDone() {
  console.log('3 seconds has elapsed');
}
// timer value is in milliseconds
setTimeout(displayDone, 3000);
```

`setTimeout`に`displayDone`（丸括弧なし）を渡していることに注目してください。自分で関数を呼び出しているわけではなく、`setTimeout`に渡して「3秒後にこれを呼び出して」と指示しています。

### 無名関数

時々、特定の用途のためだけに関数が必要で、名前を付けたくない場合があります。考えてみてください – もし関数を一度しか使わないのであれば、余計な名前でコードを煩雑にする必要はありません。

JavaScriptでは**無名関数**を作成することができます。これは名前のない関数で、必要な場所で直接定義できます。

タイマーの例を無名関数を使って書き直してみましょう：

```javascript
setTimeout(function() {
  console.log('3 seconds has elapsed');
}, 3000);
```

これで同じ結果が得られますが、関数は`setTimeout`の呼び出し内で直接定義され、別の関数宣言が不要になります。

### アロー関数

モダンなJavaScriptでは、**アロー関数**と呼ばれるさらに短い方法で関数を書くことができます。`=>`（矢印のように見えますよね？）を使用し、開発者に非常に人気があります。

アロー関数を使うと、`function`キーワードを省略して、より簡潔なコードを書くことができます。

タイマーの例をアロー関数を使って書き直してみましょう：

```javascript
setTimeout(() => {
  console.log('3 seconds has elapsed');
}, 3000);
```

`()`はパラメータを記述する場所です（この場合は空です）。次に矢印`=>`が続き、最後に波括弧内に関数の本体が記述されます。この構文は、より簡潔なコードを提供します。

```mermaid
flowchart LR
    A["📝 Function Styles"] --> B["Traditional"]
    A --> C["Arrow"]
    A --> D["Anonymous"]
    
    B --> B1["function name() {}"]
    B --> B2["Hoisted"]
    B --> B3["Named"]
    
    C --> C1["const name = () => {}"]
    C --> C2["Concise syntax"]
    C --> C3["Modern style"]
    
    D --> D1["function() {}"]
    D --> D2["No name"]
    D --> D3["One-time use"]
    
    E["⏰ When to Use"] --> E1["Traditional: Reusable functions"]
    E --> E2["Arrow: Short callbacks"]
    E --> E3["Anonymous: Event handlers"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
```

### 各戦略を使用するタイミング

どのアプローチを使用すべきか？実用的なガイドラインとして、関数を複数回使用する場合は名前を付けて別途定義するのが良いでしょう。特定の用途のためだけに使用する場合は、無名関数を検討してください。アロー関数と従来の構文はどちらも有効な選択肢ですが、モダンなJavaScriptコードベースではアロー関数が一般的です。

### 🎨 **関数スタイルの理解度チェック: 適切な構文の選択**

**構文の理解をテストしましょう：**
- アロー関数を従来の関数構文より好む理由は何ですか？
- 無名関数の主な利点は何ですか？
- 名前付き関数が無名関数よりも優れている状況を考えられますか？

```mermaid
quadrantChart
    title Function Choice Decision Matrix
    x-axis Simple --> Complex
    y-axis One-time use --> Reusable
    quadrant-1 Arrow Functions
    quadrant-2 Named Functions
    quadrant-3 Anonymous Functions
    quadrant-4 Traditional Functions
    
    Event Handlers: [0.3, 0.2]
    Utility Functions: [0.7, 0.8]
    Callbacks: [0.2, 0.3]
    Class Methods: [0.8, 0.7]
    Mathematical Operations: [0.4, 0.6]
```

> **モダントレンド**: アロー関数はその簡潔な構文のため、多くの開発者にとってデフォルトの選択肢になりつつありますが、従来の関数にもまだその役割があります！

---



## 🚀 チャレンジ

関数とメソッドの違いを一文で説明できますか？挑戦してみてください！

## GitHub Copilot Agent Challenge 🚀

Agentモードを使用して、以下のチャレンジを完了してください：

**説明:** このレッスンで取り上げたさまざまな関数の概念を示す数学的関数のユーティリティライブラリを作成してください。これには、パラメータ、デフォルト値、戻り値、アロー関数が含まれます。

**プロンプト:** `mathUtils.js`という名前のJavaScriptファイルを作成し、以下の関数を含めてください：
1. 2つのパラメータを取り、それらの合計を返す関数`add`
2. デフォルトのパラメータ値を持つ関数`multiply`（2番目のパラメータはデフォルトで1）
3. 数値を取り、その平方を返すアロー関数`square`
4. 他の関数をパラメータとして受け取り、2つの数値にその関数を適用する関数`calculate`
5. 各関数を適切なテストケースで呼び出すことを示す

[Agentモードについて詳しくはこちら](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)。

## 講義後のクイズ

- [ ] 従来の関数をアロー関数構文に変換してみる  
- [ ] チャレンジに取り組む: 関数とメソッドの違いを説明する  

### 🎯 **この1時間で達成できること**  
- [ ] レッスン後のクイズを完了し、わかりにくい概念を復習する  
- [ ] GitHub Copilotのチャレンジで数学ユーティリティライブラリを作成する  
- [ ] 他の関数をパラメータとして使用する関数を作成する  
- [ ] デフォルトパラメータを使用した関数を書く練習をする  
- [ ] 関数の戻り値でテンプレートリテラルを試してみる  

### 📅 **1週間で関数をマスターする**  
- [ ] 創造性を発揮して「Fun with Functions」課題を完了する  
- [ ] 書いた繰り返しのコードをリファクタリングして再利用可能な関数にする  
- [ ] 関数だけを使って小さな計算機を作成する（グローバル変数は使用しない）  
- [ ] `map()`や`filter()`のような配列メソッドでアロー関数を練習する  
- [ ] 一般的なタスクのためのユーティリティ関数を集める  
- [ ] 高階関数や関数型プログラミングの概念を学ぶ  

### 🌟 **1か月での変革**  
- [ ] クロージャやスコープのような高度な関数の概念をマスターする  
- [ ] 関数の合成を多用するプロジェクトを構築する  
- [ ] オープンソースに貢献し、関数のドキュメントを改善する  
- [ ] 他の人に関数や異なる構文スタイルについて教える  
- [ ] JavaScriptで関数型プログラミングのパラダイムを探求する  
- [ ] 将来のプロジェクトのために再利用可能な関数の個人ライブラリを作成する  

### 🏆 **最終チェックイン: 関数の達人へ**

**関数マスターを祝おう:**  
- 今まで作成した中で最も役立つ関数は何ですか？  
- 関数について学ぶことで、コードの整理方法に対する考え方はどう変わりましたか？  
- 好きな関数構文はどれですか？その理由は？  
- 関数を書くことで解決したい現実の問題は何ですか？  

```mermaid
journey
    title Your Function Confidence Evolution
    section Today
      Confused by Syntax: 3: You
      Understanding Basics: 4: You
      Writing Simple Functions: 5: You
    section This Week
      Using Parameters: 4: You
      Returning Values: 5: You
      Modern Syntax: 5: You
    section Next Month
      Function Composition: 5: You
      Advanced Patterns: 5: You
      Teaching Others: 5: You
```
  
> 🎉 **プログラミングで最も強力な概念の1つをマスターしましたね！** 関数は大規模なプログラムの構成要素です。これから作るすべてのアプリケーションは、コードを整理し、再利用し、構造化するために関数を使用します。ロジックを再利用可能なコンポーネントにまとめる方法を理解したことで、より効率的で効果的なプログラマーになりました。モジュール型プログラミングの世界へようこそ！ 🚀

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてご参照ください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤認について、当方は一切の責任を負いません。