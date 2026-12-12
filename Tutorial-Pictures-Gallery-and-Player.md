# Tutorial: pictures, the gallery and the player

This tutorial adds a site to HIB for **pictures** and for **videos**, and shows HIB's own **gallery** and **video player** at work. For a first video from scratch, with Pick Card, see the [[Tutorial]].

*Before you start: install Imagus Reborn and HIB. If you only have a preview build, see [[Installing a Preview Build]].*

## 1. Add the site to HIB

**Right-clicking a link does nothing yet.** HIB works only on the sites you add, and on every other site it does nothing at all. Adding the site takes one click.

![The HIB toolbar popup on a site that has not been added yet](images/tutorial-3.1/01-toolbar-popup-add-site.png)

1. Open the page you want to use HIB on and click the **HIB toolbar button**. The popup shows the **current site** and says **"HIB is disabled on this site."**
2. **For pictures and galleries,** press **Add Image Site**.
3. **For videos,** press **Scan Site for Videos** (section 4).

![The popup after the site has been added](images/tutorial-3.1/02-popup-image-site-added.png)

The switch turns on and reads **"HIB is enabled on this site."** The button now says **Remove Image Site** (press it to take the site off again), and the popup confirms **"Image registration updated; learned card rules preserved."** A site can have both pictures and videos.

> The same popup also holds the default volume, **Start Muted**, the subtitle language that is shown first and the **Video Hover Delay**.

## 2. Hover a link: HIB preloads the gallery

Refresh the page and move the pointer over a link. A thin **dashed outline** appears around it, with a **spinner** beside it: HIB is **preloading the gallery** in the background, for example the sample pictures of a product page.

![A dashed outline and a spinner next to the link while HIB preloads the gallery](images/tutorial-3.1/03-hover-preloads-gallery.png)

When the page has finished loading, the spinner disappears and a **steady dashed outline** stays around the link. That is the sign that the gallery is ready.

![The spinner is gone and a steady dashed outline stays around the link](images/tutorial-3.1/04-ready-link-dashed-outline.png)

## 3. Right-click: the gallery opens

**Right-click the link** and the pictures of the linked page load into HIB's own gallery, in page order.

![The HIB gallery with Previous and Next arrows, a picture counter and a close button](images/tutorial-3.1/05-gallery-open.png)

- **Previous and Next arrows** at the left and right edges step through the pictures (the left and right arrow keys work too).
- **The counter** at the top shows where you are, for example **1 / 4**, with the picture's **title** next to it and its **size in pixels** in the middle.
- **Full screen and close** sit in the top right corner. **Escape** closes it as well.
- **It resizes like Imagus Reborn.** Turn the **mouse wheel** over the gallery: wheel up makes it larger, wheel down smaller. The window stays centred and grows from the centre. **Hold the right mouse button** for about a second to go back to the normal size.
- **Full size first.** HIB waits until it has found the largest version of a picture before it shows it, instead of showing a smaller copy and swapping it later.

The gallery opens on top of the page and does not leave it, so the page behind stays exactly where you were.

![The gallery resized smaller, floating over the page](images/tutorial-3.1/06-gallery-over-page.png)

## 4. Videos: Scan Site for Videos

Firefox's own player cannot play every kind of video. HIB has its own player, and it opens for any site you have added for video.

![Press Scan Site for Videos to add the site for video](images/tutorial-3.1/07-popup-scan-site-for-videos.png)

On the site with the videos, click the **HIB toolbar button** and press **Scan Site for Videos**. The button changes to **Stop Video Scan**.

![After Scan Site for Videos the button reads Stop Video Scan](images/tutorial-3.1/08-popup-video-scan-on.png)

A site is registered for video for good only after a real video has played and been verified, so a wrong guess never sticks. Press **Stop Video Scan** if you want to switch it off again.

## 5. Hover a video card: HIB finds the stream

Hover over a video card. A **dashed outline** appears around the thumbnail and the **spinner spins** while HIB locates the streaming video and works out which player type the site uses. When the spinner stops, the card shows the **ready mark** (a minus sign), and a right-click starts the player.

![A dashed outline and a spinner while HIB locates the stream](images/tutorial-3.1/09-hover-locating-stream.png)

HIB handles many kinds of streams, including ones Firefox cannot play natively. Types: HLS (.m3u8), including AES-encrypted streams; MPEG-DASH (.mpd); fragmented MP4 streams; MP4; M4V; MOV; MKV; WebM; OGV; HEVC / H.265 in MP4, MOV and MKV (through your graphics card when it can, otherwise HIB decodes it itself); Dolby Vision; streams from JW Player; Video.js; Plyr; hls.js; dash.js; Shaka Player; Flowplayer; nPlayer; KVS-based players that offer several resolutions; embedded players in frames; pages with no direct video address (Capture streams, beta); Reddit-hosted video; RedGIFs video. Sound: AAC, MP3, Opus, FLAC, and also AC-3, E-AC-3, DTS and PCM, which Firefox cannot play by itself. Subtitles: styled ASS / SSA; SRT; VTT.

