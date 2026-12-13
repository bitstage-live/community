# Sound with OBS

> 🔍 **Needs checking**: if you've followed this guide, tell us how it went in [Q&A](https://github.com/bitstage-live/community/discussions/categories/q-a). The "sending OBS's sound" part especially needs someone to try it.

The most common surprise with OBS on BitStage: **you set up your sound beautifully in OBS, and your audience doesn't hear any of it.**

## Why

The OBS Virtual Camera sends **picture only**. BitStage gets your sound separately: from the **microphone you pick in your stage controls**, directly, without going through OBS. So:

- Anything you do to sound **inside OBS** (filters, music, sound effects, volume) **doesn't reach BitStage**.
- Your audience hears your mic **as it comes straight from the mic**.

## Option 1: keep it simple (recommended)

For most performers, this is all you need:

1. In BitStage's stage controls, pick your **real** microphone or audio interface, not "System default".
2. Leave **Music mode** on if you're playing an instrument. It sends stereo and keeps the browser's voice processing from squashing your guitar.
3. Use the **mic check** in your stage controls to make sure your level is good before you go live.

OBS still handles your picture, and your sound goes straight to BitStage. It's also the most reliable way, because there's one less thing in the way of your sound.

> Recording at the same time? That's fine. OBS and BitStage can both use the same mic at once. See [Recording your show](recording.md).

## Option 2: sending OBS's sound to BitStage (advanced)

If you really want OBS's sound on BitStage (say you use OBS filters on your voice, or play backing tracks from OBS), you need a **virtual audio cable**: a pretend microphone that OBS plays into and BitStage listens to.

1. **Install a virtual audio cable** (both are free):
   - Windows: [VB-CABLE](https://vb-audio.com/Cable/)
   - Mac: [BlackHole](https://existential.audio/blackhole/) (the 2ch version)

   Restart your computer if it asks.
2. **In OBS**, go to **Settings → Audio → Advanced** and set **Monitoring Device** to the cable (**CABLE Input** on Windows, **BlackHole 2ch** on Mac).
3. Click the ⚙️ gear (or **⋮**) in the **Audio Mixer** → **Advanced Audio Properties**. For each sound you want on BitStage, set **Audio Monitoring** to **Monitor and Output**.
4. **On BitStage**, pick the cable as your microphone (**CABLE Output** on Windows, **BlackHole 2ch** on Mac).
5. **Test before your show** with the mic check: play and watch the meter move.

Things to know:
- You won't hear yourself through OBS any more, because its monitoring now goes into the cable. That's normal.
- Turn off OBS sounds you *don't* want on BitStage (like **Desktop Audio**), or they'll go out too, including the BitStage tab itself, which would echo.
- It adds a little delay. If your lips and sound look out of step, try Option 1.

## If something goes wrong

**My audience hears nothing**
Check the microphone picked on BitStage. With Option 1 it should be your real mic; with Option 2 it should be the cable. Then use the mic check. Also make sure viewers clicked **Tap for sound**.

**My audience hears an echo**
With Option 2, something is sending the BitStage tab's sound back into the cable. Mute **Desktop Audio** in OBS, or set it to **Monitor Off**. With either option, keep speakers low or use headphones.

**My voice sounds squashed or wobbly on a guitar**
Turn on **Music mode** in BitStage's stage controls.
