<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "a9a3bcc037a447e2d8994d99e871cd9f",
  "translation_date": "2025-10-30T23:13:16+00:00",
  "source_file": "8-code-editor/1-using-a-code-editor/README.md",
  "language_code": "ja"
}
-->
# コードエディターの使い方: VSCode.devをマスターしよう

『マトリックス』でネオが巨大なコンピュータ端末に接続してデジタル世界にアクセスする必要があったのを覚えていますか？今日のウェブ開発ツールはその逆の話です。どこからでもアクセス可能な驚くべき能力を持っています。VSCode.devはブラウザベースのコードエディターで、インターネット接続があるデバイスならどれでもプロフェッショナルな開発ツールを提供します。

印刷機が修道院の書記だけでなく、誰でも本を手に入れられるようにしたように、VSCode.devはコーディングを民主化します。図書館のコンピュータや学校のラボ、ブラウザにアクセスできる場所ならどこでもプロジェクトに取り組むことができます。インストール不要、特定のセットアップが必要という制限もありません。

このレッスンの終わりまでに、VSCode.devの操作方法、GitHubリポジトリをブラウザで直接開く方法、そしてGitを使ったバージョン管理を理解することができます。これらはプロの開発者が日常的に頼りにしているスキルです。

## ⚡ 次の5分間でできること

**忙しい開発者向けのクイックスタートガイド**

```mermaid
flowchart LR
    A[⚡ 5 minutes] --> B[Visit vscode.dev]
    B --> C[Connect GitHub account]
    C --> D[Open any repository]
    D --> E[Start editing immediately]
```

