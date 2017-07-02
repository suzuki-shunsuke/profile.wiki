# yeoman generator

* [generator-ss-flask](https://github.com/suzuki-shunsuke/generator-ss-flask)
  * Dockerを使ってFlaskアプリケーションを開発するgenerator
  * Flask以外のFW(DjangoやTornado)でも使える
* [generator-ss-validate-commit-msg](https://github.com/suzuki-shunsuke/generator-ss-validate-commit-msg)
  * validate-commit-msgをインストールしてnpm scriptsを設定するだけのgenerator
  * しょぼいけど便利

あまり作れていないですけど、何か始めるたびに同じようなことを繰り返している気がするので
もっとyeoman generatorに落とし込んで生産性を高めたいです。

これらのgeneratorはnpmで公開はしていないのでインストールする場合は`git clone` して `npm link` してください。
以前yeoman generator作っていたときはnpmに公開するほど万人向けのgeneratorではなかったので公開しない方針だったのですが、
これ書いているうちに公開できるものは公開しても良い気がしてきました。

余談ですがnpmに公開しなくても`git clone` して `npm link`してしまえば使える node は便利だなと書いてて思いました。