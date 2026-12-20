# Beatbox Music – Android app (Spotify-style)

- Songs are packed INSIDE the app. Only the owner adds songs; everyone else just plays.
- Works without internet. Plays in the background. Likes (♥) are saved per phone.
- The Share button sends the whole app (with all songs) via Quick Share / Xender.

## Three ways to get songs into the app (owner only)

Audio types: mp3, m4a, aac, wav, ogg, opus, flac.
File name `Artist - Title.mp3` shows the artist. `Title.mp3` shows no artist.
A number in front (`01 - Title.mp3`) is ignored.

### Way 1 – files in the `music` folder (few, small songs)
Upload songs into a repository folder named `music`.
A sub-folder, e.g. `music/Malayalam/`, becomes a playlist called "Malayalam".
GitHub limits: 25 MB per file, 100 files per upload.

### Way 2 – a zip file in the `music` folder (picker problems, many files)
Put your songs in one zip file (any file manager: select songs → Compress / Zip, or use the
ZArchiver app). Upload the zip into the `music` folder. It is opened automatically.
Inside the zip, a folder name = a playlist name. Limit: the zip must be under 25 MB.

### Way 3 – the "music" release (big libraries, no 25 MB limit)
1. Zip all your songs into a file named exactly `music.zip`
   (folders inside the zip become playlists).
2. In the repository open **Releases → Draft a new release**.
3. **Choose a tag** → type `music` → **Create new tag: music**.
4. Title: `music`. Attach `music.zip` (tap "Attach binaries by selecting them").
   Wait for the upload to finish.
5. Tap **Publish release**.
   (Keep the repository **Public**. Do not delete this release.)

### Way 4 – `links.txt` (when GitHub will not accept file uploads at all)
No file is uploaded to GitHub - you only paste text.
1. Upload your songs (or one zip of them) to **Google Drive** with the Drive app.
2. For each file: ⋮ → **Share** → General access → **Anyone with the link** → **Copy link**.
   (Dropbox share links work too.)
3. In GitHub open the `music` folder → **Add file → Create new file**.
4. File name: `links.txt`. In the big box paste one link per line, e.g.

       Voice One | https://drive.google.com/file/d/AAAA/view?usp=sharing
       Malayalam/Voice Two | https://drive.google.com/file/d/BBBB/view?usp=sharing
       https://drive.google.com/file/d/CCCC/view?usp=sharing     (a zip of many songs)

   `Name | link` sets the song name. `Playlist/Name | link` also puts it in a playlist.
   Lines starting with `#` are ignored. A link to a zip adds everything inside it.
5. **Commit changes**, then run **Actions → Build Beatbox APK → Run workflow**.
   Keep the Drive files shared while you build. Anyone who sees your repository can see the links.
   Drive files over about 25 MB may not download; use a zip split into smaller parts.

If upload gives "Something went really wrong, and we can't process that file":
open github.com in the **Chrome app** (not inside another app), tap ⋮ → **Desktop site**,
and pick the file from **Downloads**. If it still fails, use Way 4.

Ways 1, 2, 3 and 4 can be mixed. Everything is combined.

## Build on the phone with GitHub (no computer)

First time: GitHub account → new Public repository → upload `BeatboxAndroid.zip`
→ create `.github/workflows/build.yml`. After that, for every update:

1. Upload the new `BeatboxAndroid.zip` (same name replaces the old one) or add/change songs.
2. **Actions → Build Beatbox APK → Run workflow** (a new upload also starts it by itself).
3. Wait for the green tick (5–15 minutes).
4. **Releases → Beatbox APK** → download `Beatbox-Music.apk` → install over the old app.

## Build with Android Studio (computer)

1. Open the `BeatboxAndroid` folder in Android Studio and wait for Gradle sync.
2. Put songs in `app/src/main/assets/music/` (or a `music` folder two levels above this project).
3. **Build → Build Bundle(s) / APK(s) → Build APK(s)** → `app/build/outputs/apk/debug/app-debug.apk`.

## If the music stops in the background

Settings → Apps → Beatbox → Battery → **Unrestricted**.

## Changing things

- Screens and colours: `app/src/main/assets/index.html`
- Logo: `app/src/main/res/drawable/ic_launcher_*.xml`
- App name: `android:label` in `app/src/main/AndroidManifest.xml`
- Song packing: `tools/make_songs.py`
