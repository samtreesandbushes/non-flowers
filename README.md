# Non Flowers

Code and design experiments behind *Non Flowers* (2021), a limited-edition book designed by Sam Rees for Thomas Pausz, with contributions from Erik Sjödin, Dr Shannon Olsson, Ségolène Guinard and Vikram Pradhan. It was risograph printed in Iceland and shown in [*Interspecies Futures*](https://interspecieslibrary.com/Non-Flowers-1), curated by Oscar Salguero at the Center for Book Arts, New York.

Non Flowers are "pseudo pollen carrier[s] designed according to the perception of pollinators" ([Interspecies Library](https://interspecieslibrary.com/Non-Flowers-1)). Its pages were generated with Processing, p5.js and [basil.js](https://github.com/samtreesandbushes/generative-graphic-design): images rebuilt from insect glyphs, text that wanders along paths, and type broken up word by word.

<img src="docs/symbol-image-generator.gif" width="100%">

*The symbol image generator: an image rebuilt from insect glyphs.*

## Images made of symbols

<img src="docs/symbols-wing.jpg" width="48%"> <img src="docs/symbols-hand.jpg" width="48%">
<img src="docs/symbols-flower.jpg" width="48%"> <img src="docs/book-yellow-cover.jpg" width="48%">

Photos turned into fields of insect glyphs, using a sketch built on Generative Gestaltung's pixel-mapping examples. The yellow cover is a plastic sleeve over the top of the printed page.

## Text along paths

<img src="docs/title-hoverfly.jpg" width="48%"> <img src="docs/title-masks.jpg" width="48%">
<img src="docs/text-paths-1.jpg" width="48%"> <img src="docs/text-paths-2.jpg" width="48%">

Chapter titles and body text were drawn by hand with the mouse, the letters following the path and growing with its speed. This was part of the design: the layout should feel as if a pollinator had made it, like a bee flying across the page and setting the type as it goes. One of the texts actively follows the neural pathways in a bee's brain. The sketch is in [`text_along_path/`](text_along_path): open it in [Processing](https://processing.org/) and drag to draw (or try Generative Design's original [P_2_3_3_01 in the p5.js editor](https://editor.p5js.org/generative-design/sketches/P_2_3_3_01)); arrow keys change the angle distortion, `s` saves a PNG and `r`/`e` record a PDF.

## Broken-up type

<img src="docs/type-baseline-shift.jpg" width="80%">

<img src="docs/book-text-spread.jpg" width="80%">

Type experiments with basil.js scripts that shift the baseline, skew, resize and re-space words and letters at random. The scripts are in the [Generative Graphic Design](https://github.com/samtreesandbushes/generative-graphic-design) repository.

## Licence and credits

- The sketch in `text_along_path/` is based on [P_2_3_3_01](https://editor.p5js.org/generative-design/sketches/P_2_3_3_01) from *Generative Design* (Bohnacker, Gross, Laub and Lazzeroni), [Apache License 2.0](https://github.com/generative-design/Code-Package-Processing). Sam Rees's changes are [MIT](LICENSE).
- *Non Flowers*: design and graphic layout by Sam Rees; content and production by Thomas Pausz. The images in `docs/` document the book and its making; please ask before reusing them. The book's texts belong to their authors.
- Photo of the yellow cover from [more.re-search.se](https://more.re-search.se/2021/04/non-flowers/); photo of the text spread cropped from Sean Davidson's photo for the [Interspecies Library](https://interspecieslibrary.com/Non-Flowers-1).
