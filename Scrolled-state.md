De huidige HvanA website heeft een feature waarin als je scrolled de navbar van kleur wijzigt. Dit wil ik ook toepassen voor op mijn pagina en hiervoor kan je de scrolled state voor gebruiken.

# Scrolled state

De **.scrolled class** wordt gebruikt om de styling van een element dynamisch aan te passen wanneer een gebruiker door de pagina scrollt. Deze class wordt meestal met JavaScript toegevoegd zodra een bepaalde scrollpositie is bereikt.

## Voorbeeld

CSS

<img width="652" height="200" alt="image" src="https://github.com/user-attachments/assets/03b95302-1804-444a-9375-7dfac89848a5" />

JavaScript

<img width="616" height="161" alt="image" src="https://github.com/user-attachments/assets/dbbcf257-9567-4cc2-936f-86b60776574a" />


## Werking

Wanneer de .scrolled class actief is:

- De header krijgt een vaste achtergrondkleur.
- Links en iconen veranderen van kleur.

## Toepassing

Deze techniek wordt vaak gebruikt bij sticky navigaties en headers die bovenop een hero-afbeelding liggen. Zolang de gebruiker bovenaan de pagina staat, kan de header transparant zijn. Zodra er wordt gescrold, krijgt de header een duidelijke achtergrond en aangepaste tekstkleuren.

## Bronnen

- https://developer.mozilla.org/en-US/docs/Web/API/Element/scroll_event
