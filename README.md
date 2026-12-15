<p align="center">
  <img src="documentation/images/logo.png" alt="Aiyai logo: the word ஐயை" width="160">
</p>

# Aiyai (ஐயை)

1978-க்கு முந்தைய இணைந்த ஐகாரக் குறியுடன் கூடிய தமிழ் எழுத்துரு.

Aiyai is an open-source Tamil font that brings back the joined
ai vowel sign (ை) used in Tamil print before the 1978 script reform. The
joined form is applied to all 18 Tamil consonants and is on by default, so
ordinary Unicode Tamil text shows it with no extra settings.

The font is a modified version of **Korkai** by Tamil Font Studio, Roja
Muthiah Research Library and Onemai Foundation, released under the SIL Open
Font License 1.1. Korkai's licence reserves its name, so this version is
published under a new name.

![Aiyai specimen: all 18 consonants with the joined ai sign, கை in five weights, and sample words](documentation/images/preview.png)

## Weights

| Style   | File                          | Weight class |
|---------|-------------------------------|--------------|
| Light   | `Aiyai-Light.ttf`   | 100          |
| Regular | `Aiyai-Regular.ttf` | 300          |
| Medium  | `Aiyai-Medium.ttf`  | 500          |
| Bold    | `Aiyai-Bold.ttf`    | 700          |
| Black   | `Aiyai-Black.ttf`   | 900          |

Desktop fonts are in `fonts/ttf/`. Web fonts (WOFF2) are in `fonts/webfonts/`.

## Install

- **macOS:** open a `.ttf` file and choose *Install Font*.
- **Windows:** right-click a `.ttf` file and choose *Install*.
- **Linux:** copy the `.ttf` files to `~/.local/share/fonts/` and run `fc-cache -f`.

## Use on the web

```css
@font-face {
  font-family: "Aiyai";
  src: url("fonts/webfonts/Aiyai-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Aiyai", sans-serif;
}
```

A simple specimen page is in `documentation/specimen.html`.

## What changed from Korkai

See [FONTLOG.txt](FONTLOG.txt).

## Roadmap

- Prepare the font for a Google Fonts submission.
- Explore further historical vowel-sign forms.

## License

This font is licensed under the SIL Open Font License, Version 1.1. See
[OFL.txt](OFL.txt). The original copyright notices of Korkai are kept in
that file.

## Credits

- Original design (Korkai): Tamil Font Studio, Roja Muthiah Research Library
  and Onemai Foundation. See [AUTHORS.txt](AUTHORS.txt).
- Joined ai sign modifications: Vithushan Jeyasothy.
