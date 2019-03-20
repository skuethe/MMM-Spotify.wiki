MK2 assisant transcriptionHook sample for search: 
```
SPOTIFY_SEARCH: {
        pattern: "(.*) on Spotify",  // Will play any song, artist, track or playlist on spotify
        command: "SPOTIFY_SEARCH"
        },
```
Mk2 assisant Command Sample for search: 
```
SPOTIFY_SEARCH: {
         notificationExec: {
           notification: "SPOTIFY_SEARCH",
        
        payload: (params) => {
                console.log("SPOTIFY_SEARCH @",params)
                return {
                        type: "artist,track,album,playlist",
                        query: params[1],   // params[1] is the value of (.*) in the pattern. 
                        random:false,
                        }
                     }
                }
        },
```