## `changeRegion(regionId)`  
リージョンを変更します
### 引数
`regionId`  
> リージョンのIDを指定します  
リージョンIDは[ここ](https://github.com/kokarare1212/Radiko/wiki/%E3%83%AA%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3ID)からご確認ください
### 戻り値
なし  
### 例外
`RadikoException("Failed to authenticate auth1")`  
> Auth1に失敗したことを示します  

`RadikoException("Failed to authenticate auth2")`  
> Auth2に失敗したことを示します  
## `downloadProgram(station, start, end, path)`  
指定した番組をダウンロードします
### 引数  
`station`  
> 放送局IDを指定します

`start`  
> 番組の開始時間(YYYYMMDDHHMMSS)を指定します

`end`  
> 番組の終了時間(YYYYMMDDHHMMSS)を指定します

`path`  
> ファイルを保存するパスを指定します  