- **1分目**: [vscode.dev](https://vscode.dev)にアクセス - インストール不要
- **2分目**: GitHubにサインインしてリポジトリを接続
- **3分目**: URLトリックを試す: 任意のリポジトリURLで`github.com`を`vscode.dev/github`に変更
- **4分目**: 新しいファイルを作成し、構文ハイライトが自動的に動作するのを確認
- **5分目**: ソースコントロールパネルを使って変更をコミット

**クイックテストURL**:
```
# Transform this:
github.com/microsoft/Web-Dev-For-Beginners

# Into this:
vscode.dev/github/microsoft/Web-Dev-For-Beginners
```

**なぜ重要なのか**: 5分で、プロフェッショナルなツールを使ってどこでもコーディングできる自由を体験できます。これは、アクセス可能で強力かつ即時性のある開発の未来を象徴しています。

## 🗺️ クラウドベース開発の学習旅

```mermaid
journey
    title From Local Setup to Cloud Development Mastery
    section Understanding the Platform
      Discover web-based editing: 4: You
      Connect to GitHub ecosystem: 6: You
      Master interface navigation: 7: You
    section File Management Skills
      Create and organize files: 5: You
      Edit with syntax highlighting: 7: You
      Navigate project structures: 8: You
    section Version Control Mastery
      Understand Git integration: 6: You
      Practice commit workflows: 8: You
      Master collaboration patterns: 9: You
    section Professional Customization
      Install powerful extensions: 7: You
      Configure development environment: 8: You
      Build personal workflows: 9: You
```

**学習の目的地**: このレッスンの終わりまでに、どのデバイスからでも動作するプロフェッショナルなクラウド開発環境をマスターし、主要なテック企業の開発者が使用するツールでコーディングできるようになります。

## 学ぶ内容

このレッスンを通じて、以下のことができるようになります:

- VSCode.devを自分の家のように操作し、必要なものを迷わず見つける
- 任意のGitHubリポジトリをブラウザで開き、すぐに編集を開始する（これはかなり魔法のようです！）
- Gitを使って変更を追跡し、プロのように進捗を保存する
- コーディングをより速く楽しくする拡張機能でエディターを強化する
- プロジェクトファイルを自信を持って作成・整理する

## 必要なもの

必要なものはシンプルです:

- 無料の[GitHubアカウント](https://github.com)（必要なら作成方法を案内します）
- ウェブブラウザの基本的な使い方
- GitHubの基本レッスンは役立つ背景知識を提供しますが、必須ではありません

> 💡 **GitHub初心者ですか？** アカウント作成は無料で数分で完了します。図書館カードが世界中の本にアクセスできるように、GitHubアカウントはインターネット上のコードリポジトリへの扉を開きます。

## 🧠 クラウド開発エコシステムの概要

```mermaid
mindmap
  root((VSCode.dev Mastery))
    Platform Benefits
      Accessibility
        Device Independence
        No Installation Required
        Instant Updates
        Universal Access
      Integration
        GitHub Connection
        Repository Sync
        Settings Persistence
        Collaboration Ready
    Development Workflow
      File Management
        Project Structure
        Syntax Highlighting
        Multi-tab Editing
        Auto-save Features
      Version Control
        Git Integration
        Commit Workflows
        Branch Management
        Change Tracking
    Customization Power
      Extensions Ecosystem
        Productivity Tools
        Language Support
        Theme Options
        Custom Shortcuts
      Environment Setup
        Personal Preferences
        Workspace Configuration
        Tool Integration
        Workflow Optimization
    Professional Skills
      Industry Standards
        Version Control
        Code Quality
        Collaboration
        Documentation
      Career Readiness
        Remote Work
        Cloud Development
        Team Projects
        Open Source
```

**基本原則**: クラウドベースの開発環境は、アクセス可能で協力的、プラットフォームに依存しないプロフェッショナルなツールを提供することで、コーディングの未来を象徴しています。

## なぜウェブベースのコードエディターが重要なのか

インターネット以前、異なる大学の科学者たちは研究を簡単に共有することができませんでした。その後、1960年代にARPANETが登場し、距離を超えてコンピュータを接続しました。ウェブベースのコードエディターはこの原則を踏襲し、物理的な場所やデバイスに関係なく強力なツールを提供します。

コードエディターは開発の作業スペースとして機能し、コードファイルの作成、編集、整理を行います。単なるテキストエディターとは異なり、プロフェッショナルなコードエディターは構文ハイライト、エラー検出、プロジェクト管理機能を提供します。

VSCode.devはこれらの機能をブラウザに提供します:

**ウェブベース編集の利点:**

| 機能 | 説明 | 実用的な利点 |
|------|------|-------------|
| **プラットフォーム非依存** | ブラウザがあればどのデバイスでも動作 | 異なるコンピュータ間でシームレスに作業 |
| **インストール不要** | ウェブURLでアクセス | ソフトウェアインストールの制限を回避 |
| **自動更新** | 常に最新バージョンで動作 | 手動更新なしで新機能にアクセス |
| **リポジトリ統合** | GitHubへの直接接続 | ローカルファイル管理なしでコードを編集 |

**実用的な影響:**
- 異なる環境間での作業の継続性
- オペレーティングシステムに関係なく一貫したインターフェース
- 即時のコラボレーション能力
- ローカルストレージ要件の削減

## VSCode.devの探索

マリー・キュリーの研究室がシンプルな空間に高度な機器を詰め込んでいたように、VSCode.devはプロフェッショナルな開発ツールをブラウザインターフェースに詰め込んでいます。このウェブアプリケーションはデスクトップコードエディターと同じ基本機能を提供します。

まずブラウザで[vscode.dev](https://vscode.dev)にアクセスしてください。ダウンロードやシステムインストールなしでインターフェースが読み込まれます。これはクラウドコンピューティングの原則を直接適用したものです。

### GitHubアカウントの接続

アレクサンダー・グラハム・ベルの電話が遠隔地を接続したように、GitHubアカウントをリンクすることでVSCode.devとコードリポジトリをつなげます。GitHubでのサインインを求められたら、この接続を受け入れることをお勧めします。

**GitHub統合の利点:**
- エディター内でリポジトリに直接アクセス
- デバイス間で設定や拡張機能を同期
- GitHubへの保存ワークフローの簡素化
- 個人化された開発環境

### 新しいワークスペースを知る

すべてが読み込まれると、コードに集中できるように設計された美しくシンプルなワークスペースが表示されます。

![デフォルトのVSCode.devインターフェース](../../../../translated_images/default-vscode-dev.5d06881d65c1b3234ce50cd9ed3b0028e6031ad5f5b441bcbed96bfa6311f6d0.ja.png)

**ワークスペースのツアー:**
- **アクティビティバー**（左側のストリップ）: エクスプローラー📁、検索🔍、ソースコントロール🌿、拡張機能🧩、設定⚙️などのメインナビゲーション
- **サイドバー**（その隣のパネル）: 選択した内容に基づいて関連情報を表示
- **エディターエリア**（中央の広いスペース）: ここが魔法が起こる場所 – メインのコーディングエリア

**少し探索してみましょう:**
- アクティビティバーのアイコンをクリックして、それぞれが何をするか確認
- サイドバーが異なる情報を表示する様子に注目 – なかなか便利ですよね？
- エクスプローラービュー（📁）はおそらく最も多くの時間を費やす場所なので、慣れておきましょう

```mermaid
flowchart TB
    subgraph "VSCode.dev Interface Architecture"
        A[Activity Bar] --> B[Explorer 📁]
        A --> C[Search 🔍]
        A --> D[Source Control 🌿]
        A --> E[Extensions 🧩]
        A --> F[Settings ⚙️]
        
        B --> G[File Tree]
        C --> H[Find & Replace]
        D --> I[Git Status]
        E --> J[Extension Marketplace]
        F --> K[Configuration]
        
        L[Sidebar] --> M[Context Panel]
        N[Editor Area] --> O[Code Files]
        P[Terminal/Output] --> Q[Command Line]
    end
```

## GitHubリポジトリを開く

インターネット以前、研究者は文書にアクセスするために図書館に物理的に移動する必要がありました。GitHubリポジトリは似たような仕組みで、リモートに保存されたコードのコレクションです。VSCode.devはリポジトリをローカルマシンにダウンロードする従来のステップを省略して編集を可能にします。

この機能により、任意の公開リポジトリに即座にアクセスして閲覧、編集、または貢献することができます。リポジトリを開く方法は2つあります:

### 方法1: ポイント＆クリック方式

VSCode.devで新しく始めるときや特定のリポジトリを開きたいときに最適です。シンプルで初心者向けです。

**手順:**

1. まだアクセスしていない場合は[vscode.dev](https://vscode.dev)に移動
2. ウェルカム画面で「Open Remote Repository」ボタンを探してクリック

   ![リモートリポジトリを開く](../../../../translated_images/open-remote-repository.bd9c2598b8949e7fc283cdfc8f4050c6205a7c7c6d3f78c4b135115d037d6fa2.ja.png)

3. 任意のGitHubリポジトリURLを貼り付け（例: `https://github.com/microsoft/Web-Dev-For-Beginners`）
4. Enterキーを押して魔法を体験！

**プロのヒント - コマンドパレットショートカット:**

コーディングの魔法使いのように感じたいですか？このキーボードショートカットを試してください: Ctrl+Shift+P（MacではCmd+Shift+P）でコマンドパレットを開く:

![コマンドパレット](../../../../translated_images/palette-menu.4946174e07f426226afcdad707d19b8d5150e41591c751c45b5dee213affef91.ja.png)

**コマンドパレットは、できることすべての検索エンジンのようなものです:**
- 「open remote」と入力するとリポジトリオープナーを見つけてくれます
- 最近開いたリポジトリを記憶してくれます（とても便利！）
- 慣れると、まるで光速でコーディングしているように感じます
- VSCode.dev版の「Hey Siri、でもコーディング用」といった感じです

### 方法2: URL変更テクニック

HTTPとHTTPSが異なるプロトコルを使用しながら同じドメイン構造を維持するように、VSCode.devはGitHubのアドレスシステムを反映したURLパターンを使用します。任意のGitHubリポジトリURLを変更してVSCode.devで直接開くことができます。

**URL変換パターン:**

| リポジトリタイプ | GitHub URL | VSCode.dev URL |
|----------------|---------------------|----------------|
| **公開リポジトリ** | `github.com/microsoft/Web-Dev-For-Beginners` | `vscode.dev/github/microsoft/Web-Dev-For-Beginners` |
| **個人プロジェクト** | `github.com/your-username/my-project` | `vscode.dev/github/your-username/my-project` |
| **アクセス可能な任意のリポ** | `github.com/their-username/awesome-repo` | `vscode.dev/github/their-username/awesome-repo` |

**実装方法:**
- `github.com`を`vscode.dev/github`に置き換える
- 他のURLコンポーネントはそのまま維持
- 任意の公開リポジトリで動作
- 即座に編集アクセスを提供

> 💡 **人生を変えるヒント**: お気に入りのリポジトリのVSCode.dev版をブックマークしましょう。「ポートフォリオを編集」や「ドキュメントを修正」といったブックマークを作成して、編集モードに直接アクセスできるようにしています！

**どの方法を使うべきか？**
- **インターフェース方式**: 探索中や正確なリポジトリ名を覚えていない場合に最適
- **URLトリック**: 正確に行きたい場所が分かっている場合に最適な高速アクセス

### 🎯 教育的チェックイン: クラウド開発アクセス

**一時停止して振り返る**: ウェブブラウザを通じてコードリポジトリにアクセスする2つの方法を学びました。これは開発の仕組みにおける基本的な変化を表しています。

**簡単な自己評価**:
- ウェブベースの編集が従来の「開発環境のセットアップ」をなぜ不要にするのか説明できますか？
- URL変更テクニックがローカルのgitクローンよりも提供する利点は何ですか？
- このアプローチはオープンソースプロジェクトへの貢献方法をどのように変える可能性がありますか？

**実世界とのつながり**: GitHub、GitLab、Replitなどの主要企業は、これらのクラウドファーストの原則を基に開発プラットフォームを構築しています。あなたは世界中のプロフェッショナルな開発チームが使用している同じワークフローを学んでいます。

**挑戦質問**: クラウドベースの開発は学校でのコーディング教育にどのような変化をもたらすでしょうか？デバイス要件、ソフトウェア管理、協力の可能性を考慮してください。

## ファイルとプロジェクトの操作

リポジトリを開いたら、いよいよ構築を始めましょう！VSCode.devはコードファイルを作成、編集、整理するために必要なすべてを提供します。デジタルワークショップのようなもので、必要なツールがすべて揃っています。

日常的なコーディングワークフローを構成するタスクを見ていきましょう。

### 新しいファイルの作成

建築家のオフィスで設計図を整理するように、VSCode.devでのファイル作成は構造化されたアプローチに従います。このシステムは標準的なウェブ開発ファイルタイプをすべてサポートしています。

**ファイル作成手順:**

1. エクスプローラーサイドバーでターゲットフォルダに移動
2. フォルダ名にカーソルを合わせて「新しいファイル」アイコン（📄+）を表示
3. 適切な拡張子を含むファイル名を入力（例: `style.css`, `script.js`, `index.html`）
4. Enterキーを押してファイルを作成

![新しいファイルを作成](../../../../translated_images/create-new-file.2814e609c2af9aeb6c6fd53156c503ac91c3d538f9cac63073b2dd4a7631f183.ja.png)

**命名規則:**
- ファイルの目的を示す説明的な名前を使用
- 適切な構文ハイライトのためにファイル拡張子を含める
- プロジェクト全体で一貫した命名パターンを守る
- 小文字とハイフンを使用し、スペースは避ける

### ファイルの編集と保存

ここからが本番です！VSCode.devのエディターは、コーディングをスムーズで直感的に感じさせる便利な機能が満載です。まるで非常に賢い執筆アシスタントがコードのためにいるようなものです。

**編集ワークフロー:**

1. エクスプローラーで任意のファイルをクリックしてメインエリアで開く
2. タイピングを開始すると、VSCode.devが色付け、提案、エラー検出でサポート
3. Ctrl+S（Windows/Linux）またはCmd+S（Mac）で作業を保存 – 自動保存もあります！

![VSCode.devでのファイル編集](../../../../translated_images/edit-a-file.52c0ee665ef19f08119d62d63f395dfefddc0a4deb9268d73bfe791f52c5807a.ja.png)

**コーディング中に起こる素晴らしいこと:**
- コードが美しく色分けされ、読みやすくなる
- VSCode.devが入力中に補完を提案（オートコレクトのように、でももっと賢い）
- 保存する前にタイプミス
- ステージングした変更に満足しているか確認してください  
- 自分が行った作業を簡単に説明する短いメモを書きます（これが「コミットメッセージ」です）  
- チェックマークボタンをクリックして、すべてをGitHubに保存します  
- もし何か変更したくなった場合は、元に戻すアイコンで変更を破棄できます  

**良いコミットメッセージを書く方法（意外と簡単！）：**  
- 自分が行った作業を説明するだけでOK。「コンタクトフォームを追加」や「壊れたナビゲーションを修正」など  
- 短く簡潔に書くこと – ツイートのような長さで、エッセイのように長くしない  
- 「追加」「修正」「更新」「削除」などのアクションワードで始める  
- **良い例**: 「レスポンシブナビゲーションメニューを追加」「モバイルレイアウトの問題を修正」「アクセシビリティ向上のために色を更新」  

> 💡 **クイックナビゲーションのヒント**: 左上のハンバーガーメニュー（☰）を使ってGitHubリポジトリに戻り、オンラインでコミットした変更を確認できます。編集環境とプロジェクトのホームをつなぐポータルのようなものです！

## 拡張機能で機能を強化する

職人の作業場にさまざまな専門的な道具があるように、VSCode.devも拡張機能を使って特定の能力を追加することでカスタマイズできます。これらのコミュニティが開発したプラグインは、コードフォーマット、ライブプレビュー、Git統合の強化など、一般的な開発ニーズに対応します。

拡張機能マーケットプレイスには、世界中の開発者が作成した数千の無料ツールがホストされています。各拡張機能は特定のワークフローの課題を解決し、個々のニーズや好みに合わせた開発環境を構築することができます。

```mermaid
mindmap
  root((Extension Ecosystem))
    Essential Categories
      Productivity
        Live Server
        Auto Rename Tag
        Bracket Pair Colorizer
        GitLens
      Code Quality
        Prettier
        ESLint
        Spell Checker
        Error Lens
      Language Support
        HTML CSS Support
        JavaScript ES6
        Python Extension
        Markdown Preview
      Themes & UI
        Dark+ Modern
        Material Icon Theme
        Peacock
        Rainbow Brackets
    Discovery Methods
      Popular Rankings
        Download Counts
        User Ratings
        Recent Updates
        Community Reviews
      Recommendations
        Workspace Suggestions
        Language-based
        Workflow-specific
        Team Standards
```
  
### 理想の拡張機能を見つける

拡張機能マーケットプレイスは非常に整理されているので、必要なものを探して迷子になることはありません。特定のツールだけでなく、知らなかった便利なものを発見するのにも役立ちます！

**マーケットプレイスへのアクセス方法：**

1. アクティビティバーの拡張機能アイコン（🧩）をクリック  
2. 探索するか、特定のものを検索  
3. 興味のあるものをクリックして詳細を確認  

![拡張機能マーケットプレイスのインターフェース](../../../../translated_images/extensions.eca0e0c7f59a10b5c88be7fe24b3e32cca6b6058b35a49026c3a9d80b1813b7c.ja.png)  

**中にあるもの：**

| セクション | 内容 | なぜ便利か |
|----------|---------|----------|
| **インストール済み** | すでに追加した拡張機能 | 個人のコーディングツールキット |
| **人気** | 人気のあるもの | 多くの開発者が推奨するもの |
| **おすすめ** | プロジェクトに役立つ提案 | VSCode.devの便利なおすすめ |

**ブラウジングが簡単な理由：**  
- 各拡張機能には評価、ダウンロード数、実際のユーザーレビューが表示されます  
- スクリーンショットや各機能の明確な説明が付いています  
- 互換性情報が明確に記載されています  
- 類似の拡張機能が提案されるので、比較が簡単です  

### 拡張機能のインストール（とても簡単！）

エディターに新しい機能を追加するのはボタンをクリックするだけです。拡張機能は数秒でインストールされ、すぐに動作を開始します – 再起動も待ち時間もありません。

**必要な手順：**

1. 欲しいものを検索（例: "live server" や "prettier" を検索してみてください）  
2. 良さそうなものをクリックして詳細を確認  
3. 機能を確認し、評価をチェック  
4. 青い「インストール」ボタンをクリックして完了！  

![拡張機能のインストール](../../../../8-code-editor/images/install-extension.gif)  

**裏で何が起きているか：**  
- 拡張機能がダウンロードされ、自動的にセットアップされます  
- 新しい機能がすぐにインターフェースに表示されます  
- すべてが即座に動作を開始します（本当に速いです！）  
- サインインしている場合、拡張機能はすべてのデバイスに同期されます  

**おすすめの拡張機能：**  
- **Live Server**: コードを書きながらリアルタイムでウェブサイトの更新を確認できる（魔法のよう！）  
- **Prettier**: コードを自動的にきれいでプロフェッショナルに見えるように整形  
- **Auto Rename Tag**: HTMLタグを変更すると、対応するタグも自動更新  
- **Bracket Pair Colorizer**: 括弧を色分けして迷子にならないようにする  
- **GitLens**: Git機能を強化し、便利な情報をたくさん提供  

### 拡張機能のカスタマイズ

ほとんどの拡張機能には設定があり、自分の好みに合わせて調整できます。車のシートやミラーを調整するようなものです – みんなそれぞれの好みがあります！

**拡張機能設定の調整方法：**

1. 拡張機能パネルでインストール済みの拡張機能を見つける  
2. 名前の横にある小さなギアアイコン（⚙️）をクリック  
3. ドロップダウンから「拡張機能設定」を選択  
4. ワークフローに合うように調整  

![拡張機能設定のカスタマイズ](../../../../translated_images/extension-settings.21c752ae4f4cdb78a867f140ccd0680e04619d0c44bb4afb26373e54b829d934.ja.png)  

**調整したい一般的な項目：**  
- コードのフォーマット方法（タブとスペース、行の長さなど）  
- キーボードショートカットで異なるアクションをトリガーする方法  
- 拡張機能が動作するファイルタイプ  
- 特定の機能をオン/オフにして環境を整理  

### 拡張機能を整理する

便利な拡張機能をどんどん見つけると、コレクションを整理してスムーズに動作させたいと思うでしょう。VSCode.devはこれを簡単に管理できます。

**拡張機能管理オプション：**

| できること | 役立つ場面 | プロのヒント |
|--------|---------|----------|
| **無効化** | 拡張機能が問題を引き起こしているかテストする場合 | 再インストールする可能性がある場合はアンインストールよりも便利 |
| **アンインストール** | 必要ない拡張機能を完全に削除 | 環境をクリーンで高速に保つ |
| **更新** | 最新の機能やバグ修正を取得 | 通常は自動的に行われますが、確認する価値あり |

**私の管理方法：**  
- 数か月ごとにインストールしたものを見直し、使っていないものを削除  
- 拡張機能を更新して最新の改善やセキュリティ修正を取得  
- 何かが遅いと感じたら、一時的に拡張機能を無効にして原因を特定  
- 拡張機能が大きなアップデートを受けたときは更新ノートを読む – 時々新しい便利な機能があります！  

> ⚠️ **パフォーマンスのヒント**: 拡張機能は素晴らしいですが、あまりに多くインストールすると動作が遅くなることがあります。本当に生活を楽にしてくれるものに集中し、使わないものは遠慮なくアンインストールしましょう。

### 🎯 教育的チェックイン: 開発環境のカスタマイズ

**アーキテクチャの理解**: コミュニティが作成した拡張機能を使用してプロフェッショナルな開発環境をカスタマイズする方法を学びました。これは、企業の開発チームが標準化されたツールチェーンを構築する方法を反映しています。

**習得した重要な概念**:  
- **拡張機能の発見**: 特定の開発課題を解決するツールを見つける  
- **環境設定**: 個人やチームの好みに合わせてツールをカスタマイズ  
- **パフォーマンス最適化**: 機能とシステムパフォーマンスのバランスを取る  
- **コミュニティの協力**: 世界中の開発者コミュニティが作成したツールを活用  

**業界との関連性**: 拡張機能エコシステムは、VS Code、Chrome DevTools、モダンなIDEなどの主要な開発プラットフォームを支えています。拡張機能を評価、インストール、設定する方法を理解することは、プロフェッショナルな開発ワークフローに不可欠です。

**振り返りの質問**: 10人の開発者チームのために標準化された開発環境を設定するにはどうすればよいでしょうか？一貫性、パフォーマンス、個々の好みを考慮してください。

## 📈 クラウド開発スキル習得のタイムライン

```mermaid
timeline
    title Professional Cloud Development Journey
    
    section Platform Foundations
        Cloud Development Understanding
            : Master web-based editing concepts
            : Connect GitHub integration patterns
            : Navigate professional interfaces
    
    section Workflow Mastery
        File & Project Management
            : Create organized project structures
            : Master syntax highlighting benefits
            : Handle multi-file editing workflows
        
        Version Control Integration
            : Understand Git visualization
            : Practice commit message standards
            : Master change tracking workflows
    
    section Environment Customization
        Extension Ecosystem
            : Discover productivity extensions
            : Configure development preferences
            : Optimize performance vs functionality
        
        Professional Setup
            : Build consistent workflows
            : Create reusable configurations
            : Establish team standards
    
    section Industry Readiness
        Cloud-First Development
            : Master remote development practices
            : Understand collaborative workflows
            : Build platform-independent skills
        
        Professional Practices
            : Follow industry standards
            : Create maintainable workflows
            : Prepare for team environments
```
  
**🎓 卒業のマイルストーン**: プロの開発者が主要なテクノロジー企業で使用するのと同じツールとワークフローを使用して、クラウドベースの開発をマスターしました。このスキルはソフトウェア開発の未来を象徴しています。

**🔄 次のレベルの能力**:  
- 高度なクラウド開発プラットフォーム（Codespaces、GitPod）を探求する準備が整いました  
- 分散型開発チームでの作業に対応可能  
- 世界中のオープンソースプロジェクトに貢献する準備が整いました  
- モダンなDevOpsと継続的インテグレーションの基礎が整いました  

## GitHub Copilot Agent Challenge 🚀

NASAが宇宙ミッションで体系的なアプローチを使用するように、このチャレンジではVSCode.devのスキルを完全なワークフローシナリオで体系的に適用します。

**目的:** VSCode.devのスキルを活用して、包括的なウェブ開発ワークフローを確立すること。  

**プロジェクト要件:** Agentモードの支援を利用して、以下のタスクを完了してください:  
1. 既存のリポジトリをフォークするか、新しいリポジトリを作成する  
2. HTML、CSS、JavaScriptファイルを含む機能的なプロジェクト構造を確立する  
3. 開発を強化する3つの拡張機能をインストールして設定する  
4. 説明的なコミットメッセージを使ってバージョン管理を練習する  
5. フィーチャーブランチの作成と変更を試す  
6. プロセスと学びをREADME.mdファイルに記録する  

この演習は、すべてのVSCode.devの概念を実践的なワークフローに統合し、将来の開発プロジェクトに適用できるようにします。

[agent modeについて詳しくはこちら](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode)

## 課題

これらのスキルを実際に試してみましょう！これまで学んだことをすべて実践できるハンズオンプロジェクトを用意しました：[VSCode.devを使って履歴書ウェブサイトを作成する](./assignment.md)

この課題では、ブラウザ内で完全にプロフェッショナルな履歴書ウェブサイトを構築する方法を学びます。これまで探求してきたすべてのVSCode.dev機能を使用し、最終的には素晴らしいウェブサイトと新しいワークフローに対する自信を得ることができます。

## スキルをさらに探求し、成長させよう

今、あなたはしっかりとした基盤を持っていますが、まだまだ発見すべき素晴らしいことがたくさんあります！VSCode.devのスキルを次のレベルに引き上げるためのリソースやアイデアをいくつか紹介します：

**ブックマークする価値のある公式ドキュメント：**  
- [VSCode Web Documentation](https://code.visualstudio.com/docs/editor/vscode-web?WT.mc_id=academic-0000-alfredodeza) – ブラウザベースの編集に関する完全ガイド  
- [GitHub Codespaces](https://docs.github.com/en/codespaces) – クラウドでさらに強力な機能を求めるときに  

**次に試してみたいクールな機能：**  
- **キーボードショートカット**: コーディングの達人のように感じられるキーコンボを学ぶ  
- **ワークスペース設定**: プロジェクトの種類に応じた異なる環境を設定  
- **マルチルートワークスペース**: 複数のリポジトリを同時に作業（とても便利！）  
- **ターミナル統合**: ブラウザ内でコマンドラインツールにアクセス  

**練習のアイデア：**  
- オープンソースプロジェクトに参加し、VSCode.devを使って貢献 – 社会貢献の素晴らしい方法！  
- 異なる拡張機能を試して自分にぴったりのセットアップを見つける  
- よく作るサイトの種類に合わせたプロジェクトテンプレートを作成  
- ブランチやマージなどのGitワークフローを練習 – チームプロジェクトで役立つスキルです  

---

**ブラウザベースの開発をマスターしました！** 🎉 ポータブルな機器の発明が科学者に遠隔地で研究を可能にしたように、VSCode.devはインターネット接続されたデバイスからプロフェッショナルなコーディングを可能にします。

これらのスキルは現在の業界の慣行を反映しています – 多くのプロフェッショナルな開発者がその柔軟性とアクセス性のためにクラウドベースの開発環境を使用しています。あなたは個人プロジェクトから大規模なチームコラボレーションまでスケールするワークフローを学びました。

次の開発プロジェクトにこれらの技術を適用してください！ 🚀

---

**免責事項**:  
この文書はAI翻訳サービス[Co-op Translator](https://github.com/Azure/co-op-translator)を使用して翻訳されています。正確性を追求していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があります。元の言語で記載された文書を正式な情報源としてください。重要な情報については、専門の人間による翻訳を推奨します。この翻訳の使用に起因する誤解や誤認について、当社は一切の責任を負いません。