# Build it yourself

Build a small air guitar from an empty folder, in 6 steps. Each step works by itself, so you
can test before moving on. The full app in `index.html` uses the same ideas with better sound,
better graphics and more forgiving controls.

You need a text editor, Python 3 to serve the page, and basic JavaScript.

## Before you start

Make a folder with a file called `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<meta charset="utf-8">
<title>My guitar</title>
<style>
  body { margin: 0; background: #21100b; color: #f6e7cb; }
  canvas { display: block; touch-action: none; }
  button { font-size: 18px; padding: 12px; }
</style>
<button id="start">Start</button>
<button id="camera">Camera</button>
<span id="chords"></span>
<canvas id="guitar" width="800" height="420"></canvas>
<script src="guitar.js"></script>
</html>
```

`touch-action: none` stops a phone from scrolling when you strum.

Next to it, make an empty file called `guitar.js`. **In every step, add the code to the end of
that file.** Then serve the folder and open <http://localhost:8000>:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Refresh the page after each step.

## Step 1: Make a guitar note from a queue

```js
let audio;

function pluckedString(hz) {
  // The queue's length sets the pitch. Fill it with noise: that is the pluck.
  const length = Math.round(audio.sampleRate / hz - 0.5);
  const queue = Array.from({ length }, () => Math.random() * 2 - 1);

  const buffer = audio.createBuffer(1, audio.sampleRate * 3, audio.sampleRate);
  const out = buffer.getChannelData(0);
  let front = 0, previous = 0;
  for (let i = 0; i < out.length; i++) {
    const value = queue[front];                          // take from the front
    out[i] = value * 0.15;                               // play it
    queue[front] = 0.996 * (value + previous) / 2;       // put the average at the back
    previous = value;
    front = (front + 1) % length;
  }
  return buffer;
}

function play(hz) {
  if (!audio) return;
  const source = audio.createBufferSource();
  source.buffer = pluckedString(hz);
  source.connect(audio.destination);
  source.start();
}

document.getElementById("start").onclick = () => {
  audio ??= new AudioContext();
  play(110);
};
```

**Test it:** press Start. You should hear a plucked A string.

- The array is a *circular* queue. The slot just emptied at the front becomes the new back, so nothing has to be shifted.
- `- 0.5` is there because averaging two neighbours adds half a sample of delay.
- `0.996` makes the note die away. Try `0.98` for a short, muted note.
- Browsers only allow sound after a click, which is why there is a Start button.

## Step 2: Draw six strings

```js
const OPEN = [40, 45, 50, 55, 59, 64];                   // E A D G B E as MIDI note numbers
let frets = [0, 0, 0, 0, 0, 0];

const canvas = document.getElementById("guitar");
const ctx = canvas.getContext("2d");
const strings = OPEN.map((_, s) => ({ y: 60 + s * 60, at: -1e6 }));
let drawExtras = () => {};                               // used in step 5

function pluck(s) {
  if (frets[s] === null) return;                         // string not used in this chord
  const midi = OPEN[s] + frets[s];
  play(440 * 2 ** ((midi - 69) / 12));
  strings[s].at = performance.now();
}

function draw(now) {
  ctx.fillStyle = "#b5672a";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  drawExtras(now);
  strings.forEach((string, s) => {
    const seconds = Math.max(0, now - string.at) / 1000;
    const bend = 14 * Math.exp(-3 * seconds) * Math.cos(85 * seconds);
    ctx.lineWidth = 6 - s * 0.8;
    ctx.strokeStyle = "#ffe0a0";
    ctx.beginPath();
    ctx.moveTo(0, string.y);
    ctx.quadraticCurveTo(canvas.width / 2, string.y + 2 * bend, canvas.width, string.y);
    ctx.stroke();
  });
  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);
```

**Test it:** you should see six strings. Press Start, then type `pluck(0)` in the browser's
developer console. The top string should sound and shake.

- MIDI numbers count semitones, so one fret is `+ 1`. Note 69 is A at 440 Hz, and 12 semitones double the frequency.
- `Math.exp` makes the shaking fade, and `Math.cos` makes it swing up and down.

## Step 3: Strum by touch or mouse

```js
let lastY = null;

canvas.onpointerdown = e => { lastY = e.offsetY; canvas.setPointerCapture(e.pointerId); };
canvas.onpointerup = canvas.onpointercancel = () => { lastY = null; };
canvas.onpointermove = e => {
  if (lastY === null) return;
  strings.forEach((string, s) => {
    const wasAbove = lastY < string.y, isAbove = e.offsetY < string.y;
    if (wasAbove !== isAbove) pluck(s);                  // the finger crossed this string
  });
  lastY = e.offsetY;
};
```

**Test it:** press Start, then drag across the strings.

Checking whether the finger *crossed* a string matters more than whether it is *on* one. A fast
finger can jump right over a string between two events.

## Step 4: Add chords

