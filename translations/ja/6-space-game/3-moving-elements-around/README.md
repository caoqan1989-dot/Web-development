<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "8c55a2bd4bc0ebe4c88198fd563a9e09",
  "translation_date": "2025-10-30T23:42:13+00:00",
  "source_file": "6-space-game/3-moving-elements-around/README.md",
  "language_code": "ja"
}
-->
# 宇宙ゲームを作ろう パート3: 動きを追加する

```mermaid
journey
    title Your Game Animation Journey
    section Movement Basics
      Understand motion principles: 3: Student
      Learn coordinate updates: 4: Student
      Implement basic movement: 4: Student
    section Player Controls
      Handle keyboard events: 4: Student
      Prevent default behaviors: 5: Student
      Create responsive controls: 5: Student
    section Game Systems
      Build game loop: 5: Student
      Manage object lifecycle: 5: Student
      Implement pub/sub pattern: 5: Student
```
  
お気に入りのゲームを思い浮かべてみてください。魅力的なのは美しいグラフィックだけではなく、すべてが動き、あなたの操作に反応することです。現在の宇宙ゲームは美しい絵画のようですが、これから動きを加えて命を吹き込みます。

NASAの技術者がアポロ計画の誘導コンピュータをプログラムした際、同じような課題に直面しました。宇宙船をパイロットの入力に反応させながら、自動的にコース修正を維持するにはどうすればよいか？今日学ぶ原則は、プレイヤーが操作する動きと自動システムの動作を管理するという点で、これらの概念を反映しています。

このレッスンでは、宇宙船を画面上で滑らかに動かし、プレイヤーの指示に反応し、スムーズな動きのパターンを作る方法を学びます。すべてを自然に積み重ねていけるように、わかりやすく分解して説明します。

レッスンの終わりには、プレイヤーがヒーローの宇宙船を画面上で飛ばし、敵の船が上空を巡回するようになります。それ以上に、ゲームの動きのシステムを支える基本原則を理解できるようになります。

```mermaid
mindmap
  root((Game Animation))
    Movement Types
      Player Controlled
      Automatic Motion
      Physics Based
      Scripted Paths
    Event Handling
      Keyboard Input
      Mouse Events
      Touch Controls
      Default Prevention
    Game Loop
      Update Logic
      Render Frame
      Clear Canvas
      Frame Rate Control
    Object Management
      Position Updates
      Collision Detection
      Lifecycle Management
      State Tracking
    Communication
      Pub/Sub Pattern
      Event Emitters
      Message Passing
      Loose Coupling
```
  
## レクチャー前のクイズ

