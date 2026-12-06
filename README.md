# SoundSwipe

SoundSwipe is an iOS app for discovering music. It suggests songs based on your Spotify listening. Swipe right on the ones you like, then save them to a Spotify playlist.

## Using the app

### 1. Log in
Tap **Login with Spotify** and approve access. Spotify opens in your browser, then sends you back to the app.

### 2. Swipe
On the **Swipe** tab, each card shows one song.

| To do this | Do this |
|---|---|
| Like a song | Swipe right or tap the heart |
| Pass on a song | Swipe left or tap the X |
| Play or pause a preview (up to 30 seconds) | Tap the play button |
| Skip back or forward 10 seconds | Tap the buttons beside play |
| Hear the full song | Tap **Open in Spotify** |
| Get a new batch of songs | Tap the refresh icon at the top |

Some songs have no preview. For those, the play button opens the song in Spotify instead.

### 3. Filter by genre or year
Tap the sliders icon at the top of the **Swipe** tab, choose genres and a year range, then tap **Apply Filters**. The icon is green while a filter is on. To clear it, open the filters, tap **Reset**, then **Apply Filters**.

### 4. Save your liked songs
The **Liked** tab lists the songs you've liked, and you can search by song, artist or album. From the export menu at the top, choose:

- **Export to Spotify Playlist** to create a new playlist in your Spotify account
- **Copy to Clipboard** to copy the list as text

### 5. Check your stats
The **Profile** tab shows your swipe stats and your top Spotify tracks and artists. You can also log out here. **Clear Swipe History** removes your liked songs too.

## Running it from Xcode

You need a Mac with Xcode 16.2 or later, an iPhone, iPad or simulator on iOS 18.2 or later, and a Spotify account.

1. Clone the repo and open the project:
   ```sh
   git clone https://github.com/valsss314/SoundSwipe.git
   cd SoundSwipe
   open SoundSwipe/SoundSwipe.xcodeproj
   ```
   Xcode downloads the Spotify iOS SDK automatically.
2. Create an app in the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and add this redirect URI exactly:
   ```
   soundswipe://callback
   ```
3. While the Spotify app is in development mode, add each person who will log in under **User Management**.
4. In `SoundSwipe/SoundSwipe/Services`, set your credentials:
   - `SpotifyAuthManager.swift`: `clientId`
   - `SpotifyService.swift`: `clientId` and `clientSecret`

   Use the same client ID in both files. **Don't commit your client secret.**
5. Choose a simulator or device and press **Cmd+R**. For a physical device, first select your team under **Signing & Capabilities**. You may also need to change the bundle identifier.

## Troubleshooting

| Problem | Try this |
|---|---|
| Spotify shows a redirect URI error | Check that the dashboard has `soundswipe://callback` exactly |
| Login doesn't finish, or stats don't load | Check that your account is listed under **User Management** |
| "Failed to connect to Spotify" | Check your connection and the credentials in `SpotifyService.swift`, then tap **Retry** |
| No songs appear | Widen or reset your filters, then tap refresh |
