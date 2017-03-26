CLIツールがGoで作られていることが増えたので自分もGoで作ってみようかなと思い、
Goの勉強がてら簡単なCLIツールを作ってみました。

curlを使ってGitHubでホスティングされているリポジトリ上のファイルをダウンロードするCLIツールです。
GitHub上のファイルは次のようなURLが付与されています。

```
https://raw.githubusercontent.com/<ユーザー名>/<リポジトリ名>/<ブランチ、タグ、リビジョン番号>/<リポジトリのルートから目的のファイルへの相対パス>
```

ですが、これは長いしそらで手打ちするのは割りと難しいです。

例えば、pyenv-installerでpyenvをインストールする場合、次のようなコマンドを実行します。

https://github.com/pyenv/pyenv-installer#github-way-recommended

```
$ curl -L https://raw.githubusercontent.com/pyenv/pyenv-installer/master/bin/pyenv-installer | bash
```

ghscrを使うと次のようになります

```
$ ghscr get pyenv/pyenv-installer bin/pyenv-installer | bash
```

短いしこれならそらで手打ちできる気がします。

master以外から取得したい場合、

```
$ ghscr get <ユーザー名>/<リポジトリ名>/<ブランチ、タグ、リビジョン番号> <リポジトリのルートから目的のファイルへの相対パス>
```

または

```
$ ghscr get <ユーザー名>/<リポジトリ名>/<ブランチ、タグ、リビジョン番号>/<リポジトリのルートから目的のファイルへの相対パス>
```

となります。

内部で curlコマンドを呼び出しており、curlの -o と -O オプションをそのままサポートしています。
ちゃんと作るなら外部コマンドを呼び出すのではなくライブラリを使うのでしょうが、そこまで作り込んでないです。

このツールの主な想定する用途はインストールスクリプトのダウンロードです。

## できればやりたいこと

### パイプで渡すのではなく、直接実行するサブコマンドの作成

例えばこんな感じ

```
$ ghscr exec pyenv/pyenv-installer bin/pyenv-installer
```

デフォルトはbashで実行して拡張子が.pyならpythonで実行みたいなこと。