[レクチャー前のクイズ](https://ff-quizzes.netlify.app/web/quiz/33)

## ゲームの動きを理解する

ゲームが生き生きとするのは、物が動き始めるときです。そして、基本的に動きが生まれる方法は2つあります：

- **プレイヤーが操作する動き**: キーを押したりマウスをクリックしたりすると、何かが動きます。これはあなたとゲームの世界を直接つなぐものです。
- **自動的な動き**: ゲーム自体が物を動かす場合です。例えば、敵の船が画面を巡回するように動くなど、プレイヤーが何もしなくても動きます。

コンピュータ画面上で物を動かすのは、思ったより簡単です。数学の授業で習ったx座標とy座標を覚えていますか？まさにそれを使います。1610年にガリレオが木星の衛星を追跡したとき、彼は基本的に同じことをしていました。時間をかけて位置をプロットし、動きのパターンを理解していたのです。

画面上で物を動かすのは、フリップブックアニメーションを作るようなものです。以下の3つの簡単なステップを実行する必要があります：

```mermaid
flowchart LR
    A["Frame N"] --> B["Update Positions"]
    B --> C["Clear Canvas"]
    C --> D["Draw Objects"]
    D --> E["Frame N+1"]
    E --> F{Continue?}
    F -->|Yes| B
    F -->|No| G["Game Over"]
    
    subgraph "Animation Cycle"
        H["1. Calculate new positions"]
        I["2. Erase previous frame"]
        J["3. Render new frame"]
    end
    
    style B fill:#e1f5fe
    style C fill:#ffebee
    style D fill:#e8f5e8
```
  
1. **位置を更新する** – オブジェクトの位置を変更する（例えば、右に5ピクセル移動させる）  
2. **古いフレームを消去する** – 画面をクリアして、ゴーストのような跡が残らないようにする  
3. **新しいフレームを描画する** – オブジェクトを新しい位置に配置する  

これを十分に速く行えば、スムーズで自然な動きがプレイヤーに感じられるようになります。

コードで表すと以下のようになります：

```javascript
// Set the hero's location
hero.x += 5;
// Clear the rectangle that hosts the hero
ctx.clearRect(0, 0, canvas.width, canvas.height);
// Redraw the game background and hero
ctx.fillRect(0, 0, canvas.width, canvas.height);
ctx.fillStyle = "black";
ctx.drawImage(heroImg, hero.x, hero.y);
```
  
**このコードが行うこと：**  
- ヒーローのx座標を5ピクセル更新して水平に移動  
- キャンバス全体をクリアして前のフレームを削除  
- 黒い背景色でキャンバスを塗りつぶす  
- ヒーローの画像を新しい位置に再描画  

✅ ヒーローを1秒間に何度も再描画すると、パフォーマンスコストが蓄積する理由を考えられますか？[このパターンの代替案](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Optimizing_canvas)について読んでみましょう。

## キーボードイベントを処理する

ここでは、プレイヤーの入力をゲームのアクションに結びつけます。誰かがスペースキーを押してレーザーを発射したり、矢印キーを押して小惑星を避けたりするとき、ゲームはその入力を検出して反応する必要があります。

キーボードイベントはウィンドウレベルで発生します。つまり、ブラウザ全体がそのキー入力を監視しています。一方、マウスクリックは特定の要素に結びつけることができます（例えば、ボタンをクリックする場合）。宇宙ゲームでは、クラシックなアーケード感をプレイヤーに提供するために、キーボード操作に焦点を当てます。

これは、1800年代の電信技師がモールス信号の入力を意味のあるメッセージに変換しなければならなかった状況を思い起こさせます。私たちも同じように、キー入力をゲームコマンドに変換するのです。

イベントを処理するには、ウィンドウの`addEventListener()`メソッドを使用し、2つの入力パラメータを指定する必要があります。1つ目のパラメータはイベントの名前（例えば`keyup`）、2つ目のパラメータはイベントが発生した結果として呼び出されるべき関数です。

例を以下に示します：

```javascript
window.addEventListener('keyup', (evt) => {
  // evt.key = string representation of the key
  if (evt.key === 'ArrowUp') {
    // do something
  }
});
```
  
**ここで何が起こるかを分解すると：**  
- ウィンドウ全体でキーボードイベントを監視  
- 押されたキーに関する情報を含むイベントオブジェクトをキャプチャ  
- 押されたキーが特定のキー（この場合は上矢印）と一致するかを確認  
- 条件が満たされた場合にコードを実行  

キーイベントでは、押されたキーを確認するためにイベントの2つのプロパティを使用できます：

- `key` - 押されたキーの文字列表現（例：`'ArrowUp'`）  
- `keyCode` - 数値表現（例：`37`）、これは`ArrowLeft`に対応  

✅ キーイベントの操作はゲーム開発以外でも役立ちます。この技術の他の用途を考えられますか？

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant EventSystem
    participant GameLogic
    participant Hero
    
    User->>Browser: Presses ArrowUp key
    Browser->>EventSystem: keydown event
    EventSystem->>EventSystem: preventDefault()
    EventSystem->>GameLogic: emit('KEY_EVENT_UP')
    GameLogic->>Hero: hero.y -= 5
    Hero->>Hero: Update position
    
    Note over Browser,GameLogic: Event flow prevents browser defaults
    Note over GameLogic,Hero: Pub/sub pattern enables clean communication
```
  
### 特殊キーについての注意！

一部のキーにはブラウザの組み込み動作があり、ゲームに干渉する可能性があります。矢印キーはページをスクロールし、スペースキーはページを下にジャンプさせます。これらは、誰かが宇宙船を操縦しようとしているときには望ましくない動作です。

これらのデフォルト動作を防ぎ、ゲームが入力を処理できるようにします。これは、初期のコンピュータプログラマーがシステム割り込みをオーバーライドしてカスタム動作を作成した方法に似ています。以下のように行います：

```javascript
const onKeyDown = function (e) {
  console.log(e.keyCode);
  switch (e.keyCode) {
    case 37:
    case 39:
    case 38:
    case 40: // Arrow keys
    case 32:
      e.preventDefault();
      break; // Space
    default:
      break; // do not block other keys
  }
};

window.addEventListener('keydown', onKeyDown);
```
  
**この防止コードを理解する：**  
- 不要なブラウザ動作を引き起こす可能性のある特定のキーコードを確認  
- 矢印キーやスペースキーのデフォルトブラウザ動作を防止  
- 他のキーは通常通り機能させる  
- ブラウザの組み込み動作を停止するために`e.preventDefault()`を使用  

### 🔄 **教育的チェックイン**  
**イベント処理の理解**: 自動的な動きに進む前に以下を確認してください：  
- ✅ `keydown`と`keyup`イベントの違いを説明できる  
- ✅ デフォルトのブラウザ動作を防ぐ理由を理解している  
- ✅ イベントリスナーがユーザー入力をゲームロジックに結びつける方法を説明できる  
- ✅ ゲームコントロールに干渉する可能性のあるキーを特定できる  

**簡単な自己テスト**: 矢印キーのデフォルト動作を防がなかった場合、何が起こるでしょうか？  
*答え: ブラウザがページをスクロールし、ゲームの動きに干渉する*

**イベントシステムのアーキテクチャ**: 以下を理解しています：  
- **ウィンドウレベルの監視**: ブラウザレベルでイベントをキャプチャ  
- **イベントオブジェクトのプロパティ**: `key`文字列と`keyCode`数値  
- **デフォルトの防止**: 不要なブラウザ動作を停止  
- **条件付きロジック**: 特定のキーの組み合わせに反応  

## ゲームによる動き

次に、プレイヤーの入力なしで動くオブジェクトについて話しましょう。敵の船が画面を横切って進む、弾丸が直線的に飛ぶ、背景の雲が漂うなど。この自律的な動きは、誰も操作していなくてもゲームの世界を生き生きと感じさせます。

JavaScriptの組み込みタイマーを使用して、一定間隔で位置を更新します。この概念は、振り子時計が動作する仕組みに似ています。一定のメカニズムが一貫したタイミングでアクションをトリガーします。以下のように簡単に実現できます：

```javascript
const id = setInterval(() => {
  // Move the enemy on the y axis
  enemy.y += 10;
}, 100);
```
  
**この動きのコードが行うこと：**  
- 100ミリ秒ごとに動作するタイマーを作成  
- 敵のy座標を毎回10ピクセル更新  
- 後で停止できるように間隔IDを保存  
- 敵を画面上で自動的に下方向に移動  

## ゲームループ

すべてを結びつける概念、それがゲームループです。もしゲームが映画だったら、ゲームループは映画のプロジェクターのようなもので、フレームを次々と表示して、すべてがスムーズに動いているように見せます。

すべてのゲームには、このループが裏で動いています。これは、すべてのゲームオブジェクトを更新し、画面を再描画し、このプロセスを継続的に繰り返す関数です。これにより、ヒーロー、すべての敵、飛び回るレーザーなど、ゲームの状態全体を管理します。

この概念は、初期の映画アニメーター、例えばウォルト・ディズニーがキャラクターをフレームごとに再描画して動きの錯覚を作り出した方法を思い起こさせます。私たちは鉛筆ではなくコードで同じことをしています。

ゲームループが典型的にどのように見えるか、コードで表すと以下のようになります：

```mermaid
flowchart TD
    A["Start Game Loop"] --> B["Clear Canvas"]
    B --> C["Fill Background"]
    C --> D["Update Game Objects"]
    D --> E["Draw Hero"]
    E --> F["Draw Enemies"]
    F --> G["Draw UI Elements"]
    G --> H["Wait for Next Frame"]
    H --> I{Game Running?}
    I -->|Yes| B
    I -->|No| J["End Game"]
    
    subgraph "Frame Rate Control"
        K["60 FPS = 16.67ms"]
        L["30 FPS = 33.33ms"]
        M["10 FPS = 100ms"]
    end
    
    style B fill:#ffebee
    style D fill:#e1f5fe
    style E fill:#e8f5e8
    style F fill:#e8f5e8
```
  
```javascript
const gameLoopId = setInterval(() => {
  function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "black";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    drawHero();
    drawEnemies();
    drawStaticObjects();
  }
  gameLoop();
}, 200);
```
  
**ゲームループの構造を理解する：**  
- 前のフレームを削除するためにキャンバス全体をクリア  
- 背景を単色で塗りつぶす  
- 現在の位置にあるすべてのゲームオブジェクトを描画  
- スムーズなアニメーションを作るためにこのプロセスを200ミリ秒ごとに繰り返す  
- フレームレートを管理するために間隔タイミングを制御  

## 宇宙ゲームの続き

これから、以前に作成した静的なシーンに動きを追加します。スクリーンショットからインタラクティブな体験に変えていきます。各部分が次の部分に自然に積み重なるように、ステップバイステップで進めます。

前回のレッスンで作成したコードを取得するか、必要であれば[Part II- starter](../../../../6-space-game/3-moving-elements-around/your-work)フォルダのコードから始めてください。

**今日作るもの：**  
- **ヒーローの操作**: 矢印キーで宇宙船を画面上で操縦  
- **敵の動き**: エイリアンの船が進行を開始  

これらの機能を実装していきましょう。

## 推奨ステップ

`your-work`サブフォルダに作成されたファイルを見つけてください。以下が含まれているはずです：

```bash
-| assets
  -| enemyShip.png
  -| player.png
