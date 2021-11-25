## なんかimportに失敗するんだけど...
どうやらv9になってから、必要なメソッドやオブジェクトのみを使うようにするために仕様が変わったらしい  
v10あたりで旧型は廃止する模様

## 差分例

v8以前
```
var provider = new firebase.auth.TwitterAuthProvider();
```

v9以降
```
import { TwitterAuthProvider } from "firebase/auth";

const provider = new TwitterAuthProvider();
```

firebase.authのTwitterAuthProviderのみをインストールする

## APIリファレンス
fromに入れるのは下記の表から必要な機能を選択する感じ

|パッケージ|説明|
|--|--|
|firebase / analytics|	FirebaseAnalytics|  
|firebase / app|	Firebaseアプリ|  
|firebase / app-check|	Firebaseアプリのチェック|  
|firebase / auth|	Firebase認証|  
|firebase / database|	Firebaseリアルタイムデータベース|  
|firebase / firestore|	クラウドファイヤーストア|
|firebase / Functions|	Firebaseのクラウド機能|
|firebase / Installations|	Firebaseのインストール|
|firebase / messagesaging|	Firebase Cloud Messaging|
|firebase / performance|	Firebaseパフォーマンスモニタリング|
|firebase / remote-config|	Firebase RemoteConfig|
|firebase / storage|	Firebase用のクラウドストレージ|

## 結局
ベースのメソッドがなくなったり名前が変わったわけではなさそう(そんなに調べてないけど)ので、  
今後の開発で、気を付けていけば何とかなりそう

## 参考文献
* [Firebase を JavaScript プロジェクトに追加する](https://firebase.google.com/docs/web/setup?hl=ja)
* [JavaScript による Twitter を使用した認証](https://firebase.google.com/docs/auth/web/twitter-login?hl=ja)
* [APIリファレンス|Firebase](https://firebase.google.com/docs/reference/js?hl=ja)
* [これからFirebaseでプロジェクトを始めようとする全ての人が知っておくべきこと v8→v9リリース](https://qiita.com/hirochan/items/68fc374715c30c5a02fa)
* [「import firebase from 'firebase/app'」が出来ない問題の解決](https://zenn.dev/oversleep/articles/7016625b74936f)