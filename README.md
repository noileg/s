# s

[日本語](README.ja.md)

A single redirect page with a short address, `https://noileg.github.io/s`.
It is short enough to fit in a 25×25 QR code (version 2, error correction level M, up to 26 bytes),
so the code can be laid out with Go stones on four 13×13 boards.

## Setup

Publish this folder as a public repository named `s`, then open Settings → Pages and
deploy from the root of the default branch.

## Changing the destination

Replace the URL in `index.html` (it appears twice). The QR code stays the same.
Renaming the repository changes the address and breaks the QR code.