-| index.html
-| app.js
-| package.json
```
  
プロジェクトを`your-work`フォルダで開始するには、以下を入力してください：

```bash
cd your-work
npm start
```
  
**このコマンドが行うこと：**  
- プロジェクトディレクトリに移動  
- アドレス`http://localhost:5000`でHTTPサーバーを開始  
- ゲームファイルを提供し、ブラウザでテストできるようにする  

上記のコマンドでアドレス`http://localhost:5000`でHTTPサーバーが開始されます。ブラウザを開いてそのアドレスを入力してください。現在はヒーローとすべての敵が表示されるはずですが、まだ動いていません！

### コードを追加する

1. **専用オブジェクトを追加**: `hero`、`enemy`、`game object`を作成し、それぞれに`x`と`y`プロパティを持たせます。（[継承または構成](../README.md)の部分を思い出してください）

   *ヒント* `game object`は`x`と`y`を持ち、キャンバスに自分自身を描画する能力を持つべきです。

   > **Tip**: 以下のようにコンストラクタを定義した新しい`GameObject`クラスを追加し、キャンバスに描画してください：

    ```javascript
    class GameObject {
      constructor(x, y) {
        this.x = x;
        this.y = y;
        this.dead = false;
        this.type = "";
        this.width = 0;
        this.height = 0;
        this.img = undefined;
      }
    
      draw(ctx) {
        ctx.drawImage(this.img, this.x, this.y, this.width, this.height);
      }
    }
    ```
  
    **この基本クラスを理解する：**  
    - すべてのゲームオブジェクトが共有する共通プロパティ（位置、サイズ、画像）を定義  
    - オブジェクトが削除されるべきかどうかを追跡するための`dead`フラグを含む  
    - キャンバス上でオブジェクトを描画する`draw()`メソッドを提供  
    - 子クラスがオーバーライドできるすべてのプロパティにデフォルト値を設定  

    ```mermaid
    classDiagram
        class GameObject {
            +x: number
            +y: number
            +dead: boolean
            +type: string
            +width: number
            +height: number
            +img: Image
            +draw(ctx)
        }
        
        class Hero {
            +speed: number
            +type: "Hero"
            +width: 98
            +height: 75
        }
        
        class Enemy {
            +type: "Enemy"
            +width: 98
            +height: 50
            +setInterval()
        }
        
        GameObject <|-- Hero
        GameObject <|-- Enemy
        
        class EventEmitter {
            +listeners: object
            +on(message, listener)
            +emit(message, payload)
        }
    ```
  
    次に、この`GameObject`を拡張して`Hero`と`Enemy`を作成します：

    ```javascript
    class Hero extends GameObject {
      constructor(x, y) {
        super(x, y);
        this.width = 98;
        this.height = 75;
        this.type = "Hero";
        this.speed = 5;
      }
    }
    ```
  
    ```javascript
    class Enemy extends GameObject {
      constructor(x, y) {
        super(x, y);
        this.width = 98;
        this.height = 50;
        this.type = "Enemy";
        const id = setInterval(() => {
          if (this.y < canvas.height - this.height) {
            this.y += 5;
          } else {
            console.log('Stopped at', this.y);
            clearInterval(id);
          }
        }, 300);
      }
    }
    ```
  
    **これらのクラスの重要な概念：**  
    - `extends`キーワードを使用して`GameObject`を継承  
    - `super(x, y)`を使用して親コンストラクタを呼び出す  
    - 各オブジェクトタイプに特定の寸法とプロパティを設定  
    - `setInterval()`を使用して敵の自動移動を実装  

