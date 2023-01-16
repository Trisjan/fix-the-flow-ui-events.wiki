Bij het bouwen van de animaties heb ik gebruik gemaakt van CSS en JavaScript.

# JavaScript
In principe heb ik voor elke animatie het zelfde stukje code javascript gebruikt maar dan met andere variabeles.
![image](https://user-images.githubusercontent.com/74552944/212757160-fa1d79fd-f0b5-46ab-a0a6-57abd46473a2.png)

1. Eerst maak je een variabele van de knop waarop je de animatie af wilt laten gaan in de html. Dat doe je doormiddel van `document.querySelector()`. Tussen de haakjes kan je vertellen welk element in de html er bedoelt wordt als je later iets met de variabele wilt doen. In mijn geval is het de tweede (`:nth-of-type(2)`) `<a>` in het html bestand.
2. Nu maak je een `addEventListener()` aan op die variabele. Met een eventlistener kan je in de () een function koppelen aan een user input (in dit geval een click).
3. Als laatst maak je een function. Wat de function in houdt is dat je verteld wat er gebeurt op het moment de click wordt uitgevoerd op de button. Bij mij is dat ik op de tweede `<a>` van mijn html bestand een class toggle op het element met de `.classList.toggle()`. Tussen de () vertel je welke class aan en uit gezet moet worden.

# CSS
In css heb ik de animaties gemaakt. Ik heb overal ook net als in de javascript hetzelfde stukje code gebruikt behalve voor de animaties zelf.

## Button(s)
![image](https://user-images.githubusercontent.com/74552944/212758192-f711cfd1-6c98-4268-b015-a089c1bf3891.png)

De tweede (`:nth-of-type(2)`) `<a>` wordt geselecteerd en daar geef ik allerlei styling aan. Dit heb ik voor elke button gedaan met een animatie.

## Animatie(s)
![image](https://user-images.githubusercontent.com/74552944/212758531-ae1fdd6e-90cd-4f02-9f95-6c582dbca654.png)

In de CSS wordt er een class aangemaakt. Hierin wordt de animatie die in keyframes gemaakt zijn gekoppeld.
* `animation-name: zoom;` de koppeling word gemaakt door de naam van de keyframes te benoemen hier.
* `animation-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55);` De snelheid van de animatie word bepaald. Met cubic-bezier kan je de animatie wat soepeler laten verlopen ipv constant op dezelfde tempo
* `animation-duration: 0.7s;` hierin geef je de duur van de animatie aan.
* `animation-iteration-count: 1;` er wordt verteld hoevaak de animatie afgespeeld moet worden.

![image](https://user-images.githubusercontent.com/74552944/212759319-597fe3d7-5f36-41d4-a8e4-df308f3d37fc.png)

In de keyframes maak je de animatie handmatig. In dit voorbeeld maak ik een zoom dus hij krijgt een grotere scale