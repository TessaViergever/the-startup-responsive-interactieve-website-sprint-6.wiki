# The Startup - responsive interactieve website 🚀

## Inhoudsopgave

* [Opdracht criteria ✅](#Opdrachtcriteria)
* [Analyseren 🔍](#Analyseren)
* [Ontwerpen ✏️](#Ontwerpen)
* [Bouwen 🔨](#Bouwen)
* [Integreren ♾](#Integreren)
* [Testen 🩺](##Testen)


## Opdracht criteria ✅:

 _✅ Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je werk gedocumenteerd in de Readme en Wiki_<br>

 _✅ Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren_<br>
* ✔ briefing(checken: wie is de doelgroep? Huisstijl? Content? Wat is de userstory? Project planning maken)
* ❌ debriefing (afspraken maken over wat je oplevert etc.)

 _✅ Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen_

* ✔ schetsen lo-fi + high-fi 
* ❌ tijd over: Figma prototype (om te oefenen met Figma)
* ✔ schetsen voor mobile en desktop (responsive - breakpointschets) 
* ✔ breakdownschets (hints HTML, CSS, evt. JS)
* ❌ tijd over: wireflow (wireframes) + userflow maken


_✅ Je toont aan dat je in de bouwfase verschillende methoden en technieken hebt ingezet om het ontwerp te realiseren_

* ✔ HTML (semantic, DRY, naming, comments, consistency)
* ✔ CSS (semantic, DRY, naming, comments, consistency, componenten, custom properties, keyframes❌)
* ✔ JS? (nav open on click)
* ✔ Responsive: Mobile first bouwen (gebruik maken van container❌/media queries✔)

 _✅ Je toont aan dat je in de integratiefase verschillende methoden en technieken hebt ingezet om je website live te zetten_

* ✔ commits 
* ✔ push/pull tussendoor 
* ✔ issues aanzetten Github 

 _🔛Je toont aan dat je in de testfase verschillende methoden en technieken hebt ingezet om het ontwerp te testen en verbeteren_

* ❌ user test (sprint 5 erin verwerken) -> uitleg vragen!✔ (meerdere keren gevraagd gedurende de sprint, geen uitleg gekregen)
* ✔ W3C validator  (tussendoor✔ & aan het einde❌)
* ✔ accessibility (sprint 3 erin verwerken) (lighthouse✔ + handmatige test❌)
* ✔ code/design reviews: feedback & issues verwerken (13/01✔ & 20/1✔)
* ✔ zelf (tussendoor) testen in browser (bijv. responsibility op verschillende devices)

 ✅ De website staat op Github en heeft een live url

*** 
## Analyseren 🔍

Op 09/01 briefing met Jim van Water4Later (minor ondernemerschap HvA). Vooraf even opnieuw ingelezen over (de)briefing + stappenplan in notitieboek als guideline + ontbrekende info noteren. Opdrachtgever weet niet goed wat ze willen en wat er mogelijk is. Geprobeerd om mee te denken (bijv. liever one page of verschillende pagina's? Huidige kleuren aanhouden of aanpasen? Screenshots maken van voorbeelden? -> opdrachtgever liet toen de website van VanMoof zien = compleet het tegenovergestelde van wat ze nu hebben maar gaf wel een goed idee van wat ze mooi vinden). Vriendelijke opdrachtgever met een mooi idee. Afgesproken: opdrachtgever stuurt mij op 10/01 de content/wensenlijst door. Ik overleg di/woe met docenten over onduidelijkheden (bijv. mag ik in Wix werken?). Op basis daarvan kijk ik wat realistisch/haalbaar is voor mij + terugkoppellen naar opdrachtgever.

* huisstijl -> heeft de opdrachtgever niet 
* content -> is is content maar weinig, op 10/01 door opdrachtgever aangeleverd in Word en PDF. 
* wie is de doelgroep? -> aannemers/bedrijven in de nieuwbouw (B2B)
* wat is de userstory? Water4Later wil een aantrekkelijke website zodat klanten (aannemersbedrijven) hun regenwateropvangsysteem willen aanschaffen en intergreren in hun nieuwbouwprojecten. Hiermee wil Water4Later de verspilling van drinkwater verminderen.
* planning maken (Github planningboard of trello) - vind ik lastig om vooraf te doen (nog niet zo'n goed overzicht van wat er allemaal moet gebeuren en hoe snel)

Thuis de briefing gelijk digitaal uitgewerkt in Word. Website [VanMoof](https://www.vanmoof.com/nl-NL) bekeken: welke elementen kan ik gebruiken? (style/layout) en wat niet? (laadt bijv erg langzaam). [Huidige website opdrachtgever](https://www.water4later.com/) bekeken: welke elementen kan ik gebruiken? (kleuren?) en wat niet? (niet responsive). Top 3 Google websites van concurrenten bekeken (kwaliteit viel me tegen, valt winst te behalen voor ze denk ik!).

<img width="500" alt="water 4 later desktop pagina met menu opties en afbeelding met regendruppels" src="https://user-images.githubusercontent.com/112861180/214839768-22015b8a-63ad-4f61-9afe-47687c931416.png">
<img width="300" alt="water 4 later mobiele pagina" src="https://user-images.githubusercontent.com/112861180/214839734-643ccfd0-f975-4ae8-a4df-8032c084f80a.png">
<br>

Op 11/01 met docent overlegd (Wix en overige vragen). Met Wix werken is inderdaad niet de bedoeling en wat ik in de tussentijd heb gedaan is precies wat wel de bedoeling van de opdracht is. Ik ga hier dan ook mee verder. Opdrachtgever geapt met de update over mijn plan van aanpak. Mijn intentie was om de debriefing uit te werken en op te sturen, dit heb ik niet meer gedaan. Docent gaf aan dat bouwen prio is.


## Ontwerpen ✏️

Op de dag van de briefing thuis alvast wat snelle (mobile first) schetsen gemaakt op basis van het voorbeeldwebsite die opdr gever liet zien.
Op 10/01 op school verder gegaan met schetsen (lo-fi + high-fi). 11/01 breakdown gedaan op mijn high-fi schets.
<br>
<img width="300" alt="high-fi mobile first schets+breakdown voor water4later onepage" src="https://user-images.githubusercontent.com/112861180/215266488-95abc5bc-7b8e-45e5-a172-df7d3317dc44.jpeg"> <img width="300" alt="high-fi schets+breakdown desktop voor water4later onepage" src="https://user-images.githubusercontent.com/112861180/215266515-b03a537f-a0c4-456f-aef6-8b7fc7e00046.jpeg">



Op 16/01 een animatie opdracht gekregen (deel 1): 
<br>
<img width="600" alt="5 snelle schetsen voor animaties in mijn pagina" src="https://user-images.githubusercontent.com/112861180/212857895-27b593f6-d570-40d3-8c1a-363670d4e41d.jpeg">
<br>
Ik heb het idee dat ik al te gedetailleerd ben in mijn snelle schetsen. Starten met de opdracht vond ik een beetje lastig want het is vrij breed om interacties te bedenken. Als het button specifiek was bijv, was dit makkelijker geweest denk ik.
<br>
<br>
Animatie opdracht (deel 2): 
<br>
<img width="600" alt="uitgewerkt versie van 2 van mijn schetsen" src="https://user-images.githubusercontent.com/112861180/212857908-aea5a29e-51e9-4f38-8948-5625676bb24a.jpeg">


## Bouwen 🔨

Op 11/01 heb ik, o.b.v. de breakdownschets, mijn HTML opgezet. Ben daarna met CSS gestart met focus op mobile first.
Tussendoor heb ik met docenten mijn HTML/CSS gecheckt of het er deze sprint netter uitziet + hoe ik verder kan.

## Integreren ♾

Tijdens het bouwen heb ik tussendoor commits gedaan, zodat mijn lokale werk zo veel mogelijk gelijk loopt met de online versie. Op die manier is er minder kans om mijn werk kwijt te raken. In kleinere stappen werken geeft het voordeel dat ik een eerdere versie van mijn werk kan terugzetten zonder dan ook gelijk veel werk kwijt te zijn.

## Testen 🩺

Tijdens het bouwen heb ik inspector in mobile view gezet. Dat maakt mobile first werken makkelijker dan vanaf laptop view.
Op 25-01-23 ben ik door mijn issues gegaan en heb ik gekeken wat ik kon aanpassen. Wat gelukt is, heb ik gesloten.
- Polypane gebruikt om website op verschillende devices te zien
<img width="600" alt="water4later website op mobiel scherm en op laptopscherm" src="https://user-images.githubusercontent.com/112861180/215265618-4c85adc8-a5c1-4f53-b6fb-e3b188067370.png">


- color analyser tool gebruikt - socialmedia icons footer lichtere kleur nodig)
<img width="600" alt="color analyser tool resultaten kleuren footer icons niet toegankelijk" src="https://user-images.githubusercontent.com/112861180/215265709-81931e13-4d5e-468b-a068-518f96cde72c.png">

- tabtest door pagina gedaan - lijkt goed te gaan
- lighthouse test gedaan - 100%?! Handmatige controle - nog niet gedaan
<img width="600" alt="uitslag lighthouse test 100% toegankelijk desktopversie water4later website" src="https://user-images.githubusercontent.com/112861180/215265796-6f766974-fd21-4db5-840e-be11a3b42b0d.png">


- zoveel mogelijk issues weggewerkt + issues ingeschoten waar ik niet aan toe ben gekomen: https://github.com/TessaViergever/the-startup-responsive-interactieve-website-sprint-6/issues


***

<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">
<img width="" alt="" src="">