2. **キーイベントハンドラを追加**: ヒーローを上下左右に移動させるキー操作を処理します。

   *覚えておいてください* これはデカルト座標系で、左上が`0,0`です。また、*デフォルト動作を停止する*コードを追加することを忘れないでください。

   > **Tip**: `onKeyDown`関数を作成し、ウィンドウにアタッチしてください：

   ```javascript
   const onKeyDown = function (e) {
     console.log(e.keyCode);
     // Add the code from the lesson above to stop default behavior
     switch (e.keyCode) {
       case 37:
       case 39:
       case 38:
       case 40: // Arrow keys
       case 32:
         e.preventDefault();
         break; // Space
       default:
         break; // do not block other keys
     }
   };

   window.addEventListener("keydown", onKeyDown);
   ```
  
   **このイベントハンドラが行うこと：**  
   - ウィンドウ全体でkeydownイベントを監視  
   - 押されたキーコードをログに記録し、どのキーが押されているかをデバッグ  
   - 矢印キーやスペースキーのデフォルトブラウザ動作を防止  
   - 他のキーは通常通り機能させる  

   この時点でブラウザのコンソールを確認し、キー入力がログに記録されているのを確認してください。

3. **[Pub sub pattern](../README.md)を実装**: 残りの部分を進める際にコードを整理するために役立ちます。

   パブリッシュ-サブスクライブパターンは、イベント検出とイベント処理を分離することでコードを整理します。これにより、コードがよりモジュール化され、保守が容易になります。

   最後の部分を行うには、以下を実行します：

   1. **ウィンドウにイベントリスナーを追加**:

       ```javascript
       window.addEventListener("keyup", (evt) => {
         if (evt.key === "ArrowUp") {
           eventEmitter.emit(Messages.KEY_EVENT_UP);
         } else if (evt.key === "ArrowDown") {
           eventEmitter.emit(Messages.KEY_EVENT_DOWN);
         } else if (evt.key === "ArrowLeft") {
           eventEmitter.emit(Messages.KEY_EVENT_LEFT);
         } else if (evt.key === "ArrowRight") {
           eventEmitter.emit(Messages.KEY_EVENT_RIGHT);
         }
       });
       ```
  
   **このイベントシステムが行うこと：**  
   - キーボード入力を検出し、それをカスタムゲームイベントに変換  
   - 入力検出をゲームロジックから分離  
   - 後でコントロールを変更してもゲームコードに影響を与えない  
   - 同じ
