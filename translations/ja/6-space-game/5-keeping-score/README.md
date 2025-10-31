<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "2ed9145a16cf576faa2a973dff84d099",
  "translation_date": "2025-10-30T23:46:30+00:00",
  "source_file": "6-space-game/5-keeping-score/README.md",
  "language_code": "ja"
}
-->
# 宇宙ゲームを作ろう パート5: スコアとライフ

```mermaid
journey
    title Your Game Design Journey
    section Player Feedback
      Understand scoring psychology: 3: Student
      Learn visual communication: 4: Student
      Design reward systems: 4: Student
    section Technical Implementation
      Canvas text rendering: 4: Student
      State management: 5: Student
      Event-driven updates: 5: Student
    section Game Polish
      User experience design: 5: Student
      Balance challenge and reward: 5: Student
      Create engaging gameplay: 5: Student
```

## 講義前クイズ

[講義前クイズ](https://ff-quizzes.netlify.app/web/quiz/37)

宇宙ゲームを本格的なゲームらしくする準備はできましたか？スコアを加えたり、ライフを管理したりすることで、初期のアーケードゲーム「スペースインベーダー」が単なるデモから中毒性のあるエンターテインメントへと変貌したように、ゲームの核心的な仕組みを追加していきます。これがゲームが本当に遊べるものになる瞬間です。

```mermaid
mindmap
  root((Game Feedback Systems))
    Visual Communication
      Text Rendering
      Icon Display
      Color Psychology
      Layout Design
    Scoring Mechanics
      Point Values
      Reward Timing
      Progress Tracking
      Achievement Systems
    Life Management
      Risk vs Reward
      Player Agency
      Difficulty Balance
      Recovery Mechanics
    User Experience
      Immediate Feedback
      Clear Information
      Emotional Response
      Engagement Loops
    Implementation
      Canvas API
      State Management
      Event Systems
      Performance
```

## 画面にテキストを描画する - ゲームの声

スコアを表示するためには、キャンバス上にテキストを描画する方法を学ぶ必要があります。`fillText()`メソッドがその主なツールです。これは、クラシックなアーケードゲームでスコアやステータス情報を表示するために使われた技術と同じです。

```mermaid
flowchart LR
    A["📝 Text Content"] --> B["🎨 Styling"]
    B --> C["📍 Positioning"]
    C --> D["🖼️ Canvas Render"]
    
    E["Font Family"] --> B
    F["Font Size"] --> B
    G["Color"] --> B
    H["Alignment"] --> B
    
    I["X Coordinate"] --> C
    J["Y Coordinate"] --> C
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
```

テキストの外観は完全にコントロール可能です:

```javascript
ctx.font = "30px Arial";
ctx.fillStyle = "red";
ctx.textAlign = "right";
ctx.fillText("show this on the screen", 0, 0);
```

✅ [キャンバスにテキストを追加する方法](https://developer.mozilla.org/docs/Web/API/Canvas_API/Tutorial/Drawing_text)をさらに深く掘り下げてみましょう。フォントやスタイリングでどれだけクリエイティブになれるか驚くかもしれません！

## ライフ - 単なる数字以上のもの

ゲームデザインにおいて、「ライフ」はプレイヤーのミスの余地を表します。この概念はピンボールマシンにまで遡り、複数のボールで遊べる仕組みがありました。初期のビデオゲーム「アステロイド」では、ライフがプレイヤーにリスクを取る許可を与え、失敗から学ぶ機会を提供しました。

```mermaid
flowchart TD
    A["🎮 Player Action"] --> B{"Risk Assessment"}
    
    B --> C["High Risk, High Reward"]
    B --> D["Safe Strategy"]
    
    C --> E{"Outcome"}
    D --> F["Steady Progress"]
    
    E -->|Success| G["🏆 Big Points"]
    E -->|Failure| H["💔 Lose Life"]
    
    H --> I{"Lives Remaining?"}
    I -->|Yes| J["🔄 Try Again"]
    I -->|No| K["💀 Game Over"]
    
    J --> B
    G --> B
    F --> B
    
    style C fill:#ffebee
    style D fill:#e8f5e8
    style G fill:#e3f2fd
    style H fill:#fff3e0
```

視覚的な表現は非常に重要です。「Lives: 3」と表示する代わりに、船のアイコンを表示することで、言語の壁を越えて即座に視覚的な認識を生み出すことができます。これは初期のアーケードキャビネットがアイコンを使ってコミュニケーションを取った方法に似ています。

## ゲームの報酬システムを構築する

ここでは、プレイヤーを引きつけるコアフィードバックシステムを実装します:

```mermaid
sequenceDiagram
    participant Player
    participant GameEngine
    participant ScoreSystem
    participant LifeSystem
    participant Display
    
    Player->>GameEngine: Shoots Enemy
    GameEngine->>ScoreSystem: Award Points
    ScoreSystem->>ScoreSystem: +100 points
    ScoreSystem->>Display: Update Score
    
    Player->>GameEngine: Collides with Enemy
    GameEngine->>LifeSystem: Lose Life
    LifeSystem->>LifeSystem: -1 life
    LifeSystem->>Display: Update Lives
    
    alt Lives > 0
        LifeSystem->>Player: Continue Playing
    else Lives = 0
        LifeSystem->>GameEngine: Game Over
    end
```

- **スコアリングシステム**: 敵の船を破壊するたびに100ポイントが与えられます（丸い数字はプレイヤーが頭の中で計算しやすいです）。スコアは画面の左下に表示されます。
- **ライフカウンター**: ヒーローは3つのライフでスタートします。これは初期のアーケードゲームで挑戦とプレイのしやすさをバランスさせるために確立された標準です。敵との衝突ごとにライフが1つ減ります。残りのライフは右下に船のアイコンで表示されます ![ライフ画像](../../../../translated_images/life.6fb9f50d53ee0413cd91aa411f7c296e10a1a6de5c4a4197c718b49bf7d63ebf.ja.png)。

## 作り始めましょう！

まずは作業環境を設定します。`your-work`サブフォルダ内のファイルに移動してください。以下のファイルが見つかるはずです:

```bash
-| assets
  -| enemyShip.png
  -| player.png
  -| laserRed.png
-| index.html
-| app.js
-| package.json
```

ゲームをテストするには、`your_work`フォルダから開発サーバーを起動してください:

```bash
cd your-work
npm start
```

これにより、ローカルサーバーが`http://localhost:5000`で実行されます。このアドレスをブラウザで開いてゲームを確認してください。矢印キーで操作をテストし、敵を撃ってすべてが正常に動作するか確認してください。

```mermaid
flowchart TD
    A["1. Asset Loading"] --> B["2. Game Variables"]
    B --> C["3. Collision Detection"]
    C --> D["4. Hero Enhancement"]
    D --> E["5. Display Functions"]
    E --> F["6. Event Handlers"]
    
    G["Life Icon Image"] --> A
    H["Score & Lives Tracking"] --> B
    I["Hero-Enemy Intersections"] --> C
    J["Points & Life Methods"] --> D
    K["Text & Icon Rendering"] --> E
    L["Reward & Penalty Logic"] --> F
    
    F --> M["🎮 Complete Game"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
    style M fill:#e1f5fe
```

### コーディング開始！

1. **必要なビジュアルアセットを取得する**。`solution/assets/`フォルダから`life.png`アセットを`your-work`フォルダにコピーします。その後、`lifeImg`を`window.onload`関数に追加してください:

    ```javascript
    lifeImg = await loadTexture("assets/life.png");
    ```

1. `lifeImg`をアセットリストに追加するのを忘れないでください:

    ```javascript
    let heroImg,
    ...
    lifeImg,
    ...
    eventEmitter = new EventEmitter();
    ```
  
2. **ゲーム変数を設定する**。合計スコア（0から開始）と残りライフ（3から開始）を追跡するコードを追加します。これらを画面に表示して、プレイヤーが常に状況を把握できるようにします。

3. **衝突検出を実装する**。`updateGameObjects()`関数を拡張して、敵がヒーローと衝突したときに検出できるようにします:

    ```javascript
    enemies.forEach(enemy => {
        const heroRect = hero.rectFromGameObject();
        if (intersectRect(heroRect, enemy.rectFromGameObject())) {
          eventEmitter.emit(Messages.COLLISION_ENEMY_HERO, { enemy });
        }
      })
    ```

4. **ヒーローにライフとポイントの追跡を追加する**。 
   1. **カウンターを初期化する**。`Hero`クラスの`this.cooldown = 0`の下にライフとポイントを設定します:

        ```javascript
        this.life = 3;
        this.points = 0;
        ```

   1. **これらの値をプレイヤーに表示する**。画面にこれらの値を描画する関数を作成します:

        ```javascript
        function drawLife() {
          // TODO, 35, 27
          const START_POS = canvas.width - 180;
          for(let i=0; i < hero.life; i++ ) {
            ctx.drawImage(
              lifeImg, 
              START_POS + (45 * (i+1) ), 
              canvas.height - 37);
          }
        }
        
        function drawPoints() {
          ctx.font = "30px Arial";
          ctx.fillStyle = "red";
          ctx.textAlign = "left";
          drawText("Points: " + hero.points, 10, canvas.height-20);
        }
        
        function drawText(message, x, y) {
          ctx.fillText(message, x, y);
        }

        ```

   1. **ゲームループにすべてを組み込む**。これらの関数を`updateGameObjects()`の直後に`window.onload`関数に追加します:

        ```javascript
        drawPoints();
        drawLife();
        ```

### 🔄 **教育的チェックイン**
**ゲームデザインの理解**: 結果を実装する前に、以下を理解していることを確認してください:
- ✅ 視覚的フィードバックがプレイヤーにゲームの状態を伝える方法
- ✅ UI要素の一貫した配置が使いやすさを向上させる理由
- ✅ ポイント値とライフ管理の心理学
- ✅ キャンバステキストレンダリングがHTMLテキストと異なる点

**簡単な自己テスト**: アーケードゲームが通常丸い数字をポイント値に使用する理由は何ですか？
*答え: 丸い数字はプレイヤーが頭の中で計算しやすく、心理的に満足感を与える*

**ユーザーエクスペリエンスの原則**: あなたは今以下を適用しています:
- **視覚的階層**: 重要な情報を目立つ位置に配置
- **即時フィードバック**: プレイヤーの行動にリアルタイムで更新
- **認知負荷**: シンプルで明確な情報の提示
- **感情的デザイン**: プレイヤーとのつながりを生むアイコンや色

1. **ゲームの結果と報酬を実装する**。プレイヤーの行動に意味を持たせるフィードバックシステムを追加します:

   1. **衝突でライフを失う**。ヒーローが敵に衝突するたびにライフを失うようにします。
   
      このメソッドを`Hero`クラスに追加してください:

        ```javascript
        decrementLife() {
          this.life--;
          if (this.life === 0) {
            this.dead = true;
          }
        }
        ```

   2. **敵を撃つとポイントを獲得する**。正確に撃つことで即座にポジティブなフィードバックを得られるように、成功したヒットごとに100ポイントを与えます。

      このインクリメントメソッドをHeroクラスに拡張してください:
    
        ```javascript
          incrementPoints() {
            this.points += 100;
          }
        ```

        次にこれらの関数を衝突イベントに接続します:

        ```javascript
        eventEmitter.on(Messages.COLLISION_ENEMY_LASER, (_, { first, second }) => {
           first.dead = true;
           second.dead = true;
           hero.incrementPoints();
        })

        eventEmitter.on(Messages.COLLISION_ENEMY_HERO, (_, { enemy }) => {
           enemy.dead = true;
           hero.decrementLife();
        });
        ```

✅ JavaScriptとCanvasで作られた他のゲームに興味がありますか？少し探してみてください。可能性に驚くかもしれません！

これらの機能を実装した後、ゲームをテストして完全なフィードバックシステムが動作しているか確認してください。右下にライフアイコン、左下にスコアが表示され、衝突でライフが減り、成功したショットでスコアが増える様子が確認できるはずです。

これで、初期のアーケードゲームを非常に魅力的にした基本的な仕組みがあなたのゲームにも備わりました。明確な目標、即時フィードバック、プレイヤーの行動に対する意味のある結果が揃っています。

### 🔄 **教育的チェックイン**
**完全なゲームデザインシステム**: プレイヤーフィードバックシステムの理解を確認してください:
- ✅ スコアリングメカニズムがプレイヤーの動機付けとエンゲージメントをどのように生み出すか？
- ✅ ユーザーインターフェースデザインにおける視覚的一貫性が重要な理由は？
- ✅ ライフシステムが挑戦とプレイヤーの維持をどのようにバランスさせるか？
- ✅ 即時フィードバックが満足感のあるゲームプレイを作り出す役割は？

**システム統合**: あなたのフィードバックシステムは以下を示しています:
- **ユーザーエクスペリエンスデザイン**: 明確な視覚的コミュニケーションと情報の階層化
- **イベント駆動型アーキテクチャ**: プレイヤーの行動に応じたリアルタイム更新
- **状態管理**: 動的なゲームデータの追跡と表示
- **キャンバスの熟練**: テキストレンダリングとスプライトの配置
- **ゲーム心理学**: プレイヤーの動機付けとエンゲージメントの理解

**プロフェッショナルなパターン**: あなたは以下を実装しました:
- **MVCアーキテクチャ**: ゲームロジック、データ、プレゼンテーションの分離
- **オブザーバーパターン**: ゲーム状態の変化に対するイベント駆動型更新
- **コンポーネントデザイン**: レンダリングとロジックの再利用可能な関数
- **パフォーマンス最適化**: ゲームループでの効率的なレンダリング

### ⚡ **次の5分でできること**
- [ ] スコア表示のフォントサイズや色を変更してみる
- [ ] ポイント値を変更してゲームプレイの感触がどう変わるか試してみる
- [ ] ポイントやライフが変化したときに`console.log`ステートメントを追加して追跡する
- [ ] ライフがなくなる場合や高得点を達成する場合などのエッジケースをテストする

### 🎯 **この1時間で達成できること**
- [ ] レッスン後のクイズを完了し、ゲームデザイン心理学を理解する
- [ ] スコアを獲得したりライフを失ったりする際の効果音を追加する
- [ ] localStorageを使用してハイスコアシステムを実装する
- [ ] 敵の種類ごとに異なるポイント値を設定する
- [ ] ライフを失ったときの画面の揺れなどの視覚効果を追加する

### 📅 **1週間のゲームデザインの旅**
- [ ] 洗練されたフィードバックシステムを備えた完全な宇宙ゲームを完成させる
- [ ] コンボ倍率などの高度なスコアリングメカニズムを実装する
- [ ] 実績やアンロック可能なコンテンツを追加する
- [ ] 難易度の進行とバランスシステムを作成する
- [ ] メニューやゲームオーバー画面のユーザーインターフェースをデザインする
- [ ] 他のゲームを研究してエンゲージメントメカニズムを理解する

### 🌟 **1か月間のゲーム開発マスタリー**
- [ ] 洗練された進行システムを備えた完全なゲームを構築する
- [ ] ゲーム分析とプレイヤー行動の測定を学ぶ
- [ ] オープンソースのゲーム開発プロジェクトに貢献する
- [ ] 高度なゲームデザインパターンと収益化をマスターする
- [ ] ゲームデザインとユーザーエクスペリエンスに関する教育コンテンツを作成する
- [ ] ゲームデザインと開発スキルを示すポートフォリオを作成する

## 🎯 ゲームデザインマスタリータイムライン

```mermaid
timeline
    title Game Design & Player Feedback Learning Progression
    
    section Foundation (10 minutes)
        Visual Communication: Text rendering
                           : Icon design
                           : Layout principles
                           : Color psychology
        
    section Player Psychology (20 minutes)
        Motivation Systems: Point values
                          : Risk vs reward
                          : Progress feedback
                          : Achievement design
        
    section Technical Implementation (30 minutes)
        Canvas Mastery: Text positioning
                      : Sprite rendering
                      : State management
                      : Performance optimization
        
    section Game Balance (40 minutes)
        Difficulty Design: Life management
                         : Scoring curves
                         : Player retention
                         : Accessibility
        
    section User Experience (50 minutes)
        Interface Design: Information hierarchy
                        : Responsive feedback
                        : Emotional design
                        : Usability testing
        
    section Advanced Systems (1 week)
        Game Mechanics: Progression systems
                      : Analytics integration
                      : Monetization design
                      : Community features
        
    section Industry Skills (1 month)
        Professional Development: Team collaboration
                                : Design documentation
                                : Player research
                                : Platform optimization
```

### 🛠️ ゲームデザインツールキットのまとめ

このレッスンを完了した後、以下をマスターしました:
- **プレイヤー心理学**: 動機付け、リスク/報酬、エンゲージメントループの理解
- **視覚的コミュニケーション**: テキスト、アイコン、レイアウトを使用した効果的なUIデザイン
- **フィードバックシステム**: プレイヤーの行動やゲームイベントへのリアルタイム応答
- **状態管理**: 動的なゲームデータを効率的に追跡・表示
- **キャンバステキストレンダリング**: スタイリングと配置を備えたプロフェッショナルなテキスト表示
- **イベント統合**: ユーザーの行動を意味のあるゲームの結果に接続
- **ゲームバランス**: 難易度曲線とプレイヤーの進行システムの設計

**実世界での応用**: あなたのゲームデザインスキルは以下に直接応用できます:
- **ユーザーインターフェースデザイン**: 魅力的で直感的なインターフェースの作成
- **製品開発**: ユーザーの動機付けとフィードバックループの理解
- **教育技術**: ゲーミフィケーションと学習エンゲージメントシステム
- **データビジュアライゼーション**: 複雑な情報をアクセス可能で魅力的にする
- **モバイルアプリ開発**: リテンションメカニズムとユーザーエクスペリエンスデザイン
- **マーケティング技術**: ユーザー行動の理解とコンバージョン最適化

**獲得したプロフェッショナルスキル**: あなたは以下ができるようになりました:
- **デザイン**: ユーザーを動機付け、エンゲージさせるユーザーエクスペリエンス
- **実装**: ユーザーの行動を効果的に導くフィードバックシステム
- **バランス**: インタラクティブシステムにおける挑戦とアクセシビリティ
- **作成**: 異なるユーザーグループに対応する視覚的コミュニケーション
- **分析**: ユーザー行動を分析し、デザイン改善を行う

**ゲーム開発の概念をマスター**:
- **プレイヤーの動機付け**: エンゲージメントとリテンションを促進する要因の理解
- **視覚デザイン**: 明確で魅力的かつ機能的なインターフェースの作成
- **システム統合**: 複数のゲームシステムを統合して一貫性のある体験を提供
- **パフォーマンス最適化**: 効率的なレンダリングと状態管理
- **アクセシビリティ**: 異なるスキルレベルやプレイヤーのニーズに対応したデザイン

**次のステップ**: 高度なゲームデザインパターンを探求したり、分析システムを実装したり、ゲームの収益化やプレイヤーリテンション戦略を学ぶ準備が整いました！

🌟 **達成感を解放**: プロフェッショナルなゲームデザイン原則を備えた完全なプレイヤーフィードバックシステムを構築しました！

---

## GitHub Copilot Agent チャレンジ 🚀

Agentモードを使用して以下のチャレンジを完了してください:

**説明:** 宇宙ゲームのスコアリングシステムを強化し、ハイスコア機能を永続的なストレージとボーナススコアリングメカニズムで実装してください。

**プロンプト:** プレイヤーの最高スコアをlocalStorageに保存するハイスコアシステムを作成してください。敵を連続で倒すことでボーナスポイントを追加し、敵の種類ごとに異なるポイント値を実装してください。プレイヤーが新しいハイスコアを達成した際に視覚的なインジケーターを追加し、ゲーム画面に現在のハイスコアを表示してください。



## 🚀

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてご参照ください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤認について、当社は一切の責任を負いません。