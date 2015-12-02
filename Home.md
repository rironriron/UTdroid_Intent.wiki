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


## URLスキーム


## Broadcast Intent


## 画面遷移アニメーション