**Plain videos on any page.** A video placed straight on a page (even one with its own play controls) also opens in the HIB player with a right-click. Where the browser cannot play a page's video by itself, a small **HIB badge** on it says so, and whether HIB will play the picture, the sound, or offer a download.

**Saved card types keep working.** If you taught HIB a card with Pick Card, it ignores colour and highlight styling when it looks for cards, so a site that highlights the newest episode does not stop the other episodes from being found.

## 6. Right-click: the HIB player

Right-click the card that shows the ready mark. The **HIB player** opens on top of the page: no new tab, no leaving the list. Unlike many streaming players, it has its full set of controls, all in reach.

![The HIB player with its full controls](images/tutorial-3.1/10-hib-player-controls.png)

- **Title bar:** **Bar** (how see-through the control bar is), **Jump** (seconds for the Left and Right keys), **Volume step** (the Up and Down keys), **Hide** (seconds before the control bar hides), and the **X** to close.
- **Control bar:** play and pause, the time and the **seek bar**, mute, **volume with a percentage**, the **audio level** slider, the **resolution** selector (here 720p), **A−** and **A+** for the subtitle size, the **download** button, **CC** for subtitles on and off, and **full screen**.
- **If your browser blocks autoplay** for the site, the player says so ("Autoplay permission disabled — click Play to start"). Press **Play**, and allow audio and video for the site to stop it asking.

![The HIB player in use](images/tutorial-3.1/11-hib-player-playing.png)

### What the HIB player gives you

- **Seek bar** with the buffered part shown, **volume** with a percentage, **mute** and **full screen**.
- **Volume step:** how many percent the Up and Down arrow keys change the volume.
- **Jump:** how many seconds the Left and Right arrow keys jump (5 to 30).
- **Control-bar transparency:** the **Bar** control sets how see-through the control bar is.
- **Audio level:** the slider next to the lightning icon starts in the middle at **100%**. Drag it **left to turn a loud site down** (to 1%, quieter than the volume slider can go) or **right to boost** a quiet one (to 400%). Near the middle it snaps back to 100%; double-click it to reset. The icon turns **blue** when the sound is turned down and **yellow** when it is boosted.
- **Resolution:** if the site offers another resolution, a selector appears in the player (and a **Quality** selector for HLS streams). Switching **keeps your place** in the video. The resolution that is playing is always shown. Set the quality a video starts in under **Tools > Video Player > Preferred quality**; a resolution you pick in the player is remembered for that site.
- **Subtitles:** **CC** switches them on and off, and **A−** and **A+** make them smaller or larger; the size is **remembered for each site**. A− and A+ are greyed out when the subtitles are part of the picture. Pick the language, and set a default language in the toolbar popup.
- **Smart word wrapping:** plain-text subtitle files can have lines five or more rows long, broken in the middle of a sentence. HIB joins them back and wraps them evenly to the width of the player.
- **Resumes** where you stopped each episode, even after a reload.
- **Resizable window:** choose the default size of the video window in **Tools** (fit the screen, original, or a custom size), and resize it any time with the mouse wheel.
- **Download parts** (optional, off by default, **Tools > Beta features**): save the video, the subtitle language you are watching, and a separate sound file when the stream has one. With the optional [[FFmpeg Companion]] the button saves **one .mkv file** with picture, sound and the subtitles you tick instead.

## 7. Optional extras

- **Imagus Reborn sieves** (Tools > **Image Sieve**): import a sieve JSON file to teach HIB a new picture site without a new HIB version. Use the link on that page to open Tools in its own tab, so the file picker works.
- **[[FFmpeg Companion]]**: a small optional helper program. With your own copy of FFmpeg it converts videos nobody else can play and saves downloads as one .mkv file.
- **Automatic backups:** HIB saves your settings, sites and card rules as a dated bookmark once a day and a few minutes after you change your sites. **Tools > Restore Settings** lists them.
- **Clearing caches:** **Clear HIB video cache** empties HIB's caches, and clearing your browsing history in Firefox does the same.

## What next

- Your first video from scratch, with Pick Card: [[Tutorial]].
- All the other settings and the Tools page: [[User Guide]].
- Something did not work? Click the HIB button, open **Tools** and use **Report Issue**; it opens a pre-filled GitHub page and saves a report file for you to attach. Nothing is posted by HIB.
