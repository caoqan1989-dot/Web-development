<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "b275fed2c6fc90d2b9b6661a3225faa2",
  "translation_date": "2025-10-30T23:47:47+00:00",
  "source_file": "5-browser-extension/3-background-tasks-and-performance/README.md",
  "language_code": "ja"
}
-->
# ブラウザ拡張プロジェクト パート3: バックグラウンドタスクとパフォーマンスについて学ぶ

```mermaid
journey
    title Your Performance Optimization Journey
    section Foundation
      Learn browser tools: 3: Student
      Understand profiling: 4: Student
      Identify bottlenecks: 4: Student
    section Extension Features
      Build color system: 4: Student
      Create background tasks: 5: Student
      Update icons dynamically: 5: Student
    section Optimization
      Monitor performance: 5: Student
      Debug issues: 4: Student
      Polish experience: 5: Student
```

一部のブラウザ拡張機能が軽快で反応が良いのに対し、他のものが遅く感じる理由を不思議に思ったことはありませんか？その秘密は、舞台裏で何が起こっているかにあります。ユーザーが拡張機能のインターフェースをクリックしている間にも、データ取得、アイコンの更新、システムリソースの管理などのバックグラウンドプロセスが静かに動いています。

これがブラウザ拡張シリーズの最終レッスンであり、あなたのカーボンフットプリントトラッカーをスムーズに動作させる方法を学びます。動的なアイコン更新を追加し、問題が発生する前にパフォーマンスの問題を見つける方法を学びます。レースカーを調整するようなもので、小さな最適化が全体の動作に大きな違いをもたらします。

このレッスンが終わる頃には、洗練された拡張機能を持ち、優れたウェブアプリと素晴らしいウェブアプリを分けるパフォーマンスの原則を理解できるようになります。ブラウザ最適化の世界に飛び込みましょう。

## レクチャー前のクイズ

