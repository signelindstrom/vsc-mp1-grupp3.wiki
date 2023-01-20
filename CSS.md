# Färgvariabler

### Allmänt

_Hoverfärg (till navigationslänkar):_
**--hoverGrey: hsl(230, 20%, 70%);**

### Light mode

_Bakgrundsfärg:_
**--bgColorLightMode: hsl(186, 67%, 91%);**

_Textfärg:_
**--txtColorLightMode: hsl(195, 8%, 9%);**

_Färg till header, footer och inforutor:_
**--bgColorHeadFoot: hsl(187, 68%, 95%);**

_Färg till sidonavigationen:_
**--bgColorSideNav: hsl(0, 0%, 100%, 0.8);**

### Dark mode

_Bakgrundsfärg:_
**--bgColorDarkMode: hsl(217, 33%, 16%);**

_Textfärg:_
**--txtColorDarkMode: hsl(196, 27%, 92%);**

_Färg till header, footer och inforutor:_
**--bgColorHeadFootDarkMode: hsl(217, 33%, 8%);**

_Färg till sidonavigationen:_
**--bgColorSideNavDarkMode: hsl(217, 33%, 8%, 0.8);**

# CSS-struktur
**Style.css används på samtliga html-filer**

## Display
Vi har endast använt flex istället för grid-layouts. Detta gör att sidan får ett bättre flow. Utgångspunkten har varit att hålla det enkelt genom att ha en välstrukturerad HTML där innehållet ligger där det ska ligga i flödet, för att inte behöva hårdkoda var allt ska vara och därmed riskera att sidan inte blir lika responsiv automatiskt. 

## Media queries
Hemsidan är designad och kodad efter mobile-first principen. Allt innehåll lägger sig i kolumner som default.

## Breakpoints
Vi har ett breakpoint på **@media screen and (min-width: 600px)** .
Innehållet ändras och tar upp två kolumner.
Vi har valt den här breakpointen därför att det är då navigationsmenyn till höger inte krockar med rubriken till vänster. 

## Dark-mode
Vi har använt oss av **@media (prefers-color-scheme: dark)** för att känna av om användaren använder dark-mode på sitt operativsystem. Om användaren använder dark-mode så ändras alla variabler med färger anpassade till light-mode till färger anpassade till dark-mode. Dessa finns i grafisk design/UX-delen av wikin.

Vi har även en media query för att ändra färgerna för dark-mode på större skärmar: **@media (prefers-color-scheme: dark) and (min-width: 600px)**.

# Responsivitet 
Med några få undantag har vi använt oss av relativa mått som em, rem, % och viewport width. På det sättet blir sidan responsiv, följsam och enhetlig på så många skärmstorlekar som möjligt. 
