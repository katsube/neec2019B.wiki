## 一定時間毎に処理をしたい
1秒置きに"Hello"と表示され、5秒経過するとタイマーが解除されます。

```javascript
let counter = 1;

// タイマーセット
let timer = setInterval( () => {
  counter++;

  // ここに繰り返したい処理を書く
  console.log("Hello");

  // タイマー解除
  if( counter > 5 ){
    clearInterval(timer);
  }
}, 1000);  // 間隔はミリ秒で指定
```