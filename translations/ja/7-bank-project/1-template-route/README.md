<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "351678bece18f07d9daa987a881fb062",
  "translation_date": "2025-10-30T23:37:03+00:00",
  "source_file": "7-bank-project/1-template-route/README.md",
  "language_code": "ja"
}
-->
# 銀行アプリを作ろう パート1: WebアプリでのHTMLテンプレートとルート

```mermaid
journey
    title Your Banking App Development Journey
    section SPA Fundamentals
      Understand single-page apps: 3: Student
      Learn template concepts: 4: Student
      Master DOM manipulation: 4: Student
    section Routing Systems
      Implement client-side routing: 4: Student
      Handle browser history: 5: Student
      Create navigation systems: 5: Student
    section Professional Patterns
      Build modular architecture: 5: Student
      Apply best practices: 5: Student
      Create user experiences: 5: Student
```

1969年、アポロ11号の誘導コンピュータが月に向かう際、システム全体を再起動することなく異なるプログラム間を切り替える必要がありました。現代のWebアプリケーションも同様に動作します。すべてを最初から再読み込みすることなく、表示内容を変更します。これにより、今日のユーザーが期待するスムーズで応答性の高い体験が実現します。

従来のWebサイトが操作のたびにページ全体を再読み込みするのに対し、現代のWebアプリは変更が必要な部分だけを更新します。このアプローチは、ミッションコントロールが異なるディスプレイを切り替えながら常に通信を維持する方法に似ており、私たちが期待する流れるような体験を生み出します。

この違いが劇的である理由は以下の通りです：

| 従来のマルチページアプリ | 現代のシングルページアプリ |
|----------------------------|-------------------------|
| **ナビゲーション** | 各画面でページ全体を再読み込み | コンテンツの即時切り替え |
| **パフォーマンス** | HTML全体のダウンロードで遅い | 部分的な更新で高速 |
| **ユーザー体験** | ページのフラッシュが目立つ | スムーズでアプリのような遷移 |
| **データ共有** | ページ間での共有が困難 | 状態管理が容易 |
| **開発** | 複数のHTMLファイルを管理 | 動的テンプレートを持つ単一のHTML |

**進化の理解:**
- **従来のアプリ**は、ナビゲーションごとにサーバーリクエストが必要
- **現代のSPA**は一度読み込むだけで、JavaScriptを使って動的にコンテンツを更新
- **ユーザーの期待**は、瞬時でシームレスな操作を好む
- **パフォーマンスの利点**として、帯域幅の削減と応答速度の向上が挙げられる

このレッスンでは、複数の画面がシームレスに連携する銀行アプリを構築します。科学者が異なる実験のために再構成可能なモジュール式の機器を使用するように、私たちも必要に応じて表示できる再利用可能なコンポーネントとしてHTMLテンプレートを使用します。

HTMLテンプレート（異なる画面の再利用可能な設計図）、JavaScriptルーティング（画面を切り替えるシステム）、およびブラウザの履歴API（戻るボタンが期待通りに動作するようにする）を使用します。これらはReact、Vue、Angularなどのフレームワークで使用される基本的な技術と同じです。

このレッスンの終わりには、プロフェッショナルなシングルページアプリケーションの原則を示す銀行アプリが完成します。

```mermaid
mindmap
  root((Single-Page Applications))
    Architecture
      Template System
      Client-side Routing
      State Management
      Event Handling
    Templates
      Reusable Components
      Dynamic Content
      DOM Manipulation
      Content Switching
    Routing
      URL Management
      History API
      Navigation Logic
      Browser Integration
    User Experience
      Fast Navigation
      Smooth Transitions
      Consistent State
      Modern Interactions
    Performance
      Reduced Server Requests
      Faster Page Transitions
      Efficient Resource Usage
      Better Responsiveness
```

## 講義前のクイズ

