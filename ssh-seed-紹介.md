ssh-seedはssh鍵の管理を簡略化してくれるCLIツールです。
ssh-seed.ymlという設定ファイルに生成したい鍵の一覧を記述すると

1. パスフレーズの作成
2. 鍵の生成(ssh-keygen)
3. sshエージェントへの登録(ssh-add)

までまとめて行ってくれます(各鍵のパスフレーズはssh-seed.pass.ymlに書き込まれます)。

各ステップのオプション(パスフレーズの長さやssh-keygenコマンドのオプションetc)なども
ssh-seed.ymlに記述できます。

詳細は [README](https://github.com/suzuki-shunsuke/ssh-seed/blob/master/README.md) や [HELP](https://github.com/suzuki-shunsuke/ssh-seed/blob/master/HELP) を読んで下さい。

## 具体的な使用例

プロジェクトのssh鍵の鍵の管理にお困りではないでしょうか?
自分が携わったプロジェクトでは

* アプリケーションの実行環境(本番, 検証, ローカル(vm), etc)
* サーバのロール(AP, 踏み台, DB, Jenkins Master, Jenkins Slave, etc)

ごとにそれぞれ鍵を作らないといけませんでした。
上の例だと少なくとも 3 * 5 = 15個は作らないといけません(実際にはもっとありました)。

他の人に鍵を用意してもらうとなると、頼むのも申し訳なくなるくらいです。

また、

1. なんか鍵があるけどなんの鍵なのかわからなくなった
2. 鍵のパスフレーズがわからなくなった

なんてことはないでしょうか？

そういったssh鍵の管理を楽にするのが `ssh-seed` です。

自分の携わったプロジェクトではAnsible Playbookを管理するリポジトリがあり、
Playbookで公開鍵をサーバに配置するようにしていました。

そこでそのリポジトリに ssh-seed.yml を含め、各開発者が `ssh-seed` コマンドを実行するだけで
鍵の作成が行えるようにしました。
秘密鍵とssh-seed.pass.ymlは.gitignoreに記載しました。

開発者はどんな鍵を作らないといけないのかということについて考える必要はありません。
ただ、 `ssh-seed` というコマンドを実行すればよいのです。
