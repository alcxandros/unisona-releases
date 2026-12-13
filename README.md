# Unisona

A lightweight music player for gamers. It plays your own music and music from
SoundCloud and YouTube Music in one window, and gets out of the way when you're in a game:
from the tray it uses about 19 MB of memory and almost no CPU.

## Download

**[Get the latest version](https://github.com/alcxandros/unisona-releases/releases/latest)**

- **Windows 10 or 11:** download the file ending in `x64-setup.exe` and run it.
- **Mac:** download the file ending in `.dmg`, open it, and drag Unisona to Applications.

Once it's installed, Unisona updates itself. When a new version is out, you'll see
"Update available" in the ⋯ menu.

## The first time you open it

Unisona isn't signed with a paid certificate, so your computer warns you the first time.

**Windows:** if you see "Windows protected your PC", click **More info**, then **Run anyway**.

**Mac:** right-click Unisona in Applications and choose **Open**, then **Open** again.
If it says the app "is damaged and can't be opened", open Terminal and run:

```
xattr -dr com.apple.quarantine /Applications/Unisona.app
```

Then open it normally.

> The Mac version hasn't been tested on a real Mac yet. If something's off, tell the person who sent you the link.

## Bringing your playlists in

Paste a playlist link from Spotify, Apple Music or Amazon Music (the import button next to
Playlists). Unisona finds each song in your own files, on YouTube Music or on SoundCloud.
Songs it can't find stay in the playlist as links to the original service. Amazon Music
doesn't share its song lists, so for Amazon, paste the songs themselves (one per line).

The first time a YouTube Music song plays, Unisona downloads its two helpers, yt-dlp and
Deno (about 70 MB), from their official pages. It never does this in Game Mode.

## Spotify

Signing in to Spotify lets you pick from your own playlists and adds a Podcasts page.
Spotify only allows people on the app's list, so send your Spotify account's email to the
person who sent you Unisona first.
