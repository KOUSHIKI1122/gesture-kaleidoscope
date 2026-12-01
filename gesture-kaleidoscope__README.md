![Gesture Kaleidoscope](banner.svg)

# Gesture Kaleidoscope

Draw symmetric light with your hands through the webcam, then rate what you made. Do people prefer certain amounts of symmetry and complexity?

[Try it live](https://koushiki1122.github.io/gesture-kaleidoscope/)

## How to use

| Control | Hand | Mouse |
| --- | --- | --- |
| Draw | Move your palm | Move the pointer |
| Symmetry (3 to 11 wedges) | Number of fingers raised | Scroll wheel (2 to 12) |
| Complexity | Pinch thumb and index finger to simplify | `[` and `]` keys |
| Colour | Move left to right | Move left to right |

With no input for a few seconds, the kaleidoscope draws on its own.

## Data you can download

Every rating is saved to a CSV on your own device with these columns:

```
time,symmetry,complexity,hue,input,rating
```

`input` records whether the image came from `hand`, `mouse` or `auto`.

## Privacy

The webcam stays in your browser. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D, MediaPipe Tasks Vision (hand tracking, loaded from a CDN). A single `index.html`, no build step. To run it locally, open the file in a browser, or serve the folder with `python3 -m http.server` (the camera and sensors need `localhost` or HTTPS).

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
