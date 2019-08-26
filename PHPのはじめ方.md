## 起動方法
PHPには大きく2つの起動方法が用意されています。
Terminalから起動する方法と、Webサーバを介す方法です。

### Terminal
適当なPHPのファイルを用意します。ここでは`hello.php`と名前を付けました。

```php
<?php
echo "Hello PHP\n";
```

`php`コマンドに上記のファイルのパスを指定するだけで実行できます。

```
$ php hello.php
Hello PHP
```

### Webサーバ

