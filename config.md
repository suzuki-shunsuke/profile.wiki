# 設定ファイル

設定ファイルをGitHubで管理する場合、
[dotfilesという一つのリポジトリに様々なソフトウェアの設定ファイルをまとめる手法](http://qiita.com/b4b4r07/items/b70178e021bef12cd4a2)がよく使われます。

しかし、自分は各ソフトウェアの設定を別のリポジトリで管理するようにしています。
1つのリポジトリで管理してしまったほうが楽な側面もある気はするのですが、
**本質的にそれらは独立したコードであり、同じリポジトリで管理すべきではない**と思っているからです。

[*.confというリポジトリ名のもの](https://github.com/suzuki-shunsuke?utf8=%E2%9C%93&tab=repositories&q=conf&type=&language=)がそれです(ansible-*-confはansibleのロールであり、別物です)。

サーバやVagrantのVM, ローカルのPCのセットアップにAnsibleを利用している関係上、
これらの設定は基本的にこれらをインストールするAnsibleのロールを作成し、Ansibleを利用してインストールするようにしています。

例えば、[ansible-zsh-conf](https://github.com/suzuki-shunsuke/ansible-zsh-conf)はzshの設定ファイルをインストールするためのAnsible Roleです。