# Plan van aanpak – Voorspel verhuuraantallen

**Team:** Groep MachineLearningFietshuur – Lars, Roemer, Sven
**Datum:** 3 november 2026
**Deadline:** 29 november 2026

---

## 1. Aanleiding en doel

CityBike verhuurt fietsen op verschillende locaties in een grote stad. Staan er te weinig fietsen, dan kunnen klanten geen fiets huren. Staan er te veel, dan worden fietsen en stallingsplaatsen niet efficiënt gebruikt.

Ons doel is een model dat het aantal verhuurde fietsen per uur (`cnt`) zo nauwkeurig mogelijk voorspelt voor 1 t/m 19 december 2012. We trainen op data van 1 januari 2011 t/m 30 november 2012.

**Succescriteria**

- Kaggle-score met een RMSE van maximaal 80 (harde eis).
- Op elk rubriconderdeel minimaal "Goed", waar mogelijk "Uitstekend".
- Eén net, gestructureerd notebook dat elk teamlid volledig kan toelichten.

## 2. Op te leveren resultaat

| Onderdeel | Inhoud |
| --- | --- |
| Jupyter notebook | Genummerde hoofdstukken in markdown, PEP8-code met comments, eigen functies en OOP |
| Kaggle-submissions | Minimaal één, bij voorkeur per model, met het scoreverloop in het notebook |
| Uitleg | Wiskundige uitleg van lineaire regressie, ensembling, SARIMAX, tweede tijdreeksmodel en hybride model |
| Bronvermelding | APA-referentielijst, GenAI-prompts gerefereerd volgens bijlage 1 |

**Buiten scope:** het gebruik van externe data of gevonden labels. Inzendingen moeten het resultaat zijn van onze eigen modellen.

## 3. Aanpak per fase

**Fase 1 – Exploratieve data-analyse**
Datatypes en basisstatistieken, opschonen, tijdreeksvisualisaties (per uur, weekdag, maand en jaar), outliers en de relatie tussen weer- en kalendervariabelen en `cnt`. We sluiten af met de belangrijkste bevindingen, zoals het verschil tussen woon-werkpieken op werkdagen en recreatief gebruik in het weekend.

**Fase 2 – Time series feature engineering**
Seizoenspatronen met Fourier-analyse (periodogram en sin/cos-termen), trend en seizoensdecompositie, cycli en autocorrelatie (ACF/PACF), en kalenderfeatures zoals uur, weekend, spits en feestdagen. Elke feature wordt gemotiveerd en getest. De iteraties tussen features en modellen leggen we vast in een tabel.

**Fase 3 – Modelleren**

- Minimaal vijf ML-modellen, waaronder lineaire regressie (Ridge/Lasso) en een ensemble (Random Forest, Gradient Boosting/LightGBM).
- Twee tijdreeksmodellen: SARIMAX en een tweede model, bijvoorbeeld Prophet.
- Een hybride model: lineaire regressie voor trend en seizoen, daarna boosting op de residuals.
- Cross-validation en hyperparameter tuning op ieder model, met tijdsgebaseerde validatie (`TimeSeriesSplit`, validatie op de laatste weken van de train).
- Ieder model wordt toegepast op de testset en geüpload naar Kaggle.

**Fase 4 – Bevindingen**
Overzicht van de resultaten per model, het beste model en de beste parameters, en het verloop van de Kaggle-scores per verbetering.

**Fase 5 – Conclusie en advies**
De belangrijkste features (permutation importance of SHAP) en hoe die aansluiten op de EDA. Daarnaast praktijkadvies aan CityBike, een gemotiveerde modelkeuze (niet per se het model met de beste score), beperkingen en mogelijke verbeteringen.

## 4. Taakverdeling

De verdeling volgt ieders sterke punten. Sven bouwt de codebasis en de modellen. Lars en Roemer doen de analyse en schrijven de uitleg bij de modellen, zodat ook zij elk model goed begrijpen.

| Teamlid | Rol | Belangrijkste taken |
| --- | --- | --- |
| Sven | Modellering en code | Notebookskelet en OOP-basis, tijdsgebaseerde CV, baseline, FeatureBuilder, vijf ML-modellen met tuning, hybride model (bouw en uitleg), Kaggle-submissions, PEP8-check |
| Lars | Data en tijdreeksanalyse | Opschonen, tijdreeksvisualisaties en outliers, decompositie en trend, ACF/PACF en tijdsfeatures, SARIMAX, uitleg lineaire regressie, feature importance |
| Roemer | Analyse en rapportage | Relaties met `cnt`, EDA-bevindingen, Fourier-analyse, tweede tijdreeksmodel, uitleg ensembling, bevindingen, conclusie en advies, bronnenlijst |

Iedereen reviewt elkaars werk via de lijst "Voor Review" in Trello.

## 5. Planning

| Week | Periode | Fase | Mijlpaal |
| --- | --- | --- | --- |
| 1 | 3–8 nov | Opzet en EDA | Kaggle-team staat (5 nov), eerste submission en EDA klaar (8 nov) |
| 2 | 9–15 nov | Feature engineering | Featureset vastgesteld en getest (15 nov) |
| 3 | 16–22 nov | Modelleren | Alle modellen getuned en op Kaggle (22 nov) |
| 4 | 23–28 nov | Afronden | Teksten klaar (26 nov), kennissessie (27 nov), inleveren (28 nov) |

We leveren in op 28 november, zodat we een dag buffer hebben voor de officiële deadline van 29 november. De taken met deadlines per persoon staan op het Trello-bord.

## 6. Werkafspraken

- **Taken:** Trello-bord met lijsten per persoon, plus "Bezig", "Voor Review" en "Klaar". Kaarten worden bijgewerkt zodra de status verandert.
- **Overleg:** een korte wekelijkse check-in over voortgang en blokkades. Een blokkade melden we dezelfde dag.
- **Code:** één gedeeld notebook met vaste naamgeving en commentaarstijl, PEP8. Wie iets toevoegt, licht het toe aan de anderen.
- **Bronnen:** elke bron meteen in APA noteren. GenAI-gebruik wordt per prompt vastgelegd: model, versie, datum, promptnummer, titel en deellink. Overgenomen code blijft onder de 25%.

## 7. Risico's en maatregelen

| Risico | Maatregel |
| --- | --- |
| Kaggle-score haalt RMSE 80 niet | In week 1 een eerste submission doen en daarna per verbetering opnieuw uploaden |
| Lag-features van `cnt` zijn niet bruikbaar in de testset (19 dagen zonder `cnt`) | Alleen lags van minimaal 456 uur of recursief voorspellen, en die keuze uitleggen |
| Te optimistische validatiescores | Tijdsgebaseerde validatie in plaats van een willekeurige split |
| SARIMAX fit te traag op uurdata | Trainen op een recenter deel van de data en dat motiveren |
| Niet iedereen kan alle code toelichten | Uitleg geschreven door een ander teamlid dan de bouwer, plus een kennissessie op 27 november |
| Uitval of vertraging van een teamlid | Wekelijkse check-in, taken herverdelen via "Te doen (onverdeeld)", een dag buffer voor de deadline |
