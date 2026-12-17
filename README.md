<p align="center">
  <img src="documentation/images/poster.jpg" alt="ஐயை (Aiyai) poster: the joined ai sign, today's separate ை next to the joined form, all 18 consonants, sample words, Thirukkural 688 and five weights" width="720">
</p>

<h1 align="center">ஐயை · Aiyai</h1>

<p align="center">
  ஐகாரம் எழுத்தோடு இணைகிறது.<br>
  A Tamil typeface where the ai sign (ை) joins the letter it belongs to.
</p>

## பற்றி · About

1978 எழுத்துச் சீர்திருத்தத்துக்கு முன், அச்சில் சில எழுத்துகளுடன் ஐகாரக்
குறி இணைந்தே வந்தது. ஐயை அந்த இணைந்த வடிவத்தை 18 மெய்யெழுத்துகளுக்கும்
தருகிறது. வழக்கமான ஒருங்குறித் தமிழில் தானாகவே தோன்றும்; தனி அமைப்பு
எதுவும் வேண்டாம்.

Before the 1978 script reform, Tamil print joined the ai sign to some
letters. Aiyai gives that joined form to all 18 consonants. It shows up on
its own in ordinary Unicode Tamil text, with no special settings.

Five weights: Light, Regular, Medium, Bold and Black.

## நிறுவுதல் · Install

Desktop fonts are in `fonts/ttf/`. Web fonts (WOFF2) are in `fonts/webfonts/`.

- **macOS:** open a `.ttf` file and choose *Install Font*.
- **Windows:** right-click a `.ttf` file and choose *Install*.
- **Linux:** copy the `.ttf` files to `~/.local/share/fonts/` and run `fc-cache -f`.

## இணையத்தில் · Use on the web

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

## உரிமம் · License

விலையில்லா · திறவூற்று எழுத்துரு.

Free and open source under the SIL Open Font License, Version 1.1. See
[OFL.txt](OFL.txt), which keeps Korkai's original copyright notices.

Aiyai is a modified version of **Korkai** by Tamil Font Studio, Roja Muthiah
Research Library and Onemai Foundation. Korkai's licence reserves its name,
so this version has a new name. See [FONTLOG.txt](FONTLOG.txt) for what
changed.

## நன்றி · Credits

- Original design (Korkai): Tamil Font Studio, Roja Muthiah Research Library
  and Onemai Foundation. See [AUTHORS.txt](AUTHORS.txt).
- Joined ai sign: Vithushan Jeyasothy.
