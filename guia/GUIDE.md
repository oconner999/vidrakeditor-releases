# VidrakEditor user guide

VidrakEditor is a free video editor for Windows, with no ads and no watermark. It's in beta: it may have bugs, so keep copies of your important files.

## In five steps

1. Create a project and pick the format: landscape, vertical or square.
2. Drag your videos to the timeline, the strip at the bottom.
3. Cut out what you don't need and delete those parts.
4. Add texts, an intro and an outro.
5. Click **Export** and choose the resolution.

## Install

1. Download the installer from the official page: https://github.com/oconner999/vidrakeditor-releases/releases/latest
2. Open the file `VidrakEditor-<version>-setup.exe`.
3. If the blue "Windows protected your PC" notice appears, click **More info** and then **Run anyway**. It appears because the app doesn't have a paid Windows certificate.
4. Follow the steps. It doesn't ask for administrator rights.

Download it only from that page. New versions download by themselves and install when you accept, with the button that appears at the top.

### Requirements

- Windows 10 or 11, 64-bit.
- 6th-generation Intel Core processor or newer, or AMD Ryzen.
- 8 GB of RAM; 16 GB if you're going to work in 4K.
- Optional graphics card: an NVIDIA, Intel or AMD one can speed up exporting.

## First start

The first time, a short wizard opens. It asks for the language and, if you like, your name; it asks what kind of videos you'll make, suggests where to store everything, and tests your PC.

![The "Your videos" step of the first-run wizard](img/en-asistente.webp)

- What you pick in **Your videos** is only used to suggest a format.
- **Folders** suggests the drive with the most free space.
- In **Performance** the app measures your PC so exports are faster. You can click **Skip** and it will be measured later on its own.

You can change everything later in **Tools > Settings**. If you'd rather look around first, open the **Sample project** from Home.

![Home screen](img/en-inicio.webp)

## Create a project

1. On Home, pick a format or click **New project**.
2. Type a name.
3. Choose the FPS (frames per second): 60 looks smoother, 30 takes less space.

![Window to create a project](img/en-nuevo.webp)

Available formats:

- 16:9, landscape: YouTube and screens.
- 9:16, vertical: TikTok, Shorts and Reels.
- 1:1, square: posts.
- 4:5, 4:3 and 21:9: other sizes.

Not sure? It doesn't matter: you can change the format at any time. If the project is empty, it takes the frames per second (30 or 60) of the first video you import.

The app keeps an automatic copy every few seconds, but the project file is saved with **Ctrl+S**. If the app closes suddenly, it offers to **Recover** your changes when you open the project again.

## Get to know the editor

![The editor with a project open](img/en-editor.webp)

- **Resources**, on the left: your files, texts and templates.
- Preview, in the center: how the video will look.
- **Details**, on the right: the options for whatever is selected.
- The timeline, at the bottom: the video arranged in tracks, from left to right.

## Import videos, audio and images

There are three ways:

- In **Media**, click **Import**.
- Drag files from Windows Explorer to the Media panel.
- Drag them straight to the timeline: they're imported and stay where you drop them.

These formats are supported:

- Video: MP4, MOV (including iPhone videos), MKV, WebM, AVI and M4V.
- Audio: MP3, WAV, FLAC, M4A, AAC and OGG.
- Image: PNG, JPG and WebP (not animated).

Videos and images appear in **Media**, and songs in **Audio**. To move a file to the timeline, drag it or double-click it.

Your original files are never modified. The project only remembers where they are: if you move them to another folder, use **Relocate** in Media.

### Light copies

Some videos are heavy to edit: above 1080p, above 60 fps, HDR, almost all WebM and AVI files, or ones your PC can't play. For those, the app prepares a light copy in the background. You can edit with the original in the meantime, and exporting always uses the original.

### HDR phone videos

Many phones record in HDR. The app converts those videos to normal colors (SDR), and they look the same in the preview and in the exported video. Exporting in HDR isn't available.

## Edit on the timeline

