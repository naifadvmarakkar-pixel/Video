# Video Studio

An AI video editing workspace for Claude Code (video-use, HyperFrames, Remotion).

| Folder | What goes in it |
|---|---|
| `raw/` | Your original footage: camera files, screen recordings, voice takes. Never edited in place. |
| `reference/` | Reels whose style you want to copy (download them with `yt-dlp <url> -P reference`). |
| `exports/` | Finished, rendered videos ready to post. |
| `assets/` | Brand material: logo, fonts, music, sound effects. |

## How to use

Open Claude Code in this folder and say something like:

> Edit the clips in raw/ into a 30-second reel in the style of reference/example.mp4, with captions and my logo from assets/. Save it to exports/.

video-use writes its working files to an `edit/` folder next to the sources.

Large media files are ignored by git (see `.gitignore`), so only the folder layout and this README are versioned.
