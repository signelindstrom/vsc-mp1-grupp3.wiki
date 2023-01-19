# Färgvariabler
**--hoverGrey: hsl(230, 20%, 70%);**

**--bgColorLightMode: hsl(186, 67%, 91%);**

**--txtColorLightMode: hsl(195, 8%, 9%);**

**--bgColorDarkMode: hsl(217, 33%, 16%);**

**--txtColorDarkMode: hsl(196, 27%, 92%);**

**--bgColorHeadFoot: hsl(187, 68%, 95%);**

**--bgColorSideNav: hsl(0, 0%, 100%, 0.8);**

**--bgColorHeadFootDarkMode: hsl(217, 33%, 8%);**

**--bgColorSideNavDarkMode: hsl(217, 33%, 8%, 0.8);**

# CSS-struktur
**Style.css används på samtliga html-filer**

## Display
Vi har endast använt flex istället för grid-layouts. Detta gör att sidan får ett bättre flow. 

# Media queries
Hemsidan är designad och kodad efter mobile-first principen. Allt innehåll lägger sig i kolumner som defualt.

## Breakpoints
Vi har ett breakpoint på **@media screen and (min-width: 600px)** .
Innehållet ändras och tar upp två kolumner.

## Dark-mode
Vi har använt oss av **@media (prefers-color-scheme: dark)** för att känna av om användaren använder dark-mode på sitt operativsystem. Om användaren använder dark-mode så ändras alla variabler med färger anpassade till light-mode till färger anpassade till dark-mode.

Vi har även en media query för att ändra färgerna för dark-mode på större skärmar **@media (prefers-color-scheme: dark) and (min-width: 600px)**.


