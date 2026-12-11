# Code Portrait

A portrait typed out of its own source code.

**[Live demo](https://bkitay.github.io/code-portrait/)**

Open the page and it starts typing, and it never stops. The code you watch being written is the page's own source, laid out the way a real editor would show it, with indentation, line numbers and syntax colours. Each character takes its brightness from the matching spot in a photo as it lands, so a face appears while the code is still being written.

Once the screen is full, the caret keeps working along the bottom row and the text moves up a line at a time, as it does in an editor. The portrait stays where it is and the code runs through it.

There is no image behind the text. An empty cell stays empty; only the characters carry the portrait. Move the pointer through it and the characters scatter, heat up, turn into other signs for a moment, and spring back.

## Use it

Open `index.html` in a browser. It is one file, with no build step and no dependencies.

- **Load photo**: pick a picture, drop one on the page, or paste one with Ctrl+V / Cmd+V.
- **Load code**: pick or drop a source file, or paste a few lines of text, and the portrait is typed in your code instead.
- **Retype** (or press `R`): start the typing again.
- **Mono**: one ink colour instead of syntax colours.
- **Invert**: for photos with a light background.
- **Save JPG**: the code column as it stands right now, as a picture. On a high-density display it is twice the size it has on screen.
- **Save GIF**: types the portrait again from the first key and records it as a looping GIF (about 16 seconds, up to 540 pixels wide, around 1 MB). It takes as long as the typing does. Retyping, resizing, changing the size or the colours, loading another photo or code file, or hiding the tab cancels it.
- **Size** and **Contrast**: character size and how hard the light is.

## Getting a good portrait

- Step back, or shrink the window. Up close you read code; from a distance you see the face.
- Use a photo where the face fills most of the frame, with light from one side and a plain background.
- Flat, evenly lit photos come out faint. Raise the contrast.
- Dense code draws a better face than sparse code. The built-in source is commented on almost every line for that reason; short lines leave holes.
- It is made for a desktop screen. On a phone the column is too narrow to read.

## How it works

1. The page reads the text of its own `<script>` tag and lays it out on a tape of character rows, wrapping long lines the way an editor does. Only the commented top part of the file is typed, in a loop: plain code is too sparse to hold a face.
2. The photo is cropped to the shape of that column and reduced to one brightness value per cell.
3. Every character is drawn once, in every colour and every brightness step, onto an off-screen sheet.
4. Typing reveals cells in order. Each one is copied from the sheet at the brightness its cell asks for. The screen is a window that slides down the tape.
5. The pointer pushes nearby characters with a simple spring-and-damping model. Rows whose ink has dried are cached; each frame redraws only the bottom rows and the characters in motion.

The source explains itself as it is typed, so reading the page is the documentation.

## The built-in photo

The portrait the page opens with is embedded in `index.html`, in the `<img id="face">` tag. It is not covered by the MIT license. To open with your own picture, replace that tag's `src` with your own image; a data URI keeps everything in one file.

With reduced motion turned on in the system settings, the page skips the typing and shows the finished portrait.

## Embedding

A page that embeds this one somewhere downloads cannot start (a sandboxed frame, for instance) can define `window.hostSave(blob, name)` before the script runs. Files are then handed to that function instead of being downloaded.

## Privacy

Everything happens in your browser. Photos and code you load are never uploaded, stored or sent anywhere. The JPEG and the GIF are made in the page as well (the GIF by a small encoder in the source) and go straight to your downloads. The page sets a Content Security Policy that blocks every connection except Google Fonts, which serves its stylesheet and font files (some are fetched on demand, for accented or non-Latin characters in the code you load). There are no analytics, cookies or trackers.

## Browser support

Built and tested in Chromium (Chrome, Edge). It uses only standard canvas and DOM features, so current Firefox and Safari should work too.

## License

[MIT](LICENSE) for the code. The built-in portrait photo is excluded: all rights reserved.
