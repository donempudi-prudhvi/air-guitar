# Air Guitar

A six-string guitar in your browser. Strum it by touch, mouse or keyboard, or turn on your
webcam and play it in the air.

**[Play it now](https://donempudi-prudhvi.github.io/air-guitar/)** on a phone or computer, with nothing to install.

![The guitar with a G chord selected](screenshot.png)

There are no recordings of a guitar in here. Every note is calculated from random noise with
a **queue**, using the Karplus-Strong algorithm.

| Guide | What it is for |
|---|---|
| [CODE_EXPLAINED.md](CODE_EXPLAINED.md) | Every line of the code, in plain words |
| [BUILD_IT_YOURSELF.md](BUILD_IT_YOURSELF.md) | Build a small version from an empty folder, in 6 steps |

## Run it

You need Git, Python 3 (only to serve the page) and a recent browser. Chrome is a good choice.

```bash
git clone https://github.com/donempudi-prudhvi/air-guitar.git
cd air-guitar
python3 -m http.server 8642 --bind 127.0.0.1
```

Open <http://localhost:8642>. There is nothing to install or compile.

- **"Address already in use"** means something is already running there. Try another number, such as `8700`, and open that address instead.
- **Why not just double-click `index.html`?** Touch mode works that way, but browsers may refuse the camera unless the page comes from `localhost` or `https`.

## Play it

### Touch, mouse and keyboard

| To do this | Do this |
|---|---|
| Strum | Drag across the strings |
| Play one string | Tap it |
| Change chord | Press a chord button, or keys `1`-`9` |
| Strum with the keyboard | `↓` or `↑` |
| Play one string with the keyboard | `A` `S` `D` `F` `G` `H`, thickest to thinnest |

Try G, D, Em, C, with four strums on each. A string marked **×** is not part of the chord, so
it only makes a soft thud.

### Air guitar

Press **Air guitar**, allow the camera, and sit back until both hands are in the picture.

- **Right hand:** wave it down to strum. Moving back up is silent.
- **Left hand:** hold up fingers to pick a chord. A fist keeps the current one.

| Fingers | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Chord | G | D | Em | C | Am |

**Swap hands** is for left-handed players. Turn **Easy strum** off to play string by string
with your index fingertip.

Air mode is experimental and takes practice. It works best in good light, with your hands
apart and your palm facing the camera.

## What it is built with

| Used for | What | Notes |
|---|---|---|
| Page and logic | HTML, CSS and JavaScript | One file, with no framework and no build step |
| Guitar sound | Karplus-Strong algorithm | Written from scratch in `pluckedString` |
| Playing the sound | [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) | Built into browsers |
| Drawing | [Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) | Built into browsers |
| Touch and mouse | [Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) | Built into browsers |
| Webcam | [getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) | Built into browsers |
| Finding hands | [MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker/web_js) 1.5.0 | The only library, loaded only in air mode |

## How it works

**Sound.** Fill a queue with random noise. Take the value at the front, average it with the one
before it, play it, and put the result at the back. Repeat 48,000 times a second. The length of
the queue sets the pitch, and the averaging makes the note mellow and fade.

**Air guitar.** MediaPipe finds 21 points on each hand in every camera frame. A quick drop of
the right hand by half a hand length is a strum. On the left hand, a finger counts as raised
when its tip is further from the wrist than its middle joint.

## Privacy

Hand tracking runs on your own device. The video is never uploaded or saved. Air mode does
need internet, to download the MediaPipe library and Google's hand model.

## Put it online

It is a static page, so any static host works. On GitHub Pages: fork this repository, open
**Settings > Pages**, choose **Deploy from a branch**, and select `main` and `/ (root)`. Pages
uses `https`, so the camera works there too.
