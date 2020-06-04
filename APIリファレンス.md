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
### 戻り値  
なし  
### 例外  
`RadikoException("Invalied aragments")`  
> 引数が不適切なことを示します  

`RadikoException("Failed to get playlist")`
> プレイリストのファイルが取得できなかったことを示します

`RadikoException("Failed to get chunklist")`  
> Chunkリストが取得できなかったことを示します  
## `getAuthToken()`
### 引数
なし
### 戻り値
`authToken`  
> 認証トークンを返します  
### 例外
なし  
## `getLiveStationStreamUrls(station)`  
### 引数
`station`  
> 放送局IDを指定します
### 戻り値
`streamUrls`  
> ストリームURLを辞書で返します  
また3つの要素が返され、次のようになっています  
`["10秒前のストリーム", "5秒前のストリーム", "現在のストリーム"]`
### 例外  
`RadikoException("Failed to get playlist")`  
> プレイリストを取得できなかったことを示します

`RadikoException("Failed to get m3u8 url")`  
> M3U8のUrlを取得できなかったことを示します

`RadikoException("Failed to get m3u8")`  
> M3U8ファイルを取得できなかったことを示します