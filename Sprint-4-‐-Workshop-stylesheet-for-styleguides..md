# Samenvatting van Workshop Stylesheet for styleguide

In deze workshop hebben wij geleerd hoe verschillende websites hun classes en custom properties noemen. Deze test heb ik samen met mijn klasgenoot gedaan op 3 verschillende websites om te kijken wat zij overeen hebben betreft class namen voor buttons of h1.

(Zie voorbeeld)

<img width="380" height="263" alt="image" src="https://github.com/user-attachments/assets/3f3eec43-28a6-49f0-83c9-8ab466267a55" />

Ik heb ook in mijn learning journal geexperimenteerd met custom properties die een **HSL*** gebruiken voor kleur. **HSL*** is een schaal van 0 - 360 waarin je kunt bepalen welke kleur je precies wilt hebben. Met deze schaal kun je ook de "lightness" en de "saturation" bepalen.

_*HSL staat voor **Hue** (tint), **Saturation** (verzadiging) en **Lightness** (lichtsterkte)._

<img width="216" height="211" alt="image" src="https://github.com/user-attachments/assets/205ab38d-5eae-424a-9172-7c0efec89e7e" />


# Checkout

## Schrijf drie dingen op die je vandaag hebt geleerd over CSS

1. CSS Cascade

Dat houdt dus in dat je code wordt gelezen op basis van een algorithme. Dus het gaat van boven naar beneden.

2. CSS Specificity
 
Zijn de waardes die een CSS element heeft. Voorbeeld hiervan is dus een normale element (body { background-color: white;}) heeft de waarde: 0,0,0,1 en die wordt overwrite door een ID die de waarde 0,1,0,0.

3. Custom properties

Custom property is een variabel die je een bepaalde waarde kunt geven. Voorbeeld: --primary-color: green; <- Hiermee heb je dus een variabel aangemaakt met de waarde green, stel dat je in de toekomst deze wilt aanpassen dan hoef je dat alleen hier aan te passen.

## CSS Cascade en CSS Specificity tekening (Visual thinking)

(Schets tekenen waarin code van boven naar beneden iets leest en overwrite of niet)
(Schets tekenen waarin de 4 elementen waardes hebben.)

## Schrijf op in welke nieuwe CSS feature jij je wilt verdiepen.

Ik wil meer mobile first gaan werken, zodat ik in de toekomst de @media query beter begrijp. Mijn opdrachtgever wilt namelijk een website hebben die gebruikersvriendelijk is voor mobiel, dus om dan mobile first te werken zou hier handig voor zijn.

Ook hoe ik te werk moet gaan met Light en Dark mode, ik heb nog niet onderzocht hoe ik dit makkelijk in code moet brengen. Als ik er nu een idee voor moet hebben; denk ik dat je twee van dezelfde files moet hebben en zodra je op een "dark" of "light" mode drukt dan verander je van file?