Welcome to the starter-kit wiki!

### Clone
```
$ mkdir project_name
$ cd project_name/
$ git clone https://github.com/yuhiisk/starter-kit.git ./
```

### gulpをインストール
```
$ npm install -g gulp
```

### 依存npmモジュールをインストール
```
$ npm install
```

### タスクの実行
```
$ npm start
```

### Gulp tasks
```
$ gulp # build, serve, watch
$ gulp deploy # build, lint, test
$ gulp minify # ※WIP
```

### ディレクトリを指定してコンパイル
`src/sp/` を `dist/sp/` へ吐き出し
```
$ npm start -- -sp
```

## Sass
submoduleとして [orange-tabby](https://github.com/yuhiisk/orange-tabby) を使用することができます。
orange-tabby は yuhiisk が作ったWebサイト構築用のscssテンプレートです。

```
$ git submodule init && git submodule update
```

### Compassを使う
```
gulpfile.coffee
```

`styles` タスクの代わりに `compass` タスクを使用する。
`@import 'compass';` を忘れないこと。

### browserifyを使う
```
gulpfile.coffee
```

`coffee` タスクを `browserify` に置き換えて使えます。

### CSSスプライトを使う

`src/assets/img/sprite/` にフォルダを分けて配置する。
フォルダごとに scss と スプライト画像が生成されます。

```
$ gulp sprite # 全てのスプライトを生成
$ gulp sprite-[フォルダ名] # フォルダ単位でスプライトを生成
```

生成されたscssはimportして使用する。
詳しくは `src/scss/module/sprite-map.scss` を参照。