- **配列を初期化**して、すべてのゲームオブジェクトを保持する

4. **ゲームを初期化する**

       ```javascript
       function initGame() {
         gameObjects = [];
         createEnemies();
         createHero();
       
         eventEmitter.on(Messages.KEY_EVENT_UP, () => {
           hero.y -= 5;
         });
       
         eventEmitter.on(Messages.KEY_EVENT_DOWN, () => {
           hero.y += 5;
         });
       
         eventEmitter.on(Messages.KEY_EVENT_LEFT, () => {
           hero.x -= 5;
         });
       
4. **ゲームループを設定する**

`window.onload`関数をリファクタリングして、ゲームを初期化し、適切な間隔でゲームループを設定します。また、レーザービームを追加します:

    ```javascript
    window.onload = async () => {
      canvas = document.getElementById("canvas");
      ctx = canvas.getContext("2d");
      heroImg = await loadTexture("assets/player.png");
      enemyImg = await loadTexture("assets/enemyShip.png");
      laserImg = await loadTexture("assets/laserRed.png");
    
      initGame();
      const gameLoopId = setInterval(() => {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "black";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        drawGameObjects(ctx);
      }, 100);
    };
    ```

**ゲームセットアップの理解:**
- ページが完全に読み込まれるのを**待機**
- キャンバス要素とその2Dレンダリングコンテキストを**取得**
- `await`を使用してすべての画像アセットを非同期で**読み込む**
- 100ms間隔（10FPS）でゲームループを**開始**
- 各フレームで画面全体を**クリア**して再描画

5. **敵を一定間隔で移動させるコードを追加**

`createEnemies()`関数をリファクタリングして、敵を作成し、新しいgameObjectsクラスに追加します:

    ```javascript
    function createEnemies() {
      const MONSTER_TOTAL = 5;
      const MONSTER_WIDTH = MONSTER_TOTAL * 98;
      const START_X = (canvas.width - MONSTER_WIDTH) / 2;
      const STOP_X = START_X + MONSTER_WIDTH;
    
      for (let x = START_X; x < STOP_X; x += 98) {
        for (let y = 0; y < 50 * 5; y += 50) {
          const enemy = new Enemy(x, y);
          enemy.img = enemyImg;
          gameObjects.push(enemy);
        }
      }
    }
    ```

**敵の作成が行うこと:**
- 敵を画面の中央に配置するための位置を**計算**
- ネストされたループを使用して敵のグリッドを**作成**
- 各敵オブジェクトに敵の画像を**割り当て**
- 各敵をグローバルなゲームオブジェクト配列に**追加**

そして、ヒーローに対して同様のプロセスを行う`createHero()`関数を追加します。

    ```javascript
    function createHero() {
      hero = new Hero(
        canvas.width / 2 - 45,
        canvas.height - canvas.height / 4
      );
      hero.img = heroImg;
      gameObjects.push(hero);
    }
    ```

**ヒーローの作成が行うこと:**
- ヒーローを画面の下部中央に**配置**
- ヒーローの画像をヒーローオブジェクトに**割り当て**
- ヒーローを描画のためにゲームオブジェクト配列に**追加**

最後に、描画を開始するための`drawGameObjects()`関数を追加します:

    ```javascript
    function drawGameObjects(ctx) {
      gameObjects.forEach(go => go.draw(ctx));
    }
    ```

**描画関数の理解:**
- 配列内のすべてのゲームオブジェクトを**反復処理**
- 各オブジェクトの`draw()`メソッドを**呼び出し**
- オブジェクトが自分自身を描画できるようにキャンバスコンテキストを**渡す**

### 🔄 **教育的チェックイン**
**ゲームシステムの完全な理解**: アーキテクチャ全体の習得を確認してください:
- ✅ HeroとEnemyが共通のGameObjectプロパティを共有できるのはなぜか？
- ✅ pub/subパターンがコードの保守性を向上させる理由は？
- ✅ ゲームループがスムーズなアニメーションを作成する上で果たす役割は？
- ✅ イベントリスナーがユーザー入力をゲームオブジェクトの動作に接続する方法は？

**システム統合**: あなたのゲームは以下を示しています:
- **オブジェクト指向設計**: 基底クラスと特化した継承
- **イベント駆動型アーキテクチャ**: pub/subパターンによる疎結合
- **アニメーションフレームワーク**: 一貫したフレーム更新を伴うゲームループ
- **入力処理**: キーボードイベントとデフォルトの防止
- **アセット管理**: 画像の読み込みとスプライト描画

**プロフェッショナルなパターン**: 以下を実装しました:
- **関心の分離**: 入力、ロジック、描画の分離
- **ポリモーフィズム**: すべてのゲームオブジェクトが共通の描画インターフェースを共有
- **メッセージパッシング**: コンポーネント間のクリーンな通信
- **リソース管理**: 効率的なスプライトとアニメーション処理

敵がヒーローの宇宙船に向かって進み始めるはずです！
}
}
    ```
    
    and add a `createHero()` function to do a similar process for the hero.
    
    ```javascript
    function createHero() {
      hero = new Hero(
        canvas.width / 2 - 45,
        canvas.height - canvas.height / 4
      );
      hero.img = heroImg;
      gameObjects.push(hero);
    }
    ```

