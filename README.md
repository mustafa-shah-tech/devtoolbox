# DevToolbox

<p align="center"><img src="favicon.svg" alt="DevToolbox toolbox logo" width="72" /></p>

A clean, minimal, multi-tool website featuring free browser-based utility tools designed for developers and students. Built with HTML, CSS, and vanilla JavaScript. No backend, no build steps.

[Open DevToolbox](https://mustafa-shah-tech.github.io/devtoolbox/)

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=white)

## Tools

- [Word Counter](tools/word-counter.html)
- [Case Converter](tools/case-converter.html)
- [Text Reverser](tools/text-reverser.html)
- [Duplicate Remover](tools/duplicate-remover.html)
- [JSON Formatter](tools/json-formatter.html)
- [Base64 Encode/Decode](tools/base64.html)
- [URL Encoder](tools/url-encoder.html)
- [HTML Entity](tools/html-entity.html)
- [Roman Numeral Converter](tools/roman-numeral.html)
- [Lorem Ipsum Generator](tools/lorem-ipsum.html)
- [Text to Morse Code](tools/morse-code.html)
- [Number to Words](tools/number-to-words.html)
- [Character Frequency Counter](tools/char-frequency.html)
- [Percentage Calculator](tools/percentage-calc.html)
- [Age Calculator](tools/age-calculator.html)

## Run locally

Clone the repository and open `index.html` in your browser. A local static HTTP server is optional; no backend or package installation is required.

## Folder Structure

```
devtoolbox/
├── index.html            # Homepage listing all tools
├── css/
│   ├── style.css         # Global styles, variables, grid
│   └── tool.css          # Specific styles for tool pages
├── js/
│   ├── search.js         # Live search functionality for homepage
│   └── tools/            # Logic for each individual tool
│       ├── word-counter.js
│       ├── ...
├── tools/                # HTML pages for each individual tool
│   ├── word-counter.html
│   ├── ...
└── README.md             # Project documentation
```

## How to add a new tool

1. **Create the HTML File:** 
   Add a new file in `tools/new-tool.html`. You can copy the structure of an existing tool page (like `word-counter.html`). Update the title, meta description, breadcrumb, and tool UI.
2. **Create the JS File:** 
   Add a new script in `js/tools/new-tool.js`. Include your tool's logic here and ensure you link it at the bottom of your `new-tool.html` file.
3. **Add to Homepage:**
   Open `index.html` and add a new `.tool-card` within the appropriate `<section class="category-section">`.
4. **Update "Related Tools" (optional):**
   You can add the new tool to the related tools section of other tool pages as desired.

## Monetization

AdSense placeholders (`<div class="ad-slot">...</div>`) are pre-placed on the homepage and every tool page. Replace the placeholder comment with the actual AdSense script when deploying.

## License

The website is free to use. A separate repository license file was not confirmed; contact the maintainer before redistributing the source.
