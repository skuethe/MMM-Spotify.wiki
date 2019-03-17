## Spotify.js

```js
const Spotify = require("./Spotify.js")
var spotify = new Spotify(spotifyConfig)
spotify.play({"context_uri":"spotify:playlist:37i9dQZF1DX9EM98aZosoy")
```

### `constructor(config)`
```js
config = {
 "CLIENT_ID" : "...",
 "CLIENT_SECRET" : "...",
 "AUTH_DOMAIN" : "http://localhost",
 "AUTH_PATH" : "/spotify_auth",
 "AUTH_PORT" : "8000",
 "SCOPE" : "user-read-private playlist-read-private streaming user-read-playback-state user-modify-playback-state",
 "TOKEN" : "./token.json",
}
```

### methods
- getCurrentPlayback(cb)
- getDevices(cb)
- play(param, cb)
- pause(cb)
- next(cb)
- previous(cb) 
- search(param, cb)
- transfer(device_id, cb)
- transferByName(device_name, cb)
- volume(param, cb)

Every `cb`[callback] is optional. This callback function will be executed after each API be called and response be returned. this function should have this structure.
```js
callbackFunction (code, error, result) {
  // code : will be reponse.statusCode. you can check fail or success with this value.
  // error : if System level error occurs, this value will contains the error
  // result : result of API response.
}
```
- Example
```js
var spotify = new Spotify(...)
...
spotify.pause((code, error, result)=>{
  if (code == 204) {
    console.log("Song is paused")
  }
})

```
If you don't need post-process after API call, you can omit callback.
```js
spotify.pause()
```

#### .play(param, cb)
`param` : See Body Parameters of https://developer.spotify.com/documentation/web-api/reference/player/start-a-users-playback/
- but `context_uri` or `uris` might be all you need.
```js
spotify.play({"context_uri":"..."})
```

#### .search(param, cb)
- `param` : See Query Parameters of https://developer.spotify.com/documentation/web-api/reference/search/search/
- but `q` and `type` might be all you need.

#### .volume(param, cb)
- `param` : See Query Parameters of https://developer.spotify.com/documentation/web-api/reference/player/set-volume-for-users-playback/
- `volume_percentage` will be main.

#### .transfer(param, cb)
- `param` : See Body Parameters of https://developer.spotify.com/documentation/web-api/reference/player/transfer-a-users-playback/
- But.. it's not easy because device_id could be changed and hard to remember, so use `.transferByName` instead

### .transferByName(device_name, cb)
just put target device name. that's all.

