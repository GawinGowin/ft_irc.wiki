Welcome to the ft_irc wiki!

# 変更を加えるとき
### 1. Issueを作成
作業内容に応じてIssueを作成する。

### 2. **ブランチの作成**: 
```sh
git checkout -b feature-branch-name
```
もしくは、作成したIssueからブランチを作成することで、Issueとの関連付けが自動で行われます。
<img width="944" alt="image" src="https://github.com/user-attachments/assets/4687cb97-47de-4fc7-94a4-967e43f71275" />

### 3. **コードの編集**: 
作成したブランチでコードを編集します。

### 4. **プルリクエストの作成とマージ**: 
GitHub上でプルリクエストを作成する。

誰がレビュワーか結構その辺はガバガバなので即時マージしても問題ないと思います。
- デフォルトブランチへのマージにはPull Requestが必須になっており、push -f は禁止されています。

# コード規範
clang-formatを使用
- 設定ファイル：`.clang-format`

## インストール
```sh
sudo apt-get install clang-format
```

参照：https://clang.llvm.org/docs/ClangFormat.html

# ディレクトリ構成について
```
.
├── cmd
│   └── ft_irc/          # プログラムのエントリーポイント
├── Makefile
├── pkg                  # エントリポイント以外のコード
│   ├── application      # アプリケーションのビジネスロジック
│   ├── domain           # ドメインモデル
│   ├── infra            # インフラストラクチャ層
│   └── interface        # インターフェース層
├── tests/               # テストコード
├── tools                # ツールや参考のコード
│   └── bircd            # 配布されたIRCサーバーのコード
├── .github
│   └── workflows        # Github Actions
└── .vscode              # Visual Studio Codeの設定ファイル
    ├── extensions.json  # 推奨拡張機能
    ├── launch.json      # デバッグ設定
    ├── settings.json    # プロジェクト設定
    └── tasks.json       # タスク設定
```

# CI/CDについて
## テストCI
- GitHub Actionsを使用
- テストの実行は、ルートの`Makefile`にて`make test`で実行可能
- テストフレームワーク: gtest
  - インストールは基本的に不要
  - `make test`の過程で、gtestも自動的に`build/`ディレクトリにインストール&ビルドされるため
  - ただし、テストコード作成時、gtestのヘッダファイルの参照にジャンプできない

グローバルインストールの方法
```sh
git clone https://github.com/google/googletest.git
cd googletest
mkdir build
cd build
cmake ..
make
make install
```

## Formatter CI
Pull Requestによって更新されたファイルのうち、C系のファイルを対象にclang-formatによるフォーマットチェックが行われる。<br>
違反しているファイルがあったらCIが失敗する。

![image](https://github.com/user-attachments/assets/63260702-e37c-4fb3-bc09-810d58825669)

このように、該当するファイルに関してはPR上でのコメントにて教えてくれる。

## ドキュメント生成
Doxygenを使用してドキュメントを生成し、GitHub Pagesで公開します。
https://gawingowin.github.io/ft_irc/