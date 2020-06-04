## `changeRegion(regionId)`  
リージョンを変更します
### 引数
> `regionId`  
リージョンのIDを指定します  
リージョンIDは[ここ](https://github.com/kokarare1212/Radiko/wiki/%E3%83%AA%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3ID)からご確認ください
### 戻り値
なし  
### 例外
`RadikoException("Failed to authenticate auth1")`  
> Auth1に失敗したことを示します  
`RadikoException("Failed to authenticate auth2")`  
> Auth2に失敗したことを示します  
## `downloadProgram(station, start, end, path)`