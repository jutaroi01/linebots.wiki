- herokuのログがみたい
```
heroku logs -t
```
- herokuとの連携が切れたっぽい（上のコマンドでログが見れない）
```
heroku git:remote --app APPNAME
```