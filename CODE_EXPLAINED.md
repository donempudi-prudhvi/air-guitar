# The code, line by line

How the program works, in plain words. Everything is in `index.html`, and the line numbers
refer to that file.

**The journey of one touch strum**

1. Your finger moves, and the `pointermove` listener works out which strings it crossed.
2. `pluck` is called for each of those strings.
3. `playString` plays the sound, which `pluckedString` calculated earlier.
4. `draw` shows the string shaking.

**The journey of one air strum**

1. The webcam delivers a picture, and MediaPipe finds 21 points on each hand.
2. `useHands` decides which hand strums and which picks chords.
3. `waveStrum` spots a quick downward wave and calls the same `pluck`.

**Contents**

1. [The page and its styling](#1-the-page-and-its-styling-lines-181)
2. [Guitar data](#2-guitar-data-lines-82102)
3. [Making a note from a queue](#3-making-a-note-from-a-queue-lines-104145)
4. [Playing the sound](#4-playing-the-sound-lines-147221)
5. [Drawing](#5-drawing-lines-223328)
6. [Touch, mouse and chords](#6-touch-mouse-and-chords-lines-330403)
7. [Starting the air guitar](#7-starting-the-air-guitar-lines-405487)
8. [Understanding the hands](#8-understanding-the-hands-lines-489620)
9. [Buttons, keyboard and start-up](#9-buttons-keyboard-and-start-up-lines-622653)

---

## 1. The page and its styling (lines 1–81)

| Lines | What they do |
|---|---|
| 1–3 | Say that this is an HTML page in English, and open the head, which holds settings. |
| 4 | Allows any character, such as ♯ and ×. |
| 5 | Fits the page to a phone's screen, including phones with a notch. |
| 6 | The title on the browser tab. |
| 7 | Styling (CSS) starts here. |
| 8 | Names four colours, so each is defined only once. |
| 9 | Makes sizes include padding and borders, which is easier to reason about. |
| 10 | Fills the window exactly, with no scrolling. |
| 11–15 | Stacks the guitar above the chord bar, sets the font, and stops text being selected while you strum. `100dvh` is the visible height on phones, where the address bar comes and goes. |
| 16 | The guitar area takes all the height the chord bar does not need. |
| 17 | The canvas fills that area. `touch-action: none` stops a strum from scrolling the page. |
| 18 | Shows a closed hand cursor while you press. |
| 19–23 | The hint near the bottom. `pointer-events: none` lets touches pass through it to the strings. |
| 24 | Fades the hint out once it is no longer needed. |
| 25–28 | A row for the buttons at the top right. It wraps on small screens, and its empty space lets touches through. |
| 29–32 | The look of those buttons. They do accept touches. |
| 33–34 | Their look under the mouse, and while the camera is starting. |
| 35 | Makes sure hidden buttons really disappear. |
| 36–38 | In air mode only, writes "1 finger", "2 fingers" and so on under the first five chords. |
| 39–43 | The chord bar: nine equal columns, like the spaces between frets. The padding avoids an iPhone's home bar. |
| 44–48 | The chord buttons, with a fret-coloured line between them. |
| 49 | No line after the last one. |
| 50–51 | Lightens a button under the mouse, and turns the selected chord amber. |
| 52 | A clear outline for people using the keyboard. |
| 53–58 | On narrow screens, four chords per row, with Open on a row of its own. |
| 59–63 | The start screen, which covers everything with a dark tint. |
| 64 | Hides it when it is finished with. |
| 65–66 | Its text. `clamp` scales the title with the screen, within limits. |
| 67–69 | Styling and head end, and the visible page begins. |
| 70–71 | The guitar area and its canvas. `aria-label` describes the canvas to screen readers. |
| 72 | The hint. `role="status"` makes screen readers announce changes to it. |
| 73–78 | The three buttons. Two stay hidden until the camera is on. |
| 79 | An empty chord bar, filled by the code at line 393. |
| 80 | The start screen. It is a button because browsers only allow sound after a tap. |

## 2. Guitar data (lines 82–102)

| Lines | What they do |
|---|---|
| 82–83 | The program starts. Strict mode turns silent mistakes into errors. |
| 85–86 | The six open strings as MIDI note numbers, which count semitones. Low E is 40. |
| 87 | Names of the 12 notes, for the labels on the strings. |
| 88 | `X` is a readable name for "do not play this string". |
| 89–99 | For each chord, which fret to press on each string. G presses fret 3 on the low E string, fret 2 on A, and so on. |
| 100 | The chord selected now. |
| 101 | `midiFor` gives a string's note: the open string plus the fret, because each fret is one semitone. |
| 102 | `midiToHz` turns a note number into a frequency. Note 69 is A at 440 Hz, and every 12 notes doubles it. |

## 3. Making a note from a queue (lines 104–145)

This is the **Karplus-Strong algorithm**. Picture a queue of numbers. Take one from the front,
average it with the one before, and put the result at the back. The numbers go round and
round, and that repetition is what your ear hears as a note.

| Lines | What they do |
|---|---|
| 104–108 | The idea in short. The function takes a frequency, and how many sound samples there are per second (often 48,000). |
| 109–110 | Makes room for 4 seconds of sound. |
| 111 | How strongly neighbours are averaged. High strings get less, or they would fade too fast. |
| 112 | How long one round trip must take, in samples. Averaging adds a small delay of its own, so that is subtracted. |
| 113 | A queue needs a whole number of places. |
| 114 | The fraction of a sample left over. Ignoring it would put high notes audibly out of tune. |
| 115 | The setting for a small *all-pass filter*, which delays the sound by that fraction. |
| 116 | How long the string rings: about 5 seconds for thick strings, less for thin ones. |
| 117 | Turns that into how much loudness to keep on each round trip. |
| 119–122 | Fills an array with random noise, softened so the pluck is not harsh. |
| 123–124 | Subtracts a shifted copy of the noise. This copies the effect of plucking about a fifth of the way along the string. |
| 125–126 | Centres the numbers on zero, which avoids a click. |
| 128 | The position of the queue's front, and the filter's memory. |
| 129–130 | For every sample, reads the front of the queue. |
| 131–132 | That value is the sound. Also remembers the loudest value so far. |
| 133 | Averages it with the previous value, and loses a little loudness. |
| 134 | Remembers this value for the next average. |
| 135–136 | Applies the tuning filter. |
| 137 | Writes the result into the slot just emptied, which is now the back. |
| 138–139 | Moves the front along, returning to the start at the end. This is a **circular queue**, so nothing is ever shifted. |
| 140–143 | Fades out the last 0.4 seconds, and scales every note to the same loudness. |
| 144–145 | Returns the finished note. |

Each step of the queue costs the same small amount of work, so a 4-second note is ready in
milliseconds.

## 4. Playing the sound (lines 147–221)

### Preparing (lines 147–197)

| Lines | What they do |
|---|---|
| 147 | The audio system, created later because it needs a tap first. |
| 148 | A cache of finished notes. |
| 149 | What each of the six strings is playing now. |
| 151–152 | `noteBuffer` only does the work if this note is not in the cache. |
| 153–156 | Otherwise it calculates the note, copies it into a buffer the browser can play, and saves it. |
| 157–159 | Returns the cached note. |
| 161–162 | On iPhones that support it, plays even when the mute switch is on. |
| 163 | Starts the audio system and asks for the shortest delay. Older Safari uses the `webkit` name. |
| 164–168 | A helper that creates a tone filter. |
| 169–170 | Imitates a wooden body: boosts around 105 Hz and 210 Hz, and softens the high end. |
| 171–172 | Joins the three filters in a chain. All strings feed into the first. |
| 174–175 | A limiter, so six strings together do not distort. |
| 176–178 | The overall volume. |
| 180–186 | Makes 1.1 seconds of fading noise, which is what an echo in a small room looks like. |
| 187–188 | Uses it as a reverb, kept quiet at 16%. |
| 189–191 | Sends the dry sound and the reverb to the limiter, then to the speakers. |
| 193–197 | Calculates every note of every chord now, so the first strum has no delay. |

### Playing one string (lines 199–221)

| Lines | What they do |
|---|---|
| 199–201 | Does nothing before the start tap, and wakes the audio if the browser paused it. |
| 202 | The note for this string, or `null` if the chord does not use it. |
| 203 | When to play. The delay spreads a strum over a few milliseconds. |
| 204–207 | If the string is still ringing, fades the old note quickly. A real string can only play one note. |
| 208–209 | Creates a player for the note. |
| 210–211 | Faster strums let more high sound through, so they are brighter. An unused string is made very dull. |
| 212–213 | Faster strums are also louder. |
| 214 | An unused string fades almost at once, leaving a thud. |
| 215–217 | Connects note, tone, volume and guitar body, and starts it. The thud is stopped early. |
| 218–219 | Remembers this as the string's current sound. |
| 220–221 | Tidies up when the note ends, unless a newer note has replaced it. |

## 5. Drawing (lines 223–328)

### Setting up (lines 223–247)

| Lines | What they do |
|---|---|
| 223–225 | Finds the canvas and its drawing tools. |
| 226 | Checks whether the person has asked their device for less motion. |
| 227 | The strings' thickness in pixels. |
| 228 | For each string: its height on screen, how hard and when it was plucked, and where along its length. |
| 229 | The canvas size, the space between strings, and the wood picture. |
| 230–235 | Everything air mode needs to remember: the camera, the tracker, the options, the strumming hand's recent movement, and the finger count. |
| 237–240 | `resize` measures the canvas, and stops if it has no size yet. |
| 238 | On sharp screens, draws at up to double resolution. |
| 241–242 | Sets the real pixel size, while the rest of the code keeps using ordinary pixels. |
| 243–245 | Spaces the strings evenly, and closer together in air mode. |
| 246–247 | Repaints the wood at the new size. |

### The wood (lines 249–274)

It is painted once and reused, because repainting it 60 times a second would be wasteful.

| Lines | What they do |
|---|---|
| 249–253 | Makes a second, invisible canvas. |
| 254 | The position and radius of the sound hole. |
| 255 | The honey-coloured base. |
| 256–260 | Many thin, faint, slightly sloping lines make the wood grain. |
| 261–265 | A round gradient darkens the edges, like a sunburst guitar. |
| 266–269 | Four rings around the hole. |
| 270–272 | The dark hole itself. |
| 273–274 | Returns the picture. |

### The strings (lines 276–328)

| Lines | What they do |
|---|---|
| 276–283 | `stringOffset` gives the shape of a shaking string. It adds four waves: the whole string, halves, thirds and quarters. Where you pluck decides how strong each one is. |
| 285–290 | `traceString` draws that shape through 60 points, or a straight line if the string is still. |
| 292–293 | `draw` runs before every screen refresh, and books the next one. |
| 294 | Waits until the wood is ready. |
| 295 | In air mode, looks for hands and draws the camera picture. |
| 296 | Otherwise draws the wood. |
| 297–298 | For each string, finds its note and whether the chord uses it. |
| 299 | Seconds since it was plucked. |
| 300 | How far it swings now. `Math.exp` makes this fade smoothly. Less motion is used if requested. |
| 301–303 | Its thickness on this screen. Unused strings are faint. |
| 304–306 | Its shadow, drawn slightly lower. |
| 307–310 | While it moves, three faint copies from a moment later in its swing look like motion blur. |
| 311–313 | A light-to-dark gradient makes it look round. Bronze for four strings, steel for two. |
| 314–315 | Draws the string. |
| 316–319 | Tiny dashes on the thick strings look like wound wire. |
| 320–321 | A dark circle at the left end. |
| 322–326 | The note's name in it, or × if unused. `% 12` works because note names repeat every 12 semitones. |
| 327–328 | In air mode, draws the dots on the hands. |

## 6. Touch, mouse and chords (lines 330–403)

### Plucking (lines 330–345)

| Lines | What they do |
|---|---|
| 330–334 | `pluck` is the one place every way of playing leads to. It plays the string, then records the pluck so `draw` can show it. |
| 336–339 | `strum` plucks all six strings, 22 milliseconds apart. |
| 341–343 | Finds the hint, and defines how to hide and show it. |
| 344 | Every finger now on the screen. A `Map` allows several at once. |
| 345 | Converts a touch into a position on the canvas, with its time. |

### Following a finger (lines 347–385)

| Lines | What they do |
|---|---|
| 347–349 | A finger or mouse button goes down. Right clicks are ignored. |
| 350 | `held` is the string being pressed. `-1` means none. |
| 351 | Keeps following this finger even if it leaves the canvas. |
| 352–354 | If it landed close to a string, plucks it. |
| 355–356 | Starts following the finger. |
| 358–360 | The finger moves. Ignores a mouse that is not pressed. |
| 361–364 | Browsers may bundle several quick movements into one event. This goes through each of them. |
| 365–366 | The new position, still holding the same string. |
| 367–368 | How far and how fast it moved. Faster means a stronger pluck. |
| 369–372 | Finds the strings between the old and new positions. Checking for *crossing* means a fast finger cannot jump over a string unnoticed. |
| 373 | Puts them in the order the finger met them. |
| 374–376 | Plucks each one, delayed by up to 30 milliseconds to match when it was really crossed. |
| 377–378 | Hides the hint, except in air mode, where it is still useful. |
| 379–380 | A tapped string can play again only after the finger has clearly left it. Otherwise one tap could sound twice. |
| 381–384 | Remembers this position for next time. |
| 385 | Stops following when the finger lifts. |

### Chord buttons (lines 387–403)

| Lines | What they do |
|---|---|
| 387–388 | Finds the chord bar and lists the chord names. |
| 389–392 | `setChord` changes the chord and marks its button as pressed. |
| 393–395 | Makes one button per chord. |
| 396–397 | Labels the first five with their finger count. |
| 398–400 | Reacts as soon as the button is touched, and also to clicks from a keyboard or screen reader. |
| 401–402 | Adds the button to the bar. |
| 403 | Starts with G. |

## 7. Starting the air guitar (lines 405–487)

| Lines | What they do |
|---|---|
| 405–409 | The addresses of the MediaPipe library and Google's hand model. The versions are fixed, so an update cannot break the app. |
| 410 | MediaPipe's numbers for each finger's tip and middle joint. |
| 411–413 | Finds the three buttons. |
| 415–417 | `loadTracker` downloads the library, but only when air mode is first used. |
| 418–420 | Sets it up for video and two hands. |
| 421–422 | Tries the fast graphics chip first, and falls back to the processor. |
| 424–429 | `cameraProblem` turns technical errors into messages that say what to do. |
| 431–432 | `startAir` ignores a second press while it is loading. |
| 433–436 | Browsers only offer the camera on `https` or `localhost`. Explains that if it is missing. |
| 437–438 | Disables the button and shows "Starting…". |
| 439–442 | Asks for the front camera. A small, fast picture is better here than a sharp, slow one. |
| 443 | Loads the tracker the first time only. `??=` means "set this if it is empty". |
| 444–446 | Plays the camera into a video element that is never shown directly. |
| 447 | Switches air mode off if the camera is unplugged. |
| 448 | Starts with a clean memory. |
| 449–451 | Watches for new pictures, changes the button, and shows the instructions. |
| 452–456 | If anything failed, turns the camera off and says why. |
| 457–461 | Enables the button, shows the air mode buttons, and moves the strings. |
| 463–464 | `stopAir` really turns the camera off, so its light goes out. |
| 465–472 | Returns to touch mode. |
| 474–477 | Writes the instructions to suit the options and which hand strums. |
| 479–487 | `watchFrames` makes a note each time the camera has a new picture. It stops when the camera does. |

## 8. Understanding the hands (lines 489–620)

### From picture to hands (lines 489–529)

| Lines | What they do |
|---|---|
| 489–494 | `toScreen` converts a camera position (0 to 1) into a screen position. `0.5 - point.x` mirrors it. |
| 496–497 | `trackHands` waits until the video is ready. |
| 498–500 | Skips pictures it has already seen. |
| 501–504 | Does the same in browsers without that feature, by checking the video's time. |
| 505 | MediaPipe finds the hands. |
| 506–507 | Passes on each hand twice: in screen positions for strumming, and in real 3D metres for counting fingers. |
| 509–511 | `side` says how far a hand is towards the strumming side. |
| 512 | Puts the strumming hand first. |
| 513–514 | If two hands are almost on top of each other, they are one hand found twice. Drops one. |
| 515 | The strumming hand: the first of two, or a single hand that is not clearly on the chord side. |
| 516 | The other one picks chords. |
| 517 | Clears the old dots. |
| 518–523 | Follows the middle knuckle in easy mode, or the index fingertip otherwise, and marks it with a big dot. |
| 524–528 | Counts the raised fingers, puts a dot on each, and passes on the count. |
| 529 | Ends `useHands`. |

### Easy strum off: string by string (lines 531–552)

| Lines | What they do |
|---|---|
| 531–533 | `airStrum` remembers where the fingertip was, and where it is now. |
| 534–538 | If the hand just appeared, was lost, or jumped sideways, starts afresh without playing. |
| 539–540 | Its speed decides the strength. |
| 541–545 | Plucks each string it crossed, then disarms that string. |
| 546–548 | Remembers that you have played, and hides the hint once you have also picked a chord. |
| 549–552 | Arms the string again only after the finger has clearly left it, so a trembling finger does not repeat it. |

### Easy strum on: one wave (lines 554–582)

| Lines | What they do |
|---|---|
| 554–556 | `waveStrum` looks for a quick drop of the hand. |
| 557 | The hand's length on screen. Measuring in hand lengths makes distance from the camera unimportant. |
| 558–562 | If the hand was lost or jumped sideways, starts afresh. |
| 563–568 | After a strum, waits until the hand has risen by about a third of its length. Moving back up is therefore silent. |
| 569–571 | It has risen, so it is ready again. |
| 572–573 | Keeps only the last 0.3 seconds of movement. |
| 574–575 | Finds the highest point in that time, and how far the hand has dropped since. |
| 576 | Less than half a hand length is not a strum. Slow movements never reach this within 0.3 seconds. |
| 577–578 | A faster wave is louder. |
| 579 | Plucks every string in the chord, 11 milliseconds apart. |
| 580–582 | Waits for the hand to rise again, and hides the hint if a chord has been picked too. |

Different limits for "strum" and "ready again" are called **hysteresis**. With only one limit, a
shaky hand near it would strum again and again.

### Counting fingers (lines 584–602)

| Lines | What they do |
|---|---|
| 584–586 | `far` is the distance between two hand points in 3D. |
| 587 | A finger is up if its tip is at least 10% further from the wrist than its middle joint. In a bent finger, the tip comes back towards the wrist. |
| 588–589 | The thumb is only checked when four fingers are up. It is out if its tip is further from the little finger's knuckle than its own joint is. |
| 590–591 | Returns the fingertips that are up. |
| 593–595 | `airChord` counts how many pictures in a row show the same number. |
| 596 | A fist keeps the chord, and allows the same one to be picked again. |
| 597–599 | Changes chord after three matching pictures, about a tenth of a second. This ignores fingers that are still moving. |
| 600–602 | Hides the hint if you have also strummed. |

### Drawing the camera and dots (lines 604–620)

| Lines | What they do |
|---|---|
| 604–606 | Works out how much to enlarge the picture so that it fills the screen. |
| 607–610 | Draws it mirrored. A negative scale flips it. |
| 611–612 | Adds a dark tint, so the strings stand out. |
| 614–620 | Draws an outlined amber dot at each marked point. |

## 9. Buttons, keyboard and start-up (lines 622–653)

| Lines | What they do |
|---|---|
| 622 | One button starts and stops the camera. |
| 623–627 | Switches easy strum on or off, and forgets half-finished movements. |
| 628–631 | Swaps the jobs of the two hands. |
| 633–637 | The start tap sets up the sound and hides the start screen. |
| 638–639 | Plays a slow strum, so you know that the sound works. |
| 641–642 | Keyboard. Ignores held keys, browser shortcuts, and anything before the start. |
| 643 | The arrow keys strum down or up. |
| 644 | `1` to `9` pick a chord. |
| 645–646 | `A` `S` `D` `F` `G` `H` pluck single strings. |
| 648 | Runs `resize` whenever the canvas changes size, such as when a phone is turned. |
| 649–650 | Measures the canvas and starts drawing. |
| 651–653 | The end of the program and the page. |
