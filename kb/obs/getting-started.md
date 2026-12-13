# Getting started with OBS

> 🔍 **Needs checking**: if you've followed this guide, tell us how it went in [Q&A](https://github.com/bitstage-live/community/discussions/categories/q-a).

OBS Studio is free software for mixing your camera, pictures, text and sound into one picture. On BitStage, people use it for two things:

- **A fancier picture**: green screens, virtual backgrounds, your name on screen. See [Using OBS as your camera](virtual-camera.md).
- **Recording your show**, since BitStage doesn't record. See [Recording your show](recording.md).

You don't need OBS to perform. If your camera and mic already work on BitStage, OBS is optional.

## Before you start

- A Windows, Mac or Linux computer. OBS isn't available for phones or tablets.
- Written for OBS 30 or later. Older versions are similar, but some names may differ.

## Steps

1. **Download OBS** from [obsproject.com](https://obsproject.com). It's free; be careful of other sites that charge for it. Install it like any other program.
2. **The first time you open it**, OBS offers an **Auto-Configuration Wizard**:
   - To use it as your camera on BitStage, choose **I will only be using the virtual camera**.
   - To record your shows, choose **Optimize just for recording**.
   - Not sure? Pick either one. You can change everything later.
3. **Look around.** The big area in the middle is the **preview**: what OBS will send out. At the bottom are boxes (called *docks*) named **Scenes**, **Sources**, **Audio Mixer** and **Controls**.
4. **Add your camera:** under **Sources**, click **+** → **Video Capture Device** → **OK**, then choose your webcam from the **Device** list and click **OK**. You should see yourself in the preview.
   - If the picture doesn't fill the screen, drag its corners, or right-click it → **Transform** → **Fit to screen**.
5. **Add your microphone** (needed for recording): under **Sources**, click **+** → **Audio Input Capture** → **OK**, then choose your mic or audio interface. Play or talk: the bar for it in the **Audio Mixer** should move.
6. **Set the size to match BitStage:** go to **Settings → Video** and set **Output (Scaled) Resolution** to **1280x720** and **Common FPS Values** to **30**. BitStage sends 1280×720 at 30 frames per second, so anything bigger is wasted effort for your computer.

That's the basic setup. OBS saves it automatically, so it'll be there next time.

## If something goes wrong

**The camera shows black in OBS**
Another program may be using the camera. Close Zoom, Teams, or a BitStage tab that has it, then in OBS double-click the camera source and choose the device again. On a Mac, check **System Settings → Privacy & Security → Camera** and turn OBS on.

**The mic bar doesn't move**
Double-click the mic source and check you picked the right device. On a Mac, check **System Settings → Privacy & Security → Microphone** and turn OBS on.

**My computer gets slow or hot**
Close other programs, and keep the output at 1280x720 and 30 FPS as in step 6.
