Offline Beat
Offline Beat is a local music player for downloaded songs. Open index.html, import audio files, then build a library, liked list, queue, and playlists.
For the best install/offline behavior on Windows, run start-player.cmd and use the browser tab it opens.
What this version supports
Import MP3, M4A, AAC, WAV, FLAC, OGG, Opus, and WebM audio files.
Save imported songs in the browser with IndexedDB.
Create playlists and add songs to them.
Like songs, shuffle, repeat, seek, control volume, and queue songs.
Use Media Session controls on supported browsers, including lock-screen and headset controls.
Cache the app shell when served from localhost or HTTPS.
Background playback note
Browsers can often keep audio playing when the screen turns off, especially on Android after the app is installed as a PWA. It is still controlled by the browser and phone battery rules.
For guaranteed Spotify-style background playback on Android or iPhone, the next step should be a native app:
Android: Kotlin, Media3 ExoPlayer, MediaSession, and a foreground playback service.
iPhone: Swift, AVAudioSession playback mode, MPNowPlayingInfoCenter, and remote command handlers.
