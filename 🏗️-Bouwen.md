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

# 📅 14-01-2023 | V2 Scores & Carrousel

Tijdens de check-in met Unc Inc op 11 januari bleek dat zij toch wel van het idee tijdlijn af wilden, daarom ben ik opnieuw begonnen. Ook kwamen zij met een nieuw idee voor mobiel, namelijk een slideshow/carrousel en een number count die gebeurt wanneer de scores in de viewport komen. Het is mij nog niet gelukt om de carrousel meerdere keren terug te laten komen op de website, omdat ze dan allemaal tegelijk gaan. Hier ga ik de komende week aan werken.

### Nummer animatie (optellen)

In de HTML staan de headers, waar de optel animatie in plaatsvindt. In dit geval zoekt de JavaScript code naar de ```akhi``` attribuut. 

```html
 <h2 class="main__scores--blue value" akhi="101" id="corpScore">0</h2>
 <h2 class="main__scores--blue value" akhi="8" id="custSatisfaction">0</h2>
 <h2 class="main__scores--blue  value" akhi="95" id="purpDrivenClients">0</h2>
```

Hier in de roept de function de waarde van de ```data-akhi``` attribuut aan en daardoor tellen de nummers op tot dat exacte nummer.

```js
function countingAnimation(elementId) {
  const counter = document.getElementById(elementId);

  const animate = () => {
      const value = + counter.getAttribute("data-akhi");
      const data = + counter.innerText;
    if(data < value) {
      counter.innerText++;
      setTimeout(animate, 20);
    }else{
      counter.innerText = value;
    }
  }
  
  animate();
}
```

### Uiteindelijk is dit dan het resultaat tot nu toe:

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/67532f34-faa6-4ee4-b469-a635353cea27)
![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/9a6c4ec5-d290-4401-ae80-bd1886e50f0c)


### Bronnen:
https://codepen.io/akhijannat/pen/JjYQgNK <br>
https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_slideshow

# 📅 17-01-2023 | Carrousel afmaken

Vandaag heb ik de carrousels op de website af gemaakt. Door de carrousels speciale classes te geven en deze aan te roepen in de JavaScript is het gelukt om de carrousels los van elkaar te laten werken. Volgende stap, MEDIA QUERIES!

# 📅 18-01-2023 | Media Queries
Vandaag heb ik alle media queries gecode, en ook nog eens goed gekeken naar margins en line height zodat de pagina er nog cleaner uit ziet. Het eindresultaat voor PC is dit geworden:

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/65a51c7f-9abb-48ec-bf97-aadc0fdb83fe)
![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/1bd755f6-b2a1-45d4-8cda-c6d73a58f75b)
![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/d98c1b25-b579-4b16-8622-310e9112a8d0)

Op naar de code review vrijdag!
