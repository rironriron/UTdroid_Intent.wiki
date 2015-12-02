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


## 暗黙のIntent


## 結果を求めるIntent


## Broadcast Intent


## Intentを受け取る宣言


## URLスキーム
* ブラウザ等で指定のURLリンクを踏んだ時に、自分のアプリを呼び出してもらえる機能
* AndroidManifest.xml 内で指定する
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