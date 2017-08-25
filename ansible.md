Ansibleのロールやモジュールを [Ansible Galaxyで公開](https://galaxy.ansible.com/suzuki-shunsuke/)しています。
ダウンロード数などは[このページ](https://galaxy.ansible.com/list#/roles?page=1&page_size=20&users=suzuki-shunsuke&order=-download_count,name)が分かりやすいです。もっと使って欲しい(切ない)。
各リポジトリのREADMEやコメントは英語で書かれています。
VagrantとTravis CIを用いてテストしています。
[ansible-*](https://github.com/suzuki-shunsuke?utf8=%E2%9C%93&tab=repositories&q=ansible-*&type=&language=)という名前のリポジトリがそれです。deprecatedにしたものも幾つかあるので注意。

## モジュールの開発

大部分はロールですが、モジュールも幾つか作っています。  
モジュールの開発に関する情報は公式も含めて非常に少ないので苦労しました([stackoverflowで質問しました](http://stackoverflow.com/questions/40021547/i-have-copied-the-ansible-copy-module-to-the-project-but-the-copied-module-doe))。

* [ansible-pyenv-module](https://github.com/suzuki-shunsuke/ansible-pyenv-module): pyenv install だけでなく、uninstall, versions, globalなどをサポート
* [ansible-rbenv-module](https://github.com/suzuki-shunsuke/ansible-rbenv-module)
* [ansible-gvm-module](https://github.com/suzuki-shunsuke/ansible-gvm-module)
* [ansible-go-module](https://github.com/suzuki-shunsuke/ansible-go-module): goのモジュールをインストールするモジュール
* [ansible-ghq-module](https://github.com/suzuki-shunsuke/ansible-ghq-module): motemen/ghq を用いてリポジトリをクローンするモジュール

## 余談

* 2017/08/25に初めて[PR](https://github.com/suzuki-shunsuke/ansible-pyenv/pull/14)をもらいました。やったね