```js
const CHORDS = {                                         // fret for each string; null = not played
  G:  [3, 2, 0, 0, 0, 3],
  D:  [null, null, 0, 2, 3, 2],
  Em: [0, 2, 2, 0, 0, 0],
  C:  [null, 3, 2, 0, 1, 0],
  Am: [null, 0, 2, 2, 1, 0],
};
const chordButtons = {};

function setChord(name) {
  frets = CHORDS[name];
  for (const [other, button] of Object.entries(chordButtons)) {
    button.style.background = other === name ? "#eda544" : "";
  }
}

for (const name of Object.keys(CHORDS)) {
  const button = document.createElement("button");
  button.textContent = name;
  button.onclick = () => setChord(name);
  chordButtons[name] = button;
  document.getElementById("chords").append(button);
}
setChord("G");
```

**Test it:** strum G, D, Em, C. You now have a working guitar.

## Step 5: Turn on the camera and find hands

```js
const LIBRARY = "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.5.0";
const MODEL = "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task";
const video = document.createElement("video");
let useHand = () => {};                                  // filled in by step 6

document.getElementById("camera").onclick = async () => {
  video.muted = video.playsInline = true;
  video.srcObject = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } });
  await video.play();

  const { FilesetResolver, HandLandmarker } = await import(LIBRARY + "/vision_bundle.mjs");
  const files = await FilesetResolver.forVisionTasks(LIBRARY + "/wasm");
  const tracker = await HandLandmarker.createFromOptions(files, {
    baseOptions: { modelAssetPath: MODEL, delegate: "GPU" }, runningMode: "VIDEO", numHands: 2,
  });

  let lastFrame = -1;
  let hands = [];
  drawExtras = now => {
    ctx.save();
    ctx.scale(-1, 1);                                    // mirror it, like a real mirror
    ctx.drawImage(video, -canvas.width, 0, canvas.width, canvas.height);
    ctx.restore();

    if (video.currentTime !== lastFrame) {               // only look at new frames
      lastFrame = video.currentTime;
      const result = tracker.detectForVideo(video, now);
      hands = result.landmarks.map(points => points.map(p => ({
        x: (1 - p.x) * canvas.width, y: p.y * canvas.height,
      })));
      hands.forEach(hand => useHand(hand, now));
    }
    ctx.fillStyle = "#eda544";
    for (const hand of hands) for (const p of hand) ctx.fillRect(p.x - 3, p.y - 3, 6, 6);
  };
};
```

**Test it:** press Camera and allow it. Orange dots should follow both hands. The first time
takes a few seconds, while the library and model download.

MediaPipe gives 21 points per hand, with x and y from 0 to 1. The ones used next are the wrist
(0), the middle finger's knuckle (9), and each finger's middle joint and tip.

## Step 6: Strum and pick chords in the air

```js
const distance = (a, b) => Math.hypot(a.x - b.x, a.y - b.y);
const FINGERS = [[8, 6], [12, 10], [16, 14], [20, 18]];  // [tip, middle joint]
let path = [], ready = true, lowest = 0;

useHand = (hand, now) => {
  if (hand[9].x > canvas.width / 2) strumWith(hand, now);
  else chordFrom(hand);
};

function strumWith(hand, now) {
  const y = hand[9].y, size = distance(hand[0], hand[9]);
  if (!ready) {                                          // wait until the hand is lifted again
    lowest = Math.max(lowest, y);
    if (y > lowest - size * 0.35) return;
    ready = true;
    path = [];
  }
  path = path.filter(p => now - p.t < 300);              // remember the last 0.3 seconds
  path.push({ y, t: now });
  const highest = Math.min(...path.map(p => p.y));
  if (y - highest > size * 0.5) {                        // dropped half a hand length: strum
    strings.forEach((_, s) => pluck(s));
    ready = false;
    lowest = y;
  }
}

function chordFrom(hand) {
  const wrist = hand[0];
  const count = FINGERS.filter(([tip, joint]) =>
    distance(hand[tip], wrist) > distance(hand[joint], wrist) * 1.1).length;
  if (count) setChord(Object.keys(CHORDS)[count - 1]);
}
```

**Test it:** press Start, then Camera. Wave your right hand down to strum, and hold up 1 to 4
fingers on your left hand for G, D, Em and C.

- Distances are measured in hand lengths, so it works near to or far from the camera.
- After a strum, the hand must rise before it can strum again. Without that, one wave could play several times.

You have built an air guitar.

## What the full app adds

| Improvement | Where to look in `index.html` |
|---|---|
| Exact tuning, longer-ringing thick strings | `pluckedString` |
| Guitar body and room sound | `setUpAudio` |
| Notes prepared in advance, so strumming has no delay | `noteBuffer` |
| Louder and brighter notes for faster strums | `playString` |
| Several fingers at once, and no missed strings | the `pointermove` listener |
| A chord must hold for 3 frames, so it does not flicker | `airChord` |
| Thumb counting, for a fifth chord | `raisedFingers` |
| Clear messages when the camera fails | `cameraProblem` |

[CODE_EXPLAINED.md](CODE_EXPLAINED.md) goes through all of it line by line.

## Ideas to try next

- Add a chord to `CHORDS`.
- Add a "learn a song" mode that lights up the next chord and waits for you.
- Turn the small version into a ukulele: set `OPEN` to `[67, 60, 64, 69]` (G C E A) and give each chord four frets instead of six.