[レクチャー前のクイズ](https://ff-quizzes.netlify.app/web/quiz/27)

### はじめに

前回のレッスンでは、フォームを作成し、それをAPIに接続し、非同期データ取得に取り組みました。あなたの拡張機能は順調に形を整えています。

次は仕上げを行う番です。例えば、拡張機能のアイコンがカーボンデータに基づいて色を変えるようにすることです。これは、NASAがアポロ宇宙船のすべてのシステムを最適化しなければならなかった状況を思い出させます。彼らはサイクルやメモリを無駄にする余裕がありませんでした。命がパフォーマンスに依存していたからです。私たちのブラウザ拡張機能はそこまで重要ではありませんが、同じ原則が適用されます。効率的なコードはより良いユーザー体験を生み出します。

```mermaid
mindmap
  root((Performance & Background Tasks))
    Browser Performance
      Rendering Pipeline
      Asset Optimization
      DOM Manipulation
      JavaScript Execution
    Profiling Tools
      Developer Tools
      Performance Tab
      Timeline Analysis
      Bottleneck Detection
    Extension Architecture
      Background Scripts
      Content Scripts
      Message Passing
      Icon Management
    Optimization Strategies
      Code Splitting
      Lazy Loading
      Caching
      Resource Compression
    Visual Feedback
      Dynamic Icons
      Color Coding
      Real-time Updates
      User Experience
```

## ウェブパフォーマンスの基本

コードが効率的に動作すると、人々はその違いを実際に「感じる」ことができます。ページが瞬時に読み込まれたり、アニメーションがスムーズに流れる瞬間を知っていますか？それが良いパフォーマンスの働きです。

パフォーマンスは単に速度の問題ではありません。自然で快適なウェブ体験を提供することが重要です。コンピューティングの初期には、グレース・ホッパーがナノ秒（約1フィートの長さのワイヤー）をデスクに置いて、光が1秒の10億分の1の間にどれだけ進むかを示していました。彼女は、コンピューティングにおいて毎マイクロ秒が重要である理由を説明するためにこれを使用していました。何が遅くしているのかを見つけるための探偵ツールを探ってみましょう。

> 「ウェブサイトのパフォーマンスは2つのことに関するものです：ページがどれだけ速く読み込まれるか、そしてその上でコードがどれだけ速く動作するか。」 -- [Zack Grossbart](https://www.smashingmagazine.com/2012/06/javascript-profiling-chrome-developer-tools/)

ウェブサイトをあらゆるデバイス、あらゆるユーザー、あらゆる状況で驚くほど速くする方法についての話題は、当然ながら広範です。標準的なウェブプロジェクトやブラウザ拡張機能を構築する際に覚えておくべきポイントを以下に示します。

サイトを最適化する最初のステップは、実際に何が起こっているのかを理解することです。幸いなことに、ブラウザには強力な探偵ツールが組み込まれています。

```mermaid
flowchart LR
    A[HTML] --> B[Parse]
    B --> C[DOM Tree]
    D[CSS] --> E[Parse]
    E --> F[CSSOM]
    G[JavaScript] --> H[Execute]
    
    C --> I[Render Tree]
    F --> I
    H --> I
    
    I --> J[Layout]
    J --> K[Paint]
    K --> L[Composite]
    L --> M[Display]
    
    subgraph "Critical Rendering Path"
        N["1. Parse HTML"]
        O["2. Parse CSS"]
        P["3. Execute JS"]
        Q["4. Build Render Tree"]
        R["5. Layout Elements"]
        S["6. Paint Pixels"]
        T["7. Composite Layers"]
    end
    
    style M fill:#e8f5e8
    style I fill:#fff3e0
    style H fill:#ffebee
```

Edgeで開発者ツールを開くには、右上の3つのドットをクリックし、「その他のツール > 開発者ツール」に進みます。または、Windowsでは`Ctrl` + `Shift` + `I`、Macでは`Option` + `Command` + `I`のキーボードショートカットを使用します。そこに到達したら、「パフォーマンス」タブをクリックしてください。ここで調査を行います。

**パフォーマンス探偵ツールキット:**
- **開く** 開発者ツール（開発者としてこれを頻繁に使用します！）
- **移動する** パフォーマンスタブへ - これはウェブアプリのフィットネストラッカーのようなものです
- **記録ボタンを押す** ページの動作を観察します
- **結果を分析する** 何が遅くしているのかを見つけます

これを試してみましょう。ウェブサイト（Microsoft.comが適しています）を開き、「記録」ボタンをクリックします。次にページをリフレッシュして、プロファイラーが何が起こっているかをキャプチャする様子を観察します。記録を停止すると、ブラウザがサイトを「スクリプト化」、「レンダリング」、「ペイント」する方法の詳細な内訳が表示されます。これは、ロケット打ち上げ中にミッションコントロールがすべてのシステムをリアルタイムで監視する方法を思い出させます。

![Edge profiler](../../../../translated_images/profiler.5a4a62479c5df01cfec9aab74173dba13f91d2c968e1a1ae434c26165792df15.ja.png)

✅ [Microsoft Documentation](https://docs.microsoft.com/microsoft-edge/devtools-guide/performance/?WT.mc_id=academic-77807-sagibbon) には、さらに詳しい情報が掲載されていますので、ぜひご覧ください。

> プロのヒント: 初回訪問者のサイトパフォーマンスを確認するために、テスト前にブラウザのキャッシュをクリアしてください。リピート訪問とは通常大きく異なります！

プロファイルタイムラインの要素を選択して、ページが読み込まれる間に発生するイベントをズームインして確認します。

プロファイルタイムラインの一部を選択して、概要ペインでページのパフォーマンスのスナップショットを取得します:

![Edge profiler snapshot](../../../../translated_images/snapshot.97750180ebcad73794a3594b36925eb5c8dbaac9e03fec7f9b974188c9ac63c7.ja.png)

イベントログペインを確認して、15ms以上かかったイベントがあるかどうかを確認します:

![Edge event log](../../../../translated_images/log.804026979f3707e00eebcfa028b2b5a88cec6292f858767bb6703afba65a7d9c.ja.png)

✅ プロファイラーを使いこなしてください！このサイトで開発者ツールを開き、ボトルネックがあるかどうかを確認してください。最も遅く読み込まれるアセットは何ですか？最も速いものは？

```mermaid
flowchart TD
    A[Open DevTools] --> B[Navigate to Performance Tab]
    B --> C[Click Record Button]
    C --> D[Perform Actions]
    D --> E[Stop Recording]
    E --> F{Analyze Results}
    
    F --> G[Check Timeline]
    F --> H[Review Network]
    F --> I[Examine Scripts]
    F --> J[Identify Paint Events]
    
    G --> K{Long Tasks?}
    H --> L{Large Assets?}
    I --> M{Render Blocking?}
    J --> N{Expensive Paints?}
    
    K -->|Yes| O[Optimize JavaScript]
    L -->|Yes| P[Compress Assets]
    M -->|Yes| Q[Add Async/Defer]
    N -->|Yes| R[Simplify Styles]
    
    O --> S[Test Again]
    P --> S
    Q --> S
    R --> S
    
    style A fill:#e1f5fe
    style F fill:#fff3e0
    style S fill:#e8f5e8
```

## プロファイリング時に注目すべきポイント

プロファイラーを実行することは始まりに過ぎません。本当のスキルは、これらのカラフルなチャートが実際に何を示しているのかを理解することです。心配しないでください、すぐに読み方に慣れるでしょう。経験豊富な開発者は、問題が完全に発展する前に警告サインを見つける方法を学んでいます。

一般的な犯人について話しましょう。ウェブプロジェクトに潜り込む傾向のあるパフォーマンスの問題児たちです。マリー・キュリーが実験室で放射線レベルを注意深く監視しなければならなかったように、私たちも問題が発生する兆候を監視する必要があります。これらを早期に発見することで、あなた（そしてユーザー）は多くのフラストレーションを回避できます。

**アセットサイズ**: ウェブサイトは年々「重く」なってきており、その余分な重量の多くは画像から来ています。まるでデジタルスーツケースにどんどん詰め込んでいるようなものです。

✅ [Internet Archive](https://httparchive.org/reports/page-weight) をチェックして、ページサイズがどのように増加してきたかを確認してください。非常に興味深いです。

**アセットを最適化する方法:**
- **画像を圧縮する** モダンなフォーマット（例: WebP）はファイルサイズを大幅に削減できます
- **デバイスに適した画像サイズを提供する** 大きなデスクトップ画像をスマートフォンに送る必要はありません
- **CSSとJavaScriptを最小化する** バイト数が重要です
- **遅延読み込みを使用する** ユーザーが実際にスクロールしたときにのみ画像をダウンロードします

**DOMトラバーサル**: ブラウザはあなたが書いたコードに基づいてDocument Object Modelを構築する必要があるため、タグを最小限に抑え、ページが必要とするものだけを使用してスタイリングすることが良いページパフォーマンスのために重要です。この点で、ページに関連する余分なCSSは最適化されるべきです。特定のページでのみ使用されるスタイルは、メインスタイルシートに含める必要はありません。

**DOM最適化の主要戦略:**
- **HTML要素とネストレベルを最小化する**
- **未使用のCSSルールを削除し、スタイルシートを効率的に統合する**
- **各ページに必要なものだけをロードするようにCSSを整理する**
- **HTMLをセマンティックに構造化してブラウザの解析を向上させる**

**JavaScript**: すべてのJavaScript開発者は、DOMをトラバーサルしてブラウザにペイントする前にロードされる必要がある「レンダーブロッキング」スクリプトに注意を払うべきです。Terrariumモジュールで行われているように、インラインスクリプトに`defer`を使用することを検討してください。

**モダンなJavaScript最適化技術:**
- **`defer`属性を使用してDOM解析後にスクリプトをロードする**
- **コード分割を実装して必要なJavaScriptのみをロードする**
- **非重要な機能に対して遅延読み込みを適用する**
- **可能な限り重いライブラリやフレームワークの使用を最小化する**

✅ [Site Speed Test website](https://www.webpagetest.org/) でいくつかのサイトを試して、サイトパフォーマンスを判断するために行われる一般的なチェックについて学びましょう。

### 🔄 **教育的チェックイン**
**パフォーマンスの理解**: 拡張機能の機能を構築する前に、以下を確認してください:
- ✅ HTMLからピクセルへのクリティカルレンダリングパスを説明できる
- ✅ ウェブアプリケーションの一般的なパフォーマンスボトルネックを特定できる
- ✅ ブラウザ開発者ツールを使用してページパフォーマンスをプロファイルできる
- ✅ アセットサイズとDOMの複雑さが速度に与える影響を理解できる

**簡単な自己テスト**: レンダーブロッキングJavaScriptがあるとどうなるか？
*答え: ブラウザはHTMLの解析とページのレンダリングを続行する前にスクリプトをダウンロードして実行する必要があります*

**実世界でのパフォーマンスへの影響**:
- **100msの遅延**: ユーザーは遅さを感じる
- **1秒の遅延**: ユーザーは集中力を失い始める
- **3秒以上の遅延**: ユーザーの40%がページを離れる
- **モバイルネットワーク**: パフォーマンスはさらに重要

ブラウザが送信されたアセットをレンダリングする方法についてのアイデアが得られたので、拡張機能を完成させるために必要な最後のいくつかのことを見てみましょう:

### 色を計算する関数を作成する

次に、数値データを意味のある色に変換する関数を作成します。これは信号システムのようなもので、クリーンエネルギーの場合は緑、高い炭素強度の場合は赤です。

この関数はAPIからのCO2データを取得し、環境への影響を最もよく表す色を決定します。科学者がヒートマップで複雑なデータパターンを視覚化するために色分けを使用する方法に似ています。これを`/src/index.js`に追加しましょう。以前に設定した`const`変数のすぐ後に追加します:

```mermaid
flowchart LR
    A[CO2 Value] --> B[Find Closest Scale Point]
    B --> C[Get Scale Index]
    C --> D[Map to Color]
    D --> E[Send to Background]
    
    subgraph "Color Scale"
        F["0-150: Green (Clean)"]
        G["150-600: Yellow (Moderate)"]
        H["600-750: Orange (High)"]
        I["750+: Brown (Very High)"]
    end
    
    subgraph "Message Passing"
        J[Content Script]
        K[chrome.runtime.sendMessage]
        L[Background Script]
        M[Icon Update]
    end
    
    style A fill:#e1f5fe
    style D fill:#e8f5e8
    style E fill:#fff3e0
```

```javascript
function calculateColor(value) {
	// Define CO2 intensity scale (grams per kWh)
	const co2Scale = [0, 150, 600, 750, 800];
	// Corresponding colors from green (clean) to dark brown (high carbon)
	const colors = ['#2AA364', '#F5EB4D', '#9E4229', '#381D02', '#381D02'];

	// Find the closest scale value to our input
	const closestNum = co2Scale.sort((a, b) => {
		return Math.abs(a - value) - Math.abs(b - value);
	})[0];
	
	console.log(`${value} is closest to ${closestNum}`);
	
	// Find the index for color mapping
	const num = (element) => element > closestNum;
	const scaleIndex = co2Scale.findIndex(num);

	const closestColor = colors[scaleIndex];
	console.log(scaleIndex, closestColor);

	// Send color update message to background script
	chrome.runtime.sendMessage({ action: 'updateIcon', value: { color: closestColor } });
}
```

**この巧妙な関数を分解してみましょう:**
- **2つの配列を設定する** - 1つはCO2レベル用、もう1つは色用（緑=クリーン、茶色=汚れた！）
- **実際のCO2値に最も近い一致を見つける** 配列のソートを使用
- **一致する色を取得する** findIndex()メソッドを使用
- **選択した色をChromeのバックグラウンドスクリプトに送信する**
- **テンプレートリテラルを使用する**（バックティック）で文字列フォーマットを簡潔に
- **すべてを整理する** const宣言で

`chrome.runtime` [API](https://developer.chrome.com/extensions/runtime) は拡張機能の神経系のようなもので、舞台裏の通信やタスクを処理します:

> 「chrome.runtime APIを使用してバックグラウンドページを取得し、マニフェストの詳細を返し、アプリや拡張機能のライフサイクルイベントに応答します。また、このAPIを使用してURLの相対パスを完全修飾URLに変換することもできます。」

**Chrome Runtime APIが便利な理由:**
- **拡張機能の異なる部分が互いに通信できる**
- **ユーザーインターフェースをフリーズさせずにバックグラウンド作業を処理する**
- **拡張機能のライフサイクルイベントを管理する**
- **スクリプト間のメッセージの送受信を非常に簡単にする**

✅ Edge用にこのブラウザ拡張機能を開発している場合、Chrome APIを使用していることに驚くかもしれません。新しいEdgeブラウザバージョンはChromiumブラウザエンジン上で動作しているため、これらのツールを活用できます。

```mermaid
architecture-beta
    group browser(logos:chrome)[Browser]
    
    service popup(logos:html5)[Popup UI] in browser
    service content(logos:javascript)[Content Script] in browser
    service background(database)[Background Script] in browser
    service api(logos:api)[External API] in browser
    
    popup:R -- L:content
    content:R -- L:background
    background:T -- B:api
    content:T -- B:api
    
    junction junctionCenter in browser
    popup:R -- L:junctionCenter
    junctionCenter:R -- L:background
```

> **プロのヒント**: ブラウザ拡張機能をプロファイルする場合、拡張機能自体の中から開発者ツールを起動してください。これは独自のブラウザインスタンスとして動作します。これにより、拡張機能固有のパフォーマンスメトリクスにアクセスできます。

### デフォルトのアイコンカラーを設定する

実際のデータを取得し始める前に、拡張機能に初期状態を設定しましょう。誰も空白や壊れたように見えるアイコンを見たくありません。インストールした瞬間から拡張機能が動作していることを示すために、緑色を設定します。

`init()`関数内で、デフォルトの緑色アイコンを設定しましょう:

```javascript
chrome.runtime.sendMessage({
	action: 'updateIcon',
	value: {
		color: 'green',
	},
});
```

**この初期化が達成すること:**
- **中立的な緑色をデフォルト状態として設定する**
- **拡張機能がロードされたときに即座に視覚的なフィードバックを提供する**
- **バックグラウンドスクリプトとの通信パターンを確立する**
- **データがロードされる前にユーザーが機能する拡張機能を確認できるようにする**

### 関数を呼び出し、実行する

次に、新鮮なCO2データが届くと、アイコンが自動的に適切な色に更新されるようにすべてを接続します。これは電子デバイスの最終回路を接続するようなもので、突然すべての個々のコンポーネントが1つのシステムとして機能します。


- ✅ Chrome Runtime APIは、拡張機能のアーキテクチャにおいてどのような役割を果たしますか？
- ✅ 色計算アルゴリズムは、データをどのように視覚的フィードバックにマッピングしますか？

**パフォーマンスの考慮事項**: あなたの拡張機能は以下を実現しています：
- **効率的なメッセージング**: スクリプトコンテキスト間のスムーズな通信
- **最適化されたレンダリング**: OffscreenCanvasによるUIのブロック防止
- **リアルタイム更新**: ライブデータに基づく動的なアイコン変更
- **メモリ管理**: 適切なクリーンアップとリソース処理

**拡張機能をテストする時間です:**
- **ビルド**: `npm run build`で全てをビルド
- **リロード**: ブラウザで拡張機能をリロード（このステップを忘れないでください）
- **オープン**: 拡張機能を開いてアイコンが色を変える様子を確認
- **チェック**: 世界中のリアルな炭素データに対する反応を確認

これで、洗濯をするのに良いタイミングか、よりクリーンなエネルギーを待つべきかが一目で分かります。ブラウザのパフォーマンスについて学びながら、本当に役立つものを作り上げました。

## GitHub Copilot Agent Challenge 🚀

Agentモードを使用して以下のチャレンジを完了してください：

**説明:** 拡張機能のパフォーマンス監視機能を強化し、拡張機能の各コンポーネントのロード時間を追跡・表示する機能を追加します。

**プロンプト:** Performance APIを使用してCO2データのAPI取得、色の計算、アイコンの更新にかかる時間を測定・記録するパフォーマンス監視システムを作成してください。`performanceTracker`という関数を追加し、これらの操作を測定してブラウザコンソールにタイムスタンプと期間のメトリクスを表示します。

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)について詳しくはこちらをご覧ください。

## 🚀 チャレンジ

面白い探偵ミッションです：Wikipedia、GitHub、Stack Overflowなど、長年運営されているオープンソースのウェブサイトをいくつか選び、コミット履歴を調査してください。どこでパフォーマンス改善が行われたか見つけられますか？どんな問題が繰り返し発生していましたか？

**調査アプローチ:**
- **検索**: コミットメッセージで「optimize」「performance」「faster」といった言葉を探す
- **パターンを見る**: 同じ種類の問題を繰り返し修正しているか確認
- **特定**: ウェブサイトを遅くする共通の原因を見つける
- **共有**: 発見したことを共有し、他の開発者が実例から学べるようにする

## 講義後のクイズ

[講義後のクイズ](https://ff-quizzes.netlify.app/web/quiz/28)

## 復習と自己学習

[パフォーマンスニュースレター](https://perf.email/)に登録することを検討してください。

ブラウザのウェブツールのパフォーマンスタブを調べて、ブラウザがウェブパフォーマンスを評価する方法を調査してください。大きな違いが見つかりますか？

### ⚡ **次の5分間でできること**
- [ ] ブラウザのタスクマネージャー（ChromeではShift+Esc）を開いて拡張機能のリソース使用状況を確認
- [ ] DevToolsのパフォーマンスタブを使用してウェブページのパフォーマンスを記録・分析
- [ ] ブラウザの拡張機能ページを確認して、どの拡張機能が起動時間に影響を与えているか確認
- [ ] 一時的に拡張機能を無効にしてパフォーマンスの違いを確認

### 🎯 **次の1時間で達成できること**
- [ ] 講義後のクイズを完了し、パフォーマンスの概念を理解
- [ ] ブラウザ拡張機能のバックグラウンドスクリプトを実装
- [ ] browser.alarmsを使用して効率的なバックグラウンドタスクを学ぶ
- [ ] コンテンツスクリプトとバックグラウンドスクリプト間のメッセージ送信を練習
- [ ] 拡張機能のリソース使用量を測定・最適化

### 📅 **1週間のパフォーマンス向上の旅**
- [ ] バックグラウンド機能を備えた高性能ブラウザ拡張機能を完成させる
- [ ] サービスワーカーと最新の拡張機能アーキテクチャを習得
- [ ] 効率的なデータ同期とキャッシュ戦略を実装
- [ ] 拡張機能のパフォーマンスを向上させるための高度なデバッグ技術を学ぶ
- [ ] 機能性とリソース効率の両方を最適化する
- [ ] 拡張機能のパフォーマンスシナリオに関する包括的なテストを作成

### 🌟 **1か月間の最適化マスタリー**
- [ ] 最適なパフォーマンスを備えたエンタープライズ向けブラウザ拡張機能を構築
- [ ] Web Workers、Service Workers、最新のウェブパフォーマンスについて学ぶ
- [ ] パフォーマンス最適化に焦点を当てたオープンソースプロジェクトに貢献
- [ ] ブラウザ内部構造と高度なデバッグ技術を習得
- [ ] パフォーマンス監視ツールとベストプラクティスガイドを作成
- [ ] ウェブアプリケーションの最適化を支援するパフォーマンスの専門家になる

## 🎯 ブラウザ拡張機能マスタリーのタイムライン

```mermaid
timeline
    title Complete Extension Development Progression
    
    section Performance Fundamentals (20 minutes)
        Browser Profiling: DevTools mastery
                         : Timeline analysis
                         : Bottleneck identification
                         : Critical rendering path
        
    section Background Tasks (25 minutes)
        Extension Architecture: Message passing
                              : Background scripts
                              : Runtime API usage
                              : Cross-context communication
        
    section Visual Feedback (30 minutes)
        Dynamic UI: Color calculation algorithms
                  : Canvas API integration
                  : Icon generation
                  : Real-time updates
        
    section Performance Optimization (35 minutes)
        Efficient Code: Async operations
                      : Memory management
                      : Resource cleanup
                      : Performance monitoring
        
    section Production Ready (45 minutes)
        Polish & Testing: Cross-browser compatibility
                        : Error handling
                        : User experience
                        : Performance validation
        
    section Advanced Features (1 week)
        Extension Ecosystem: Chrome Web Store
                           : User feedback
                           : Analytics integration
                           : Update management
        
    section Professional Development (2 weeks)
        Enterprise Extensions: Team collaboration
                             : Code reviews
                             : CI/CD pipelines
                             : Security audits
        
    section Expert Mastery (1 month)
        Platform Expertise: Advanced Chrome APIs
                          : Performance optimization
                          : Architecture patterns
                          : Open source contribution
```

### 🛠️ 完全な拡張機能開発ツールキット

このトリロジーを完了した後、以下を習得しています：
- **ブラウザアーキテクチャ**: 拡張機能がブラウザシステムと統合される仕組みの深い理解
- **パフォーマンスプロファイリング**: 開発者ツールを使用してボトルネックを特定・修正する能力
- **非同期プログラミング**: レスポンシブで非ブロッキングな操作のためのモダンなJavaScriptパターン
- **API統合**: 認証とエラーハンドリングを伴う外部データ取得
- **ビジュアルデザイン**: 動的なUI更新とCanvasベースのグラフィック生成
- **メッセージ送信**: 拡張機能アーキテクチャにおけるスクリプト間通信
- **ユーザーエクスペリエンス**: ローディング状態、エラーハンドリング、直感的なインタラクション
- **プロダクションスキル**: 実世界での展開に向けたテスト、デバッグ、最適化

**実世界での応用**: 拡張機能開発スキルは以下に直接適用できます：
- **プログレッシブウェブアプリ**: 同様のアーキテクチャとパフォーマンスパターン
- **Electronデスクトップアプリ**: ウェブ技術を使用したクロスプラットフォームアプリケーション
- **モバイルハイブリッドアプリ**: Cordova/PhoneGapを使用したウェブAPI開発
- **エンタープライズウェブアプリケーション**: 複雑なダッシュボードと生産性ツール
- **Chrome DevTools拡張機能**: 高度な開発者ツールとデバッグ
- **ウェブAPI統合**: 外部サービスと通信するアプリケーション

**プロフェッショナルな影響**: あなたは今以下を行うことができます：
- **構築**: 概念から展開までのプロダクション対応ブラウザ拡張機能を作成
- **最適化**: 業界標準のプロファイリングツールを使用してウェブアプリケーションのパフォーマンスを向上
- **設計**: 適切な関心の分離を備えたスケーラブルなシステムを構築
- **デバッグ**: 複雑な非同期操作とクロスコンテキスト通信を解決
- **貢献**: オープンソース拡張機能プロジェクトやブラウザ標準に参加

**次のレベルの機会**:
- **Chrome Web Store開発者**: 数百万のユーザー向けに拡張機能を公開
- **ウェブパフォーマンスエンジニア**: 最適化とユーザーエクスペリエンスに特化
- **ブラウザプラットフォーム開発者**: ブラウザエンジン開発に貢献
- **拡張機能フレームワーク作成者**: 他の開発者を支援するツールを構築
- **デベロッパーリレーションズ**: 教育やコンテンツ作成を通じて知識を共有

🌟 **達成解除**: プロフェッショナルな開発手法と最新のウェブ標準を示す完全で機能的なブラウザ拡張機能を構築しました！

## 課題

[サイトのパフォーマンスを分析](assignment.md)

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてお考えください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤解について、当社は責任を負いません。