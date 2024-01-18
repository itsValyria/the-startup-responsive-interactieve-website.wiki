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

# 📅 XX-01-2023 | Tab Test



# 📅 XX-01-2023 | Screenreader Test



