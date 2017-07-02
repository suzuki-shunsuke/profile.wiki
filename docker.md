Dockerのイメージを作って[Docker Hubで公開](https://hub.docker.com/u/suzukishunsuke/)しています。
[*.docker](https://github.com/suzuki-shunsuke?utf8=%E2%9C%93&tab=repositories&q=docker&type=&language=)という名前のリポジトリがそれです。
と言っても最近はプロジェクトごとにイメージをビルドするのであまり公開していないです。
自分でイメージを作るときは、ミニマムにすることを心がけています。

以前はinitシステムとして[dumb-init](https://github.com/Yelp/dumb-init)を使っていましたが、
最近は[baseimage-docker](https://github.com/phusion/baseimage-docker)をベースにしています。