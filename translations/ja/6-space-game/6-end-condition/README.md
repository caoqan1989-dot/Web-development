<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "a4b78043f4d64bf3ee24e0689b8b391d",
  "translation_date": "2025-10-30T23:43:47+00:00",
  "source_file": "6-space-game/6-end-condition/README.md",
  "language_code": "ja"
}
-->
# 宇宙ゲームを作ろう パート6: 終了と再スタート

```mermaid
journey
    title Your Game Completion Journey
    section End Conditions
      Define win/lose states: 3: Student
      Implement condition checking: 4: Student
      Handle state transitions: 4: Student
    section Player Experience
      Design feedback systems: 4: Student
      Create restart mechanics: 5: Student
      Polish user interface: 5: Student
    section System Integration
      Manage game lifecycle: 5: Student
      Handle memory cleanup: 5: Student
      Create complete experience: 5: Student
```

素晴らしいゲームには、明確な終了条件とスムーズな再スタートの仕組みが必要です。これまでに移動、戦闘、スコアリングを備えた印象的な宇宙ゲームを作り上げてきましたが、今回はゲームを完成させるための最後のピースを追加します。

現在のゲームは、1977年にNASAが打ち上げたボイジャー探査機のように、何十年も宇宙を旅し続けるように無限に動作します。宇宙探査ではそれで問題ありませんが、ゲームには満足感を与えるための明確な終点が必要です。

今日は、適切な勝敗条件と再スタートの仕組みを実装します。このレッスンが終わる頃には、プレイヤーがクリアして再プレイできる、完成度の高いゲームが出来上がるでしょう。これは、メディアを定義したクラシックなアーケードゲームのようなものです。

```mermaid
mindmap
  root((Game Completion))
    End Conditions
      Victory States
      Defeat Conditions
      Progress Tracking
      State Validation
    Player Feedback
      Visual Messages
      Color Psychology
      Clear Communication
      Emotional Response
    State Management
      Game Loop Control
      Memory Cleanup
      Object Lifecycle
      Event Handling
    Restart Systems
      Input Handling
      State Reset
      Fresh Initialization
      User Experience
    Polish Elements
      Message Display
      Smooth Transitions
      Error Prevention
      Accessibility
```

## 講義前のクイズ

