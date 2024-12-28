## Mandatory Part

```
Program name: ircserv
Turn in files: Makefile, *.{h, hpp}, *.cpp, *.tpp, *.ipp, an optional configuration file
Makefile: NAME, all, clean, fclean, re
Arguments: port: The listening port, password: The connection password
External functs.: Everything in C++ 98. socket, close, setsockopt, getsockname, getprotobyname, gethostbyname, getaddrinfo, freeaddrinfo, bind, connect, listen, accept, htons, htonl, ntohs, ntohl, inet_addr, inet_ntoa, send, recv, signal, sigaction, lseek, fstat, fcntl, poll (or equivalent)
Libft authorized: n/a
Description: An IRC server in C++ 98
```

C++98でIRCサーバーを開発する必要があります。  
サーバー間の通信を処理してはいけません。  
実行ファイルは次のように実行されます: ./ircserv <port> <password>  
- port: IRC サーバーが受信 IRC 接続をリッスンするポート番号。
- password: 接続パスワード。サーバーに接続しようとするすべての IRC クライアントで必要になります。

> [!NOTE]
> subjectとevaluation scaleに poll() が記載されている場合でも、select()、kqueue()、epoll() などの同等の関数を使用できます。

### 1. 要件
- サーバーは複数のクライアントを同時に処理でき、ハングアップしない必要があります。
- forkは許可されません。すべての I/O 操作は非ブロッキングである必要があります。
- これらすべての操作 (読み取り、書き込み、および listen など) を処理するために使用できるのは、1 つの poll() (または同等のもの) のみです。

> [!WARNING]
> 非ブロッキング ファイル記述子を使用する必要があるため、poll() (または同等のもの) を使用せずに読み取り/受信または書き込み/送信関数を使用することが可能であり、サーバーはブロックされません。ただし、システム リソースの消費量が増えます。したがって、poll() (または同等のもの) を使用せずに任意のファイル記述子で読み取り/受信または書き込み/送信を試行すると、評価は 0 になります。

- 複数の IRC クライアントが存在します。そのうちの 1 つを参照として選択する必要があります。評価プロセスでは、参照クライアントが使用されます。
- 参照クライアントは、エラーが発生することなくサーバーに接続できる必要があります。
- クライアントとサーバー間の通信は、TCP/IP (v4 または v6) を介して行う必要があります。
- 参照クライアントをサーバーで使用する方法は、公式 IRC サーバーで使用する方法と同様である必要があります。ただし、実装する必要があるのは、次の機能だけです。:
  - 参照クライアントを使用して、認証、ニックネームとユーザー名の設定、チャンネルへの参加、プライベート メッセージの送受信ができる必要があります。
  - 1 つのクライアントからチャンネルに送信されたすべてのメッセージは、チャンネルに参加している他のすべてのクライアントに転送される必要があります。
  - オペレーターと一般ユーザーが必要です。
  - 次に、チャンネル オペレーターに固有のコマンドを実装する必要があります。:
    - KICK - クライアントをチャンネルから追い出す
    - INVITE - クライアントをチャンネルに招待する
    - TOPIC - チャンネルのトピックを変更または表示する
    - MODE - チャンネルのモードを変更する:
      - i: 招待専用チャンネルの設定/削除
      - t: チャンネル オペレーターに対する TOPIC コマンドの制限の設定/削除
      - k: チャンネル キー (パスワード) の設定/削除
      - o: チャンネル オペレーター権限の付与/取得
      - l: チャネルへのユーザー制限を設定/削除します
- もちろん、クリーンなコードを記述することが求められます。

### 2. MacOSの場合のみ
> [!NOTE]
> MacOS は他の Unix OS と同じように write() を実装していないため、fcntl() を使用できます。他の Unix OS と同様の動作を得るには、ファイル記述子を非ブロッキング モードで使用する必要があります。

> [!WARNING]
> ただし、fcntl() は次のようにのみ使用できます:
fcntl(fd, F_SETFL, O_NONBLOCK);
その他のフラグは禁止されています。

### 3. テスト例

起こりうるすべてのエラーと問題 (部分的なデータの受信、帯域幅の低さなど) を徹底的に検証します。  
サーバーが送信したすべてのデータを正しく処理していることを確認するには、nc を使用して次の簡単なテストを実行できます。

```
\$> nc -C 127.0.0.1 6667
com^Dman^Dd
\$>
```

Ctrl+D を使用して、コマンドを複数の部分に分けて送信します: 'com'、次に 'man'、次に 'd\n'。  
コマンドを処理するには、まず受信したパケットを集約して再構築する必要があります。

## Bonus part

IRC サーバーに追加できる追加機能は次のとおりです。これにより、IRC サーバーが実際の IRC サーバーにさらに似てきます:
- ファイル転送処理
- bot