最後に、描画を開始するための`drawGameObjects()`関数を追加します:

    ```javascript
    function drawGameObjects(ctx) {
      gameObjects.forEach(go => go.draw(ctx));
    }
    ```

敵がヒーローの宇宙船に向かって進み始めるはずです！

---

## GitHub Copilot Agent Challenge 🚀

ゲームの完成度をさらに高めるためのチャレンジです: 境界線とスムーズな操作を追加しましょう。現在、ヒーローは画面外に飛び出すことができ、動きがぎこちないかもしれません。

**ミッション:** 宇宙船の操作をよりリアルに感じられるように、画面の境界線を設定し、滑らかな動きを実現してください。プレイヤーが矢印キーを押し続けると、船が連続的に滑るように動き、離すと止まるようにします。また、画面の境界に到達した際に視覚的なフィードバックを追加することを検討してください。例えば、プレイエリアの端を示す微妙なエフェクトなど。

[agent modeについて詳しくはこちら](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)。

## 🚀 チャレンジ

プロジェクトが大きくなるにつれて、コードの整理がますます重要になります。関数、変数、クラスが混在しているファイルが混雑していることに気づいたかもしれません。これは、アポロミッションのコードを整理するエンジニアが、複数のチームが同時に作業できるように明確で保守可能なシステムを作成する必要があった状況を思い出させます。

