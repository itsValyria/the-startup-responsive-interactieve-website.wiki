# 📅 19-01-2023 | User Test

Vandaag doen we in de klas een User Test. Ik heb besloten om de website te testen op mobiel formaat, omdat er op de laptop gewoon letterlijk 0 interactie plaatsvindt.

### Dingen die ik wil testen
* Is het duidelijk waar de website over gaat/bedoeld is?
* Is de carrousel makkelijk te gebruiken?

### Scenario
Als potentiele klant van Unc Inc wil je meer informatie van hun manier van werken, en daarom bezoek je deze pagina. Je leest alle informatie die beschikbaar is.

### Proeftest
Ik heb het geproeftest en dit ging goed. Voor mij ziet het scenario er logisch uit. Echter heb ik natuurlijk zelf de website gebouwd, dus natuurlijk voelt het daarom voor mij logisch aan. De echte User Test moet uitwijzen of de site en het scenario goed zijn!

### User Test
Lisa heeft voor mij de user test gedaan, dit ging eigenlijk zonder problemen. De enige vraag die ze had was of het menu het ook echt deed, maar dat was meer vanuit interesse dan vanuit het scenario. Het menu was geen deel van de opdracht voor de opdrachtgever, wij mochten een dummy maken.

# 📅 18-01-2023 | Lighthouse Test

Vandaag heb ik de eerste lighthouse test gedaan op mijn website, daar kwam de volgende score uit:

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/fab4727f-65ba-43a2-bf40-16be28458c89)

### Bevindingen

Er zijn twee dingen die ik moet verbeteren volgens lighthouse, namelijk de alt attributes bij de logo's en de kleur van de scores.

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/676a4496-86be-402c-99c5-8b76be9fc857)
![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/3be2d208-7112-4817-9ffa-53f186c3d254)


### Aanpassingen

Ik heb in de CSS een media query aangemaakt met ```prefers-contrast: more``` waar de falende kleur aangepast wordt naar een kleur die wel goedgekeurd is door de contrast checker.

```css
@media (prefers-contrast: more) {

  :root {
    --primary--blue-accent: #3A7878;
  }
}
```

Ook heb ik bij de images een alt attribuut toegevoegd of ```aria-hidden: true``` gebruikt als een alt niet nodig was.

```html
  <img class="nav__logo" src="assets/uncinc-202020.png" alt="Unc Inc logo">
  <img class="nav__menu--icon" src="assets/menu-icon.png" aria-hidden="true">
```

### Eindresultaat

Met bovenstaande aanpassing scoort de pagina nu 100 op de lighthouse test! Woop woop!

![image](https://github.com/itsValyria/the-startup-responsive-interactieve-website/assets/76444716/431fed48-e8cc-4af0-9bda-c810bf4195f8)



