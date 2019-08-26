## 目次
1. [CSSの記述場所](#cssの記述場所)
1. [idとclass](#idとclass)
1. [プロパティ](#プロパティ)
    1. [文字色](#文字色) - color
    1. [フォントサイズ](#フォントサイズ) - font-size
    1. [フォント種類](#フォント種類) - font-family
    1. [幅](#幅) - width
    1. [高さ](#高さ) - height
    1. [境界線](#境界線) - border
    1. [余白](#余白) - margin, padding
    1. [配置方法](#配置方法) - positon, top, left
    1. [背景色](#背景色) - background-color
    1. [背景画像](#背景画像) - background-image, background-repeat
    1. [カーソル](#カーソル) - cursor

## CSSの記述場所
大きく3種類の記述方法があります。

### head内で指定する
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    h1{
      color: red;
    }
  </style>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

### style属性で指定
この方法は推奨されません。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1 style="color:red;">Hello HTML</h1>
</body>
</html>
```

### 別ファイルに記述し読み込む
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <link href="style.css" rel="stylesheet">
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

```css
/* style.css */
h1{
  color: red;
}
```

## idとclass
タグに対して指定する方法だとページ中の全てのタグが対象になってしまう。特定の箇所だけを指定するには`id`や`class`を使用する。

### id
ページ中の一箇所だけを指定する場合には`id`属性を用いる。idはページ中で重複があってはならない点に注意する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #orange {
        color: yellow;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2 id="apple">アップル</h2>
  <h2 id="orange">オレンジ</h2>
  <h2 id="pineapple">パイナップル</h2>
</body>
</html>
```

### class
`id`がただ一箇所を指定するのと異なり、ページ中の複数箇所をまとめて指定する場合には`class`属性を用いる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description{
        color: gray;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description">りんごは冬の果物</p>

  <h2>オレンジ</h2>
  <p class="description">オレンジはビタミンCが豊富</p>

  <h2>パイナップル</h2>
  <p class="description">パイナップルは南国発祥の果物</p>
</body>
</html>
```

## プロパティ
### 文字色
色を指定する箇所は「色名」の他に、RGBなどでも指定ができる。　以下の例はすべて同じ色。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description-1{
        color: gray;
    }
    .description-2{
        color: #808080;
    }
    .description-3{
        color: rgb(128, 128, 128);
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description-1">りんごは冬の果物</p>
  <p class="description-2">りんごは冬の果物</p>
  <p class="description-3">りんごは冬の果物</p>
</body>
</html>
```

### フォントサイズ

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description{
        font-size: 36pt;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description">りんごは冬の果物</p>
</body>
</html>
```

フォントサイズの値は以下のように、「サイズ名」「em」「ex」「%」で指定することができる。

```css
/* <absolute-size> 値 */
font-size: xx-small;
font-size: x-small;
font-size: small;
font-size: medium;
font-size: large;
font-size: x-large;
font-size: xx-large;

/* <relative-size> 値 */
font-size: larger;
font-size: smaller;

/* <length> 値 */
font-size: 12px;
font-size: 0.8em;

/* <percentage> 値 */
font-size: 80%;

/* グローバル値 */
font-size: inherit;
font-size: initial;
font-size: unset;
```
※[MDN](https://developer.mozilla.org/ja/docs/Web/CSS/font-size)より引用。


### フォント種類
フォントはOSやユーザー環境によって何がインストールされているかまちまちであるため、以下はCSSで予め決められた「フォントセット」を指定する方法を示しています。例えば`monospace`は「等幅フォント」を意味しますが、実際に表示されるフォントはブラウザが自動的にマッチした物を選択してくれます。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description-1{ font-family: serif; }      /* 明朝 */
    .description-2{ font-family: sans-serif; } /* ゴシック */
    .description-3{ font-family: monospace; }  /* 等幅フォント */
    .description-4{ font-family: cursive; }    /* 筆記体・草書体 */
    .description-5{ font-family: fantasy; }    /* 装飾的 */
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description-1">りんごは冬の果物 / Apple is a winter fruit</p>
  <p class="description-2">りんごは冬の果物 / Apple is a winter fruit</p>
  <p class="description-3">りんごは冬の果物 / Apple is a winter fruit</p>
  <p class="description-4">りんごは冬の果物 / Apple is a winter fruit</p>
  <p class="description-5">りんごは冬の果物 / Apple is a winter fruit</p>
</body>
</html>
```

直接フォントを指定する方法もあります。複数のフォントを指定した場合、一番最初に見つかったフォントが適用されます。どれにも該当しない場合を考え、最後に「フォントセット」を指定しておくのが良いでしょう。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .description{
        font-family: "メイリオ", Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", sans-serif;
    }
  </style>
</head>
<body>
  <h1>フルーツ</h1>
  <h2>アップル</h2>
  <p class="description">りんごは冬の果物 / Apple is a winter fruit</p>
</body>
</html>
```

### 幅
widthプロパティを用いることで、指定した要素の横幅を指定することができる。「px」などの他に「%」などによる指定も可能。%の場合、ウィンドウサイズを変更するとそれに合わせて動的にサイズも変わってくれる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box{
        border: 1px solid gray; /* わかりやすいように境界線を引く */
        margin: 10px;           /* 周りに余白をつける */
        padding: 10px;          /* 内部に余白をつける */
    }

    #box-1{ width: 300px; }
    #box-2{ width: 500px; }
  </style>
</head>
<body>
    <div id="box-1" class="box"></div>
    <div id="box-2" class="box"></div>
</body>
</html>
```

### 高さ
heightプロパティを用いることで、指定した要素の高さを指定することができる。「px」などの他に「%」などによる指定も可能。%の場合、ウィンドウサイズを変更するとそれに合わせて動的にサイズも変わってくれる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box{
        border: 1px solid gray; /* わかりやすいように境界線を引く */
        margin: 10px;           /* 周りに余白をつける */
        padding: 10px;          /* 内部に余白をつける */
    }

    #box-1{ height: 50px; }
    #box-2{ height: 100px; }
  </style>
</head>
<body>
    <div id="box-1" class="box"></div>
    <div id="box-2" class="box"></div>
</body>
</html>
```

### 境界線
borderプロパティを使用し、指定した要素の周囲に境界線を描画できる。以下の例では「1pxの太さの細い線を、灰色(グレー)で描画する」という指定になる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box{
        border: 1px solid gray; /* わかりやすいように境界線を引く */
        margin: 10px;           /* 周りに余白をつける */
        padding: 10px;          /* 内部に余白をつける */
    }
  </style>
</head>
<body>
    <div class="box"></div>
</body>
</html>
```
solide(細い線)の部分は以下の指定にすることができる。

| 値 | 内容 |
|:-----:|---------|
| none | 線を引かない。他のボーダーと重なる場合は、他の値が優先される |
| hidden | 線を引かない。他のボーダーと重なる場合は、この値が優先される |
| solide | 1本線 |
| double | 2本線 |
| dashed | 破線 |
| dotted | 点線 |
| groove | 立体的にくぼんだ線 |
| ridge | 立体的に隆起した線 |
| inset | 上と左が暗く、下と右が明るく表示され、立体的にくぼんだように見える線 |
| outset | 上と左が明るく、下と右が暗く表示され、立体的に隆起したように見える線 |


### 余白
paddingプロパティを使用すると指定した要素の内部に、marginプロパティを使用すると指定した要素の外側に余白を設けることができる。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #outer{
        border: 1px solid gray; /* わかりやすいように境界線を引く */
        width: 500px;
    }

    #box{
        border: 1px solid red;  /* わかりやすいように境界線を引く */
        margin: 10px;           /* 周りに余白をつける */
        padding: 10px;          /* 内部に余白をつける */
    }
  </style>
</head>
<body>
    <div id="outer">
        <div id="box">中身</div>
    </div>
</body>
</html>
```
`margin`や`padding`は上下左右すべてに余白を設定してくれるが、上だけまたは下だけに余白をつけたいこともある。そういった場合はそれ専用のプロパティが用意されている。

|  値  | 内容 |
|----|-----|
|padding-top| 内部の「上」に余白を設定する |
|padding-bottom| 内部の「下」に余白を設定する |
|padding-left| 内部の「左」に余白を設定する |
|padding-right| 内部の「右」に余白を設定する |
|margin-top| 外側の「上」に余白を設定する |
|margin-bottom| 外側の「下」に余白を設定する |
|margin-left| 外側の「左」に余白を設定する |
|margin-right| 外側の「右」に余白を設定する |

上記以外にも`margin`や`padding`の記述方法を工夫することでも同様に実現できます。（この方法は慣れない内は直感的にわかりづらいですね）

|  CSS  |   内容   |
|-------|----------|
|padding: 10px;| 「上下左右」に10pxの余白を設定 |
|padding: 10px 20px;| 「上下」に10px, 「左右」に20pxの余白を設定 |
|padding: 10px 20px 30px;| 「上」に10px, 「左右」に20px、「下」に30pxの余白を設定 |
|padding: 10px 20px 30px 40px;| 「上」に10px, 「右」に20px、「下」に30px、「左」に40pxの余白を設定 |

※marginも同様

### 配置方法
`postion`プロパティを使用すると、`top`,`left`プロパティを用いて指定した要素が表示される座標をコントロールすることができる。画面の左上を0とし`top`で上から何px下にずらすか、`left`で何px右にずらすかを指定する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    body{
        margin: 0px;
        padding: 0px;
    }

    #box{
        position: absolute;
        top: 30px;
        left: 50px;

        border: 1px solid red;  /* わかりやすいように境界線を引く */
        width: 100px;
        height: 100px;
    }
  </style>
</head>
<body>
    <div id="box"></div>
</body>
</html>
```

`positon`の値には次の物がある。

|  値  | 内容 |
| :----: | ------- |
| static | 初期値。top, leftは使用できない |
| absolute | ウィンドウの左上を基準とし、絶対位置で指定（親要素のpositonにstatic以外の値が指定されている場合は親要素の左上を基準とする） |
| relative | 現在の表示位置を基準とし、相対位置で指定 |
| fixed | abosluteと指定方法は同じだが、スクロールしても位置が固定される |

また`top`, `left`の他に、`bottom`, `right`もあり、必要に応じて使い分ける。

### 背景色
背景色の設定は`background-color`プロパティを使用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box{
        margin: 10px;
        padding: 10px;
        width: 100px;
        height: 100px;
    }

    #box-1{
        background-color: red;
    }
    #box-2{
        background-color: blue;
    }
    #box-3{
        background-color: yellow;
    }
  </style>
</head>
<body>
    <div id="box-1" class="box"></div>
    <div id="box-2" class="box"></div>
    <div id="box-3" class="box"></div>
</body>
</html>
```

### 背景画像
背景色の設定は`background-color`プロパティを使用する。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    #box{
        background-image: url(https://s3-ap-northeast-1.amazonaws.com/neec2017a/bg_uyuni.jpg);
        width: 800px;
        height: 534px;
    }
    
    #inner{
    	position: absolute;
    	top: 217px;
    	left: 300px;
    	width: 200px;
    	height: 100px;
    	line-height: 100px;
    	text-align: center;
    	background-color: rgba(255, 255, 255, 0.6);
    }
  </style>
</head>
<body>
    <div id="box">
        <div id="inner">テキスト</div>
    </div>
</body>
</html>
```

### カーソル

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
  <style>
    .box{
    	border: 1px solid gray;
        width: 100px;
        height: 100px;
    }

    #box-1{ cursor: pointer; }
    #box-2{ cursor: crosshair; }
    #box-3{ cursor: move; }
    #box-4{ cursor: wait; }
    #box-5{ cursor: help; }
    #box-6{ cursor: url('https://s3-ap-northeast-1.amazonaws.com/neec2017a/cur.png'), auto; }
  </style>
</head>
<body>
    <div id="box-1" class="box">pointer</div>
    <div id="box-2" class="box">crosshair</div>
    <div id="box-3" class="box">move</div>
    <div id="box-4" class="box">wait</div>
    <div id="box-5" class="box">help</div>
    <div id="box-6" class="box">url()</div>
</body>
</html>
```

|   値        |  内容                  |
| ----------- | --------------------- |
|  auto       | ブラウザがいい感じに選択するカーソル(初期値) |
| default　    | OSなどで標準のカーソル |
| pointer    | リンクの上に乗った際のカーソル |
| crosshair  | 十字 |
| move       | 移動 |
| text       | テキスト編集 |
| wait　      | 処理中 |
| help       | ヘルプ| 
| progress　   | 進行中 |
| url('http://〜')　| 指定した画像をカーソルにする |
