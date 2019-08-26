## 目次
1. [HTMLとは](#HTMLとは)
    1. [歴史](#歴史)
    1. [様々なHTML](#様々なhtml)
    1. [教材](#教材)
1. [コーディング上の要点](#コーディング上の要点)
1. [HelloWorld](#helloworld)
1. [タイトルと段落](#タイトルと段落)
    1. [タイトル](#タイトル)
    1. [段落](#段落)
    1. [セクション](#セクション)
1. [テキストの意味付け](#テキストの意味付け)
1. [画像](#画像)
1. [ハイパーリンク](#ハイパーリンク)
1. [リスト](#リスト)
1. [テーブル](#テーブル)
1. [フォーム](#フォーム)

## HTMLとは
* 「HTML」その物は見た目を制御するための言語ではない点に注意すること。HTMLはあくまで「文書構造」を定義するための物である。最低限の見た目はWebブラウザが自動的に整えてくれるが、それらの機能を呼び出すための物ではない。
* Webページの見た目はスタイルシート(CSS)で別途指定する。
* このページでは必要最低限の書き方についてのみ触れる。HTML4.01時代とHTML5では考え方が異なる部分も多いので注意する。

### 歴史
| 版 |   年月     | 仕様 | 概要 |
| --- | --------- | ---- | ---- |
| 1.0     | 1993年06月 | [仕様](https://www.w3.org/MarkUp/draft-ietf-iiir-html-01.txt) | IETF(RFCの策定を行っている団体)により最初の版が公開される |
| 2.0     | 1995年11月 | [仕様](https://tools.ietf.org/html/rfc1866) | この版からW3Cによる管理に移行。 |
| 3.2     | 1997年1月14日 | [仕様](https://www.w3.org/TR/REC-html32.html) | 3.0は正式版が公開されず破棄されている |
| 4.0     | 1997年12月18日 | [仕様](https://www.w3.org/TR/REC-html40-971218/) | CSSが採用され、これまでとは大きく変わる |
| 4.01    | 1999年12月24日 | [仕様](https://www.w3.org/TR/html401/) | マイナーバージョンアップ。この版が長きに渡り使用されることになる |
| 5.0     | 2014年10月28日 | [仕様](https://www.w3.org/TR/2014/REC-html5-20141028/) | 紆余曲折を経てメジャーバージョンアップを果たす。 |
| 5.1     | 2016年11月1日  | [仕様](https://www.w3.org/TR/html51/) | マイナーバージョンアップ版 |

* HTML3まで、HTML4、HTML5でそれぞれ劇的な変化があった。
* 現在はHTML5が主流となってきたが、レガシーなサイトやシステムではHTML4が動作している場合もある。またエンジニアによってはHTML4相当の記述を行う人もいる

### 様々なHTML
#### XHTML
* HTML4.01を元にXMLによって書き直された物。
* HTMLは非常にゆるい言語でマークアップエンジニアには優しいが、HTML文書をプログラムなどで機械的に処理する際には中々に面倒。それを改善するために生み出された、いわば厳格なコーディングを求められるHTMLと言える。一時期騒がれていたが結果的にHTML5へ取って代わられた技術。

| 版 |   年月     | 概要 |
| ------- | --------- | ---- |
| 1.0     | 2000年1月26日 | 2002年8月1日に改訂版が出されている |
| 1.1     | 2001年5月31日 | 機能追加が行われたマイナーバージョンアップ版 |
| 2.0     | - | 利用者が見込めないことから中止に。 |

#### cHTML/iモード対応HTML
* ガラケーやPDAなどの携帯端末(電話)向けに開発されたHTML。"c"はCompactの頭文字。
* cHTMLをベースとしNTTドコモがiモード用に独自に開発したのがiモード対応HTML。
    * au、JPHONE(現在のソフトバンク)はWAPと呼ばれる携帯端末向けの国際的な仕様を採用したが開発者には響かなかった。見知らぬ言語よりも慣れ親しんだHTMLをベースとした物の方が作り手に優しかったため。その甲斐もありドコモはコンテンツを大量に集めることに成功し、WAP陣営は苦境に立たされることになる。
    * その後、スマホへの移行とともにcHTMLは役目を終える

### 教材
* Wikipedia [NintendoSwitch](https://ja.wikipedia.org/wiki/Nintendo_Switch)

## コーディング上の要点
1. 授業中に説明するもの
    * 「要素」と「属性」
    * 「開始タグ」と「終了タグ」
    * html, head, bodyの役割
    * DOCTYPE宣言
    * 文字コードの指定
    * 主要な要素と属性
1. シンタックス
    * HTMLタグはすべて半角文字
    * 大文字、小文字は問われないがどちらかに統一しておくのが望ましい
    * 以下のようなネストをしない  
      <code>&lt;div&gt; &lt;span&gt; &lt;/div&gt; &lt;/span&gt;</code>  
      正しくは以下  
      <code>&lt;div&gt; &lt;span&gt; &lt;/span&gt; &lt;/div&gt;</code>  
      <code>&lt;div&gt; &lt;/div&gt; &lt;span&gt; &lt;/span&gt;</code>
    * HTMLは多少記述ミスをしても「エラー」にはならない。表示が崩れるなど意図した挙動にならないだけで、何らかの表示がブラウザの解釈によって行われる
1. 文字コード
    * 文字コードは特別な事情がない限り**UTF-8**、**BOM無し**にしておくとトラブルが少ない
1. ホワイトキャラクター
    * 改行や半角スペース、タブなどの不可視文字は原則無視される
1. 文字参照
    * `<`や`>`を文中に記述したい場合は、`&lt;` `&gt;`といったように記述する。このような記述方法を「文字参照」と呼ぶ
    * `&lt;`のように文字で表現する方法以外に、`&#60;`のように文字コード(数値)で指定する方法もある。
        * 前者を「文字実体参照」
        * 後者を「数値文字参照」と呼ぶ
    * 主要な文字参照

    | 文字 | 文字実体参照 | 数値文字参照(10進数) |(16進数) | 
    | --- | ------- | ------- | ------- | 
    | &lt; | &amp;lt; | &amp;#60; | &amp;#x003C; |
    | &gt; | &amp;gt; | &amp;#62; | &amp;#x003E; |
    | &quot; | &amp;quot; | &amp;#34; | &amp;#x0022; |
    | &#39; | - | &amp;#39; | &amp;#x0027; |
    | &amp; | &amp;amp; | &amp;#38; | &amp;#x0026; |
    | &copy; | &amp;copy; | &amp;#169; | &amp;#x00a9; |
    | 半角スペース | &amp;nbsp; | &amp;#160; | &amp;#x00A0; |

    * [W3Cによる文字参照一覧](https://www.w3.org/TR/html5/syntax.html#named-character-references)
    * [ASCIIコード表](http://e-words.jp/p/r-ascii.html)を参照し、数値文字参照するのも手っ取り早い。

1. ブラウザによる差異
    * 同じ記述方法であってもブラウザによって解釈が異なり、最終的な結果が変化する場合がある
    * 同じブラウザであっても環境やバージョンにより非対応の機能がある(特にCSS,JSで顕著)。
        * [Can I Use](https://caniuse.com/)などで対応状況をチェックできる

## HelloWorld

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

## タイトルと段落

### タイトル
h1〜h6要素は文章中のタイトルを表す。フォントサイズを指定するものではない点に注意（見栄えはCSSなどで変更する）。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <h1>よくわかるHTML!</h1>
  <h2>HTML入門</h2>
  <h3>目次</h3>
    1章 ◯◯◯◯◯◯◯◯
    2章 ××××××××
  <h3>1章 ◯◯◯◯◯◯◯</h3>
    〜内容〜
  <h3>2章 ××××××××</h3>
    〜内容〜

  <h2>CSS入門</h2>
  <h3>目次</h3>
  <h3>目次</h3>
    1章 ◯◯◯◯◯◯◯◯
    2章 ××××××××
  <h3>1章 ◯◯◯◯◯◯◯◯</h3>
    〜内容〜
  <h3>2章 ××××××××</h3>
    〜内容〜

</body>
</html>
```

### 段落


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p>段落はp要素で記述します。</p>
</body>
</html>
```

### セクション
HTML5から「セクション」という考え方が登場しました。p要素はテキスト中の段落を表すのみですが、セクションは複数の要素をグルーピングする物です。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <section>
    <h1>ネコについて</h1>
    <h2>定義</h2>
    <p>ネコは食肉目ネコ科ネコ属に分類され...</p>
    <h2>特徴</h2>
    <p>体重は2.5 - 7.5kgの範囲に収まるものが多いものの...</p>
  </section>

  <section>
    <h1>犬について</h1>
    <h2>定義</h2>
    <p>ネコ目（食肉目）- イヌ科- イヌ属に分類される哺乳類の一種であり...</p>
    <h2>特徴</h2>
    <p>イヌの染色体は78本あり、これは38対の常染色体と1対の性染色体から...</p>
  </section>
</body>
</html>
```
* h1タグは以前は文章中に1度登場するのみでしたが、HTML5ではセクション毎に使用できます。
* セクションにはsection要素の他に以下のタグもあります。
    * article (記事内容)
    * aside (捕捉)
    * nav (ナビゲーション)
    * header (ヘッダー)
    * footer (フッター)

## テキストの意味付け

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <ul>
    <li>strong <strong>重要な箇所を強調する</strong></li>
    <li>small <small>注釈など目立たせない箇所</small></li>
    <li>sup 下付き文字 <var>x<sub>1</sub></var>, <var>y<sub>1</sub></var></li>
    <li>sup 上付き文字 <var>E</var>=<var>m</var><var>c</var><sup>2</sup></li>
    <li>code プログラムのソースコード <code>printf("HelloWorld");</code></li>
    <li>time 時間 <time>20:00</time></li>
    <li>abbr 略語 <abbr title="DragonQuest">DQ</abbr> </li>
  </ul>

</body>
</html>
```

## 画像

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <img src="icon.png">
</body>
</html>
```


## ハイパーリンク

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <!-- リンク -->
  <a href="http://www.google.com">Google</a>

  <!-- 画像にリンクを貼る -->
  <a href="http://www.google.com"><img src="icon.png"></a>
</body>
</html>
```

## リスト

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>
  <h1>Hello HTML</h1>
  <p>段落はp要素で記述します。</p>

  <h2>リストの種類</h2>
  <h3>順序に意味を持たない</h3>
  <ul>
    <li>りんご</li>
    <li>バナナ</li>
    <li>パイナップル</li>
  </ul>

  <h3>順序に意味を持つ</h3>
  <ol>
    <li>りんご</li>
    <li>バナナ</li>
    <li>パイナップル</li>
  </ol>

</body>
</html>
```

以下のように入れ子にすることもできます。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <ul>
    <li>りんご</li>
    <li>
      <ul>
        <li>ぶどう(種なし)</li>
        <li>ぶどう(種あり)</li>
        <li>マスカット</li>
      </ul>
    </li>
    <li>パイナップル</li>
  </ul>

</body>
</html>
```

## テーブル
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

  <table>
  <tr>
    <th>No</th>
    <th>名前</th>
    <th>HP</th>
    <th>AT</th>
  </tr>
  <tr>
    <td>1</td>
    <td>スライム</td>
    <td>10</td>
    <td>3</td>
  </tr>
  <tr>
    <td>2</td>
    <td>ドラキー</td>
    <td>18</td>
    <td>6</td>
  </tr>
  </table>

</body>
</html>
```

## フォーム
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello!</title>
</head>
<body>

<form action="foo.php" method="GET">
  <!-- テキストボックス -->
  <input type="text" name="hoge1">

  <!-- セレクトボックス -->
  <select name="hoge2">
    <option value="1">北海道</option>
    <option value="2">青森県</option>
    <option value="3">秋田県</option>
  </select>

  <!-- チェックボックス -->
  <input type="checkbox" name="fruits" value="apple">りんご
  <input type="checkbox" name="fruits" value="banana">バナナ
  <input type="checkbox" name="fruits" value="pineapple">パイナップル

  <!-- ラジオボタン -->  
  <input type="radio" name="sex" value="male">男性
  <input type="radio" name="sex" value="female">女性
  <input type="radio" name="sex" value="etc">その他

  <!-- ボタン -->
  <input type="submit" value="送信">
  <input type="reset" value="リセット">

  <button>送信</button>
</form>

</body>
</html>
```

