<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "da8bc72041a2bb3826a54654ee1a8844",
  "translation_date": "2025-10-30T23:40:21+00:00",
  "source_file": "4-typing-game/typing-game/README.md",
  "language_code": "ja"
}
-->
# イベントを使ったゲーム作成

ボタンをクリックしたり、テキストボックスに入力したりすると、ウェブサイトがどうやってそれを認識するのか不思議に思ったことはありませんか？それがイベント駆動型プログラミングの魔法です！この重要なスキルを学ぶために、何か役立つものを作りましょう - あなたのタイピング速度を測定するゲームです。このゲームは、あなたがキーを押すたびに反応します。

ウェブブラウザがどのようにしてJavaScriptコードと「会話」するのかを直接体験できます。クリック、入力、マウス移動のたびに、ブラウザは小さなメッセージ（これをイベントと呼びます）をコードに送信し、あなたがその応答を決めるのです！

この講座が終わる頃には、速度と正確さを追跡する実際のタイピングゲームを作成できるようになります。そして何よりも、これまで使ったすべてのインタラクティブなウェブサイトを支える基本的な概念を理解できるようになります。それでは始めましょう！

## 講義前のクイズ

[講義前のクイズ](https://ff-quizzes.netlify.app/web/quiz/21)

## イベント駆動型プログラミング

お気に入りのアプリやウェブサイトについて考えてみてください - それが生き生きとして反応するように感じるのはなぜでしょうか？それは、あなたの行動にどのように反応するかにかかっています！タップ、クリック、スワイプ、またはキー入力のたびに「イベント」と呼ばれるものが発生し、ウェブ開発の本当の魔法がそこにあります。

ウェブプログラミングが面白い理由はここにあります：誰かがボタンをクリックしたり、テキストボックスに入力を始めたりするタイミングを予測することはできません。すぐにクリックするかもしれないし、5分待つかもしれないし、全くクリックしないかもしれません！この予測不可能性のために、コードの書き方を異なる視点で考える必要があります。

レシピのように上から下へと実行されるコードを書く代わりに、何かが起こるのをじっと待つコードを書くのです。これは、1800年代の電信オペレーターが機械のそばに座り、ワイヤーを通じてメッセージが届く瞬間に応答する準備をしていたのと似ています。

では、「イベント」とは具体的に何でしょうか？簡単に言えば、それは何かが起こることです！ボタンをクリックする - それがイベントです。文字を入力する - それもイベントです。マウスを動かす - これもまたイベントです。

イベント駆動型プログラミングでは、コードを設定して待機し、応答することができます。特定のことが起こるのを待つ特別な関数、**イベントリスナー**を作成し、それが起こったときにすぐに動作します。

イベントリスナーをコードのためのドアベルのように考えてみてください。ドアベルを設定します（`addEventListener()`）、どんな音を聞くべきかを伝えます（例えば「クリック」や「キー入力」）、そして誰かが鳴らしたときに何をするべきかを指定します（あなたのカスタム関数）。

**イベントリスナーの仕組み:**
- **特定のユーザーアクション**（クリック、キー入力、マウス移動など）を待機
- **指定されたイベントが発生したときに**カスタムコードを実行
- **ユーザーの操作に即座に応答**し、シームレスな体験を提供
- **異なるリスナーを使用して**同じ要素で複数のイベントを処理

> **NOTE:** イベントリスナーを作成する方法はたくさんあります。無名関数を使用したり、名前付き関数を作成したりできます。また、`click`プロパティを設定したり、`addEventListener()`を使用したりするなど、さまざまなショートカットがあります。この演習では、`addEventListener()`と無名関数に焦点を当てます。これはおそらくウェブ開発者が最もよく使う技術であり、最も柔軟性があります。`addEventListener()`はすべてのイベントに対応し、イベント名をパラメータとして提供できます。

### よく使われるイベント

ウェブブラウザは、リスニング可能なさまざまなイベントを提供していますが、ほとんどのインタラクティブなアプリケーションは、ほんの一握りの基本的なイベントに依存しています。これらのコアイベントを理解することで、洗練されたユーザーインタラクションを構築する基盤を得ることができます。

アプリケーションを作成する際にリスニング可能な[多数のイベント](https://developer.mozilla.org/docs/Web/Events)があります。基本的に、ユーザーがページ上で行うすべての操作がイベントを発生させます。これにより、ユーザーが望む体験を提供するための大きな力を得ることができます。幸いなことに、通常はほんの一握りのイベントだけで十分です。以下は、一般的なイベントのいくつかです（ゲーム作成時に使用する2つを含む）:

| イベント | 説明 | 主な使用例 |
|---------|------|------------|
| `click` | ユーザーが何かをクリックした | ボタン、リンク、インタラクティブな要素 |
| `contextmenu` | ユーザーが右クリックした | カスタム右クリックメニュー |
| `select` | ユーザーがテキストを選択した | テキスト編集、コピー操作 |
| `input` | ユーザーがテキストを入力した | フォーム検証、リアルタイム検索 |

**これらのイベントタイプを理解する:**
- **特定の要素に対するユーザーの操作時にトリガーされる**
- **イベントオブジェクトを通じてユーザーの操作に関する詳細情報を提供**
- **レスポンシブでインタラクティブなウェブアプリケーションを作成可能**
- **異なるブラウザやデバイスで一貫して動作**

## ゲーム作成

イベントの仕組みを理解したところで、その知識を活用して何か役立つものを作りましょう。イベント処理を実演しながら、重要な開発スキルを身につけるタイピング速度ゲームを作成します。

JavaScriptのイベントの仕組みを探るためにゲームを作成します。このゲームではプレイヤーのタイピングスキルをテストしますが、これはすべての開発者が持つべき重要なスキルの1つです。豆知識：今日私たちが使っているQWERTYキーボードのレイアウトは、実は1870年代にタイプライター用に設計されたものです。そして、良いタイピングスキルは今日のプログラマーにとっても非常に価値があります！ゲームの全体的な流れは以下のようになります:

```mermaid
flowchart TD
    A[Player clicks Start] --> B[Random quote displays]
    B --> C[Player types in textbox]
    C --> D{Word complete?}
    D -->|Yes| E[Highlight next word]
    D -->|No| F{Correct so far?}
    F -->|Yes| G[Keep normal styling]
    F -->|No| H[Show error styling]
    E --> I{Quote complete?}
    I -->|No| C
    I -->|Yes| J[Show success message with time]
    G --> C
    H --> C
```

**ゲームの仕組み:**
- **開始** プレイヤーがスタートボタンをクリックするとランダムな引用文が表示される
- **追跡** プレイヤーのタイピング進捗をリアルタイムで単語ごとに追跡
- **ハイライト** 現在の単語を強調表示してプレイヤーの焦点を誘導
- **即時フィードバック** タイピングエラーに対する視覚的なフィードバックを提供
- **計算** 引用文が完了したら合計時間を表示

それではゲームを作成しながら、イベントについて学びましょう！

### ファイル構成

コードを書く前に、まず整理しましょう！最初からきれいなファイル構成を整えることで、後々の頭痛を防ぎ、プロジェクトをよりプロフェッショナルにすることができます 😊

今回は、`index.html`（ページ構造用）、`script.js`（ゲームロジック用）、`style.css`（見た目を良くするため）という3つのファイルだけを使ってシンプルに進めます。これらはほとんどのウェブサイトを支える基本的な三本柱です！

**コンソールまたはターミナルウィンドウを開き、以下のコマンドを実行して新しいフォルダを作成してください:**

```bash
# Linux or macOS
mkdir typing-game && cd typing-game

# Windows
md typing-game && cd typing-game
```

**これらのコマンドが行うこと:**
- **新しいディレクトリ** `typing-game` を作成し、プロジェクトファイルを格納
- **自動的に**新しく作成したディレクトリに移動
- **ゲーム開発のための**クリーンな作業スペースを設定

**Visual Studio Codeを開く:**

```bash
code .
```

**このコマンドの効果:**
- **現在のディレクトリで**Visual Studio Codeを起動
- **プロジェクトフォルダを**エディタで開く
- **必要な開発ツールにアクセス可能**

**Visual Studio Codeで以下の名前の3つのファイルをフォルダに追加してください:**
- `index.html` - ゲームの構造とコンテンツを含む
- `script.js` - ゲームロジックとイベントリスナーを処理
- `style.css` - 見た目やスタイリングを定義

## ユーザーインターフェースの作成

次に、ゲームのアクションがすべて行われる舞台を作りましょう！これは、宇宙船のコントロールパネルを設計するようなものです - プレイヤーが必要とするすべてが期待通りの場所にあることを確認する必要があります。

ゲームに実際に必要なものを考えてみましょう。タイピングゲームをプレイするとしたら、画面に何が表示されていると嬉しいでしょうか？以下が必要なものです:

| UI要素 | 目的 | HTML要素 |
|--------|------|----------|
| 引用文表示 | タイプするテキストを表示 | `<p>` with `id="quote"` |
| メッセージエリア | ステータスや成功メッセージを表示 | `<p>` with `id="message"` |
| テキスト入力 | プレイヤーが引用文を入力する場所 | `<input>` with `id="typed-value"` |
| スタートボタン | ゲームを開始 | `<button>` with `id="start"` |

**UI構造の理解:**
- **コンテンツを論理的に**上から下へ整理
- **JavaScriptでターゲットにするために**要素にユニークなIDを割り当て
- **明確な視覚的階層を提供**し、ユーザー体験を向上
- **アクセシビリティのために**セマンティックHTML要素を含む

これらの要素にはIDが必要ですので、JavaScriptで操作できるようにします。また、作成するCSSとJavaScriptファイルへの参照も追加します。

新しいファイル`index.html`を作成し、以下のHTMLを追加してください:

```html
<!-- inside index.html -->
<html>
<head>
  <title>Typing game</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Typing game!</h1>
  <p>Practice your typing skills with a quote from Sherlock Holmes. Click **start** to begin!</p>
  <p id="quote"></p> <!-- This will display our quote -->
  <p id="message"></p> <!-- This will display any status messages -->
  <div>
    <input type="text" aria-label="current word" id="typed-value" /> <!-- The textbox for typing -->
    <button type="button" id="start">Start</button> <!-- To start the game -->
  </div>
  <script src="script.js"></script>
</body>
</html>
```

**このHTML構造が達成すること:**
- **CSSスタイルシートを** `<head>` にリンク
- **ユーザー向けの明確な見出しと指示を作成**
- **動的コンテンツ用に特定のIDを持つプレースホルダー段落を設定**
- **アクセシビリティ属性を持つ入力フィールドを含む**
- **ゲームをトリガーするスタートボタンを提供**
- **最適なパフォーマンスのために**JavaScriptファイルを最後に読み込む

### アプリケーションの起動

開発中に頻繁にアプリケーションをテストすることで、問題を早期に発見し、リアルタイムで進捗を確認できます。Live Serverは、ファイルを保存するたびにブラウザを自動的に更新してくれる非常に便利なツールです。

開発は常に反復的に行うのがベストです。アプリケーションを起動してみましょう。Visual Studio Codeには[Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer&WT.mc_id=academic-77807-sagibbon)という素晴らしい拡張機能があります。この拡張機能は、アプリケーションをローカルでホストし、ファイルを保存するたびにブラウザを更新してくれます。

**[Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer&WT.mc_id=academic-77807-sagibbon)をインストールするには、リンクをクリックして「インストール」を選択してください:**

**インストール中に起こること:**
- **ブラウザが**Visual Studio Codeを開くよう促す
- **拡張機能のインストールプロセスを案内**
- **Visual Studio Codeの再起動が必要になる場合あり**

**インストール後、Visual Studio CodeでCtrl-Shift-P（またはCmd-Shift-P）をクリックしてコマンドパレットを開きます:**

**コマンドパレットの理解:**
- **すべてのVS Codeコマンドに**迅速にアクセス可能
- **入力中に**コマンドを検索
- **開発を迅速化する**キーボードショートカットを提供

**「Live Server: Open with Live Server」と入力します:**

**Live Serverの機能:**
- **プロジェクトのローカル開発サーバーを開始**
- **ファイルを保存するたびにブラウザを自動更新**
- **ローカルURL（通常は`localhost:5500`）からファイルを提供**

**ブラウザを開き、`https://localhost:5500`に移動します:**

作成したページが表示されるはずです！次に機能を追加していきましょう。

## CSSの追加

次に、見た目を良くしましょう！視覚的なフィードバックは、コンピューティングの初期からユーザーインターフェースにとって重要な役割を果たしてきました。1980年代には、即時の視覚的フィードバックがユーザーのパフォーマンスを大幅に向上させ、エラーを減少させることが研究によって明らかになりました。これこそが私たちが作りたいものです。

ゲームでは何が起こっているのかを明確にする必要があります。プレイヤーは、どの単語を入力すべきかをすぐに知るべきであり、間違いを犯した場合はすぐにそれを確認できるべきです。シンプルで効果的なスタイリングを作成しましょう:

新しいファイル`style.css`を作成し、以下の構文を追加してください。

```css
/* inside style.css */
.highlight {
  background-color: yellow;
}

.error {
  background-color: lightcoral;
  border: red;
}
```

**これらのCSSクラスの理解:**
- **現在の単語を黄色の背景で強調表示し、明確な視覚的ガイダンスを提供**
- **タイピングエラーをライトコーラルの背景色で示す**
- **ユーザーのタイピングフローを妨げることなく即時フィードバックを提供**
- **アクセシビリティと明確な視覚的コミュニケーションのためにコントラストのある色を使用**

✅ CSSに関しては、ページのレイアウトを自由にカスタマイズできます。少し時間をかけてページをより魅力的にしてみましょう:

- 別のフォントを選ぶ
- ヘッダーを色付けする
- アイテムのサイズを変更する

## JavaScript

ここからが本番です！🎉 HTML構造とCSSスタイリングは整いましたが、現時点ではゲームは美しい車のようなもので、エンジンがありません。JavaScriptがそのエンジンになります - これがすべてを実際に動かし、プレイヤーの操作に反応するようにします。

ここであなたの作品が命を吹き込まれるのを目の当たりにするでしょう。段階的に進めていくので、圧倒されることはありません:

| ステップ | 目的 | 学べること |
|----------|------|------------|
| [定数の作成](../../../../4-typing-game/typing-game) | 引用文とDOM参照を設定 | 変数管理とDOM選択 |
| [ゲーム開始のイベントリスナー](../../../../4-typing-game/typing-game) | ゲーム初期化を処理 | イベント処理とUI更新 |
| [タイピングのイベントリスナー](../../../../4-typing-game/typing-game)
| 引用の配列 | ゲーム内のすべての可能な引用を保存 | `['Quote 1', 'Quote 2', ...]` |
| 単語の配列 | 現在の引用を個々の単語に分割 | `['When', 'you', 'have', ...]` |
| 単語インデックス | プレイヤーが入力している単語を追跡 | `0, 1, 2, 3...` |
| 開始時間 | スコア計算のための経過時間を計算 | `Date.now()` |

**UI要素への参照も必要です:**
| 要素 | ID | 目的 |
|------|----|------|
| テキスト入力 | `typed-value` | プレイヤーが入力する場所 |
| 引用表示 | `quote` | 入力する引用を表示 |
| メッセージエリア | `message` | 状況更新を表示 |

```javascript
// inside script.js
// all of our quotes
const quotes = [
    'When you have eliminated the impossible, whatever remains, however improbable, must be the truth.',
    'There is nothing more deceptive than an obvious fact.',
    'I ought to know by this time that when a fact appears to be opposed to a long train of deductions it invariably proves to be capable of bearing some other interpretation.',
    'I never make exceptions. An exception disproves the rule.',
    'What one man can invent another can discover.',
    'Nothing clears up a case so much as stating it to another person.',
    'Education never ends, Watson. It is a series of lessons, with the greatest for the last.',
];
// store the list of words and the index of the word the player is currently typing
let words = [];
let wordIndex = 0;
// the starting time
let startTime = Date.now();
// page elements
const quoteElement = document.getElementById('quote');
const messageElement = document.getElementById('message');
const typedValueElement = document.getElementById('typed-value');
```

**このセットアップコードが達成することの内訳:**
- **保存**: `const`を使用してシャーロック・ホームズの引用の配列を保存（引用は変更されないため）
- **初期化**: ゲームプレイ中に更新される追跡変数を`let`で初期化
- **取得**: `document.getElementById()`を使用してDOM要素への参照を効率的に取得
- **セットアップ**: 明確で説明的な変数名を使用してゲーム機能の基盤を構築
- **整理**: 関連するデータと要素を論理的に整理し、コードの保守性を向上

✅ ゲームにさらに引用を追加してみましょう

> 💡 **プロのヒント**: `document.getElementById()`を使用してコード内でいつでも要素を取得できます。これらの要素を頻繁に参照するため、文字列リテラルのタイプミスを避けるために定数を使用します。[Vue.js](https://vuejs.org/)や[React](https://reactjs.org/)のようなフレームワークは、コードの集中管理をより効率的に行うのに役立ちます。
>
**このアプローチが非常に効果的な理由:**
- **防止**: 要素を複数回参照する際のスペルミス
- **改善**: 説明的な定数名によるコードの読みやすさ
- **有効化**: オートコンプリートやエラーチェックによるIDEサポートの向上
- **簡易化**: 後で要素IDが変更された場合のリファクタリング

`const`、`let`、`var`の使用方法に関する動画を視聴してみましょう

[![変数の種類](https://img.youtube.com/vi/JNIXfGiDWM8/0.jpg)](https://youtube.com/watch?v=JNIXfGiDWM8 "変数の種類")

> 🎥 上の画像をクリックして変数に関する動画を視聴してください。

### スタートロジックを追加

ここからすべてが動き出します！🚀 初めての本格的なイベントリスナーを記述する準備が整いました。ボタンがクリックされたときにコードが反応するのを見るのはとても満足感があります。

考えてみてください: どこかでプレイヤーが「スタート」ボタンをクリックする瞬間が来ます。その時、あなたのコードは準備ができていなければなりません。いつクリックされるかはわかりません - すぐかもしれないし、コーヒーを飲んだ後かもしれません - でもクリックされたら、ゲームが動き出します。

ユーザーが`start`をクリックしたら、引用を選択し、ユーザーインターフェースをセットアップし、現在の単語とタイミングの追跡をセットアップする必要があります。以下は追加する必要があるJavaScriptです。スクリプトブロックの後に説明します。

```javascript
// at the end of script.js
document.getElementById('start').addEventListener('click', () => {
  // get a quote
  const quoteIndex = Math.floor(Math.random() * quotes.length);
  const quote = quotes[quoteIndex];
  // Put the quote into an array of words
  words = quote.split(' ');
  // reset the word index for tracking
  wordIndex = 0;

  // UI updates
  // Create an array of span elements so we can set a class
  const spanWords = words.map(function(word) { return `<span>${word} </span>`});
  // Convert into string and set as innerHTML on quote display
  quoteElement.innerHTML = spanWords.join('');
  // Highlight the first word
  quoteElement.childNodes[0].className = 'highlight';
  // Clear any prior messages
  messageElement.innerText = '';

  // Setup the textbox
  // Clear the textbox
  typedValueElement.value = '';
  // set focus
  typedValueElement.focus();
  // set the event handler

  // Start the timer
  startTime = new Date().getTime();
});
```

**コードを論理的なセクションに分解してみましょう:**

**📊 単語追跡のセットアップ:**
- **選択**: `Math.floor()`と`Math.random()`を使用してランダムな引用を選択
- **変換**: 引用を`split(' ')`で個々の単語の配列に変換
- **リセット**: プレイヤーが最初の単語から始めるため`wordIndex`を0にリセット
- **準備**: 新しいラウンドのゲーム状態を準備

**🎨 UIのセットアップと表示:**
- **作成**: `<span>`要素の配列を作成し、各単語を個別にスタイリング
- **結合**: スパン要素を効率的なDOM更新のために単一の文字列に結合
- **ハイライト**: 最初の単語を`highlight` CSSクラスを追加して強調表示
- **クリア**: 前回のゲームメッセージをクリアしてクリーンな状態を提供

**⌨️ テキストボックスの準備:**
- **クリア**: 入力フィールド内の既存のテキストをクリア
- **フォーカス設定**: プレイヤーがすぐに入力を開始できるようにテキストボックスにフォーカスを設定
- **準備**: 新しいゲームセッションのために入力エリアを準備

**⏱️ タイマーの初期化:**
- **取得**: `new Date().getTime()`を使用して現在のタイムスタンプを取得
- **計算**: タイピング速度と完了時間を正確に計算できるようにする
- **開始**: ゲームセッションのパフォーマンストラッキングを開始

### タイピングロジックを追加

ここでゲームの核心に取り組みます！最初は少し多く感じるかもしれませんが、すべての部分を一緒に見ていくと、どれほど論理的であるかがわかります。

ここで構築するのは非常に洗練されたものです: 誰かが文字を入力するたびに、コードが入力内容を確認し、フィードバックを提供し、次に何をすべきかを決定します。これは1970年代のWordStarのような初期のワードプロセッサがタイピストにリアルタイムのフィードバックを提供した方法に似ています。

```javascript
// at the end of script.js
typedValueElement.addEventListener('input', () => {
  // Get the current word
  const currentWord = words[wordIndex];
  // get the current value
  const typedValue = typedValueElement.value;

  if (typedValue === currentWord && wordIndex === words.length - 1) {
    // end of sentence
    // Display success
    const elapsedTime = new Date().getTime() - startTime;
    const message = `CONGRATULATIONS! You finished in ${elapsedTime / 1000} seconds.`;
    messageElement.innerText = message;
  } else if (typedValue.endsWith(' ') && typedValue.trim() === currentWord) {
    // end of word
    // clear the typedValueElement for the new word
    typedValueElement.value = '';
    // move to the next word
    wordIndex++;
    // reset the class name for all elements in quote
    for (const wordElement of quoteElement.childNodes) {
      wordElement.className = '';
    }
    // highlight the new word
    quoteElement.childNodes[wordIndex].className = 'highlight';
  } else if (currentWord.startsWith(typedValue)) {
    // currently correct
    // highlight the next word
    typedValueElement.className = '';
  } else {
    // error state
    typedValueElement.className = 'error';
  }
});
```

**タイピングロジックの流れを理解する:**

この関数はウォーターフォールアプローチを使用し、最も具体的な条件から最も一般的な条件までをチェックします。それぞれのシナリオを分解してみましょう:

```mermaid
flowchart TD
    A[Player types character] --> B[Get current word and typed value]
    B --> C{Quote complete?}
    C -->|Yes| D[Show completion message with time]
    C -->|No| E{Word complete with space?}
    E -->|Yes| F[Clear input, move to next word, update highlight]
    E -->|No| G{Typing correctly so far?}
    G -->|Yes| H[Remove error styling]
    G -->|No| I[Show error styling]
```

**🏁 引用完了（シナリオ1）:**
- **確認**: 入力値が現在の単語と一致し、かつ最後の単語であるかどうか
- **計算**: 開始時間から現在時間を引いて経過時間を計算
- **変換**: ミリ秒を秒に変換（1,000で割る）
- **表示**: 完了時間を含む祝福メッセージを表示

**✅ 単語完了（シナリオ2）:**
- **検出**: 入力がスペースで終わると単語完了を検出
- **検証**: トリムされた入力が現在の単語と完全に一致するか確認
- **クリア**: 次の単語のために入力フィールドをクリア
- **進行**: `wordIndex`をインクリメントして次の単語に進む
- **更新**: すべてのクラスを削除し、新しい単語を強調表示

**📝 タイピング進行中（シナリオ3）:**
- **確認**: 現在の単語が入力された内容で始まるかどうかを検証
- **削除**: エラースタイリングを削除して入力が正しいことを示す
- **許可**: 中断せずにタイピングを続ける

**❌ エラー状態（シナリオ4）:**
- **トリガー**: 入力されたテキストが期待される単語の始まりと一致しない場合
- **適用**: 即時の視覚的フィードバックを提供するためにエラーCSSクラスを適用
- **支援**: プレイヤーが迅速に間違いを特定し修正できるようにする

## アプリケーションをテストする

あなたが達成したことを見てください！🎉 イベント駆動型プログラミングを使用してゼロから実際に動作するタイピングゲームを構築しました。これを達成するのは簡単なことではありません！

次はテストフェーズです！期待通りに動作するでしょうか？何か見落としはないでしょうか？ここで重要なのは、すぐに完璧に動作しない場合でも、それは完全に正常であるということです。経験豊富な開発者でも定期的にコードにバグを見つけます。それは開発プロセスの一部です！

`start`をクリックして、タイピングを始めてみてください！以前見たアニメーションのように動作するはずです。

![ゲームの動作アニメーション](../../../../4-typing-game/images/demo.gif)

**アプリケーションでテストするべきこと:**
- **確認**: スタートをクリックするとランダムな引用が表示されるか
- **確認**: タイピングすると現在の単語が正しく強調表示されるか
- **確認**: 間違ったタイピングでエラースタイリングが表示されるか
- **確認**: 単語を完了すると強調表示が正しく進むか
- **確認**: 引用を完了すると完了メッセージとタイミングが表示されるか

**一般的なデバッグのヒント:**
- **確認**: ブラウザのコンソール（F12）でJavaScriptエラーをチェック
- **確認**: すべてのファイル名が正確に一致しているか（大文字小文字を区別）
- **確認**: Live Serverが正しく動作し、リフレッシュされているか
- **テスト**: ランダム選択が機能するかを確認するために異なる引用を試す

---

## GitHub Copilot Agentチャレンジ 🎮

Agentモードを使用して次のチャレンジを完了してください:

**説明:** プレイヤーのパフォーマンスに基づいてゲームを調整する難易度システムを実装してタイピングゲームを拡張します。このチャレンジは、高度なイベント処理、データ分析、動的UI更新を練習するのに役立ちます。

**プロンプト:** タイピングゲームに以下を実装してください:
1. プレイヤーのタイピング速度（1分あたりの単語数）と正確性のパーセンテージを追跡
2. 自動的に3つの難易度レベルに調整: 簡単（シンプルな引用）、中級（現在の引用）、難しい（句読点を含む複雑な引用）
3. 現在の難易度レベルとプレイヤーの統計をUIに表示
4. 3回連続で良好なパフォーマンスを達成すると難易度を上げるストリークカウンターを実装
5. 難易度の変化を示す視覚的フィードバック（色、アニメーション）を追加

必要なHTML要素、CSSスタイル、およびJavaScript関数を追加してこの機能を実装してください。適切なエラーハンドリングを含め、ゲームが適切なARIAラベルでアクセシブルであることを確認してください。

[agent modeについて詳しくはこちら](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)

## 🚀 チャレンジ

タイピングゲームを次のレベルに進化させる準備はできましたか？イベント処理とDOM操作の理解を深めるために、これらの高度な機能を実装してみてください:

**さらに機能を追加する:**

| 機能 | 説明 | 練習するスキル |
|------|------|---------------|
| **入力制御** | 完了時に`input`イベントリスナーを無効化し、ボタンがクリックされたときに再有効化 | イベント管理と状態制御 |
| **UI状態管理** | プレイヤーが引用を完了したときにテキストボックスを無効化 | DOMプロパティ操作 |
| **モーダルダイアログ** | 成功メッセージを表示するモーダルダイアログボックスを表示 | 高度なUIパターンとアクセシビリティ |
| **ハイスコアシステム** | `localStorage`を使用してハイスコアを保存 | ブラウザストレージAPIとデータ永続性 |

**実装のヒント:**
- **調査**: 永続的なストレージのために`localStorage.setItem()`と`localStorage.getItem()`を調べる
- **練習**: イベントリスナーを動的に追加および削除する
- **探索**: HTMLダイアログ要素またはCSSモーダルパターン
- **考慮**: フォームコントロールを無効化および有効化する際のアクセシビリティ

## 講義後のクイズ

[講義後のクイズ](https://ff-quizzes.netlify.app/web/quiz/22)

---

## 🚀 タイピングゲーム習得タイムライン

### ⚡ **次の5分間でできること**
- [ ] 異なる引用でタイピングゲームをテストしてスムーズに動作するか確認
- [ ] CSSスタイリングを試してみる - ハイライトやエラーの色を変更してみる
- [ ] ブラウザのDevTools（F12）を開いてプレイ中にコンソールを確認
- [ ] 自分自身に挑戦して引用をできるだけ早く完了してみる

### ⏰ **この1時間で達成できること**
- [ ] 配列にさらに引用を追加（お気に入りの本や映画から引用してみる）
- [ ] チャレンジセクションのlocalStorageハイスコアシステムを実装
- [ ] 各ゲーム後に表示される1分あたりの単語数計算機を作成
- [ ] 正しいタイピング、エラー、完了時の効果音を追加

### 📅 **1週間の冒険**
- [ ] 友達が並んで競争できるマルチプレイヤーバージョンを構築
- [ ] 引用の複雑さが異なる難易度レベルを作成
- [ ] 引用の完了度を示す進捗バーを追加
- [ ] 個人統計を追跡するユーザーアカウントを実装
- [ ] カスタムテーマをデザインし、ユーザーが好みのスタイリングを選択できるようにする

### 🗓️ **1ヶ月間の変革**
- [ ] 適切な指の配置を段階的に教えるレッスン付きタイピングコースを作成
- [ ] 最もエラーが発生する文字や単語を示す分析を構築
- [ ] 異なる言語やキーボードレイアウトをサポート
- [ ] 文学データベースから引用を取得する教育APIと統合
- [ ] 他の人が使用して楽しめるように拡張されたタイピングゲームを公開

### 🎯 **最終的な振り返りチェックイン**

**次に進む前に、少し時間を取って祝福しましょう:**
- このゲームを構築している間で最も満足感を得た瞬間は何でしたか？
- イベント駆動型プログラミングについて、始めたときと比べてどう感じますか？
- このゲームをユニークなものにするために追加したい機能は何ですか？
- イベント処理の概念を他のプロジェクトにどのように適用する予定ですか？

```mermaid
journey
    title Your Event Programming Confidence Journey
    section Today
      Understanding Events: 3: You
      Building UI: 4: You
      Writing Event Listeners: 5: You
    section This Week
      Adding Features: 4: You
      Debugging Issues: 5: You
      Enhancing UX: 4: You
    section Next Month
      Building Complex Apps: 5: You
      Teaching Others: 5: You
      Creating Frameworks: 5: You
```

> 🌟 **覚えておいてください**: あなたはインタラクティブなウェブサイトやアプリケーションを動かすコアコンセプトをマスターしました。イベント駆動型プログラミングは、ウェブを生き生きとした反応的なものにするものです。ドロップダウンメニュー、入力中に検証するフォーム、クリックに反応するゲームを見るたびに、その背後にある魔法を理解しています。あなたはただコードを学んでいるだけではありません - 直感的で魅力的な体験を

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてご参照ください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤解について、当社は一切の責任を負いません。