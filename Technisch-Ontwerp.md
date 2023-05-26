# Technical Design - ACCESS DENIED
## Architecture
Voor het originele concept van de game zouden 2 vr-headsets de game runnen en met elkaar praten over een netwerk voor het multiplayer aspect. Daarvoor hebben we onderzoek gedaan naar verschillende netwerk oplossingen. Er is gekeken naar oplossingen zoals Mirror, Photon Fusion, Netcode for GameObjects + Relay en Photon Pun 2. Er is uiteindelijk gekozen voor Fish-Net. Er is voor Fish-Net gekozen omdat het een betrouwbare, Makkelijk te gebruiken en flexibele peer-to-peer instantie op kan zetten en daarnaast ook gratis is. Precies het gene wat past binnen ons originele ontwerp. Na feedback van de klant stapte we echter weg van vr-headsets en veranderde ons plan naar een game waarbij meerdere spelers tegelijk elkaar konden vinden en potjes van onze game te spelen. Dit was echter niet meer haalbaaar met Fish-Net. Daarom is later overgestapt naar Unity's Lobby voor het lobby gedeelte en Netcode for GameObjects + Unity's Relay. Deze keuze is gemaakt omdat Lobby een vertrouwde service bied die ons makkelijk in staat stelt een lobby systeem op te zetten. Ook kan deze service voor enige tijd gebruit worden per maand zonder er voor te hoeven betalen. De keuze voor Netcode en Relay werdt vooral gemaakt door de eenvoudige intergratie die het heeft met Lobby. Ook deze service kan voor enige tijd gebruikt worden zonder er voor te hoeven betalen. 

De game volgt een op componenten gebaseerde architectuur binnen de Unity-game-engine. De belangrijkste componenten en technologieën die bij de ontwikkeling van het spel zijn gebruikt, zijn onder meer:

### Spelobjecten en -componenten

- **Speler:** Vertegenwoordigt het personage van de speler in het spel.
- **Vragenbeheerder:** Behandelt het genereren en presenteren van waar of onwaar vragen.
- **E-mailbeheer:** beheert de virtuele inbox, e-mailinhoud en acties (e-mails doorsturen of verwijderen).
- **Score Manager:** Houdt de score van de speler bij en werkt deze bij op basis van correcte antwoorden en succesvol e-mailbeheer.
- **Timer:** beheert de afteltimer voor het spel.
- **UI Manager:** Beheert de elementen van de gebruikersinterface en geeft feedback over de acties van spelers en de voortgang van het spel.

### Scripting en codeorganisatie

- **C#-scripts:** gebruikt voor spellogica, invoerverwerking en communicatie tussen componenten.
- **Scriptbare objecten:** gebruikt om spelgegevens op te slaan en te beheren, zoals vragenbanken, e-mailinhoud en gevolgen.
- **Scènebeheer:** Wordt gebruikt om verschillende gameschermen te beheren, zoals het hoofdmenu, gameplay en game-over-schermen.
- **Unity-evenementen:** gebruikt voor communicatie tussen componenten en het activeren van specifieke acties op basis van spelerinvoer of spelgebeurtenissen.

## Ontwikkelomgeving en tools

- **Unity Game Engine:** Versie [2022.2.6f1]
- **C# IDE:** Visual Studio-code
- **JSON IDE:** Visual Studio-code
- **Versiebeheer:** Git (GitHub)