[講義前のクイズ](https://ff-quizzes.netlify.app/web/quiz/41)

### 必要なもの

銀行アプリをテストするためにローカルWebサーバーが必要です。心配しないでください、簡単です！ まだセットアップしていない場合は、[Node.js](https://nodejs.org)をインストールし、プロジェクトフォルダから`npx lite-server`を実行してください。この便利なコマンドはローカルサーバーを起動し、ブラウザでアプリを自動的に開きます。

### 準備

コンピュータ上で`bank`という名前のフォルダを作成し、その中に`index.html`という名前のファイルを作成します。このHTML [ボイラープレート](https://en.wikipedia.org/wiki/Boilerplate_code)から始めましょう：

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bank App</title>
  </head>
  <body>
    <!-- This is where you'll work -->
  </body>
</html>
```

**このボイラープレートが提供するもの:**
- **HTML5ドキュメント構造**を適切なDOCTYPE宣言で確立
- **文字エンコーディング**をUTF-8に設定し、国際的なテキストをサポート
- **レスポンシブデザイン**を有効にするビューポートメタタグを設定
- **ブラウザタブに表示される説明的なタイトル**を設定
- **アプリケーションを構築するためのクリーンなボディセクション**を作成

> 📁 **プロジェクト構造のプレビュー**
> 
> **このレッスンの終わりには、プロジェクトは以下のようになります:**
> ```
> bank/
> ├── index.html      <!-- Main HTML with templates -->
> ├── app.js          <!-- Routing and navigation logic -->
> └── style.css       <!-- (Optional for future lessons) -->
> ```
> 
> **ファイルの役割:**
> - **index.html**: すべてのテンプレートを含み、アプリの構造を提供
> - **app.js**: ルーティング、ナビゲーション、テンプレート管理を担当
> - **テンプレート**: ログイン、ダッシュボード、その他の画面のUIを定義

---

## HTMLテンプレート

テンプレートは、Web開発における基本的な問題を解決します。1440年代にグーテンベルクが活版印刷を発明した際、ページ全体を彫る代わりに再利用可能な文字ブロックを作成し、必要に応じて配置できることに気づきました。HTMLテンプレートも同じ原理で動作します。各画面のために個別のHTMLファイルを作成する代わりに、再利用可能な構造を定義し、必要に応じて表示します。

```mermaid
flowchart TD
    A["📋 Template Definition"] --> B["💬 Hidden in DOM"]
    B --> C["🔍 JavaScript Finds Template"]
    C --> D["📋 Clone Template Content"]
    D --> E["🔗 Attach to Visible DOM"]
    E --> F["👁️ User Sees Content"]
    
    G["Login Template"] --> A
    H["Dashboard Template"] --> A
    I["Future Templates"] --> A
    
    style A fill:#e3f2fd
    style D fill:#e8f5e8
    style F fill:#fff3e0
    style B fill:#f3e5f5
```

テンプレートをアプリの異なる部分の設計図と考えてください。建築家が1つの設計図を作成し、同じ部屋を何度も描き直すのではなく何度も使用するように、私たちもテンプレートを一度作成し、必要に応じてインスタンス化します。ブラウザはこれらのテンプレートをJavaScriptがアクティブにするまで非表示にしておきます。

Webページに複数の画面を作成したい場合、1つの解決策は表示したい画面ごとに1つのHTMLファイルを作成することです。しかし、この解決策にはいくつかの不便があります：

- 画面を切り替えるたびにHTML全体を再読み込みする必要があり、遅くなる可能性があります。
- 異なる画面間でデータを共有するのが難しいです。

別のアプローチとして、1つのHTMLファイルだけを持ち、`<template>`要素を使用して複数の[HTMLテンプレート](https://developer.mozilla.org/docs/Web/HTML/Element/template)を定義する方法があります。テンプレートは再利用可能なHTMLブロックで、ブラウザによって表示されず、JavaScriptを使用して実行時にインスタンス化する必要があります。

### 作ってみよう

ログインページとダッシュボードの2つの主要な画面を持つ銀行アプリを作成します。まず、HTMLボディにプレースホルダー要素を追加します。ここに異なる画面がすべて表示されます：

```html
<div id="app">Loading...</div>
```

**このプレースホルダーの理解:**
- **IDが"app"のコンテナ**を作成し、すべての画面を表示
- **JavaScriptが最初の画面を初期化するまで**、読み込みメッセージを表示
- **動的コンテンツのための単一のマウントポイント**を提供
- **`document.getElementById()`を使用してJavaScriptから簡単にターゲット可能**

> 💡 **プロのヒント**: この要素の内容は置き換えられるため、アプリの読み込み中に表示されるメッセージやインジケーターを入れることができます。

次に、ログインページのHTMLテンプレートを追加します。ここでは、タイトルとナビゲーションに使用するリンクを含むセクションを追加します。

```html
<template id="login">
  <h1>Bank App</h1>
  <section>
    <a href="/dashboard">Login</a>
  </section>
</template>
```

**このログインテンプレートの内訳:**
- **JavaScriptでターゲットにするための**一意の識別子"login"を持つテンプレートを定義
- **アプリのブランドを確立する**メイン見出しを含む
- **関連するコンテンツをグループ化するための**セマンティックな`<section>`要素を含む
- **ユーザーをダッシュボードにルートするための**ナビゲーションリンクを提供

次に、ダッシュボードページのHTMLテンプレートを追加します。このページには以下のセクションが含まれます：

- タイトルとログアウトリンクを含むヘッダー
- 銀行口座の現在の残高
- トランザクションを表示するテーブル

```html
<template id="dashboard">
  <header>
    <h1>Bank App</h1>
    <a href="/login">Logout</a>
  </header>
  <section>
    Balance: 100$
  </section>
  <section>
    <h2>Transactions</h2>
    <table>
      <thead>
        <tr>
          <th>Date</th>
          <th>Object</th>
          <th>Amount</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </section>
</template>
```

**このダッシュボードの各部分を理解する:**
- **ナビゲーションを含むセマンティックな`<header>`要素でページを構成**
- **画面全体で一貫したアプリのタイトルを表示**
- **ログイン画面に戻るためのログアウトリンクを提供**
- **専用セクションで現在の口座残高を表示**
- **適切に構造化されたHTMLテーブルを使用してトランザクションデータを整理**
- **日付、項目、金額の列のテーブルヘッダーを定義**
- **後で動的コンテンツを挿入するためにテーブル本体を空にしておく**

> 💡 **プロのヒント**: HTMLテンプレートを作成する際、見た目を確認したい場合は、`<template>`と`</template>`行を`<!-- -->`で囲んでコメントアウトすることができます。

### 🔄 **教育的チェックイン**
**テンプレートシステムの理解**: JavaScriptを実装する前に、以下を確認してください：
- ✅ テンプレートが通常のHTML要素とどう異なるか
- ✅ テンプレートがJavaScriptによってアクティブ化されるまで非表示である理由
- ✅ テンプレートにおけるセマンティックHTML構造の重要性
- ✅ テンプレートが再利用可能なUIコンポーネントをどのように可能にするか

**簡単な自己テスト**: HTMLから`<template>`タグを削除するとどうなりますか？
*答え: コンテンツが即座に表示され、テンプレート機能が失われます*

**アーキテクチャの利点**: テンプレートは以下を提供します：
- **再利用性**: 1つの定義で複数のインスタンス
- **パフォーマンス**: 冗長なHTML解析が不要
- **保守性**: UI構造の集中管理
- **柔軟性**: 動的なコンテンツ切り替え

✅ なぜテンプレートに`id`属性を使用するのでしょうか？クラスのような他のものを使用することは可能でしょうか？

## JavaScriptでテンプレートを動かす

次に、テンプレートを機能させる必要があります。3Dプリンターがデジタル設計図を物理的なオブジェクトに変えるように、JavaScriptは隠されたテンプレートを可視化し、ユーザーが見て操作できるインタラクティブな要素を作成します。

このプロセスは、現代のWeb開発の基礎を形成する3つの一貫したステップに従います。このパターンを理解すれば、多くのフレームワークやライブラリでそれを認識できるようになります。

現在のHTMLファイルをブラウザで試してみると、`Loading...`が表示されたままになります。これは、HTMLテンプレートをインスタンス化して表示するためのJavaScriptコードを追加する必要があるためです。

テンプレートのインスタンス化は通常、次の3つのステップで行われます：

1. DOM内のテンプレート要素を取得します。例えば、[`document.getElementById`](https://developer.mozilla.org/docs/Web/API/Document/getElementById)を使用します。
2. テンプレート要素を[`cloneNode`](https://developer.mozilla.org/docs/Web/API/Node/cloneNode)を使用して複製します。
3. 複製した要素を、例えば[`appendChild`](https://developer.mozilla.org/docs/Web/API/Node/appendChild)を使用して、可視要素の下にアタッチします。

```mermaid
flowchart TD
    A[🔍 Step 1: Find Template] --> B[📋 Step 2: Clone Template]
    B --> C[🔗 Step 3: Attach to DOM]
    
    A1["document.getElementById('login')"] --> A
    B1["template.content.cloneNode(true)"] --> B  
    C1["app.appendChild(view)"] --> C
    
    C --> D[👁️ Template Visible to User]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#e8f5e8
    style D fill:#fff3e0
```

**プロセスの視覚的な内訳:**
- **ステップ1**: DOM構造内の隠されたテンプレートを見つける
- **ステップ2**: 安全に変更可能な作業コピーを作成
- **ステップ3**: コピーを可視ページエリアに挿入
- **結果**: ユーザーが操作できる機能的な画面が表示される

✅ なぜテンプレートをDOMにアタッチする前に複製する必要があるのでしょうか？このステップを省略した場合、何が起こると思いますか？

### タスク

プロジェクトフォルダに`app.js`という新しいファイルを作成し、そのファイルをHTMLの`<head>`セクションにインポートします：

```html
<script src="app.js" defer></script>
```

**このスクリプトインポートの理解:**
- **JavaScriptファイルをHTMLドキュメントにリンク**
- **`defer`属性を使用して、スクリプトがHTML解析後に実行されるようにする**
- **スクリプト実行前にすべてのDOM要素にアクセス可能にする**
- **スクリプトの読み込みとパフォーマンスに関する最新のベストプラクティスに従う**

次に、`app.js`で新しい関数`updateRoute`を作成します：

```js
function updateRoute(templateId) {
  const template = document.getElementById(templateId);
  const view = template.content.cloneNode(true);
  const app = document.getElementById('app');
  app.innerHTML = '';
  app.appendChild(view);
}
```

**ステップごとの説明:**
- **一意のIDを使用してテンプレート要素を見つける**
- **`cloneNode(true)`を使用してテンプレートの内容を深くコピー**
- **コンテンツを表示するアプリコンテナを見つける**
- **アプリコンテナから既存のコンテンツをクリア**
- **複製したテンプレートの内容を可視DOMに挿入**

次に、この関数をテンプレートの1つで呼び出し、結果を確認してください。

```js
updateRoute('login');
```

**この関数呼び出しが達成すること:**
- **テンプレートIDをパラメータとして渡すことでログインテンプレートをアクティブ化**
- **異なるアプリ画面間をプログラム的に切り替える方法を示す**
- **"Loading..."メッセージの代わりにログイン画面を表示**

✅ このコード`app.innerHTML = '';`の目的は何ですか？これがないとどうなりますか？

## ルートの作成

ルーティングは、URLを適切なコンテンツに接続することです。初期の電話交換手がスイッチボードを使って通話を接続したように、WebルーティングもURLリクエストを受け取り、どのコンテンツを表示するかを決定します。

```mermaid
flowchart LR
    A["🌐 URL Path<br/>/dashboard"] --> B["🗺️ Routes Object<br/>Lookup"]
    B --> C["🎯 Template ID<br/>'dashboard'"]
    C --> D["📌 Find Template<br/>getElementById"]
    D --> E["👁️ Display Screen<br/>Clone & Append"]
    
    F["📍 /login"] --> G["🎯 'login'"]
    H["📍 /unknown"] --> I["❌ Not Found"]
    I --> J["🔄 Redirect to /login"]
    
    style B fill:#e3f2fd
    style E fill:#e8f5e8
    style I fill:#ffebee
    style J fill:#fff3e0
```

従来は、Webサーバーが異なるURLに対して異なるHTMLファイルを提供していました。私たちはシングルページアプリを構築しているため、このルーティングをJavaScriptで自分たちで処理する必要があります。このアプローチにより、ユーザー体験とパフォーマンスをより細かく制御できます。

```mermaid
flowchart LR
    A["🌐 URL Path<br/>/dashboard"] --> B["🗺️ Routes Object<br/>Lookup"]
    B --> C["🎯 Template ID<br/>'dashboard'"]
    C --> D["📄 Find Template<br/>getElementById"]
    D --> E["👁️ Display Screen<br/>Clone & Append"]
    
    F["📍 /login"] --> G["🎯 'login'"]
    H["📍 /unknown"] --> I["❌ Not Found"]
    I --> J["🔄 Redirect to /login"]
    
    style B fill:#e3f2fd
    style E fill:#e8f5e8
    style I fill:#ffebee
    style J fill:#fff3e0
```

**ルーティングフローの理解:**
- **URLの変更**がルート設定の検索をトリガー
- **有効なルート**が特定のテンプレートIDにマッピングされる
- **無効なルート**がフォールバック動作をトリガーし、壊れた状態を防ぐ
- **テンプレートのレンダリング**は、前述の3ステッププロセスに従う

Webアプリについて話す際、*ルーティング*とは、**URL**を表示すべき特定の画面にマッピングする意図を指します。複数のHTMLファイルを持つWebサイトでは、ファイルパスがURLに反映されるため、これは自動的に行われます。例えば、プロジェクトフォルダに以下のファイルがある場合：

```
mywebsite/index.html
mywebsite/login.html
mywebsite/admin/index.html
```

`mywebsite`をルートとしてWebサーバーを作成すると、URLマッピングは次のようになります：

```
https://site.com            --> mywebsite/index.html
https://site.com/login.html --> mywebsite/login.html
https://site.com/admin/     --> mywebsite/admin/index.html
```

しかし、私た
さて、`updateRoute`関数を少し変更しましょう。`templateId`を直接引数として渡すのではなく、まず現在のURLを確認し、次にマップを使用して対応するテンプレートIDの値を取得する方法にします。[`window.location.pathname`](https://developer.mozilla.org/docs/Web/API/Location/pathname)を使用すると、URLのパス部分だけを取得できます。

```js
function updateRoute() {
  const path = window.location.pathname;
  const route = routes[path];

  const template = document.getElementById(route.templateId);
  const view = template.content.cloneNode(true);
  const app = document.getElementById('app');
  app.innerHTML = '';
  app.appendChild(view);
}
```

**ここでの処理の内訳:**
- **抽出**: `window.location.pathname`を使用してブラウザのURLから現在のパスを取得
- **検索**: ルートオブジェクト内で対応するルート設定を検索
- **取得**: ルート設定からテンプレートIDを取得
- **実行**: 以前と同じテンプレートレンダリングプロセスを実行
- **構築**: URLの変更に応じて動的に反応するシステムを作成

ここでは宣言したルートを対応するテンプレートにマッピングしました。ブラウザでURLを手動で変更して、正しく動作するか試してみてください。

✅ 不明なパスをURLに入力するとどうなるでしょうか？これをどのように解決できるでしょうか？

## ナビゲーションの追加

ルーティングが確立されたら、ユーザーがアプリ内を移動する方法が必要です。従来のウェブサイトではリンクをクリックするとページ全体がリロードされますが、URLとコンテンツをページをリロードせずに更新したいと考えています。これにより、デスクトップアプリケーションが異なるビュー間を切り替えるようなスムーズな体験が得られます。

2つのことを調整する必要があります。ユーザーがページをブックマークしたりリンクを共有できるようにブラウザのURLを更新することと、適切なコンテンツを表示することです。これを正しく実装すると、現代のアプリケーションに期待されるシームレスなナビゲーションが実現します。

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant App
    participant Template
    
    User->>Browser: Clicks "Login" link
    Browser->>App: onclick event triggered
    App->>App: preventDefault() & navigate('/dashboard')
    App->>Browser: history.pushState('/dashboard')
    Browser->>Browser: URL updates to /dashboard
    App->>App: updateRoute() called
    App->>Template: Find & clone dashboard template
    Template->>App: Return cloned content
    App->>Browser: Replace app content with template
    Browser->>User: Display dashboard screen
    
    Note over User,Template: User clicks browser back button
    
    User->>Browser: Clicks back button
    Browser->>Browser: History moves back to /login
    Browser->>App: popstate event fired
    App->>App: updateRoute() called automatically
    App->>Template: Find & clone login template
    Template->>App: Return cloned content
    App->>Browser: Replace app content with template
    Browser->>User: Display login screen
```

### 🔄 **学習の確認**
**シングルページアプリケーションのアーキテクチャ**: システム全体の理解を確認してください:
- ✅ クライアントサイドルーティングは従来のサーバーサイドルーティングとどう異なるか？
- ✅ SPAナビゲーションにおいてHistory APIが不可欠な理由は？
- ✅ テンプレートはページのリロードなしで動的コンテンツをどのように可能にするか？
- ✅ ナビゲーションをインターセプトするイベント処理の役割は？

**システム統合**: あなたのSPAは以下を示しています:
- **テンプレート管理**: 動的コンテンツを持つ再利用可能なUIコンポーネント
- **クライアントサイドルーティング**: サーバーリクエストなしのURL管理
- **イベント駆動型アーキテクチャ**: ナビゲーションとユーザーインタラクションへの対応
- **ブラウザ統合**: 適切な履歴と戻る/進むボタンのサポート
- **パフォーマンス最適化**: 高速な遷移とサーバー負荷の軽減

**プロフェッショナルなパターン**: 以下を実装しました:
- **モデルビュー分離**: テンプレートをアプリケーションロジックから分離
- **状態管理**: 表示されるコンテンツとURL状態の同期
- **プログレッシブエンハンスメント**: JavaScriptが基本HTML機能を強化
- **ユーザー体験**: ページリロードなしのスムーズなアプリライクなナビゲーション

> 💡 **アーキテクチャの洞察**: ナビゲーションシステムの構成要素
>
> **構築しているもの:**
> - **🔄 URL管理**: ページリロードなしでブラウザのアドレスバーを更新
> - **📋 テンプレートシステム**: 現在のルートに基づいて動的にコンテンツを切り替え  
> - **📚 履歴統合**: ブラウザの戻る/進むボタンの機能を維持
> - **🛡️ エラーハンドリング**: 無効または欠落したルートに対する優雅なフォールバック
>
> **コンポーネントの連携方法:**
> - **ナビゲーションイベント**（クリックや履歴変更）を監視
> - **URLを更新**: History APIを使用
> - **適切なテンプレートをレンダリング**: 新しいルートに応じて
> - **シームレスなユーザー体験を維持**: 全体を通して

次のステップは、URLを手動で変更する必要がないように、ページ間を移動できる機能をアプリに追加することです。これには以下の2つが含まれます:

1. 現在のURLを更新すること
2. 新しいURLに基づいて表示されるテンプレートを更新すること

2番目の部分は`updateRoute`関数で既に対応済みなので、現在のURLを更新する方法を考える必要があります。

JavaScript、特に[`history.pushState`](https://developer.mozilla.org/docs/Web/API/History/pushState)を使用して、HTMLをリロードせずにURLを更新し、ブラウザ履歴に新しいエントリを作成します。

> ⚠️ **重要な注意点**: HTMLアンカー要素[`<a href>`](https://developer.mozilla.org/docs/Web/HTML/Element/a)は単独で異なるURLへのハイパーリンクを作成できますが、デフォルトではブラウザがHTMLをリロードしてしまいます。カスタムJavaScriptでルーティングを処理する場合、この動作を防ぐためにクリックイベントで`preventDefault()`関数を使用する必要があります。

### タスク

アプリ内でナビゲーションに使用できる新しい関数を作成しましょう:

```js
function navigate(path) {
  window.history.pushState({}, path, path);
  updateRoute();
}
```

**このナビゲーション関数の理解:**
- **ブラウザのURLを更新**: `history.pushState`を使用して新しいパスに変更
- **ブラウザ履歴スタックに新しいエントリを追加**: 戻る/進むボタンの適切なサポート
- **`updateRoute()`関数をトリガー**: 対応するテンプレートを表示
- **SPA体験を維持**: ページリロードなしで動作

このメソッドは、まず与えられたパスに基づいて現在のURLを更新し、その後テンプレートを更新します。`window.location.origin`プロパティはURLのルートを返し、与えられたパスから完全なURLを再構築することができます。

この関数ができたので、定義されたルートに一致しないパスがある場合の問題に対処できます。`updateRoute`関数を変更して、一致するルートが見つからない場合に既存のルートの1つにフォールバックするようにします。

```js
function updateRoute() {
  const path = window.location.pathname;
  const route = routes[path];

  if (!route) {
    return navigate('/login');
  }

  const template = document.getElementById(route.templateId);
  const view = template.content.cloneNode(true);
  const app = document.getElementById('app');
  app.innerHTML = '';
  app.appendChild(view);
}
```

**覚えておくべき重要なポイント:**
- **現在のパスに対してルートが存在するか確認**
- **無効なルートにアクセスした場合はログインページにリダイレクト**
- **壊れたナビゲーションを防ぐフォールバックメカニズムを提供**
- **不正なURLでも常に有効な画面を表示**

ルートが見つからない場合、`login`ページにリダイレクトするようにします。

次に、リンクがクリックされたときにURLを取得し、ブラウザのデフォルトのリンク動作を防ぐ関数を作成しましょう:

```js
function onLinkClick(event) {
  event.preventDefault();
  navigate(event.target.href);
}
```

**このクリックハンドラの内訳:**
- **ブラウザのデフォルトのリンク動作を防止**: `preventDefault()`を使用
- **クリックされたリンク要素から目的のURLを抽出**
- **ページをリロードする代わりにカスタムナビゲート関数を呼び出し**
- **スムーズなSPA体験を維持**

```html
<a href="/dashboard" onclick="onLinkClick(event)">Login</a>
...
<a href="/login" onclick="onLinkClick(event)">Logout</a>
```

**この`onclick`バインディングが達成すること:**
- **各リンクをカスタムナビゲーションシステムに接続**
- **クリックイベントを`onLinkClick`関数に渡して処理**
- **ページリロードなしでスムーズなナビゲーションを実現**
- **ユーザーがブックマークやリンク共有可能な適切なURL構造を維持**

[`onclick`](https://developer.mozilla.org/docs/Web/API/GlobalEventHandlers/onclick)属性は`click`イベントをJavaScriptコードにバインドします。ここでは`navigate()`関数の呼び出しに使用しています。

これらのリンクをクリックしてみてください。アプリの異なる画面間を移動できるはずです。

✅ `history.pushState`メソッドはHTML5標準の一部であり、[すべての最新ブラウザ](https://caniuse.com/?search=pushState)で実装されています。古いブラウザ向けにウェブアプリを構築する場合、このAPIの代わりに使えるトリックがあります: パスの前に[ハッシュ（`#`）](https://en.wikipedia.org/wiki/URI_fragment)を使用することで、通常のアンカーナビゲーションで動作し、ページをリロードせずにルーティングを実装できます。

## 戻るボタンと進むボタンを機能させる

戻るボタンと進むボタンはウェブブラウジングにおいて基本的な機能であり、NASAのミッションコントローラーが以前のシステム状態をレビューするのと同じように重要です。ユーザーはこれらのボタンが機能することを期待しており、機能しない場合は期待されるブラウジング体験が壊れてしまいます。

私たちのSPAはこれをサポートするために追加の設定が必要です。ブラウザは履歴スタックを維持しています（`history.pushState`で追加してきました）が、ユーザーがこの履歴をナビゲートするとき、アプリはそれに応じて表示されるコンテンツを更新する必要があります。

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant App
    participant Template
    
    User->>Browser: Clicks "Login" link
    Browser->>App: onclick event triggered
    App->>App: preventDefault() & navigate('/dashboard')
    App->>Browser: history.pushState('/dashboard')
    Browser->>Browser: URL updates to /dashboard
    App->>App: updateRoute() called
    App->>Template: Find & clone dashboard template
    Template->>App: Return cloned content
    App->>Browser: Replace app content with template
    Browser->>User: Display dashboard screen
    
    Note over User,Template: User clicks browser back button
    
    User->>Browser: Clicks back button
    Browser->>Browser: History moves back to /login
    Browser->>App: popstate event fired
    App->>App: updateRoute() called automatically
    App->>Template: Find & clone login template
    Template->>App: Return cloned content
    App->>Browser: Replace app content with template
    Browser->>User: Display login screen
```

**主なインタラクションポイント:**
- **ユーザーの操作**: クリックやブラウザボタンによるナビゲーションをトリガー
- **アプリがリンククリックをインターセプト**: ページリロードを防止
- **History API**: URL変更とブラウザ履歴スタックを管理
- **テンプレート**: 各画面のコンテンツ構造を提供
- **イベントリスナー**: すべてのナビゲーションタイプに対応するアプリを保証

`history.pushState`を使用するとブラウザのナビゲーション履歴に新しいエントリが作成されます。ブラウザの*戻るボタン*を押し続けると、次のような履歴が表示されるはずです:

![ナビゲーション履歴のスクリーンショット](../../../../translated_images/history.7fdabbafa521e06455b738d3dafa3ff41d3071deae60ead8c7e0844b9ed987d8.ja.png)

戻るボタンを数回クリックしてみると、現在のURLが変更され履歴が更新されますが、同じテンプレートが表示され続けます。

これは、履歴が変更されるたびに`updateRoute()`を呼び出す必要があることをアプリが認識していないためです。[`history.pushState`のドキュメント](https://developer.mozilla.org/docs/Web/API/History/pushState)を見ると、状態が変更された場合（つまり異なるURLに移動した場合）、[`popstate`](https://developer.mozilla.org/docs/Web/API/Window/popstate_event)イベントがトリガーされることがわかります。これを使用して問題を修正します。

### タスク

ブラウザ履歴が変更されたときに表示されるテンプレートが更新されるようにするため、`updateRoute()`を呼び出す新しい関数を`app.js`ファイルの最後に追加します:

```js
window.onpopstate = () => updateRoute();
updateRoute();
```

**この履歴統合の理解:**
- **`popstate`イベントを監視**: ユーザーがブラウザボタンでナビゲートしたときに発生
- **簡潔なイベントハンドラー構文のために矢印関数を使用**
- **履歴状態が変更されるたびに`updateRoute()`を自動的に呼び出し**
- **ページが最初に読み込まれたときに`updateRoute()`を呼び出してアプリを初期化**
- **ユーザーがどのようにナビゲートしても正しいテンプレートを表示**

> 💡 **プロのヒント**: 簡潔さのために矢印関数を使用して`popstate`イベントハンドラーを宣言しましたが、通常の関数でも同じように動作します。

矢印関数に関するリフレッシュ動画はこちら:

[![矢印関数](https://img.youtube.com/vi/OP6eEbOj2sc/0.jpg)](https://youtube.com/watch?v=OP6eEbOj2sc "矢印関数")

> 🎥 上の画像をクリックすると矢印関数に関する動画が再生されます。

ブラウザの戻るボタンと進むボタンを使用してみて、表示されるルートが正しく更新されることを確認してください。

### ⚡ **次の5分間でできること**
- [ ] ブラウザの戻る/進むボタンを使用して銀行アプリのナビゲーションをテスト
- [ ] アドレスバーに異なるURLを手動で入力してルーティングをテスト
- [ ] ブラウザのDevToolsを開き、テンプレートがDOMにクローンされる様子を確認
- [ ] ルーティングの流れを追跡するために`console.log`ステートメントを追加してみる

### 🎯 **この1時間で達成できること**
- [ ] レッスン後のクイズを完了し、SPAアーキテクチャの概念を理解
- [ ] 銀行アプリのテンプレートをプロフェッショナルに見えるようにCSSスタイリングを追加
- [ ] 適切なエラーハンドリングを備えた404エラーページチャレンジを実装
- [ ] 追加のルーティング機能を備えたクレジットページチャレンジを作成
- [ ] テンプレート切り替え間のローディング状態とトランジションを追加

### 📅 **1週間のSPA開発の旅**
- [ ] フォーム、データ管理、永続性を備えた完全な銀行アプリを完成
- [ ] ルートパラメータやネストされたルートなどの高度なルーティング機能を追加
- [ ] ナビゲーションガードや認証ベースのルーティングを実装
- [ ] 再利用可能なテンプレートコンポーネントとコンポーネントライブラリを作成
- [ ] スムーズなユーザー体験のためのアニメーションとトランジションを追加
- [ ] SPAをホスティングプラットフォームにデプロイし、ルーティングを適切に構成

### 🌟 **1か月間のフロントエンドアーキテクチャ習得**
- [ ] React、Vue、Angularなどのモダンフレームワークを使用して複雑なSPAを構築
- [ ] 高度な状態管理パターンとライブラリを学ぶ
- [ ] SPA開発のためのビルドツールと開発ワークフローを習得
- [ ] プログレッシブウェブアプリ機能とオフライン機能を実装
- [ ] 大規模SPAのパフォーマンス最適化技術を研究
- [ ] オープンソースSPAプロジェクトに貢献し、知識を共有

## 🎯 シングルページアプリケーション習得タイムライン

```mermaid
timeline
    title SPA Development & Modern Web Architecture Learning Progression
    
    section Foundation (20 minutes)
        Template Systems: HTML template elements
                        : DOM manipulation
                        : Content cloning
                        : Dynamic rendering
        
    section Routing Basics (30 minutes)
        Client-side Navigation: URL management
                              : History API
                              : Route mapping
                              : Event handling
        
    section User Experience (40 minutes)
        Navigation Polish: Browser integration
                         : Back button support
                         : Error handling
                         : Smooth transitions
        
    section Architecture Patterns (50 minutes)
        Professional SPAs: Component systems
                         : State management
                         : Performance optimization
                         : Error boundaries
        
    section Advanced Techniques (1 week)
        Framework Integration: React Router
                             : Vue Router
                             : Angular Router
                             : State libraries
        
    section Production Skills (1 month)
        Enterprise Development: Build systems
                              : Testing strategies
                              : Deployment pipelines
                              : Performance monitoring
```

### 🛠️ SPA開発ツールキットのまとめ

このレッスンを完了した後、以下を習得しました:
- **テンプレートアーキテクチャ**: 動的コンテンツレンダリングを備えた再利用可能なHTMLコンポーネント
- **クライアントサイドルーティング**: ページリロードなしのURL管理とナビゲーション
- **ブラウザ統合**: History APIの使用と戻る/進むボタンのサポート
- **イベント駆動型システム**: ナビゲーション処理とユーザーインタラクション管理
- **DOM操作**: テンプレートのクローン作成、コンテンツ切り替え、要素管理
- **エラーハンドリング**: 無効なルートや欠落したコンテンツに
- **単一ページアプリケーション**を適切な関心の分離で設計する  
- **クライアントサイドのルーティングシステム**を、アプリケーションの複雑さに応じてスケールさせる  
- ブラウザの開発者ツールを使用して**複雑なナビゲーションフロー**をデバッグする  
- 効率的なテンプレート管理を通じて**アプリケーションのパフォーマンスを最適化**する  
- **ネイティブでレスポンシブなユーザー体験**を設計する  

**習得済みのフロントエンド開発コンセプト**:  
- **コンポーネントアーキテクチャ**: 再利用可能なUIパターンとテンプレートシステム  
- **状態同期**: URL状態管理とブラウザ履歴  
- **イベント駆動型プログラミング**: ユーザーインタラクションの処理とナビゲーション  
- **パフォーマンス最適化**: 効率的なDOM操作とコンテンツロード  
- **ユーザー体験設計**: スムーズなトランジションと直感的なナビゲーション  

**次のステップ**: モダンなフロントエンドフレームワーク、高度な状態管理、または複雑なエンタープライズアプリケーションの構築に挑戦する準備が整いました！  

🌟 **達成解除**: モダンなウェブアーキテクチャパターンを使用して、プロフェッショナルな単一ページアプリケーションの基盤を構築しました！  

---

## GitHub Copilot Agent チャレンジ 🚀  

Agentモードを使用して以下のチャレンジを完了してください:  

**説明:** 銀行アプリを改善し、エラーハンドリングと無効なルート用の404ページテンプレートを実装して、存在しないページに移動した際のユーザー体験を向上させましょう。  

**プロンプト:** id "not-found" を持つ新しいHTMLテンプレートを作成し、ユーザーフレンドリーな404エラーページをスタイリング付きで表示します。その後、JavaScriptのルーティングロジックを修正して、ユーザーが無効なURLに移動した際にこのテンプレートを表示するようにし、ログインページに戻る「ホームへ戻る」ボタンを追加してください。  

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)について詳しくはこちらをご覧ください。  

## 🚀 チャレンジ  

このアプリのクレジットを表示する第3のページ用の新しいテンプレートとルートを追加してください。  

**チャレンジ目標:**  
- **新しいHTMLテンプレート**を適切なコンテンツ構造で作成する  
- **新しいルート**をルート設定オブジェクトに追加する  
- クレジットページへの**ナビゲーションリンク**を追加し、そこから戻れるようにする  
- ブラウザ履歴を使用してすべてのナビゲーションが正しく動作することを**テスト**する  

## 講義後のクイズ  

[講義後のクイズ](https://ff-quizzes.netlify.app/web/quiz/42)  

## レビューと自己学習  

ルーティングはウェブ開発の中でも意外と難しい部分であり、特にウェブがページリフレッシュの動作から単一ページアプリケーションのページリフレッシュへ移行するにつれてその重要性が増しています。[Azure Static Web Appサービス](https://docs.microsoft.com/azure/static-web-apps/routes/?WT.mc_id=academic-77807-sagibbon)がルーティングをどのように処理しているかについて少し読んでみてください。このドキュメントで説明されているいくつかの決定がなぜ必要なのか説明できますか？  

**追加の学習リソース:**  
- React RouterやVue Routerなどの人気フレームワークがクライアントサイドルーティングをどのように実装しているか**探る**  
- ハッシュベースのルーティングと履歴APIルーティングの違いを**調査する**  
- サーバーサイドレンダリング（SSR）について学び、それがルーティング戦略にどのように影響するか**学ぶ**  
- プログレッシブウェブアプリ（PWA）がルーティングとナビゲーションをどのように処理しているか**調査する**  

## 課題  

[ルーティングを改善する](assignment.md)  

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求しておりますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてご参照ください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤解釈について、当社は責任を負いません。