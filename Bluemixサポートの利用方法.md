##前提
Bluemixにサインアップしユーザーが作成されていること  
※下記URLを開き画面右上の「登録」押下。以降は指示に従い入力  
https://console.ng.bluemix.net/

##構成
本手順において編集するBluemix環境情報を保持する設定ファイルは下記の通りである
~~~
javaee7-web-min
+-tools
  +-cf
    +-bluemix.properties ...Bluemix基本情報の設定ファイル
  +-db2
    +-sqldb-bluemix.properties ...Bluemix上DB資格情報の設定ファイル
~~~

##使い方
1.Bluemix基本情報を設定ファイルに記述  
(1) 下記URLを開き画面右上の「ログイン」押下。以降は指示に従い入力  
https://console.ng.bluemix.net/  

(2) 基本情報を転記  
1) 転記元
[](1.1_bluemix-login-marked.jpg)
<img src="https://github.com/hfujikawa77/sit-ad-archetype-javaee7-web/wiki/img/SIT-AD-Bluemixサポートの利用方法/1.1_bluemix-login-masked.jpg" width="500px"/>

[](1.2_bluemix-dashboard-marked.jpg)
<img src="https://github.com/hfujikawa77/sit-ad-archetype-javaee7-web/wiki/img/SIT-AD-Bluemixサポートの利用方法/1.2_bluemix-dashboard-masked.jpg" width="500px"/>　　

※地域「米国南部」は https://api.ng.bluemix.net  

2) 転記先 (bluemix.properties)

```properties
cf.target=(1)
cf.org=(2)
cf.space=(3)
cf.username=(4)
cf.password=(5)
```

2.仮プッシュ  
Bluemix上のDBサービスを開始するためコンパイルを行わずアプリをプッシュする  
(1) プッシュ後に割り振られるURL衝突回避のため、bluemix.properties のcf.appnameを変更  
例）
```properties
#cf.appname=javaee7-web-min ← 修正前
cf.appname=javaee7-web-min-hf
```
(2)CLIから下記コマンドを実行  
```cmd
mvn package -P bluemix,skip-compile
```

3.Bluemix上DBの資格情報を設定ファイルに記述  
(1) Bluemix Web画面から2でプッシュしたアプリを開く  
[](3.1_bluemix-open-app.jpg)
<img src="https://github.com/hfujikawa77/sit-ad-archetype-javaee7-web/wiki/img/SIT-AD-Bluemixサポートの利用方法/3.1_bluemix-open-app.jpg" width="500px"/>　

(2) バインドされているSQLDBの資格情報を開く  
[](3.2_bluemix-open-sqldb.jpg)
<img src="https://github.com/hfujikawa77/sit-ad-archetype-javaee7-web/wiki/img/SIT-AD-Bluemixサポートの利用方法/3.2_bluemix-open-sqldb.jpg" width="500px"/>　

(3) 資格情報を転記  
1) 転記元  
[](3.3_bluemix-sqldb-masked.jpg)
<img src="https://github.com/hfujikawa77/sit-ad-archetype-javaee7-web/wiki/img/SIT-AD-Bluemixサポートの利用方法/3.3_bluemix-sqldb-masked.jpg" width="500px"/>　

2) 転記先 (sqldb-bluemix.properties)  

```properties
db2.db.name=(6)
db2.db.host=(7)
db2.db.port=(8)
db2.db.username=(9)
db2.db.password=(10)	
```

4.DB移行
CLIから下記コマンドを実行
```cmd
mvn -P db-migrate,db2,sqldb-bluemix
```

5.プッシュ  
CLIから下記コマンドを実行
```cmd
mvn package -P bluemix
```

6.稼動確認  
Webブラウザから下記URLを開く  
http://${2.(1)で変更したcf.appname}.mybluemix.net/  
例) http://javaee7-web-min-hf.mybluemix.net/  
