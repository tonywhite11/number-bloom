# Number Bloom

A relaxing paint-by-numbers game. Pick a picture, tap a colour, fill its numbered spaces and watch the painting bloom.

**Play:** https://tonywhite11.github.io/number-bloom/ (phones, tablets and computers).

![A peacock picture three-quarters painted, with numbered spaces and the colour palette](docs/screenshot.jpg)

## How to play
1. Choose a picture from the gallery, or add your own photo (tap **Paint your own photo** or drag one onto the page).
2. Pick a colour from the palette, then tap every space with its number.
3. Pinch or scroll to zoom, drag to move around. Finish every colour to complete the painting.

## What's in it
- 24 detailed illustrations in Animals, Fantasy, Nature and Places, plus quick paints drawn in code
- Turn any photo into a picture to paint at Easy (16 colours), Medium (28) or Hard (40)
- **Hints** switch: on highlights every space of the chosen colour; off leaves it to you, with a 💡 Hint button that finds the next space
- The finished picture is built only from the colours you painted, with smooth shapes and a light paint texture
- Finish screen with a time-lapse replay and **Save image**

![The gallery, with a continue-painting row and category chips](docs/gallery.jpg)

## Privacy
Photos you add are turned into pictures right in your browser and stay on your device. Nothing is uploaded, and there are no accounts. Progress saves automatically in your browser.

## Tech
A single `index.html` (canvas drawing, a Web Worker for the photo conversion, IndexedDB for saving) plus the gallery pictures in `art/`. `art/PROMPTS.md` lists the prompts the illustrations were generated from. Deploy = push to `main` (GitHub Pages).
