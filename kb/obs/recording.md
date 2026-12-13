# Recording your show

> 🔍 **Needs checking**: if you've followed this guide, tell us how it went in [Q&A](https://github.com/bitstage-live/community/discussions/categories/q-a).

BitStage doesn't record anything, and nobody can download a show from the site. If you want a copy of your performance, record it yourself. OBS does this for free and saves it to a file on your own computer.

## Before you start

- OBS installed, with your **camera and microphone both added as sources**. See [Getting started with OBS](getting-started.md).
- Enough free disk space: an hour can be a few gigabytes.

> 🎤 **Your mic must be in OBS.** OBS only records the sound it can hear. Your mic going to BitStage doesn't count, so add it to OBS too as an **Audio Input Capture**. OBS and BitStage can both use the same mic at the same time.

## Steps

1. **Choose where recordings go and their format:** **Settings → Output → Recording**.
   - **Recording Path** is the folder your files go to.
   - **Recording Format:** keep **MKV** (the default) or choose **Hybrid MP4** if your OBS has it. Both keep your recording safe if OBS or your computer crashes partway through. Plain **MP4** opens anywhere, but if OBS crashes, the whole file can be lost.
   - Got an MKV and want an MP4? **File → Remux Recordings** converts it in seconds, with no loss in quality.
2. **Start recording before you go live:** click **Start Recording** in OBS, then **Go live** on BitStage. It's easier to trim a bit off the start later than to miss your first song.
3. **When you're done**, click **End show** on BitStage, then **Stop Recording** in OBS.
4. **Find the file:** **File → Show Recordings** opens the folder.

## Sharing it

Upload it to YouTube (**Unlisted** means only people with the link can see it) or Google Drive on your own account, and share the link in the chat or in [Show and tell](https://github.com/bitstage-live/community/discussions/categories/show-and-tell).

Cover songs: YouTube may detect the original song and claim it. That's normal for covers, and usually just means ads or a notice on the video. Your own songs won't have that problem.

## If something goes wrong

**The recording has no sound**
Your mic isn't in OBS. Add it as an **Audio Input Capture** source (see the note above) and check its bar moves in the **Audio Mixer** while you play.

**The sound in the recording is too quiet or distorted**
Watch the mic's bar in the **Audio Mixer** while you play your loudest part: it should reach the yellow but stay out of the red. Turn the gain down on your interface if it hits red.

**I can't find my recording**
**File → Show Recordings**, or look in the folder under **Settings → Output → Recording Path**.

**No OBS?**
Any screen recorder works. Windows has the **Snipping Tool** (record option) and the **Xbox Game Bar** (Windows key + G); Macs have **Screenshot** (Shift + Command + 5). Check that it records your microphone too.
