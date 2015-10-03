コードを読んで理解したことをここにまとめて行きます

WIP

## 起点
https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/index.html

- [この辺](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/index.html#L158-L186)で必要なjavascriptをロードしている
- [この辺](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/index.html#L187-L196)はGoogle Analyticsで分析するために訪問者を記録するためのものなので無視
- ロードしている中でmain.jsが処理の起点になっている

## url.js
https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/url.js

- 即時関数（関数を作ってすぐ実行する）で出来ている(即時関数が便利な理由[★](http://qiita.com/katsukii/items/cfe9fd968ba0db603b1e))

 - [関数の定義](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/url.js#L1): urlを引数にしている
 - [現在のURLを指定して実行](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/url.js#L39)
 - `url`というグローバル変数を定義する[★](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/url.js#L37)

※. Javascriptのgolobal変数は全てwindowオブジェクトの変数として定義する
例. 以下は等価で全てwindowオブジェクトの変数を定義している

```
window.url = 'http://example.com';
window['url'] = 'http://example.com';

/* 
 * 裸で触るとスコープを駆け上るので、値を設定するときは危険だから
 * この書き方は使わないでね。今のscopeから昇るときにwindow.url
 * にたどり着く前に同名の変数があるとそれを上書きしちゃいます。
 * /
url = 'http://example.com'; 
```

取得の際も同じようにアクセスできます
```
console.debug(window.url)
console.debug(window['url'])
console.debug(url) // 非推奨
// 全て=> 'http://example.com'
```

## main.js
https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js


#### [必要な変数を初期化](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js#L3-L15)

####  main.jsが実行される時点で先述の通りurlには現在のurlがオブジェクトとして格納されている

```
> console.debug(url)
> => Object {http://localhost:3000/: undefined, hash: undefined}
```

### [26 * letters.length](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js#L21)
26はアルファベットの合計数、lettersはA-Fの文字が定義されてるけど用途はこれを読んでる時点ではよく分からない


### `_`はunderscore.jsのインスタンス
[★](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js#L23)

[宣言](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/two.js#L77)
[global objectに設定](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/third-party/two.js#L87-L94)

### [soundsBuffered](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js#L23-L34)
[_.after](http://underscorejs.org/#after)は引数count回分呼ばれたら実行されるファンクションを作る。

例.
```
> var whenCalled = function(){ console.debug('called') }
> var call = _.after(3, whenCalled);

> call()
undefined
> call()
undefined
> call()
'called'
```

つまりsoundsBufferedは`アルファベット数 * A-F`回呼ばれたら実行するファンクション。



![](https://drive.google.com/file/d/0B-jdnZOJbr7XUW15ZzVWU1RJTWM/view?usp=sharing)

