https://qiita.com/yutaka-tanaka/items/b91c142915ec8359c7e7

```sh
$ nc -C  0.0.0.0 6667
PASS password                  
NICK yournickname
:irc.example.net 432 * yournickname :Nickname too long, max. 9 characters
NICK your        
USER your 0 * :Your Real Name
:irc.example.net 001 your :Welcome to the Internet Relay Network your!~your@localhost
:irc.example.net 002 your :Your host is irc.example.net, running version ngircd-26.1 (x86_64/pc/linux-gnu)
:irc.example.net 003 your :This server has been started Thu Jan 23 2025 at 05:28:44 (UTC)
:irc.example.net 004 your irc.example.net ngircd-26.1 abBcCFiIoqrRswx abehiIklmMnoOPqQrRstvVz
:irc.example.net 005 your RFC2812 IRCD=ngIRCd CHARSET=UTF-8 CASEMAPPING=ascii PREFIX=(qaohv)~&@%+ CHANTYPES=#&+ CHANMODES=beI,k,l,imMnOPQRstVz CHANLIMIT=#&+:10 :are supported on this server
:irc.example.net 005 your CHANNELLEN=50 NICKLEN=9 TOPICLEN=490 AWAYLEN=127 KICKLEN=400 MODES=5 MAXLIST=beI:50 EXCEPTS=e INVEX=I PENALTY FNC :are supported on this server
:irc.example.net 251 your :There are 1 users and 0 services on 1 servers
:irc.example.net 254 your 1 :channels formed
:irc.example.net 255 your :I have 1 users, 0 services and 0 servers
:irc.example.net 265 your 1 1 :Current local users: 1, Max: 1
:irc.example.net 266 your 1 1 :Current global users: 1, Max: 1
:irc.example.net 250 your :Highest connection count: 1 (3 connections received)
:irc.example.net 375 your :- irc.example.net message of the day
:irc.example.net 372 your :- **************************************************
:irc.example.net 372 your :- *             H    E    L    L    O              *
:irc.example.net 372 your :- *  This is a private irc server. Please contact  *
:irc.example.net 372 your :- *  the admin of the server for any questions or  *
:irc.example.net 372 your :- *  issues.                                       *
:irc.example.net 372 your :- **************************************************
:irc.example.net 372 your :- *  The software was provided as a package of     *
:irc.example.net 372 your :- *  Debian GNU/Linux <https://www.debian.org/>.   *
:irc.example.net 372 your :- *  However, Debian has no control over this      *
:irc.example.net 372 your :- *  server.                                       *
:irc.example.net 372 your :- **************************************************
:irc.example.net 376 your :End of MOTD command
JOIN #example
:your!~your@localhost JOIN :#example
:irc.example.net 353 your = #example :@your
:irc.example.net 366 your #example :End of NAMES list
PRIVMSG #example :Hello, IRC!
:irc.example.net NOTICE your :Connection statistics: client 0.1 kb, server 2.3 kb.
ERROR :Server going down
```