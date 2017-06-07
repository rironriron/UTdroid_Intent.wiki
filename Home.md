# Intent
* このサンプルコードでは、Androidに備わる強力なアプリ間連携機能であるIntentを紹介する
* カメラでの写真撮影、アルバムからの写真選択、といった機能は、自前で実装しなくても他のアプリにIntentを飛ばすことで利用できる
* アプリ開発者が「車輪の再発明」を繰り返さずに済む、素晴らしい仕組み


#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_intent/MainActivity.java
    * ロジック（メイン画面）
* java/jp.ac.u_tokyo.t.utdroid_intent/SubActivity.java
    * ロジック（サブ画面）
* java/jp.ac.u_tokyo.t.utdroid_intent/FileListActivity.java
    * ロジック（ファイル選択画面）
* java/jp.ac.u_tokyo.t.utdroid_intent/MyData.java
    * ロジック（画面遷移で受け渡すデータを格納するクラス）
* res/layout/activity_main.xml
    * 画面レイアウト（メイン画面）
* res/layout/activity_sub.xml
    * 画面レイアウト（サブ画面）
* res/layout/activity_filelist.xml
    * 画面レイアウト（ファイル選択画面）
* res/layout/cell_filelist.xml
    * 画面レイアウト（ファイルリストの一項目）
* res/anim/close_fade_out.xml
* res/anim/close_slide_left_half.xml
* res/anim/open_fade_in.xml
* res/anim/open_slide_left.xml
    * 画面遷移のアニメーション


## 明示的なIntent
* 宛先のアプリ（パッケージ名）やActivity（クラス名）を明示的に指定して開く機能
* アプリ内での画面遷移によく使われる
* パッケージ名とクラス名が分かれば、他のアプリでも呼び出せる
    * 指定したアプリが存在するという保証はないので、他のアプリと連携する際は「暗黙のIntent」を使うのが定石
```
    /* SubActivityを開く */
    Intent intent = new Intent(MainActivity.this, SubActivity.class);
    startActivity(intent);
```
```
    /* 他のアプリのパッケージ名とActivity名を名指しして、その画面を開く（明示的なIntent）
       指定のアプリやActivityが存在しないと強制終了するので危険。 */
    Intent intent = new Intent();
    intent.setClassName("com.android.browser", "com.android.browser.BrowserActivity");
    startActivity(intent);
```


## 暗黙のIntent
* 所望の動作とパラメータを指定すると、OSが適当なアプリに取り次いでくれる機能
    * 例）Webページを見たい
    * 例）メールを送りたい
    * 例）地図を見たい
    * 例）電話を掛けたい
* 宛先のアプリを明示的に指定する必要がないので柔軟に使える
```
    /* 指定のWebページ（https://bitly.com/UTdroid）をブラウザで開く */
    Intent intent = new Intent();
    intent.setAction(Intent.ACTION_VIEW);
    intent.setData(Uri.parse("https://bitly.com/UTdroid"));
    startActivity(intent);
```
```
    /* 宛先と件名、本文を指定してメーラーを開く */
    Intent intent = new Intent();
    intent.setAction(Intent.ACTION_SENDTO);
    intent.setData(Uri.parse("mailto:example@example.com"));
    intent.putExtra(Intent.EXTRA_SUBJECT, "件名をここに書く。");
    intent.putExtra(Intent.EXTRA_TEXT, "本文をここに書く。");
    startActivity(intent);
```
```
    /* 電話の発信画面を開き、指定の番号（117）を入力する */
    Intent intent = new Intent();
    intent.setAction(Intent.ACTION_VIEW);
    intent.setData(Uri.parse("tel:117"));
    startActivity(intent);
```
```
    /* Google PLAYで指定したパッケージ名（jp.tokyometro）のアプリを表示する */
    Intent intent = new Intent();
    intent.setAction(Intent.ACTION_VIEW);
    intent.setData(Uri.parse("market://details?id=jp.tokyometro"));
    startActivity(intent);
```


## 結果を求めるIntent
* Intentには処理の結果を呼び出し元に返す機能がある
    * 例）カメラでの写真撮影
    * 例）アルバムからの写真選択
```
    /* ギャラリーを開いてonActivityResultで結果を受け取る */
    Intent intent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
    startActivityForResult(intent, REQUEST_GALLERY);
```
```
    /**
     * startActivityForResultの結果が返って来た時に呼ばれるメソッド
     */
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (requestCode) {
            case REQUEST_GALLERY:
                if (resultCode == RESULT_OK) {
                    /* 選択した画像の絶対パスを調べる */
                    Uri selectedImage = data.getData();
                    String[] filePathColumn = {MediaStore.Images.Media.DATA};
                    Cursor cursor = getContentResolver().query(selectedImage, filePathColumn, null, null, null);
                    cursor.moveToFirst();
                    int columnIndex = cursor.getColumnIndex(filePathColumn[0]);
                    String picturePath = cursor.getString(columnIndex);
                    cursor.close();

                    /* 画面に表示する */
                    textViewGallery.setText(picturePath);
                } else if (resultCode == RESULT_CANCELED) {
                    /* キャンセルされた旨を画面に表示する */
                    textViewGallery.setText("キャンセルされました。");
                }
                break;
        }
    }
```


## Broadcast Intent
* 端末に関する重要な情報をOSが全アプリに配信してくれる機能
    * 例）OSの起動完了
    * 例）画面のON/OFF
    * 例）バッテリーの残量変化
    * 例）電話の着信
* AndroidManifest.xmlで指定する場合と、Activity内で指定する場合がある


## Intentを受け取る宣言
* 自分のアプリで処理できるアクションやファイル形式を、AndroidManifest.xmlで指定する
    * 例）ランチャー（ホーム画面）からのアプリ起動
```
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
```
*
    * 例）任意をファイル形式に反応
```
    <!-- 任意のファイル形式を開く時に反応 -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="*/*" />
    </intent-filter>
```


## URLスキーム
* ブラウザ等で指定のURLリンクを踏んだ時に、自分のアプリを呼び出してもらえる機能
* AndroidManifest.xmlで指定する
* 自社ドメインに反応するアプリは多い
    * 例）http://twitter.com　→　Twitterアプリ
    * 例）http://facebook.com　→　Facebookアプリ
* 広く使われているパターンが存在するので注意
    * tel:
    * mailto:
    * geo:
```
    <!-- "utdroid://seminar"で始まるURLに反応 -->
    <intent-filter>
        <category android:name="android.intent.category.BROWSABLE" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:scheme="utdroid" android:host="seminar" />
    </intent-filter>
```


## 画面遷移アニメーション
* 画面遷移の直後にアニメーションを指定する（なぜか直前ではない）
* 戻って来る時のアニメーションも指定可能
* 以下の要素を組み合わせて res/anim/*.xml に記述しておく
    * 透明度
    * 拡大縮小
    * 移動
    * 伸縮
    * 回転
```
    /* SubActivityを開く */
    Intent intent = new Intent(MainActivity.this, SubActivity.class);
    startActivity(intent);
    /* アニメーションを付与 */
    overridePendingTransition(R.anim.open_slide_left, R.anim.close_slide_left_half);
```

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)