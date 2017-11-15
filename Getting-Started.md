phina.js を読み込むだけで phina.js の全機能を使えるようになります。下記は最小サンプルになります。
また、テンプレートをダウンロードして使ったり、[Runstant](http://runstant.com/phi/projects/phinajs_template) や [RunStant Lite](http://lite.runstant.com/?v=0.0.3#dVRNaxNBGP4r42rJVvYj0VI0pgWpWsVWC62gkMtkdpKdOplZZmZTY1gwjRfxoh6UHqQHT0UEwZvgr1lU+i98ZzaxiR+H3Xnn/Xie92t35A2o0kwKr+nVo3rU8AJPU2OY6HnNkWeY4RRMhvYzjg1FIcpSJnC0r8ExoZoolpkq/Mez9+X4eTk+Lscf7PvwRTk+KsevTt++/Hn0NULl5F05+VQefi4nJ+XkuJx8sfL44+n7k++vv5WHb6IoAtBuzjnAUgqYXcw1DTySK0WFAY6KzytAJxNqM0xNn7tMh5lN1F0Db4B5bq+tczfub+w92rmJrGG9LVBbtGYiaqUUJ04CuU8NRiTFCspfa3sP9m6FV9oeihfsAvcpGAeMHmRSGbATKQzkBsoDlph0LaEDRmjoLgHKNVWhJpjjDqdrQv4PEGcZp2FfdhgcB7QTgiIkOLNhCyRDqucwpkhuSusXRu4sWnF1/wfN3MAWUC+M5izF3wTaDB2BO4Ggui+6uHCkFQG81JisGcckEZHCBz1mIiL7MWxOuJ/FswWKB7BuUSPu5Iwnv7Vtbx3wHdj6ArSld0KxYG/Fv4fY6shkOFVORbDaYduFcTnPbQrRem5RrD8a2dgOJo97SuYiCYnkUjVRqrlfD1B9KUBXV5eWr7WhRaIt0kYVMPU6v7Kycs3eu9DWULOntIkuXc6enOm6uM/4sIlqWzlhCUabCouE1oLabaZwjwmJ7uLHOdqUJmUE7Sh5rxagbcrUUAZIY6FD2CbWtfyuoOpbOKtoHw/wVHlWWHwR+C8ilQttsDD2Etvsq373uOxgDrn6tqyZNqFdJqhf28ZM7BIqIMeqVJ1nVG1wrDVUsYEF8E3t1mofJphpom4uiF0lf7mKQwhK0pELvwMeju1seQZYIfhCKEdraMuefu025Ryqnm3FudpyhJNkI4VV2ZO+RZtBuMDoCYQ6jp5iycMIkjJU+Ys+w3mfR//2sYPahX6A6+rKX0nqFGfWtGuw2rWy/9+0nGsE/5IdqZnrRaMOSwSvyqOAlhXzTe9Ds/0/G2dJ4VcAlJvwBV/PMn/aTximMq5XMAkbWo2gqMDtA2ERTN3V59ReURS/AA==) で今すぐに使いはじめることもできます。

**index.html**

```html
<!doctype html>

<html>
  <head>
    <meta charset='utf-8' />
    <meta name="viewport" content="width=device-width, user-scalable=no" />
    <meta name="apple-mobile-web-app-capable" content="yes" />

    <title>Getting started | phina.js</title>
    <!-- phina.js を読み込む -->
    <script src='http://cdn.rawgit.com/phi-jp/phina.js/v0.2.1/build/phina.js'></script>

    <!-- メイン処理 -->
    <script src='main.js'></script>
  </head>
  <body>

  </body>
</html>
```

**main.js**

```js
// phina.js をグローバル領域に展開
phina.globalize();

// MainScene クラスを定義
phina.define('MainScene', {
  superClass: 'CanvasScene',
  init: function() {
    this.superInit();
    // 背景色を指定
    this.backgroundColor = '#444';
    // ラベルを生成
    this.label = Label('Hello, phina.js!').addChildTo(this);
    this.label.x = this.gridX.center(); // x 座標
    this.label.y = this.gridY.center(); // y 座標
    this.label.fill = 'white'; // 塗りつぶし色
  },
});

// メイン処理
phina.main(function() {
  // アプリケーション生成
  var app = GameApp({
    startLabel: 'main', // メインシーンから開始する
  });
  // アプリケーション実行
  app.run();
});
```

実行結果は次の様になります。

![2e7e83e9-9377-42aa-a8f6-583e9ac7a19e](https://user-images.githubusercontent.com/20489316/32839331-6f9c0f7a-ca57-11e7-9cf1-9b42c1c2442a.png)
