# Code Portrait

A portrait typed out of its own source code.

**[Live demo](https://bkitay.github.io/code-portrait/)**

Open the page and it starts typing. The code you watch being written is the page's own source, laid out the way a real editor would show it, with indentation, line numbers and syntax colours. Each character takes its brightness from the matching spot in a photo as it lands, so a face appears while the code is still being written.

There is no image behind the text. An empty cell stays empty; only the characters carry the portrait. Move the pointer through it and the characters scatter, heat up, turn into other signs for a moment, and spring back.

## Use it

Open `index.html` in a browser. It is one file, with no build step and no dependencies.

- **Load photo**: pick a picture, drop one on the page, or paste one with Ctrl+V / Cmd+V.
- **Load code**: pick or drop a source file, or paste a few lines of text, and the portrait is typed in your code instead.
- **Retype** (or press `R`): start the typing again.
- **Mono**: one ink colour instead of syntax colours.
- **Invert**: for photos with a light background.
- **Size** and **Contrast**: character size and how hard the light is.

## Getting a good portrait

- Step back, or shrink the window. Up close you read code; from a distance you see the face.
- Use a photo where the face fills most of the frame, with light from one side and a plain background.
- Flat, evenly lit photos come out faint. Raise the contrast.
- Dense code draws a better face than sparse code. The built-in source is commented on almost every line for that reason; short lines leave holes.
- It is made for a desktop screen. On a phone the column is too narrow to read.

## How it works

1. The page reads the text of its own `<script>` tag and lays it out on a grid of character cells, wrapping long lines the way an editor does.
2. The photo is cropped to the shape of that column and reduced to one brightness value per cell.
3. Every character is drawn once, in every colour and every brightness step, onto an off-screen sheet.
4. Typing reveals cells in order. Each one is copied from the sheet at the brightness its cell asks for.
5. The pointer pushes nearby characters with a simple spring-and-damping model. Once the portrait is finished it is cached, and only the characters in motion are redrawn.

The source explains itself as it is typed, so reading the page is the documentation.

## Privacy

Everything happens in your browser. Photos and code you load are never uploaded, stored or sent anywhere. The page sets a Content Security Policy that blocks every connection except Google Fonts, which serves its stylesheet and font files (some are fetched on demand, for accented or non-Latin characters in the code you load). There are no analytics, cookies or trackers.

## Browser support

Built and tested in Chromium (Chrome, Edge). It uses only standard canvas and DOM features, so current Firefox and Safari should work too.

## License

[MIT](LICENSE)
