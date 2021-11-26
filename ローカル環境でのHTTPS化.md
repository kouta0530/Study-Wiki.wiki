## 概要
fidoとかtwitter API,Slack bot等ローカルアドレスでは機能しないものをどうにかしていきたいと  
思い調べてみる  

## ngrok
```
ngrok http 8000
```
ローカルで起動しているデーモンを外部に公開できる  

### 難点  
* 一度切ると、アドレスが変わってしまう  
* 簡易的に使う分には便利

## 自己証明を作成し、nginxやapacheで設定する
コマンドの生成や別のアプリを使うたびに設定ファイルを変えるのはめんどくさいが確実  
コンテナで用意すれば、解決はしそうだが、buildや連携がよくわからん...

### 証明書の作成手順
1. opensslで鍵を生成(openssl genrsa)
```
openssl genrsa -out 鍵名.key 2048
```
* -out：生成先のファイル名  
* 2048 秘密鍵長

2. 証明書署名要求(openssl req)
```
openssl req -new -key 鍵名 > 証明書ファイル.csr
or
openssl req -new -out 証明書ファイル名.csr -key 鍵名
```

3. サーバー用の証明書の作成(openssl x509)
```
openssl x509 -req -days 3650 -signkey 鍵名 -in 署名 -out サーバー証明書.crt
```
自己証明書なら -signkeyは1で作成した鍵を使う(本来なら認証局の秘密鍵が-signkeyに入る)

* -days 証明書の有効期限  
* -signkey　署名に使う鍵  
* -in 2で作成した署名  


## https-portalを使う
Let`s encryptでhttps化を行うコンテナ

## 参考文献
* [ngrok](https://ngrok.com/)
* [https-portal](https://github.com/SteveLTN/https-portal)
* [Let's Encrypt でhttps化してくれるコンテナ (https-portal)](https://qiita.com/tukiyo3/items/590f3284d992fe5d03fa)
* [自己証明書でvue-cliのhttps環境でpwdやる！](http://kumakake.com/osx/4194)
* [Vue.jsの開発をlocalhostでHTTPS環境で行う方法](https://qiita.com/idani/items/ceb0662cc30a43ec6cac)
* [localhost を https 化する ~独自CA証明書を作って](https://zenn.dev/jeffi7/articles/10f7b12d6044ad)
* [OpenSSL で SSL 自己証明書を発行する手順](https://weblabo.oscasierra.net/openssl-gencert-1/)