- **Move:** drag a clip.
- **Trim:** drag one of its edges. What you trim isn't lost: stretch the edge and it comes back.
- **Split:** put the playhead (the red line) where you want and press **S**.
- **Delete:** select the clip and press **Del**. The gap doesn't close by itself: drag the clips that follow.
- **Select several:** click each one while holding **Ctrl**.
- **Undo** with **Ctrl+Z** and **Redo** with **Ctrl+Y**.

### Tracks

Each type of content has its own track: templates, video, zoom, text and audio. Use the **Video** and **Audio** buttons in the timeline bar to add more. On the left of each track you can lock it, hide it, mute it or remove it, and double-click its name to change it.

### Ruler and zooming in and out

The ruler at the top shows the time: `20:00` is minutes, `1:00:00` is an hour and `15f` is frames. In the player and in Details, times read as hours:minutes:seconds:frames.

Use **Ctrl** with the mouse wheel to zoom in or out, and **Shift+Z** to see everything. To work with a short block in a long video, zoom in first.

### Snapping and markers

- With snapping on, clips stick to each other and to markers. Turn it on or off with **N**.
- **M** adds a marker at the playhead. Click it to change its name or color.

### Volume and framing

Select a clip and look at **Details**. You'll find the **Volume**, position, scale and rotation. If the video has several audio tracks, like many OBS recordings, you can adjust each one separately.

## Preview, format and background

- **Space** plays and pauses. **←** and **→** move frame by frame.
- The player's volume only changes what you hear while editing, not the exported video.
- The format button, below the video, changes the project instantly.

![A landscape video in vertical format with a blurred background](img/en-vertical.webp)

When the video doesn't fill the screen, a background shows. Click an empty spot on the timeline and, in Details, choose **Blurred**, **Black**, **Color** or **Fill (crops the video)**.

In 9:16 and 4:5 you can turn on the **Platform view**. It shows which parts are covered by the TikTok, Shorts or Reels buttons. It's only a guide and doesn't appear in the video.

To make another version of the same video, for example a vertical one, use **File > Duplicate as**.

## Texts

1. Put the playhead where you want the text.
2. Open **Text** in the left panel.
3. Double-click **Blank text** or one of the **Highlight texts**.
4. Type in Details and choose the font, size, color, outline, shadow and animation.

![A highlight text and its options in Details](img/en-textos.webp)

To make it last longer or shorter, drag its edges on the timeline. If you like the result, **Save as preset** keeps it ready for other videos.

## Intros and outros

### Create and add

1. Open **Templates** and click **Create intro** or **Create outro**.
2. Type your channel name, add your logo if you want, and choose the style and duration.
3. Click **Save and insert**. The intro goes at the start and the outro at the end.

![Last step of the wizard to create an intro](img/en-intro-asistente.webp)

There are also ready-made examples: double-click one to add it. The intro goes on its own track, on top of the video. If you don't want it to cover the video, move the clips to the right.

### Change an intro you already added

Select it on the timeline. In Details you can change its texts, logo, background and duration, and the changes only apply to that video.

![A selected intro, with its texts in Details](img/en-intro-editar.webp)

- **Duration:** from 1 to 30 seconds, by dragging the edges or typing it. The entrance and exit keep their speed; only the middle gets longer.
- **Save as a new template** adds it to your library.
- **Update the template** replaces the original one. Videos where you already used it don't change.

## Zoom

1. Put the playhead where you want to zoom into the picture.
2. Click **Zoom** in the timeline bar.
3. In Details, click **Pick focus on the preview** and then click the point you want to zoom into.
4. Adjust the scale and how long it takes to ease in and out.

## Cover

The **Cover** button creates the video's thumbnail. Use a frame of the video or your own image, add texts and click **Save and export JPG**.

![Cover window](img/en-portada.webp)

## Export

![Export window](img/en-exportar.webp)

- **Resolution:** 1080p is recommended. Choosing one larger than your video enlarges it, but doesn't make it sharper.
- **Frames per second:** you can only choose 60 if your project and your video can use it.
- **File format:** MP4 plays everywhere. MOV is for Mac and iPhone, and MKV is for storing long files. The video and audio are the same.
- **Video format:** H.264 plays everywhere. HEVC compresses better, but some Windows players need an extension to play it.
- **Export with:** the app uses your graphics card if it works for this; otherwise, the processor. Maximum quality uses the processor and takes longer.
- **Fast render:** leave it on. Parts with nothing on top are processed straight from your video.

