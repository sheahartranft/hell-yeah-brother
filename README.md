# Hell Yeah Brother!

[**Play in your browser**](https://sheahartranft.github.io/hell-yeah-brother/) · [Download version 1.0](https://github.com/sheahartranft/hell-yeah-brother/releases/tag/v1.0)

![Shea, Michael, Gabe and Zach on stage](stage.png)

A four-lane rhythm game with a 42-second original rock track, 77 notes and four pixel-art guitarists inspired by the brothers in the “Hell Yeah Brother” GIF.

## How to play

Tap **Play** and wait for the count-in. When a colored note crosses the matching target, tap anywhere in its lane or press the corresponding key.

| Left to right | Key |
| --- | --- |
| Shea | D |
| Michael | F |
| Gabe | J |
| Zach | K |

Perfect timing earns 100 points. A good hit earns 60. Every eight consecutive hits increases the multiplier up to 4×. A miss or an off-beat tap breaks the streak. Your best score stays in the current browser when local storage is available.

Use the speaker to toggle sound. Pause with the pause button, Space, P or Escape. Switching tabs pauses the song.

## Run locally

Open the downloaded HTML in a desktop browser. For phones, open the play link in Safari or Chrome. To serve a local copy, run `python3 -m http.server 8000` from this directory and open `http://localhost:8000/`.

The whole game is in `index.html`. Canvas draws the sprites and stage, and Web Audio synthesizes the soundtrack. No external assets, libraries, analytics or build step.
