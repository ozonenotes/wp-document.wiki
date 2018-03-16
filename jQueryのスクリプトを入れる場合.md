# WordPressでjQueryコードを動かすための処理 #

WordPress領域では、jQueryはWordPressに同梱のものを使用します。（WordPress4.9.4現在では、v1.12.4です）  
WordPress同梱のjQueryは、他のライブラリと干渉しないようにする処理が加えてあるため、自前で作成した.jsファイルの場合で以下のようなコーディングになっている場合は必ず修正してください。

## 修正前（例） ##

`$(document).ready(function() {`  
`$().ready(function(){`  
`$(function(){`  
`(function(){`  

↓

## 修正前（後） ##


```javascript
jQuery(function($){

 //code

});
```

冒頭は　`jQuery(document).ready( function($) {` でも動きますが、jQuery3.0では非推奨になるようなので上記記述に統一しておくのが無難です。

漏れがある場合はこちらで修正しますが、この修正をしても静的領域には影響しませんし、WordPress外でも普通に動きますので、通常使用しているスクリプトをこの形に統一していただくことをおすすめします。

ただし、 `;(function($){ ..... })(jQuery);` という記述になっているものや　～.min.jsファイルなど、カプセル化やminify済みファイルの場合はそのままで良い場合が多いです。