The estimated time is based on your previous exports, so it may not appear the first time. It's approximate, especially for short videos.

You can keep editing while it exports. **Exports** shows how much is left, and lets you cancel or open the folder. If an export is interrupted, **Resume** continues from where it stopped.

## Keyboard shortcuts

They're also in **Help > Keyboard shortcuts**.

### App

- **Ctrl+N**: new project
- **Ctrl+O**: open project
- **Ctrl+S**: save
- **Ctrl+Shift+S**: duplicate as
- **Ctrl+E**: export
- **Ctrl+,**: settings
- **F1**: keyboard shortcuts
- **F11**: full screen
- **Alt+F4**: quit

### Editing

- **Ctrl+Z**: undo
- **Ctrl+Y** or **Ctrl+Shift+Z**: redo
- **Ctrl+A**: select all clips
- **Del** or **Backspace**: delete the selected clips
- **Esc**: clear the selection

### Playback

- **Space**: play or pause
- **Shift+Space**: stop and go back to where it started
- **←** and **→**: one frame back or forward
- **Shift+←** and **Shift+→**: one second back or forward
- **Home** and **End**: go to the start or the end
- **L**: loop
- **Shift+M**: mute the preview
- **F**: video full screen

### Timeline

- **S**: split at the playhead
- **M**: add a marker
- **N**: turn snapping on or off
- **+** and **−**: zoom in or out
- **Ctrl+wheel**: zoom in or out with the mouse
- **Shift+Z**: see the whole timeline

## Report a problem or suggest something

- **Report** (the lifebuoy in the top bar): tell us what went wrong.
- **Suggest** (the light bulb): tell us what you'd like the app to do.

![Window to send a suggestion](img/en-sugerir.webp)

You can add screenshots and cover anything you don't want to show. Before sending, you see exactly what is sent. **Help > My submissions** lists what you sent, and tells you there if it was fixed or added.

## Donations

VidrakEditor is free and everything works the same whether you donate or not. If you'd like to help, use the **Donations** button in the top bar. The official details are the ones shown in the app. If you see different ones on any page, don't send money and let us know.

## Privacy

Your videos and projects stay on your PC. Reports and suggestions are sent only when you decide, without your videos or your file names. The app connects to the internet to look for new versions and donation details. Read more in **Help > Privacy**.

## What isn't there yet

This is coming in future versions:

- Video effects and slow motion.
- Transitions between clips.
- Automatic subtitles.
- Separating the audio from a video.
- Graphic elements.
- Moving texts and logos with the mouse in the preview. For now, use the position in Details.
- The features of the **Dota** and **Music** modules.

## Frequently asked questions

### Is it free? Does it add a watermark?

It's free, with no ads and no watermark. You can also use your videos commercially.

### Does it work without a graphics card?

Yes. It exports with the processor and takes longer.

### Which files can I import?

MP4, MOV, MKV, WebM, AVI and M4V videos; MP3, WAV, FLAC, M4A, AAC and OGG audio; and PNG, JPG and WebP images. iPhone videos can be imported just as they come from the phone.

### Where are my exported videos?

In the exports folder. The Export window shows which one it is, and you can change it there. When the video is done, open **Exports** and click **Open folder**.

### How do I update the app?

It downloads on its own when there's a new version. When it's ready, a button appears at the top: click it and choose **Restart and install**. Your projects aren't touched.

### Why can't I export at 60 fps?

Because your project or your video is 30 fps. Frames would be repeated and the file would be larger without looking smoother.

### A file is missing from my project

It was moved or deleted. In Media, use **Relocate**, or **Search in folder** if several are missing.

### How do I keep a clip from moving by mistake?

Lock its track with the padlock on the left.

### My disk is filling up

In **Tools > Settings** you can use **Clear cache**. It deletes light copies and thumbnails, not your videos, and they're created again when needed.

### Is there a Mac or Linux version?

For now, only Windows.
