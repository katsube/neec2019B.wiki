## 目次
1. [JavaScriptのバージョンと歴史](#javascriptのバージョンと歴史)
1. [デバッグ方法](#デバッグ方法)
    1. [GoogleChrome](#googlechrome)
        1. [デベロッパーツールの起動](#デベロッパーツールの起動)
        1. [Elements](#elements)
        1. [Console](#console)
        1. [Sources](#sources)
        1. [Network](#network)
        1. [Application](#application)
    1. [FireFox](#firefox)
        1. [開発ツールの起動](#開発ツールの起動)
1. [JavaScriptの記述場所](#javascriptの記述場所)
1. [基本文法](#基本文法)
    1. [演算子](#演算子)
    1. [変数と配列](#変数と配列)
    1. [選択構造](#選択構造)
    1. [反復構造](#反復構造)
    1. [関数](#関数)
1. [イベント処理](#イベント処理)
    1. [読み込み完了](#読み込み完了) - load, beforeunload
    1. [クリック](#クリック) - click, dblclick
    1. [マウス](#マウス) - mouse(down|up|over|enter|out|leave|move), contextmenu, wheel
        1. [マウスと要素の当たり判定](#マウスと要素の当たり判定)
        1. [マウスのボタン操作](#マウスのボタン操作)
        1. [マウスのクリックと動きを同時に捕捉する](#マウスのクリックと動きを同時に捕捉する)
    1. [キーボード](#キーボード) - key(down|press|up)
    1. [フォーム](#フォーム) - submit, change, focus, blur, select
        1. [フォーム部品の様々なイベント](#フォーム部品の様々なイベント)
        1. [フォームの送信をコントロール](#フォームの送信をコントロール)
1. [HTML操作](#HTML操作)
    1. [文書情報](#文書情報)
        1. [内容を取得する](#内容を取得する)
        1. [内容を変更する](#内容を変更する)
        1. [内容を削除する](#内容を削除する)
    1. [属性](#属性)
        1. [属性を取得する](#属性を取得する)
        1. [属性を変更する](#属性を変更する)
        1. [属性を削除する](#属性を削除する)
    1. [CSS](#css)
        1. [CSSのclassを取得する](#cssのclassを取得する)
        1. [CSSのclassを追加する](#cssのclassを追加する)
        1. [CSSのclassを削除する](#cssのclassを削除する)
        1. [CSSのclassが存在すれば削除、なければ追加する](#cssのclassが存在すれば削除なければ追加する)
        1. [CSSを直接指定する](#cssを直接指定する)
        1. [CSSで設定されている値を取得する](#cssで設定されている値を取得する)
    1. [フォーム操作](#フォーム操作)
        1. [フォームに入力されている値を取得する](#フォームに入力されている値を取得する)
        1. [フォームに値をセットする](#フォームに値をセットする)
1. [ビルトインオブジェクト](#ビルトインオブジェクト)
    1. [数学](#数学)
        1. [乱数](#乱数) - Math.random()
        1. [数値の切り捨て・切り上げ・四捨五入](#数値の切り捨て切り上げ四捨五入) - Math.ceil(), Math.floor(), Math.round()
        1. [最大値と最小値](#最大値と最小値) - Math.max(), Math.min()
    1. [型変換](#型変換)
    1. [文字列](#文字列)
        1. [文字列を連結](#文字列を連結) - str.concat()
        1. [文字列のマッチング](#文字列のマッチング) - str.match()
        1. [文字列を置換](#文字列を置換) - str.replace()
        1. [文字列の切り出し](#文字列の切り出し) - str.substr()
        1. [文字列を分割](#文字列を分割) - str.split()
    1. [配列](#配列)
        1. [配列の長さ](#配列の長さ) - array.length
        1. [配列に追加](#配列に追加) - array.push(), array.unshift()
        1. [配列から削除](#配列から削除) - array.pop(), array.shift()
        1. [配列をソート](#配列をソート) - array.sort()
        1. [配列を反転](#配列を反転) - array.reverse()
        1. [配列を検索](#配列を検索) - array.indexOf()
        1. [配列を文字列に結合](#配列を文字列に結合) - array.join()
        1. [配列を順番に処理](#配列を順番に処理) - array.forEach()
    1. [時間](#時間)
    1. [エンコード・デコード](#エンコード・デコード)

## JavaScriptのバージョンと歴史

|   版  |   公開日   |      特徴      |
| :---: | --------  | ------------- |
|   1   | 1997年06月 | 初版       |
|   2   | 1998年06月 | ISO/IEC 16262 international standardに完全な対応 |
|   3   | 1999年12月 | ・正規表現  ・文字列の改善  ・新しいコントロール構文  ・try/catch  ・数字のその他の書式化フォーマット　 |
|   4   |    放棄    |  |
|   5   | 2009年12月 | ・"strictモード"  ・初期化時に発生しがちなエラー回避。  ・多くの曖昧な部分、および仕様に準拠  ・getterやsetter、JSONライブラリのサポート  ・より完全なオブジェクトの属性のリフレクション |
|  5.1  | 2011年06月 | |
|   6(2015)   | 2015年06月 | 劇的な進化。クラス、モジュール、イテレータ、for/ofループ、Pythonスタイルのジェネレータ、アロー関数、2進数および8進数の整数リテラル、Map、Set、WeakMap、WeakSet、プロキシ、テンプレート文字列、let、const、型付き配列、デフォルト引数、Symbol、Promise、分割代入、可変長引数 |
| 2016  | 2016年06月 | |
| 2017  | 2017年06月 | |

※[Wikipedia](https://ja.wikipedia.org/wiki/ECMAScript)より抜粋

## デバッグ方法
### GoogleChrome
#### デベロッパーツールの起動
1. デバッグ中に機能拡張がいたずらをしたり、機能拡張のメッセージが表示される場合があるので、機能拡張をOFFにするか[ポータブル版のGoogleChrome](https://portableapps.com/apps/internet/google_chrome_portable)などで行うとトラブルが少ない
1. デベロッパーツールを起動します。メニューから「その他のツール＞デベロッパーツール」とたどる  
![デベロッパーツール](image/js_chrome_debug1.png)
1. 以下のような画面になる（表示場所が異なったり、別のウィンドウになっていたり、デフォルトの表示項目が異なる場合もある）  
![デベロッパーツール](image/js_chrome_debug2.png)

#### Elements
現在画面に表示されているHTMLなどをツリー状に表示してくれます。JSなどでHTMLを改変した場合は、それ合わせてリアルタイムに表示内容が変わります。  
![デベロッパーツール](image/js_chrome_debug3.png)  

また

* タグを一時的に書き換えて表示結果を確認する (保存はされない)
* タグが画面上でどこに位置するか視覚的に表示
* タグにどのようなスタイル(CSS)が指定されているか表示、一時的にON/OFFも

といった充実した機能が含まれています。

#### Console
JSが実行された際に、エラーやワーニングが発生した場合にここに表示されます。またConsoleで直接JavaScriptを実行することも可能です。JSのビルドイン関数(クラス)などはもちろん、現在表示しているページ中で関数やクラスを直接実行できます。  
![デベロッパーツール](image/js_chrome_debug4.png)  

またJS内から直接このConsoleに文字列や変数などを表示させることも可能。

```javascript
//ConsoleにHelloWorldと表示
console.log('HelloWorld');

//配列をConsoleに表示 (Console上ではわかりやすく表示してくれる)
var arr = [1,2,3,4,5];
console.log(arr);
```

#### Sources
現在表示中のページが外部からどのようなファイルを読み込んでいるかをドメイン別に表示してくれる。  
![デベロッパーツール](image/js_chrome_debug5.png)  

#### Network
サーバに対してどのようなリクエストが行われたか詳細を表示してくれる。  
![デベロッパーツール](image/js_chrome_debug6.png)  

* リクエスト開始から終了までの時間
* リクエスト内容
* レスポンス内容

#### Application
ブラウザがローカルに保存している内容(Cookie, WebStorage, 各種キャッシュなど)や定義、ServiceWorkerなどを確認できます。  
![デベロッパーツール](image/js_chrome_debug7.png)  


### FireFox
#### 開発ツールの起動
1. 開発ツールを起動します。メニューから「開発ツール＞開発ツールを表示」とたどる  
![開発ツール](image/js_ff_debug1.png)  
![開発ツール](image/js_ff_debug2.png)  
1. 以下の画面が表示される （表示場所が異なったり、別のウィンドウになっていたり、デフォルトの表示項目が異なる場合もある）  
![開発ツール](image/js_ff_debug3.png)  

各種機能についてはGoogleChromeと近しいためここでの説明は割愛する。

## JavaScriptの記述場所
大きく3種類の記述方法があります。

### body内に記述
描画速度を向上させる目的でbodyタグの終了直前に記述することが多いが、body内であればどこに書いても良い。またhead内にも記述できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <script>
    alert('Hello JS');
  </script>
</body>
</html>
```

### タグのイベント属性に記述
最近は推奨されていないが、フォーム部品などに記述することができる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <form>
    <button onclick="alert('Hello JS');">ボタン</button>
  </form>
</body>
</html>
```

### 外部ファイルに記述
src属性で外部のJSファイルを読み込める。これもheadやbody内のいずれかに記述することができるが、パフォーマンスの観点からbodyの終了タグ前に記述することが多い。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <script src="lib.js"></script>
</body>
</html>
```
```javascript
/*
 * lib.js
 */
alert('Hello JS');
```



## 基本文法
### 演算子

```javascript
/*------------------------------*/
/* 代入                          */
/*------------------------------*/
a  = a + 1;
a += 1;
```

```javascript
/*------------------------------*/
/* 比較演算子                     */
/*------------------------------*/
if( a == b )   //型を考慮しない
if( a != b )   //型を考慮しない
if( a === b )  //型を考慮する
if( a !== b )  //型を考慮する
if( a >= b )
if( a <= b )
if( a > b )
if( a < b )
```

```javascript
/*------------------------------*/
/* 論理演算子                     */
/*------------------------------*/
if( (a == b) && (a != b) )
if( (a == b) || (a != b) )
if( ! (a == b) )
```

```javascript
/*------------------------------*/
/* 算術演算子                     */
/*------------------------------*/
//　一般的な演算子が使用できる
a = a + b;
a = a - b;
a = a * b;
a = a / b;
a = a % b;  //剰余算
a++;
a--;
```

```javascript
/*------------------------------*/
/* ビット演算子                    */
/*------------------------------*/
// 一般的なビット演算子が使用できる
a = a & b;  //論理積
a = a | b;  //論理和
a = a ^ b;  //排他的論理和(XOR)
a = ~a;     //否定
a = a << 1  //左シフト
a = a >> 1  //右シフト(符号維持)
a = a >>> 1  //右シフト(符号破棄)
```

```javascript
/*------------------------------*/
/* 文字列演算子                   */
/*------------------------------*/
// + で文字列を連結できる
a  = "He" + "llo";
a += "World";
```

```javascript
/*------------------------------*/
/* その他                        */
/*------------------------------*/
// 三項演算子
a = ( a > b)? "foo":bar;

// 配列要素の削除
var arr1 = [1,2,3];
var arr2 = {foo:123, bar:"Hello"}
delete arr1[1];
delete arr2["foo"];   // どちらかというとハッシュの削除に利用する

// 型の調査
typeof "Hello";       // "string"
typeof 123;           // "number"
typeof true;          // "boolean"
typeof null;          // "object"
typeof function(){};  // "function"
typeof new Date();    // "object"
```

#### 優先順位
![演算子の優先順位](/katsube/neec2017B/wiki/image/js_operator1.png)  
※[MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Guide/Expressions_and_Operators)より

### 変数と配列

```javascript
/*------------------------------*/
/* 変数                          */
/*------------------------------*/
var integer = 123;
var string  = "HelloWorld";

/*------------------------------*/
/* 配列                          */
/*------------------------------*/
// 通常の配列
var arr1 = [1, 2, 3];
arr1[0]  = 1;
arr2[1]  = 2;
arr3[2]  = 3;

// 連想配列(ハッシュ)
var arr2 = {
      foo: 123 
    , bar: "HelloWorld"
};
```

### 選択構造

```javascript
/*------------------------------*/
/* if                           */
/*------------------------------*/
if( foo === bar ){
    // ...
}
else if( 0 < hoge && hoge < 100 ){
    // ...
}
else{
    // ...
}
// {} は内部の処理が1行のみの場合は省略可能。

/*------------------------------*/
/* switch〜case                 */
/*------------------------------*/
switch(foo){
    case 'apple':
        //....
        break;
    case 'banana':
        //....
        break;
    default:
        break;
}

//フォールスルーも可能
switch(foo){
    case 'apple':
    case 'banana':
        //....
        break;
    default:
        break;        
}
```

### 反復構造

```javascript
/*------------------------------*/
/* while                        */
/*------------------------------*/
//通常のwhile
while(true){
  // ...
}

//do〜whileも使用可能
do{
  // ...
}
while(true);

/*------------------------------*/
/* for                          */
/*------------------------------*/
for(var i=0; i<100; i++){
  // ...
}
```

### 関数

```javascript
/*------------------------------*/
/* 通常の関数                     */
/*------------------------------*/
function add(a, b){
    return(a + b);
}
add(100, 50);  //=>150

/*------------------------------*/
/* 無名関数(クロージャー)            */
/*------------------------------*/
// 変数に入れる
var add = function(a, b){
    return(a + b);
};
add(100, 50);  //=>150

// 関数にクロージャーを引数として渡す
foo("hoge", function(){
    // ...
});

// 即時実行
(function(){
  // ...
})();
```

## イベント処理
### 読み込み完了
ページ内のHTMLの読み込みが完了した段階で[load](https://developer.mozilla.org/ja/docs/Web/Reference/Events/load)イベントが発火する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>

  <script>
    // 最近の記述方法
    document.addEventListener("load", function(event) {
      // 読み込み完了時の処理
      console.log('loaded');
    });

    // 古い書き方
    window.onload = function(){
      // 読み込み完了時の処理
      console.log('loaded');
    }
  </script>
</body>
</html>
```

[beforeunload](https://developer.mozilla.org/ja/docs/Web/Reference/Events/beforeunload)イベントは現在のページから、他のページへ遷移する直前に発火する。何らかの処理を挟むことが可能になり、文字列を`return`すれば確認用のダイアログを表示してくれる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p><a href="https://www.google.com">Google</a></p>

  <script>
    // バックボタンやリンクなどで他のページへ遷移する直前に発火
    window.addEventListener("beforeunload", function(e) {
      var confirmationMessage = "他のページへ移動しても良いですか？";

      e.returnValue = confirmationMessage;     // Gecko and Trident
      return(confirmationMessage);             // Gecko and WebKit
    });
  </script>
</body>
</html>
```

### クリック
[click](https://developer.mozilla.org/ja/docs/Web/Events/click)イベントで、特定のタグをクリックした際の挙動を指定できる。クリックではなくダブルクリックを捕捉したい場合は[dblclick](https://developer.mozilla.org/ja/docs/Web/Events/dblclick)イベントを使用する。なお`click`と`dblclick`は通常同じタグへ同時に指定しても期待した通りには動作しない点に注意。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <form>
    <button type="button" id="btn">Click Me!</button>
  </form>

  <script>
    var btn = document.querySelector('#btn');     //ボタンのオブジェクトを取得
    btn.addEventListener("click", function(e) {   //イベント設定
        alert('(ﾟ∀ﾟ)');
    });
  </script>
</body>
</html>
```

### マウス
#### マウスと要素の当たり判定
[mouseenter](https://developer.mozilla.org/ja/docs/Web/Events/mouseenter)で指定した要素と重なり合った場合に、[mouseleave](https://developer.mozilla.org/ja/docs/Web/Events/mouseleave)で指定した要素から離れた場合のイベントを捕捉できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p><img id="uyuni" src="https://s3-ap-northeast-1.amazonaws.com/neec2017a/bg_uyuni.jpg"></p>

  <script>
    var uyuni = document.querySelector('#uyuni');       //画像のオブジェクトを取得

    uyuni.addEventListener("mouseenter", function(e) {  //マウスカーソルが重なった
        console.log('mouseenter', e);
    });
    uyuni.addEventListener("mouseleave", function(e) {  //マウスカーソルが離れた
        console.log('mouseleave', e);
    });
  </script>
</body>
</html>
```
マウスが動いた際のイベントは[mousemove](https://developer.mozilla.org/ja/docs/Web/Events/mousemove)となる。マウスが動き続けている間イベントが発生し続ける。

```html
<script>
  var uyuni = document.querySelector('#uyuni');      //画像のオブジェクトを取得

  uyuni.addEventListener("mousemove", function(e) {  //マウスカーソルが動いた
    console.log('mousemove', e);
  });
</script>
```

#### マウスのボタン操作
またマウスのボタンを押した時、押した指を戻した時といったイベントや、いわゆる右クリック、マウスホイールのイベントも捕捉可能だ。なお以下のように`mousedown`と`contextmenu`を同時に同じ要素に指定し右クリックすると、2つのイベントが同時に着火する点に注意すること。
```html
<script>
  var uyuni = document.querySelector('#uyuni');       //画像のオブジェクトを取得

  uyuni.addEventListener("mousedown", function(e) {   //マウスのボタンを押した
      console.log('mousedown', e);
  });
  uyuni.addEventListener("mouseup", function(e) {     //マウスのボタンを押した後に戻した
      console.log('mouseup', e);
  });
  uyuni.addEventListener("contextmenu", function(e) {   //右クリック
      console.log('contextmenu', e);
  });
  uyuni.addEventListener("wheel", function(e) {         //ホイール
      console.log('wheel', e);
  });
</script>
```

#### マウスのクリックと動きを同時に捕捉する
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #canvas{width:200px; height:200px; border:1px solid gray;}
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas"></div>

  <script>
    var canvas = document.querySelector('#canvas');
    var click_flag = false;

    //マウスのボタンを押下している間はフラグを立てる
    canvas.addEventListener("mousedown",  function(e){ click_flag = true;  });
    canvas.addEventListener("mouseup",    function(e){ click_flag = false; });
    canvas.addEventListener("mouseleave", function(e){ click_flag = false; });
    
    //マウスが動いている、なおかつクリックしている間だけ処理を実行
    canvas.addEventListener("mousemove", function(e) {
       if(click_flag){
         console.log('click & mousemove', e);
       }
    });
  </script>
</body>
</html>
```

次のようにも書けることを期待したいが、現状だとブラウザにより実装状況が異なるため、残念ながらまともに使えない。
```javascript
canvas.addEventListener("mousemove", function(e) {
  if( e.button >= 1 ){
    console.log('click & mousemove', e);
  }
});
```

### キーボード
[keydown](https://developer.mozilla.org/ja/docs/Web/Events/keydown)でキーボードのキーを押した瞬間、[keyup](https://developer.mozilla.org/ja/docs/Web/Events/keyup)でキーを戻した時のイベントが捕捉できます。なお押している間は`keydown`イベントが発火され続ける。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <form>
    <textarea id="txt" rows="30" cols="5"></textarea>
  </form>

  <script>
    var txt = document.querySelector('#txt');       //テキストエリアのオブジェクトを取得

    txt.addEventListener("keydown", function(e) {  //キーを押した
        console.log('keydown', e);
    });
    txt.addEventListener("keyup", function(e) {   //キーを押して戻した
        console.log('keyup', e);
    });
  </script>
</body>
</html>
```
`keydown`と似た[keypress](https://developer.mozilla.org/ja/docs/Web/Events/keypress)イベントがあるが、こちらはいわゆるEnterや矢印キーなどでは発火せず文字のみに反応する。状況に応じて使い分ける。

### フォーム
#### フォーム部品の様々なイベント

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <form>
    <input type="text" id="txt">
  </form>

  <script>
    var txt = document.querySelector('#txt');     //テキストボックスのオブジェクトを取得

    txt.addEventListener("change", function(e) {  //内容が変更された
        console.log('change', e);
    });
    txt.addEventListener("focus", function(e) {   //フォーカスされた
        console.log('focus', e);
    });
    txt.addEventListener("blur", function(e) {    //フォーカスが外れた
        console.log('blur', e);
    });
    txt.addEventListener("select", function(e) {  //文字列等が選択された（マウスやキーボードで選択する）
        console.log('select', e);
    });
  </script>
</body>
</html>
```

#### フォームの送信をコントロール
次の例では送信ボタンを押されたイベントを拾い、本当に送信してよいか確認用のダイアログを表示している。キャンセルボタンが押された場合はイベントをキャンセルする。これを応用すれば入力された値のチェックを行い正しく入力された場合にのみ次の画面へ遷移するといったことも可能。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <form id="frm" action="https://www.google.co.jp/search?ie=UTF-8">
    <input type="text" name="q">
    <button>送信</button>
  </form>

  <script>
    var frm = document.querySelector('#frm');     //フォームのオブジェクトを取得

    frm.addEventListener("submit", function(e) {  //送信イベントが発生した
      if( ! confirm('本当に送信しても良い？') ){
        e.preventDefault();    //イベントをキャンセル
      }
    });
  </script>
</body>
</html>
```

## HTML操作
### 文書情報
#### 内容を取得する
[element.innerHTML](https://developer.mozilla.org/ja/docs/Web/API/Element/innerHTML)を参照することでタグの内容を取得できる。`innerHTML`の箇所を[textContent](https://developer.mozilla.org/ja/docs/Web/API/Node/textContent)とするとタグが削除され素のテキストが取得できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #message{width:200px; height:200px; border:1px solid gray;}
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="message">
    <strong>蝶</strong>のように舞、8時頃に帰る
  </div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn     = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var message = document.querySelector("#message");  //描画領域のオブジェクトを取得

    btn.addEventListener("click", function(e) {   //クリックされた
      var txt1 = message.innerHTML;
      var txt2 = message.textContent;
      console.log(txt1);
      console.log(txt2);
    });
  </script>
</body>
</html>
```

#### 内容を変更する
[element.innerHTML](https://developer.mozilla.org/ja/docs/Web/API/Element/innerHTML)にHTMLを代入することで、当該タグの内容を書き換えることができる。HTMLではなく素のテキストを挿入したい場合は`innerHTML`の箇所を[textContent](https://developer.mozilla.org/ja/docs/Web/API/Node/textContent)とします。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #canvas{width:200px; height:200px; border:1px solid gray;}
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas">
    ※ここが変化するよ
  </div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画領域のオブジェクトを取得
    var list   = [
        "りんご&#127822;"
      , "パイナップル&#127821;"
      , "バナナ&#127820;"
      , "洋なし&#127824;"
      , "もも&#127825;"
      , "さくらんぼ&#127826;"
      , "イチゴ&#127827;"
      , "メロン&#127816;"
    ];

    btn.addEventListener("click", function(e) {   //クリックされた
      var i = Math.floor(Math.random() * 100) % list.length;
      canvas.innerHTML = list[i];
    });
  </script>
</body>
</html>
```
#### 内容を削除する
[element.innerHTML](https://developer.mozilla.org/ja/docs/Web/API/Element/innerHTML)にnullや空文字列を代入すれば内容を削除することができる。element自身は残る。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #message{width:200px; height:200px; border:1px solid gray;}
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="message">
    <strong>蝶</strong>のように舞、8時頃に帰る
  </div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn     = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var message = document.querySelector("#message");  //描画領域のオブジェクトを取得

    btn.addEventListener("click", function(e) {   //クリックされた
      message.textContent = null;
    });
  </script>
</body>
</html>
```

div自身も削除したい場合は以下のように記述する。

```javascript
btn.addEventListener("click", function(e) {   //クリックされた
  // message.textContent = null;
  message.parentNode.removeChild(message);
});
```

### 属性
#### 属性を取得する
[element.getAttribute](https://developer.mozilla.org/ja/docs/Web/API/Element/getAttribute)を参照することで属性の値を取得できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <img id="uyuni" src="https://s3-ap-northeast-1.amazonaws.com/neec2017a/bg_uyuni.jpg">

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn   = document.querySelector("#btn");    //ボタンのオブジェクトを取得
    var uyuni = document.querySelector("#uyuni");  //画像のオブジェクトを取得

    btn.addEventListener("click", function(e) {   //クリックされた
      var src = uyuni.getAttribute("src");
      console.log(src);
    });
  </script>
</body>
</html>
```

#### 属性を変更する
[element.setAttribute](https://developer.mozilla.org/ja/docs/Web/API/Element/setAttribute)で属性の値を変更できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <img id="uyuni" src="https://s3-ap-northeast-1.amazonaws.com/neec2017a/bg_uyuni.jpg">

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn   = document.querySelector("#btn");    //ボタンのオブジェクトを取得
    var uyuni = document.querySelector("#uyuni");  //画像のオブジェクトを取得

    btn.addEventListener("click", function(e) {   //クリックされた
      uyuni.setAttribute("src", "https://s3-ap-northeast-1.amazonaws.com/neec2017a/MachuPicchu.jpg");
    });
  </script>
</body>
</html>
```

#### 属性を削除する
[element.removeAttribute](https://developer.mozilla.org/ja/docs/Web/API/Element/removeAttribute)で属性の値を変更できる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" style="color:red;">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {   //クリックされた
      canvas.removeAttribute("style");
    });
  </script>
</body>
</html>
```

### CSSを操作する
#### CSSのclassを取得する
前述の[属性を取得する](#属性を取得する)で取ってくる方法と、[element.classList](https://developer.mozilla.org/ja/docs/Web/API/Element/classList)を参照する方法がある。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
    .red { color:red; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box red">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      console.log( canvas.getAttribute("class") );
      console.log( canvas.classList );
    });
  </script>
</body>
</html>
```

#### CSSのclassを追加する
[element.classList](https://developer.mozilla.org/ja/docs/Web/API/Element/classList)の`add`メソッドを利用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
    .red { color:red; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      canvas.classList.add("red");
    });
  </script>
</body>
</html>
```

#### CSSのclassを削除する
[element.classList](https://developer.mozilla.org/ja/docs/Web/API/Element/classList)の`remove`メソッドを利用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
    .red { color:red; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box red">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      canvas.classList.remove("red");
    });
  </script>
</body>
</html>
```

#### CSSのclassが存在すれば削除、なければ追加する
[element.classList](https://developer.mozilla.org/ja/docs/Web/API/Element/classList)の`toggle`メソッドを利用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
    .red { color:red; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box red">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      canvas.classList.toggle("red");
    });
  </script>
</body>
</html>
```

#### CSSを直接指定する
[element.style](https://developer.mozilla.org/ja/docs/Web/API/HTMLElement/style)を利用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      canvas.style.color = "red";
    });
  </script>
</body>
</html>
```
styleにつづいてCSSのプロパティ名を指定し、代入すれば良い。ただしJavaScriptの文法上`background-color`などハイフン(-)は変数名やメソッド名などに使用できないため、以下のようにハイフンを削除しキャメルケースにする。

```javascript
element.style.backgroundColor = "red";
```

#### CSSで設定されている値を取得する
[window.getComputedStyle()](https://developer.mozilla.org/en-US/docs/Web/API/Window/getComputedStyle)を利用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box { width:100px; height:100px; border:1px solid gray; }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <div id="canvas" class="box">こんにちは</div>

  <form>
    <button type="button" id="btn">押す</button>
  </form>

  <script>
    var btn    = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    var canvas = document.querySelector("#canvas");  //描画用divのオブジェクトを取得

    btn.addEventListener("click", function(e) {      //クリックされた
      //全て取得
      console.log(
        window.getComputedStyle(canvas)
      );

      //プロパティを個別に取得
      console.log(
        window.getComputedStyle(canvas).getPropertyValue("width")
      );
    });
  </script>
</body>
</html>
```

### フォーム操作
#### フォームに入力されている値を取得する

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    form {
      /* フォームをページの中央に置く */
      margin: 0 auto;
      width: 600px;
      /* フォームの範囲がわかるようにする */
      padding: 1em;
      border: 1px solid #CCC;
      border-radius: 1em;
      /* フォント設定 */
      font-size: 12pt;
    }
    label {
      /* すべてのラベルを同じサイズにして、きちんと揃える */
      display: inline-block;
      width: 150px;
      text-align: right;
    }
    form div + div {
      margin-top: 5px;
    }
    #btn-outer{
      text-align: center;
    }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <form>
    <div>
      <label for="name">テキストボックス:</label>
      <input type="text" id="name">
    </div>
    <div>
      <label for="kansou">テキストエリア:</label>
      <textarea id="kansou" rows="10" cols="50"></textarea>
    </div>

    <div>
      <label for="address">プルダウン:</label>
      <select id="address">
        <option value="1">北海道</option>
        <option value="2">青森県</option>
        <!-- 中略 -->
        <option value="46">鹿児島県</option>
        <option value="47">沖縄県</option>
      </select>
    </div>

    <div>
      <label for="sex">ラジオボタン:</label>
      <input type="radio" name="sex" value="male">男性
      <input type="radio" name="sex" value="female">女性
    </div>

    <div>
      <label for="fruit">チェックボックス:</label>
      <input type="checkbox" name="fruit" value="apple">りんご
      <input type="checkbox" name="fruit" value="banana">バナナ
      <input type="checkbox" name="fruit" value="pineapple">パイナップル
    </div>

    <div id="btn-outer">
      <button type="button" id="btn">押す</button>
    </div>
  </form>

  <script>
    var btn = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    btn.addEventListener("click", function(e) {   //クリックされた
      // idを指定し簡単に取ってこれる
      console.log( "[テキストボックス] ", document.querySelector("#name").value    ); 
      console.log( "[テキストエリア] ",   document.querySelector("#kansou").value  ); 
      console.log( "[プルダウン] ",     document.querySelector("#address").value ); 
      
      // セレクタを工夫する
      console.log( "[ラジオボタン] ", document.querySelector("input[name=sex]:checked").value ); 

      // チェックボックスは複数選択されていることを考慮する
      var checkbox = document.querySelectorAll("input[name=fruit]:checked");  //querySelector"All"
      checkbox.forEach(function(element, index, array){
          console.log( "[チェックボックス] ", element.value);
      });
    });
  </script>
</body>
</html>
```

#### フォームに値をセットする

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    form {
      /* フォームをページの中央に置く */
      margin: 0 auto;
      width: 600px;
      /* フォームの範囲がわかるようにする */
      padding: 1em;
      border: 1px solid #CCC;
      border-radius: 1em;
      /* フォント設定 */
      font-size: 12pt;
    }
    label {
      /* すべてのラベルを同じサイズにして、きちんと揃える */
      display: inline-block;
      width: 150px;
      text-align: right;
    }
    form div + div {
      margin-top: 5px;
    }
    #btn-outer{
      text-align: center;
    }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
  <form>
    <div>
      <label for="name">テキストボックス:</label>
      <input type="text" id="name">
    </div>
    <div>
      <label for="kansou">テキストエリア:</label>
      <textarea id="kansou" rows="10" cols="50"></textarea>
    </div>

    <div>
      <label for="address">プルダウン:</label>
      <select id="address">
        <option value="1">北海道</option>
        <option value="2">青森県</option>
        <!-- 中略 -->
        <option value="46">鹿児島県</option>
        <option value="47">沖縄県</option>
      </select>
    </div>

    <div>
      <label for="sex">ラジオボタン:</label>
      <input type="radio" name="sex" value="male">男性
      <input type="radio" name="sex" value="female">女性
    </div>

    <div>
      <label for="fruit">チェックボックス:</label>
      <input type="checkbox" name="fruit" value="apple">りんご
      <input type="checkbox" name="fruit" value="banana">バナナ
      <input type="checkbox" name="fruit" value="pineapple">パイナップル
    </div>

    <div id="btn-outer">
      <button type="button" id="btn">押す</button>
    </div>
  </form>

  <script>
    var btn = document.querySelector("#btn");     //ボタンのオブジェクトを取得
    btn.addEventListener("click", function(e) {      //クリックされた
      // idを指定し簡単に設定できる
      document.querySelector("#name").value    = "しまねっこ"; 
      document.querySelector("#kansou").value  = "ほげー"; 
      document.querySelector("#address").value = 47;
      
      // セレクタを工夫する
      document.querySelector("input[name=sex][value=female]").checked  = true; 
      document.querySelector("input[name=fruit][value=apple]").checked = true; 
    });
  </script>
</body>
</html>
```


## ビルトインオブジェクト
### 数学
#### 乱数
Math.random()
#### 数値の切り捨て・切り上げ・四捨五入
Math.ceil(), Math.floor(), Math.round()
#### 最大値と最小値
Math.max(), Math.min()

### 型変換

### 文字列
#### 文字列を連結
str.concat()
#### 文字列のマッチング
str.match()
#### 文字列を置換
str.replace()
#### 文字列の切り出し
str.substr()
#### 文字列を分割
str.split()

### 配列
#### 配列の長さ
array.length
#### 配列に追加
array.push(), array.unshift()
#### 配列から削除
array.pop(), array.shift()
#### 配列をソート
array.sort()
#### 配列を反転
array.reverse()
#### 配列を検索
array.indexOf()
#### 配列を文字列に結合
array.join()
#### 配列を順番に処理
array.forEach()

### 時間

### エンコード・デコード

