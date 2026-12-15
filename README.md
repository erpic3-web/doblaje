# Doblaje

Doblaje turns English videos into Spanish on your Windows PC. Paste a YouTube link or choose a video file, and it makes a Latin American Spanish version.

## [Download Doblaje for Windows](https://github.com/erpic3-web/doblaje/releases/latest/download/DoblajeSetup.exe)

You don't need a GitHub account. You don't need to install Python or anything else first.

## Doblaje for Mac (new, not tested on a Mac yet)

[Download Doblaje-Mac.zip](https://github.com/erpic3-web/doblaje/releases/download/v1.1.4/Doblaje-Mac.zip) (macOS 12 or newer, Apple Silicon or Intel). It also has the new **Dub into English** option: a video in any language becomes an English video.

1. Unzip it somewhere it can stay, for example your Documents folder.
2. Right-click **setup-mac.command** and choose **Open**, then **Open** again. Setup installs Python, ffmpeg and the models (about 10-20 minutes, ~10 GB free space). It uses [Homebrew](https://brew.sh) if you have it; without Homebrew, install Python 3.12 from python.org first.
3. Double-click **Doblaje.command**. The page opens in your browser. Paste your Gemini key, then dub.

On a Mac the default voices are Gemini's own (one voice per character). "Their own voices" works too, but slowly, because Macs have no NVIDIA graphics card. There are no automatic updates on Mac: download the new zip and copy your `data` folder into it. The README inside the zip has the details. If something fails, please report what `data/logs/server.log` says.

## What you get

- The video with Spanish voices. The original music and sound effects stay in.
- Spanish captions in place of the English ones on the picture, if the video has them.
- A Spanish subtitle file (`.srt`) and a Spanish audio file (`.m4a`) you can upload to YouTube.
- A Spanish thumbnail, for YouTube links whose thumbnail has words on it.

## What you need

- Windows 10 or 11 (64-bit).
- About 13 GB of free space.
- An internet connection. Setup downloads about 7 GB.
- Your own Gemini API key from Google. Dubbing is billed to that key.

An NVIDIA graphics card is optional. Cards with about 6 GB of memory or more start on **Their own voices**, which sound like the people in the video. Other PCs start on **Gemini voices**, because copying the original voices is very slow without a strong card. You can switch at any time.

## Set it up

1. [Download DoblajeSetup.exe](https://github.com/erpic3-web/doblaje/releases/latest/download/DoblajeSetup.exe) and open it.
2. If Windows says **Windows protected your PC**, check that you downloaded the file from this page. Then choose **More info**, then **Run anyway**. Windows shows this because the app doesn't have a paid signing certificate.
3. Wait for setup to finish, usually 10 to 30 minutes. If you cancel, it picks up where it stopped next time.
4. When Doblaje opens, follow the steps at the top to [get a Gemini API key](https://aistudio.google.com/apikey), then choose **Enter my key** and paste it in. The key is saved on your PC and only sent to Google.

## Dub a video

1. Paste a YouTube link, or choose a video file.
2. Choose **Dub it**.
3. When it's done, choose **Watch** or **Download video**. Your videos are also saved in `Videos\Doblaje`.

**Spot-check** lists the lines most worth listening to before you publish. Dubs can have mistakes, so check them first. Only dub videos you have permission to use.

## What it costs

The app doesn't charge anything. Google charges your Gemini key, usually about **3 to 5 cents per minute of video**. A Spanish thumbnail adds about 7 cents each time one is made. Each video has a $2 budget, which you can change under **Keys & budget**. Google sets its own prices, and they can change.

New Gemini keys can only make a few voice lines per minute. Long videos can take a while, because Doblaje waits for the limit to reset.

## Keyboard and screen readers

You can use the Doblaje page with just a keyboard. Press **Tab** to move, and **Enter** or **Space** to choose. Fields and buttons have labels, and screen readers are told when a dub starts, finishes or fails. To make the text bigger, press **Ctrl** and **+**. If something doesn't work with your setup, please [tell us](https://github.com/erpic3-web/doblaje/issues).

## Updates

Doblaje checks for updates when it starts and every 6 hours, and waits for your dubs to finish before installing one. To check now, right-click the Doblaje icon near the clock and choose **Check for updates**. Your keys and videos are kept.

## If something goes wrong

- **Setup stopped:** open `DoblajeSetup.exe` again. It picks up where it stopped.
- **A dub failed:** choose **Retry**. Choose **Log** to see what happened.
- **You want to remove it:** go to Windows **Settings > Apps** and choose **Doblaje - Spanish auto-dubber**. Your dubbed videos are kept.
- **Still stuck?** [Report the problem](https://github.com/erpic3-web/doblaje/issues). This needs a free GitHub account, and reports are public. **Never post your API key.** Check any log for private details before you share it.
