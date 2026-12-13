# Using OBS as your camera on BitStage

> 🔍 **Needs checking**: if you've followed this guide, tell us how it went in [Q&A](https://github.com/bitstage-live/community/discussions/categories/q-a).

OBS can pretend to be a webcam, called the **OBS Virtual Camera**. Whatever is in OBS's preview (green screen, background, your name on screen) becomes your camera on BitStage.

> ⚠️ **The Virtual Camera is picture only, with no sound.** You still pick your microphone on BitStage as usual. See [Sound with OBS](sound.md) for why, and for what to do if you want OBS's sound.

## Before you start

- OBS installed, with your camera added. See [Getting started with OBS](getting-started.md).

## Steps

1. **Set up the picture you want** in OBS (see the ideas below).
2. In OBS's **Controls** dock (bottom right), click **Start Virtual Camera**.
   - On a Mac, the first time, macOS may ask you to allow a *system extension* for OBS. Follow its prompt to **System Settings**, allow it, and restart OBS.
3. **On BitStage**, open your show and, in your stage controls, choose **OBS Virtual Camera** as your camera.
4. **Pick your microphone** as usual. Choose your real mic or audio interface, not "System default".
5. **Go live.** Keep OBS open, with the Virtual Camera running, for the whole show.

When you're done, click **End show** on BitStage, then **Stop Virtual Camera** in OBS.

## Ideas for your picture

**Green screen**
Right-click your camera source → **Filters** → under **Effect Filters** click **+** → **Chroma Key**. Then add a background picture behind you: under **Sources**, **+** → **Image**, and drag it *below* the camera in the Sources list. Even lighting on the green screen makes a big difference.

**Virtual background without a green screen**
OBS can't do this by itself, but add-ons can:
- **Windows with an NVIDIA RTX graphics card:** OBS has a built-in **NVIDIA Background Removal** filter once NVIDIA's free *Video Effects SDK* is installed. Look for it under the camera's **Filters**.
- **Any computer:** the free [Background Removal plugin](https://obsproject.com/forum/resources/background-removal-virtual-green-screen-low-light-enhance.1260/) adds the same kind of filter. It's harder on slower computers.

**Your name or song title on screen**
Under **Sources**, **+** → **Text**. Keep it near the middle: some viewers see the picture cropped at the edges.

## If something goes wrong

**OBS Virtual Camera isn't in BitStage's camera list**
Start the Virtual Camera in OBS first, then reload the BitStage page. If you installed OBS while your browser was open, close the browser completely and open it again.

**BitStage shows an OBS logo, or a black picture, instead of me**
The Virtual Camera isn't running. Click **Start Virtual Camera** in OBS.

**My picture looks flipped (mirrored)**
Check what your viewers see before changing anything: many apps mirror *your own* view of yourself only, like a mirror. If viewers really do see you flipped, right-click the camera source in OBS → **Transform** → **Flip Horizontal**.

**The picture is choppy or my computer struggles**
In **Settings → Video**, use **1280x720** and **30** FPS, and remove effects you don't need. Background-removal filters are the heaviest.
