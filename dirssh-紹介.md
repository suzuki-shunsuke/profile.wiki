ansibleのplaybookなどをリポジトリで管理する場合、ssh configファイル(以下sshcfg)も一緒に管理すべきです。
ansibleやvagrant, packerやfabricと言ったsshを使うツールは参照するsshcfgのパスを設定できます。
それらのコードを管理するリポジトリでsshcfgも管理し、それを参照するようにすべきです。
sshコマンドでは-Fオプションでsshcfgを指定できますが、sshするたびに-Fオプションを指定するのは面倒です。
sshcfgと同じディレクトリでsshコマンドを叩くならまだしも、サブディレクトリで

```
$ ssh -F ../../../../sshcfg ホスト名
```

のように指定するのは大変です。

そこで dirssh では zsh の　precmd フックを使い、カレントディレクトリからルートまでsshcfgを探し、見つけたらそれを参照するように動的にエイリアスを設定します。dirsshは次の2つの環境変数で設定します。

* DIRSSH_CFGNAME: 探索するsshcfgの名前。デフォルトは `dirsshcfg`
* DIRSSH_ALIAS: 設定するエイリアスの名前。デフォルトは `dirssh`

デフォルトでは敢えて割りと不親切にしています。良く言えばおせっかいではないです。

個人的には次のような設定をオススメします(この設定をdirenvで管理しても良いと思います)。

```
export DIRSSH_CFGNAME=sshcfg
export DIRSSH_ALIAS=ssh
```

## 注意点

あくまでエイリアスなのでサブシェルには引き継がれません。

## zshのみ対応(bash, fishなど非対応)

bashにはzshみたいなフックの機構がないらしいですね。trapを使えば出来るとか出来ないとか(深く調べてない)。

https://superuser.com/questions/175799/does-bash-have-a-hook-that-is-run-before-executing-a-command