# JohnBeClippin

A portable audio replay recorder for **Windows 11 x64**. Save the last few seconds of PC audio, choose which tracks to include, and export an MP3 for Discord Soundboard.

**[Download JohnBeClippin.exe](https://github.com/Kesslur/JohnBeClippin-Releases/releases/latest/download/JohnBeClippin.exe)** · [Release notes and SHA-256](https://github.com/Kesslur/JohnBeClippin-Releases/releases/latest)

[All releases](https://github.com/Kesslur/JohnBeClippin/releases) · [Source code and build instructions](https://github.com/Kesslur/JohnBeClippin) · [GPLv3 license](https://github.com/Kesslur/JohnBeClippin/blob/main/LICENSE)

## Get started

1. Put the executable in a folder where you want to keep it. If you’re updating, exit the running copy before replacing it.
2. Launch JohnBeClippin and choose a clips folder. Set the replay length up to five minutes.
3. Press **Home** to save a clip. You can change this shortcut in the app.
4. Open **Trim & export**, select the tracks you want, and preview up to 10 seconds before exporting. An amber **Too long for Discord** warning appears above 4.9 seconds. Click **Discord 4.9 s** to shorten the cut or keep the longer MP3. Automatic MP3s still use up to 4.9 seconds.

Use **Split by app** beside **PC audio** to save separate app tracks. In the editor, each selected track’s slider matches its waveform color.

![The recorder and recent clips](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/home.png)

## Browse your clips

The number beside **Recent clips** counts all saved recordings in the current folder, even when only the newest 40 are displayed. A clip with multiple tracks or exports counts once.

In the editor, **Next** opens the next older recording and **Previous** moves toward newer recordings. Browse beyond the home screen’s 40 clips. The timestamp shows which recording is open. Switching clips starts a fresh edit, so export any cut you want to keep first.

![Browsing a recording in the editor](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/navigation.png)

## Cut and combine audio

Drag the white edges around a section and choose **Cut out** to remove it across every track. **Keep only** saves just the highlighted section in the editor. **Undo** and **Redo** remember 32 edits.

Choose **Add audio** and pick a recent recording, the original clip, or a local audio file. Trim and preview the second part, then use **Insert after**, **Replace**, or **Layer**. Each addition has its own volume control.

Use **Export mix MP3** to save the highlight before leaving the editor. Edits are temporary and your original files stay unchanged.

![Two sources ready to export as one MP3](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/combined.png)

## Zoom and trim

Drag any edge or corner to resize the window. Double-click the title bar to maximize or restore it. Wide views show more waveform detail and extra timestamps. The app remembers your window size.

![Wide editor with four aligned audio tracks](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/wide.png)

Point at a waveform and scroll up to zoom in. Scroll down to zoom out. **Shift + wheel** pans across the clip. **+** and **−** center the view on your selection. **Fit** restores the full timeline. You can zoom into a quarter-second window and drag either edge of the selection to trim it. Preview and export use the entire selection.

## Balance your tracks

Check **Discord** and **You · Mic** in **Trim & export**. Use the slider under each track to change its volume. Try +6 dB on a quiet Discord track and −6 dB on a loud mic. Click a dB value to reset that track. **Master** changes the whole mix. **Auto** uses the adjusted selection. Solo and mute keep each track’s level until you leave the editor.

![Separate Discord and microphone volume controls](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/balance.png)

## Boost quiet clips

In **Trim & export**, highlight the sound and choose **Auto** to boost that section of the checked tracks. Use **Preview** and adjust **Master** (or **Volume** for one track) from −24 to +24 dB while listening. A stereo limiter controls peaks when boosting. **Play** uses the same setting for the entire clip, so start with your speakers low. **Reset** returns to 0 dB.

**Export** saves a new MP3 with your adjustment. Your original files stay untouched. Each time you open the editor, the volume starts at 0 dB.

## Delete a recording

In the editor, choose **Delete** beside **Show files**. Confirm to move the entire recording folder and its exports to the Recycle Bin. The editor opens the next older clip, or the nearest newer one if you deleted the oldest. When none remain, you return to **All clips**. **Cancel** or **Esc** keeps your current edit. This button only appears for recordings in the active clips folder.

## Microphone and startup

The microphone starts off. Choose **Push to talk** to include your voice only while holding your Discord or in-game shortcut. **Mic live** confirms a signal. After release, **Mic in replay** confirms your voice is in the buffer. Use **You · Mic** to include or mute it in the editor.

JohnBeClippin can run in the tray at sign-in. You can turn this off in Settings. Record others only with their permission.

The executable is unsigned, so Windows may display an unknown publisher warning. The release notes include a SHA-256 checksum for the download.

## Check for updates

By default, JohnBeClippin checks GitHub 30 seconds after launch. **Settings → Check for updates** checks immediately and cancels any pending startup check. If a newer version is available, read **What’s new** in the app and choose **Update & restart** or **Later**. Use **Full notes on GitHub** for the complete release. At Windows sign-in the app stays in the tray and sends an update notification. Turn off **Settings → Check for updates at startup** to keep checks manual.

You can also use **Settings → Check for updates**. Starting with v1.8.5, both checks wait for you to accept before downloading. Save your replay before updating. The app keeps a backup of the previous executable. Saved clips and settings stay in place. Restarting clears unsaved replay audio. Versions before v1.8.3 need one manual update.

[Example update prompt with simulated notes](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/update.png)

![Check for updates in Settings](https://raw.githubusercontent.com/Kesslur/JohnBeClippin/v1.9.1/docs/settings.png)

## Previous versions

Every release has a Windows executable and the source for that version. The first version used the name JohnClipper.

[v1.9.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.9.0) · [v1.8.7](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.7) · [v1.8.6](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.6) · [v1.8.5](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.5) · [v1.8.4](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.4) · [v1.8.3](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.3) · [v1.8.2](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.2) · [v1.8.1](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.1) · [v1.8.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.8.0) · [v1.7.8](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.8) · [v1.7.7](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.7) · [v1.7.6](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.6) · [v1.7.5](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.5) · [v1.7.4](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.4) · [v1.7.3](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.3) · [v1.7.2](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.2) · [v1.7.1](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.1) · [v1.7.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.7.0) · [v1.6.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.6.0) · [v1.5.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.5.0) · [v1.4.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.4.0) · [v1.3.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.3.0) · [v1.2.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.2.0) · [v1.1.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.1.0) · [JohnClipper v1.0.0](https://github.com/Kesslur/JohnBeClippin/releases/tag/v1.0.0)
