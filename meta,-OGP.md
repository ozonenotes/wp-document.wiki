meta description, OGP, Twitter Cardsの出力は「WP Sitemanager」プラグイン、または[Open Graph for Facebook, Google+ and Twitter Card Tags](https://ja.wordpress.org/plugins/wonderm00ns-simple-facebook-open-graph-tags/) プラグインの機能を使用します。  
ただし、Yoast SEO プラグインを導入予定または導入済みのサイトの場合は、Yoastの機能を使用します。

トップページ用（デフォルト用）の内容をご用意ください。

WP Sitemanager使用時の例
![WP Sitemanager使用時の例](https://bitbucket.org/repo/bG76nj/images/4020002799-wp-sitemanager_ogp.png)

## description ##

### 個別記事ページや固定ページのdescription ###

個別記事のdescriptionは、本文の冒頭が抜粋されて自動出力されます。  

任意で設定したい場合は、各記事編集画面の「メタ情報」に入力してください。（ただし、この項目はクライアント用アカウントでは非表示にすることも多いです。）

![post-meta-manager.png](https://bitbucket.org/repo/bG76nj/images/4294807859-post-meta-manager.png)

もしくは、指定がない場合はdescriptionを出力しない設定にすることも可能です。  
（下手なdescriptionを出しておくくらいならば、空のままにしておいたほうがGoogleがよしなにスニペット生成してくれる、という最近の状況もありますので、特段指示がない場合は自動出力をOFFにしておくことが多くなっています。）

### カテゴリー、タグやカスタム分類のアーカイブページのdescription ###

管理画面の各カテゴリー（ターム）の編集ページに、メタキーワード／メタディスクリプションの入力欄があるので、必要に応じ設定してください。

![スクリーンショット 2018-03-15 13.35.25.png](https://bitbucket.org/repo/bG76nj/images/217701349-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-15%2013.35.25.png)

### カスタム投稿タイプのアーカイブページのdescription ###

カスタム投稿タイプやカスタム分類のアーカイブページの場合、管理画面からdescriptionの設定ができません。PHPコードで仕込みますので、設定したい文言をご指示ください。


## OGP画像 ##

個別記事のOGP画像は、アイキャッチ画像が適用されます。  
アイキャッチ画像がなかった時のためのデフォルト画像をご用意ください。　　

※[Facebookの開発者向けページ](https://developers.facebook.com/docs/sharing/best-practices#images)によると、画像は少なくとも600 x 315ピクセル（できるだけ1200 x 630ピクセル以上）が推奨されています。

## og:title ##

標準仕様では、og:titleにサイト名は入りません。
[Facebookの開発者向けページでも、og:title「サイト名などのブランド情報を含まない記事タイトル」と記載されています。](https://developers.facebook.com/docs/sharing/webmasters#markup)

が、サイト名を入れたいこともあると思いますので、その際は[カスタマイズ](https://gist.github.com/mypacecreator/0c4671f6494000b008cdb46cd92f7e11)を加えます。必要な場合は別途ご指示ください。