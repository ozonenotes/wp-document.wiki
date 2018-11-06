# 予約されているCSS class名（抜粋） #

以下のclass名はWordPress側が出力する要素に付与されます。そのため自分で作成した要素に同じclass名を当てると、意図しないところにスタイルが当たってしまいます。ご注意ください。    
出力される条件を把握したうえで使用すると、少ない工数で、表示条件ごとにスタイルを変えることが可能となります。（下記「固定ページごとにスタイルを変えたい」も参照のこと）

* body要素 
→参考：[ページ種類別 付与されるcss一覧](https://wpdocs.osdn.jp/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%82%BF%E3%82%B0/body_class#.E3.83.9A.E3.83.BC.E3.82.B8.E7.A8.AE.E9.A1.9E.E5.88.A5.E5.88.9D.E6.9C.9F.E5.80.A4.E4.B8.80.E8.A6.A7)
    * home page blog archive category single など 
* 投稿を囲む要素 →参考：[投稿種類別 付与されるcss一覧](https://wpdocs.osdn.jp/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%82%BF%E3%82%B0/post_class#.E3.83.87.E3.83.95.E3.82.A9.E3.83.AB.E3.83.88.E3.81.AE.E5.87.BA.E5.8A.9B)
    * post hentry has-post-thumbnail sticky など    
* 画像
    * 投稿内にアップロード aligncenter alignleft　alignright など
    * アイキャッチ画像　attachment post-thumbnail など

## カレント表示用のスタイルを付けたい ##

現在地のページを示すために.current などのclassを付ける場合があると思いますが、WordPressの機能を使って動的に出力する場合、現在地の項目に付与されるclassが決まっています。

### カテゴリーリストの場合

```
<ul>
	<li class="cat-item cat-item-1">カテゴリー名</li>
	<li class="cat-item cat-item-2 current-cat">現在表示しているカテゴリー名</li>
	<li class="cat-item cat-item-2">カテゴリー名</li>
</ul>
```
* 現在地には `current-cat` というclassが付きます。

参考：[テンプレートタグ/wp list categories](https://wpdocs.osdn.jp/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%82%BF%E3%82%B0/wp_list_categories)

### グローバルナビゲーションの場合

```
<nav class="header-nav">
  <ul class="menu" id="menu-global">
    <li class="menu-item menu-item-type-post_type menu-item-object-page menu-item-11" id="menu-item-11">
      <a href="#">
        HOME
      </a>
    </li>
    <li class="(略) current-menu-ancestor current-menu-parent current_page_item menu-item menu-item-has-children" id="menu-item-12">
      <a href="#">会社概要</a>
      <ul class="sub-menu">
        <li class="(略) current-menu-item current_page_item menu-item menu-item-21 page_item" id="menu-item-21">
          <a href="#">今見てるページ</a>
        </li>
        <li class="(略) menu-item" id="menu-item-22">
          <a href="#">沿革</a>
        </li>
      </ul>
    </li>
  </ul>
</nav>
```
* リスト外側の div / nav 要素のid, class名は自由に設定してください。
* ul要素ののid, class名も自由に設定可能ですが、初期値は `class="menu"` です。
* 現在地のli要素には `current-menu-item` というclassが付きます。
* 現在地の親ページのli要素には `current-menu-parent` というclassが付きます。
* 現在地の先祖ページのli要素には `current-menu-ancestor` というclassが付きます。
* 他、li要素にはWordPress上での状態やオブジェクトタイプ, ID番号などを示すclassが自動付与されます。
* li要素へは、任意のclassを足すことができます。
* **a要素にclassを足すフックはありませんので、li要素へのclass付与で制御してください。**
* 第2階層のul要素には `sub-menu` というclassが付きます。

参考：[テンプレートタグ/wp nav menu](https://wpdocs.osdn.jp/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%82%BF%E3%82%B0/wp_nav_menu)

## 固定ページごとにスタイルを変えたい ##

**※固定ページもWordPressで制作する場合。** （静的HTMLのまま設置する場合は除外）　　

ページごとにCSSファイルを分割すると条件分岐が複雑になりますので、できるだけ避けてください。  
（投稿用／固定ページ用 で post.css / page.css に分ける程度ならOKです）　　

固定ページごとに異なるスタイルを当てたい場合、任意のdivを追加してidで囲む方法ですと、テンプレート分岐が冗長になってしまいます。  
WordPressには body_classという、body要素に条件に合わせたclassを付与するための関数が用意されています。  
柔軟なカスタマイズが可能なため、body要素にページスラッグと同じclass名を付け、その下にスタイルを振っていくようにしてください。  

### × Bad ###

```
<body>
<div id="company">
 <!-- ここにコンテンツ -->
</div>
</body>

```

↓

### ○ Good ###


```
<body class="company">
 <!-- ここにコンテンツ -->
</body>
```

class名は、ページスラッグと共通にしてください。（ class="page-company" のように接頭辞を付けてもOK）


## 記事の抜粋文 ##

記事の抜粋文を出力する the_excerpt() 関数は、`<p></p>`を伴って出力します。
そのためclassを振る場合は以下のようにしてください。

### × Bad ###

```
<p class="excerpt">テキスト</p>
```

↓

### ○ Good ###


```
<div class="excerpt">
　　<p>テキスト</p>
</div>
```