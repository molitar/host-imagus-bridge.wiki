# FFmpeg Companion (optional)

A small helper program for HIB. **You do not need it.** It is off by default, and if you never switch it on, HIB works exactly as without it: nothing runs and nothing is contacted.

## What it does

* **Plays what nothing else can.** Some videos cannot be played by the browser or by HIB itself, for example 4:2:2 / 4:4:4 / 12-bit HEVC (camera formats) or sound such as TrueHD. With the companion on, HIB hands such a video to **your own copy of FFmpeg**, which converts it on the fly to ordinary H.264 + AAC, and HIB plays the result in its normal player, with seeking.
* **Downloads as one file.** The player's Download button saves the playing video as **one .mkv file**: picture, sound and the subtitle tracks you tick (a small list appears when there is more than one). Nothing is re-encoded. Plain-text subtitles (SRT, WebVTT) are turned into a styled track; styled ASS subtitles keep their own look. If a host refuses FFmpeg, the browser fetches the pieces and the companion joins them.

## What you need

* Windows, Firefox or Floorp, and HIB.
* **Python 3.8 or newer** ([python.org](https://www.python.org/downloads/); tick "Add python.exe to PATH").
* **FFmpeg**: your own copy (for example a "full" build from gyan.dev). HIB does not contain or download FFmpeg. Unpack it anywhere.

## Setup (once)

1. Download `HIB-FFmpeg-Companion-<version>.zip` from the [Releases](https://github.com/molitar/host-imagus-bridge/releases) page and unpack it to a folder you will keep (if you move it later, run the installer again).
2. Double-click **install_companion.bat**. It registers the companion for **your Windows user only**; nothing is installed system-wide.
3. In the browser open HIB > **Tools** > **Beta** > **FFmpeg companion (optional, advanced)**:
   * switch it on and accept the **native messaging** permission the browser asks for,
   * type the **FFmpeg folder** (the one with ffmpeg.exe and ffprobe.exe; a parent folder with a "bin" folder also works),
   * press **Check the companion**: it should say the companion is ready and name your FFmpeg version.

**Choices:** *Largest picture* (1080p recommended for conversions) and *Video encoder* (Automatic = software x264, which works everywhere; AMD AMF, NVIDIA NVENC or Intel Quick Sync use the graphics card if your FFmpeg has them).

## Security

* The browser starts it only when HIB asks, and only HIB is allowed to start it.
* It serves the converted video on 127.0.0.1 (this computer only), on a random port, behind a random secret only HIB receives. Other programs and web pages cannot read it.
* It accepts only http / https addresses, never reads files from your disk for playback, and tells FFmpeg to allow only network protocols.
* FFmpeg runs at below-normal priority and ends when the companion or the browser closes. Temporary files are deleted when you stop watching; leftovers from a crash are removed at the next start.
* The browser permission "nativeMessaging" is optional: it is only requested when you switch the companion on, and given back when you switch it off.

## Limits

* Windows setup scripts only (the program itself is plain Python).
* HDR colours are converted without tone mapping, so they can look flat.
* Conversions are stereo AAC without subtitles; live streams are not supported; a seek restarts the conversion (about 5 to 10 seconds).

## If something does not work

* Run **check_companion.bat**, or press **Check the companion** in Tools; both say what is missing.
* `hib_companion.log` next to the program lists what it did.
* "No such native application": run install_companion.bat. "FFmpeg was NOT found": fix the folder in Tools.
* After updating the companion, restart the browser (or switch it off and on in Tools).

## Removing it

Run **uninstall_companion.bat**, switch the option off in HIB, and delete the folder.
