## Week 1

Ik ben begonnen met het kiezen van een opdracht. Ik heb gekozen voor de vuurwerkshow. Ik denk dat hier genoeg uitdaging ligt aangezien dit mijn eerste keer is dat ik met animaties ga werken. Ik heb na veel proberen eindelijk een css animatie gemaakt die een beetje lijkt op vuurwerk. Ik heb bij het vuurwerk ook gebruik gemaakt van de ::before selector. *The before selector inserts something before the content of each selected element(s).* Hierdoor krijgt het vuurwerk dat effect van dat het verschuift van rechts naar links wat een cool effect is in mijn ogen.

Verder probeerde ik werkend te krijgen dat er een light en dark mode thema in mijn website zit. Dit is nog niet helemaal gelukt omdat ik er niet helemaal uitkwam met de visiblity en het werken met custom properties die trouwens ook helemaal nieuw zijn voor mij. Ik ben er trots op hoe ik gebruik heb gemaakt van custos properties (S/O naar Sanne voor de tip trouwens!)

## Voorbeeldje van mijn gebruik van custom properties 
Ik heb hier 12 verschillende articles die allemaal een andere kant op moeten en allemaal anders geroteerd moeten worden. Ik kan bij elke individuele article het sommetje neerzetten om deze berekening te doen. Dit is natuurlijk allemaal veel makkelijker te maken doormiddel van custom properties. 

Wat ik dus gedaan heb is:
```css
section:not(:last-child) > article {
	transform: rotate(Calc(30deg*var(--index)))translateY(-15px);
}
```
Zoals je kunt zien heb ik een custom property genaamd index aangemaakt. Deze index staat gelijk aan het aantal keer wat ik de graden doe om zo een perfecte cirkel te maken. Dit ziet er dan zo uit voor elk article: 
```css
section:not(:last-child) > article:nth-child(1) {
	--index: 0;
}

section:not(:last-child) > article:nth-child(2) {
	--index: 1;
}

section:not(:last-child) > article:nth-child(3) {
	--index: 2;
}
```
Een stuk cleaner :)
## Week 2

Ik ben verder gegaan met waar ik vorige week met vast zat: De light and dark thema modus. Het is mij uiteindelijk gelukt doormiddel van een checkbox met input:checked dat de background van de website veranderd. Dit uitzoeken van hoe je iets kan laten doen na het aanvinken van een checkbox zonder javascript was nog wel een dingetje maar ik ben blij dat het gelukt is.
```css
input[type="checkbox"]:nth-of-type(2):checked ~ main p {
	animation: laterAarde 1s forwards;
	animation-delay: 5s;
  }
```

Ook is het mij gelukt dat de website zich aanpast aan de thema voorkeur van de gebruiker. Dit is gelukt doormiddel van: media (prefers-color-scheme: light). Hier ben ik persoonlijk heel erg trots op omdat ik dit een gave feature vind die je op normale websites ook zou kunnen implementeren.

```css
background-color: var(--background-color);
```
```css
@media (prefers-color-scheme: light) {
	main {
	  --background-color: #c8cac9;
	}
  
	p:first-of-type {
	  --visibility: visible;
	}
  
	p:last-of-type {
	  --visibility: hidden;
	}
  }
  
  @media (prefers-color-scheme: dark) {
	main {
	  --background-color: #323846;
	}
  
	p:first-of-type {
	  --visibility: hidden;
	}
  
	p:last-of-type {
	  --visibility: visible;
	}
  }
  ```

Ook heb ik een leuke hidden feature toegevoegd. Ik heb een extra checkbox gemaakt en wanneer daar op geklikt wordt komt er een soort atoombom naar beneden en die explodeerd op weergaloze wijze. Hier heb ik gebruik moeten maken van veel verschillende soorten animaties, zoals het aanpassen van de box shadow of het translate en rotaten van een object. Ook heb ik voor het figuur van de atoombom clip-path gebruikt.

Verder ben ik begonnen met een ander soort vuurwerk maken zodat ik verschillende technieken onder de knie kan krijgen van animaties. Dit ging nog niet helemaal lekker dus hier ga ik volgende week mee verder.

## Week 3
<img width="1297" alt="Schermafbeelding 2022-03-09 om 15 45 08" src="https://user-images.githubusercontent.com/70572501/157465017-600f5b13-4161-4b33-a725-6ff4766bee51.png">

Ik ben begonnen met het maken van buttons die eruit zien als detonators. Dit heb ik gedaan met clip-path. Ook heb ik er animaties aan toegevoegd om te er wat meer interactie aan te geven. Verder heb ik mijn vuurwerk afgemaakt die op een andere manier werkt. Dit was nog wel even uitzoeken maar uiteindelijk is het mij gelukt met custom properties.

## Week 4

Ik ben niet helemaal tevreden mede manier waarop de knoppen eruit zien. Dit kreeg ik ook als feedback. Wat ik wil gaan doen is wat meer detail geven aan de knoppen zodat ze er wat meer uitspringen. Ik heb ervoor gekozen om een Minecraft lever na te maken in 2d.

<img width="137" alt="Schermafbeelding 2022-03-09 om 11 44 09" src="https://user-images.githubusercontent.com/70572501/157426201-efebd1f0-aa01-4c3b-a07a-e02f6b6e38f3.png">

Dit is het voorbeeld wat ik na probeerde te maken en hier ben ik mee gekomen:

<img width="122" alt="Schermafbeelding 2022-03-09 om 11 44 42" src="https://user-images.githubusercontent.com/70572501/157426291-86f5a0c3-bd6b-417f-8bfe-c735fc22edd0.png">

Ik heb hierna even met Sanne gezetten wat ik kon verbeteren en ik heb er nu 1 div van gemaakt met een ::before en conic gradiënt gebruikt. Dit is het eind resultaat nu.

<img width="135" alt="Schermafbeelding 2022-03-09 om 13 54 23" src="https://user-images.githubusercontent.com/70572501/157445656-41dc5034-a571-4084-9b4a-82fc0df23755.png">

Ook heb ik nog wat meer aan de details gewerkt. De pijlen van de vuurpijl waren tot nu toe alleen nog maar puntjes. Ik heb ze veranderd naar vuurpijltjes met clip path en een gradiënt. Ik heb ook een gradiënt toegevoegd op de achtergrond en het gras en als laatste heb ik wolkjes toegevoegd die infinite door animeren.

### Reflectie leerproces

Als ik kijk naar hoeveel ik wel niet in vier weken geleerd heb ben ik zeer tevreden. Ik heb voor deze tijd oprecht nog nooit met enige vorm van animaties gewerkt. Wat ik bijvoorbeeld leuk vond is dat ik in week 2 bij Web Apps from Scratch animaties op de website begon toe te voegen die ik in week 1 bij CSS geleerd had. Ook was het gebruik van custom properties voor mij nieuw en heb ik echt ingezien hoe handig custom properties wel niet kunnen zijn.

Ik ben ook van mening dat deze manier van leren echt super fijn voor mij is. Je leert een paar begrippen en kan gelijk zelf aan de slag waardoor je het beter op kan slaan. Ik vind t super tof om deze nieuwe onderwerpen geleerd te hebben en ik kan sowieso aan de slag met deze nieuwe geleerde kennis :).



