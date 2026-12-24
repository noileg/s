# s

[日本語](README.ja.md)

A single page with a short address, `https://noileg.github.io/s`, that plays a video as soon as it opens.
The address is short enough to fit in a 25×25 QR code (version 2, error correction level M, up to 26 bytes),
so the code can be laid out with Go stones on four 13×13 boards.

## Files

- `index.html`: the page. It plays `video.mp4` full screen without a tap; a tap after the end replays it.
- `video.mp4`: the video. It has no sound, because phones only autoplay muted videos.

If a phone blocks autoplay (for example in low-power mode), touching the screen starts the video.

## Setup

Publish this folder as a public repository named `s`, then open Settings → Pages and
deploy from the root of the default branch.

## Changing the video

Replace `video.mp4`. The QR code stays the same.
Renaming the repository changes the address and breaks the QR code.
