# Accessibility test van de website website www.deltasports.nl 

<img width="464" alt="image" src="https://github.com/Patrickkhr/all-human-wcag-audit/assets/143999685/3e3cb3b7-c98d-4f87-b5c8-be174133854e">


##  Problemen
  ### [id] attributes on active, focusable elements are not unique.
* Probleem: De elementen hebben allebei dezelfde id en het element staat er twee keer hetzelfde in.
* Oplossing: de elementen verschillende id's geven.

### Links do not have a discernible name
* Probleem: De links hebben geen text of een description.
* Oplossing: de tekst een aria-label="" te geven dit is ook nog voor screen readers.

--
```html
<a id="brxe-976a36" href="#" class="brxe-div fr-header-bravo__top-link"></a>
<a id="brxe-976a36" href="#" class="brxe-div fr-header-bravo__top-link"></a>
```

## Goede uitkomsten
### Image elements have [alt] attributes
* Elke image heeft een alt text voor als er iets misgaat en de image niet ingeladen kan worden, dan kan je nog steeds de beschrijving lezen. Ook is het ook toegankelijk voor mensen met visuele beperkingen.

### List items li are contained within ul, ol or menu parent elements
* Elke lijst is goed ingedeeld, dit is goed voor de functionaliteit van de website.

### Aria-hidden="true" elements do not contain focusable descendents
* Deze code zorgt ervoor dat als mensen met een screen reader de website bekijken dit interactive element niet word voorgelezen omdat dit element alleen visueel van toepassing is.

