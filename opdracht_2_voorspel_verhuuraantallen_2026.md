# Opdracht 2: Voorspel verhuuraantallen

## Inhoud

1. [Inleiding](#1-inleiding)
2. [Data](#2-data)
3. [Opdrachtbeschrijving](#3-opdrachtbeschrijving)
   - [Vereisten notebook](#vereisten-notebook)
   - [Andere vereisten](#andere-vereisten)
   - [Opdracht 1: Exploratieve Data Analyse](#opdracht-1-exploratieve-data-analyse)
   - [Opdracht 2: Time series feature engineering](#opdracht-2-time-series-feature-engineering)
   - [Opdracht 3: Modelleren](#opdracht-3-modelleren)
   - [Opdracht 3: Bevindingen](#opdracht-3-bevindingen)
   - [Opdracht 4: Conclusie en aanbevelingen](#opdracht-4-conclusie-en-aanbevelingen)
4. [Bijlage 1: Bronvermelding en regels gebruik Generative AI (GAI)](#bijlage-1-bronvermelding-en-regels-gebruik-generative-ai-gai)

---

## 1. Inleiding

Je werkt als junior data scientist bij CityBike, een bedrijf dat fietsen verhuurt op verschillende locaties in een grote stad. Klanten kunnen op ieder moment van de dag een fiets huren voor bijvoorbeeld woon-werkverkeer, een bezoek aan de stad of recreatief gebruik.

Voor CityBike is het belangrijk om goed te kunnen voorspellen hoeveel fietsen er op ieder moment nodig zijn. Wanneer er te weinig fietsen beschikbaar zijn, kunnen klanten geen fiets huren. Wanneer er juist te veel fietsen op één locatie staan, worden de beschikbare fietsen en stallingsplaatsen niet efficiënt gebruikt.

Jij en je team krijgen de opdracht om historische gegevens over het gebruik van de fietsverhuurservice te analyseren en een machine-learningmodel te ontwikkelen.

**Jullie opdracht:** voorspel op basis van de beschikbare gegevens hoeveel fietsen er per uur zullen worden verhuurd.

Als junior data scientists doorlopen jullie daarbij verschillende stappen van het data-scienceproces. Jullie onderzoeken de data, zoeken naar relevante patronen, bereiden de gegevens voor op modellering en vergelijken verschillende modellen om uiteindelijk een zo goed mogelijke voorspelling te maken.

Het uiteindelijke doel is om CityBike te helpen de vraag naar fietsen beter te voorspellen, zodat het bedrijf zijn fietsen efficiënter kan verdelen en klanten zo vaak mogelijk een fiets beschikbaar hebben wanneer zij die nodig hebben.

---

## 2. Data

### `train.csv`

Hierin vind je in de targetkolom `cnt` informatie over het aantal stuks dat per uur is verhuurd. Daarnaast vind je de volgende kolommen:

- `date_hour`: informatie over de periode van **1-1-2011 t/m 30-11-2012**.
- `holiday`: vakantiedag of feestdag.
- `weathersit`: weersituatie:
  1. helder, licht bewolkt, deels bewolkt;
  2. mistig, mistig en licht bewolkt;
  3. lichte sneeuw, lichte regen, lichte regen en onweer, zwaar bewolkt, lichte regen en zwaar bewolkt;
  4. zware regen, hagel, zware mist, sneeuw.
- `temp`: genormaliseerde temperatuur.
- `atemp`: genormaliseerde gevoelstemperatuur.
- `hum`: genormaliseerde luchtvochtigheid.
- `windspeed`: genormaliseerde windsnelheid.

Gebruik dit bestand om modellen te trainen, te testen en te verbeteren. Het beste model, met de beste parameters, pas je toe op het bestand `test.csv`.

### `test.csv`

Dit bestand heeft dezelfde kolommen als `train.csv`, maar bevat de periode van **1-12-2012 t/m 19-12-2012** en de kolom `cnt` ontbreekt. Pas je getrainde model toe op de gegevens in dit bestand. Lever de voorspellingen in als een CSV-bestand, bijvoorbeeld `submission_example.csv`.

### `sample_submission.csv`

De eerste kolom bevat de kolom `date_hour` van `test.csv`. Nadat je je voorspellingen hebt gedaan, plaats je deze in de kolom `cnt` van dit bestand. Vervolgens kun je dit bestand uploaden op Kaggle.

---

## 3. Opdrachtbeschrijving

Lever als team één Jupyter Notebook in dat voldoet aan onderstaande voorwaarden en waarin je onderstaande opdrachten uitvoert.

### Vereisten notebook

Notebooks die niet voldoen aan onderstaande voorwaarden worden niet nagekeken. In dit geval moet je gebruikmaken van de herkansing om een cijfer voor deze opdracht te krijgen.

- Lever één net en duidelijk gestructureerd notebook in.
- Structureer het notebook met Markdown-cellen en nummer de hoofdstukken en paragrafen.
- Gebruik Markdown-cellen voor tekst en codecellen voor code.
- Gebruik zoveel mogelijk zelf-gedefinieerde functies en bij voorkeur OOP.
- De code voldoet aan PEP8 inclusief comments.
- Alle groepsgenoten begrijpen alle code en teksten die worden ingeleverd en zijn in staat deze toe te lichten als daarom wordt gevraagd.
- Verwijs zowel voor tekst, figuren als code op de juiste wijze naar gebruikte bronnen (zie bijlage 1).

### Andere vereisten

Portfolio's die niet aan deze eisen voldoen, worden niet beoordeeld. In dit geval moet je gebruikmaken van de herkansing om een cijfer voor deze opdracht te krijgen.

- Jouw groep moet **minimaal één submission** op Kaggle hebben.
- Je dient een **minimumscore op Kaggle** te halen. Als je score slechter is, zal je gebruik moeten maken van de herkansing.
  - Voor Portfolio-opdracht 2 is de minimumscore een RMSE-score van **80**.
- Jouw inlevering op Kaggle moet het resultaat zijn van je eigen getrainde modellen. Als je resultaten van een ander model inlevert, of de juiste labels online vindt en deze inlevert, wordt je inlevering gediskwalificeerd.

### Opdracht 1: Exploratieve Data Analyse

- Ieder teamlid maakt een account op Kaggle aan en vormt een team dat deelneemt aan deze competitie: [Voorspel verhuuraantallen 2026 | Kaggle](https://www.kaggle.com/).
- Noteer je teamnaam, jullie namen en alle bijbehorende Kaggle-gebruikersnamen in het notebook.
- Voer een Exploratieve Data Analyse (EDA) uit:
  - Toon de datatypes en basisstatistieken van iedere kolom.
  - Voeg tijdserie-elementen toe en gebruik passende visualisaties om relevante patronen zichtbaar te maken.
  - Onderzoek de relaties tussen de onafhankelijke variabelen enerzijds en de afhankelijke variabele anderzijds. Gebruik hierbij passende visualisaties.
  - Beschrijf wat de belangrijkste bevindingen zijn van de EDA.
- Sommige regels en/of kolommen zijn soms niet relevant voor machine learning of bevatten onjuiste of missende waardes. Schoon, zo nodig, de data op.

### Opdracht 2: Time series feature engineering

- Er zijn diverse soorten tijdseries-features die je kunt toevoegen aan de data. Denk hierbij onder andere aan trend, seizoenspatronen en cycli.
- Voeg tijdserie-features toe aan de dataset en onderzoek wat de invloed is van deze features, samen met de andere features, op de voorspellingen.
- De volgende zaken zijn hierbij duidelijk zichtbaar **onderzocht en uitgelegd**:
  - Onderzoek naar seizoenspatronen met Fourier-analyse.
  - Onderzoek naar trends.
  - Onderzoek naar cycli en autocorrelatie.
  - Onderzoek naar andere tijdsgebaseerde features.
- Deze opdracht hangt sterk samen met opdracht 3 (modelleren). Je zult na het toevoegen van features moeten gaan modelleren om te achterhalen wat de invloed van de features is. Daarna zul je waarschijnlijk weer teruggaan naar deze opdracht om nieuwe features uit te proberen. Dit is een iteratief proces. Zorg er daarom voor dat je uitwerking duidelijk maakt hoe jullie tot de uiteindelijke keuze voor de features en model(len) zijn gekomen.

### Opdracht 3: Modelleren

- Onderzoek welke modellen de beste resultaten geven in combinatie met de gekozen features.
- Neem in dit onderzoek in ieder geval de volgende zaken mee:
  - Modelleer waarbij je time series-features combineert met reguliere features. Lineaire regressie en een ensemblemodel moeten onderdeel van deze modellen zijn. Pas lineaire regressie toe en geef een duidelijke (wiskundige) uitleg waarbij je onder andere de termen loss function en regularisatie gebruikt. Ook bij het ensemblemodel geef je een heldere (wiskundige) uitleg. De keuze voor de overige modellen is vrij, maar dient onderbouwd te worden. **We verwachten dat je minimaal 5 modellen toepast en uitlegt.**
  - Twee specifieke tijdseriesmodellen waarvan één SARIMA(X) is en de andere vrije keuze is. Pas beide modellen toe en leg de werking uit.
  - Hybride modellen: dit is een aanpak waarbij je met het eerste model voorspellingen doet en vervolgens met een tweede model de zogenaamde residuals voorspelt. Pas een hybride model toe en leg de werking uit.
- Pas cross-validatie en hyperparameter tuning toe op ieder model.
- Pas ieder model toe op de testset en upload de resultaten op Kaggle.

### Opdracht 3: Bevindingen

- Geef een samenvatting van de uitkomsten van het modelleren:
  - Geef een beknopt overzicht van de resultaten.
  - Welke modellen presteren het beste? Bij welke parameters?
  - Toon je scores op Kaggle en laat zien wat de resultaten waren van je verbeteringen op je score op Kaggle.

### Opdracht 4: Conclusie en aanbevelingen

- Bepaal welke features het meeste invloed hebben op je voorspellingen.
- Beschrijf in hoeverre dit aansluit op de EDA.
- Welk advies kun je op basis hiervan geven aan de verhuurder?
- Welk model zou je adviseren aan de verhuurder? Waarom? Is dit per definitie het model met de beste voorspellingen of zijn er ook andere overwegingen? Zo ja, welke?

---

## Bijlage 1: Bronvermelding en regels gebruik Generative AI (GAI)

- Generative AI is een toegestane bron naast de reguliere bronnen, zoals wetenschappelijke artikelen. Eerder ingeleverd eigen werk is ook een bron.
- Als een stuk tekst of code is gebaseerd op een bron, dan dient hiernaar te worden gerefereerd volgens de APA-stijl. Als dit niet is gedaan, dan wordt dat gezien als fraude.
- Als de bron voor een stuk tekst of een figuur GenAI is, dan dient daarnaast ook naar een niet-GenAI-bron te worden verwezen. Deze bron toont aan dat de GenAI-bron juiste informatie verstrekte.
- Teksten gebaseerd op bronnen worden geparafraseerd, oftewel in eigen woorden beschreven.
- Teksten mogen alleen in incidentele gevallen (maximaal 5% van de totale tekst) letterlijk worden overgenomen uit een bron. Een vrijwel letterlijke overname wordt ook gezien als een letterlijke verwijzing.
- Als er letterlijke tekst wordt overgenomen, dan wordt dat zichtbaar gemaakt in APA-stijl.
- Code mag voor maximaal 25% van de totale code letterlijk worden overgenomen uit bronnen als ernaar wordt gerefereerd in APA-stijl. Houd hierbij wel rekening met de volgende zaken:
  - De code dient te voldoen aan de PEP8-richtlijnen.
  - De stijl van de code dient uniform te zijn. Bijvoorbeeld: de stijl van naamgeving en comments moet consistent zijn in het hele notebook.
  - Ook code waarin kleine wijzigingen zijn aangepast, wordt gezien als letterlijk overgenomen.
- Als GAI de bron is, dan dient de volgende informatie te worden verstrekt:
  - de naam van het language-model, versie en datum (meestal zal dit ChatGPT zijn, maar er zijn er nog meer);
  - het nummer van de prompt, dit maakt het makkelijker voor de docent om in de referentielijst de juiste prompt te vinden;
  - de titel van de chat, in het geval van ChatGPT te vinden aan de linkerzijde;
  - een link naar het gesprek, in het geval van ChatGPT is een link voor het gehele gesprek te vinden rechtsboven. Het is hierbij belangrijk dat de student op ‘Share your name’ klikt, zodat de gebruikersnaam van het account zichtbaar is voor de docent.
- Bronvermelding in het notebook in het geval van code:
  - Studenten gebruikt prompt-referenties en neemt die op in een Jupyter Notebook in Markdown-cellen als comments bij de code waar ChatGPT bij is gebruikt.
  - De code-cel bevat een comment met het promptnummer en de prompttekst als volgt en wordt als volgt geformatteerd: `#Prompt 1: Typen vulkanen`.
  - De Markdown-cel bevat de details van de vermelding, als volgt geformatteerd: `[ChatGPT, 2023. Prompt 1: Typen vulkanen](https://chat.openai.com/share/7967e049-f570-4498-b425-a1694ec14178)`.
- Bronvermelding in het notebook in het geval van tekst:
  - Naast de schild- en stratovulkanen, bestaan er ook caldera's, spleetvulkanen en lava plateaus (ChatGPT, 2023. Prompt 1: Typen vulkanen).
- Het notebook dat je inlevert bevat een referentielijst in APA-stijl met daarin alle bronnen waaraan je in tekst en code hebt gerefereerd. In het onderstaande voorbeeld val eerder gebruikte referentie aan ChatGPT ziet dat er als volgt uit:
  - ChatGPT. 2023. Prompt 1: Typen vulkanen. <https://chat.openai.com/share/7967e049-f570-4498-b425-a1694ec14178>.
