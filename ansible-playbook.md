ArchLinuxやUbuntu, Macのセットアップを行うAnsible Playbookです。
Arch Linux版もあるにはあるのですが、だいぶ古いので次にArch Linuxをセットアップするタイミングで
ちゃんと作り直します。

* [ansible-playbook-mac](https://github.com/suzuki-shunsuke/ansible-playbook-mac)
  * 新しいMacをセットアップする際には [mac-boot](https://github.com/suzuki-shunsuke/mac-boot) を使ってワンライナーでセットアップするのですが、mac-bootの内部でこのplaybookを実行しています
* [ansible-playbook-ubuntu-cli](https://github.com/suzuki-shunsuke/ansible-playbook-ubuntu-cli)
  * [Vagrant Boxを公開中](https://atlas.hashicorp.com/suzuki-shunsuke/boxes/development-ubuntu) -> 公開しているboxに問題があるので時間があるときに更新したい
* [ansible.arch](https://github.com/suzuki-shunsuke/ansible.arch): Arch LinuxのデスクトップをセットアップするPlaybookだが、古い