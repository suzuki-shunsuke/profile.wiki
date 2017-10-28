OSSのライブラリ・フレームワーク・コマンドラインツールを時々作ったりします。

大体新しい順

* [ryml](https://github.com/suzuki-shunsuke/ryml)
  * node製CLIツール
  * HTTPリクエストをcurlより手軽に実行するためのツール
  * リクエストパラメータをYAMLで記述でき、頑張ってエスケープする必要もない
  * 手軽にコマンドヒストリから前に実行したコマンドを呼び出せないのが難点
* [git-rm-branch](https://github.com/suzuki-shunsuke/git-rm-branch)
  * Go製CLIツール
  * gitのブランチを削除するためのツール
* [rterror](https://github.com/suzuki-shunsuke/rterror)
  * 初めてのGoパッケージ
  * ランタイムエラーをハンドリングするためのシンプルなパッケージ
* [japanese-holiday-api](https://github.com/suzuki-shunsuke/japanese-holiday-api)
  * 日本の休日を取得するAPI
  * 内閣府が提供するCSVを元にしている
  * Go製(Goの勉強を兼ねて。Echoやgormを使っている)
  * 実際に使うなら[Varnish](https://varnish-cache.org/)も使うと良いと思う
  * TODO: APIのリファレンスを書く
* [exvar.py](https://github.com/suzuki-shunsuke/exvar.py)
  * Python製CLIツール
  * gitで管理しにくい設定を管理するためのフレームワーク
  * [pypiで公開](https://pypi.python.org/pypi/exvar)
  * 出来れば他の言語(Go, Ruby, Node)にも移植したい
  * [[exvar.py 紹介]]
* [cht](https://github.com/suzuki-shunsuke/cht)
  * Python製CLIツール
  * Slackのincoming webhooksを使って直前のコマンドが終了した際に通知
  * [pypiで公開](https://pypi.python.org/pypi/cht)
  * [[cht 紹介]]
* [ghscr](https://github.com/suzuki-shunsuke/ghscr)
  * Go製CLIツール
  * GitHubでホスティングされているファイルを取得
  * Goの勉強がてら作ってみた初めてのGoプログラム
  * [[ghscr 紹介]]
* [dirssh](https://github.com/suzuki-shunsuke/dirssh)
  * CLIツール(シェルスクリプト)
  * zshのhookを利用して動的にssh_configを探して -F オプションで指定
  * zshのみサポート
  * [[dirssh 紹介]]
* [ssh-seed](https://github.com/suzuki-shunsuke/ssh-seed)
  * Node製CLIツール
  * sshの鍵及びそのパスフレーズをまとめて生成し、SSHエージェントに登録
  * プロジェクトのSSH鍵の管理に使える
  * [npmで公開](https://www.npmjs.com/package/ssh-seed)
  * [[ssh-seed 紹介]]
* [dckrm](https://github.com/suzuki-shunsuke/dckrm)
  * CLIツール(シェルスクリプト)
  * Dockerのイメージやコンテナを削除するユーティリティ
  * 一時ファイルに一覧を出力し、エディタで削除するイメージ(コンテナ)を選択
  * [[dckrm 紹介]]
* [sqlalchemy-validation](https://github.com/suzuki-shunsuke/sqlalchemy-validation)
  * Pythonのフレームワーク
  * SQLAlchemyというQRマッパーにバリデーション機能を付与
  * [pypiで公開](https://pypi.python.org/pypi/sqlalchemy_validation)
  * バリデーションルールを独自に追加したりできないのがイマイチ
　　　　* [[sqlalchemy-validation 紹介]]
* [pysigma](https://github.com/pysigma)
  * Pythonのフレームワーク
  * 汎用的なバリデーションフレームワーク
  * 永遠に未完成
* [payjp_wrapper](https://github.com/suzuki-shunsuke/payjp_wrapper)
  * Pythonのライブラリ
  * [pay.jpの公式 Python ライブラリ](https://github.com/payjp/payjp-python)のラッパー
  * 公式ライブラリが明らかに pythonic ではなかった(CのコードをそのままPythonにした感じだった)のでラッパーを書いた
  * APIの失敗を例外として処理するようにした