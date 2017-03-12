OSSのライブラリ・フレームワーク・コマンドラインツールを時々作ったりします。

* [sqlalchemy-validation](https://github.com/suzuki-shunsuke/sqlalchemy-validation)
  * Pythonの SQLAlchemyというQRマッパーにバリデーション機能を付与したフレームワーク
  * [pypiで公開](https://pypi.python.org/pypi/sqlalchemy_validation)
  * バリデーションルールを独自に追加したりできないのがイマイチ
* [dckrm](https://github.com/suzuki-shunsuke/dckrm): Dockerのイメージやコンテナを削除するユーティリティ
  * 一時ファイルに一覧を出力し、エディタで削除するイメージ(コンテナ)を選択するコマンドラインツール
* [pysigma](https://github.com/pysigma): Pythonの汎用的なバリデーションフレームワーク。永遠に未完成
* [payjp_wrapper](https://github.com/suzuki-shunsuke/payjp_wrapper): [pay.jpの公式 Python ライブラリ](https://github.com/payjp/payjp-python)のラッパー
  * 公式ライブラリが明らかに pythonic ではなかった(CのコードをそのままPythonにした感じだった)のでラッパーを書いた
  * APIの失敗を例外として処理するようにした
* [ssh-seed](https://github.com/suzuki-shunsuke/ssh-seed)
  * sshの鍵及びそのパスフレーズをまとめて生成し、SSHエージェントに登録してくれるコマンドラインツール
  * Node製
  * [npmで公開](https://www.npmjs.com/package/ssh-seed)
* [dirssh](https://github.com/suzuki-shunsuke/dirssh)
  * zshのhookを利用して動的にssh_configを探して -F オプションで指定するコマンドラインツール
  * シェルスクリプト
  * zshのみサポート
* [ghsrc](https://github.com/suzuki-shunsuke/dirssh)
  * GitHubでホスティングされているファイルを取得するコマンドラインツール
  * Go製
  * Goの勉強がてら作ってみた初めてのGoプログラム