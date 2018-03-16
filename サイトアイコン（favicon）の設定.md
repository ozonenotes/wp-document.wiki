現行のWordPressでは、管理画面でサイトアイコンを設定できるようになっています。  
512px × 512pxの正方形のpngファイルで用意してください。

![edit-favicon.png](https://bitbucket.org/repo/bG76nj/images/3551722306-edit-favicon.png)

WordPress側からこのような形で出力されます。

```html
<link rel="icon" href="#-32x32.png" sizes="32x32" />
<link rel="icon" href="#-192x192.png" sizes="192x192" />
<link rel="apple-touch-icon-precomposed" href="#-180x180.png" />
<meta name="msapplication-TileImage" content="#-270x270.png" />
```

ただし、Internet Explorer10以下への保証が必要な場合は別途.ico形式のFaviconも用意してください。