コードを読んで理解したことをここにまとめて行きます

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
26はアルファベットの合計数、lettersはA-Fの文字が定義されていて、`Neuronal-Synchrony/assets/`の下のディレクトリに対応してそう。A-Fそれぞれに２６個の同名のmp3ファイルがある。おそらく一個のmp3がキーボードに対応していて、モードがA-F通りあり切り替わると音が変るという風になっていそう（予想）。

![](https://4086b1341d2e7df1946176a564c09b3c754abcea.googledrive.com/secure/AB5fxWDEuqegK3yzCg4CPTUDhnLPqEe7BPr98HtBtbvLj5IsHRZ2jvoaRLOgj_D4Do-d8_4AJ4oFqdtW5K5sPLdPDV3C0rs93Msz1BF3ox_pW-0UilGSz-YM99PuqTa6-yC3-Q_ziP95CQnZGATj6kxyGNoStvr2Uw2R2L23gb5s0hIKhhEtSr5Ds2WfPSgPoI8U28gfIgdYxqg-hWwcjcQvmL6mF0l6XDF_qoqgMvHzIZfnfF77963AUvtMK0JQ6c6yX1k8HsfYWwm1-9lxF1lQg0-Rp9awHY8tE-2zicsGWZvEVnUZarZJCvw5HPnNhy8vO0ahqXQya8BM9TCPD0cQy-Pc3dQ6mfbsJJ8y-Tbp9ezTPk5aDnel0pMT31ptq759NDDOlCEdxqMZE3CkGzmFXe-RezCzTuZ8gB0i5oFfmeY_OJGQt3mig3JP9rRD7RVjS9hAeiOKFK8emaTwM1HIcviTuMZtoUossmUf87YTEUJS5px3YshuGu6xdoWSwunWQv08D4XodFXYHMmi6qrihvqqZjPQ0OY00omMZ50YSIKDf97Fuwdabe_RhDR3U1-4rQlV6Sno/host/0B-jdnZOJbr7XUkgybU1zYUs0dG8/Screen%20Shot%202015-10-03%20at%2012.28.08%20PM.png)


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
初期ロードのどのタイミングかわらないけど、[この辺](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/main.js#L25-L29)でmp3をロードしてバッファしている模様
![](https://4086b1341d2e7df1946176a564c09b3c754abcea.googledrive.com/secure/AB5fxWCD262AW36guT10rmkEM3sgLxCwUT6se_ezFMv_7QN7ioDyjNmoikFmdtmu3TPKOsKjyJL-wcaebk7iWGRtafOr12N35dqsO9lnIhY5StaQTe90n_6x93C93YYVSco2l97rDgR2XDbT1woin2uf5rO6OpNGs_aTcdY5SgCHi-Mujo8EFkU-bTAr9iDjt5ALcIr5zXjA_t58wHXvuyj3148Vl9AIaEdGHtFCTSwqcA5W90obCbuyRWejpemMpU1hO4V9omDT2KMHy_Fg_oWLdWqVnSRJjJ2WxQV_o7yVXsjPz41yoP-BmNuo-YLJhE-nOrYosc3ZxjkK07is5_qJBpFMICBJqsJxo14RxKKiJ8y8uY6DM7E30sHyj_G4Vq-ZrH9Rn_SFnDm6FZgJXMpoa7X3DffRfeGvYtRTqir0Bzk2NF2aWweQWfuCmqFLoOtgFNNbJmcUp76RzZWgP_IKpAIw4BDK-pet82FDkIysta2PuYQC3aachlpsOtSfmw2hYctJPPdNYDSGhAtpP28fuy418E9CN9zdFDzGMCfxtHOeMPL5tDQFsntqRY5e1VbJebhQIzYR/host/0B-jdnZOJbr7XUkgybU1zYUs0dG8/Screen%20Shot%202015-10-03%20at%2012.44.12%20PM.png)

### Sound class
[sound.js](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/sound.js)で定義されているクラス

HTML５の音を操作する標準機能である[AudioContext](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/sound.js#L9)をロードして使っている

newすると[指定されたurlのファイルをロードして各Soundのインスタンス変数に格納する](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/sound.js#L26-L35)
このクラスはその他[play,pause,stopなどの音の操作を担当する](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/sound.js#L76-L115)

## initialize()


## animation.js(星)
- [この辺](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/animations.js#L1679-L1799)がL keyを押した時に再生されるzigzag animationの定義。ただ、押したkeyと再生されるanimationの対応付けは（おそらく）なされていない。
- 他にも[clay](https://github.com/suzukimilanpaak/Neuronal-Synchrony/blob/master/src/animations.js#L402-L545), dotted_spiral, suspension, confetti, timer, ufo, splites, moon, strikeなどの関数が各animationを描画するための動きのコードになっている

### キーとアニメーションの関係
- キーを受け取っている場所[★](https://github.com/jonobr1/Neuronal-Synchrony/blob/7826292780e028b5334b9cd747ef84ee614c8765/src/main.js#L140)

- キーを元にトリガーしてる場所[★](https://github.com/jonobr1/Neuronal-Synchrony/blob/7826292780e028b5334b9cd747ef84ee614c8765/src/main.js#L246)

indexの値は`num,num`の二次元配列
Q-P: 0
A-L: 1
Z-M: 2