[講義前のクイズ](https://ff-quizzes.netlify.app/web/quiz/39)

## ゲーム終了条件の理解

ゲームはいつ終わるべきでしょうか？この基本的な問いは、初期のアーケード時代からゲームデザインを形作ってきました。例えば、パックマンはゴーストに捕まるか、すべてのドットをクリアすると終了します。一方、スペースインベーダーはエイリアンが画面下部に到達するか、すべてを倒すと終了します。

ゲームクリエイターとして、あなたが勝利と敗北の条件を定義します。私たちの宇宙ゲームでは、以下のようなプレイを盛り上げるための実績あるアプローチを採用します：

```mermaid
flowchart TD
    A["🎮 Game Start"] --> B{"Check Conditions"}
    
    B --> C["Enemy Count"]
    B --> D["Hero Lives"]
    B --> E["Score Threshold"]
    B --> F["Level Progress"]
    
    C --> C1{"Enemies = 0?"}
    D --> D1{"Lives = 0?"}
    E --> E1{"Score ≥ Target?"}
    F --> F1{"Objectives Complete?"}
    
    C1 -->|Yes| G["🏆 Victory"]
    D1 -->|Yes| H["💀 Defeat"]
    E1 -->|Yes| G
    F1 -->|Yes| G
    
    C1 -->|No| B
    D1 -->|No| B
    E1 -->|No| B
    F1 -->|No| B
    
    G --> I["🔄 Restart Option"]
    H --> I
    
    style G fill:#e8f5e8
    style H fill:#ffebee
    style I fill:#e3f2fd
```

- **`N` 敵の船を破壊する**: ゲームを異なるレベルに分ける場合、レベルをクリアするために `N` 隻の敵船を破壊する必要があることがよくあります。
- **自分の船が破壊される**: 自分の船が破壊されるとゲームオーバーになるゲームもあります。もう一つの一般的なアプローチは「ライフ」の概念を導入することです。自分の船が破壊されるたびにライフが減り、すべてのライフを失うとゲームオーバーになります。
- **`N` ポイントを獲得する**: ポイントを集めることが終了条件になることもあります。ポイントの獲得方法は自由ですが、敵船を破壊したり、破壊されたアイテムを収集したりすることでポイントを割り当てるのが一般的です。
- **レベルをクリアする**: これには、`X` 隻の敵船を破壊する、`Y` ポイントを集める、または特定のアイテムを収集するなど、いくつかの条件が含まれる場合があります。

## ゲーム再スタート機能の実装

良いゲームはスムーズな再スタートの仕組みを通じてリプレイ性を促進します。プレイヤーがゲームをクリアしたり敗北したりすると、すぐに再挑戦したいと思うことがよくあります。スコアを更新したり、パフォーマンスを向上させたりするためです。

```mermaid
stateDiagram-v2
    [*] --> Playing: Game Start
    Playing --> Victory: All enemies destroyed
    Playing --> Defeat: Lives = 0
    
    Victory --> MessageDisplay: Show win message
    Defeat --> MessageDisplay: Show lose message
    
    MessageDisplay --> WaitingRestart: Press Enter prompt
    WaitingRestart --> Resetting: Enter key pressed
    
    Resetting --> CleanupMemory: Clear intervals
    CleanupMemory --> ClearEvents: Remove listeners
    ClearEvents --> InitializeGame: Fresh start
    InitializeGame --> Playing: New game begins
    
    note right of MessageDisplay
        Color-coded feedback:
        Green = Victory
        Red = Defeat
    end note
    
    note right of Resetting
        Complete state reset
        prevents memory leaks
    end note
```

テトリスはその完璧な例です。ブロックが画面上部に到達すると、複雑なメニューを操作することなくすぐに新しいゲームを開始できます。私たちも同様の再スタートシステムを構築し、ゲームの状態をきれいにリセットして、プレイヤーがすぐにアクションに戻れるようにします。

✅ **振り返り**: あなたがプレイしたゲームについて考えてみてください。それらはどのような条件で終了し、どのように再スタートを促されましたか？スムーズな再スタート体験とイライラする体験の違いは何でしょうか？

## 今日作るもの

プロジェクトを完成したゲーム体験に変えるための最終的な機能を実装します。これらの要素は、完成度の高いゲームと基本的なプロトタイプを区別するものです。

**今日追加する内容は以下の通りです:**

1. **勝利条件**: 敵を全滅させて、適切なお祝いをゲット！（その価値はあります！）
2. **敗北条件**: ライフを使い果たして、敗北画面を迎える
3. **再スタートの仕組み**: Enterキーを押してすぐに再挑戦 - 一度のゲームでは物足りない！
4. **状態管理**: 毎回リセットされた状態 - 前回のゲームからの残りの敵や奇妙なバグはなし

## 準備を始めよう

開発環境を準備しましょう。前回のレッスンで作成した宇宙ゲームのファイルをすべて用意してください。

**プロジェクトは以下のような構成になっているはずです:**

```bash
-| assets
  -| enemyShip.png
  -| player.png
  -| laserRed.png
  -| life.png
-| index.html
-| app.js
-| package.json
```

**開発サーバーを起動する:**

```bash
cd your-work
npm start
```

**このコマンドは以下を行います:**
- `http://localhost:5000` でローカルサーバーを実行
- ファイルを正しく提供
- 変更を加えると自動的にリフレッシュ

ブラウザで `http://localhost:5000` を開き、ゲームが正常に動作していることを確認してください。移動、射撃、敵とのインタラクションができるはずです。確認が取れたら、実装を進めましょう。

> 💡 **プロのヒント**: Visual Studio Codeで警告を回避するために、`gameLoopId` をファイルの最上部で `let gameLoopId;` として宣言し、`window.onload` 関数内で宣言しないようにしましょう。これは、最新のJavaScript変数宣言のベストプラクティスに従っています。

```mermaid
flowchart TD
    A["1. Condition Tracking"] --> B["2. Event Handlers"]
    B --> C["3. Message Constants"]
    C --> D["4. Restart Controls"]
    D --> E["5. Message Display"]
    E --> F["6. Reset System"]
    
    G["isHeroDead()\nisEnemiesDead()"] --> A
    H["Collision Events\nEnd Game Events"] --> B
    I["GAME_END_WIN\nGAME_END_LOSS"] --> C
    J["Enter Key\nRestart Trigger"] --> D
    K["Victory/Defeat\nColor-coded Text"] --> E
    L["State Cleanup\nFresh Initialization"] --> F
    
    F --> M["🎮 Complete Game"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
    style M fill:#e1f5fe
```

## 実装手順

### ステップ1: 終了条件を追跡する関数を作成

ゲームが終了すべきタイミングを監視する関数が必要です。国際宇宙ステーションのセンサーが重要なシステムを常に監視しているように、これらの関数はゲームの状態を継続的にチェックします。

```javascript
function isHeroDead() {
  return hero.life <= 0;
}

function isEnemiesDead() {
  const enemies = gameObjects.filter((go) => go.type === "Enemy" && !go.dead);
  return enemies.length === 0;
}
```

**内部で何が起きているか:**
- **チェック**: ヒーローがライフを使い果たしていないか（痛い！）
- **カウント**: まだ生き残っている敵の数
- **返却**: 戦場が敵からクリアされたら `true` を返す
- **シンプルな論理**: true/false ロジックを使用してわかりやすく
- **フィルタリング**: すべてのゲームオブジェクトを通じて生存者を見つける

### ステップ2: 終了条件のイベントハンドラーを更新

これらの条件チェックをゲームのイベントシステムに接続します。衝突が発生するたびに、ゲームは終了条件を引き起こすかどうかを評価します。これにより、重要なゲームイベントに対する即時フィードバックが得られます。

```mermaid
sequenceDiagram
    participant Collision
    participant GameLogic
    participant Conditions
    participant EventSystem
    participant Display
    
    Collision->>GameLogic: Laser hits enemy
    GameLogic->>GameLogic: Destroy objects
    GameLogic->>Conditions: Check isEnemiesDead()
    
    alt All enemies defeated
        Conditions->>EventSystem: Emit GAME_END_WIN
        EventSystem->>Display: Show victory message
    else Enemies remain
        Conditions->>GameLogic: Continue game
    end
    
    Collision->>GameLogic: Enemy hits hero
    GameLogic->>GameLogic: Decrease lives
    GameLogic->>Conditions: Check isHeroDead()
    
    alt Lives = 0
        Conditions->>EventSystem: Emit GAME_END_LOSS
        EventSystem->>Display: Show defeat message
    else Lives remain
        GameLogic->>Conditions: Check isEnemiesDead()
        alt All enemies defeated
            Conditions->>EventSystem: Emit GAME_END_WIN
        end
    end
```

```javascript
eventEmitter.on(Messages.COLLISION_ENEMY_LASER, (_, { first, second }) => {
    first.dead = true;
    second.dead = true;
    hero.incrementPoints();

    if (isEnemiesDead()) {
      eventEmitter.emit(Messages.GAME_END_WIN);
    }
});

eventEmitter.on(Messages.COLLISION_ENEMY_HERO, (_, { enemy }) => {
    enemy.dead = true;
    hero.decrementLife();
    if (isHeroDead())  {
      eventEmitter.emit(Messages.GAME_END_LOSS);
      return; // loss before victory
    }
    if (isEnemiesDead()) {
      eventEmitter.emit(Messages.GAME_END_WIN);
    }
});

eventEmitter.on(Messages.GAME_END_WIN, () => {
    endGame(true);
});
  
eventEmitter.on(Messages.GAME_END_LOSS, () => {
  endGame(false);
});
```

**ここで何が起きているか:**
- **レーザーが敵に当たる**: 両方が消え、ポイントを獲得し、勝利したかどうかをチェック
- **敵が自分に当たる**: ライフを失い、まだ生きているかどうかをチェック
- **スマートな順序**: まず敗北をチェック（誰も勝って負けるのを同時に望んでいません！）
- **即時反応**: 重要なことが起きたらすぐにゲームがそれを認識

### ステップ3: 新しいメッセージ定数を追加

`Messages` 定数オブジェクトに新しいメッセージタイプを追加する必要があります。これらの定数は一貫性を維持し、イベントシステムでのタイプミスを防ぎます。

```javascript
GAME_END_LOSS: "GAME_END_LOSS",
GAME_END_WIN: "GAME_END_WIN",
```

**上記で行ったこと:**
- **追加**: 一貫性を維持するためのゲーム終了イベントの定数
- **使用**: イベントの目的を明確に示す記述的な名前
- **従う**: メッセージタイプの既存の命名規則

### ステップ4: 再スタートの操作を実装

プレイヤーがゲームを再スタートできるようにするキーボード操作を追加します。Enterキーは、アクションの確認や新しいゲームの開始に一般的に使用されるため、自然な選択肢です。

**既存のkeydownイベントリスナーにEnterキー検出を追加:**

```javascript
else if(evt.key === "Enter") {
   eventEmitter.emit(Messages.KEY_EVENT_ENTER);
}
```

**新しいメッセージ定数を追加:**

```javascript
KEY_EVENT_ENTER: "KEY_EVENT_ENTER",
```

**知っておくべきこと:**
- **既存のキーボードイベント処理システムを拡張**
- **Enterキーを再スタートトリガーとして使用し、直感的なユーザー体験を提供**
- **カスタムイベントを発行し、ゲームの他の部分がそれをリッスンできるようにする**
- **他のキーボード操作と同じパターンを維持**

### ステップ5: メッセージ表示システムを作成

ゲームはプレイヤーに結果を明確に伝える必要があります。勝利と敗北の状態を色分けされたテキストで表示するメッセージシステムを作成します。これは、初期のコンピュータシステムのターミナルインターフェースに似ており、緑が成功を示し、赤がエラーを示していました。

**`displayMessage()` 関数を作成:**

```javascript
function displayMessage(message, color = "red") {
  ctx.font = "30px Arial";
  ctx.fillStyle = color;
  ctx.textAlign = "center";
  ctx.fillText(message, canvas.width / 2, canvas.height / 2);
}
```

**ステップごとの説明:**
- **フォントサイズとフォントファミリーを設定**して、読みやすいテキストを表示
- **色パラメータを適用**し、警告にはデフォルトで「赤」を使用
- **キャンバス上でテキストを水平・垂直に中央揃え**
- **柔軟な色オプションのためにモダンなJavaScriptのデフォルトパラメータを使用**
- **キャンバス2Dコンテキストを活用**して直接テキストをレンダリング

**`endGame()` 関数を作成:**

```javascript
function endGame(win) {
  clearInterval(gameLoopId);

  // Set a delay to ensure any pending renders complete
  setTimeout(() => {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "black";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    if (win) {
      displayMessage(
        "Victory!!! Pew Pew... - Press [Enter] to start a new game Captain Pew Pew",
        "green"
      );
    } else {
      displayMessage(
        "You died !!! Press [Enter] to start a new game Captain Pew Pew"
      );
    }
  }, 200)  
}
```

**この関数が行うこと:**
- **すべてを停止** - 船やレーザーはもう動かない
- **短いポーズを取る**（200ms） - 最後のフレームが描画されるのを待つ
- **画面を完全に消去し、黒で塗りつぶす** - 劇的な効果を演出
- **勝者と敗者に異なるメッセージを表示**
- **ニュースを色分け** - 良いニュースは緑、悪いニュースは...まあ赤
- **プレイヤーに再挑戦方法を明確に伝える**

### 🔄 **教育的チェックイン**
**ゲーム状態管理**: リセット機能を実装する前に、以下を理解してください:
- ✅ 終了条件が明確なゲームプレイ目標をどのように作るか
- ✅ 視覚的フィードバックがプレイヤーの理解にとってなぜ重要か
- ✅ 適切なクリーンアップがメモリリークを防ぐ重要性
- ✅ イベント駆動型アーキテクチャがどのように状態遷移をスムーズにするか

**簡単な自己テスト**: リセット時にイベントリスナーをクリアしなかった場合、何が起こるでしょうか？
*答え: メモリリークやイベントハンドラーの重複が発生し、予測不可能な動作を引き起こす*

**ゲームデザインの原則**: 現在実装している内容:
- **明確な目標**: プレイヤーが成功と失敗を明確に理解できる
- **即時フィードバック**: ゲーム状態の変化が即座に伝えられる
- **ユーザーコントロール**: プレイヤーが準備ができたら再スタート可能
- **システムの信頼性**: 適切なクリーンアップでバグやパフォーマンス問題を防止

### ステップ6: ゲームリセット機能を実装

リセットシステムは現在のゲーム状態を完全にクリーンアップし、新しいゲームセッションを初期化する必要があります。これにより、前回のゲームからの残りのデータがない状態でプレイヤーが新しいスタートを切ることができます。

**`resetGame()` 関数を作成:**

```javascript
function resetGame() {
  if (gameLoopId) {
    clearInterval(gameLoopId);
    eventEmitter.clear();
    initGame();
    gameLoopId = setInterval(() => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "black";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      drawPoints();
      drawLife();
      updateGameObjects();
      drawGameObjects(ctx);
    }, 100);
  }
}
```

**各部分を理解しましょう:**
- **現在ゲームループが実行中かどうかをチェック**してからリセット
- **既存のゲームループをクリア**して、現在のゲーム活動をすべて停止
- **すべてのイベントリスナーを削除**してメモリリークを防止
- **新しいオブジェクトと変数でゲーム状態を再初期化**
- **すべての重要なゲーム機能を備えた新しいゲームループを開始**
- **一貫したゲームパフォーマンスのために同じ100ms間隔を維持**

**`initGame()` 関数にEnterキーのイベントハンドラーを追加:**

```javascript
eventEmitter.on(Messages.KEY_EVENT_ENTER, () => {
  resetGame();
});
```

**EventEmitterクラスに`clear()`メソッドを追加:**

```javascript
clear() {
  this.listeners = {};
}
```

**覚えておくべき重要なポイント:**
- **Enterキーの押下をゲームリセット機能に接続**
- **ゲーム初期化中にこのイベントリスナーを登録**
- **ゲーム間でイベントハンドラーをクリアすることでメモリリークを防止**
- **リスナーオブジェクトを空の状態にリセットして新しい初期化を可能にする**

## おめでとうございます！ 🎉

👽 💥 🚀 あなたはゼロから完全なゲームを作り上げることに成功しました。1970年代に最初のビデオゲームを作ったプログラマーたちのように、コードの行を使って適切なゲームメカニクスとユーザーフィードバックを備えたインタラクティブな体験を作り上げました。 🚀 💥 👽

**達成したこと:**
- **勝敗条件を実装**し、ユーザーフィードバックを提供
- **スムーズな再スタートシステムを作成**し、継続的なゲームプレイを実現
- **ゲーム状態の明確な視覚的コミュニケーションを設計**
- **複雑なゲーム状態の遷移とクリーンアップを管理**
- **すべてのコンポーネントを統合し、プレイ可能なゲームを完成**

### 🔄 **教育的チェックイン**
**完全なゲーム開発システム**: ゲーム開発サイクルの完全な習得を祝おう:
- ✅ 終了条件が満足感のあるプレイヤー体験をどのように作るか？
- ✅ 適切な状態管理がゲームの安定性にとってなぜ重要か？
- ✅ 視覚的フィードバックがプレイヤーの理解をどのように向上させるか？
- ✅ 再スタートシステムがプレイヤーのリテンションにどのように寄与するか？

**システムの習得**: 完成したゲームは以下を示しています:
- **フルスタックゲーム開発**: グラフィックから入力、状態管理まで
- **プロフェッショナルなアーキテクチャ**: 適切なクリーンアップを備えたイベント駆動型システム
- **ユーザーエクスペリエンスデザイン**: 明確なフィードバックと直感的な操作
- **パフォーマンス最適化**: 効率的なレンダリングとメモリ管理
- **完成度と完成性**: ゲームを完成させるためのすべての詳細

**業界で通用するスキル**: あなたが実装したもの:
- **ゲームループアーキテ
### 🌟 **1か月間のゲーム開発キャリア**
- [ ] 様々なジャンルやメカニクスを探求しながら複数の完成したゲームを作成する
- [ ] PhaserやThree.jsのような高度なゲーム開発フレームワークを学ぶ
- [ ] オープンソースのゲーム開発プロジェクトに貢献する
- [ ] ゲームデザインの原則やプレイヤー心理を研究する
- [ ] ゲーム開発スキルをアピールするポートフォリオを作成する
- [ ] ゲーム開発コミュニティとつながり、学び続ける

## 🎯 完全なゲーム開発マスタリータイムライン

```mermaid
timeline
    title Complete Game Development Learning Progression
    
    section Foundation (Lessons 1-2)
        Game Architecture: Project structure
                         : Asset management
                         : Canvas basics
                         : Event systems
        
    section Interaction Systems (Lessons 3-4)
        Player Control: Input handling
                      : Movement mechanics
                      : Collision detection
                      : Physics simulation
        
    section Game Mechanics (Lesson 5)
        Feedback Systems: Scoring mechanisms
                        : Life management
                        : Visual communication
                        : Player motivation
        
    section Game Completion (Lesson 6)
        Polish & Flow: End conditions
                     : State management
                     : Restart systems
                     : User experience
        
    section Advanced Features (1 week)
        Enhancement Skills: Audio integration
                          : Visual effects
                          : Level progression
                          : Performance optimization
        
    section Professional Development (1 month)
        Industry Readiness: Framework mastery
                          : Team collaboration
                          : Portfolio development
                          : Community engagement
        
    section Career Advancement (3 months)
        Specialization: Advanced game engines
                      : Platform deployment
                      : Monetization strategies
                      : Industry networking
```

### 🛠️ 完全なゲーム開発ツールキットのまとめ

このスペースゲームシリーズを完了した後、以下を習得しました:
- **ゲームアーキテクチャ**: イベント駆動型システム、ゲームループ、状態管理
- **グラフィックスプログラミング**: Canvas API、スプライトレンダリング、視覚効果
- **入力システム**: キーボード操作、衝突検出、レスポンシブなコントロール
- **ゲームデザイン**: プレイヤーのフィードバック、進行システム、エンゲージメントメカニクス
- **パフォーマンス最適化**: 効率的なレンダリング、メモリ管理、フレームレート制御
- **ユーザーエクスペリエンス**: 明確なコミュニケーション、直感的な操作、細部の仕上げ
- **プロフェッショナルなパターン**: クリーンなコード、デバッグ技術、プロジェクトの整理

**実世界での応用**: あなたのゲーム開発スキルは以下に直接応用できます:
- **インタラクティブなウェブアプリケーション**: ダイナミックなインターフェースとリアルタイムシステム
- **データビジュアライゼーション**: アニメーションチャートとインタラクティブなグラフィックス
- **教育技術**: ゲーミフィケーションと魅力的な学習体験
- **モバイル開発**: タッチベースの操作とパフォーマンス最適化
- **シミュレーションソフトウェア**: 物理エンジンとリアルタイムモデリング
- **クリエイティブ産業**: インタラクティブアート、エンターテインメント、デジタル体験

**習得したプロフェッショナルスキル**: あなたは以下ができるようになりました:
- **複雑なインタラクティブシステム**をゼロから設計する
- **リアルタイムアプリケーション**を体系的なアプローチでデバッグする
- **パフォーマンスを最適化**してスムーズなユーザー体験を提供する
- **魅力的なユーザーインターフェース**とインタラクションパターンをデザインする
- **技術プロジェクトで効果的にコラボレーション**し、適切なコード整理を行う

**習得したゲーム開発の概念**:
- **リアルタイムシステム**: ゲームループ、フレームレート管理、パフォーマンス
- **イベント駆動型アーキテクチャ**: 分離されたシステムとメッセージパッシング
- **状態管理**: 複雑なデータ処理とライフサイクル管理
- **ユーザーインターフェースプログラミング**: Canvasグラフィックスとレスポンシブデザイン
- **ゲームデザイン理論**: プレイヤー心理とエンゲージメントメカニクス

**次のステップ**: 高度なゲームフレームワーク、3Dグラフィックス、マルチプレイヤーシステムを探求するか、プロフェッショナルなゲーム開発の役割に移行する準備が整いました！

🌟 **達成解除**: ゲーム開発の旅を完了し、ゼロからプロフェッショナル品質のインタラクティブ体験を構築しました！

**ゲーム開発コミュニティへようこそ！** 🎮✨

## GitHub Copilot Agent Challenge 🚀

Agentモードを使用して以下のチャレンジを完了してください:

**説明:** レベル進行システムを実装し、難易度とボーナス機能を追加してスペースゲームを強化します。

**プロンプト:** 各レベルで敵の船が増え、速度と体力が上昇するマルチレベルのスペースゲームシステムを作成してください。レベルごとにスコアの倍率が増加し、敵が破壊された際にランダムに出現するパワーアップ（例: ラピッドファイアやシールド）を実装します。レベル完了ボーナスを追加し、現在のレベルをスコアやライフとともに画面に表示してください。

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)について詳しくはこちらをご覧ください。

