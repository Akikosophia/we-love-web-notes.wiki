
###  Student Anna kyra

### HTML

Ze heeft in haar pagina copyright vermeld dat is iets wat ik zelf nog niet heb gedaan.

Ik zie dat ze in haar article geen naamgeving heeft toegepast in haar classes. [Voorbeeld](https://github.com/Anna-Kyra/the-client-website/blob/9b25984ed47f58d8f830aaa8e8f48b147b932fbe/index.html#L104-L127)

### CSS

Ze heeft in haar CSS psuedo element ::after en ::before gebruikt. 

Wat zijn pseudo-elementen?
* Een CSS-pseudo-element wordt gebruikt om bepaalde delen van een element op te maken.

Het kan bijvoorbeeld worden gebruikt om:

* Stijl de eerste letter of regel van een element
* Voeg inhoud in vóór (before) of na (after) de inhoud van een element

Wat houden de dubbele punten in?
* De dubbele dubbele punten ( ::) worden gebruikt voor pseudo-elementen. 
* De enkele dubbele punten (:) worden gebruikt voor psuedo-classes.

::after in CSS een psuedo element dat het laatste kind is van het geselecteerde element. 
* Het wordt vaak gebruikt om cosmetische inhoud toe te voegen aan een element met de content eigenschap.
* Het is standaard inline.

::before is een psuedo element dat het eerste kind is van het geselecteerde element. 
* Het wordt vaak gebruikt om cosmetische inhoud toe te voegen aan een element met de content eigenschap. 
* Het is standaard inline.

### Voorbeeld
<img width="772" alt="Scherm­afbeelding 2023-11-26 om 22 20 33" src="https://github.com/Akikosophia/we-love-web-notes/assets/144008863/bdd3b90f-d7a8-4068-9cb2-ea9583e9e8cb">

Ze de scrollbar-gutter gebruikt wat er voor zorgt dat je een scroll bar hebt in je pagina.

Hier word ruimte voor de schuifbalk gereserveerd

### Voorbeeld
<img width="792" alt="Scherm­afbeelding 2023-11-27 om 11 03 12" src="https://github.com/Akikosophia/we-love-web-notes/assets/144008863/bb450604-28b2-4ad0-a38e-7ca7c3fa0a6c">

Wat doet een scrollbar-gutter?
* in CSS biedt flexibiliteit om te bepalen hoe de ruimte die de browser gebruikt om een ​​schuifbalk weer te geven die interageert met de inhoud op het scherm.
* De specificatie beschrijft het als “ruimte reserveren voor de schuifbalk”. 

Het mooie hiervan is dat we er nu voor kunnen zorgen dat:

* De inhoud wordt niet opnieuw geplaatst, afhankelijk van of er een schuifbalk is of niet
* Er is een consistente ervaring voor gebruikers, ongeacht of ze overlay-schuifbalken hebben of niet.

### Documentatie (Wiki)

In haar wiki heeft ze volgorde aangehouden, ook de bronnen vermeld van de opdrachtgever. Alleen zie ik ook andere losse opdrachten in de wiki staan dat zou ik veranderen en bij de andere opdrachten plaatsen zodat duidelijk is dat het bij elkaar hoort.
Bij de feedback van de living style guide word eigenlijk issues bedoeld dit zou aangepast kunnen
worden naar issues zodat er een beter onderscheid is van de feedback van de opdrachtgever.


### Wat heb ik hier van geleerd en welke dingen voeg ik toe aan mijn eigen werk?
* Ik weet nu wat een psuedo elementen psuedo class is en waarvoor het gebruikt word.
* Ik weet nu wat een scrollbar gutter is en wat het doet.
* Ik heb ingezien dat als je werk goed documenteert zodat het voor een ander makkelijker is om te lezen (dat zou ik niet zo snel hebben gemerkt als ik deze opdracht niet had hoeven doen)

### Bronnen

* https://developer.mozilla.org/en-US/docs/Web/CSS/::after
* https://www.w3schools.com/css/css_pseudo_elements.asp
* https://developer.mozilla.org/en-US/docs/Web/CSS/::after
* https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-gutter
* https://css-tricks.com/almanac/properties/s/scrollbar-gutter/

### Student Gita

### HTML

In de img staat een alt atribute alleen die is nog niet ingevuld [Voorbeeld](https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/index.html#L62)

De html image eigenschap alt biedt reservetekst (alternatieve tekst) die wordt weergegeven wanneer de afbeelding die door het img element is opgegeven, niet is geladen.

Misschien wel de belangrijkste reden om de alteigenschap te gebruiken is het ondersteunen van de toegankelijkheid, aangezien de alt tekst kan worden gebruikt door schermlezers en andere ondersteunende technologieën om mensen met een handicap te helpen volledig gebruik te maken van uw inhoud. Het wordt voorgelezen of naar een braille-uitvoerapparaat gestuurd, bijvoorbeeld ter ondersteuning van blinde of slechtziende gebruikers.

### CSS

Ze heeft in haar CSS comments omschreven 

In de :root kunnen de kleuren wat duidelijk aangeven worden wat bijvoorbeeld primary en secundaire kleuren zijn [Voorbeeld](https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/styles/styles.css#L1-L25)
maar wel uitgebreid var properties gebruikt.

<img width="791" alt="Scherm­afbeelding 2023-11-27 om 11 54 40" src="https://github.com/Akikosophia/we-love-web-notes/assets/144008863/7c18ba2f-cb20-479f-b5b2-191881fa2513">

Waarvoor gebruik je custom properties?
* Complexe websites bevatten zeer grote hoeveelheden CSS, en dit resulteert vaak in veel herhaalde CSS-waarden. 
* Het is bijvoorbeeld gebruikelijk dat dezelfde kleur op honderden verschillende plaatsen in stylesheets wordt gebruikt. 
* Het wijzigen van een kleur die op veel plaatsen wordt gedupliceerd, vereist zoeken en vervangen in alle regels en CSS-bestanden. (dat kost veel tijd)

Wat zijn de voordelen van custom properties?
* Met aangepaste eigenschappen kan een waarde op één plaats worden gedefinieerd en vervolgens op meerdere andere plaatsen worden verwezen, zodat er gemakkelijker mee kan worden gewerkt.
*  Een ander voordeel is de leesbaarheid en semantiek. 
* Het is bijvoorbeeld --main-text-colorgemakkelijker te begrijpen dan de hexadecimale kleur #00ff00, vooral als de kleur in verschillende contexten wordt gebruikt.

[Voorbeeld](https://github.com/Akikosophia/look-and-feel-corporate-identity/blob/7af98fb95c691565c60e6f4eff35029ecb038355/style.css#L7-L9) van mijn code

In de media queries is hier [Voorbeeld](https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/styles/styles.css#L511) max width gebruikt alleen voor de andere media queries
is er min-width gebruikt.[Voorbeeld](https://github.com/gitazeinstra/the-client-website/blob/6dc18215419ce7b0f8ec8c5f91b666d0b6910cff/styles/styles.css#L533)

[Voorbeeld](https://github.com/Akikosophia/look-and-feel-corporate-identity/blob/33486c95770fb93c1b6e8712d95b3795e4d16790/style.css#L168-L258) van mijn code.
Ik heb alleen min-width gebruikt omdat ik mobile first heb gewerkt

### Documentatie (wiki)

In de wiki op de home page staat de volgorde goed aangegeven ook leuk met emoji's alleen als ik op de sidebar druk dan klopt alleen de volgorde niet meer. Ik zie ook dat er filmpjes in staan dat is iets wat ik niet heb dat kan wel een leuke toevoeging zijn.

### Bronnen
* https://developer.mozilla.org/en-US/docs/Web/CSS/var
* https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/alt
* https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties

### Wat heb ik hier van geleerd en welke dingen voeg ik toe aan mijn eigen werk?
* Ik zie ook dat er filmpjes in staan in de wiki dat is iets wat ik niet heb dat kan wel een leuke toevoeging zijn om duidelijk te laten zien wat ik heb gemaakt
* Ik heb geleerd dat ik custom properties nog uitgebreider kan maken

### Student Inez

### HTML

Ze heeft in haar article nog geen naamgeving in haar class [Voorbeeld](https://github.com/Einanas/the-client-website/blob/e0ada624aa0d105dc62406255af02829adb66a10/about.html#L41)

Er worden veel br gebruikt [Voorbeeld](https://github.com/Einanas/the-client-website/blob/e0ada624aa0d105dc62406255af02829adb66a10/about.html#L28-L32)

Wat doet een br element?
* Het creëren van een regeleinde in een tekstblok. 
* Als zodanig heeft het geen eigen afmetingen of visuele output. 
* Je kunt er heel weinig aan doen om het te stylen.

Waar gebruik je het br element voor?
* Het is handig voor het schrijven van een gedicht of een toespraak, waarbij de verdeling van de regels belangrijk is.

Nadelen van br element?
* Je kunt zelf een margin br element instellen om de afstand tussen de tekstregels in het blok te vergroten, maar dit is een slechte gewoonte: je moet de line-height eigenschap gebruiken die voor dat doel is ontworpen.
* Het is niet toegankelijk voor screenreaders.

Ik zie dat de gesloten html tag er twee keer in staat [Voorbeeld](https://github.com/Einanas/the-client-website/blob/e0ada624aa0d105dc62406255af02829adb66a10/about.html#L2)

### CSS

Wat is een checkbox?
* checkbox worden standaard weergegeven als vakjes die worden aangevinkt wanneer ze worden geactiveerd, zoals je zou kunnen zien in een officieel papieren overheidsformulier. 
* Het exacte uiterlijk is afhankelijk van de configuratie van het besturingssysteem waaronder de browser draait. Over het algemeen is dit een vierkant, maar het kan afgeronde hoeken hebben. 
* Met een selectievakje kunt u afzonderlijke waarden selecteren voor indiening in een formulier (of niet).

De CSS Pseudo-classes selector vertegenwoordigt elk radio- ( ), checkbox- ( ) of optie- element ( in a ) dat is aangevinkt of naar een status is geschakeld.:checked

Voorbeeld
<img width="539" alt="Scherm­afbeelding 2023-11-27 om 19 28 33" src="https://github.com/Akikosophia/we-love-web-notes/assets/144008863/f08e4368-09f5-46fd-b678-72a3d6d8d358">

### Documentatie (wiki)

In de wiki staat alleen analyseren van def - livecycle dit kan wat uitgebreider worden door de andere erbij toe te voegen

Zie hier voorbeeld [Mijn wiki](https://github.com/Akikosophia/the-client-website/wiki)

### Bronnen 
* https://developer.mozilla.org/en-US/docs/Web/HTML/Element/br
* https://www.w3schools.com/tags/tag_br.asp
* https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox
* https://developer.mozilla.org/en-US/docs/Web/CSS/:checked

### Wat heb ik hier van geleerd en welke dingen voeg ik toe aan mijn eigen werk?
* Ik heb geleerd wat een checkbox is en wat het doet
* Ik heb geleerd wat een br element doet en waarvoor het bedoeld is

