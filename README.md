# Pradakshina counter (web)

Live: https://adithyareddy7619.github.io/pradakshina/

A web page that counts pradakshinas with the phone's motion sensors. Nothing to install, no server code, no data collected.

- `index.html`: the counter
- `poster.html`: a printable poster. Its QR code always points to wherever the site is hosted, so open it after hosting.

## Put it online

It must be on an https address, because phones block motion sensors otherwise. Opening the file directly on a phone won't work.

**GitHub Pages (free)**

1. On github.com, create a new public repository, for example `pradakshina`.
2. Choose "uploading an existing file", drop in the files from this folder, and commit.
3. Open Settings > Pages, set the branch to `main`, and save.
4. After a minute or two the site is at `https://<your-username>.github.io/pradakshina/`.
5. Open that address with `poster.html` on the end and print it.

## Browser limits

- iPhone browsers can't vibrate, so iPhones get a bell sound. Android phones vibrate and ring.
- The page has to stay open and unlocked, because browsers stop motion sensors on a locked phone. It keeps the screen awake by itself (iPhone needs iOS 16.4 or later). If someone locks the phone, it offers to add the missed rounds based on their pace.
- There is no Apple Watch version, because the watch has no browser that can do this.