**ミッション:**
ソフトウェアアーキテクトのように考えてください。6か月後に自分（またはチームメイト）がコードの内容を理解できるようにするにはどうすればよいでしょうか？今のところすべてが1つのファイルに収まっているとしても、より良い整理をすることができます:

- **関連する関数をグループ化**し、明確なコメントヘッダーを追加
- **関心の分離** - ゲームロジックと描画を分離
- **一貫した命名規則**を変数や関数に適用
- **モジュール**や名前空間を作成してゲームの異なる側面を整理
- **ドキュメントを追加**して各主要セクションの目的を説明

**振り返りの質問:**
- 再びコードを見たときに最も理解しにくい部分はどこですか？
- 他の人がコードに貢献しやすくするためにどのように整理できますか？
- パワーアップや異なる敵タイプなどの新しい機能を追加したい場合、どうなりますか？

## ポスト講義クイズ

[ポスト講義クイズ](https://ff-quizzes.netlify.app/web/quiz/34)

## 復習と自己学習

ゼロからすべてを構築してきましたが、これは学習には素晴らしいことです。ただし、ここで少し秘密を教えます – JavaScriptには、あなたが取り組んでいる多くの作業を処理できる素晴らしいフレームワークがいくつかあります。これまで学んだ基本に自信が持てたら、[利用可能なものを探索する](https://github.com/collections/javascript-game-engines)価値があります。

フレームワークは、すべてのツールを手作りするのではなく、よく整備されたツールボックスを持つようなものです。コード整理の課題を解決するだけでなく、数週間かかる機能を提供してくれます。

**探索する価値のあること:**
- ゲームエンジンがコードを整理する方法 – その巧妙なパターンに驚くでしょう
- キャンバスゲームをスムーズに動作させるためのパフォーマンスのコツ  
- コードをよりクリーンで保守可能にするモダンなJavaScript機能
- ゲームオブジェクトとその関係を管理するさまざまなアプローチ

## 🎯 ゲームアニメーション習得タイムライン

```mermaid
timeline
    title Game Animation & Interaction Learning Progression
    
    section Movement Fundamentals (20 minutes)
        Animation Principles: Frame-based animation
                            : Position updates
                            : Coordinate systems
                            : Smooth movement
        
    section Event Systems (25 minutes)
        User Input: Keyboard event handling
                  : Default behavior prevention
                  : Event object properties
                  : Window-level listening
        
    section Game Architecture (30 minutes)
        Object Design: Inheritance patterns
                     : Base class creation
                     : Specialized behaviors
                     : Polymorphic interfaces
        
    section Communication Patterns (35 minutes)
        Pub/Sub Implementation: Event emitters
                              : Message constants
                              : Loose coupling
                              : System integration
        
    section Game Loop Mastery (40 minutes)
        Real-time Systems: Frame rate control
                         : Update/render cycle
                         : State management
                         : Performance optimization
        
    section Advanced Techniques (45 minutes)
        Professional Features: Collision detection
                             : Physics simulation
                             : State machines
                             : Component systems
        
    section Game Engine Concepts (1 week)
        Framework Understanding: Entity-component systems
                               : Scene graphs
                               : Asset pipelines
                               : Performance profiling
        
    section Production Skills (1 month)
        Professional Development: Code organization
                                : Team collaboration
                                : Testing strategies
                                : Deployment optimization
```

### 🛠️ ゲーム開発ツールキットのまとめ

このレッスンを完了した後、以下を習得しました:
- **アニメーションの原則**: フレームベースの動きとスムーズな遷移
- **イベント駆動型プログラミング**: 適切なイベント管理を伴うキーボード入力処理
- **オブジェクト指向設計**: 継承階層とポリモーフィックインターフェース
- **通信パターン**: 保守可能なコードのためのpub/subアーキテクチャ
- **ゲームループアーキテクチャ**: リアルタイムの更新と描画サイクル
- **入力システム**: デフォルト動作防止を伴うユーザーコントロールマッピング
- **アセット管理**: スプライトの読み込みと効率的な描画技術

### ⚡ **次の5分でできること**
- [ ] ブラウザコンソールを開き、`addEventListener('keydown', console.log)`を試してキーボードイベントを確認
- [ ] シンプルなdiv要素を作成し、矢印キーで移動させる
- [ ] `setInterval`を使って連続的な動きを作成
- [ ] `event.preventDefault()`を使ってデフォルト動作を防止する実験

### 🎯 **この1時間で達成できること**
- [ ] ポストレッスンクイズを完了し、イベント駆動型プログラミングを理解
- [ ] 完全なキーボードコントロールを備えた移動するヒーロー宇宙船を構築
- [ ] スムーズな敵の動きパターンを実装
- [ ] ゲームオブジェクトが画面外に出ないように境界を追加
- [ ] ゲームオブジェクト間の基本的な衝突検出を作成

### 📅 **1週間のアニメーション旅**
- [ ] 洗練された動きとインタラクションを備えた完全な宇宙ゲームを完成
- [ ] 曲線、加速、物理などの高度な動きパターンを追加
- [ ] スムーズな遷移とイージング関数を実装
- [ ] パーティクルエフェクトや視覚的フィードバックシステムを作成
- [ ] ゲームパフォーマンスを最適化してスムーズな60fpsゲームプレイを実現
- [ ] モバイルタッチコントロールとレスポンシブデザインを追加

### 🌟 **1か月間のインタラクティブ開発**
- [ ] 高度なアニメーションシステムを備えた複雑なインタラクティブアプリケーションを構築
- [ ] GSAPなどのアニメーションライブラリを学ぶ、または独自のアニメーションエンジンを作成
- [ ] オープンソースのゲーム開発やアニメーションプロジェクトに貢献
- [ ] グラフィックス集約型アプリケーションのパフォーマンス最適化を習得
- [ ] ゲーム開発とアニメーションに関する教育コンテンツを作成
- [ ] 高度なインタラクティブプログラミングスキルを展示するポートフォリオを構築

**実世界での応用**: ゲームアニメーションスキルは以下に直接適用できます:
- **インタラクティブWebアプリケーション**: ダイナミックなダッシュボードやリアルタイムインターフェース
- **データビジュアライゼーション**: アニメーションチャートやインタラクティブグラフィックス
- **教育ソフトウェア**: インタラクティブなシミュレーションや学習ツール
- **モバイル開発**: タッチベースのゲームやジェスチャー操作
- **デスクトップアプリケーション**: スムーズなアニメーションを備えたElectronアプリ
- **Webアニメーション**: CSSやJavaScriptアニメーションライブラリ

**習得したプロフェッショナルスキル**: あなたは以下を実現できます:
- **イベント駆動型システムを設計**し、複雑さに対応できるスケールを実現
- **数学的原理を使用してスムーズなアニメーションを実装**
- **ブラウザの開発者ツールを使用して複雑なインタラクションシステムをデバッグ**
- **さまざまなデバイスやブラウザに対応したゲームパフォーマンスを最適化**
- **実績のあるパターンを使用して保守可能なコード構造を設計**

**ゲーム開発の概念を習得**:
- **フレームレート管理**: FPSとタイミング制御の理解
- **入力処理**: クロスプラットフォームのキーボードとイベントシステム
- **オブジェクトライフサイクル**: 作成、更新、破棄のパターン
- **状態同期**: フレーム間でゲーム状態を一貫性を保つ
- **イベントアーキテクチャ**: ゲームシステム間の疎結合通信

**次のステップ**: 衝突検出、スコアリングシステム、効果音を追加するか、PhaserやThree.jsのような最新のゲームフレームワークを探索する準備ができました！

🌟 **達成解除**: プロフェッショナルなアーキテクチャパターンを備えた完全なインタラクティブゲームシステムを構築しました！

## 課題

[コードにコメントを追加する](assignment.md)

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてご参照ください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤認について、当社は一切の責任を負いません。