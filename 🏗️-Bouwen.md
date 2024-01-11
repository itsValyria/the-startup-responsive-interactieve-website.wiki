# 📅 09-01-2023 | Basis

Vandaag ben ik begonnen bij de basis en heb ik de fonts, kleuren en media queries geïmporteerd.

### Font import
```css
@font-face {
  font-family: 'GilroyExtraBold';
  src: url('./fonts/Gilroy-ExtraBold.ttf') format('truetype');
}

@font-face {
  font-family: 'MuseoSans';
  src: url('./fonts/MuseoSans.otf') format('opentype');
}
```

### Custom properties
```css
:root {
  --base--black: #202020;
  --base--grey-19: #4A4A4A;
  --base--grey-62: #AAAAAA;
  --base--grey-97: #F8F8F8;
  --base--white: #ffffff;

  --primary--yellow-accent: #E0B31E;
  --primary--orange-accent: #E09B44;
  --primary--blue-accent: #74C9C3;
  --primary--green-accent: #7ABA4A;
  
  --primary--yellow-background: #FCF7E8;
  --primary--orange-background: #FCF5EC;
  --primary--blue-background: #F1FAF9;
  --primary--green-background: #F2F8ED;
}
```

### Media Queries
```css
/* XS */

@media screen and (max-width: 575px) {

}

/* S */

@media screen and (min-width: 576px) and (max-width: 767px) {
  
}

/* M */

@media screen and (min-width: 768px) and (max-width: 1199px) {
  
}

/* L */

@media screen and (min-width: 1200px) and (max-width: 1559px) {
  
}

/* XL */

@media screen and (min-width: 1560px) {
  
}
```

# 📅 10-01-2023 | V1 Tijdlijn concept

Vandaag heb ik een eerste versie van de website gebouwd volgens het tijdlijn idee. Deze is alleen nog repsonsive op mobiel.

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/41fc67d2-a163-48fa-9da7-b90a81db5a1b)
