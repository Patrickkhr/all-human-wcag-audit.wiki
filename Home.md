# Accessibility test van de website website www.deltasports.nl 

<img width="464" alt="image" src="https://github.com/Patrickkhr/all-human-wcag-audit/assets/143999685/3e3cb3b7-c98d-4f87-b5c8-be174133854e">


##  Problemen

**[id] attributes on active, focusable elements are not unique.**
* Probleem: De elementen hebben allebei dezelfde id en het element staat er twee keer hetzelfde in.
* Oplossing: de elementen verschillende id's geven.

**Links do not have a discernible name**
 * Probleem: De links hebben geen text of een description.
 * Oplossing: de tekst een aria-label="" te geven, dit is ook nodig voor screen readers.

```html
<a id="brxe-976a36" href="#" class="brxe-div fr-header-bravo__top-link"></a>
<a id="brxe-976a36" href="#" class="brxe-div fr-header-bravo__top-link"></a>
```

## Goede uitkomsten
**Image elements have [alt] attributes**
* Elke image heeft een alt text voor als er iets misgaat en de image niet ingeladen kan worden, dan kan je nog steeds de beschrijving lezen. Ook is het ook toegankelijk voor mensen met visuele beperkingen.

**List items li are contained within ul, ol or menu parent elements**
* Elke lijst is goed ingedeeld, dit is goed voor de functionaliteit van de website.

**Aria-hidden="true" elements do not contain focusable descendents**
* Deze code zorgt ervoor dat als mensen met een screen reader de website bekijken dit interactive element niet word voorgelezen omdat dit element alleen visueel van toepassing is.

# Handmatige accessibility Review 
## Start with the keyboard.
**Zorg ervoor dat er een zichtbare stijl is voor interactieve elementen waarnaar wordt genavigeerd via toetsenbord invoer.**
* Als ik de op de site navigeer met behulp van de tab knop dan zie ik door middel van een blauw vierkant om de tekst waar ik op de site ben.
* De Site heeft een skip button om de nav bar over te slaan en meteen naar de hoofdinhoud tegaan.

**Controleer of de focus volgorde van het toetsenbord overeenkomt met de visuele lay-out.**
* De site navigeert goed over elk element zoals het bedoeld is.

**Verwijder onzichtbare focusseerbare elementen.** 
* Dit is niet van toepassing op deze website.

## Try it with a screen reader.
**Check all images for proper alt text.** 
* Niet alle images hebben een goede description bij de alt tag.

**Check all controls for a label.**
* De menus hebben geen aria-labels.

**The flow of information should make sense.**
* De volgorde van de screen reader was logisch en verliep goed.

## Interactive elements
**Interactive elements, like links and buttons, should be distinguishable from non-interactive elements.**
* De links en knoppen op de website zijn duidelijk door de borders er omheen of er staat een underlining onder de link.

**Similar to the focus requirement, interactive elements like links and buttons require a hover state for mouse users so they know if they are hovering over something clickable.**
* De buttons hebben een hover effect, bij hover word de background van de button geel en de tekst blauw.

## Take advantage of headings and landmarks
**Make proper use of h1-h6 hierarchy.**
* De main van de site begint met een H3 en de section daar onder heeft een H2. De h1-h6 hierarchy is dus niet goed.

**Use landmark elements and roles so users can bypass repetitive content.**
* De site heeft nav, main en sections waar de gebruiker naar toe kan skippen indien nodig.

**Avoid role="application" unless you have prior experience working with it.**
* Ik het kan zelf niet vinden in de code maar ik heb het idee dat het niet word gebruikt op de website.

## Feedback Tom
* Je zou bij de teksten foto’s en stukjes code kunnen toevoegen zodat het duidelijker word.