## 🚀 オプションの強化チャレンジ

**ゲームに音声を追加する**: サウンドエフェクトを実装してゲームプレイ体験を向上させましょう！以下の音声を追加することを検討してください:

- **レーザーショット**: プレイヤーが発射する際
- **敵の破壊**: 船が撃破された際
- **ヒーローのダメージ**: プレイヤーがダメージを受けた際
- **勝利の音楽**: ゲームに勝利した際
- **敗北の音**: ゲームに敗北した際

**音声実装例:**

```javascript
// Create audio objects
const laserSound = new Audio('assets/laser.wav');
const explosionSound = new Audio('assets/explosion.wav');

// Play sounds during game events
function playLaserSound() {
  laserSound.currentTime = 0; // Reset to beginning
  laserSound.play();
}
```

**知っておくべきこと:**
- **音声オブジェクト**を作成して異なるサウンドエフェクトを提供
- **`currentTime`をリセット**して高速連射のサウンドエフェクトを可能にする
- **ブラウザの自動再生ポリシー**をユーザー操作でトリガーすることで対応
- **音量とタイミング**を管理してより良いゲーム体験を提供

> 💡 **学習リソース**: この[audio sandbox](https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_audio_play)を探索して、JavaScriptゲームでの音声実装について学びましょう。

## 講義後のクイズ

[講義後のクイズ](https://ff-quizzes.netlify.app/web/quiz/40)

## レビューと自己学習

新しいサンプルゲームを作成する課題がありますので、興味深いゲームをいくつか探索して、どのようなゲームを作るか考えてみてください。

## 課題

[サンプルゲームを作成する](assignment.md)

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求していますが、自動翻訳には誤りや不正確さが含まれる可能性があります。元の言語で記載された文書が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤解について、当社は責任を負いません。